# Idiomatic Rust References: Patterns, Anti-Patterns & Flip Conditions

A deduplicated, decision-driven Rust field guide synthesized from production engineering practice and a 41-family Rust idiom audit. Every entry gives **when to use it, what to write, what to avoid, and the exact condition that flips the choice to an alternative**.

Language and standard-library idioms (Sections 1–12) are separated from ecosystem crate choices (Section 13), because language idioms stay durable for years while crates evolve quickly. Section 14 logs the specific bugs, hallucinated APIs, stale crates, and duplicates corrected from the source catalog.

---

## Quick Decision Index

- **Ownership & Borrowing:** [Section 1](#1-ownership-borrowing--lifetimes) — expressions, `AsRef` vs `&str`, `Cow`, `mem::take`, `Arc::make_mut`, borrow splitting, RAII guards, `OnceLock`/`LazyLock`.
- **Types, Builders & State:** [Section 2](#2-type-system-builders--state-modeling) — newtypes, typestate/ZST, empty-vs-unknown, `#[non_exhaustive]`, `From`/`TryFrom`, combinators, Rust 2024 match ergonomics, niche optimization.
- **Errors & Panics:** [Section 3](#3-error-handling--diagnostics) — `thiserror` vs opaque errors vs `anyhow`/`eyre`, `.with_context()`, `miette`, `panic = "abort"`, CLI `ExitCode`.
- **Traits & Dispatch:** [Section 4](#4-traits-generics--dispatch) — generics vs `dyn Trait`, monomorphization bloat, `dyn` upcasting, sealed traits, associated types, HRTBs/GATs, `Fn` bounds vs `fn` pointers, orphan rule.
- **Iterators & Collections:** [Section 5](#5-iterators--collections) — lazy pipelines, `impl Iterator`, owned/borrowed `IntoIterator`, `FusedIterator`/`DoubleEndedIterator`, `Vec`/`VecDeque`/`HashMap`/`BTreeMap`/`IndexMap`/`BinaryHeap`/`SmallVec`/`bitvec`.
- **Sync Concurrency & Lock-Free:** [Section 6](#6-sync-concurrency--lock-free-primitives) — `Cell`/`RefCell` vs `Mutex`/`RwLock`/`parking_lot`, `thread::scope`, `rayon`, channels & backpressure, atomic orderings, epoch reclamation.
- **Async Rust & Tokio:** [Section 7](#7-async-rust--tokio-hygiene) — `spawn_blocking`, locks across `.await`, bounded channels & `CancellationToken`, cancel-safe `select!`, `JoinSet`, `Pin`/`Unpin`, AFIT vs `async-trait`, runtime selection.
- **Memory Layout & Performance:** [Section 8](#8-memory-layout-performance--zero-cost-abstractions) — `Bytes` slice retention vs copying, `repr(...)`, DSTs/wide pointers, global allocators, LTO/PGO/inlining.
- **Unsafe & FFI:** [Section 9](#9-unsafe-rust--ffi-boundaries) — minimal unsafe surface + Miri, Stacked/Tree Borrows, `MaybeUninit`, manual `Send`/`Sync`, FFI-safe `repr(transparent)` & nullable pointers, `extern "C"` vs `"C-unwind"`.
- **Macros & Build Scripts:** [Section 10](#10-macros--build-scripts) — macro flavor selection, `$crate` hygiene, `syn`/`quote`/`syn::Error`, `build.rs` + `OUT_DIR`, `-sys` crates.
- **Testing & Verification:** [Section 11](#11-testing-verification--concurrency-models) — doctests, `proptest`, `cargo-fuzz`, `trybuild`, snapshot tests, `loom`, `cargo-llvm-cov`.
- **Workspace, APIs & Supply Chain:** [Section 12](#12-workspace-api-design-tooling--supply-chain) — workspace inheritance, additive features, MSRV, visibility/preludes, raw identifiers, `rustfmt`/`clippy`, `cargo-deny`/`audit`/`vet`.
- **Ecosystem & Production Stack (2025–2026):** [Section 13](#13-ecosystem--production-stack-choices) — `tracing`, `secrecy`, `sqlx`/`diesel`, `serde`/`postcard`, `moka`, `polars`/Arrow, RocksDB/`redb`/`fjall`/LMDB, `async-nats`/`rdkafka`/`deadpool-redis`, `no_std`/Embassy/RTIC.
- **Corrections Log:** [Section 14](#14-corrections-log-from-the-draft-catalog) — bugs, hallucinated APIs, stale crates, and duplicates removed.

---

## 1. Ownership, Borrowing & Lifetimes

### 1.1 Expression-Oriented Code
- **Use when:** Computing a value across branches or transformations.
- **Do this:** Return the final expression without a trailing semicolon; bind `let x = match ...` or `let y = if ... else ...` so variables are initialized once and stay immutable.
- **Avoid:** Declaring `let mut out = Default::default();` before an `if`/`match` just to assign inside each arm, or stray semicolons turning expressions into `()`.
- **Flip condition:** Use an explicit `mut` loop when early exits, multi-variable state updates, or error propagation make a `fold`/`try_fold` harder to read than a `for` loop.

### 1.2 Accept Slices (`&str`, `&[T]`) Before Generic `AsRef<T>`
- **Use when:** Designing public functions that only need to read string or slice data.
- **Do this:** Default to `&str`, `&[T]`, or `&Path`. When ergonomic generic acceptance (`impl AsRef<Path>`, `impl AsRef<str>`) genuinely helps callers, immediately delegate to a private non-generic inner function to avoid monomorphization bloat.
  ```rust
  pub fn load_config(path: impl AsRef<std::path::Path>) -> std::io::Result<String> {
      load_config_inner(path.as_ref())
  }
  fn load_config_inner(path: &std::path::Path) -> std::io::Result<String> {
      std::fs::read_to_string(path)
  }
  ```
- **Avoid:** Taking `&String`, `&Vec<T>`, or `&Box<T>` in parameters; putting `AsRef<T>` on deeply nested internal functions (hurts type inference and compile time).
- **Flip condition:** Take owned `String` or `Vec<T>` when the function *must* store or return ownership—then callers who already own a value avoid an extra clone.

### 1.3 Clone-on-Write (`Cow<'_, str>` / `Cow<'_, [u8]>`)
- **Use when:** Most calls can borrow input untouched, and only an edge case (escaping, normalizing, fallback) needs an owned allocation.
- **Do this:** Return or accept `Cow<'a, str>` so the common path stays zero-allocation and `.to_mut()` allocates lazily only on mutation.
- **Avoid:** Using `Cow` when data is *always* owned or *always* borrowed, or calling `.to_string()` inside hot loops before checking whether normalization is needed.
- **Flip condition:** Use plain `String` or `Arc<str>` when the lifetime parameter `'a` infects long-lived structs, async tasks, or public APIs; `Cow` adds a discriminant tag and branch on every read.

### 1.4 Take Ownership of Pending Work (`std::mem::take` / `replace`)
- **Use when:** A processing pass takes full responsibility for draining a struct's pending buffer/queue while leaving a valid empty container behind.
- **Do this:** `let batch = std::mem::take(&mut state.pending);` — moves the collection in O(1) without cloning or holding a mutable borrow on `state` while processing `batch`.
- **Avoid:** Cloning `state.pending` before clearing it, or holding `&mut state` across processing/callbacks and fighting the borrow checker.
- **Flip condition:** If an error or panic mid-batch must leave unprocessed items in `state.pending`, `mem::take` alone loses them—use an explicit requeue/commit step or process in place with an index cursor.

### 1.5 Copy-on-Write Shared Snapshots (`Arc::make_mut`)
- **Use when:** Readers hold cheap `Arc<T>` snapshots and must keep seeing their immutable version while a writer occasionally updates the state.
- **Do this:** Call `Arc::make_mut(&mut arc_val)`: mutates in place with zero allocation when `strong_count == 1`, and clones only when another reader still holds a snapshot.
- **Avoid:** Wrapping snapshot data in `Arc<Mutex<T>>` when readers do not need to see live mutations, or cloning unconditionally before mutating.
- **Flip condition:** If *every* existing reader must observe the mutation immediately, `Arc::make_mut` is the wrong abstraction—use `Arc<RwLock<T>>` or `arc_swap::ArcSwap`.

### 1.6 Borrow-Checker-Friendly Structs & Split Borrows
- **Use when:** Methods need `&mut` to one field while reading another field (E0502 borrow conflicts).
- **Do this:** Group co-mutated fields into sub-structs, pass disjoint fields to free/helper functions instead of `&mut self`, and rely on Rust's disjoint field borrows. Be aware of two-phase borrows (`vec.push(vec.len())` works for method receivers, not arbitrary nested `&mut` calls).
- **Avoid:** Reaching for `RefCell`, `Rc`, or `.clone()` just to work around a whole-`&mut self` method signature.
- **Flip condition:** Use integer indices/handles (slotmap/arena) for graphs or cyclic structures where ownership is genuinely shared or dynamic.

### 1.7 Explicit Lifetimes vs Elision
- **Use when:** Writing public APIs that return borrowed views.
- **Do this:** Rely on elision when there is one input lifetime or `&self`. Write explicit named lifetimes (`'buf`, `'conn`) when multiple inputs exist or when hiding a lifetime in a struct (`Foo<'_>`) obscures where the borrow comes from.
- **Avoid:** Returning `'static` via `Box::leak` just to silence lifetime errors, or over-annotating trivial `&self -> &T` methods.
- **Flip condition:** If callers constantly struggle to prove a borrow lives long enough (e.g., across `tokio::spawn`), switch the return type to an owned or `Arc`-backed handle.

### 1.8 OBRM / RAII Resource Guards (`Drop`)
- **Use when:** A resource (lock, temp file, metric timer, state flag, FFI handle) must be released on *every* exit path, including early `?` returns and panics.
- **Do this:** Encapsulate acquisition in a constructor and release in `impl Drop`.
- **Avoid:** Manual `acquire()` / `release()` pairs that leak on early return, or panicking inside `Drop` (causes double-panic abort during unwind).
- **Flip condition:** When cleanup itself can fail and the caller must handle the error (e.g., flushing a file or committing a DB transaction), provide an explicit `fn close(self) -> Result<(), E>` method and use `Drop` only as a best-effort fallback.

### 1.9 One-Time Initialization (`OnceLock` / `LazyLock`)
- **Use when:** Initializing process-wide constants (compiled regexes, static config) lazily and thread-safely.
- **Do this:** Prefer `std::sync::OnceLock` (since Rust 1.70) and `std::sync::LazyLock` (since Rust 1.80) over external `lazy_static` or `once_cell`.
  ```rust
  use std::sync::LazyLock;
  static DEFAULT_PORT: LazyLock<u16> = LazyLock::new(|| {
      std::env::var("PORT").ok().and_then(|s| s.parse().ok()).unwrap_or(8080)
  });
  ```
- **Avoid:** `static mut` (UB-prone), `lazy_static!` in new code, or fallible I/O inside `LazyLock` that panics permanently on transient failure.
- **Flip condition:** Pass configuration explicitly via structs/dependency injection whenever unit tests need isolated per-test state; reserve globals for truly immutable process-wide data.

---

## 2. Type System, Builders & State Modeling

### 2.1 Newtypes & Parse-Don't-Validate
- **Use when:** Domain values share a primitive representation (`UserId(i64)` vs `OrderId(i64)`, `NonEmptyString`, `Cents(i64)`).
- **Do this:** Wrap in a tuple struct with a private inner field and a fallible `parse`/`try_new` constructor so invalid values cannot exist past the boundary.
- **Avoid:** `type UserId = i64;` (type aliases do not prevent swapping arguments), or re-validating raw strings in every downstream function.
- **Flip condition:** Skip newtypes for short-lived private helpers where the extra boilerplate obscures simple math and no argument-swap risk exists.

### 2.2 Distinguish "Empty" from "Unknown"
- **Use when:** An empty collection (`Vec::is_empty()`) could mean either "authoritatively zero items" or "data not loaded / source disconnected."
- **Do this:** Model authority explicitly—`Option<Vec<T>>`, an enum (`Unknown | Authoritative(Vec<T>)`), or an explicit authority flag—before clearing caches or deleting records.
- **Avoid:** Treating `vec.is_empty()` as proof that no items exist upstream.
- **Flip condition:** Plain `Vec<T>` is fine when the producer is guaranteed authoritative and never returns partial/disconnected empty results.

### 2.3 Typestate & Zero-Sized Marker Types (ZST)
- **Use when:** A protocol or builder has strict compile-time phase ordering (`Unauthenticated` → `Authenticated`, `Draft` → `Published`).
- **Do this:** Parameterize the struct with a zero-sized marker (`PhantomData<S>`) and consume `self` on transitions so old states cannot be reused.
- **Avoid:** Putting runtime `assert!(self.is_connected)` checks in every method when transitions are statically known, or using typestate for states decided dynamically at runtime (forces awkward enum wrappers).
- **Flip condition:** Use a runtime `enum State { ... }` whenever states must live in one homogeneous collection (`Vec<Connection>`) or transitions depend on runtime network/DB events.

### 2.4 `From` / `TryFrom` for Conversions
- **Use when:** Converting between domain types infallibly (`From`) or fallibly (`TryFrom`).
- **Do this:** Implement `From`/`TryFrom` (never `Into`/`TryInto` directly—std provides the blanket impl) so `?` and generic bounds work automatically.
- **Avoid:** Returning `Result` for infallible conversions, or implementing `From` for lossy/surprising conversions (use a named method like `to_lossy_u32()` instead).
- **Flip condition:** Use explicit named constructors (`User::from_verified_jwt(...)`) when conversion carries domain semantics or multiple distinct representations exist for the same input type.

### 2.5 `Option` / `Result` Combinators vs `?`
- **Use when:** Transforming values linearly (`map`, `and_then`, `ok_or_else`, `transpose`, `flatten`).
- **Do this:** Use combinators for 1–3 step pure transforms and `transpose()` to flip `Option<Result<T, E>>` ↔ `Result<Option<T>, E>`. Use `?` for multi-step fallible control flow.
- **Avoid:** `.unwrap()`/`.expect()` in production paths, `.ok_or(expensive_alloc())` (eagerly evaluates—use `.ok_or_else(...)`), or 6-level chained closures that hide control flow.
- **Flip condition:** Use `match` or `let ... else` when multiple branches have side effects, logging, or early returns.

### 2.6 Pattern Matching, `let-else`, and Forward-Compatible `..`
- **Use when:** Destructuring enums/structs or handling refutable patterns.
- **Do this:** Use `let Some(x) = opt else { return Err(...); };` to keep the happy path unindented. Use `..` to ignore unused struct fields and explicit match arms (avoiding catch-all `_`) on local enums so adding a variant causes a compile error everywhere it must be handled. On Rust 2024, write explicit `&`/`mut` bindings when match ergonomics become ambiguous.
- **Avoid:** Catch-all `_ => {}` on internal domain enums (silently swallows new variants).
- **Flip condition:** Mark *public* library enums/structs `#[non_exhaustive]` so adding variants/fields is a SemVer-compatible minor change; callers then legitimately need `_ => ...`.

### 2.7 Niche Optimization (`NonZero*`, `NonNull`) & Uninhabited Types (`!`)
- **Use when:** Reducing struct/enum sizes in hot collections or proving a branch is impossible.
- **Do this:** Use `NonZeroU64` / `NonNull<T>` so `Option<NonZeroU64>` is 8 bytes instead of 16. Use `std::convert::Infallible` (or empty enums) as the error type for infallible generic traits.
- **Avoid:** `Option<u64>` in million-element arrays when `0` is never a valid ID.
- **Flip condition:** Do not contort domain logic with fake sentinel offsets just to save 8 bytes on cold/small structs.

### 2.8 Builder Pattern
- **Use when:** A type has 4+ optional parameters or invariants across multiple fields.
- **Do this:** Use a dedicated `FooBuilder` (consuming `self` or `&mut self`) with a final `.build() -> Result<Foo, BuildError>` that validates cross-field invariants once.
- **Avoid:** 8-argument positional constructors (`new(a, b, c, true, false, None, Some(1), 0)`).
- **Flip condition:** For plain data structs with all public fields and no invariants, `Foo { a: 1, ..Default::default() }` is simpler than a builder.

---

## 3. Error Handling & Diagnostics

### 3.1 Library Errors (`thiserror` / Opaque Structs) vs App Errors (`anyhow` / `eyre`)
- **Use when:** Deciding how errors cross crate and module boundaries.
- **Do this:**
  - **Public libraries:** Define typed error enums with `thiserror` when callers match on specific failure modes, or an **opaque error struct** (like `std::io::Error` with an `ErrorKind` enum) when you want SemVer freedom to add internal failure causes without breaking callers.
  - **Applications/CLIs/services:** Use `anyhow::Result` (or `color_eyre`/`miette` for rich terminal diagnostics) and attach operational context at every I/O boundary via `.with_context(|| format!("..."))`.
- **Avoid:** Exposing `anyhow::Error` in a public library API, swallowing the underlying `source()` error by converting to `String`, or building a 40-variant `thiserror` enum for an internal binary crate where nothing matches on variants.
- **Flip condition:** Even inside an application, use a typed `thiserror` enum for *domain/service boundaries* where callers must branch (e.g., `NotFound` → HTTP 404 vs `Conflict` → HTTP 409).

### 3.2 Panic Strategy & CLI Termination
- **Use when:** Configuring release profiles and binary exit codes.
- **Do this:** Return `std::process::ExitCode` (or `Result<(), E>`) from `main` so destructors run cleanly. Consider `panic = "abort"` in `[profile.release]` for size-constrained CLIs/embedded binaries where unwinding is unused.
- **Avoid:** Setting `panic = "abort"` in library crates (only root binaries control profiles), aborting in test profiles, or calling `std::process::exit(1)` before flushing buffers/running `Drop`.
- **Flip condition:** Keep `panic = "unwind"` in release for long-running servers that isolate per-request/per-task panics (`tokio::spawn` catches task panics only under unwind) or use `catch_unwind` at FFI/plugin boundaries.

---

## 4. Traits, Generics & Dispatch

### 4.1 Static Dispatch (Generics) vs Dynamic Dispatch (`dyn Trait`)
- **Use when:** Choosing polymorphism at function or struct boundaries.
- **Do this:** Use generics (`impl Trait` / `<T: Trait>`) on hot inner loops and small utility functions. Use trait objects (`&dyn Trait`, `Box<dyn Trait>`, `Arc<dyn Trait>`) for heterogeneous collections, plugin registries, and cold/I/O-bound service boundaries to cut compile times and binary bloat.
- **Avoid:** Putting `Box<dyn Trait>` inside tight per-element loops, or making every top-level service struct generic over 6 repository traits (monomorphization explosion).
- **Flip condition:** If there is a small, closed set of known implementations (2–6 variants), an **`enum`** beats both generics and `dyn Trait`—zero heap allocation, full exhaustiveness checking, and easy inlining.

### 4.2 `dyn` Compatibility & Native Upcasting (Rust 1.86+)
- **Use when:** Designing traits intended for `dyn Trait` or upcasting `dyn SubTrait` to `dyn SuperTrait`.
- **Do this:** Keep `dyn`-compatible methods free of generic type parameters and `Self: Sized` return types (or mark helper methods `where Self: Sized` so the trait remains `dyn`-compatible). On Rust 1.86+, rely on built-in trait upcasting (`&dyn Sub` → `&dyn Super`) instead of boilerplate `fn as_super(&self) -> &dyn Super` methods.
- **Avoid:** Hand-rolling raw vtables or `transmute` on fat pointers.
- **Flip condition:** If your MSRV is below 1.86, keep an explicit `as_super` method.

### 4.3 Sealed Traits & Associated Types
- **Use when:** Exposing a public trait that external crates should *call* (or bound on) without implementing, or a trait with one natural output type per implementor.
- **Do this:** Seal via a supertrait in a private module (`pub trait Foo: private::Sealed {}`). Use **associated types** (`type Item;`) when each `Self` has one logical output; use **generic parameters** (`trait From<T>`) when one `Self` implements the trait for many `T`s.
- **Avoid:** Leaving an internal abstraction trait unsealed in a public library (prevents adding required methods later without breaking SemVer).
- **Flip condition:** Do not seal extension traits meant for users to implement on their own types.

### 4.4 `Fn` / `FnMut` / `FnOnce` Bounds & `fn` Pointers
- **Use when:** Accepting callbacks.
- **Do this:** Pick the *least restrictive* trait your implementation actually needs: `FnOnce` if called at most once, `FnMut` if called repeatedly sequentially, `Fn` only when called concurrently or through `&self`. Use plain `fn(A) -> B` function pointers when callbacks never capture environment state and you want zero monomorphization.
- **Avoid:** Requiring `Fn` when `FnOnce` suffices (rejects moving closures), or `Fn` when `FnMut` suffices (forces callers into `Cell`/`RefCell`).
- **Flip condition:** When spawning threads or async tasks, add `+ Send + 'static` explicitly and use `move` closures.

### 4.5 HRTBs (`for<'a>`) & GATs
- **Use when:** A callback must work for *any* short lifetime created inside the callee (`F: for<'a> Fn(&'a str)`), or a trait's associated type borrows from `&self` (lending iterators, async borrows).
- **Do this:** Use `for<'a>` for scoped callbacks and GATs (`type Item<'a> where Self: 'a;`) for zero-copy streaming parsers/cursors.
- **Avoid:** Over-engineering GATs when standard `Iterator` (returning owned or `'static` items) works—lending iterators cannot be `collect()`ed with `std::iter::Iterator`.
- **Flip condition:** Prefer standard `Iterator` unless the borrowed buffer is genuinely reused/overwritten on every `.next()` step.

### 4.6 Coherence, Orphan Rule & Specialization
- **Use when:** Implementing traits across crates.
- **Do this:** Satisfy the orphan rule (local trait or local type) with a newtype wrapper rather than fighting coherence.
- **Avoid:** Relying on nightly `specialization` / `min_specialization` in public library APIs (unsoundness edge cases remain unresolved).
- **Flip condition:** For internal performance fast-paths that need type-specific behavior, use explicit traits or enum dispatch instead of specialization.

---

## 5. Iterators & Collections

### 5.1 Lazy Iterator Pipelines & Fallible Consumers
- **Use when:** Composing data transformations (`map`, `filter`, `flat_map`, `take`).
- **Do this:** Chain lazy adapters and drive them with a single consumer (`collect`, `sum`, `try_fold`, `try_for_each`). Use `iter.collect::<Result<Vec<_>, E>>()` to short-circuit on the first error.
- **Avoid:** Calling `.collect::<Vec<_>>()` between every stage, or hiding side effects inside `.map(...)` (never runs if not consumed).
- **Flip condition:** Use an explicit `for` loop when mutating external state, breaking early on complex conditions, or needing `async`/`.await` inside the loop body.

### 5.2 Return `impl Iterator` & Implement `IntoIterator` Three Ways
- **Use when:** Exposing collection traversal from public APIs.
- **Do this:** Return `impl Iterator<Item = T> + '_` (hiding concrete adapter chains). For custom collections, implement `IntoIterator` for `MyCol`, `&MyCol`, and `&mut MyCol` so `for x in &col` works ergonomically. Use `.fuse()` if a consumer may call `.next()` after `None` on an unknown iterator; implement `DoubleEndedIterator` and accurate `size_hint()` when cheap.
- **Avoid:** Returning concrete nested `std::iter::Filter<std::iter::Map<...>>` types, or only implementing owned `IntoIterator` (forces accidental moves in `for` loops).
- **Flip condition:** Return a named iterator struct if callers need to store the iterator inside another struct (until TAIT stabilizes) or need extra traits (`Clone`, `Debug`, `Send`) guaranteed explicitly.

### 5.3 Choosing the Right Collection & Capacity
- **Use when:** Picking a container and sizing allocations.
- **Do this:**
  - **`Vec<T>`:** Default sequence; best cache locality. Pre-size with `Vec::with_capacity(n)` when `n` is known.
  - **`VecDeque<T>`:** Ring buffer for true FIFO queues or push/pop at both ends.
  - **`HashMap<K, V>`:** Default key-value store (O(1) average, DoS-resistant SipHash). Swap to `rustc-hash` (`FxHashMap`) or `ahash` *only* for non-adversarial internal keys after profiling.
  - **`BTreeMap<K, V>`:** Sorted keys, range queries, deterministic iteration order.
  - **`IndexMap<K, V>`:** Hash lookup with preserved insertion order and deterministic serialization.
  - **`BinaryHeap<T>`:** Priority queues and streaming top-k (use `Reverse<T>` for min-heap).
  - **`SmallVec` / `CompactString` / `bitvec`:** Inline small-buffer or bit-packed layouts when profiling shows heap-allocation or memory-bandwidth bottlenecks.
- **Avoid:** `LinkedList` (almost always slower than `Vec`/`VecDeque` due to pointer chasing), relying on `HashMap` iteration order, or blindly using `SmallVec` on large `T` (bloats stack frames and makes moves expensive).
- **Flip condition:** For tiny maps (< ~16 entries), a linear scan over a `Vec<(K, V)>` often beats `HashMap` in both memory and speed.

---

## 6. Sync Concurrency & Lock-Free Primitives

### 6.1 Interior Mutability vs Synchronization (`Cell`/`RefCell` vs `Mutex`/`RwLock`)
- **Use when:** Mutating through shared references.
- **Do this:**
  - Single-threaded: `Cell<T>` for `Copy` types (zero runtime borrow-check panic), `RefCell<T>` for non-`Copy` with strictly short borrow scopes.
  - Multi-threaded: `std::sync::Mutex` / `RwLock`, or `parking_lot` when profiling shows lock contention or you need smaller lock footprint + no poisoning.
- **Avoid:** `Mutex` in strictly single-threaded code, holding `RefCell` borrows across recursive/callback calls (runtime panic), or defaulting to `RwLock` without measuring (writer starvation and higher overhead than `Mutex` under short critical sections).
- **Flip condition:** Prefer message passing (channels) or owned state transformation over shared `Arc<Mutex<T>>` whenever threads don't need simultaneous random access to the same structure.

### 6.2 Scoped Threads (`std::thread::scope`) & `Rayon`
- **Use when:** Running parallel CPU work over borrowed stack data.
- **Do this:** Use `std::thread::scope` (since Rust 1.63) to spawn OS threads that borrow non-`'static` data and auto-join before scope exit. Use `rayon` (`par_iter()`) for data-parallel CPU loops with work-stealing.
- **Avoid:** Wrapping read-only data in `Arc` + `.clone()` just to satisfy `std::thread::spawn`'s `'static` bound, or running blocking network I/O on Rayon's fixed CPU thread pool.
- **Flip condition:** Use `std::thread::Builder::new().name(...)` and explicit join handles for long-lived background worker threads that outlive the spawning function.

### 6.3 Channels & Backpressure (`std::mpsc` vs `crossbeam-channel` vs `flume`)
- **Use when:** Decoupling producers and consumers across threads.
- **Do this:** Always default to **bounded** channels (`bounded(cap)` or `sync_channel(cap)`) so slow consumers exert backpressure on producers instead of OOMing the process. Use `bounded(0)` (rendezvous) for strict handoff synchronization. Choose `crossbeam-channel` for high-throughput MPMC + `select!`, or `flume` when bridging sync and async code cleanly.
- **Avoid:** Unbounded channels in services exposed to external traffic, or blocking sends without timeouts/shutdown handling.
- **Flip condition:** An unbounded channel is acceptable *only* when the producer's total item count is already strictly bounded by another mechanism (e.g., one message per fixed worker).

### 6.4 Atomics, Memory Ordering & Lock-Free Building Blocks
- **Use when:** Building wait-free counters, flags, or lock-free data structures.
- **Do this:** Use `Relaxed` only for independent counters/metrics with no happens-before dependency. Use `Acquire`/`Release` pairs when publishing data written before the store to readers after the load. Always use atomic read-modify-write ops (`fetch_add`, `compare_exchange`)—**never** `load` + compute + `store` for increments. For lock-free pointer reclamation or work-stealing, use proven crates (`crossbeam-epoch`, `crossbeam-deque`, `arc-swap`) instead of rolling your own.
- **Avoid:** Sprinkling `SeqCst` everywhere as a talisman (still doesn't fix non-atomic read-modify-write races!), or assuming `AtomicBool` orders non-atomic writes without `Release`/`Acquire`.
- **Flip condition:** A short-held `Mutex` is faster to write, easier to prove correct, and often just as fast in practice unless profiling proves lock contention.

---

## 7. Async Rust & Tokio Hygiene

### 7.1 Never Block the Async Executor
- **Use when:** Running CPU-heavy work, synchronous file I/O, or blocking FFI inside an `async fn`.
- **Do this:** Offload short blocking I/O to `tokio::task::spawn_blocking`, and heavy CPU work to a dedicated `rayon` pool bridged with a `tokio::sync::oneshot` channel.
- **Avoid:** Calling `std::fs`, `std::thread::sleep`, synchronous DB drivers, or multi-millisecond tight loops directly on Tokio worker threads (starves all other tasks on that worker).
- **Flip condition:** If the entire program is CPU-bound or synchronous I/O with modest concurrency, skip async altogether—OS threads are simpler and faster.

### 7.2 Locks Across `.await` (`std::sync::Mutex` vs `tokio::sync::Mutex`)
- **Use when:** Shared mutable state is accessed inside `async fn`.
- **Do this:** Default to `std::sync::Mutex` (or `parking_lot::Mutex`) with a **scoped block** so the guard is dropped *before* any `.await`.
  ```rust
  let next_item = {
      let mut guard = state.lock().unwrap();
      guard.pop()
  }; // guard dropped before await
  if let Some(item) = next_item {
      send_async(item).await?;
  }
  ```
- **Avoid:** Holding a `std::sync::MutexGuard` across `.await` (deadlocks the executor or fails `Send` bounds), or defaulting to `tokio::sync::Mutex` for pure in-memory data structures.
- **Flip condition:** Use `tokio::sync::Mutex` *only* when you genuinely must serialize an async I/O resource (e.g., an async connection handle) across `.await`, or better yet, put that resource behind a single owner task + bounded `mpsc` channel (actor pattern).

### 7.3 Bounded Async Channels, Timeouts & `CancellationToken`
- **Use when:** Coordinating async producers, consumers, and graceful shutdown.
- **Do this:** Use `tokio::sync::mpsc::channel(cap)` for backpressure, wrap *individual* sends/I/O calls in `tokio::time::timeout` (not the whole consumer loop), and propagate shutdown with `tokio_util::sync::CancellationToken` (or a `watch` channel).
- **Avoid:** Wrapping an entire `while let Some(v) = rx.recv().await` loop in `timeout(...)` (kills the consumer after N seconds instead of applying backpressure), or polling ad-hoc `Arc<AtomicBool>` flags in async code.
- **Flip condition:** Use `try_send` with explicit drop/shed metrics when tail latency matters more than blocking the upstream producer.

### 7.4 Cancellation-Safe `tokio::select!` (Shutdown Priority!)
- **Use when:** Multiplexing I/O streams, timers, and shutdown signals in a loop.
- **Do this:** Only put **cancellation-safe** futures in `select!` branches (futures that can be dropped mid-poll without losing buffered data, e.g., `mpsc::Receiver::recv`, `CancellationToken::cancelled`, `Framed::next`), or pin a non-cancel-safe future *outside* the loop and poll `&mut fut`. When using `biased;`, put the **shutdown/control branch FIRST** so a busy data stream cannot starve cancellation.
  ```rust
  loop {
      tokio::select! {
          biased;
          _ = shutdown.cancelled() => break,
          maybe = rx.recv() => match maybe {
              Some(item) => handle(item).await,
              None => break,
          },
      }
  }
  ```
- **Avoid:** Putting `biased;` with a high-traffic stream *above* the shutdown branch (starves shutdown), or creating `AsyncReadExt::read_exact` / `tokio::sync::mpsc::Sender::send` freshly inside every loop iteration (loses partial progress on cancellation; use `reserve()` instead).
- **Flip condition:** Omit `biased;` when all branches are peer data streams that need fair random polling.

### 7.5 Structured Concurrency with `JoinSet` (Not a Non-Existent `task::scope`)
- **Use when:** Spawning a dynamic set of child tasks whose lifetimes, errors, and cancellation must be bounded to a parent scope.
- **Do this:** Use `tokio::task::JoinSet` (aborts remaining tasks automatically when dropped) or `futures::future::try_join_all` for fixed small sets.
- **Avoid:** Fire-and-forget `tokio::spawn` with dropped `JoinHandle`s (leaks tasks and swallows panics), or expecting a `tokio::task::scope` API (it does **not** exist in Tokio—general async scoped tasks are unsound under `mem::forget`).
- **Flip condition:** Use `tokio_util::task::TaskTracker` + `CancellationToken` when you need graceful draining before exit rather than immediate abort-on-drop.

### 7.6 `Pin`/`Unpin`, `pin-project-lite`, and AFIT vs `async-trait`
- **Use when:** Writing custom `Future`/`Stream` state machines or async trait methods.
- **Do this:** Use `pin-project-lite` for safe structural pin projections instead of `Pin::new_unchecked`. Use native **async fn in traits (AFIT)** (stable since Rust 1.75) for statically dispatched internal/generic traits, or `fn foo(&self) -> impl Future<Output = ...> + Send` when you must commit to `Send` bounds.
- **Avoid:** Hand-writing `unsafe { Pin::new_unchecked(...) }` without proving no `Unpin`/move violation, or using `#[async_trait]` everywhere when static dispatch suffices.
- **Flip condition:** Use `#[async_trait]` (or `dynosaur`) when you need `dyn Trait` dynamic dispatch over async trait methods (AFIT is not `dyn`-compatible directly).

### 7.7 Runtime Selection (`tokio` vs `smol` vs `glommio`/`monoio`)
- **Use when:** Picking an async executor for a new project.
- **Do this:** Default to `tokio` (multi-threaded work-stealing, broadest ecosystem). Consider `smol` for minimal footprint, or thread-per-core `io_uring` runtimes (`monoio`/`glommio`) *only* for Linux-only, extreme I/O workloads where you control the whole stack.
- **Avoid:** Mixing two async runtimes in one binary unless isolating a third-party dependency behind a clear channel boundary.

---

## 8. Memory Layout, Performance & Zero-Cost Abstractions

### 8.1 Copy Small Long-Lived Fields Out of Large `Bytes` Frames
- **Use when:** Parsing a large network frame (`bytes::Bytes`) and caching a small extracted field (e.g., a 32-byte key from an 8 MiB frame).
- **Do this:** Borrow `&[u8]` during parsing; if the small field outlives the frame, **copy it** (`Bytes::copy_from_slice` or `Vec<u8>`) at cache admission so the 8 MiB backing allocation can be freed immediately.
- **Avoid:** Storing `frame.slice(0..32)` in a long-lived cache when it becomes the last strong handle pinning the entire 8 MiB buffer in memory.
- **Flip condition:** Keep the zero-copy `Bytes::slice` when the frame already has other long-lived readers or the extracted slices cover most of the frame.

### 8.2 Representation Choices (`repr(C)`, `repr(transparent)`, `repr(u8)`, `align`, `packed`)
- **Use when:** Crossing FFI, matching wire/hardware layouts, or eliminating false sharing.
- **Do this:** Use `#[repr(C)]` for FFI structs, `#[repr(transparent)]` for single-field wrappers around an *already FFI-safe* type, `#[repr(u8)]` for stable enum discriminants, and `#[repr(align(64))]` to pad contended atomics onto separate cache lines.
- **Avoid:** Taking references (`&field`) to fields inside `#[repr(packed)]` structs (instant UB if unaligned—use `ptr::read_unaligned`), or applying `#[repr(transparent)]` to `String`/`Vec` thinking it makes them FFI-safe.
- **Flip condition:** Leave ordinary Rust structs at the default `#[repr(Rust)]` so the compiler can reorder fields to minimize padding.

### 8.3 Global Allocators & Build Optimizations (LTO, PGO, Inlining)
- **Use when:** Profiling (not guessing!) proves allocator contention or cross-crate call overhead is a real bottleneck.
- **Do this:** Benchmark `tikv-jemallocator` or `mimalloc` on realistic multi-threaded workloads. Enable `lto = "thin"` (good compile-time/speed tradeoff) or `lto = "fat"` + `codegen-units = 1` for release builds; reserve `#[inline]` for tiny cross-crate hot functions and `#[inline(always)]` for measured micro-kernels.
- **Avoid:** Slapping `#[inline(always)]` everywhere (hurts instruction cache and compile times) or switching allocators without before/after RSS and tail-latency numbers.

---

## 9. Unsafe Rust & FFI Boundaries

### 9.1 Minimal Unsafe Encapsulation + `// SAFETY:` + Miri
- **Use when:** FFI, custom allocators, or measured low-level optimizations genuinely require `unsafe`.
- **Do this:** Isolate `unsafe` inside a small module with a **safe** public API that upholds all invariants regardless of caller input. Write a `// SAFETY:` comment above every `unsafe` block citing the exact preconditions. Run `cargo +nightly miri test` in CI to catch UB, leaks, and aliasing violations.
- **Avoid:** Marking entire functions `unsafe` when only one inner invariant is unchecked, or shipping `unsafe` without Miri/test coverage.
- **Flip condition:** If a safe crate (`bytemuck`, `zerocopy`, `bytes`, `parking_lot`) already encapsulates the pattern, use it instead of writing new `unsafe`.

### 9.2 Aliasing Models (Stacked / Tree Borrows) & `MaybeUninit`
- **Use when:** Converting between references and raw pointers, or initializing buffers in place.
- **Do this:** Keep raw pointers derived from a single provenance (`addr_of_mut!`), never create `&mut T` while another live reference aliases it, and never construct `&T` or `&mut T` to uninitialized memory—initialize via `MaybeUninit::write` / `ptr::write` before calling `assume_init()`.
- **Avoid:** `mem::zeroed()` or `mem::uninitialized()` for types with invalid zero bit-patterns (`bool`, `&T`, `NonNull`, `String`), or reading `MaybeUninit` before every byte is written.

### 9.3 Manual `unsafe impl Send / Sync`
- **Use when:** Wrapping raw pointers (`*mut T`) whose thread-safety invariants you prove externally.
- **Do this:** Bound `T` accurately (e.g., `unsafe impl<T: Send> Send for MyBox<T> {}`, `Sync` only if `&MyBox<T>` cannot cause data races) and document the proof.
- **Avoid:** Unconditional `unsafe impl<T> Send for Wrapper<T>` (lets non-`Send` types like `Rc` cross threads—instant UB).

### 9.4 FFI Safety: Layout, Nullability & Unwinding
- **Use when:** Exporting Rust functions to C/C++/Python or calling into C libraries.
- **Do this:** Pass FFI-safe types only (`#[repr(C)]`, primitives, `Option<NonNull<T>>` / `Option<extern "C" fn(...)>` leveraging nullable pointer optimization, `(ptr, len)` pairs instead of Rust slices/DSTs). Wrap `extern "C"` entrypoints in `std::panic::catch_unwind` and map panics to error codes—never unwind across `extern "C"`. Use `extern "C-unwind"` only when cross-language unwinding is explicitly contracted.
  ```rust
  #[no_mangle]
  pub extern "C" fn api_process(ptr: *const u8, len: usize) -> i32 {
      if ptr.is_null() { return -3; }
      let res = std::panic::catch_unwind(|| {
          let bytes = unsafe { std::slice::from_raw_parts(ptr, len) };
          process_safe(bytes)
      });
      match res {
          Ok(Ok(())) => 0,
          Ok(Err(_)) => -2,
          Err(_) => -1,
      }
  }
  ```
- **Avoid:** Passing `String`, `Vec`, `&str`, or `&dyn Trait` across FFI, or letting a Rust panic unwind into C (aborts or UB).

---

## 10. Macros & Build Scripts

### 10.1 Choosing Macro Flavors & Hygiene
- **Use when:** Eliminating repetitive boilerplate or enforcing compile-time DSLs that generics/traits cannot express.
- **Do this:** Prefer functions/generics first; then `macro_rules!` with `$crate::` absolute paths for local/syntax-light repetition; reserve proc-macros (`#[derive]`, attribute, function-like) for inspecting struct/enum fields or custom syntax.
- **Avoid:** Writing proc-macros for simple wrapper boilerplate (slows every clean build via `syn`), or referencing unqualified type names inside `macro_rules!` (breaks when callers haven't imported them).

### 10.2 Proc-Macro Pipeline & Diagnostics
- **Use when:** Implementing procedural macros.
- **Do this:** Use `syn` + `quote` + `proc-macro2`, keep macro logic in a testable helper crate operating on `proc_macro2::TokenStream`, and report errors with `syn::Error::new(span, msg).to_compile_error()` (combining multiple errors via `.combine()`).
- **Avoid:** `panic!()` in proc-macros (loses spans and stops at the first error), or pulling in unmaintained `proc-macro-error` (if you want its macro ergonomics, use `proc-macro-error2` or plain `syn::Error`).

### 10.3 Build Scripts (`build.rs`) & `-sys` Crates
- **Use when:** Generating code at compile time or linking native C/C++ libraries.
- **Do this:** Write generated files strictly into `std::env::var("OUT_DIR")` and include via `include!(concat!(env!("OUT_DIR"), "/generated.rs"))`. Always emit `cargo::rerun-if-changed=...` / `cargo::rerun-if-env-changed=...`. For C library bindings, split into `<lib>-sys` (raw FFI + `links = "lib"` in `Cargo.toml`) and `<lib>` (safe idiomatic wrapper).
- **Avoid:** Writing into `src/` from `build.rs` (breaks read-only vendored/sandboxed builds), or running network downloads inside `build.rs`.

---

## 11. Testing, Verification & Concurrency Models

### 11.1 Doctests as Executable Contracts
- **Use when:** Documenting public APIs.
- **Do this:** Write small, compiling doctests with real `assert_eq!` checks, plus explicit `# Errors`, `# Panics`, and `# Safety` doc sections. Use `no_run` only for side-effectful I/O examples; never `ignore`.
- **Avoid:** Uncompiled or assertion-free doc examples that rot silently.

### 11.2 Property Testing (`proptest`) + Fuzzing (`cargo-fuzz`)
- **Use when:** Testing parsers, codecs, state machines, or untrusted network/file inputs.
- **Do this:** Use `proptest` for round-trip and algebraic invariants (with shrunk minimal counterexamples), and `cargo-fuzz` (`libFuzzer` + ASan/UBSan) for crash/OOM/panic discovery on raw byte frontiers. Minimize and commit regression seeds.
- **Avoid:** Relying solely on 3 happy-path example tests for a parser or binary protocol.

### 11.3 Compile-Fail UI Tests (`trybuild`) & Snapshots (`expect-test` / `insta`)
- **Use when:** Type-level invariants (e.g., typestate, lifetime safety, proc-macro errors) or large structured outputs (ASTs, diagnostics, formatted text) are part of your contract.
- **Do this:** Use `trybuild` for `compile_fail` tests (asserting *that* invalid code is rejected without coupling tightly to nightly diagnostic wording), and `expect-test`/`insta` for reviewable output diffs.

### 11.4 Deterministic Concurrency Testing (`loom`)
- **Use when:** Verifying lock-free atomics or custom synchronization primitives across thread interleavings.
- **Do this:** Keep models tiny (2–3 threads, minimal ops) and use **`loom::sync::Arc` + `loom::sync::atomic::*` + `loom::thread`** consistently—never mix `std::sync::Arc` with Loom primitives. Use atomic RMW ops (`fetch_add`), not non-atomic load-add-store:
  ```rust
  use loom::sync::{Arc, atomic::{AtomicUsize, Ordering}};
  use loom::thread;

  loom::model(|| {
      let n = Arc::new(AtomicUsize::new(0));
      let a = Arc::clone(&n);
      let b = Arc::clone(&n);
      let t1 = thread::spawn(move || { a.fetch_add(1, Ordering::AcqRel); });
      let t2 = thread::spawn(move || { b.fetch_add(1, Ordering::AcqRel); });
      t1.join().unwrap();
      t2.join().unwrap();
      assert_eq!(n.load(Ordering::Acquire), 2);
  });
  ```
- **Avoid:** Mixing `std` sync types into `loom::model`, adding I/O/timers/randomness, or running full production services inside Loom (state-space explosion).

### 11.5 Coverage (`cargo-llvm-cov`)
- **Use when:** Guarding critical modules against silent test regressions.
- **Do this:** Track line and branch coverage (`cargo llvm-cov --workspace --branch`) on critical logic while excluding generated code.
- **Avoid:** Chasing 100% coverage with meaningless tests that execute lines without asserting invariants.

---

## 12. Workspace, API Design, Tooling & Supply Chain

### 12.1 Workspaces, `rust-toolchain.toml` & MSRV
- **Use when:** Managing multi-crate repos or published libraries.
- **Do this:** Declare shared dependencies once under `[workspace.dependencies]` and inherit via `foo.workspace = true`. Pin the team's toolchain in `rust-toolchain.toml`. For public libraries, declare `package.rust-version = "1.xx"` and test against that exact MSRV in CI.
- **Avoid:** Duplicating versions across workspace crates, or silently bumping MSRV in a patch release.

### 12.2 Additive Feature Flags, Visibility & Preludes
- **Use when:** Exposing optional capabilities and organizing modules.
- **Do this:** Keep Cargo features strictly **additive** (enabling feature A must never break feature B or change behavior incompatibly—Cargo unifies features across the dependency graph). Default to private items, widen to `pub(crate)` before `pub`, and provide a small `prelude` module only for core traits/types users always need. Use raw identifiers (`r#match`, `r#gen`) when bridging edition keywords without breaking public names.
- **Avoid:** Mutually exclusive features (`feature = "sync"` vs `feature = "async"` that fail to compile together), or glob-re-exporting internals in a prelude.

### 12.3 Formatting, Clippy & Supply-Chain Gates
- **Use when:** Standardizing CI quality bars.
- **Do this:** Commit `rustfmt.toml` and gate CI on `cargo fmt --all -- --check` and `cargo clippy --all-targets --all-features -- -D warnings`. Run `cargo-deny` (licenses, advisories, bans, duplicate versions) and `cargo-audit` (or `cargo-vet` for audited supply chains) on CI/nightly schedules.
- **Avoid:** Running Clippy only on default features/targets (misses test/example/feature-gated bugs), or ignoring yanked/advisory crates without an explicit waiver.

---

## 13. Ecosystem & Production Stack Choices

*Separated from Sections 1–12 because crate leadership evolves faster than the language. Verify versions and maintenance status before adopting.*

- **Structured Observability (`tracing`):** Use `#[tracing::instrument(skip(req, secret))]` at service boundaries with structured fields (`user_id = %id`); never `println!` in libraries or log secrets.
- **Secret Handling (`secrecy`):** Wrap tokens/passwords in `SecretString` / `SecretBox` so `Debug`/`Display` redact them and memory is zeroized on drop; expose only at the final call site via `.expose_secret()`.
- **SQL & Pooling (`sqlx` vs `diesel`):** Use `sqlx` (`query!`/`query_as!` + offline `.sqlx/` cache) for async compile-time-checked SQL; use `diesel` for schema-first strongly typed query builders and migrations. Always bound pool `max_connections` and `acquire_timeout`, and never hold a checked-out connection across unrelated `.await` calls.
- **Serialization (`serde` / `postcard` / `rmp-serde`):** Default to `serde` + `serde_json` for APIs; `postcard` for compact `no_std`/embedded wire formats; `rmp-serde` (MessagePack) or `rkyv` (zero-copy) when binary size or deserialization CPU is measured as a bottleneck.
- **Caching (`moka`):** Use `moka` (sync or future) with explicit `max_capacity` and TTL/TTI bounds; never deploy an unbounded `HashMap` cache in a server.
- **Analytics (`polars` / `arrow` + `datafusion`):** Prefer `df.lazy().group_by([col("a")]).agg([col("b").sum()]).collect()?` (modern `.group_by`, not deprecated `.groupby`) and streaming mode for larger-than-RAM scans; use Arrow + DataFusion when embedding a custom SQL/columnar query engine.
- **Embedded KV Stores (`RocksDB` vs `redb` / `fjall` vs `LMDB`/`heed`):**
  - `RocksDB` for high write throughput and battle-tested LSM tuning (accepts C++ build cost).
  - `redb` (ACID B-tree) or `fjall` (LSM) for modern pure-Rust embedded storage—**avoid starting new projects on `sled`** (long-stalled beta with known space-amplification/stability caveats).
  - `LMDB` (`heed`) for memory-mapped, read-heavy, multi-process workloads (single-writer lock).
- **Messaging & Redis (`async-nats` / `rdkafka` / `deadpool-redis`):** Use `async-nats` (not the deprecated sync `nats` crate) for NATS/JetStream with durable consumers, explicit acks, and idempotent handlers; `rdkafka` for Kafka with explicit offset commits after side effects succeed; `deadpool-redis` (or `redis::aio::ConnectionManager`) for pooled Redis access.
- **Embedded / `no_std`:** Use `#![no_std]` + `embedded-hal` traits, `embassy` (async) or `RTIC` (interrupt-driven) for concurrency, `defmt` + RTT for low-overhead logging, `probe-rs` for flashing/debugging, and explicit `memory.x` linker scripts for flash/RAM regions.

---

## 14. Corrections Log (From the Draft Catalog)

This reference merges all 184 curated items and 41 families from the original draft while fixing concrete technical issues:

1. **Removed hallucinated API:** Replaced non-existent `tokio::task::scope` (`A.76`) with `tokio::task::JoinSet` and noted why general scoped async tasks are unsound in Rust.
2. **Fixed broken Loom snippets:** Replaced non-atomic `load` + `store(cur + 1)` (`A.121`, `A.183`, which fails `assert_eq!(..., 2)` under Loom) with `fetch_add`, and fixed `A.28`'s mixing of `std::sync::Arc` with `loom::sync::Mutex`.
3. **Fixed FFI UB trap:** Corrected `A.5` (`#[repr(transparent)] struct UserId(String)`), clarifying that `repr(transparent)` only grants FFI safety when the inner type itself is FFI-safe.
4. **Fixed `select!` shutdown starvation:** Reversed `A.25`'s `biased;` branch order so `shutdown.cancelled()` is polled before the data stream.
5. **Fixed mislabeled backpressure:** Corrected `A.12`, where `timeout(1s, recv_loop)` killed the consumer instead of applying backpressure.
6. **Updated stale APIs & crates:** Replaced Polars `.groupby` → `.group_by` (`A.125`), deprecated sync `nats` → `async-nats` (`A.165`), unmaintained `proc-macro-error` → `syn::Error`/`proc-macro-error2` (`A.124`), unmaintained `evmap` → `arc-swap` (`A.73`), and flagged `sled` (`A.162`) in favor of `redb`/`fjall`.
7. **Eliminated ~40% duplication:** Consolidated exact duplicates (`A.25/52`, `A.26/51`, `A.45/65`, `A.47/156`, `A.48/155`, `A.54/69`, `A.57/68`, `A.81/110`, `A.82/111`, `A.28/121/183`, `A.78/106/146`) and fragmented clusters (6 error entries, 9 `dyn`/generic entries, 7 iterator entries, 5 channel entries) into one canonical decision per topic.
