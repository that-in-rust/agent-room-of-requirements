# Crash-Safe Storage & Recovery: Cross-Language → Rust Infrastructure Field Guide

> **Experiment (`S99-WIP` / Axis #3):** Battle-tested crash-safe storage, WAL recovery, atomic checkpointing, and object-store snapshot commit mechanisms mined from **C** (`sqlite/sqlite`), **Java** (`apache/iceberg`), and **C++** (`duckdb/duckdb`), translated into idiomatic Rust with honest friction notes and discriminating verification checks.
>
> **Evidence discipline:** Every source claim is anchored to a pinned commit SHA and verified directly in local shallow clones after graph-guided discovery with `codebase-memory-mcp`. Claims are explicitly labeled `Observed` (verified in source), `Inferred` (design principle derived from source), `Recommended` (Rust translation), and `Tests read` / `Tests run` / `Proposed`.

---

## Quick Decision Index

| When building… | Decision handle | Use the alternative when… |
|---|---|---|
| A reusable write-ahead log (WAL) that resets without zero-filling | [CR-01: Salt-chained cumulative frame checksums + commit-marker truncation](#cr-01-salt-chained-cumulative-frame-checksums--commit-marker-truncation) | Every WAL segment is a brand-new immutable file per checkpoint (per-record CRC + monotonic file sequence suffices) |
| A WAL checkpointer flushing pages back into a live main database file | [CR-02: Two-barrier checkpointing (`fsync` WAL → copy `<= mxSafeFrame` → `fsync` DB → advance `nBackfill`)](#cr-02-two-barrier-checkpointing-fsync-wal--copy--mxsafeframe--fsync-db--advance-nbackfill) | The engine is pure LSM/append-only where old segments are never overwritten in place |
| An optimistic CAS commit protocol over object storage or a remote catalog | [CR-03: Separate definite `CommitFailed` (clean up) from `CommitStateUnknown` (NEVER delete files)](#cr-03-separate-definite-commitfailed-clean-up-from-commitstateunknown-never-delete-files) | Writes go through a single local filesystem with atomic `rename` and no ambiguous network ACK boundary |
| Post-commit garbage collection after retried multi-attempt snapshot writes | [CR-04: Compute orphan deletions by set-difference against the refreshed committed snapshot](#cr-04-compute-orphan-deletions-by-set-difference-against-the-refreshed-committed-snapshot) | Every attempt is strictly single-shot (no retries) and writes only a single temp file |
| Error-handling cleanup after a failed storage commit | [CR-05: Suppress cleanup errors so they never mask the primary commit failure](#cr-05-suppress-cleanup-errors-so-they-never-mask-the-primary-commit-failure) | Cleanup failure itself violates a hard security/isolation invariant that must abort the process |
| A single-file database or metadata superblock updated atomically in place | [CR-06: Dual alternating superblock headers (`h1`/`h2`) with `iteration`, checksum, and dual `fsync` barriers](#cr-06-dual-alternating-superblock-headers-h1h2-with-iteration-checksum-and-dual-fsync-barriers) | Metadata lives in immutable versioned files on an object store or POSIX directory (`write temp → fsync → rename → fsync dir`) |
| A copy-on-write single-file storage engine reclaiming freed blocks during checkpoint | [CR-07: Quarantine checkpoint-freed blocks in `pending_reuse_batches[read_stamp]` until older readers finish](#cr-07-quarantine-checkpoint-freed-blocks-in-pending_reuse_batchesread_stamp-until-older-readers-finish) | No concurrent readers can hold an older snapshot across a checkpoint (exclusive writer lock) |
| A WAL replay path that updates catalog/block-allocation state on startup | [CR-08: Validate WAL entries in a deserialize-only pass before mutating state or marking blocks used](#cr-08-validate-wal-entries-in-a-deserialize-only-pass-before-mutating-state-or-marking-blocks-used) | WAL frames are pure idempotent physical page images applied atomically via a separate shadow index (like SQLite's `wal-index`) |

---

## Cross-Language → Rust Bridge Entries

### CR-01: Salt-chained cumulative frame checksums + commit-marker truncation

**Use when / Invariant**
- Building a write-ahead log (WAL) that wraps around and reuses existing file blocks after checkpointing (avoiding expensive file truncation/reallocation) while guaranteeing crash recovery never replays stale pre-wrap frames or half-written uncommitted transactions.
- **Invariant:** A frame is valid **only if** (1) its 8-byte `salt` matches the current WAL header's `salt`, and (2) its cumulative checksum covers the WAL header + every preceding frame + this frame. Recovery stops at the first invalid frame and rolls back to the last frame carrying a non-zero commit marker (`nTruncate != 0`).

**Source mechanism (pinned — C / `sqlite/sqlite`)**
- `Observed`: [`src/wal.c:L1032-L1085`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L1032-L1085): `walDecodeFrame` first checks `memcmp(&pWal->hdr.aSalt, &aFrame[8], 8) != 0` ([L1047-L1049](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L1047-L1049)) to reject stale frames from a prior WAL epoch, then chains `walChecksumBytes` cumulatively over `aFrame[0..8]` and `aData[0..szPage]` into the running `aCksum` and compares against `aFrame[16..24]` ([L1070-L1077](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L1070-L1077)).
- `Observed`: [`src/wal.c:L1540-L1563`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L1540-L1563): `walIndexRecover` scans frames sequentially, stopping immediately on `!isValid`, and advances the committed `mxFrame` / `nPage` watermark **only** when `nTruncate != 0` (the transaction's commit frame).

**Rust translation (`Recommended` — illustrative snippet)**
Thread an immutable `WalHeader { salt: [u8; 8], .. }` and running checksum accumulator `ChainCksum` through the frame iterator, staging pending transaction frames in a `Vec` and committing them to the index only on `commit_db_size.is_some()`.

```rust
pub struct WalHeader {
    pub salt: [u8; 8],
    pub initial_cksum: u64,
}

pub struct DecodedFrame {
    pub page_no: u32,
    pub commit_db_pages: Option<u32>, // Non-zero == transaction commit boundary
}

pub fn decode_wal_frames<'a>(
    hdr: &WalHeader,
    raw_frames: impl Iterator<Item = (&'a [u8; 24], &'a [u8])>,
) -> Vec<(u32, &'a [u8])> {
    let mut running_cksum = hdr.initial_cksum;
    let mut committed = Vec::new();
    let mut pending_tx = Vec::new();

    for (frame_hdr, page_data) in raw_frames {
        // 1. Salt check rejects stale frames left over from prior WAL wraparound
        if &frame_hdr[8..16] != &hdr.salt {
            break;
        }
        let page_no = u32::from_be_bytes(frame_hdr[0..4].try_into().unwrap());
        let commit_pages = u32::from_be_bytes(frame_hdr[4..8].try_into().unwrap());
        let expected_cksum = u64::from_be_bytes(frame_hdr[16..24].try_into().unwrap());
        if page_no == 0 { break; }

        // 2. Cumulative checksum chains every prior frame -> detects reordered/missing writes
        running_cksum = chain_crc(running_cksum, &frame_hdr[0..8], page_data);
        if running_cksum != expected_cksum {
            break;
        }

        pending_tx.push((page_no, page_data));
        if commit_pages != 0 {
            committed.append(&mut pending_tx); // Commit boundary reached
        }
    }
    // Any remaining `pending_tx` frames had no commit marker and are discarded!
    committed
}

fn chain_crc(seed: u64, hdr_prefix: &[u8], payload: &[u8]) -> u64 {
    let mut h = seed;
    for &b in hdr_prefix.iter().chain(payload.iter()) {
        h = h.wrapping_mul(0x100000001b3) ^ (b as u64); // Use crc32fast/xxh3 in production
    }
    h
}
```

**Where Rust pushes back**
- Borrowing `&'a [u8]` directly from an `mmap`ped WAL file is tempting for zero-copy recovery, but `memmap2::Mmap` is `unsafe` because external file truncation (`SIGBUS`) causes undefined behavior in Rust. Prefer reading frames into a reusable aligned `Vec<u8>` buffer via `File::read_exact` (just like SQLite's `aFrame` buffer at [`src/wal.c:L1516`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L1516)).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Per-frame independent CRCs without a salt/epoch or cumulative chain—if a crash occurs after overwriting frame #1 of a reused WAL file (without zero-filling frame #2), recovery sees a valid CRC on stale frame #2 from the *previous* epoch and corrupts the database!
- **Flip condition:** If you create a brand-new immutable WAL file per epoch (`wal-000001.log`, `wal-000002.log`) and delete old files only after checkpoint `fsync`, per-record CRCs + length prefixes suffice because stale pre-wrap bytes never exist in the new file.

**Discriminating check**
- `Proposed` (`SimDisk` crash test): Write 3 committed frames in epoch 1, reset the WAL header with a new `salt`, write 1 frame of epoch 2 (overwriting frame 1 only), and run recovery. Assert epoch-1 frames 2–3 are rejected by salt mismatch, and that corrupting frame 1 causes frame 2 (even with a valid salt) to fail the cumulative checksum.

---

### CR-02: Two-barrier checkpointing (`fsync` WAL → copy `<= mxSafeFrame` → `fsync` DB → advance `nBackfill`)

**Use when / Invariant**
- Checkpointing committed pages from a WAL back into the main database file while concurrent readers may still be reading older snapshots from the WAL.
- **Invariant:** (1) The WAL is synced *before* any page is copied to the main DB (preventing un-durable WAL frames from mutating the DB); (2) no frame beyond the oldest active reader's watermark (`mxSafeFrame`) is overwritten into the DB; (3) the main DB is synced *before* `nBackfill` advances so a crash never skips replaying pages that weren't yet durable in the DB file.

**Source mechanism (pinned — C / `sqlite/sqlite`)**
- `Observed`: [`src/wal.c:L2350-L2428`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2350-L2428): `walCheckpoint` acquires read-lock slot 0, re-checks `memcmp(pLive->aSalt, pWal->hdr.aSalt)` ([L2360](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2360)) to confirm the WAL did not wrap, then executes:
  1. **Barrier 1:** `sqlite3OsSync(pWal->pWalFd)` ([L2365](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2365));
  2. **Bounded copy:** iterates frames skipping `iFrame <= nBackfill || iFrame > mxSafeFrame` ([L2400-L2410](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2400-L2410));
  3. **Barrier 2:** truncates DB to `szDb` if full checkpoint and calls `sqlite3OsSync(pWal->pDbFd)` ([L2416-L2422](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2416-L2422));
  4. **Publish:** only after both syncs succeed does it `AtomicStore(&pInfo->nBackfill, mxSafeFrame)` ([L2425](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/wal.c#L2425)).

**Rust translation (`Recommended` — illustrative snippet)**
```rust
use std::io;
use std::sync::atomic::{AtomicU32, Ordering};

pub struct CheckpointPlan {
    pub wal_salt: [u8; 8],
    pub n_backfill: u32,
    pub mx_safe_frame: u32, // Minimum of all active reader read-marks and wal.mx_frame
}

pub fn run_checkpoint(
    plan: &CheckpointPlan,
    live_salt: [u8; 8],
    wal_sync: impl FnOnce() -> io::Result<()>,
    mut copy_frame_to_db: impl FnMut(u32) -> io::Result<()>,
    db_sync: impl FnOnce() -> io::Result<()>,
    published_backfill: &AtomicU32,
) -> io::Result<()> {
    if live_salt != plan.wal_salt || plan.mx_safe_frame <= plan.n_backfill {
        return Ok(());
    }
    // Barrier 1: WAL must be durable before any WAL frame mutates the main DB file.
    wal_sync()?;

    for frame in (plan.n_backfill + 1)..=plan.mx_safe_frame {
        copy_frame_to_db(frame)?;
    }

    // Barrier 2: Main DB must be durable before advancing nBackfill / allowing WAL reuse.
    db_sync()?;
    published_backfill.store(plan.mx_safe_frame, Ordering::Release);
    Ok(())
}
```

**Where Rust pushes back**
- On macOS, `File::sync_all()` (`fsync`) does **not** flush disk write caches (`F_FULLFSYNC` is required for true power-loss durability; `File::sync_data` also skips it)—if targeting macOS durability, use `libc::fcntl(fd, libc::F_FULLFSYNC)` or a storage crate that handles platform sync semantics.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Updating `nBackfill` or resetting the WAL *before* `db_sync()` completes, or copying frames past an active reader's snapshot watermark (causing the active reader to see future bytes when it falls through to the main DB file).
- **Flip condition:** In pure append-only LSM engines (RocksDB/TigerBeetle grid), compaction writes brand-new immutable SST/table files rather than overwriting a shared main file in place—use atomic manifest/superblock swap (CR-06) instead of in-place page backfill.

**Discriminating check**
- `Proposed` (`SimDisk` + `CountdownFaultStorage` from Axis #2): Inject a crash immediately *before* `db_sync()` and immediately *after* `db_sync()` before `published_backfill.store`. Assert that in both cases, recovery replays the WAL cleanly and preserves every committed page without losing data or corrupting an active reader's snapshot.

---

### CR-03: Separate definite `CommitFailed` (clean up) from `CommitStateUnknown` (NEVER delete files)

**Use when / Invariant**
- Committing immutable data/manifest files to an object store (S3/GCS/Azure) followed by an atomic metadata CAS / catalog RPC.
- **Invariant:** A network timeout, HTTP 500, or dropped connection during the catalog CAS leaves the commit outcome **unknown** (the server may have committed it!). Deleting the newly written data/manifest files on an unknown outcome causes **irreversible data loss**; only a *definite* rejection (`CommitFailedException` / HTTP 409 conflict) may trigger retry or file deletion.

**Source mechanism (pinned — Java / `apache/iceberg`)**
- `Observed`: [`SnapshotProducer.java:L537-L592`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L537-L592) and [`BaseTransaction.java:L356-L384`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L356-L384):
  1. Retries are restricted strictly via `.onlyRetryOn(CommitFailedException.class)` ([L544](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L544)).
  2. `catch (CommitStateUnknownException e) { throw e; }` ([L584-L585](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L584-L585)) explicitly **bypasses** `this::cleanAll`!
  3. Only definite `RuntimeException`s (subject to `!strictCleanup || e instanceof CleanableFailure`) invoke `cleanAll()` ([L586-L591](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L586-L591)).

**Rust translation (`Recommended` — illustrative snippet)**
Encode the three commit outcomes in a typed Rust `enum` so the compiler forces every caller to handle `UnknownState` without running orphan cleanup!

```rust
pub enum CommitOutcome {
    Committed { snapshot_id: u64 },
    /// Definite CAS conflict (e.g. HTTP 409 / ETag mismatch): safe to retry or delete staged files.
    ConflictRetryable(String),
    /// Definite client-side/validation rejection before CAS: safe to delete staged files.
    RejectedCleanable(String),
    /// Timeout / 5xx / transport drop during CAS: NEVER delete staged files!
    StateUnknown(String),
}

pub async fn commit_snapshot(
    staged_manifests: &[String],
    cas_commit: impl Fn() -> CommitOutcome,
    delete_files: impl Fn(&[String]),
) -> Result<u64, String> {
    match cas_commit() {
        CommitOutcome::Committed { snapshot_id } => Ok(snapshot_id),
        CommitOutcome::ConflictRetryable(msg) | CommitOutcome::RejectedCleanable(msg) => {
            delete_files(staged_manifests);
            Err(msg)
        }
        CommitOutcome::StateUnknown(msg) => {
            // Do NOT call `delete_files`! Leave to background orphan-file GC after grace window.
            Err(format!("commit state unknown (files preserved): {msg}"))
        }
    }
}
```

**Where Rust pushes back**
- **RAII `Drop` footgun:** It is very tempting in Rust to write a `StagedFileGuard` whose `Drop` deletes the object-store file unless `.disarm()` is called on success. **Do NOT use `Drop`-to-delete for remote CAS commits!** If the async task is cancelled (`tokio::select!` / timeout) mid-RPC, `Drop` fires while the server's commit state is *unknown* and deletes live committed data! Disarm the guard *before* initiating the CAS RPC, and delete explicitly only on `ConflictRetryable` / `RejectedCleanable`.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Catching `Err(_)` (including `reqwest` timeouts and HTTP 502/504) and running `cleanup_staged_files()` unconditionally. One slow catalog response deletes manifests that the catalog actually committed, leaving a dangling snapshot that breaks all future readers.
- **Flip condition:** On a single local filesystem with synchronous atomic `rename()`, the kernel returns a definite `Ok` or `Err`; there is no distributed ACK ambiguity (though `Drop` cleanup should still disarm before `rename()`).

**Discriminating check**
- `Proposed` (fault-injection unit test): Mock a catalog that *commits* the snapshot on the server side, then drops the TCP connection (returning `CommitOutcome::StateUnknown`). Assert (a) zero `delete_file` calls were issued, and (b) a subsequent reader loading the latest snapshot finds every manifest and data file intact.

---

### CR-04: Compute orphan deletions by set-difference against the refreshed committed snapshot

**Use when / Invariant**
- Cleaning up unused manifest/index files generated across multiple retry attempts of an optimistic CAS commit.
- **Invariant:** After a commit succeeds across retries, **only** files that are NOT referenced by the *actually committed snapshot* (loaded by ID from refreshed catalog metadata) may be deleted; if the refreshed snapshot cannot be read (e.g., eventual consistency), **skip cleanup completely**.

**Source mechanism (pinned — Java / `apache/iceberg`)**
- `Observed`: [`SnapshotProducer.java:L594-L622`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L594-L622): After `Tasks.foreach` succeeds, Iceberg calls `Snapshot saved = ops.refresh().snapshot(newSnapshotId.get())` ([L601](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L601)).
- `Observed`: Only if `saved != null` does it call `cleanUncommitted(committedManifestPaths(saved))` and delete any root manifest list in `rootToManifestLocations` where `!rootLocation(saved).equals(rootLocation)` ([L602-L612](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L602-L612)). If `saved == null`, it logs a warning and skips cleanup ([L613-L617](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L613-L617)).
- `Observed`: [`BaseTransaction.java:L388-L413`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L388-L413) applies the same set-difference (`deletedFiles.filter(f -> !committedFiles.contains(f))`) because a manifest deleted during attempt 1 can be reused in attempt 2!

**Rust translation (`Recommended` — illustrative snippet)**
```rust
use std::collections::HashSet;

pub fn cleanup_retry_orphans(
    all_written_during_attempts: &HashSet<String>,
    refreshed_committed_files: Option<&HashSet<String>>,
    mut delete: impl FnMut(&str),
) {
    let Some(committed) = refreshed_committed_files else {
        // Eventual consistency / refresh failed -> NEVER guess; leave for GC.
        return;
    };
    for path in all_written_during_attempts.difference(committed) {
        delete(path);
    }
}
```

**Where Rust pushes back**
- Keeping `HashSet<String>` of every path written across retries is cheap for manifests (tens of paths), but if an operation writes 100k data files, avoid cloning full S3 URI strings per attempt—store `Arc<str>` or separate *manifest* cleanup (writer-owned) from *data-file* orphan GC (age-gated offline job).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Deleting attempt 1's manifests immediately inside the retry loop before knowing whether attempt 2 reused any of them, or deleting based on "attempt N won" without verifying against refreshed catalog metadata.
- **Flip condition:** If every retry builds completely disjoint files with fresh UUIDs and never reuses prior attempt artifacts, set-difference reduces to deleting prior attempt UUID sets—still verify the winning snapshot ID first.

**Discriminating check**
- `Proposed` (unit test): Simulate a 2-attempt commit where attempt 1 writes `[M1, M2]`, fails with `ConflictRetryable`, and attempt 2 reuses `M1` and writes `M3` (`committed = {M1, M3}`). Assert `cleanup_retry_orphans` deletes *only* `M2`—and deletes *nothing* when `refreshed_committed_files` is `None`.

---

### CR-05: Suppress cleanup errors so they never mask the primary commit failure

**Use when / Invariant**
- Running best-effort cleanup (deleting uncommitted manifests, closing handles, releasing temp files) inside an error path after a storage/network failure.
- **Invariant:** A secondary error during cleanup (e.g., S3 `DeleteObject` 503 after a `ValidationException`) must **never** replace or swallow the original root-cause error returned to the caller.

**Source mechanism (pinned — Java / `apache/iceberg`)**
- `Observed`: [`SnapshotProducer.java:L586-L591`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/SnapshotProducer.java#L586-L591): Uses `Exceptions.suppressAndThrow(e, this::cleanAll)` so if `cleanAll()` throws, Java attaches it via `e.addSuppressed(cleanupErr)` and rethrows `e`.
- `Observed`: [`BaseTransaction.java:L424-L433`](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L424-L433): `cleanAllUpdates()` runs `Tasks.foreach(updates).suppressFailureWhenFinished()` so one failed delete does not abort cleaning up the remaining updates.

**Rust translation (`Recommended` — illustrative snippet)**
```rust
#[derive(Debug)]
pub struct CommitError {
    pub primary: String,
    pub cleanup_errors: Vec<String>,
}

pub fn run_with_suppressed_cleanup<T>(
    action: impl FnOnce() -> Result<T, String>,
    cleanup: impl FnOnce() -> Vec<String>,
) -> Result<T, CommitError> {
    match action() {
        Ok(val) => Ok(val),
        Err(primary) => {
            let cleanup_errors = cleanup(); // Best-effort: collect all, never replace `primary`
            Err(CommitError { primary, cleanup_errors })
        }
    }
}
```

**Where Rust pushes back**
- Rust's `?` operator makes it dangerously easy to write `if let Err(e) = commit() { cleanup()?; return Err(e); }`—where `cleanup()?` **silently discards `e`** and returns the cleanup error instead! Always handle cleanup errors with `if let Err(ce) = cleanup() { ... }` or collect them alongside `primary`.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Using `?` on cleanup inside an `Err(primary)` arm, or aborting a multi-file cleanup loop on the first `DeleteObject` failure.
- **Flip condition:** If cleanup failure itself indicates a fatal local invariant violation (e.g., inability to unlock an exclusive file lock or poisoning a pager, see Axis #2 `DS-08`), escalate the fatal state explicitly instead of logging and ignoring it.

**Discriminating check**
- `Proposed` (unit test): Inject `primary = Err("schema conflict")` and make `cleanup` return `Err("s3 timeout")` for file 1 and `Ok(())` for file 2. Assert (a) file 2 is still cleaned up, and (b) the returned error's `primary` is `"schema conflict"` with `"s3 timeout"` preserved in `cleanup_errors`.

---

### CR-06: Dual alternating superblock headers (`h1`/`h2`) with `iteration`, checksum, and dual `fsync` barriers

**Use when / Invariant**
- Committing a checkpoint atomically in a single-file database or block store where a power loss mid-header-write could tear a single header sector and brick the entire file.
- **Invariant:** Two fixed header slots (`h1`, `h2`) exist on disk. Every checkpoint (1) `fsync`s all new data/metadata/free-list blocks **first**, (2) writes the *inactive* header slot with `iteration = prev + 1` and a checksum, and (3) `fsync`s the header. On recovery, both headers are checksum-verified and the valid header with the highest `iteration` wins.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`single_file_block_manager.cpp:L1442-L1470`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1442-L1470): `WriteHeader` executes:
  1. `handle->Sync()` ([L1443](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1443)) **before** touching either header;
  2. Selects the inactive slot (`location = active_header == 1 ? FILE_HEADER_SIZE : FILE_HEADER_SIZE * 2`, [L1464](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1464));
  3. Calls `ChecksumAndWrite(context, header_buffer, location)` ([L1465](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1465)), flips `active_header = 1 - active_header`, and calls `handle->Sync()` again ([L1469](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1469)).
- `Observed`: On startup ([`single_file_block_manager.cpp:L712-L732`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L712-L732)), DuckDB reads and checksums `h1` and `h2` and activates whichever has `h1.iteration > h2.iteration`.

**Rust translation (`Recommended` — illustrative snippet)**
```rust
use std::io;

#[derive(Clone, Copy, Debug)]
pub struct Superblock {
    pub iteration: u64,
    pub root_block_id: u64,
    pub free_list_block_id: u64,
    pub checksum: u64,
}

pub struct DualSuperblock {
    active_slot: usize, // 0 or 1
    iteration: u64,
}

impl DualSuperblock {
    pub fn commit_checkpoint(
        &mut self,
        root_block_id: u64,
        free_list_block_id: u64,
        write_slot: impl FnOnce(usize, Superblock) -> io::Result<()>,
        mut sync: impl FnMut() -> io::Result<()>,
    ) -> io::Result<()> {
        // Barrier 1: all referenced data + metadata + free-list blocks MUST be durable first.
        sync()?;

        let next_slot = 1 - self.active_slot;
        let next_iter = self.iteration + 1;
        let sb = Superblock {
            iteration: next_iter,
            root_block_id,
            free_list_block_id,
            checksum: compute_checksum(next_iter, root_block_id, free_list_block_id),
        };
        write_slot(next_slot, sb)?;

        // Barrier 2: superblock durable before flipping active slot or releasing old blocks.
        sync()?;
        self.active_slot = next_slot;
        self.iteration = next_iter;
        Ok(())
    }

    pub fn recover(s0: Result<Superblock, ()>, s1: Result<Superblock, ()>) -> Result<(usize, Superblock), ()> {
        match (s0, s1) {
            (Ok(a), Ok(b)) => if a.iteration >= b.iteration { Ok((0, a)) } else { Ok((1, b)) },
            (Ok(a), Err(())) => Ok((0, a)), // s1 torn during power loss -> fall back to s0!
            (Err(()), Ok(b)) => Ok((1, b)), // s0 torn during power loss -> fall back to s1!
            (Err(()), Err(())) => Err(()),
        }
    }
}

fn compute_checksum(iter: u64, root: u64, free: u64) -> u64 { iter ^ root.rotate_left(17) ^ free.rotate_left(31) }
```

**Where Rust pushes back**
- Note a subtle detail in `DualSuperblock::recover` above: if one header slot is torn during power loss, `recover` must **tolerate a checksum failure on one slot** and fall back to the intact slot (TigerBeetle even uses 4 superblock copies to tolerate a torn write *plus* a latent bit-flip!). Always verify both slots independently rather than short-circuiting with `?` on the first slot.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Overwriting a single header at offset 0 in place (a torn write destroys both the old and new root pointers), OR writing the new header before `sync()`ing the new data blocks (pointer points to zeroed/garbage blocks after reboot).
- **Flip condition:** If you store metadata as separate immutable files in a directory (`v0001.meta`, `v0002.meta`) or on S3, atomic `write temp → fsync → rename → fsync parent dir` (or object-store CAS, CR-03) replaces dual in-file slots.

**Discriminating check**
- `Proposed` (`SimDisk` torn-sector test from Axis #2 `DS-03`): Commit checkpoint #1 (`s0`), start checkpoint #2 (`s1`), call `crash_power_loss()` mid-write of `s1` so `s1`'s checksum fails, and assert `DualSuperblock::recover` cleanly selects `s0` with all checkpoint #1 data intact.

---

### CR-07: Quarantine checkpoint-freed blocks in `pending_reuse_batches[read_stamp]` until older readers finish

**Use when / Invariant**
- Reclaiming space in a copy-on-write (CoW) single-file storage engine (like DuckDB, LMDB, or `redb`) where a checkpoint frees old blocks while long-running read transactions are still reading the previous checkpoint's snapshot.
- **Invariant:** A block freed by checkpoint `T` is recorded as free in checkpoint `T`'s on-disk free list (for crash recovery), **but** is quarantined in memory (`free_blocks_pending_reuse`) and cannot be allocated to a new writer until `lowest_active_reader_start >= T.read_stamp`.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`single_file_block_manager.cpp:L1375-L1405`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1375-L1405): `WriteHeader` checks `bool has_readers = lowest_active_start < read_stamp;` and writes `all_free_blocks` (including `free_blocks_pending_reuse` and `modified_blocks`) into the new checkpoint's on-disk free list—because after a crash, no old in-memory readers exist.
- `Observed`: After the header is synced ([`single_file_block_manager.cpp:L1470-L1483`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/single_file_block_manager.cpp#L1470-L1483)), rather than putting `checkpoint_freed_blocks` straight into the live `free_list`, DuckDB moves them into `pending_reuse_batches[read_stamp]` and `free_blocks_pending_reuse`, updating `lowest_pending_reuse_stamp` so they are released to `free_list` only once all readers with `start < read_stamp` have ended.

**Rust translation (`Recommended` — illustrative snippet)**
Use a `BTreeMap<u64, Vec<u64>>` (`pending_reuse`, keyed by checkpoint `read_stamp`) so reclaiming eligible batches when `lowest_active_reader` advances is a simple `split_off` / `pop_first` loop!

```rust
use std::collections::{BTreeMap, BTreeSet};

pub struct BlockAllocator {
    /// Immediately allocatable blocks (no live reader can reference them).
    free_list: BTreeSet<u64>,
    /// Blocks freed at checkpoint `stamp`, quarantined until all readers < `stamp` exit.
    pending_reuse: BTreeMap<u64, Vec<u64>>,
}

impl BlockAllocator {
    /// On-disk free list for the new checkpoint includes BOTH live free + quarantined blocks.
    pub fn on_disk_free_set(&self, newly_freed: &[u64]) -> BTreeSet<u64> {
        let mut all = self.free_list.clone();
        for batch in self.pending_reuse.values() {
            all.extend(batch.iter().copied());
        }
        all.extend(newly_freed.iter().copied());
        all
    }

    pub fn quarantine_after_header_sync(&mut self, read_stamp: u64, freed: Vec<u64>) {
        if !freed.is_empty() {
            self.pending_reuse.entry(read_stamp).or_default().extend(freed);
        }
    }

    /// Call whenever a read transaction drops its snapshot guard.
    pub fn release_reusable(&mut self, lowest_active_reader_stamp: u64) {
        while let Some((&stamp, _)) = self.pending_reuse.first_key_value() {
            if stamp <= lowest_active_reader_stamp {
                if let Some((_, blocks)) = self.pending_reuse.pop_first() {
                    self.free_list.extend(blocks);
                }
            } else {
                break;
            }
        }
    }
}
```

**Where Rust pushes back**
- One forgotten long-lived `ReadTransaction` guard (e.g., held across an HTTP response stream or leaked in a background task) pins `lowest_active_reader_stamp` forever and causes the database file to grow unboundedly—the exact same MVCC/CoW bloat hazard as PostgreSQL idle-in-transaction or LMDB long readers. Pair reader guards with a timeout or warning metric.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Returning checkpoint-freed blocks directly to `free_list` as soon as the new superblock is synced while a concurrent reader still holds the old root pointer (silent use-after-free on disk!).
- **Flip condition:** If your storage engine uses an exclusive writer lock that blocks until all readers finish before checkpointing, `pending_reuse` is unnecessary (at the cost of writer stalls during long reads).

**Discriminating check**
- `Proposed` (unit test): Open reader `R1` at `stamp = 10`. Run checkpoint `C1` (`read_stamp = 11`) freeing block `42`, then allocate a new block for writer `W2`. Assert `W2` does **not** receive block `42` while `R1` is open, `on_disk_free_set` *does* contain `42` (so crash recovery wouldn't leak it), and once `R1` drops (`lowest_active_reader_stamp = u64::MAX`), `release_reusable` returns `42` to `free_list`.

---

### CR-08: Validate WAL entries in a deserialize-only pass before mutating state or marking blocks used

**Use when / Invariant**
- Replaying a logical or hybrid WAL (containing DDL/DML entries and references to pre-written data blocks) during database startup, where a truncated or corrupt tail entry could otherwise leave half-applied catalog mutations or double-referenced blocks.
- **Invariant:** Pass 1 deserializes and validates WAL entries without mutating live catalog/block-allocator state (only recording referenced block IDs); Pass 2 marks those blocks used and applies state mutations only after replay is confirmed needed and valid.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`src/storage/wal_replay.cpp:L68-L110`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/wal_replay.cpp#L68-L110): `ReplayState` documents and enforces that `row_group_blocks` are *"collected during the deserialize-only scan. They are marked as used only once we have decided to replay the WAL, so if log replay is not needed, these blocks won't be double-referenced."*
- `Observed`: `WriteAheadLogDeserializer` accepts `bool deserialize_only` ([L94-L103](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/wal_replay.cpp#L94-L103)) and validates entry buffer sizes against empty/corrupt entries (`size == 0` throws `SerializationException`) while tracking replay buffer memory through `BufferAllocator` ([L106-L110](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/wal_replay.cpp#L106-L110)).

**Rust translation (`Recommended` — illustrative snippet)**
Split WAL recovery into two pure-vs-effectful phases: `parse_and_validate_wal(...) -> Result<Vec<ValidatedTx>, WalError>` (zero side effects on live DB state) followed by `apply_validated_wal(&mut db, txs)`.

```rust
pub struct ValidatedTx {
    pub referenced_blocks: Vec<u64>,
    pub ops: Vec<WalOp>,
}

pub enum WalOp { /* Insert, Delete, CreateTable, ... */ }

/// Pass 1: Pure validation & block-reference collection (no mutation of catalog or block manager).
pub fn scan_wal(bytes: &[u8]) -> Result<Vec<ValidatedTx>, &'static str> {
    let mut txs = Vec::new();
    let mut offset = 0;
    while offset < bytes.len() {
        // Parse length, checksum, and entries; stop cleanly on truncated tail if allowed,
        // or return Err on mid-log corruption before mutating any state.
        let Some((tx, next_off)) = try_decode_tx(bytes, offset)? else { break; };
        txs.push(tx);
        offset = next_off;
    }
    Ok(txs)
}

/// Pass 2: Only after Pass 1 decides replay is needed, mark blocks used and apply mutations.
pub fn apply_wal(txs: Vec<ValidatedTx>, mut mark_block_used: impl FnMut(u64), mut apply_op: impl FnMut(WalOp)) {
    for tx in txs {
        for b in tx.referenced_blocks { mark_block_used(b); }
        for op in tx.ops { apply_op(op); }
    }
}

fn try_decode_tx(_bytes: &[u8], _offset: usize) -> Result<Option<(ValidatedTx, usize)>, &'static str> {
    Ok(None)
}
```

**Where Rust pushes back**
- Holding an entire multi-gigabyte WAL's decoded `Vec<ValidatedTx>` in RAM during Pass 1 would blow memory bounds! For large WALs, stream Pass 1 to validate checksums and collect only lightweight metadata (transaction offsets + `Vec<block_id>`), then re-read and apply transaction-by-transaction in Pass 2 (bounded by Axis #1 `MB-05` buffer pool).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Mutating the block manager's reference counts or catalog tables inline while streaming an unverified WAL, only to discover halfway through that the WAL belongs to an already-checkpointed epoch or has a corrupt entry—leaving double-referenced blocks or half-applied DDL.
- **Flip condition:** For physical page-image WALs where each frame is a self-contained idempotent page overwrite staged in a rebuildable `wal-index` (CR-01), single-pass scanning into a private index buffer before publishing achieves the same isolation without two disk passes.

**Discriminating check**
- `Proposed` (unit test): Construct a WAL referencing block `7` followed by a corrupt/truncated second entry or stale checkpoint ID. Run `scan_wal` and assert block `7`'s reference count in the block manager remains unchanged when replay is aborted/skipped.

---

## Provenance & Coverage Ledger

### Pinned Repositories & Graph Scope

| Repository | Language | Pinned Commit SHA | License | `codebase-memory-mcp` Graph Scope |
|---|---|---|---|---|
| `sqlite/sqlite` | C | `acfc08509d16b1c8cc6923e72add62ca889cdc24` | Public Domain | 28,171 nodes / 135,543 edges (0 partial parses in inspected C files) |
| `apache/iceberg` | Java | `86b1939d2404459160ed25c35d5307a74351a709` | Apache-2.0 | 120,723 nodes / 1,243,484 edges (11 partial parses in `.gradle`/`.yml`/`.conf`; 0 in Java) |
| `duckdb/duckdb` | C++ | `793e4b02a8a9619364bd0bce9209e8abf102bc78` | MIT | 6,069 nodes / 22,657 edges (7 partial parses, none in inspected storage files) |

### Inspected Paths (Direct Source Confirmation)
- **`sqlite/sqlite`:**
  - `src/wal.c` (L1030–L1094, L1495–L1584, L2350–L2429)
- **`apache/iceberg`:**
  - `core/src/main/java/org/apache/iceberg/SnapshotProducer.java` (L405–L674)
  - `core/src/main/java/org/apache/iceberg/BaseTransaction.java` (L350–L439)
- **`duckdb/duckdb`:**
  - `src/storage/single_file_block_manager.cpp` (L700–L749, L1369–L1483)
  - `src/storage/wal_replay.cpp` (L1–L110)

### What Remains Unexamined (Honest Boundaries)
- **SQLite:** Rollback-journal (`pager_playback`, `src/pager.c:L2889-L3081`) vs WAL mode trade-offs and shared-memory `wal-index` locking (`walTryBeginRead`).
- **Apache Iceberg:** `MergingSnapshotProducer` manifest-compaction retries, `DeleteOrphanFiles` Spark/Flink action grace-window heuristics, and REST catalog idempotency keys.
- **DuckDB:** `SingleFileStorageManager::AutomaticCheckpoint` lock-ordering with concurrent writers (`storage_manager.cpp`) and encrypted WAL/header verification paths.
- **Execution status:** Documentation-only experiment (`Tests read: 0` in this axis; `Tests run: 0`; all Rust bridge checks are labeled `Proposed`).
