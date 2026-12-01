# Backend service system design

Trace one command from admission through its local transaction to any remote effect. Atomicity ends at a resource boundary; retries, capacity and migration design must name what happens on the other side.

[All patterns, GitHub repositories and engineering articles](README.md). The decisions below are recommendations drawn from the linked implementations or author accounts. Checks are proposed unless explicitly marked as run.

## Find your decision

| When you are deciding... | Read |
| --- | --- |
| Two service instances accept one business instruction | [Constrain logical commands in storage](#b01) |
| A committed order must eventually notify another service | [Commit domain events with state](#b02) |
| A payment provider succeeded but local finalization timed out | [Reconcile external effects before retrying](#b03) |
| Small dependency failures trigger long request stalls | [Budget time across retrying calls](#b04) |
| A slow dependency turns temporary load into rising memory | [Bound admission before buffering work](#b05) |
| One database has outgrown its operational limits | [Partition along transactional ownership boundaries](#b06) |
| A busy service must change its storage model | [Verify migrations before switching authority](#b07) |
| The fleet looks healthy while users cannot finish checkout | [Page on the broken promise](#b08) |

<a id="b01"></a>

### B01 · Constrain logical commands in storage

Persist a non-null key scoped to the client and operation. Let a uniqueness constraint arbitrate insertion; compare the saved parameters before treating a collision as success. A preflight SELECT does not reserve the key.

**Choose differently when:** Two identical payments may represent two valid instructions. Use separate operation IDs; a hash of the amount and date is not their identity.

**Distinguishing check:** Race two requests with one key. Compare both payloads and all stored effects; a conflicting payload must not silently receive the earlier result.

Evidence: [postgres/postgres](https://github.com/postgres/postgres/blob/026b3b282a4a18801d22b85509dbf6868f48168e/src/backend/access/nbtree/nbtinsert.c#L190-L206); [Shopify: Building resilient GraphQL APIs using idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency).

<a id="b02"></a>

### B02 · Commit domain events with state

Write the order and an outbox event in one local transaction. A separate relay publishes it; give its consumer a durable event identity because a crash between publish and marking sent can cause redelivery. This buys recoverability, not exactly-once transport.

**Choose differently when:** For a best-effort alert, an after-outer-commit callback may suffice. It avoids publishing on rollback but leaves a gap between commit and enqueue.

**Distinguishing check:** Roll back once, fail the broker once after commit, then terminate the relay after publish. Expect zero events for the rollback, eventual publication of the committed event, and one downstream effect.

Evidence: [discourse/discourse](https://github.com/discourse/discourse/blob/7ef75abb25a7b8129e873024b96161aff9d91ede/lib/mini_sql_multisite_connection.rb#L25-L44); [Chris Richardson: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html).

<a id="b03"></a>

### B03 · Reconcile external effects before retrying

Persist one provider operation identity per intended movement. Resume at a recovery point by asking the effect owner for a receipt or reusing its supported idempotency key. Workflow history or a local settled row cannot prove how often a provider acted.

**Choose differently when:** If there is no reliable readback or replay contract, move the operation to pending reconciliation. If all effects are local, a single transaction is simpler.

**Distinguishing check:** Fake a provider that records a receipt, then make local commit fail. Recover and check accepted receipts and amounts, not just handler invocations.

Evidence: [vendurehq/vendure](https://github.com/vendurehq/vendure/blob/0e5c675fa49ce13833bf8c7f71b29d34d73d65b3/packages/core/src/service/services/payment.service.ts#L203-L226); [temporalio/temporal](https://github.com/temporalio/temporal/blob/873017418f37729b74e6d939f1d77a385914b82d/service/history/workflow/mutable_state_impl.go#L7213-L7248); [Shopify: Building resilient GraphQL APIs using idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency).

<a id="b04"></a>

### B04 · Budget time across retrying calls

Give the outer request a deadline. Pass the remaining budget downstream, retry at one chosen layer for retryable operations, and use bounded backoff with jitter. Reserve time to return the result; a fresh full timeout per hop can outlive the caller.

**Choose differently when:** A durable asynchronous job can have a much longer completion goal than HTTP. Return a job ID, store progress, and still bound individual attempts.

**Distinguishing check:** Configure three layers that could each make three attempts. Fail the leaf and count actual calls and elapsed time; verify the chosen layer stays within its budget rather than producing up to 27 attempts.

Evidence: [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/); [temporalio/temporal](https://github.com/temporalio/temporal/blob/873017418f37729b74e6d939f1d77a385914b82d/service/history/workflow/mutable_state_impl.go#L7213-L7248).

<a id="b05"></a>

### B05 · Bound admission before buffering work

Choose the capacity unit explicitly: requests, items, or bytes. Reject, shed, or block before expensive work starts. OpenTelemetry's sending queue distinguishes a rejected offer from a downstream send failure. Keep separate counters for the two.

**Choose differently when:** If work cannot be dropped, durably spool within a storage budget or propagate backpressure. An unbounded durable queue moves the limit to disk and recovery time.

**Distinguishing check:** Hold the sink, enqueue one oversized item and a burst of small ones, then restart. Check admitted IDs, rejected IDs, live bytes and recovered IDs separately.

Evidence: [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L131-L155); [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

<a id="b06"></a>

### B06 · Partition along transactional ownership boundaries

Map which writes must commit together before moving tables or choosing a shard key. Keep those writes colocated; use ownership keys in routing APIs. GitHub's partitioning account is a case study in table-group moves, not proof every product needs sharding.

**Choose differently when:** Exhaust indexing, query-shape and workload isolation options first when the present database can still meet the requirement. A split introduces cross-partition reads, rebalancing and operations work.

**Distinguishing check:** Trace a high-value write before and after a proposed split. If one previously atomic operation now needs two owners, either redesign its invariant or keep the data together.

Evidence: [GitHub: Partitioning relational databases to handle scale](https://github.blog/engineering/infrastructure/partitioning-githubs-relational-databases-scale/); [vitessio/vitess](https://github.com/vitessio/vitess/blob/d796af1812c2eda6b4f1df1b758e8506237fbec8/go/vt/vtctl/workflow/traffic_switcher.go#L787-L817).

<a id="b07"></a>

### B07 · Verify migrations before switching authority

Separate compatible schema expansion, copying historic rows, catching up changes, verification and the routing switch. Define which store is authoritative at each step and whether rollback can read new writes. Dual writing alone does not establish equality.

**Choose differently when:** A short planned outage with a small dataset may be safer than a long dual-write period. Once accepted writes exist only on the new side, switching back without reconciliation loses them.

**Distinguishing check:** Modify a row while its backfill is paused. Compare values and deletes at the same logical position, then test the reversal path after a new-only write.

Evidence: [Stripe: Online migrations at scale](https://stripe.com/blog/online-migrations); [GitHub: Partitioning relational databases to handle scale](https://github.blog/engineering/infrastructure/partitioning-githubs-relational-databases-scale/); [vitessio/vitess](https://github.com/vitessio/vitess/blob/d796af1812c2eda6b4f1df1b758e8506237fbec8/go/vt/vtctl/workflow/traffic_switcher.go#L787-L817).

<a id="b08"></a>

### B08 · Page on the broken promise

Measure successful user outcomes and their latency for the critical path, then use saturation, queue depth and dependency telemetry to diagnose. Include asynchronously failed or perpetually pending outcomes; an HTTP 202 is only admission. Budget metric label cardinality.

**Choose differently when:** Page on an internal leading signal when it predicts imminent irreversible loss and there is a concrete action. Keep noisy diagnostic counters off the pager otherwise.

**Distinguishing check:** Return successful HTTP acknowledgements while a worker stops completing orders. The completion signal should deteriorate before a user report; a CPU-only dashboard can stay green.

Evidence: [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/); [open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector/blob/8c09350cebc1dc0b2423c637ee2b5b24f5d669bc/exporter/exporterhelper/internal/queue/memory_queue.go#L131-L155).

## Worked example

For a payment API, three superficially green observations can coexist with a broken service: a 202 response, an event in the broker, and a settled row. Track each, but judge the promise against one intended movement and its reconciled receipt. A database migration should preserve that invariant even when an old handler and a new handler process different attempts.
