# System design: decisions and sources

Choose a decision by the failure you need to prevent, not by the name of an architecture. This is a curated, non-exhaustive review of public production code, engineering writing and platform contracts, checked on 2026-12-01. The five guides contain 40 decisions, informed by 25 GitHub repositories and 26 public readings.

## Start with the workload

- [Web application system design](01-web-applications.md): A browser may render a result, remember it, and show it to another person.
- [Mobile apps and sync backends](02-mobile-apps-and-sync.md): A phone may be suspended after any local write or network request.
- [Backend service system design](03-backend-services.md): Trace one command from admission through its local transaction to any remote effect.
- [Data engineering system design](04-data-engineering.md): Separate four positions: where the source was read, what state was computed, which outputs are visible, and what may be replayed.
- [Analytics and metric system design](05-analytics-and-metrics.md): Before tuning a dashboard, establish who or what counts, once at which grain, as of which time.

For an end-to-end example, follow an offline order: [save the intent](02-mobile-apps-and-sync.md#m02), [deduplicate the command](03-backend-services.md#b01), [publish the committed change](03-backend-services.md#b02), [reconcile the snapshot and event stream](04-data-engineering.md#d01), then [count at order grain](05-analytics-and-metrics.md#a01). A draft ID, command ID, stream position and fact key answer different questions; no single one proves the order was counted exactly once.

## All decisions in one place

| Work item | What code should change? |
| --- | --- |
| W01 | [Give current requests publication rights](01-web-applications.md#w01) |
| W02 | [Separate local drafts from shared documents](01-web-applications.md#w02) |
| W03 | [Revalidate mutable navigation before reuse](01-web-applications.md#w03) |
| W04 | [Collapse refreshes for popular keys](01-web-applications.md#w04) |
| W05 | [Read back ambiguous form submissions](01-web-applications.md#w05) |
| W06 | [Reject stale edits before overwriting](01-web-applications.md#w06) |
| W07 | [Page through a stable ordering](01-web-applications.md#w07) |
| W08 | [Authorize history at query time](01-web-applications.md#w08) |
| M01 | [Read screens from local state](02-mobile-apps-and-sync.md#m01) |
| M02 | [Persist outbound intent before sending](02-mobile-apps-and-sync.md#m02) |
| M03 | [Advance cursors after applying changes](02-mobile-apps-and-sync.md#m03) |
| M04 | [Treat push as a refresh hint](02-mobile-apps-and-sync.md#m04) |
| M05 | [Choose conflicts by domain semantics](02-mobile-apps-and-sync.md#m05) |
| M06 | [Resume from the server offset](02-mobile-apps-and-sync.md#m06) |
| M07 | [Separate transport outcome from remote receipt](02-mobile-apps-and-sync.md#m07) |
| M08 | [Bound retries by failure class](02-mobile-apps-and-sync.md#m08) |
| B01 | [Constrain logical commands in storage](03-backend-services.md#b01) |
| B02 | [Commit domain events with state](03-backend-services.md#b02) |
| B03 | [Reconcile external effects before retrying](03-backend-services.md#b03) |
| B04 | [Budget time across retrying calls](03-backend-services.md#b04) |
| B05 | [Bound admission before buffering work](03-backend-services.md#b05) |
| B06 | [Partition along transactional ownership boundaries](03-backend-services.md#b06) |
| B07 | [Verify migrations before switching authority](03-backend-services.md#b07) |
| B08 | [Page on the broken promise](03-backend-services.md#b08) |
| D01 | [Reconcile snapshots with live changes](04-data-engineering.md#d01) |
| D02 | [Coordinate sink effects with checkpoints](04-data-engineering.md#d02) |
| D03 | [Define when late windows close](04-data-engineering.md#d03) |
| D04 | [Publish datasets by snapshot identity](04-data-engineering.md#d04) |
| D05 | [Select corrections before merging rows](04-data-engineering.md#d05) |
| D06 | [Replace stale projections after tombstones](04-data-engineering.md#d06) |
| D07 | [Version schemas against deployed readers](04-data-engineering.md#d07) |
| D08 | [Backfill into an isolated generation](04-data-engineering.md#d08) |
| A01 | [Declare the grain before joining](05-analytics-and-metrics.md#a01) |
| A02 | [Filter the intended aggregation stage](05-analytics-and-metrics.md#a02) |
| A03 | [Roll up counts before dividing](05-analytics-and-metrics.md#a03) |
| A04 | [Separate occurrence identity from grouping](05-analytics-and-metrics.md#a04) |
| A05 | [Join dimensions at event time](05-analytics-and-metrics.md#a05) |
| A06 | [Merge sketches for overlapping populations](05-analytics-and-metrics.md#a06) |
| A07 | [Version shared metric definitions explicitly](05-analytics-and-metrics.md#a07) |
| A08 | [Budget interactive queries by shape](05-analytics-and-metrics.md#a08) |

## GitHub implementation sources

The repository link opens the project; the evidence link opens the specific immutable source lines. These are bounded readings, not whole-repo audits. The last column identifies which decisions use them.

| GitHub repository | What to inspect | Used in |
| --- | --- | --- |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | [Pinned source](https://github.com/excalidraw/excalidraw/blob/ea74995af2260a06eae269a4fc814d7b574dbd71/packages/excalidraw/appState.ts#L260-L284). Local recovery and exported scene use different field projections. | [W02](01-web-applications.md#w02) |
| [grafana/grafana](https://github.com/grafana/grafana) | [Pinned source](https://github.com/grafana/grafana/blob/3545a0603c4e8cbfab4cad9c83f967d90f701c4d/public/app/features/query/state/PanelQueryRunner.ts#L368-L390). Installing a new result subscription supersedes the previous one; asynchronous setup is a separate boundary. | [W01](01-web-applications.md#w01) |
| [formbricks/formbricks](https://github.com/formbricks/formbricks) | [Pinned source](https://github.com/formbricks/formbricks/blob/c501eaad411d3fe0d81b0cf0a7ba0c40e3084b0c/packages/database/migration/20231003113835_add_single_use_id_to_survey/migration.sql#L7-L14). A survey and invitation identify a row. Row identity is not the finished flag. | [W05](01-web-applications.md#w05) |
| [zulip/zulip](https://github.com/zulip/zulip) | [Pinned source](https://github.com/zulip/zulip/blob/4b6fbb1a8f14df85854bc734449951ff03289c18/zerver/lib/narrow.py#L784-L812). Message queries distinguish historical access from personal delivery. | [W08](01-web-applications.md#w08) |
| [discourse/discourse](https://github.com/discourse/discourse) | [Pinned source](https://github.com/discourse/discourse/blob/7ef75abb25a7b8129e873024b96161aff9d91ede/lib/mini_sql_multisite_connection.rb#L25-L44). An after-commit callback follows the outer transaction; it is not a durable queue. | [B02](03-backend-services.md#b02) |
| [vendurehq/vendure](https://github.com/vendurehq/vendure) | [Pinned source](https://github.com/vendurehq/vendure/blob/0e5c675fa49ce13833bf8c7f71b29d34d73d65b3/packages/core/src/service/services/payment.service.ts#L203-L226). External settlement is invoked before the local payment transition. | [B03](03-backend-services.md#b03) |
| [postgres/postgres](https://github.com/postgres/postgres) | [Pinned source](https://github.com/postgres/postgres/blob/026b3b282a4a18801d22b85509dbf6868f48168e/src/backend/access/nbtree/nbtinsert.c#L190-L206). An immediate unique check arbitrates competing insertions; a prior read is not a reservation. | [B01](03-backend-services.md#b01), [D02](04-data-engineering.md#d02) |
| [temporalio/temporal](https://github.com/temporalio/temporal) | [Pinned source](https://github.com/temporalio/temporal/blob/873017418f37729b74e6d939f1d77a385914b82d/service/history/workflow/mutable_state_impl.go#L7213-L7248). Activity retry is decided from history and policy, not a remote provider receipt. | [B03](03-backend-services.md#b03), [B04](03-backend-services.md#b04) |
| [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector) | [Pinned source](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L131-L155). Admission, overflow and downstream export are separate decisions. | [B05](03-backend-services.md#b05), [B08](03-backend-services.md#b08) |
| [debezium/debezium](https://github.com/debezium/debezium) | [Pinned source](https://github.com/debezium/debezium/blob/ec4585219c79f154f7c0f0e88ee3dfeef0f49d57/debezium-connector-common/src/main/java/io/debezium/pipeline/source/snapshot/incremental/AbstractIncrementalSnapshotChangeEventSource.java#L202-L211). An overlapping streamed key removes its buffered snapshot copy inside the chunk. | [D01](04-data-engineering.md#d01) |
| [apache/flink](https://github.com/apache/flink) | [Pinned source](https://github.com/apache/flink/blob/baa408c46db59ba0304b5b8a9048b2e5c0aca770/flink-runtime/src/main/java/org/apache/flink/streaming/runtime/operators/windowing/WindowOperator.java#L612-L627). Cleanup time and the current watermark determine whether a window can still change. | [D03](04-data-engineering.md#d03) |
| [apache/iceberg](https://github.com/apache/iceberg) | [Pinned source](https://github.com/apache/iceberg/blob/86b1939d2404459160ed25c35d5307a74351a709/core/src/main/java/org/apache/iceberg/BaseTransaction.java#L350-L383). Snapshot publication and unknown commit outcomes constrain safe cleanup. | [D04](04-data-engineering.md#d04), [D08](04-data-engineering.md#d08) |
| [apache/kafka](https://github.com/apache/kafka) | [Pinned source](https://github.com/apache/kafka/blob/985c808378e55197c87a5bfb61df50c81b69d7be/storage/src/main/java/org/apache/kafka/storage/internals/log/Cleaner.java#L577-L604). Compaction can discard older values and eventually delete markers. | [D06](04-data-engineering.md#d06) |
| [dbt-labs/dbt](https://github.com/dbt-labs/dbt) | [Pinned source](https://github.com/dbt-labs/dbt/blob/ca1ac9dc9f6be41b133e33c49d24637246b75bff/tests/functional/adapter/incremental/test_incremental_unique_id.py#L9-L29). A unique key matches only candidates admitted by an incremental predicate; Python Core v1.10.0. | [D05](04-data-engineering.md#d05), [D08](04-data-engineering.md#d08) |
| [metabase/metabase](https://github.com/metabase/metabase) | [Pinned source](https://github.com/metabase/metabase/blob/b052d762229aade7103963f2adb53fd3b105cb35/src/metabase/driver/sql/query_processor.clj#L2292-L2328). An outer stage can filter the grouped relation, not the source rows. | [A01](05-analytics-and-metrics.md#a01), [A02](05-analytics-and-metrics.md#a02) |
| [getsentry/sentry](https://github.com/getsentry/sentry) | [Pinned source](https://github.com/getsentry/sentry/blob/c7802f3a2e6a18a2903cecd14ae1872b6c2ce8a4/tests/sentry/event_manager/test_event_manager_grouping.py#L154-L180). Distinct events can share an issue; user-facing group and occurrence counts differ. | [A04](05-analytics-and-metrics.md#a04) |
| [duckdb/duckdb](https://github.com/duckdb/duckdb) | [Pinned source](https://github.com/duckdb/duckdb/blob/793e4b02a8a9619364bd0bce9209e8abf102bc78/src/execution/radix_partitioned_hashtable.cpp#L669-L717). A high-cardinality hash aggregate can repartition under memory pressure. | [A08](05-analytics-and-metrics.md#a08) |
| [android/nowinandroid](https://github.com/android/nowinandroid) | [Pinned source](https://github.com/android/nowinandroid/blob/2982e63cb691ad49cd009aab43dc206fee6699c2/core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/repository/OfflineFirstNewsRepository.kt#L56-L77). The Android repository observes local news. The [sync helper](https://github.com/android/nowinandroid/blob/2982e63cb691ad49cd009aab43dc206fee6699c2/core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/SyncUtilities.kt#L86-L104) applies changes before advancing the cursor. | [M01](02-mobile-apps-and-sync.md#m01), [M03](02-mobile-apps-and-sync.md#m03) |
| [tus/tusd](https://github.com/tus/tusd) | [Pinned source](https://github.com/tus/tusd/blob/209b90d186d36d0935ee14ca1fc02b296d07a44c/pkg/handler/unrouted_handler.go#L770-L817). The Go server compares the supplied upload offset with its own before accepting more bytes. | [M06](02-mobile-apps-and-sync.md#m06), [M07](02-mobile-apps-and-sync.md#m07) |
| [automerge/automerge](https://github.com/automerge/automerge) | [Pinned source](https://github.com/automerge/automerge/blob/0af6d0e0dafe34d44a1547e3a2f31a431f9eae7d/rust/automerge/src/sync.rs#L4-L24). The document sync protocol maintains state per peer and assumes reliable in-order transport. | [W06](01-web-applications.md#w06), [M05](02-mobile-apps-and-sync.md#m05) |
| [apache/datasketches-java](https://github.com/apache/datasketches-java) | [Pinned source](https://github.com/apache/datasketches-java/blob/028462110b0a995dcf49caecd3c59cbaf49ccea0/src/main/java/org/apache/datasketches/hll/HllUnion.java#L35-L55). Union merges compatible HLL sketches; the result describes unique members, not their names. | [A06](05-analytics-and-metrics.md#a06) |
| [vitessio/vitess](https://github.com/vitessio/vitess) | [Pinned source](https://github.com/vitessio/vitess/blob/d796af1812c2eda6b4f1df1b758e8506237fbec8/go/vt/vtctl/workflow/traffic_switcher.go#L787-L817). Changing migration routing is a distinct step from copying rows. | [B06](03-backend-services.md#b06), [B07](03-backend-services.md#b07) |
| [dbt-labs/metricflow](https://github.com/dbt-labs/metricflow) | [Pinned source](https://github.com/dbt-labs/metricflow/blob/597c1745bc6acd038ed390078acae0f1e72f732f/metricflow_semantics/aggregation_properties.py#L6-L16). The semantic model distinguishes unaggregated, partial and complete aggregation states; inspect grain before reusing a result. | [A03](05-analytics-and-metrics.md#a03), [A07](05-analytics-and-metrics.md#a07) |
| [GoogleChrome/workbox](https://github.com/GoogleChrome/workbox) | [Pinned source](https://github.com/GoogleChrome/workbox/blob/4ea3138a120fd2c87389b54130e25f47e0fd7089/packages/workbox-strategies/src/StaleWhileRevalidate.ts#L78-L111). Cached responses and network refresh are separate paths in the service-worker strategy. | [W03](01-web-applications.md#w03) |
| [nextcloud/ios](https://github.com/nextcloud/ios) | [Pinned source](https://github.com/nextcloud/ios/blob/89fce45cf72922d06bbb6f05d6d659d1465c1d8e/BackgroundUploadExtension/BackgroundUploadExtension%2BResults.swift#L34-L51). An iOS upload extension distinguishes authentication failures from a provider-specific completion receipt. | [M07](02-mobile-apps-and-sync.md#m07), [M08](02-mobile-apps-and-sync.md#m08) |

## Engineering blogs and primary reading

First-party case studies explain constraints; platform guides and protocols establish specific contracts. A report from a large operator is a comparison, not a reason to copy its scale.

| Article or document | Source type | Why read it? | Used in |
| --- | --- | --- | --- |
| [React Router: Race Conditions](https://reactrouter.com/explanation/race-conditions) | Maintainer guide | Stale UI responses versus server work that may still finish. | [W01](01-web-applications.md#w01) |
| [web.dev: Handling navigation requests](https://web.dev/articles/handling-navigation-requests) | Engineering article | Decide which navigation responses can safely come from a cache. | [W03](01-web-applications.md#w03) |
| [Cloudflare: Sometimes I cache](https://blog.cloudflare.com/sometimes-i-cache) | Engineering blog | A production trade-off between a refresh lock and probabilistic early refresh. | [W04](01-web-applications.md#w04) |
| [GitLab: Keyset pagination](https://docs.gitlab.com/development/database/keyset_pagination/) | Maintainer guide | Stable tie-breakers, query plan costs and offset-pagination trade-offs. | [W07](01-web-applications.md#w07) |
| [IETF: HTTP Semantics, If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match) | Protocol | Preconditions for state changes when concurrent editors share a resource. | [W06](01-web-applications.md#w06) |
| [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first) | Platform guide | Local reads, queued writes and conflict policies are separate decisions. | [M01](02-mobile-apps-and-sync.md#m01), [M02](02-mobile-apps-and-sync.md#m02), [M03](02-mobile-apps-and-sync.md#m03), [M04](02-mobile-apps-and-sync.md#m04), [M08](02-mobile-apps-and-sync.md#m08) |
| [Dropbox: Rewriting the heart of our sync engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine) | Engineering blog | A practitioner's account of explicit sync invariants and deterministic simulation. | [M03](02-mobile-apps-and-sync.md#m03) |
| [Apple: Pushing background updates to your app](https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app) | Platform guide | Background delivery is not guaranteed; never count a push as delivery of data. | [M04](02-mobile-apps-and-sync.md#m04) |
| [Ink & Switch: Local-first software](https://www.inkandswitch.com/essay/local-first/) | Research essay | Ownership, local access and concurrent editing; not a blanket endorsement of CRDTs. | [M05](02-mobile-apps-and-sync.md#m05) |
| [tus: Resumable Upload Protocol](https://tus.io/protocols/resumable-upload) | Protocol | Read the authoritative offset before resuming; extension support is negotiated. | [M06](02-mobile-apps-and-sync.md#m06) |
| [Shopify: Building resilient GraphQL APIs using idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency) | Engineering blog | Persist the identity and recovery progress of a business operation. | [W05](01-web-applications.md#w05), [M02](02-mobile-apps-and-sync.md#m02), [B01](03-backend-services.md#b01), [B03](03-backend-services.md#b03) |
| [Chris Richardson: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) | Pattern essay | Atomically record business change and pending event; relay delivery can repeat. | [B02](03-backend-services.md#b02) |
| [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) | Engineering essay | Budget deadlines and retries across a call chain instead of multiplying them. | [M08](02-mobile-apps-and-sync.md#m08), [B04](03-backend-services.md#b04), [B05](03-backend-services.md#b05) |
| [GitHub: Partitioning relational databases to handle scale](https://github.blog/engineering/infrastructure/partitioning-githubs-relational-databases-scale/) | Engineering blog | Move related tables together; study the cost of splitting a transaction boundary. | [B06](03-backend-services.md#b06), [B07](03-backend-services.md#b07) |
| [Stripe: Online migrations at scale](https://stripe.com/blog/online-migrations) | Engineering blog | Separate incremental population, validation and switching live reads/writes. | [B07](03-backend-services.md#b07), [D08](04-data-engineering.md#d08) |
| [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) | Practitioner book | Monitor user-visible symptoms separately from component causes. | [B08](03-backend-services.md#b08) |
| [Debezium: Incremental Snapshots](https://debezium.io/blog/2021/10/07/incremental-snapshots/) | Maintainer blog | Chunked snapshots intersect real-time change capture; resolve the overlap. | [D01](04-data-engineering.md#d01), [D05](04-data-engineering.md#d05) |
| [Flink: End-to-end exactly-once processing](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/) | Maintainer blog | Historic design rationale for checkpoint-aware sinks, not a guarantee for all connectors. | [D02](04-data-engineering.md#d02), [D03](04-data-engineering.md#d03) |
| [Iceberg: Reliability](https://iceberg.apache.org/docs/latest/reliability/) | Maintainer guide | Publishing a table state with an atomic metadata update. | [D04](04-data-engineering.md#d04) |
| [Confluent: Schema compatibility](https://developer.confluent.io/patterns/event-stream/schema-compatibility/) | Maintainer guide | Which reader must understand which writer, and why deployment order matters. | [D07](04-data-engineering.md#d07) |
| [Kafka: Log compaction design](https://kafka.apache.org/44/design/design/) | Maintainer guide | Conditions for seeing deletes while replaying compacted partitions. | [D06](04-data-engineering.md#d06) |
| [Ralph Kimball: Fact Tables](https://www.kimballgroup.com/2008/11/fact-tables/) | Practitioner article | Declare the grain before choosing measures or join keys. | [A01](05-analytics-and-metrics.md#a01), [A02](05-analytics-and-metrics.md#a02), [A05](05-analytics-and-metrics.md#a05) |
| [Kimball Group: Slowly Changing Dimensions](https://www.kimballgroup.com/2005/03/slowly-changing-dimensions-are-not-always-as-easy-as-1-2-3/) | Practitioner article | Decide whether a dimension correction should restate history or preserve it. | [A05](05-analytics-and-metrics.md#a05) |
| [dbt Labs: How the dbt Semantic Layer works](https://www.getdbt.com/blog/how-the-dbt-semantic-layer-works) | Maintainer blog | Model metrics and permitted dimension paths centrally rather than repeating dashboard SQL. | [A03](05-analytics-and-metrics.md#a03), [A07](05-analytics-and-metrics.md#a07) |
| [DataSketches: Major sketch families](https://datasketches.apache.org/docs/Architecture/MajorSketchFamilies.html) | Maintainer guide | Union, intersection and membership are different requirements; choose accordingly. | [A06](05-analytics-and-metrics.md#a06) |
| [LinkedIn: Open sourcing Pinot](https://engineering.linkedin.com/pinot/open-sourcing-pinot-scaling-wall-real-time-analytics) | Engineering blog | Serving real-time aggregates is a different workload from exploratory scans. | [A08](05-analytics-and-metrics.md#a08) |

## Reading the evidence

The product lens asks what the user sees; the operator lens asks what is durable or bounded; the skeptical lens changes one constraint to see if the answer flips. Entries give a recommendation, an alternative and a check. Source descriptions in the tables identify what was inspected, not proof that each recommended design is deployed upstream. Read-before-run, graph coverage and test limits matter. Prior S06 evidence was reused for existing projects; new mobile, migration, cache and sketch examples were inspected at explicit GitHub revisions. Graph traces were rechecked for Grafana, Discourse, Flink and Metabase, not claimed for every repo. No production traffic or full upstream suites were run.
