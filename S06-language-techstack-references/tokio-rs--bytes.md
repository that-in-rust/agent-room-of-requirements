# bytes: Buffer ownership and segmented reads

| When I need to... | Decision | What changes the choice |
| --- | --- | --- |
| Retain a short field beyond parsing | [I-001](#i-001-copy-small-long-lived-fields) | Share when another long-lived reader already retains the large frame. |
| Extract a prefix from segmented input | [I-002](#i-002-coalesce-only-when-the-consumer-requires-contiguity) | A vectored consumer can take an ordered prefix without coalescing. |
| Encode a complete frame under a byte budget | [I-003](#i-003-separate-a-byte-budget-from-atomic-publication) | A streaming sink can accept prefixes if the caller tracks actual progress. |

## Architecture and Guarantees

This library separates a cursor contract (Buf) from storage (Bytes and BytesMut) and adapters such as Chain and Take. A caller can request a contiguous result without knowing the layout, but cannot infer the cost from the method name. The refreshed graph represents 22 files of 47 frozen paths, including the buf modules absent from the earlier four-file graph. It finds distinct implementations of copy_to_bytes but no outbound edges from Chain's override. The dispatch below is verified in source; the chain integration fixture was read from the pin outside the working tree.

### Journey: Extract a frame prefix that straddles two input buffers

The [consumer fixture](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_chain.rs#L287-L306) chains two Bytes values containing ab and cd, then requests lengths 1, 2 and 1. For the first byte the [adapter](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/chain.rs#L181-L196) delegates to the left buffer; for the last byte the left is exhausted and it delegates right. [Bytes implements that request by splitting](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L711-L713). The test expects the first and last results to point into their respective inputs. For the middle request neither input alone contains bc. The adapter checks enough right-hand bytes remain *before consuming the left*, allocates a destination for the requested length, consumes the left and only the required right prefix, then freezes the result. The test checks bc's contents; the allocation claim comes from the implementation, not a timing result.

## I-002: Coalesce only when the consumer requires contiguity

A logical frame can span allocations. When a downstream decoder requires one contiguous Bytes, assemble that prefix, not the whole connection buffer. Check remaining length before calling if an incomplete frame means "wait for input": the [trait contract panics on over-read](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/buf_impl.rs#L2361-L2376). Delegating within a segment is not a universal no-copy guarantee either; the default implementation allocates, and a [Take adapter](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/take.rs#L151-L157) delegates only within its remaining budget.

If a writer can consume slices, keep the segments. There is still an ordering obligation: [Chain offers right-hand slices only after the offered left slices cover all remaining left bytes](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/chain.rs#L165-L178). Spare descriptor slots alone do not establish that. The [nested partial-buffer case](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_chain.rs#L243-L263) expects only abc from logical abcdef when the middle buffer has exposed c but not d. Offering ef next would silently reorder the frame. Advance by bytes actually consumed and ask again. This avoids a compulsory contiguous allocation at the cost of handling partial progress; no socket, allocation benchmark or new suite ran here.

## I-003: Separate a byte budget from atomic publication

When encoding a frame into a bounded buffer, a length limit protects capacity, not the previous contents. The [Limit adapter](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/limit.rs#L59-L74) exposes at most the smaller of its own allowance and the underlying writable space. The [writer](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/buf/writer.rs#L77-L103) treats ordinary write as partial success. Even write_all puts the prefix that fits before returning WriteZero. Flush is a no-op on this memory adapter, not a commit.

The [bounded caller and failure control](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_writer.rs#L45-L69) start with an eight-byte destination, write hello, then attempt a six-byte suffix. The error leaves **hello wo**, not hello. The same result is expected for a growable BytesMut behind a limit; its allocator's ability to grow does not relax the adapter's budget. If downstream readers require complete frames, preflight a known total against the actual remaining capacity under exclusive access, or build an unknown-length frame in private and publish only on success. Retrying the whole suffix in the same logical stream could duplicate the prefix. If a stream protocol explicitly supports partial progress, use write's returned byte count and resume at that position instead. Tests inspected, not run.

## I-001: Copy small long-lived fields

Borrow a field while parsing a frame. If it must outlive the parser, share a slice when the frame already has other long-lived readers; **copy the field at cache admission when it would otherwise be the last handle keeping a much larger frame alive**. The deciding variable is the lifetime of the backing allocation after all *other* handles disappear, not the slice length by itself. Scope: [bytes 1.12.2, Rust 2021, MIT](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/Cargo.toml#L3-L11), nonempty slices of owned storage.

**I-001 | Observed.** Graph trace: `Bytes::slice_ref -> Bytes::slice`; the [caller](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L423-L446) computes offsets for a subslice. The [nonempty range implementation](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L373-L386) clones a handle, advances its pointer and changes its visible length. That is not a 32-byte allocation in place of the frame. With [explicitly owned storage](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L247-L262), the [clone retains the same owner](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L1119-L1132); the [last release drops it](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L1149-L1165). By contrast [copy_from_slice](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/src/bytes.rs#L346-L349) materializes the visible bytes in a new vector. An empty range takes a different path before cloning; static storage isn't a heap buffer that copying can release.

**Inference and cost.** On a long-lived cache of one short key per independently allocated frame, each shared key can keep an entire frame alive. One small allocation and copy per key can be cheaper in *retained memory* even though allocation count increases. Flip back to sharing if the frame must remain live anyway, fields consume most of it, or the view is short-lived: copying does not free any source while another owner holds it. For many keys in one frame, count the distinct backing owners, not the number of handles.

**Read and ran:** [owned_dropped_exactly_once](https://github.com/tokio-rs/bytes/blob/67edc2b999d669eb4f471aff576e213dbcb58871/tests/test_bytes.rs#L1753-L1768) drops the original, then a clone, then the final slice; only the final drop triggers the owner's destructor. Built just the library and this upstream test file directly with local rustc 1.93.1, standard-library feature, no dependency installation. Command on the resulting test binary: `test_bytes owned_dropped_exactly_once --exact` (1 passed, 122 filtered out).

**Ran a discriminating lifetime check:** used an owner wrapping an eight-MiB vector and a weak reference to that owner. Kept the first 32 bytes, dropped the frame, verified the field contents in both branches, then checked whether the weak reference could still reach the source.

| Field retained | Field length | Source payload still reachable after dropping frame |
| --- | ---: | ---: |
| Shared slice | 32 bytes | 8,388,608 bytes |
| Independent copy | 32 bytes | 0 bytes |

Both owners were gone after dropping the field. This is reachable source payload in one constructed case, **not** RSS, allocator overhead, peak memory, or a latency benchmark. **Proposed for a real cache:** repeat with its field-size and eviction distributions, including a control that keeps a second frame reader alive. Compare retained bytes, allocation rate and access latency before choosing a size threshold.

**Research checkpoint:** Worker C, 2026-12-01. Verified the ignored shallow pin `67edc2b999d669eb4f471aff576e213dbcb58871`; graph discovery covered the sparse library files, then only the small library source tree was expanded to run the two local checks. No service, install or full suite. Ready for review.
