# Data engineering system design

Separate four positions: where the source was read, what state was computed, which outputs are visible, and what may be replayed. A pipeline saying it succeeded is not evidence these positions agree.

[All patterns, GitHub repositories and engineering articles](README.md). The decisions below are recommendations drawn from the linked implementations or author accounts. Checks are proposed unless explicitly marked as run.

## Find your decision

| When you are deciding... | Read |
| --- | --- |
| A backfill races with updates to the same row | [Reconcile snapshots with live changes](#d01) |
| The stream processor recovered but the warehouse double-counted | [Coordinate sink effects with checkpoints](#d02) |
| A dashboard changes after the daily total is published | [Define when late windows close](#d03) |
| Readers scan a directory while multiple writers upload files | [Publish datasets by snapshot identity](#d04) |
| A corrected sale has a date older than the high-water mark | [Select corrections before merging rows](#d05) |
| A long-offline consumer resumes a compacted topic | [Replace stale projections after tombstones](#d06) |
| Producers roll out independently of consumers and replays | [Version schemas against deployed readers](#d07) |
| A repair job competes with live incremental updates | [Backfill into an isolated generation](#d08) |

<a id="d01"></a>

### D01 · Reconcile snapshots with live changes

During an incremental snapshot window, match streamed changes to buffered snapshot rows by collection and key. Suppress the stale baseline row, not the real streamed update. Close the window before advancing to the next chunk.

**Choose differently when:** If writers can briefly stop, a consistent snapshot followed by log tailing from its matched position can simplify recovery. An audit log must still preserve successive changes to one key.

**Distinguishing check:** Buffer 7=A and 8=X, stream 7=B, close the window. The sink must finish at B and X. Repeat with B *after* closure: both baseline and update should be observed.

Evidence: [debezium/debezium](https://github.com/debezium/debezium/blob/ec4585219c79f154f7c0f0e88ee3dfeef0f49d57/debezium-connector-common/src/main/java/io/debezium/pipeline/source/snapshot/incremental/AbstractIncrementalSnapshotChangeEventSource.java#L202-L211); [Debezium: Incremental Snapshots](https://debezium.io/blog/2021/10/07/incremental-snapshots/).

<a id="d02"></a>

### D02 · Coordinate sink effects with checkpoints

Checkpoint input positions together with operator state. For a transactional sink, coordinate visibility with the checkpoint; for a nonparticipating sink, use stable output identities and retry-safe writes. A consistent operator checkpoint is not a receipt from an external service.

**Choose differently when:** A recomputable daily snapshot can replace an entire output partition. Do not add distributed commit for a sink whose replacement and replay semantics already meet the promise.

**Distinguishing check:** Stop after a sink write but before the checkpoint completes. Restore, replay and count durable effects, comparing IDs and amounts rather than only the final consumer offset.

Evidence: [Flink: End-to-end exactly-once processing](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/); [postgres/postgres](https://github.com/postgres/postgres/blob/026b3b282a4a18801d22b85509dbf6868f48168e/src/backend/access/nbtree/nbtinsert.c#L190-L206).

<a id="d03"></a>

### D03 · Define when late windows close

Choose event time, watermark policy and allowed lateness together. Persist results under `(key,window)` when late arrivals can revise them; an update to a total is not another total. Route events beyond the cutoff for reconciliation if loss is unacceptable.

**Choose differently when:** For a provisional live indicator, show processing-time results and label them as such. Final billing may instead wait for explicit period close and process later corrections as adjustments.

**Distinguishing check:** Emit count 1, allow a late event to revise it to 2, then send another after cutoff. A downstream sum of 3 fails; the last event must follow the declared late-data policy.

Evidence: [apache/flink](https://github.com/apache/flink/blob/baa408c46db59ba0304b5b8a9048b2e5c0aca770/flink-runtime/src/main/java/org/apache/flink/streaming/runtime/operators/windowing/WindowOperator.java#L612-L627); [Flink: End-to-end exactly-once processing](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/).

<a id="d04"></a>

### D04 · Publish datasets by snapshot identity

Write candidate files privately, then atomically publish metadata referring to the complete set. Readers resolve one snapshot; files existing in storage are not automatically table members. After an ambiguous commit, resolve it before cleaning anything.

**Choose differently when:** An immutable single-object output can sometimes use one atomic publish operation. For many objects and concurrent readers, enumerating paths allows mixtures of partial generations.

**Distinguishing check:** Pause after upload, compare directory contents with a snapshot scan, then lose the commit acknowledgement. Neither partial visibility nor cleanup of a committed file is acceptable.

Evidence: [apache/iceberg](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L350-L383); [Iceberg: Reliability](https://iceberg.apache.org/docs/latest/reliability/).

<a id="d05"></a>

### D05 · Select corrections before merging rows

Use a real source change sequence, or a bounded overlap with a deterministic winner per business key. A merge key cannot rescue a row excluded by the source predicate. Separate business date from capture position.

**Choose differently when:** Use append for immutable event history; choose a full rebuild or targeted restatement if corrections have no reliable cursor or lateness bound.

**Distinguishing check:** Correct an old row, another exactly at the watermark, and add a newer row. Run incrementally twice and compare *all three values* and key counts to a fresh build.

Evidence: [dbt-labs/dbt](https://github.com/dbt-labs/dbt/blob/ca1ac9dc9f6be41b133e33c49d24637246b75bff/tests/functional/adapter/incremental/test_incremental_unique_id.py#L9-L29); [Debezium: Incremental Snapshots](https://debezium.io/blog/2021/10/07/incremental-snapshots/).

<a id="d06"></a>

### D06 · Replace stale projections after tombstones

Retain deletion markers longer than supported outage plus catch-up time. If the reader may have missed a removed marker, replace the stale projection from a consistent baseline plus tail; rewinding an offset into the same map does not remove absent keys.

**Choose differently when:** If the question is historical events, keep an appropriately retained event archive. A compacted state feed is not that archive.

**Distinguishing check:** Seed one consumer with deleted K and another empty. Replay the same compacted suffix after removal of K's tombstone. The stale map must be replaced or explicitly reconciled.

Evidence: [apache/kafka](https://github.com/apache/kafka/blob/985c808378e55197c87a5bfb61df50c81b69d7be/storage/src/main/java/org/apache/kafka/storage/internals/log/Cleaner.java#L577-L604); [Kafka: Log compaction design](https://kafka.apache.org/44/design/design/).

<a id="d07"></a>

### D07 · Version schemas against deployed readers

Declare the compatibility direction for each format and deployment order. Test new readers against retained old messages and old readers against new writers where overlap exists. Decode defaults must preserve meaning, not merely parse.

**Choose differently when:** When units or semantics change, introduce a new field or version and migrate. Adding a default of zero is wrong if missing means unknown.

**Distinguishing check:** Replay fixtures containing an absent field, explicit zero and a real value across old/new readers. Assert decoded business results; a registry accepting a schema is not the whole contract.

Evidence: [Confluent: Schema compatibility](https://developer.confluent.io/patterns/event-stream/schema-compatibility/).

<a id="d08"></a>

### D08 · Backfill into an isolated generation

Declare an input snapshot or cutoff and write a shadow generation. Reconcile against trusted counts, keys and amounts at that same cutoff, catch up the tail, then switch readers. Protect the swap against a newer generation.

**Choose differently when:** For one independent partition with atomic overwrite, replace just that partition. Reprocessing directly into an append-only live output requires idempotency and can contaminate reports before validation.

**Distinguishing check:** Change one live key during a paused backfill and run the repair twice. Readers should see wholly old or wholly corrected data, and the concurrent update must survive the switch.

Evidence: [apache/iceberg](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L350-L383); [dbt-labs/dbt](https://github.com/dbt-labs/dbt/blob/ca1ac9dc9f6be41b133e33c49d24637246b75bff/tests/functional/adapter/incremental/test_incremental_unique_id.py#L9-L29); [Stripe: Online migrations at scale](https://stripe.com/blog/online-migrations).

## Worked example

**Ran: local state model, not Debezium.** A snapshot window buffered `{7:A, 8:X}`; the log then delivered `7:B`. Removing key 7 from the buffered window and emitting only the remainder gave `{7:B, 8:X}`. Emitting the whole stale window after the log update gave `{7:A, 8:X}`. Both outputs have two rows and two distinct keys. A row-count reconciliation would pass both; compare the value or version for the colliding key.
