# S06: Architecture-first engineering field guides

**Product:** 32 standalone Markdown guides, one per immutable [repository pin](CLONE_SCOPE.md), for an engineer or LLM deciding what code to write. Start with a promise the system makes. Follow it to the code that enforces it. Explain what another engineer should do differently because of what you found.

## What a reader gets

1. **Architecture and Guarantees.** In a few paragraphs, explain the system's purpose, its important components, where state or effects are owned, and what crosses those boundaries. Support the map with pinned paths. Distinguish confirmed relationships from plausible ones. A package inventory alone is not a map.
2. **A consequential journey.** Follow a recognizable operation from an entry point to a decision, the resulting effect, and a failure or contrasting path. Show where a local mechanism stops providing a system guarantee. This walkthrough can introduce several independent decisions.
3. **Find the Decision.** Index entries by task and reversal condition. Preserve stable local IDs and use descriptive handles of at least four words. A guide must work without the graph, chat, or local clone.
4. **Developed decisions.** Be generous where two credible implementations diverge. Show what to write, the enforcing owner, what breaks otherwise, the cost accepted, when an alternative wins, and a check that tells them apart. A signature, short sequence or small example is better than a generic slogan. Include architecture, procedure and language idioms when the evidence justifies each.

For example, in [ripgrep's pinned serializer](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/crates/printer/src/jsont.rs#L163-L219), a JSON printer distinguishes valid text from arbitrary bytes. That preserves bytes a consumer might need to match again. It does not promise round-tripping non-Unix paths, where the path conversion is lossy. The [consumer test](https://github.com/BurntSushi/ripgrep/blob/3e85c6c148fdce38a99ceeb9d2780dc7b03b4a4f/tests/json.rs#L515-L555) shows the exact invalid byte and its offsets. Copy this specificity, not this topic.

## What earns an entry

- Start with a practical task, not an API name. Reliability is the default preference; name the actual objective when it is instead latency, memory, throughput, storage, correctness under concurrency, portability, or domain semantics. Describe workload and cost; don't manufacture benchmark results.
- Trace the implementation and a real caller or consumer. Look for a test, failure branch or counterexample. Cite immutable file and line links beside the claim. Separate observed behavior, inferred rationale and recommended transfer; distinguish tests read, run and proposed. For framework-wide advice, verify the versioned contract; otherwise narrow the claim.
- Count two entries only if an engineer could get one right and the other wrong. Multiple citations can support one decision. Do not promote an idea to reach a quota. Application journeys and infrastructure failure mechanisms are equally valuable.
- A fresh pass means **zero inherited architecture assessments**, not zero useful writing. Recheck existing prose against the pin. Preserve, strengthen, narrow, merge or correct it. A retitled entry is not new; record merged IDs and their surviving destination.
- An independent reviewer must be able to use a decision in an unfamiliar scenario, name a condition that changes the answer, and find the evidence. An entry spot-check does not accept a whole guide.

## Deeper-pass research SOP

Use the [research SOP](GOAL.md) for execution. Six GPT-6.2 Astra researchers at High reasoning effort, one author per column below. Each completes an architecture map and at least one evidenced journey in **every repo in their lane before going back for depth**. Lanes move independently; there is no pilot or cross-lane gate. The seven focused comparisons narrow the advice published, not the inventory read.

| Work order | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `formbricks/formbricks` | `duckdb/duckdb` | `apache/fineract` | `vendurehq/vendure` | `excalidraw/excalidraw` | `sqlite/sqlite` |
| 2 | `apache/iggy` | `BurntSushi/ripgrep` | `debezium/debezium` | `zed-industries/zed` | `grafana/grafana` | `torvalds/linux` |
| 3 | `LadybirdBrowser/ladybird` | `mozilla-firefox/firefox` | `dbt-labs/dbt` | `getsentry/sentry` | `discourse/discourse` | `apache/iceberg` |
| 4 | `metabase/metabase` | `apache/kafka` | `lakehq/sail` | `nodejs/node` | `spring-projects/spring-framework` | `mysql/mysql-server` |
| 5 | `zulip/zulip` | `postgres/postgres` | `temporalio/temporal` | `apache/flink` | `kubernetes/kubernetes` | `open-telemetry/opentelemetry-collector` |
| 6 | `hyperium/hyper` | `tokio-rs/bytes` | - | - | - | - |

B reviews A, C reviews B, D reviews C, A reviews D; F reviews E and E reviews F. Never self-accept. When a repo is blocked, save its next exact read, advance the lane, and return to it. The coordinator owns [PROGRESS.md](PROGRESS.md). No extra per-repo planning documents or combined field guide.

## Acceptance

The architecture sweep is complete only when each of the 32 guides has a pinned, source-supported map and journey. The **entire** exercise is complete only when all 32 have also undergone independent evidence and transfer review, all material responsibilities have useful decisions or explained negative findings, and every pinned tree has reconciled with its file receipts. Zero pending, partial or blocked paths for final acceptance. Evidence of a sweep, link validity, old coverage or a passing library checker satisfies none of the other gates on its own.
