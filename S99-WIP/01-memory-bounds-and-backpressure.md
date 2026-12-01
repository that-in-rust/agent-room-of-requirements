# Memory Bounds & Backpressure: Cross-Language → Rust Infrastructure Field Guide

> **Experiment (`S99-WIP` / Axis #1):** Battle-tested memory-bound, spilling, admission-control, and buffer-ownership mechanisms mined from **Go** (`open-telemetry/opentelemetry-collector`), **C++** (`duckdb/duckdb`), and **Rust** (`tokio-rs/bytes`), translated into idiomatic Rust with honest friction notes and discriminating verification checks.
>
> **Evidence discipline:** Every source claim is anchored to a pinned commit SHA and verified directly in local shallow clones after graph-guided discovery with `codebase-memory-mcp`. Claims are explicitly labeled `Observed` (verified in source), `Inferred` (design principle derived from source), `Recommended` (Rust translation), and `Tests read` / `Tests run` / `Proposed`.

---

## Quick Decision Index

| When building… | Decision handle | Use the alternative when… |
|---|---|---|
| A bounded async queue carrying variable-size batches or payloads | [MB-01: Hold byte-weighted capacity until consumer completion (`onDone`), not dequeue](#mb-01-hold-byte-weighted-capacity-until-consumer-completion-ondone-not-dequeue) | Payloads are fixed-size tiny structs and worker concurrency is bounded separately (`tokio::sync::mpsc::channel(N)` suffices) |
| A blocking `Offer` / `acquire` path with caller timeouts or cancellation | [MB-02: Never let a cancelled waiter steal a capacity wakeup](#mb-02-never-let-a-cancelled-waiter-steal-a-capacity-wakeup) | Producers fail fast (`try_acquire` / load-shed) and never park waiting for space |
| A request-response queue where callers may time out while queued | [MB-03: O(1) tombstone abandonment before handoff, commit-point wait after handoff](#mb-03-o1-tombstone-abandonment-before-handoff-commit-point-wait-after-handoff) | Delivery is fire-and-forget (`wait_for_result == false`) or downstream effects are strictly idempotent and cheap to discard |
| A buffer pool or cache where data may outlive its resident RAM | [MB-04: Separate logical block ownership from RAII RAM pins (`BufferHandle`)](#mb-04-separate-logical-block-ownership-from-raii-ram-pins-bufferhandle) | The entire working set fits comfortably in RAM and spilling/reloading is not required |
| An allocator or cache evicting cold pages to satisfy a new allocation | [MB-05: Reserve first, evict to headroom with same-size buffer handoff, roll back on failure](#mb-05-reserve-first-evict-to-headroom-with-same-size-buffer-handoff-roll-back-on-failure) | Pages are uniform and managed by the OS page cache (`mmap` / `pread`) without strict user-space byte caps |
| Concurrent heavy operators (hash agg, sort, join) sharing one process RAM budget | [MB-06: Arbitrate per-operator budgets dynamically with a floor, headroom cap, and spill trigger](#mb-06-arbitrate-per-operator-budgets-dynamically-with-a-floor-headroom-cap-and-spill-trigger) | Only one operator runs at a time or operators cannot spill incrementally and must fail fast at a static cap |
| Spill-to-disk temporary storage under host disk constraints | [MB-07: Enforce a lock-free CAS scratch-disk quota before writing temp blocks](#mb-07-enforce-a-lock-free-cas-scratch-disk-quota-before-writing-temp-blocks) | Spill files live on a dedicated, isolated volume where OS `ENOSPC` cannot affect WAL/metadata or co-located services |
| Frame decoders / proxies extracting small long-lived keys from large network buffers | [MB-08: Copy small long-lived fields out of large refcounted `Bytes` slabs](#mb-08-copy-small-long-lived-fields-out-of-large-refcounted-bytes-slabs) | Slices share the same short request lifetime as the parent frame (zero-copy `Bytes::slice` wins) |
| Streaming read/parse buffers (`BytesMut`) consuming prefixes in a loop | [MB-09: Reclaim consumed prefix capacity in place only when amortized (`offset >= len`) and uniquely owned](#mb-09-reclaim-consumed-prefix-capacity-in-place-only-when-amortized-offset--len-and-uniquely-owned) | Frames are always split off and held concurrently by downstream tasks (reclaim fails; use a bounded buffer pool or copy) |

---

## Cross-Language → Rust Bridge Entries

### MB-01: Hold byte-weighted capacity until consumer completion (`onDone`), not dequeue

**Use when / Invariant**
- Building a bounded in-memory queue for telemetry batches, RPC payloads, or write-ahead chunks where item sizes vary by orders of magnitude and downstream export/flush is slower than dequeue.
- **Invariant:** `bytes_queued + bytes_in_flight <= capacity`, and no single payload larger than `capacity` can deadlock a blocking producer.

**Source mechanism (pinned — Go / `open-telemetry/opentelemetry-collector`)**
- `Observed`: [`memory_queue.go:L61-L75`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L61-L75) measures each element via `mq.sizer.Sizeof(el)` and immediately rejects `elSize > mq.cap` with `errSizeTooLarge` so an oversized request never blocks forever.
- `Observed`: [`memory_queue.go:L131-L159`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L131-L159) charges `mq.size += elSize` under `mq.mu` (blocking on `hasMoreSpace.Wait(ctx)` when `blockOnOverflow` is true, or returning `ErrQueueIsFull`).
- `Observed`: [`memory_queue.go:L164-L206`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L164-L206) deliberately does **not** decrement `mq.size` in `Read()`. Capacity is freed only in `onDone()` (`mq.freeCapacity(bd)`), after the consumer finishes processing and unrefs the payload.
- `Observed`: [`memory_queue.go:L149-L153`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L149-L153) strips caller cancellation (`context.WithoutCancel(ctx)`) when `waitForResult == false` so HTTP/gRPC handler return does not cancel queued async work.

**Rust translation (`Recommended` — illustrative snippet)**
Use `tokio::sync::Semaphore` with `acquire_many_owned(weight)` and attach the `OwnedSemaphorePermit` directly to the queued envelope so Rust's RAII `Drop` guarantees capacity is released **only when the consumer drops the envelope after finishing** (even on early error or task panic).

```rust
use std::sync::Arc;
use tokio::sync::{mpsc, OwnedSemaphorePermit, Semaphore};

pub struct SizedEnvelope<T> {
    pub payload: T,
    _permit: OwnedSemaphorePermit, // Dropped only after consumer finishes (or on error/panic)
}

pub struct ByteBoundedQueue<T> {
    cap: u32,
    permits: Arc<Semaphore>,
    tx: mpsc::UnboundedSender<SizedEnvelope<T>>, // Semaphore bounds memory, not channel slot count
}

#[derive(Debug)]
pub enum OfferError { TooLarge, Full, Closed }

impl<T> ByteBoundedQueue<T> {
    pub async fn offer_blocking(&self, payload: T, bytes: u32) -> Result<(), OfferError> {
        if bytes == 0 { return Ok(()); }
        if bytes > self.cap { return Err(OfferError::TooLarge); }
        let permit = self.permits.clone().acquire_many_owned(bytes).await
            .map_err(|_| OfferError::Closed)?;
        self.tx.send(SizedEnvelope { payload, _permit: permit })
            .map_err(|_| OfferError::Closed)
    }

    pub fn try_offer(&self, payload: T, bytes: u32) -> Result<(), OfferError> {
        if bytes == 0 { return Ok(()); }
        if bytes > self.cap { return Err(OfferError::TooLarge); }
        let permit = self.permits.clone().try_acquire_many_owned(bytes)
            .map_err(|_| OfferError::Full)?;
        self.tx.send(SizedEnvelope { payload, _permit: permit })
            .map_err(|_| OfferError::Closed)
    }
}
```

**Where Rust pushes back**
- `tokio::sync::Semaphore` permits are `u32` (max `Semaphore::MAX_PERMITS`, platform-dependent), so byte budgets above a few GiB must be scaled (e.g., KiB or 64-byte quanta rounded up) to avoid overflow.
- `acquire_many_owned` is FIFO-fair in Tokio, which prevents starvation of large batches but can cause head-of-line blocking behind one huge batch waiting for permits; small batches behind it must wait even if enough permits exist for them.
- Moving `_permit` into `SizedEnvelope` makes forgetting `onDone()` impossible (stronger than Go's manual `done.OnDone(err)`), **unless** a consumer accidentally drops the envelope *before* finishing async I/O.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** `tokio::sync::mpsc::channel(1024)` alone for variable-size telemetry/RPC batches. It counts *messages*, not bytes, and frees a slot on `rx.recv()`—allowing `1024 + num_workers` arbitrarily huge payloads to spike RSS simultaneously.
- **Flip condition:** Use plain `mpsc::channel(N)` when every item is a fixed-size small struct (e.g., 64 B control events) and worker count `W` is small and bounded; the extra semaphore atomic ops buy nothing.

**Discriminating check**
- `Proposed` (`proptest` + deterministic Tokio runtime): Generate variable-size payloads in `[1..=cap*2]` with a consumer that sleeps `50ms` after `recv()` before dropping the envelope. Assert (a) `bytes > cap` returns `OfferError::TooLarge` immediately without hanging, and (b) at every poll point `queued_bytes + in_flight_bytes <= cap` (which a dequeue-releasing channel violates by `W * max_payload`).

---

### MB-02: Never let a cancelled waiter steal a capacity wakeup

**Use when / Invariant**
- Implementing custom bounded queues, byte-budget pools, or async condition variables where multiple producers block waiting for space and any individual producer can time out or cancel.
- **Invariant:** If waiter A cancels concurrently with a consumer freeing space, live waiter B is guaranteed to be woken; no wakeup token is lost (deadlocking B) and no extra token leaks to block the signaling consumer.

**Source mechanism (pinned — Go / `open-telemetry/opentelemetry-collector`)**
- `Observed`: [`cond.go:L15-L66`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/cond.go#L15-L66) implements a `context.Context`-aware condition variable (`cond`) using a buffered `chan struct{}` of size `runtime.NumCPU()` plus a `waiting` counter under `c.L`.
- `Observed`: In `Wait(ctx)` ([`cond.go:L46-L66`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/cond.go#L46-L66)), when `<-ctx.Done()` fires, the waiter re-acquires `c.L`: if `c.waiting == 0`, a signal was already sent for nobody else so it drains `<-c.ch`; otherwise it decrements `c.waiting--` and leaves the signal in `c.ch` for a live waiter.
- `Observed`: In `Signal()` ([`cond.go:L28-L43`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/cond.go#L28-L43)), if the channel buffer is full, it temporarily unlocks `c.L` before blocking on `c.ch <- struct{}{}` so cancelled waiters waiting to acquire `c.L` can drain slots instead of deadlocking.

**Rust translation (`Recommended` — illustrative snippet)**
Prefer `tokio::sync::Semaphore` (which is cancellation-safe across `drop` of `Acquire` futures and automatically forwards permits to the next waiter) over hand-rolled `Notify` + `Mutex` loops. If you *must* use `tokio::sync::Notify` around a custom predicate (e.g., non-FIFO byte sizing), use a **drop guard** that re-notifies if the waiter was notified before being dropped.

```rust
use std::sync::Arc;
use tokio::sync::Notify;

// Preferred: tokio::sync::Semaphore::acquire_many_owned is already cancel-safe:
// dropping the Acquire future before completion returns/forwards permits to the next waiter.

// Only if hand-rolling a custom condition loop with tokio::sync::Notify:
async fn wait_for_space(notify: &Arc<Notify>, mut has_space: impl FnMut() -> bool) {
    loop {
        // Register the waiter BEFORE checking the predicate to avoid missed wakeups.
        let notified = notify.notified();
        tokio::pin!(notified);
        notified.as_mut().enable();

        if has_space() {
            return;
        }
        // NOTE: If this future is dropped *after* Notify::notify_one() consumed a permit
        // into `notified` but before it is polled, Tokio's `Notified::drop` automatically
        // forwards the permit to another waiter (Notify::notify_one is cancel-safe).
        notified.await;
    }
}
```

**Where Rust pushes back**
- Async cancellation in Rust is *implicit* (dropping a `Future` at any `.await`), unlike Go's explicit `<-ctx.Done()` branch. Any custom `Mutex` + `VecDeque<oneshot::Sender<()>>` waiter queue **will** lose wakeups on `tokio::select!` cancellation unless you explicitly handle `Drop` on the waiting future or check `tx.send(()).is_err()` in a loop until a live receiver accepts the token.
- Calling `notify.notified().await` *without* `enable()` before checking the predicate is a classic missed-wakeup race.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Storing `oneshot::Sender<()>` waiters in a queue and popping one on `free_capacity()` without looping on `Err` when the waiter future was already dropped (`let _ = waiters.pop_front().map(|tx| tx.send(()));`). That drops the wakeup on the floor and hangs live producers.
- **Flip condition:** If your queue is non-blocking (`block_on_overflow == false`) and immediately load-sheds with `429` / `ErrQueueIsFull`, there are no parked waiters at all—skip the condition machinery completely.

**Discriminating check**
- `Tests read`: [`cond_test.go:L272-L367`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/cond_test.go#L272-L367) (`TestBlockedOfferCancellationDoesNotConsumeCapacityNotification`) uses Go's deterministic `testing/synctest` and a lock barrier to cancel 2 blocked offers simultaneously with 2 `OnDone` calls and asserts the 2 live offers still succeed.
- `Proposed` (`loom` test): Model 2 cancelling waiters + 1 live waiter + 1 signaling consumer under `loom::model` on any custom waiter queue; verify the live waiter never deadlocks under any interleaving of `Drop` and `signal`.

---

### MB-03: O(1) tombstone abandonment before handoff, commit-point wait after handoff

**Use when / Invariant**
- Building a `wait_for_result` bounded queue (e.g., write-batching proxy, group-commit WAL, synchronous telemetry ingestion) where callers wait for downstream delivery and may cancel while queued.
- **Invariant:** (1) Cancelling a still-queued request immediately reclaims its byte capacity in O(1) without scanning a linked list or `VecDeque`; (2) once a consumer has popped the request (`!queued`), the caller cannot falsely report `Cancelled` for data that is already being exported/committed.

**Source mechanism (pinned — Go / `open-telemetry/opentelemetry-collector`)**
- `Observed`: [`memory_queue.go:L90-L123`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L90-L123): When `<-ctx.Done()` fires in `Offer`, it calls `mq.abandon(n, done)`. Under `mq.mu`, if `n.queued` is still true, it sets `n.abandoned = true` and calls `mq.freeCapacity(bd)` immediately in O(1), leaving the node in the queue for `Read()` to skip ([`memory_queue.go:L173-L175`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L173-L175)).
- `Observed`: If `!n.queued` (a consumer already popped it), `abandon` returns `false`, and `Offer` blocks on `<-done.ch` ([`memory_queue.go:L102-L104`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L102-L104)) to report the true delivery outcome rather than lying about a cancellation.

**Rust translation (`Recommended` — illustrative snippet)**
Model the queued entry's handoff state with an explicit atomic/mutex state transition (`Queued → Abandoned | Taken`), and hold the `OwnedSemaphorePermit` inside `Option<OwnedSemaphorePermit>` so `abandon()` drops the permit immediately in O(1) while `take()` moves it to the consumer.

```rust
use std::sync::{Arc, Mutex};
use tokio::sync::{oneshot, OwnedSemaphorePermit};

enum SlotState<T> {
    Queued { payload: T, permit: OwnedSemaphorePermit, reply: oneshot::Sender<Result<(), String>> },
    Abandoned,
    Taken,
}

pub struct QueueSlot<T>(Arc<Mutex<SlotState<T>>>);

impl<T> QueueSlot<T> {
    /// O(1) cancel: frees payload + semaphore permit immediately if still queued.
    /// Returns `true` if abandoned before consumer handoff; `false` if already taken.
    pub fn try_abandon(&self) -> bool {
        let mut guard = self.0.lock().unwrap();
        if matches!(*guard, SlotState::Queued { .. }) {
            // Replacing drops payload and OwnedSemaphorePermit immediately!
            *guard = SlotState::Abandoned;
            true
        } else {
            false
        }
    }

    /// Consumer pops slots in FIFO order and skips `Abandoned` tombstones.
    pub fn try_take(&self) -> Option<(T, OwnedSemaphorePermit, oneshot::Sender<Result<(), String>>)> {
        let mut guard = self.0.lock().unwrap();
        match std::mem::replace(&mut *guard, SlotState::Taken) {
            SlotState::Queued { payload, permit, reply } => Some((payload, permit, reply)),
            SlotState::Abandoned => { *guard = SlotState::Abandoned; None }
            SlotState::Taken => None,
        }
    }
}
```

**Where Rust pushes back**
- Because Rust has no `async Drop`, if a caller cancels via `tokio::select!` by dropping the `offer()` future, `Drop` can synchronously call `slot.try_abandon()` (great for O(1) capacity release!), **but** `Drop` cannot `.await` the `oneshot::Receiver` to wait for the true outcome after handoff. To preserve OTel's commit-point semantics ("wait for true outcome if already taken"), you must take an explicit `CancellationToken` parameter instead of relying on dropping the future.
- Tombstoned `Arc<Mutex<SlotState<T>>>` shells still occupy ~32–48 B in the queue `VecDeque` until the consumer drains past them, so pathological cancel storms should still cap total slot count (not just payload bytes).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Ignoring cancellation on queued items (holding dead payloads and blocking live producers until the consumer eventually reaches them), OR scanning a `VecDeque` linearly (`O(n)`) under a global mutex on every timeout.
- **Flip condition:** If the queue is fire-and-forget (`wait_for_result == false`), skip tombstoning and `oneshot` channels completely—once accepted, the queue owns delivery.

**Discriminating check**
- `Tests read`: [`async_queue_test.go:L164-L204`](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/async_queue_test.go#L164-L204) (`TestAsyncMemoryWaitForResultQueueCancelledNotConsumed`) verifies a cancelled queued item is never delivered to the consumer and frees capacity.
- `Proposed` (`proptest` / unit test): Fill queue to `cap`, cancel queued item #2 before consumer pops it, assert producer #3 is admitted immediately *before* consumer finishes item #1, and assert consumer receives `#1` then `#3` (never `#2`).

---

### MB-04: Separate logical block ownership from RAII RAM pins (`BufferHandle`)

**Use when / Invariant**
- Building a storage engine, columnar query operator, or disk-backed cache where an operator must *own* gigabytes of intermediate state (hash table partitions, sort runs) across a query while keeping only a small bounded subset pinned in RAM at any instant.
- **Invariant:** A block's bytes cannot be evicted while any reader holds a pin, and the moment the last pin drops, the block automatically returns to the eviction queue—never leaked by an early return or error path.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`buffer_handle.cpp:L12-L42`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_handle.cpp#L12-L42): `BufferHandle` is a move-only RAII pin holding a `shared_ptr<BlockHandle>` and a pointer to the resident `FileBuffer`. Its destructor (`~BufferHandle()`) unconditionally calls `Destroy()`, which invokes `Unpin(handle)`.
- `Observed`: [`standard_buffer_manager.cpp:L475-L501`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L475-L501): `Unpin` first tries a lock-free atomic decrement (`TryDecrementPinnedReaders()`). Only when the reader count reaches 0 does it lock the block and either enqueue it onto `buffer_pool.AddToEvictionQueue(...)` or `Unload()` it immediately, then runs `PurgeQueue(*handle)` **outside** the block lock.

**Rust translation (`Recommended` — illustrative snippet)**
Separate `BlockHandle` (cheap, cloneable logical ID that may be on disk or in RAM) from `PinGuard` (non-`Clone` RAII token giving `&[u8]` access and returning the block to the eviction queue on `Drop`).

```rust
use std::sync::{Arc, atomic::{AtomicUsize, Ordering}};

pub struct BlockHandle {
    id: u64,
    readers: AtomicUsize, // Lock-free fast path for concurrent pins/unpins
    pool: Arc<BufferPool>,
}

pub struct PinGuard {
    handle: Arc<BlockHandle>,
    // Raw slice or Arc-backed buffer guaranteed resident while `readers > 0`
    bytes: Arc<[u8]>,
}

impl PinGuard {
    pub fn as_slice(&self) -> &[u8] { &self.bytes }
}

impl Drop for PinGuard {
    fn drop(&mut self) {
        // Lock-free fast path: if other readers remain, avoid taking any lock.
        let prev = self.handle.readers.fetch_sub(1, Ordering::AcqRel);
        if prev == 1 {
            // Last reader dropped: enqueue for eviction (and purge outside block lock).
            self.handle.pool.mark_evictable(&self.handle);
        }
    }
}
```

**Where Rust pushes back**
- **Self-referential temptation:** If you try to store both `PinGuard` and a `&[u8]` slice borrowing from it in the same operator struct, the borrow checker rejects it. Store `PinGuard` (or `Arc<[u8]>` + guard) and project `&[u8]` on demand in methods, rather than caching borrowed slices.
- **No `async Drop`:** `Drop::drop` must be synchronous and non-blocking; it can push the block ID onto an eviction queue or lock-free ring, never flush dirty pages asynchronously inside `Drop`. Any spill I/O must happen in the evictor or explicit async flush path.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Storing `Vec<u8>` or `Arc<[u8]>` directly in operator state (merging logical ownership with RAM residency) so the buffer pool cannot evict cold partitions under memory pressure, OR requiring manual `pool.unpin(id)` calls that leak pins on `?` early returns.
- **Flip condition:** If the entire dataset is guaranteed smaller than process RAM (e.g., an embedded config cache < 10 MiB), plain `Arc<[u8]>` with LRU eviction is simpler and avoids pin-counting overhead.

**Discriminating check**
- `Tests read`: DuckDB's `StandardBufferManager::Unpin` invariants (`VerifyZeroReaders`, [`standard_buffer_manager.cpp:L483-L494`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L483-L494)).
- `Proposed` (`loom` + fault-injection unit test): (1) Under `loom`, run concurrent `pin()` and `drop(PinGuard)` across 2 threads and assert a block is never unloaded while any `PinGuard` is alive and is always enqueued once readers hit 0. (2) Force an early `?` error mid-operator and assert `pinned_count == 0` afterward.

---

### MB-05: Reserve first, evict to headroom with same-size buffer handoff, roll back on failure

**Use when / Invariant**
- Allocating new blocks/pages from a strict user-space memory pool where concurrent threads may race to allocate right at the memory ceiling.
- **Invariant:** `used_memory + reserved_memory <= memory_limit` after admission; if eviction cannot free enough unpinned blocks, the failed reservation is rolled back to `0` so it never leaks phantom usage.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`buffer_pool.cpp:L419-L472`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L419-L472): `BufferPool::EvictBlocksInternal` creates a `TempBufferPoolReservation r(tag, *this, extra_memory)` **first** (accounting for the requested bytes up front).
- `Observed`: If `used_memory <= memory_limit`, it succeeds immediately; otherwise it iterates unloadable blocks in tiered eviction queues (`queues`, then falling back to `EvictObjectCacheEntries` at [`buffer_pool.cpp:L430`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L430)).
- `Observed`: If an evictable block has the exact same `AllocSize() == extra_memory`, DuckDB calls `handle->UnloadAndTakeBlock(lock, context)` ([`buffer_pool.cpp:L446-L451`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L446-L451)) to reuse its backing allocation directly without hitting `malloc`/`free`.
- `Observed`: If eviction fails (`!found`), it calls `r.Resize(0)` ([`buffer_pool.cpp:L465-L466`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L465-L466)) before returning failure.

**Rust translation (`Recommended` — illustrative snippet)**
Represent the reservation as an RAII `MemoryReservation` struct whose `Drop` automatically subtracts its remaining bytes from the pool's atomic counter—making rollback on failure or panic automatic.

```rust
use std::sync::{Arc, atomic::{AtomicUsize, Ordering}};

pub struct MemoryReservation {
    pool: Arc<MemoryPool>,
    bytes: usize,
}

impl MemoryReservation {
    /// Transfer reservation into a long-lived allocation without double-freeing.
    pub fn commit(mut self) -> usize {
        let n = self.bytes;
        self.bytes = 0;
        n
    }
}

impl Drop for MemoryReservation {
    fn drop(&mut self) {
        if self.bytes > 0 {
            self.pool.used.fetch_sub(self.bytes, Ordering::AcqRel);
        }
    }
}

pub struct MemoryPool {
    used: AtomicUsize,
    limit: usize,
}

impl MemoryPool {
    pub fn reserve_or_evict(
        self: &Arc<Self>,
        bytes: usize,
        mut evict_one: impl FnMut(usize) -> Option<Option<Vec<u8>>>, // Some(Some(buf)) = direct reuse
    ) -> Result<(MemoryReservation, Option<Vec<u8>>), ()> {
        // Reserve up front; if we return Err(()), Drop rolls back `bytes` automatically!
        self.used.fetch_add(bytes, Ordering::AcqRel);
        let res = MemoryReservation { pool: Arc::clone(self), bytes };

        while self.used.load(Ordering::Acquire) > self.limit {
            match evict_one(bytes) {
                Some(Some(reused_buf)) => return Ok((res, Some(reused_buf))),
                Some(None) => continue, // Evicted a different-size block; re-check headroom
                None => return Err(()), // All blocks pinned -> `res` drops and rolls back!
            }
        }
        Ok((res, None))
    }
}
```

**Where Rust pushes back**
- Because `reserve_or_evict` temporarily adds `bytes` *before* evicting, `used` can transiently exceed `limit` during the eviction loop (`overshoot` by concurrent threads reserving at once). If you require a *hard* never-exceed invariant rather than eventual headroom, you must serialize or CAS-bound the reservation step (at the cost of higher contention).
- Returning a reused `Vec<u8>` avoids allocator churn, but if the buffer contains sensitive/tenant data you must zero or overwrite it (`buf.clear()`) before handing it to another caller.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Check-then-allocate (`if used + bytes <= limit { allocate(); used += bytes; }`) where N concurrent threads all pass the check simultaneously and blow past `limit` by `N * bytes`, OR manually subtracting on error paths where a panic leaks the reservation forever.
- **Flip condition:** If your process relies on the OS page cache (`pread`/`mmap`) and does not enforce a strict in-process byte cap, let the kernel manage page reclamation instead of maintaining a user-space eviction queue.

**Discriminating check**
- `Proposed` (multi-threaded stress test + Miri): Spawn 8 threads requesting random block sizes against a tight `limit` where half the blocks are pinned. Assert (a) when all blocks are pinned, `reserve_or_evict` returns `Err` and `pool.used` returns to the exact pinned sum (zero leaked reservations), and (b) same-size evictions reuse the buffer pointer (`reused_buf.as_ptr() == evicted_ptr`).

---

### MB-06: Arbitrate per-operator budgets dynamically with a floor, headroom cap, and spill trigger

**Use when / Invariant**
- Running multiple concurrent memory-intensive operators (hash aggregations, sorts, joins, compaction merges) inside one process memory limit where static per-query limits either waste 80% of RAM (when 1 query runs) or OOM (when 20 queries run concurrently).
- **Invariant:** Every active operator is guaranteed at least `lower_bound = min(min_reservation, remaining_size)` so it can make forward progress, while no single operator can monopolize more than `MAXIMUM_FREE_MEMORY_RATIO * free_memory` or `query_max_memory`; when total demand exceeds `memory_limit`, reservations shrink cleanly to trigger spilling.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`temporary_memory_manager.cpp:L105-L159`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L105-L159): Each spillable operator registers a RAII `TemporaryMemoryState` (whose destructor calls `Unregister(*this)` at [`temporary_memory_manager.cpp:L19-L21`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L19-L21)).
- `Observed`: `UpdateState()` computes:
  1. `lower_bound = min(min_reservation, remaining_size)` ([L122-L123](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L122-L123));
  2. If `!has_temporary_directory`, it cannot spill, so it grants `remaining_size` ([L131-L133](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L131-L133));
  3. If other reservations + `lower_bound >= memory_limit` (overshoot), it clamps this operator to `lower_bound` ([L134-L136](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L134-L136));
  4. Otherwise `upper_bound = min(remaining_size, query_max_memory, MAXIMUM_FREE_MEMORY_RATIO * free_memory)` ([L142-L146](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L142-L146)), and if total `remaining_size > memory_limit`, it runs proportional arbitration (`ComputeReservation`) instead of handing out the full `upper_bound` ([L152](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_memory_manager.cpp#L152)).

**Rust translation (`Recommended` — illustrative snippet)**
Expose a central `MemoryArbiter` behind `Arc<Mutex<ArbiterState>>` and hand each operator an RAII `OperatorBudget` handle. Operators periodically report `remaining_need` and receive an updated `granted` byte limit; whenever `operator_used > granted`, the operator spills partitions to disk.

```rust
use std::collections::HashMap;
use std::sync::{Arc, Mutex};

struct OpEntry { min_res: usize, remaining: usize, granted: usize }

struct ArbiterInner {
    memory_limit: usize,
    query_max_memory: usize,
    max_free_ratio: f64, // e.g. 0.5–0.8
    total_granted: usize,
    total_remaining: usize,
    next_id: u64,
    ops: HashMap<u64, OpEntry>,
}

pub struct MemoryArbiter(Arc<Mutex<ArbiterInner>>);

pub struct OperatorBudget { id: u64, arbiter: Arc<Mutex<ArbiterInner>> }

impl OperatorBudget {
    pub fn update_need(&self, remaining: usize) -> usize {
        let mut s = self.arbiter.lock().unwrap();
        let old = s.ops[&self.id];
        let lower = old.min_res.min(remaining);
        let other_granted = s.total_granted - old.granted;

        let new_granted = if remaining == 0 {
            0
        } else if other_granted.saturating_add(lower) >= s.memory_limit {
            lower // Overshot: clamp to floor to force spilling
        } else {
            let free = s.memory_limit - other_granted;
            let cap = remaining
                .min(s.query_max_memory)
                .min(((free as f64) * s.max_free_ratio) as usize)
                .min(free);
            if lower >= cap { lower } else { cap } // Or proportional share when total_remaining > memory_limit
        };

        s.total_remaining = s.total_remaining - old.remaining + remaining;
        s.total_granted = other_granted + new_granted;
        if let Some(e) = s.ops.get_mut(&self.id) {
            e.remaining = remaining;
            e.granted = new_granted;
        }
        new_granted
    }
}

impl Drop for OperatorBudget {
    fn drop(&mut self) {
        let mut s = self.arbiter.lock().unwrap();
        if let Some(e) = s.ops.remove(&self.id) {
            s.total_granted -= e.granted;
            s.total_remaining -= e.remaining;
        }
    }
}
```

**Where Rust pushes back**
- Cooperative arbitration only works if every heavy operator actually checks `granted` at batch boundaries and knows how to spill. Rust's standard `HashMap` / `Vec` do not automatically hook into a custom arbiter—you must either track allocations explicitly (as DataFusion's `MemoryReservation` does) or wrap collections in a budgeted container.
- A single global `Mutex<ArbiterInner>` becomes a bottleneck if called per-row; call `update_need` only on coarse chunk/partition boundaries (e.g., every 2,048 rows or 1 MiB growth).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Hard-coding `per_query_limit = total_ram / max_concurrency` (starves a single large query on an otherwise idle node) OR letting operators grow unconstrained until a global OOM error aborts all queries at once.
- **Flip condition:** If operators cannot spill incrementally (e.g., an in-memory graph algorithm), dynamic shrinking cannot free RAM—use admission control (queue or reject at entry) with a fixed worst-case reservation instead.

**Discriminating check**
- `Proposed` (`proptest` state-machine test): Drive random sequences of `register`, `update_need`, and `drop` across 1..32 operators. Assert: (1) `sum(op.granted) == arbiter.total_granted` always, (2) a lone operator gets up to `min(remaining, query_max_memory, max_free_ratio * memory_limit)`, (3) under 10x oversubscription, every operator still receives at least `lower_bound` and `total_granted` drops back to `0` once all `OperatorBudget` guards drop.

---

### MB-07: Enforce a lock-free CAS scratch-disk quota before writing temp blocks

**Use when / Invariant**
- Spilling intermediate operator state (hash partitions, sort runs, buffered uploads) to a temporary directory on shared host storage.
- **Invariant:** `size_on_disk <= max_swap_space` is enforced *before* issuing disk writes, returning an actionable quota error instead of filling the root/WAL filesystem and crashing the host.

**Source mechanism (pinned — C++ / `duckdb/duckdb`)**
- `Observed`: [`temporary_file_manager.cpp:L672-L690`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_file_manager.cpp#L672-L690): `TemporaryFileManager::IncreaseSizeOnDisk(idx_t bytes)` uses a lock-free CAS loop (`size_on_disk.compare_exchange_weak`) to check `current_size_on_disk + bytes > max_swap_space` *before* advancing the counter. If exceeded, it throws `OutOfMemoryException` naming the exact requested size, used bytes, limit, and `max_temp_directory_size` setting.
- `Observed`: [`temporary_file_manager.cpp:L658-L670`](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_file_manager.cpp#L658-L670): Lowering `max_temp_directory_size` dynamically rejects the change if `current_size_on_disk > new_limit`, keeping the invariant intact.

**Rust translation (`Recommended` — illustrative snippet)**
Use `AtomicU64::fetch_update` (Rust's ergonomic CAS loop) returning an RAII `ScratchPermit` whose `Drop` decrements `used_bytes` when the temp block/file is deleted (or if the write fails before commit).

```rust
use std::sync::{Arc, atomic::{AtomicU64, Ordering}};

pub struct ScratchQuota {
    used: AtomicU64,
    limit: AtomicU64,
}

pub struct ScratchPermit {
    quota: Arc<ScratchQuota>,
    bytes: u64,
}

#[derive(Debug)]
pub struct ScratchQuotaExceeded { pub requested: u64, pub used: u64, pub limit: u64 }

impl ScratchQuota {
    pub fn try_reserve(self: &Arc<Self>, bytes: u64) -> Result<ScratchPermit, ScratchQuotaExceeded> {
        let limit = self.limit.load(Ordering::Acquire);
        self.used
            .fetch_update(Ordering::AcqRel, Ordering::Acquire, |cur| {
                cur.checked_add(bytes).filter(|&next| next <= limit)
            })
            .map(|_| ScratchPermit { quota: Arc::clone(self), bytes })
            .map_err(|cur| ScratchQuotaExceeded { requested: bytes, used: cur, limit })
    }
}

impl Drop for ScratchPermit {
    fn drop(&mut self) {
        self.quota.used.fetch_sub(self.bytes, Ordering::AcqRel);
    }
}
```

**Where Rust pushes back**
- `ScratchPermit::drop` releases the *in-memory* byte counter immediately, so it must only be dropped **after** the underlying temp file/extent is actually unlinked or truncated—otherwise the quota counter under-reports real disk usage while deleted-but-open file descriptors still hold blocks on POSIX filesystems.
- `checked_add` is mandatory in Rust (`cur + bytes` overflows silently in release builds and could bypass the quota!).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Relying on the OS returning `ENOSPC` during `write()`—by then you have already starved co-located WAL writes, logs, or container health probes on the same mount. Also avoid `load()` then `fetch_add()` without CAS (TOCTOU race allows concurrent spillers to overshoot the quota).
- **Flip condition:** If spill files live on a dedicated, isolated ephemeral volume (e.g., container `emptyDir` with a Kubernetes `sizeLimit`) and no durable state shares that mount, OS-level quotas may already enforce the boundary.

**Discriminating check**
- `Proposed` (`loom` + fault-injection test): Under `loom`, run 3 threads calling `try_reserve(60)` against `limit = 100` and assert at most 1 succeeds and `used <= 100` in every interleaving. In an integration test, run a spilling aggregation with `limit = 0` and verify it returns `ScratchQuotaExceeded` without creating temp files on disk.

---

### MB-08: Copy small long-lived fields out of large refcounted `Bytes` slabs

**Use when / Invariant**
- Parsing network frames, RPC headers, or storage pages wrapped in `bytes::Bytes` where small extracted fields (session IDs, routing keys, trace IDs) outlive the enclosing megabyte-scale frame.
- **Invariant:** Long-lived metadata retains `O(field_len)` heap memory, never `O(enclosing_frame_len)`.

**Source mechanism (pinned — Rust / `tokio-rs/bytes`)**
- `Observed`: [`src/bytes.rs:L373-L386`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L373-L386): `Bytes::slice()` is `O(1)` because it calls `self.clone()`—incrementing the atomic refcount on the **entire** backing allocation—and adjusts only `ret.ptr` and `ret.len`. Only empty slices (`end == begin`) detach from the backing allocation (`Bytes::new_empty_with_ptr`).
- `Observed`: [`src/bytes.rs:L347-L349`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L347-L349): `Bytes::copy_from_slice(data)` allocates a fresh right-sized `Vec<u8>` (`data.to_vec().into()`), completely detaching the new `Bytes` from the parent slab.

**Rust translation (`Recommended` — illustrative snippet)**
```rust
use bytes::Bytes;

/// Safe for short-lived request processing (same lifetime as `frame`):
fn zero_copy_body(frame: &Bytes, body_start: usize) -> Bytes {
    frame.slice(body_start..)
}

/// Required when storing a small key in a long-lived cache/session map:
fn detach_long_lived_key(frame: &Bytes, key_range: std::ops::Range<usize>) -> Bytes {
    Bytes::copy_from_slice(&frame[key_range]) // Or `Box<[u8]>` / `CompactString`
}
```

**Where Rust pushes back**
- Nothing in Rust's type system distinguishes a "detached" `Bytes` from a "32-byte view pinning an 8 MiB backing buffer"—both have the exact same type `Bytes`. Code review and explicit boundary types (e.g., `struct SessionKey(Box<[u8]>)` or `SmallString`) are the only way to enforce detachment at compile time.
- Copying every field indiscriminately defeats zero-copy I/O on hot proxies; only detach when the extracted value escapes the parent frame's lifetime (caches, registries, error logs, connection tables).

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Storing `frame.slice(0..32)` inside a long-lived `HashMap<Bytes, ConnectionState>` or LRU cache. Ten thousand 32-byte keys from 1 MiB frames silently pin **10 GiB** of dead frame payloads.
- **Flip condition:** Keep `Bytes::slice()` when the sub-slices are consumed and dropped within the same request/pipeline stage as the parent frame (e.g., HTTP header + body forwarding in Hyper/Tower).

**Discriminating check**
- `Tests read`: [`tests/test_bytes.rs:L122-L143`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_bytes.rs#L122-L143) verifies `slice` sharing semantics; see also S06's [`tokio-rs--bytes.md`](../S06-language-techstack-references/tokio-rs--bytes.md) retention check.
- `Proposed` (custom global allocator or tracking `Vec` test): Allocate an 8 MiB `Bytes`, extract a 32-byte key via `slice` vs `copy_from_slice`, drop the 8 MiB handle, and assert via a counting allocator (`cap` / custom `GlobalAlloc`) that live heap bytes drop to ~32 B for `copy_from_slice` while remaining ~8 MiB for `slice`.

---

### MB-09: Reclaim consumed prefix capacity in place only when amortized (`offset >= len`) and uniquely owned

**Use when / Invariant**
- Building a streaming framed decoder (`BytesMut` read buffer) that repeatedly reads bytes into the tail and consumes complete frames from the front (`split_to` / `advance`).
- **Invariant:** Steady-state streaming neither leaks/grows the buffer unboundedly nor degrades to `O(n²)` `memmove` thrashing when a small prefix is consumed in front of a large unread tail.

**Source mechanism (pinned — Rust / `tokio-rs/bytes`)**
- `Observed`: [`src/bytes_mut.rs:L631-L693`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes_mut.rs#L631-L693): For uniquely owned `KIND_VEC` buffers, `reserve_inner` reclaims front space via `ptr::copy_nonoverlapping` **only** when `self.capacity() - self.len() + off >= additional && off >= self.len()`. The `off >= self.len()` guard guarantees (a) non-overlapping copy and (b) amortized `O(1)` shifting (at least half the buffer was consumed before shifting).
- `Observed`: [`src/bytes_mut.rs:L695-L745`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes_mut.rs#L695-L745): For `KIND_ARC` buffers (created after `split_to` / `split` promoted the buffer to refcounted sharing), `reserve_inner` checks `(*shared).is_unique()` first. Once all previously split-off `Bytes`/`BytesMut` frames have been dropped, it reclaims the full backing `Vec` capacity in place—again requiring `offset >= len` before copying—avoiding a brand-new heap allocation!

**Rust translation (`Recommended` — illustrative snippet)**
```rust
use bytes::{Buf, Bytes, BytesMut};

/// Streaming decoder loop designed to trigger BytesMut's unique-owner reclaim:
fn decode_frames(read_buf: &mut BytesMut, mut on_frame: impl FnMut(Bytes)) {
    while let Some(frame_len) = peek_frame_len(read_buf) {
        // Split off the frame and process it synchronously (or drop it before next reserve).
        let frame = read_buf.split_to(frame_len).freeze();
        on_frame(frame);
        // If `on_frame` dropped `frame`, `read_buf` is unique again; the next
        // `read_buf.reserve(4096)` reclaims the original backing Vec with 0 allocations!
    }
    // Optional explicit non-allocating check before growing:
    if !read_buf.try_reclaim(4096) {
        read_buf.reserve(4096);
    }
}

fn peek_frame_len(_buf: &BytesMut) -> Option<usize> { None }
```

**Where Rust pushes back**
- **One lingering split breaks zero-alloc reclaim:** If `on_frame` queues `frame` into a slow downstream channel, `(*shared).is_unique()` stays `false` when the reader calls `reserve()`, forcing `BytesMut` to abandon the shared slab and allocate a brand-new `Vec`. In high-throughput async servers with deep downstream queues, `BytesMut` reclaim rarely fires unless frames are processed/copied quickly or capped.
- `BytesMut::try_reclaim` returns `bool` without allocating—useful for hard-capped buffers where you want to apply backpressure (`Poll::Pending`) instead of growing the buffer past a ceiling.

**Avoid (anti-pattern) & Flip condition**
- **Avoid:** Calling `buf.drain(..n)` on a `Vec<u8>` after every tiny 16-byte header while 64 KiB of payload sits behind it (`O(n²)` `memmove` on every frame), OR assuming `BytesMut::split_to` is always allocation-free when downstream tasks hold frames across multiple reads.
- **Flip condition:** If frames are routinely buffered in downstream queues across many read cycles (so `is_unique()` is almost always `false`), size your read buffer to a fixed chunk (e.g., 64 KiB) or use a bounded slab pool instead of relying on `BytesMut` in-place reclaim.

**Discriminating check**
- `Tests read`: [`tests/test_bytes.rs:L1443-L1510`](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_bytes.rs#L1443-L1510) (`try_reclaim_empty`, `try_reclaim_vec`, `try_reclaim_arc`) verifies that `try_reclaim` fails while any split clone (`x`, `y`, `z`) is still alive and succeeds immediately once the last clone drops.
- `Proposed` (Miri + counting allocator test): Run 10,000 read/split/drop cycles with `BytesMut::with_capacity(8192)` and assert `total_allocations == 1` when frames drop before `reserve()`, versus `total_allocations > 1` when 1 frame is retained across cycles.

---

## Provenance & Coverage Ledger

### Pinned Repositories & Graph Scope

| Repository | Language | Pinned Commit SHA | License | `codebase-memory-mcp` Graph Scope |
|---|---|---|---|---|
| `open-telemetry/opentelemetry-collector` | Go | `8c09350cebc1dc0b2423c637ee2b5b24f5d669bc` | Apache-2.0 | 3,123 nodes / 14,305 edges (1 partial parse: `Makefile`) |
| `duckdb/duckdb` | C++ | `793e4b02a8a9619364bd0bce9209e8abf102bc78` | MIT | 6,069 nodes / 22,657 edges (7 partial parses, none in inspected storage files) |
| `tokio-rs/bytes` | Rust | `67edc2b999d669eb4f471aff576e213dbcb58871` | MIT | 1,005 nodes / 4,802 edges (0 partial parses) |

### Inspected Paths (Direct Source Confirmation)
- **`open-telemetry/opentelemetry-collector`:**
  - `exporter/exporterhelper/internal/queue/memory_queue.go` (L1–L250)
  - `exporter/exporterhelper/internal/queue/cond.go` (L1–L66)
  - `exporter/exporterhelper/internal/queue/cond_test.go` (L270–L339)
  - `processor/memorylimiterprocessor/memorylimiter.go` (L1–L110)
- **`duckdb/duckdb`:**
  - `src/storage/buffer/buffer_handle.cpp` (L1–L54)
  - `src/storage/standard_buffer_manager.cpp` (L470–L534)
  - `src/storage/buffer/buffer_pool.cpp` (L415–L504)
  - `src/storage/temporary_memory_manager.cpp` (L1–L170)
  - `src/storage/temporary_file_manager.cpp` (L655–L699)
- **`tokio-rs/bytes`:**
  - `src/bytes.rs` (L340–L434)
  - `src/bytes_mut.rs` (L580–L769)
  - `tests/test_bytes.rs` (L1443–L1512)

### What Remains Unexamined (Honest Boundaries)
- **OpenTelemetry Collector:** `persistent_queue.go` (disk-backed WAL queue), `batch_sender` / `retry_sender` backoff coupling, and the external `go.opentelemetry.io/collector/internal/memorylimiter` module implementation of `MustRefuse()` (imported as a submodule; only the processor-side refusal boundary was read in this clone).
- **DuckDB:** `TemporaryMemoryManager::ComputeReservation` proportional formula (`temporary_memory_manager.cpp:L171-L354`), `BlockAllocator` bulk deallocation flush (`block_allocator.cpp`), and `EvictObjectCacheEntries`.
- **`tokio-rs/bytes`:** `Bytes` custom vtable implementations (`SHARED_VTABLE`, `PROMOTABLE_EVEN_VTABLE`, `STATIC_VTABLE`) and `unsplit` coalescing paths.
- **Execution status:** Documentation-only experiment (`Tests read` where cited; `Tests run: 0` in this pass; all Rust bridge checks are labeled `Proposed`).
