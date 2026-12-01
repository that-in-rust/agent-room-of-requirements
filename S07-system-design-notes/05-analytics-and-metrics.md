# Analytics and metric system design

Before tuning a dashboard, establish who or what counts, once at which grain, as of which time. Two fast, repeatable queries can faithfully compute two different business facts.

[All patterns, GitHub repositories and engineering articles](README.md). The decisions below are recommendations drawn from the linked implementations or author accounts. Checks are proposed unless explicitly marked as run.

## Find your decision

| When you are deciding... | Read |
| --- | --- |
| Revenue changes when a dashboard adds a dimension | [Declare the grain before joining](#a01) |
| A threshold applies to customers rather than transactions | [Filter the intended aggregation stage](#a02) |
| A conversion rate must roll up across unequal cohorts | [Roll up counts before dividing](#a03) |
| An issue count and an event count disagree | [Separate occurrence identity from grouping](#a04) |
| A customer changed plans between purchase and reporting | [Join dimensions at event time](#a05) |
| Daily unique users must roll up to a month | [Merge sketches for overlapping populations](#a06) |
| Finance and product use different definitions of active | [Version shared metric definitions explicitly](#a07) |
| A fast dashboard slows down when users add high-cardinality breakdowns | [Budget interactive queries by shape](#a08) |

<a id="a01"></a>

### A01 · Declare the grain before joining

Write down what one row represents before choosing a join: one paid order, one line item or one payment attempt. To count order revenue for orders containing a SKU, use an existence filter; if joining child totals, reduce them to one row per order first. A unique order ID does not make a joined result unique.

**Choose differently when:** Revenue by SKU needs a line-level measure or an explicit allocation rule for discounts and shipping. Repeating the entire order amount per SKU is not an allocation.

**Distinguishing check:** Join two equal-priced orders to three items. The expected revenue is 2,400 cents; the naive join gives 3,600. `SUM(DISTINCT cents)` silently undercounts equal-priced orders at 1,200. See the executed fixture below.

Evidence: [Ralph Kimball: Fact Tables](https://www.kimballgroup.com/2008/11/fact-tables/); [metabase/metabase](https://github.com/metabase/metabase/blob/b052d762229aade7103963f2adb53fd3b105cb35/src/metabase/driver/sql/query_processor.clj#L2292-L2328).

<a id="a02"></a>

### A02 · Filter the intended aggregation stage

Use an input filter for eligible events and a grouped filter for eligible groups. To find customers with at least 100 in qualifying spend, filter qualifying charges first, group by customer, then compare the sum to 100. Keep both stages visible in the query or semantic model.

**Choose differently when:** A threshold on individual purchases belongs before grouping. Conditions such as refund status may need a first stage that resolves charge and refund records into the declared economic fact.

**Distinguishing check:** Give one customer two qualifying purchases of 60 each. They pass a customer-spend threshold of 100 and fail a per-purchase threshold of 100. Assert their identity, not just the final row count.

Evidence: [metabase/metabase](https://github.com/metabase/metabase/blob/b052d762229aade7103963f2adb53fd3b105cb35/src/metabase/driver/sql/query_processor.clj#L2292-L2328); [Ralph Kimball: Fact Tables](https://www.kimballgroup.com/2008/11/fact-tables/).

<a id="a03"></a>

### A03 · Roll up counts before dividing

Persist numerator and denominator at a grain that supports the requested rollup. Sum both separately and divide once; make zero eligibility explicit as undefined. Require matching time windows, eligibility rules and units on both sides.

**Choose differently when:** An unweighted mean of store conversion rates is valid when the business question intentionally gives every store equal weight. If the unit is a unique person and cohorts overlap, aggregate eligibility by person first; adding cohort counts is not safe.

**Distinguishing check:** For cohorts 1/2 and 9/90, the pooled rate is 10/92, about 10.87%. The average cohort rate is 30%. Give the metrics distinct labels and assert both outputs.

Evidence: [dbt-labs/metricflow](https://github.com/dbt-labs/metricflow/blob/597c1745bc6acd038ed390078acae0f1e72f732f/metricflow_semantics/aggregation_properties.py#L6-L16); [dbt Labs: How the dbt Semantic Layer works](https://www.getdbt.com/blog/how-the-dbt-semantic-layer-works).

<a id="a04"></a>

### A04 · Separate occurrence identity from grouping

Assign an identity to the occurrence for replay detection, then a separate grouping key for triage. Count accepted distinct occurrences to describe volume and count groups to describe distinct problems. Sentry's test demonstrates separate events grouped together; your ingestion contract still owns replay behavior.

**Choose differently when:** If sampling happens before collection, counted events describe the sample. A weighted estimate and an exact observed count are different products. Version a revised grouping rule when longitudinal comparisons matter.

**Distinguishing check:** Send occurrences e1 and e2 with one fingerprint, then replay e1. A pipeline promising replay deduplication should report two events and one group, not one event or three events. Change the grouping rule without changing the underlying occurrence count.

Evidence: [getsentry/sentry](https://github.com/getsentry/sentry/blob/c7802f3a2e6a18a2903cecd14ae1872b6c2ce8a4/tests/sentry/event_manager/test_event_manager_grouping.py#L154-L180).

<a id="a05"></a>

### A05 · Join dimensions at event time

For historical attribution keep dimension versions with non-overlapping half-open validity intervals per business key. Match `valid_from <= event_time` and `event_time < valid_to` (or no end). Retain an unknown bucket for late dimensions and define whether corrected history may be republished.

**Choose differently when:** A current-account dashboard may intentionally reclassify old sales using today's owner. If the question is what the analyst knew on the reporting date, event time alone is insufficient: retain the recording time or the published report snapshot too.

**Distinguishing check:** Upgrade at midnight and ingest yesterday's purchase tomorrow. Yesterday must use the old plan; an event exactly at midnight must match only the new plan. Assert one dimension match per fact, including the boundary.

Evidence: [Kimball Group: Slowly Changing Dimensions](https://www.kimballgroup.com/2005/03/slowly-changing-dimensions-are-not-always-as-easy-as-1-2-3/); [Ralph Kimball: Fact Tables](https://www.kimballgroup.com/2008/11/fact-tables/).

<a id="a06"></a>

### A06 · Merge sketches for overlapping populations

For approximate distinct counts store mergeable sketches using the same identifier definition, hashing conventions and compatible precision. Union sketches across overlapping partitions, then estimate once. Preserve the stated error characteristics and the time range.

**Choose differently when:** Use exact distinct IDs for an entitlement or billing decision that requires exactness. HLL union is not a way to list members or subtract a deleted user; choose a different representation or rebuild from retained inputs if removal is required.

**Distinguishing check:** Use sets {a,b} and {b,c}. The exact union is three, not four. For larger fixtures compare estimates against known cardinalities across trials and the documented error bounds; don't require exact answers from a sketch.

Evidence: [apache/datasketches-java](https://github.com/apache/datasketches-java/blob/028462110b0a995dcf49caecd3c59cbaf49ccea0/src/main/java/org/apache/datasketches/hll/HllUnion.java#L35-L55); [DataSketches: Major sketch families](https://datasketches.apache.org/docs/Architecture/MajorSketchFamilies.html).

<a id="a07"></a>

### A07 · Version shared metric definitions explicitly

Give a published metric an owner, grain, eligibility rule, time zone, filters and supported joins. A semantic layer can express the reusable query, but it cannot decide whether refunded orders count. When meaning changes, publish a named revision and run both definitions side by side over a fixed period.

**Choose differently when:** An exploratory notebook can keep a local definition if it is clearly labeled and has no downstream promises. Promote it when another report, alert or decision starts to depend on its meaning.

**Distinguishing check:** Make a golden dataset with one refund, one repeat customer and one event on a reporting-day boundary. Compare old and new versions per cohort; a compensating difference can make their top-line totals look identical.

Evidence: [dbt-labs/metricflow](https://github.com/dbt-labs/metricflow/blob/597c1745bc6acd038ed390078acae0f1e72f732f/metricflow_semantics/aggregation_properties.py#L6-L16); [dbt Labs: How the dbt Semantic Layer works](https://www.getdbt.com/blog/how-the-dbt-semantic-layer-works).

<a id="a08"></a>

### A08 · Budget interactive queries by shape

Separate bounded dashboard shapes from exploratory scans. Start with a measured aggregate on the existing engine. Track distinct groups, peak memory, spill bytes, concurrency and tail latency before introducing a serving store or rollup. Keep raw facts available for drill-down and correction.

**Choose differently when:** A hot, repeated low-latency slice may justify a real-time serving index. A sporadic broad query may be cheaper as an asynchronous export; a precomputed cube of every high-cardinality combination can exceed the source data in size.

**Distinguishing check:** Hold input rows constant and increase distinct groups from hundreds to millions. Measure memory and latency with concurrent readers, then compare with a preaggregation at the required grain. Confirm that unsupported breakdowns cannot silently reuse the coarser table.

Evidence: [duckdb/duckdb](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L669-L717); [LinkedIn: Open sourcing Pinot](https://engineering.linkedin.com/pinot/open-sourcing-pinot-scaling-wall-real-time-analytics).

## Worked example

Two SQLite fixtures were run locally against an in-memory database. They test the arithmetic and cardinality of the recommendations, not an upstream engine or a production dataset.

```sql
WITH orders(id, cents) AS (VALUES (10,1200),(11,1200)),
     items(order_id, sku) AS (VALUES (10,'a'),(10,'b'),(11,'a'))
SELECT (SELECT SUM(cents) FROM orders) AS order_total,
       SUM(cents) AS joined_total, SUM(DISTINCT cents) AS distinct_amounts
FROM orders JOIN items ON items.order_id = orders.id;
-- Observed: 2400 | 3600 | 1200

WITH batches(converted, eligible) AS (VALUES (1,2),(9,90))
SELECT 1.0 * SUM(converted) / NULLIF(SUM(eligible),0) AS pooled_rate,
       AVG(1.0 * converted / NULLIF(eligible,0)) AS mean_cohort_rate
FROM batches;
-- Observed: 0.108695652173913 | 0.3
```

The first query changes the number of rows carrying each amount; the second changes the weight assigned to each cohort. Neither mistake requires bad source data. They require different fixes.
