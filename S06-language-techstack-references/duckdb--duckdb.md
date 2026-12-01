# DuckDB: Decisions for aggregate execution and query planning

| When I need to... | Decision | What changes the choice |
| --- | --- | --- |
| Count more live groups than fit in memory | [I-001: Budget for live groups](#i-001-budget-for-live-groups) | Ordered input permits a streaming count; forbidden scratch rules out spill. |
| Remove an input from a count | [I-002: Prove the input cannot be null](#i-002-prove-the-input-cannot-be-null) | Keep the value for DISTINCT or when a row reaching the aggregate might contain NULL. |
| Prune scan columns after a late rewrite | [I-003: Rebuild positional maps after pruning](#i-003-rebuild-positional-maps-after-pruning) | A surviving consumer still needs the column; a rewrite that removes no references need not trigger this pruning pass. |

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
