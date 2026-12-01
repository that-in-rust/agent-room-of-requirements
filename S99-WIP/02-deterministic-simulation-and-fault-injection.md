# Deterministic Simulation & Fault Injection: Cross-Language → Rust Infrastructure Field Guide

> **Experiment (`S99-WIP` / Axis #2):** Battle-tested deterministic simulation (DST) and systematic fault-injection mechanisms mined from **Zig** (`tigerbeetle/tigerbeetle`) and **C** (`sqlite/sqlite`), translated into idiomatic Rust with honest friction notes and discriminating verification checks.
>
> **Evidence discipline:** Every source claim is anchored to a pinned commit SHA and verified directly in local shallow clones after graph-guided discovery with `codebase-memory-mcp`. Claims are explicitly labeled `Observed` (verified in source), `Inferred` (design principle derived from source), `Recommended` (Rust translation), and `Tests read` / `Tests run` / `Proposed`.

---

## Quick Decision Index

| When building… | Decision handle | Use the alternative when… |
|---|---|---|
| A storage engine, proxy, or consensus node that must never OOM or pause after startup | [DS-01: Phase-gate heap allocation (`init → static → deinit`) to assert zero runtime allocs](#ds-01-phase-gate-heap-allocation-init--static--deinit-to-assert-zero-runtime-allocs) | Workload cardinality is genuinely unbounded and graceful per-request load-shedding is preferred over fixed startup ceilings |
| Distributed leases, timeouts, retries, or clock-skew-sensitive logic | [DS-02: Inject a simulated clock separating monotonic ticks from drifting/jumping wall time](#ds-02-inject-a-simulated-clock-separating-monotonic-ticks-from-driftingjumping-wall-time) | Logic has no time-dependent invariants (pure data transforms) or wall-clock skew cannot affect correctness |
| A WAL, B-tree, or LSM engine whose crash recovery must survive power loss | [DS-03: Corrupt pending in-flight write sectors on simulated crash `reset()`](#ds-03-corrupt-pending-in-flight-write-sectors-on-simulated-crash-reset) | Durability is delegated entirely to an external database or atomic rename-only config files without sector-level updates |
| A replicated cluster fuzzer injecting disk corruption across replicas | [DS-04: Constrain injected faults with a recoverability atlas (`faults_max = quorum - 1`)](#ds-04-constrain-injected-faults-with-a-recoverability-atlas-faults_max--quorum---1) | You are explicitly testing unrecoverable quorum-loss alerting/halting rather than automated repair |
| A distributed protocol simulator testing partitions, reordering, and replay | [DS-05: Drive all network links from a single-threaded seeded priority queue](#ds-05-drive-all-network-links-from-a-single-threaded-seeded-priority-queue) | You need to test real OS socket/kernel TCP stack behavior (use `turmoil` for DST, plus a separate integration suite on loopback) |
| A storage/file layer that must remain uncorrupted after any `EIO`/`ENOSPC`/OOM | [DS-06: Run exhaustive countdown fault injection (`iFail = 1, 2, 3, …`) across every I/O boundary](#ds-06-run-exhaustive-countdown-fault-injection-ifail--1-2-3--across-every-io-boundary) | The code path is non-deterministic across trials (fix determinism first, or countdown indices won't cover all call sites) |
| An OOM-tested engine with optional caches or best-effort hash resizes | [DS-07: Scope benign optional allocations separately from fatal OOMs](#ds-07-scope-benign-optional-allocations-separately-from-fatal-ooms) | You abort on all OOMs (default Rust `alloc` panic/abort behavior) and do not recover from allocation failure |
| A transactional pager or write buffer that caches dirty pages across syscalls | [DS-08: Poison the handle into an explicit error state after I/O failure so dirty cache is never reused](#ds-08-poison-the-handle-into-an-explicit-error-state-after-io-failure-so-dirty-cache-is-never-reused) | Operations are stateless and idempotent with no mutable in-memory cache that can diverge from disk |

---

## Cross-Language → Rust Bridge Entries

### DS-01: Phase-gate heap allocation (`init → static → deinit`) to assert zero runtime allocs

**Use when / Invariant**
- Building a high-reliability data plane (ledger, consensus replica, trading engine, packet forwarder) where tail latency and OOM immunity require pre-allocating all pools, queues, and buffers at startup.
- **Invariant:** After initialization finishes, **zero** heap allocations, reallocations, or frees occur on the steady-state hot path; any accidental allocation fails loudly in tests/CI immediately.

**Source mechanism (pinned — Zig / `tigerbeetle/tigerbeetle`)**
- `Observed`: [`src/static_allocator.zig:L14-L82`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/static_allocator.zig#L14-L82): `StaticAllocator` wraps a `parent_allocator` with a 3-state machine: `.init` → `.static` → `.deinit`.
- `Observed`: `transition_from_init_to_static()` ([L36-L39](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/static_allocator.zig#L36-L39)) locks the allocator. In `.static`, `alloc`, `resize`, `remap`, and `free` all hit `assert(self.state == .init)` (or `.deinit` for `free`), immediately crashing the process/test on any stray runtime allocation.
- `Observed`: `free()` ([L76-L82](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/static_allocator.zig#L76-L82)) is allowed during `.init` (so `errdefer` cleanup works) and transitions to `.deinit` ("Once you start freeing, you don't stop").

**Rust translation (`Recommended` — illustrative snippet)**
Because Rust's stable `std` uses a single `#[global_allocator]` rather than Zig's explicit per-call `Allocator` parameter, wrap `std::alloc::System` in a phase-gated `GlobalAlloc` (or use `assert_no_alloc` in tests) with an `AtomicU8` state.

```rust
use std::alloc::{GlobalAlloc, Layout, System};
use std::sync::atomic::{AtomicU8, Ordering};

const PHASE_INIT: u8 = 0;
const PHASE_STATIC: u8 = 1;
const PHASE_DEINIT: u8 = 2;

pub struct PhaseGatedAlloc {
    phase: AtomicU8,
}

impl PhaseGatedAlloc {
    pub const fn new() -> Self { Self { phase: AtomicU8::new(PHASE_INIT) } }
    pub fn enter_static(&self) {
        assert_eq!(self.phase.swap(PHASE_STATIC, Ordering::SeqCst), PHASE_INIT);
    }
    pub fn enter_deinit(&self) {
        assert_eq!(self.phase.swap(PHASE_DEINIT, Ordering::SeqCst), PHASE_STATIC);
    }
}

unsafe impl GlobalAlloc for PhaseGatedAlloc {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        assert_eq!(self.phase.load(Ordering::Acquire), PHASE_INIT, "heap alloc during static phase");
        unsafe { System.alloc(layout) }
    }
    unsafe fn realloc(&self, ptr: *mut u8, layout: Layout, new_size: usize) -> *mut u8 {
        assert_eq!(self.phase.load(Ordering::Acquire), PHASE_INIT, "heap realloc during static phase");
        unsafe { System.realloc(ptr, layout, new_size) }
    }
    unsafe fn dealloc(&self, ptr: *mut u8, layout: Layout) {
        let p = self.phase.load(Ordering::Acquire);
        assert!(p == PHASE_INIT || p == PHASE_DEINIT, "heap dealloc during static phase");
        unsafe { System.dealloc(ptr, layout) }
    }
}
```

**Where Rust pushes back**
- **Process-global scope:** `#[global_allocator]` affects *every* thread in the process (including the Rust test harness, logging formatters, and panic backtrace capture!). Inside `alloc`, calling `panic!()` may itself allocate formatting buffers and recurse—production guards should abort or use thread-local gating during `cargo test` (`--test-threads=1`).
- **No stable `Allocator` trait on `std::collections` yet:** Unlike Zig, you cannot easily pass a scoped `StaticAllocator` to `Vec` or `HashMap` on stable Rust without fixed-capacity crates (`heapless`, `arrayvec`) or pre-sized `Vec::with_capacity` + `debug_assert_eq!(v.capacity(), fixed_cap)`.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Calling `Vec::with_capacity(N)` at startup and *assuming* nothing allocates later—one stray `format!()`, `to_string()`, or `HashMap` resize silently reintroduces heap allocation.
- **Flip condition:** In ordinary HTTP/CRUD services where request payloads vary widely and bounded load-shedding (Axis #1 `MB-01`) protects RSS, a global static-phase lock is counterproductive; reserve it for deterministic core state machines and hot data planes.

**Discriminating check**
- `Proposed` (dedicated integration test binary with `#[global_allocator]`): Pre-allocate the state machine, call `ALLOC.enter_static()`, execute 10,000 state-machine ticks, then call `ALLOC.enter_deinit()`. Any hidden `Vec::push` growth or `String` formatting immediately fails the test.

---

### DS-02: Inject a simulated clock separating monotonic ticks from drifting/jumping wall time

**Use when / Invariant**
- Testing consensus heartbeats, lease expirations, retry backoff, or timestamp-ordered ledgers where real `Instant::now()` makes tests slow and flaky and hides NTP clock-jump bugs.
- **Invariant:** Monotonic time advances strictly by deterministic discrete ticks (`ticks * tick_duration`), while simulated wall-clock (`realtime`) can independently exhibit linear drift, periodic skew, or discontinuous step jumps—reproducible from a single PRNG seed.

**Source mechanism (pinned — Zig / `tigerbeetle/tigerbeetle`)**
- `Observed`: [`src/stdx/time.zig:L143-L270`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/stdx/time.zig#L143-L270): `TimeSim` exposes the same `Time` vtable interface (`monotonic() -> Instant`, `realtime() -> InstantUnix`) as the OS clock.
- `Observed`: `TimeSim::offset()` ([L229-L258](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/stdx/time.zig#L229-L258)) supports four adversarial clock-skew profiles: `.linear` (`A * x + B` drift), `.periodic` (sinusoidal NTP oscillation), `.step` (discontinuous wall-clock jump at tick `B`), and `.non_ideal` (noisy phase + seeded PRNG jitter).
- `Observed`: `TimeSim::tick()` ([L260-L269](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/stdx/time.zig#L260-L269)) advances `monotonic` deterministically (`ticks * tick_duration`) and computes `realtime = realtime_epoch + monotonic - offset(ticks)`.

**Rust translation (`Recommended` — illustrative snippet)**
Never call `std::time::Instant::now()` or `SystemTime::now()` inside your L1 core state machine. Inject a `Clock` trait returning distinct newtypes (`MonotonicNs` vs `UnixNs`) so wall-clock and monotonic timestamps can never be mixed at compile time.

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub struct MonotonicNs(pub u64);

#[derive(Clone, Copy, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub struct UnixNs(pub u64);

pub trait Clock: Send + Sync {
    fn monotonic(&self) -> MonotonicNs;
    fn realtime(&self) -> UnixNs;
}

pub enum SkewProfile {
    Linear { drift_per_tick_ns: i64, initial_offset_ns: i64 },
    Step { jump_at_tick: u64, jump_ns: i64 },
}

pub struct SimClock {
    ticks: u64,
    tick_ns: u64,
    epoch_ns: u64,
    skew: SkewProfile,
}

impl SimClock {
    pub fn tick(&mut self) { self.ticks += 1; }
    fn offset_ns(&self) -> i64 {
        match self.skew {
            SkewProfile::Linear { drift_per_tick_ns, initial_offset_ns } => {
                (self.ticks as i64) * drift_per_tick_ns + initial_offset_ns
            }
            SkewProfile::Step { jump_at_tick, jump_ns } => {
                if self.ticks > jump_at_tick { jump_ns } else { 0 }
            }
        }
    }
}

impl Clock for SimClock {
    fn monotonic(&self) -> MonotonicNs { MonotonicNs(self.ticks * self.tick_ns) }
    fn realtime(&self) -> UnixNs {
        let base = (self.epoch_ns + self.ticks * self.tick_ns) as i64;
        let adjusted = base - self.offset_ns();
        assert!(adjusted >= 0);
        UnixNs(adjusted as u64)
    }
}
```

**Where Rust pushes back**
- **`tokio::time::pause()` only mocks monotonic time:** Tokio's built-in `test-util` paused clock advances `tokio::time::Instant` deterministically, **not** `std::time::SystemTime` and does not simulate per-node clock skew or backward NTP jumps across simulated replicas. For multi-node DST, you must inject your own `Clock` trait (or pass `now: MonotonicNs` into `step()`).
- Passing `&dyn Clock` vs generic `C: Clock` trades binary size for zero-cost monomorphization; for a cold heartbeat check `&dyn Clock` is plenty, whereas hot inner loops prefer passing `now: MonotonicNs` as a plain `u64` value.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Calling `SystemTime::now()` to measure elapsed lease durations (breaks on backward NTP `.step` jumps!) or calling `tokio::time::sleep(Duration::from_secs(5))` in unit tests (slow, non-deterministic).
- **Flip condition:** If a binary is a thin CLI wrapper that only logs wall timestamps and has no timeout/lease state machine, injecting a `Clock` trait everywhere adds ceremony without test value.

**Discriminating check**
- `Proposed` (unit test with `SimClock` + `SkewProfile::Step`): Configure a backward wall-clock jump of `-3600s` at tick 100 while a 10s lease is active. Assert the lease still expires at the exact monotonic tick (not 3,610s later), whereas a `SystemTime`-based implementation stalls.

---

### DS-03: Corrupt pending in-flight write sectors on simulated crash `reset()`

**Use when / Invariant**
- Verifying that a WAL, superblock, or page-based storage engine recovers cleanly from sudden power loss while writes are still in flight (before `fsync` completes).
- **Invariant:** Any sector targeted by an unacknowledged in-flight write at the moment of power loss may be torn/corrupted on disk after reboot; recovery must detect corruption (via checksums/headers) and either roll back or repair from a valid copy—never silently serve corrupted bytes.

**Source mechanism (pinned — Zig / `tigerbeetle/tigerbeetle`)**
- `Observed`: [`src/testing/storage.zig:L271-L291`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L271-L291): `Storage::reset()` simulates a replica crash/power loss.
- `Observed`: Rather than cleanly draining or cleanly discarding `storage.writes`, `reset()` pops every pending write and—with probability `crash_fault_probability`—selects a random sector within `[write.offset, write.offset + write.buffer.len)` and calls `storage.fault_sector(write.zone, sector)` ([L277-L284](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L277-L284)). It then drops all pending reads and next-tick callbacks.

**Rust translation (`Recommended` — illustrative snippet)**
Model your simulated block device with an explicit `pending_writes` queue (writes only become durable on `sync()` / completion) and a `crash_power_loss(&mut self, rng: &mut SmallRng)` method that randomly applies, drops, or sector-corrupts every un-synced write.

```rust
use rand::Rng;

const SECTOR_SIZE: usize = 512;

pub struct PendingWrite {
    pub offset: usize,
    pub data: Vec<u8>,
}

pub struct SimDisk {
    pub durable: Vec<u8>,
    pub pending: Vec<PendingWrite>,
    pub crash_corrupt_prob: f64,
}

impl SimDisk {
    pub fn write(&mut self, offset: usize, data: &[u8]) {
        self.pending.push(PendingWrite { offset, data: data.to_vec() });
    }

    pub fn fsync(&mut self) {
        for w in self.pending.drain(..) {
            self.durable[w.offset..w.offset + w.data.len()].copy_from_slice(&w.data);
        }
    }

    /// Simulate power loss: pending writes may be lost, partially applied, or torn!
    pub fn crash_power_loss(&mut self, rng: &mut impl Rng) {
        for w in self.pending.drain(..) {
            if rng.gen_bool(self.crash_corrupt_prob) {
                let sector_count = (w.data.len() + SECTOR_SIZE - 1) / SECTOR_SIZE;
                let bad_sector = rng.gen_range(0..sector_count);
                let start = w.offset + bad_sector * SECTOR_SIZE;
                let end = (start + SECTOR_SIZE).min(w.offset + w.data.len());
                rng.fill(&mut self.durable[start..end]); // Torn/garbage sector
            }
        }
    }
}
```

**Where Rust pushes back**
- Real OS `File::write_all` writes into the kernel page cache synchronously from Rust's perspective, making it easy to forget that data is *not* durable until `sync_data()` / `sync_all()`. Wrapping file I/O behind a `BlockDevice` trait (`write` + `fsync`) forces every durability boundary to be explicit in code.
- Testing directory-entry durability (`fsync` on parent directory after `rename`) requires modeling a simulated filesystem metadata layer in addition to raw block writes.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Testing crash recovery by simply dropping the `Database` struct and reopening the file after clean `write_all()` calls. That never tests torn sectors, reordered un-synced writes, or missing `fsync` barriers.
- **Flip condition:** If your application only writes whole immutable files via temp-file + `sync_all` + atomic `rename`, test missing-sync / partial-temp-file cleanup rather than sub-file sector tearing.

**Discriminating check**
- `Tests read`: TigerBeetle's [`src/vsr/replica_test.zig:L75-L182`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/vsr/replica_test.zig#L75-L182) (`Cluster: recovery: WAL prepare corruption` / `WAL header corruption`).
- `Proposed` (`proptest` with `SimDisk`): Run random `write` / `fsync` / `crash_power_loss` / `recover` sequences seeded by `u64`; assert every acknowledged commit survives `crash_power_loss`, while any unacknowledged torn write is cleanly rejected by checksum verification on `recover()`.

---

### DS-04: Constrain injected faults with a recoverability atlas (`faults_max = quorum - 1`)

**Use when / Invariant**
- Fuzzing a replicated storage or consensus cluster with disk corruption (bit-flips, misdirected writes, read faults).
- **Invariant:** For every logical chunk/block/WAL sector across the cluster, at most `faults_max = replication_quorum - 1` replicas are eligible to corrupt that chunk—guaranteeing at least one healthy copy exists for repair, and never corrupting *every* chunk on a single replica.

**Source mechanism (pinned — Zig / `tigerbeetle/tigerbeetle`)**
- `Observed`: [`src/testing/storage.zig:L1018-L1110`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L1018-L1110): `ClusterFaultAtlas::init()` pre-computes per-replica bitsets (`faulty_wal_header_sectors`, `faulty_client_reply_slots`, `faulty_grid_blocks`) using the simulation PRNG.
- `Observed`: It computes `faults_max = quorums.replication - 1` ([L1076-L1081](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L1076-L1081)) and, for each chunk index, marks at most `faults_max` randomly chosen replicas as fault-eligible ([L1092-L1106](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L1092-L1106)), explicitly skipping a replica if marking it would corrupt all of its chunks ([L1096-L1104](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L1096-L1104)).
- `Observed`: When `replica_count == 1`, non-crash WAL and grid faults are asserted disabled ([L1042-L1049](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/storage.zig#L1042-L1049)) because no peer exists to repair from.

**Rust translation (`Recommended` — illustrative snippet)**
Generate an immutable `FaultAtlas` from the simulation seed at cluster startup and share `Arc<FaultAtlas>` with every replica's `SimDisk`. Each replica checks `atlas.can_fault(replica_id, block_id)` before injecting a read/write/misdirect fault.

```rust
use rand::Rng;

pub struct FaultAtlas {
    /// faulty[replica_idx][block_idx] == true means this replica may fault this block.
    faulty: Vec<Vec<bool>>,
}

impl FaultAtlas {
    pub fn new(replica_count: usize, block_count: usize, rng: &mut impl Rng) -> Self {
        let quorum = (replica_count / 2) + 1;
        let faults_max = quorum - 1;
        let mut faulty = vec![vec![false; block_count]; replica_count];

        if faults_max > 0 {
            for block in 0..block_count {
                let mut marked = 0;
                while marked < faults_max {
                    let r = rng.gen_range(0..replica_count);
                    if !faulty[r][block] {
                        faulty[r][block] = true;
                        marked += 1;
                    }
                }
            }
        }
        Self { faulty }
    }

    pub fn can_fault(&self, replica: usize, block: usize) -> bool {
        self.faulty[replica][block]
    }
}
```

**Where Rust pushes back**
- For huge simulated disks (`block_count` in millions), `Vec<Vec<bool>>` wastes 8x RAM compared to Zig's `DynamicBitSetUnmanaged`; use `fixedbitset::FixedBitSet` or `bitvec` so the atlas stays tiny in L2/L3 cache during multi-million-tick VOPR runs.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Injecting independent `p = 1%` disk corruption on every replica without coordination. Across 100,000 blocks in a 3-node cluster, `p²` collisions will inevitably corrupt the *same* block on 2–3 replicas, creating false-positive test failures that train engineers to ignore fuzzer crashes.
- **Flip condition:** When specifically testing **unrecoverable** fault handling (e.g., verifying that quorum-wide corruption halts safely with an operator alert instead of serving corrupt data), invert the atlas to intentionally corrupt `>= quorum` copies.

**Discriminating check**
- `Proposed` (unit test on `FaultAtlas`): For `replica_count in [1, 3, 5, 7]` and 1,000 blocks, assert that for every block `b`, `count(r where atlas.can_fault(r, b)) <= (replica_count / 2)` (so at least a majority of replicas remain uncorruptible for every block).

---

### DS-05: Drive all network links from a single-threaded seeded priority queue

**Use when / Invariant**
- Testing distributed consensus, replication, or gossip protocols against symmetric/asymmetric partitions, packet loss, reordering, duplication/replay, and temporary link clogs.
- **Invariant:** Every network event (send, delay, clog, partition flip, drop, replay, deliver) is scheduled by a single deterministic PRNG seed on one thread, so any failure discovered after 10 million ticks reproduces 100% identically from `--seed <u64>`.

**Source mechanism (pinned — Zig / `tigerbeetle/tigerbeetle`)**
- `Observed`: [`src/testing/packet_simulator.zig:L13-L120`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/packet_simulator.zig#L13-L120): `PacketSimulatorType` models every directed `(source, target)` `Path` as a `Link` holding a min-heap `PriorityQueueType(LinkPacket, ready_at)` ([L95-L116](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/packet_simulator.zig#L95-L116)).
- `Observed`: Each `Link` supports command-level `LinkFilter` drop rules (`filter`), `record` filters for deterministic replay, bounded `path_maximum_capacity` (dropping random packets when congested), `clogged_till` bursts, and `PartitionMode` (`.uniform_size`, `.uniform_partition`, `.isolate_single`) with `.symmetric` or `.asymmetric` cuts ([L28-L80](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/packet_simulator.zig#L28-L80)).
- `Observed`: Combined with `StorageChecker` ([`src/testing/cluster/storage_checker.zig:L55-L124`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/testing/cluster/storage_checker.zig#L55-L124)), the single-threaded driver can pause at any tick and assert global cross-replica storage/checkpoint convergence without distributed-clock ambiguity.

**Rust translation (`Recommended` — illustrative snippet)**
Use a `BinaryHeap<Reverse<ScheduledPacket<P>>>` keyed by `(deliver_at_tick, seq_tiebreaker)` (the monotonic `seq` tiebreaker guarantees deterministic ordering even when two packets share the same tick!)—or adopt `turmoil` when simulating async `tokio::net` services.

```rust
use std::cmp::Reverse;
use std::collections::{BinaryHeap, HashSet};
use rand::Rng;

#[derive(Eq, PartialEq)]
struct Scheduled<P> {
    deliver_at: u64,
    seq: u64, // Tie-breaker so BinaryHeap pop order is 100% deterministic
    from: usize,
    to: usize,
    packet: P,
}

impl<P: Eq> Ord for Scheduled<P> {
    fn cmp(&self, other: &Self) -> std::cmp::Ordering {
        (self.deliver_at, self.seq).cmp(&(other.deliver_at, other.seq))
    }
}
impl<P: Eq> PartialOrd for Scheduled<P> {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> { Some(self.cmp(other)) }
}

pub struct SimNetwork<P: Eq + Clone> {
    now: u64,
    next_seq: u64,
    queue: BinaryHeap<Reverse<Scheduled<P>>>,
    cut_links: HashSet<(usize, usize)>, // Directed (from, to) supports asymmetric partitions!
    drop_prob: f64,
    replay_prob: f64,
}

impl<P: Eq + Clone> SimNetwork<P> {
    pub fn send(&mut self, from: usize, to: usize, packet: P, rng: &mut impl Rng) {
        if self.cut_links.contains(&(from, to)) || rng.gen_bool(self.drop_prob) {
            return;
        }
        let delay = rng.gen_range(1..=10);
        let copies = if rng.gen_bool(self.replay_prob) { 2 } else { 1 };
        for _ in 0..copies {
            self.next_seq += 1;
            self.queue.push(Reverse(Scheduled {
                deliver_at: self.now + delay,
                seq: self.next_seq,
                from, to, packet: packet.clone(),
            }));
        }
    }
}
```

**Where Rust pushes back**
- **`HashMap` / `HashSet` iteration order is randomized by default (`RandomState`):** Even on a single thread with a seeded PRNG, iterating over `std::collections::HashMap` inside your simulated cluster breaks seed determinism! Use `BTreeMap` / `BTreeSet` (or `HashMap` with a fixed-seed hasher) everywhere inside the simulator and L1 state machine.
- If your code is already deeply coupled to `tokio::net::TcpStream`, extracting an L1 `step(event)` state machine takes upfront refactoring; `turmoil` bridges that gap for Tokio-native code, though a pure synchronous `SimNetwork` is 10–50x faster per simulated hour.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Spawning Docker containers or `tokio::spawn` tasks with real `sleep()` calls to test partitions—bugs take minutes to hit and cannot be reproduced from a single seed.
- **Flip condition:** Keep a small real-socket loopback test suite for TLS handshakes, OS `SO_REUSEADDR`, epoll/kqueue edge cases, and kernel TCP backpressure that an in-memory packet simulator abstracts away.

**Discriminating check**
- `Tests read`: TigerBeetle's asymmetric partition suite in [`src/vsr/replica_test.zig:L391-L543`](https://github.com/tigerbeetle/tigerbeetle/blob/72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44/src/vsr/replica_test.zig#L391-L543) (symmetric, send-only, receive-only, and client-primary cuts).
- `Proposed` (determinism check): Run the same `SimNetwork` workload twice with `seed = 42` for 50,000 ticks and assert byte-for-byte identical final state hashes and event logs; flip one `BTreeMap` to `HashMap` and watch the determinism check catch the drift immediately.

---

### DS-06: Run exhaustive countdown fault injection (`iFail = 1, 2, 3, …`) across every I/O boundary

**Use when / Invariant**
- Hardening a database, WAL, index, or config-persistence layer where *any* single `read`, `write`, `sync`, `truncate`, or `lock` syscall failing with `EIO` or `ENOSPC` must leave on-disk state consistent and free of leaked locks/file descriptors.
- **Invariant:** For a deterministic operation executing `N` syscalls, systematically failing the `k`-th syscall for **every** `k in 1..=N` (both transient single-shot and persistent failures) produces either a clean error + intact prior state or a clean commit—zero corruption, zero panics, zero leaks.

**Source mechanism (pinned — C / `sqlite/sqlite`)**
- `Observed`: [`test/malloc_common.tcl:L121-L157`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/test/malloc_common.tcl#L121-L157) & [`L339-L384`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/test/malloc_common.tcl#L339-L384): `do_faultsim_test` / `do_one_faultsim_test` runs a tight loop `for {set iFail 1} {!$stop} {incr iFail}`, restoring a clean snapshot (`-prep`), arming the fault injector to fire on call `#iFail`, executing `-body`, and verifying database integrity in `-test` until `iFail` exceeds the total number of calls (`nfail == 0`).
- `Observed`: [`src/test_vfs.c:L368-L454`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/test_vfs.c#L368-L454): `Testvfs` wraps the real `sqlite3_vfs` and intercepts `xWrite` (`tvfsWrite`), `xTruncate` (`tvfsTruncate`), `xSync` (`tvfsSync`), etc., injecting `SQLITE_FULL` (`tvfsInjectFullerr`) or `SQLITE_IOERR` (`tvfsInjectIoerr`) when the countdown hits zero.

**Rust translation (`Recommended` — illustrative snippet)**
Wrap your `Storage` trait in a `CountdownFaultStorage<S>` decorator with an `AtomicUsize` countdown and a `persistent: bool` flag, then drive it in an exhaustive `for fail_at in 1..` loop.

```rust
use std::io;
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};

pub trait Storage {
    fn read_at(&self, off: u64, buf: &mut [u8]) -> io::Result<()>;
    fn write_at(&self, off: u64, data: &[u8]) -> io::Result<()>;
    fn sync(&self) -> io::Result<()>;
}

pub struct CountdownFaultStorage<S> {
    inner: S,
    fail_at: AtomicUsize,      // 1-based call index to fail (0 = disabled)
    calls: AtomicUsize,
    injected: AtomicBool,
    persistent: bool,          // true = keep failing after fail_at; false = single-shot
}

impl<S: Storage> CountdownFaultStorage<S> {
    fn maybe_fail(&self) -> io::Result<()> {
        let n = self.calls.fetch_add(1, Ordering::SeqCst) + 1;
        let target = self.fail_at.load(Ordering::SeqCst);
        if target > 0 && (n == target || (self.persistent && n > target)) {
            self.injected.store(true, Ordering::SeqCst);
            return Err(io::Error::new(io::ErrorKind::Other, "injected EIO"));
        }
        Ok(())
    }
}

impl<S: Storage> Storage for CountdownFaultStorage<S> {
    fn read_at(&self, off: u64, buf: &mut [u8]) -> io::Result<()> {
        self.maybe_fail()?; self.inner.read_at(off, buf)
    }
    fn write_at(&self, off: u64, data: &[u8]) -> io::Result<()> {
        self.maybe_fail()?; self.inner.write_at(off, data)
    }
    fn sync(&self) -> io::Result<()> {
        self.maybe_fail()?; self.inner.sync()
    }
}

// Exhaustive test driver:
// for k in 1.. {
//     let store = CountdownFaultStorage::new(snapshot.clone(), k, persistent);
//     let res = run_transaction(&store);
//     assert_db_integrity_check(&store.inner); // Must ALWAYS pass!
//     if !store.injected.load(Ordering::SeqCst) { break; }
// }
```

**Where Rust pushes back**
- Exhaustive `1..=N` testing is `O(N)` trials per test case. If `snapshot.clone()` hits real disk files (`fs::copy`), a 500-syscall test takes seconds; keep an in-memory `SimDisk` backend implementing the same `Storage` trait so 500 trials run in milliseconds.
- `Drop` implementations that ignore `io::Result` (`let _ = self.flush();`) can hide cleanup failures during persistent fault injection; test both `persistent = false` (transient glitch) and `persistent = true` (disk permanently gone) so error-handling cleanup paths are also fault-injected!

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Writing 2–3 hand-picked mock tests ("fail on open", "fail on first write") and assuming all other error paths work. Bugs almost always hide on the *second* write, the rollback `write`, or the `sync` right after a header update.
- **Flip condition:** If an operation spans millions of syscalls (bulk load), exhaustive `1..=N` is too slow—use exhaustive countdown for unit-level transactions and seeded random fault injection (DS-03 / DS-05) for long workloads.

**Discriminating check**
- `Tests read`: SQLite's [`test/malloc_common.tcl:L339-L384`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/test/malloc_common.tcl#L339-L384) (`do_one_faultsim_test`) and [`src/test_vfs.c:L368-L454`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/test_vfs.c#L368-L454).
- `Proposed` (unit test): Run the `1..=N` countdown loop over a multi-page transaction + recovery check with both `persistent = false` and `persistent = true`, asserting `integrity_check()` passes on every single `k`.

---

### DS-07: Scope benign optional allocations separately from fatal OOMs

**Use when / Invariant**
- Testing fallible allocation (`try_reserve`) or budgeted memory pools (Axis #1 `MB-05`/`MB-06`) under exhaustive fault injection, where some allocations are *optional optimizations* (cache warm-up, hash-table resize, prefetch) and others are *mandatory*.
- **Invariant:** Failing a *benign* allocation must let the operation **succeed** via its fallback path without corrupting state; failing a *non-benign* allocation must return a clean `OutOfMemory` error—never a silent partial mutation.

**Source mechanism (pinned — C / `sqlite/sqlite`)**
- `Observed`: [`src/fault.c:L13-L85`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/fault.c#L13-L85): SQLite explicitly pairs `sqlite3BeginBenignMalloc()` and `sqlite3EndBenignMalloc()` around optional allocations (such as resizing an internal hash table or growing a lookaside cache).
- `Observed`: When the OOM fault-injection harness injects a failure inside a benign region, it knows the operation is *allowed* to return `SQLITE_OK` (graceful degradation) rather than requiring `SQLITE_NOMEM`—while still verifying no memory leak or invariant violation occurred.

**Rust translation (`Recommended` — illustrative snippet)**
In Rust, instead of global begin/end hooks that can drift out of sync on `?` early returns, encode benign vs required directly in the **method signature** of your fallible budget/allocator wrapper (or an RAII `BenignGuard`).

```rust
pub enum AllocKind { Required, Benign }

pub struct FaultInjectingBudget { /* countdown + benign counter */ }

impl FaultInjectingBudget {
    /// Mandatory allocation: failure aborts the operation with OutOfMemory.
    pub fn try_alloc_required(&self, bytes: usize) -> Result<Vec<u8>, ()> {
        self.check_fault(AllocKind::Required)?;
        let mut v = Vec::new();
        v.try_reserve_exact(bytes).map_err(|_| ())?;
        Ok(v)
    }

    /// Optional optimization (e.g., prefetch or hash resize): caller MUST have a fallback.
    pub fn try_alloc_benign(&self, bytes: usize) -> Option<Vec<u8>> {
        self.check_fault(AllocKind::Benign).ok()?;
        let mut v = Vec::new();
        v.try_reserve_exact(bytes).ok()?;
        Some(v)
    }

    fn check_fault(&self, _kind: AllocKind) -> Result<(), ()> { Ok(()) }
}
```

**Where Rust pushes back**
- Standard Rust `Vec::push` / `Box::new` **aborts** on global OOM rather than returning `Err`. Fallible allocation on stable Rust requires `Vec::try_reserve` / `Box::try_new` (nightly) or a custom budgeted pool (`MemoryPool::try_reserve`). That actually makes benign vs required *easier* to enforce at compile time because optional paths explicitly call `try_reserve().ok()` and ignore failure!

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Asserting `assert!(res.is_err())` on *every* injected allocation failure in a fault-sim test (which breaks legitimate best-effort caches/prefetches), OR silently swallowing errors on *required* allocations.
- **Flip condition:** If your service uses standard abort-on-OOM and relies on process/cgroups limits plus startup pre-allocation (DS-01), skip OOM fault injection and focus your countdown harness on I/O and network errors (DS-06).

**Discriminating check**
- `Tests read`: SQLite's `sqlite3BeginBenignMalloc` / `sqlite3EndBenignMalloc` contract in [`src/fault.c:L13-L85`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/fault.c#L13-L85).
- `Proposed` (unit test): Inject a fault into an optional read-ahead/resize call (`try_alloc_benign`) and assert the query still returns the exact expected result; inject a fault into a required allocation (`try_alloc_required`) and assert it returns `Err(OutOfMemory)` with zero leaked reservations.

---

### DS-08: Poison the handle into an explicit error state after I/O failure so dirty cache is never reused

**Use when / Invariant**
- Building a transactional pager, WAL writer, or cached storage engine where an `EIO` or `ENOSPC` mid-write or mid-rollback leaves in-memory dirty pages potentially out of sync with disk.
- **Invariant:** Once an unrecoverable I/O or disk-full error hits a write transaction, the pager transitions into a sticky `Error(rc)` state that rejects all further reads/writes until the cache is discarded and recovered from disk—never silently serving stale or half-rolled-back pages.

**Source mechanism (pinned — C / `sqlite/sqlite`)**
- `Observed`: [`src/pager.c:L2006-L2020`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/pager.c#L2006-L2020): `pager_error(Pager *pPager, int rc)` checks `if (rc2 == SQLITE_FULL || rc2 == SQLITE_IOERR)`, records `pPager->errCode = rc`, transitions `pPager->eState = PAGER_ERROR`, and swaps the page-getter function pointer (`setGetterMethod(pPager)`) so subsequent page fetches immediately return the latched error instead of reading poisoned cache pages.

**Rust translation (`Recommended` — illustrative snippet)**
Model the pager's lifecycle as a Rust `enum` where `Poisoned(io::ErrorKind)` **moves/drops the dirty page cache** on transition, making it structurally impossible to read or flush poisoned pages without explicitly calling `recover_from_disk()`.

```rust
use std::io;

struct ActivePager {
    // Dirty & clean cached pages live ONLY inside ActivePager
    dirty_pages: Vec<(u64, Vec<u8>)>,
}

enum PagerState {
    Active(ActivePager),
    Poisoned(io::ErrorKind), // Cache dropped on entry; cannot be accidentally read!
}

pub struct Pager {
    state: PagerState,
}

impl Pager {
    pub fn write_page(&mut self, page_id: u64, data: Vec<u8>) -> io::Result<()> {
        let PagerState::Active(active) = &mut self.state else {
            return Err(io::Error::new(self.poison_kind(), "pager poisoned; reopen/recover required"));
        };
        if let Err(e) = flush_if_needed(active, page_id, &data) {
            // Sticky poison: drops `dirty_pages` immediately so stale state cannot leak!
            self.state = PagerState::Poisoned(e.kind());
            return Err(e);
        }
        Ok(())
    }

    fn poison_kind(&self) -> io::ErrorKind {
        match self.state {
            PagerState::Poisoned(k) => k,
            PagerState::Active(_) => unreachable!(),
        }
    }
}

fn flush_if_needed(_active: &mut ActivePager, _id: u64, _data: &[u8]) -> io::Result<()> { Ok(()) }
```

**Where Rust pushes back**
- Moving `ActivePager` out of `&mut self.state` requires `std::mem::replace(&mut self.state, PagerState::Poisoned(...))` when a transition needs ownership of the old state (e.g., to extract a file handle for closing). The upside is **panic safety**: if a panic unwinds mid-transition, the pager is *already* in `Poisoned` rather than half-mutated!
- Unlike C's `setGetterMethod` function-pointer swap, Rust's `enum` adds a branch on every `get_page` call—negligible in practice (the branch predictor predicts `Active` 99.9999% of the time), and vastly safer than raw function pointers.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Returning `Err(e)` from `flush()` while leaving `self.dirty_pages` intact and `self.state` usable, so the next caller on the same connection reads uncommitted/corrupted pages from RAM or retries `commit()` with a broken journal.
- **Flip condition:** For stateless, read-only, or pure append-only handles with no mutable in-memory dirty cache (e.g., a raw `pread` reader), transient I/O errors do not poison in-memory state and can be retried directly.

**Discriminating check**
- `Tests read`: SQLite's `pager_error` contract in [`src/pager.c:L2006-L2020`](https://github.com/sqlite/sqlite/blob/acfc08509d16b1c8cc6923e72add62ca889cdc24/src/pager.c#L2006-L2020).
- `Proposed` (fault-injection unit test): Inject an `EIO` mid-flush using `CountdownFaultStorage` (DS-06), ignore the error on the caller side, and attempt a subsequent `read_page()` and `write_page()` on the same `Pager` handle. Assert both return the latched poison error rather than returning dirty cached bytes.

---

## Provenance & Coverage Ledger

### Pinned Repositories & Graph Scope

| Repository | Language | Pinned Commit SHA | License | `codebase-memory-mcp` Graph Scope |
|---|---|---|---|---|
| `tigerbeetle/tigerbeetle` | Zig | `72ae1fad4d036eaeb93ca1f00e5ab2e0df737d44` | Apache-2.0 | 15,432 nodes / 97,312 edges (4 partial parses in `.cs`/`.css`/`.ps1`; 0 in Zig) |
| `sqlite/sqlite` | C | `acfc08509d16b1c8cc6923e72add62ca889cdc24` | Public Domain | 28,171 nodes / 135,543 edges (partial parses in `.tcl`/autosetup; 0 in inspected C files) |

### Inspected Paths (Direct Source Confirmation)
- **`tigerbeetle/tigerbeetle`:**
  - `src/static_allocator.zig` (L1–L82)
  - `src/stdx/time.zig` (L140–L279)
  - `src/testing/storage.zig` (L1–L140, L271–L345, L1018–L1112)
  - `src/testing/packet_simulator.zig` (L1–L120)
  - `src/testing/cluster/storage_checker.zig` (L55–L124)
  - `src/vsr/replica_test.zig` (graph-indexed test inventory + line ranges L75–L182, L391–L543)
- **`sqlite/sqlite`:**
  - `src/fault.c` (L1–L87)
  - `src/test_vfs.c` (L365–L454)
  - `src/pager.c` (L2005–L2074)
  - `test/malloc_common.tcl` (L120–L169, L315–L384)

### What Remains Unexamined (Honest Boundaries)
- **TigerBeetle:** `src/vopr.zig` main simulation loop and workload swarm generator (`StateChecker` linearizability oracle), `src/testing/storage.zig` misdirected-write and sector-read corruption helpers (`L500-L1017`), and `src/stdx/prng.zig` distribution helpers.
- **SQLite:** `src/mem5.c` / `src/malloc.c` (`sqlite3_config(SQLITE_CONFIG_HEAP)` static buffer allocator), `src/test_malloc.c` (exact OOM countdown hooks), and `src/wal.c` crash-recovery paths (deferred to Axis #3: Crash-Safe Storage & Recovery).
- **Execution status:** Documentation-only experiment (`Tests read` where cited; `Tests run: 0` in this pass; all Rust bridge checks are labeled `Proposed`).
