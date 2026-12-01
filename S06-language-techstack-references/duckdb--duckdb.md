# DuckDB: Decisions for aggregate execution and query planning

| When I need to... | Decision | What changes the choice |
| --- | --- | --- |
| Count more live groups than fit in memory | [I-001: Budget for live groups](#i-001-budget-for-live-groups) | Ordered input permits a streaming count; forbidden scratch rules out spill. |
| Remove an input from a count | [I-002: Prove the input cannot be null](#i-002-prove-the-input-cannot-be-null) | Keep the value for DISTINCT or when a row reaching the aggregate might contain NULL. |
| Prune scan columns after a late rewrite | [I-003: Rebuild positional maps after pruning](#i-003-rebuild-positional-maps-after-pruning) | A surviving consumer still needs the column; a rewrite that removes no references need not trigger this pruning pass. |
| Answer an aggregate from partition metadata | [I-004: Require an exact partition cover](#i-004-require-an-exact-partition-cover) | An undecidable partition means keep the runtime aggregate; ordinals cannot safely identify leftover work across a reorder. |
| Read a contiguous run ahead of the scanner | [I-005: Make prefetch optional under pressure](#i-005-make-prefetch-optional-under-pressure) | When staging or per-block reservations fail, leave the remaining blocks for demand reads. |
| Transfer an already-accounted memory charge | [I-006: Release the displaced reservation](#i-006-release-the-displaced-reservation) | A speculative charge needs automatic rollback; an explicitly managed long-lived charge must be emptied or transferred. |
| Retry an eviction after scratch storage fills | [I-007: Restore eligibility after failed eviction](#i-007-restore-eligibility-after-failed-eviction) | A pinned candidate has a future unpin to reintroduce it; an unpinned failed write does not. |
| Fill a shared extension cache | [I-008](#i-008-coordinate-attempts-not-permanent-ownership) | Failed attempts and evicted entries can require another factory invocation. |

## Architecture and Guarantees

In the sparse root graph, the physical aggregate and radix table sit on the execution side; allocating and reclaiming resident blocks crosses into storage. The object cache has a different client: extension code entering through a database-instance handle. It coordinates construction of reusable objects, not partial SQL results. Those paths share a concern about memory but not a completion protocol. The graph indexed 11 C++ files across execution, function and storage; the frozen tree has 18,914 paths. Symbol search and caller tracing did not resolve the object-cache factory. The C API boundary below comes from the pinned blobs.

### Journey: Fill an extension cache after a failed creation

The [C API caller](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/main/capi/v2/capi_v2_object_cache.cpp#L167-L185) clears the outgoing handle, combines the type and caller key, and passes a factory to the cache. On a miss, the [cache elects one creator](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/object_cache.cpp#L14-L44) for that key. The short lock protects the table of in-flight attempts; it is not held while extension code runs. A waiter sleeps on the attempt's finished flag, then starts its lookup again. Waking can mean a value exists, another attempt is needed, or the value was already evicted.

The elected caller [checks again before constructing](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/object_cache.cpp#L45-L67): an entry might have appeared between the original miss and registration. Even after construction, [publication under the cache lock](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/include/duckdb/storage/object_cache.hpp#L137-L150) returns the existing entry if another writer won. Scope exit removes the attempt and wakes waiters, including when the factory throws. The [failure fixture](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/api/capi/v2/test_capi_v2_object_cache.cpp#L420-L477) distinguishes the outcomes: the first caller gets an error and its failed object is destroyed; the four later callers expect one successful creation and the same data pointer. Assertions read, not executed.

## I-008: Coordinate attempts, not permanent ownership

Use per-key construction when unrelated misses must proceed while one costly factory runs. Treat notification as permission to look again, not delivery of a value. Building an extension's reusable dictionary can reasonably be retried after a transient read error. Billing for the dictionary inside that factory cannot rely on the cache for exactly-once charging: construction can fail after an external effect, or its result can lose publication. Put that effect behind its own durable operation key. Conversely, if failure should suppress repeat work for a period, store an explicit expiring error; this protocol deliberately does not. Independent keys cost coordination state per active key and may repeat work across failed attempts.

## I-001: Budget for live groups

**Decision (I-001).** For an exact count per key, budget for the **live groups**, not the bytes scanned. If many keys can exceed RAM, keep the regular hash aggregation in DuckDB and provision bounded, writable scratch storage. Do not fetch the rows into an application map just to count them: that moves ownership to an allocator the engine cannot evict. If scratch is forbidden and the working set will not fit, change the execution plan, not just the memory setting. For example, when the input is already ordered by key, finish one key at a time in an ordered consumer. Sorting unsorted input first is not a free substitute.

**Scope.** Worker B, first S06 wave, C++ infrastructure lane. Requested dispatch: Astra High; actual model/effort not independently exposed to this worker. Revision: [duckdb/duckdb@`793e4b02a8a9619364bd0bce9209e8abf102bc78`](https://github.com/duckdb/duckdb/commit/793e4b02a8a9619364bd0bce9209e8abf102bc78); engine identified by commit, not by a release tag. [Root license: MIT][license]; no third-party or extension code is reproduced. The user promise is one exact count per key or an error. The stronger evidence is inside the engine, from the regular hash operator to temporary storage and back; this is not a claim about every SQL plan or all process memory.

## Observed: where ownership changes

1. **The worker owns the mutable table.** The [physical operator][operator] passes the input chunk and grouping-set state to the radix table. The [local sink][local] creates its hash table on first use and adds rows. The [global sink][budget] registers its memory demand; the [table's estimate][size] includes tuple storage, aggregate allocations and the lookup table. In this case the [counter is an inline integer][inline]: [update increments it and combine adds partial counts][counts]. Keys and lookup entries still cost space even though each counter is small.
2. **The operator gives up pins, not group contributions.** It [requests a larger reservation, then compares spillable bytes with the working limit][pressure]. On the external path it prepares the local table and repartitions rows into buffer-managed tuple storage. [Acquiring partition data][transfer] flushes and unpins it, transfers ownership with `std::move`, then initializes a replacement. [Abandon][abandon] clears the *lookup table*. This is safe because finalization still has the partial rows; later occurrences of the same key need not find the old local counter.
3. **The buffer manager owns the residency decision.** A valid [C++ buffer handle's destructor][pin] releases its pin. [Last-reader handling][unpin] can enqueue an eligible block; tiny buffers are excluded. Unpinning is not evidence of a disk write. Under pressure the [pool selects blocks to unload][evict]. For a temporary block whose contents must survive, [unload writes before releasing its memory charge][write]; a subsequent [load reads the temporary buffer][reload]. An active reader prevents eviction; without a temporary directory this kind of block cannot be unloaded. A configured directory is not unlimited: [reserving scratch space beyond its quota throws an out-of-memory error][quota].
4. **The reader combines before returning groups.** The source [budgets for at least the largest partition plus retained allocator bytes][reserve] and [limits concurrent workers using that reservation][workers]. A worker [combines one partition's partial rows][combine] and [marks it ready to scan][scan]. Repartitioning is not costless: [the algorithm limits fan-out because the partitioning pages themselves need memory][partition].

**Inference.** The useful separation is between *owning a result that must survive* and *needing its bytes resident right now*. Exactness comes from retaining partial counts and combining them by key; reclaimability comes from releasing the last pin on reconstructible data. Neither property implies the other. The trade is scratch I/O and combine work for a smaller live memory requirement, not a guaranteed speedup or a hard bound on process RSS.

## What flips the choice

- **Same query, too little disk.** If the next required spill block exceeds the scratch quota, the write is refused, even with free space elsewhere. An engine allowed to spill cannot promise that every aggregate will finish. When provisioning is impossible and the input is unordered, another exact option is disjoint key-range jobs whose individual working sets fit; every key must belong to exactly one job. Extra scans are a cost, and skew can defeat a nominally equal split.
- **Same keys, different aggregate state.** A small count is not a general model of a group's payload. At this pin the [spill planner][plan] declines an export plan for an aggregate with a state destructor, or one whose state cannot be described by either supported route. Evicting its tuple pages does not thereby reclaim arbitrary state it owns. Conversely, “lists never spill” is also wrong for this revision: the [grouped-list test][list] requires zero spill for 50,000 rows, positive spill for 8,000,000, and correct lengths and averages in both cases. Those are checked-in expectations, not results run here. More partitions do not split a single key's final value across output groups.

## Discriminating check

**Read, not executed:** the [upstream wide-key regression][stress] sets eight threads and a 300 MB limit; its expected sum of counts is 24,000,000 and its expected sum of values is 287,999,988,000,000. Those totals alone do not establish a disk write. The [list test][list] shows how this pin also checks the physical operator and bytes spilled. No compatible DuckDB CLI or Python module was found on the checked paths; no build or install was attempted.

**Proposed, not run:** in a fresh instance of this revision, with a writable scratch directory and no concurrent work, run the following. No user tables are needed.

```sql
SET threads = 1;
SET memory_limit = '64MB';
SET max_temp_directory_size = '512MB';
SET tracked_metrics = ['operator.type', 'system.total_bytes_spilled'];
CREATE MACRO checked_counts() AS TABLE
SELECT count(*) AS groups_seen, min(n) AS least_n, max(n) AS most_n
FROM (
  SELECT 'key:' || (i % 1000000)::VARCHAR AS k, count(*) AS n
  FROM range(4000000) AS input(i) GROUP BY k
) AS counts;
SELECT * FROM checked_counts();
EXPLAIN ANALYZE (FORMAT JSON) SELECT * FROM checked_counts();
```

Expect `1000000, 4, 4` and require both `HASH_GROUP_BY` and **positive** `total_bytes_spilled`. With zero bytes the result proves arithmetic, not spilling; increase distinct keys and rows together at four rows per key, within the scratch budget. After observing actual spill, repeat in a fresh instance changing **only** the scratch quota to `'0B'`. Look for the error identifying the temporary-storage limit, not just any OOM. A different physical plan, a minimum-memory failure before eviction, or a successful no-spill control is inconclusive; record it instead of calling it a pass.

## I-002: Prove the input cannot be null

**Task.** Optimize a request to count present values without turning it into a request to count every row. Use the facts about the expression **at the aggregate input**, not just the base column's declaration. In application SQL, write the count the metric means; this is a planner optimization, not a reason to replace all column counts by hand.

**Observed.** The [statistics caller](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/expression/propagate_aggregate.cpp#L21-L38) passes a fact for each child, substituting unknown when it lacks one. The [registered count callback](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/function/aggregate/distributive/count.cpp#L278-L302) replaces the function with the nullary count and clears its children only for a non-distinct aggregate whose input cannot be NULL. Otherwise the [value-count kernel](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/function/aggregate/distributive/count.cpp#L94-L145) can check validity. The rewrite removes the need to inspect the argument *for this count*; the aggregate filter is separate. No timing or byte savings were measured.

**Flip and check.** In the [events regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/statistics/statistics_count_not_null_pruning.test#L8-L54), the Desktop group has one row but zero present session IDs. Replacing that count with row count gives the wrong answer. Conversely, a [non-null but repeated key](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/statistics/statistics_count_not_null_pruning.test#L110-L118) gives four distinct values across twenty rows: non-nullness does not prove uniqueness. **Proposed transfer check:** left-join a parent with no child and count the child primary key versus rows. Expect zero versus one for that parent despite the base key being non-null. Tests read, not executed here.

## I-003: Rebuild positional maps after pruning

**Task.** A late optimizer pass just removed an expression. Decide which input columns may now disappear without redirecting another consumer to the wrong slot. A valid count rewrite (I-002) can still leave this step wrong.

**Observed.** The [callback caller](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/expression/propagate_aggregate.cpp#L30-L38) records a decrease in child count; it does not delete the column globally. The [optimizer driver](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/optimizer.cpp#L493-L515) collects removal signals. When re-pruning is needed, it [clears projection maps, visits remaining column uses, then runs column lifetime analysis](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/optimizer.cpp#L542-L557), subject to the individual optimizer switches. [Why clear first?](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/optimizer.cpp#L122-L131) Renumbering can make a stale position valid for a *different* column. The cost is another plan traversal; this is about correct bindings, not a measured speedup.

**Flip and check.** Prefer retaining a column when a filter or sibling aggregate still needs it. The [join regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/statistics/statistics_count_not_null_join_pruning.test#L5-L46) keeps the aggregate above the join and enables binding verification. With both count and minimum, group 1 expects count 70,000 and minimum 4. It also inspects a count-only plan for absence of the metric. Test both the values and the read set: correct counts can conceal an unnecessary read. For a filter-only reference, the [serialized-plan regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/statistics/statistics_removed_filter_column_pruning.test#L18-L45) counts full-column reads because a normal projection listing can hide them. Source and assertions read; neither suite run.

## I-004: Require an exact partition cover

**Task.** Answer a scalar count/min/max over a whole table or a partition-aligned filter without reading all qualifying rows. This is a different decision from deleting a count argument: here the *aggregate itself* can disappear.

**Observed.** The [operator statistics pass](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L697-L706) calls direct execution. The candidate must have the right [result shape and supported aggregates](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L324-L373). For pushed scan filters, [classify each partition](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L445-L499) as wholly included or excluded. A partial match aborts the rewrite, even after earlier partitions qualified. Min/max need [exact attained extrema and no pending writes](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L128-L161); row counts [must not be approximate](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L533-L547). Only then can the plan [publish a constant result row](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L617-L629).

**Why not mix the two?** The [disabled hybrid path](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/optimizer/statistics/operator/propagate_aggregate.cpp#L550-L562) would carry row-group positions from planning into execution. A checkpoint or append can change that list; a scan could count a group already included in the constant. Use normal execution when coverage is uncertain. A hybrid is a design alternative only with a common snapshot and stable, disjoint partition identities. That alternative was not verified here.

**Discriminating check, read not run.** The [four-group fixture](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/partial_aggregate_precomputation.test#L39-L63) expects count 6,144 for an aligned boundary and no ungrouped aggregate in its plan. A cut through a group gives 5,691; the hybrid *plan* assertion is skipped, not evidence of a live optimization. The [opposite boundary](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/optimizer/partial_aggregate_precomputation.test#L93-L108) catches failure to discard earlier subtotals: expected 2,501 rows, min 0, max 2,500.

## I-005: Make prefetch optional under pressure

**Task.** Batch native block reads while keeping the scan viable on machines that can hold a block but not an entire read-ahead run. A scheduled I/O task is permission to warm the cache, not a promise that its blocks are pinned for the consumer.

**Observed.** The [run planner](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L307-L341) sorts and deduplicates unloaded block IDs and splits at gaps or around 32 MiB. It can attach one trailing block rather than create a singleton, so 32 MiB is not a strict upper bound. The [async caller](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L360-L371) gives each task its run and byte count. [BatchRead](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L255-L304) first reserves staging memory, then reserves each destination separately. If either reservation cannot fit, it returns. If another reader already loaded a destination, it releases the duplicate reservation under the block lock. The populated handles need not remain pinned until consumption; [demand Pin](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L378-L439) can load them again.

**Flip and check.** Skip speculative work when it cannot fit; do not fail the query just because the larger, optional allocation failed. A *required* demand read still reports failure if its own reservation cannot fit. This trades potentially repeated I/O for a smaller mandatory working set, not a guaranteed speedup. The [cold-scan regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/sql/storage/prefetch/prefetch_run_size_cap.test#L29-L76) expects two scheduled tasks for 257 contiguous blocks, including at 48 MB and 16 MB where the positive-sum query must still complete. Task count alone proves neither successful warming nor exact result equivalence. **Proposed stronger check:** compare the exact result on deterministic input to a demand-only scan at each budget. Test read, not run.

## I-006: Release the displaced reservation

**Task.** A successful load needs to hand its memory charge to a longer-lived block. Do not charge the pool again just because the owner changes, or forget the destination's previous charge.

**Observed.** The [pin path](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L404-L433) gets a temporary reservation before reacquiring the block lock. It cancels the reservation if another thread loaded the block or if loading returns an invalid handle. On success it moves the charge into block memory and corrects the size when needed. The [move assignment](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool_reservation.cpp#L10-L31) subtracts the destination's old charge using its old tag before adopting the source tag and size, then zeroes the source. A move constructor has no old destination charge to subtract. This pattern is for transfers within the same pool; the pool reference is not rebound.

**Flip and check.** During a fallible operation, use the [temporary subtype](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/include/duckdb/storage/buffer/buffer_pool_reservation.hpp#L20-L45): its destructor resizes to zero. The base destructor only asserts zero; it is not the rollback mechanism. The [move-over-live regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/common/test_buffer_pool_reservation.cpp#L15-L30) starts at baseline + 1,500, moves a 500-byte charge over a 1,000-byte one, and expects baseline + 500 with the source empty. Starting with an empty destination would miss the leak. No allocation benchmark or test run here.

## I-007: Restore eligibility after failed eviction

**Task.** A pool removes a candidate from its eviction queue before doing fallible I/O. Keeping the bytes intact on failure is necessary but insufficient: the next attempt also needs a way to find the block.

**Observed.** The [pool's eviction callback](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L433-L463) asks the block to unload. The [block writes before releasing its memory charge](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/block_handle.cpp#L124-L140). The [queue consumer](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L529-L566) skips expired or superseded candidates, clears membership for a current candidate, and attempts to enqueue it again before propagating an unload exception. It does **not** continuously recycle a pinned block: its [last unpin](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L475-L495) is the later event that can restore eligibility. Queue membership records a successful enqueue, not just an intention to enqueue.

**Flip and check.** Do not wait for another unpin after a failed write of an already-unpinned block; no client may touch it again. Do not immediately spin retrying the same operation either; return the failure so the resource constraint can change. The [two-attempt regression](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/api/test_buffer_pool_eviction.cpp#L370-L401) starts with zero scratch quota, checks that queue membership survives the failed limit change, then raises quota and evicts *without another unpin*. It checks positive scratch use and compares every reloaded byte. The [pinned control](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/api/test_buffer_pool_eviction.cpp#L343-L368) instead checks that last unpin restores a consumed entry. Tests read, not run; no claim of durability across process failure.

## First-pass evidence and limits

Depth-one, blob-filtered sparse checkout; origin and detached HEAD verified. Materialized: root license, four execution files (physical hash aggregate, grouped hash table, radix table, aggregate-state spilling), count implementation, six storage files (buffer/block handles, pool, standard buffer manager, temporary memory/file managers), the external-aggregate SQL tests and the out-of-core aggregation test. No optimizer, other storage backends, full engine build, or historical releases inspected. The clone-scoped graph attempt returned no index: its isolated cache conflicted with an active daemon. Used numbered local source plus four pinned GitHub Contents API reads; their Git blob hashes matched the local commit. No shared daemon was changed.

**Historical I-001 handoff:** use `duckdb/duckdb@793e4b02a8a9619364bd0bce9209e8abf102bc78:I-001` for the decision. Runtime evidence for the count-only workload and scratch-quota control is still missing. The first-pass reads were not imported into the full-tree ledger.

[license]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/LICENSE#L1-L7
[operator]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/operator/aggregate/physical_hash_aggregate.cpp#L432-L443
[local]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L752-L783
[budget]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L128-L148
[size]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/aggregate_hashtable.cpp#L149-L157
[pressure]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L669-L717
[partition]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L309-L320
[transfer]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/aggregate_hashtable.cpp#L159-L178
[abandon]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/aggregate_hashtable.cpp#L181-L197
[pin]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_handle.cpp#L12-L41
[unpin]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/standard_buffer_manager.cpp#L475-L494
[evict]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/buffer_pool.cpp#L433-L471
[write]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/block_handle.cpp#L106-L140
[reload]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/block_handle.cpp#L238-L247
[quota]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/temporary_file_manager.cpp#L672-L685
[reserve]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L1010-L1014
[workers]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L1026-L1043
[combine]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L1253-L1272
[scan]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L1293-L1318
[counts]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/function/aggregate/distributive/count.cpp#L12-L44
[inline]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/function/aggregate/distributive/count.cpp#L305-L310
[plan]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/aggregate_state_spilling.cpp#L41-L77
[list]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/sql/aggregate/external/list_hash_aggregate_spill.test_slow#L10-L50
[stress]: https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/test/sql/aggregate/external/external_repartition_radix_grow.test_slow#L16-L45

**Architecture review.** The full sparse-root index did not complete. A focused graph of the buffer directory succeeded (81 nodes, 197 edges): it located `BlockMemory::CanUnload` and the call from `Unload` to `UnloadAndTakeBlock`. The [implementation of the overloads](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/block_handle.cpp#L124-L154) supplies the distinction a call graph cannot: only a qualifying temporary block is written before its memory charge is released. This does not establish that a particular SQL query took that path.

## Checkpoints

**Graph follow-up:** The connected daemon indexed only the sparse checkout's `src/storage/buffer` directory as `s06-duckdb-buffer`. The inbound trace from `UnloadAndTakeBlock` found `BlockMemory::Unload`; [the context-bearing overload invokes it and releases the returned buffer](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/storage/buffer/block_handle.cpp#L143-L154). The graph displayed the short overload, not a complete cross-directory spill trace. The operator-to-storage boundary above remains source-verified.

- 2026-12-01 19:51 IST | Acquisition | Verified the clone destination is ignored by the enclosing repository and did not already exist. Requested revision: `793e4b02a8a9619364bd0bce9209e8abf102bc78`. No runtime test yet; next: acquire and verify the sparse checkout.
- 2026-12-01 19:52 IST | I-001 | Verified shallow HEAD and origin; graph unavailable due to isolated-cache conflict. Switched to pinned file reads. No SQL run; next: distinguish row spill from aggregate-state export.
- 2026-12-01 19:54 IST | I-001 | Verified 24 pinned source line ranges and four independent API blob matches. Reviewed upstream assertions, not their execution. Next: run the count and scratch-quota pair on this revision; first-wave source investigation stops here.

## Full-tree checkpoint

**2026-12-01 21:11 IST | Lane B, independent reviewer C | Partial.** The coordinator's dispatch journal identifies Hilbert, `01a23240-2f74-7ef2-a4b6-8970493133db`, gpt-6.2-astra/high. RED: the original guide had no decision for dropping a count argument versus dropping a scan column. GREEN for source support only: I-002 and I-003 now trace those choices separately. No tests written or run. No deeper-pass decision accepted.

**Graph boundary.** The root smoke scan with 0.12.1 exited 1: the active account daemon used a different cache directory. No daemon was stopped. A separately named non-persistent graph restricted to the materialized distributive directory found 21 nodes and 44 edges; coverage for `count.cpp` reported `metadata_match`. The file hash matched the pinned blob. The trace found the edge from `CountPropagateStats` to `CountStarFun::GetFunction` but no inbound caller. Callback registration and indirect invocation are verified in the pinned sources linked under I-002, not inferred from that absence.

**Census.** [Manifest](coverage/duckdb--duckdb/manifest.json) and [receipt shard](coverage/duckdb--duckdb/0001.jsonl). The frozen tree matches fresh recursive Git output byte for byte. Of 18,914 paths: 9 text read, 0 nontext-inspected, 0 partial, 18,905 pending, 0 blocked. All nine rows match tree identity, blob size and exact byte extent. Next: `src/optimizer/statistics/operator/propagate_aggregate.cpp`, line 1 (byte 0), to distinguish group-key statistics from aggregate result statistics. Full coverage and independent review remain pending.
<!-- Current coverage and exact resume position are in the linked manifest. -->
