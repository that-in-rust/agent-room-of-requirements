# S06 PRD: Opinionated Idiomatic References from Production Code

**Current deliverable:** 32 standalone Markdown references, one per pinned repository, directly in S06. Lead with a decision another engineer can make, its exception and how to check it. Develop the reference incrementally in its final file. Later cross-repo synthesis is separate; it is not needed to read any one file.

## Who this is for

A developer asks an LLM to change an unfamiliar service. The generated code looks plausible. The hard question is whether it preserves the behavior that matters: if a request is retried, will it write twice? If the third allocation fails, who releases the first two? The reader should be able to find that **decision** without already knowing the name of the idiom or the project we learned it from.

The reader chooses a stack, finds a question that matches their change, reads the default and its exception, then uses the proposed check in their own codebase. One reference must work on its own as plain Markdown: no agent installation, vendor-specific commands, or access to our research clones required.

## The two research questions

- **Practical full-stack breadth:** Follow one promise from a user's action through authorization, business logic, durable state, and the result the user or analyst reads. If the response is lost after the write, what will the retrying user see, and what will the report count? Mark the boundary of the evidence when part of the journey lives outside the repository.
- **Infrastructure mechanism depth:** Follow one guarantee to the mechanism that enforces it. Identify the owner, state transition, failure or resource limit, and workload that changes the choice. For example, follow one aggregation that exceeds RAM to the operator, buffer manager, and temporary storage rather than stopping at "spill to disk."

These are dimensions of a finding, not two buckets of projects. Ask both questions, then pursue whichever the source earns. Fineract and Vendure are bridge cases: a visible payment outcome and the transaction or constraint that makes it true.

## Editorial position

Prefer code whose behavior a reader can predict locally. Use a plain sequence when the order of effects matters. Use a function from inputs to an outcome when the decision can be separated from I/O. Let the language express ownership, cleanup, transactions, or rendering when its native mechanism is clearer than hand-written steps. These are preferences to test against real code, not a demand to rewrite every ecosystem in the same style.

Extra lines are an acceptable price for visible state changes and understandable failure paths. Extra database round trips, unbounded memory, or broken latency budgets are not. When a production system needs a less obvious implementation, explain the constraint that earns the complexity. Don't call either version faster without a measurement.

### Framework SOP: Make Failure Boundaries Visible

Reliability outranks convenience. Prefer the ordinary supported API when it removes a lifecycle obligation; prefer an explicit sequence when a shortcut hides an effect. Neither "use the framework everywhere" nor "write everything by hand" is the default.

1. State the user-visible promise and failure case before choosing an API.
2. Trace validation, authorization, the decision, its effects and readback. Keep logic independent of I/O where useful, but check state-dependent decisions inside the boundary that protects them.
3. Locate the real owner of the guarantee. A disabled button cannot enforce durable uniqueness, and a database rollback cannot undo a remote call.
4. Compare the native primitive with the explicit alternative. Name which obligation it removes or obscures and the condition that would reverse the recommendation.
5. Check behavior through the deployed framework entry point, not just a helper. Read an existing test or propose one that would distinguish the alternatives; never imply an unrun check passed.
6. Before promoting a **framework-wide default**, record three things: the documented contract for the application's actual version, a real application call site, and a failure test or counterexample. Missing evidence is a useful lead, not a reason to invent the guarantee. Framework internals explain an application contract; they are not automatically a style guide for consumers.

| Framework | Decision to trace | Discriminating check |
| --- | --- | --- |
| Spring Boot | Put the transaction around the business operation, then identify where the managed call actually enters it. | Invoke the real service entry point; force the second write to fail and inspect the committed rows. |
| Node.js | Make who awaits, cancels or owns asynchronous work explicit. Prefer a stream primitive when it handles backpressure and errors for the whole operation. | Slow or fail the downstream consumer; observe whether the producer stops and whether the caller sees failure. |
| React | Derive current display data; give an editable draft its own owner when divergence is intentional. | Change the source while a draft is open. Which value should update and which should survive? |
| Next.js | Authorize a mutation on the server and make the post-write freshness promise explicit. | Invoke the server entry point without the UI, then check the authorized writer's next read and what another user can see. |

## What the pattern optimizes

**Idiomatic** means that a reader familiar with the ecosystem can predict a choice's behavior, cost, and limits. It does not mean shortest or fastest. Judge the options for a workload, not the pattern for all time. Keep four things separate:

| Dimension | Question to answer |
| --- | --- |
| Invariant | What would disqualify a design even if its benchmark won? Examples: memory safety, tenant isolation, a settlement counted exactly once. |
| Objective | Which outcome should improve, for whom and under what workload? Name a primary objective and any competing one; no universal weighted score. |
| Paradigm or technique | How does the design express the work: procedural sequencing, functional transformation, object-oriented encapsulation, declarative queries or UI, event handling, message passing, shared-state concurrency, or streaming dataflow? A stack can use several. |
| Level of decision | Is the choice local to an expression, module, transaction, process, or system architecture? Name who bears the cost. A cache can reduce origin load yet make a user's own write look stale. |

Use these objective families as prompts, not quotas:

| Objective family | What would distinguish the alternatives? |
| --- | --- |
| Domain correctness and fidelity | Reconcile attempts, payments and settlements at the right grain; do not substitute one business fact for another. |
| Reliability, safety and recovery | Separate prevention from containment and recovery. Inject a partial failure, retry, restart or cancellation and check the promised outcome. Memory safety is not low memory consumption. |
| Human and LLM reasoning | Ask an unfamiliar reader to predict the owner, state transition or failure result on a held-out change; check the prediction, not the line count. |
| Latency, throughput and responsiveness | Specify time to first result, tail latency or sustained work per second, at a stated concurrency and load. Batching can help one while hurting another. |
| Memory, storage and I/O | Distinguish peak RAM from retained heap and allocation rate; distinguish database size from temporary disk, write amplification and network bytes. Compare the same inputs. |
| Change and operational cost | Name a concrete task: roll back one deployment, diagnose one bad result, replay one tenant, or change a rule without coordinating two releases. |

Background: [CMU's architecture tradeoff method](https://sei.cmu.edu/library/the-architecture-tradeoff-analysis-method/), [Van Roy on programming paradigms](https://webperso.info.ucl.ac.be/~pvr/VanRoyChapter.pdf), and the [Rust API Guidelines on predictability](https://rust-lang.github.io/api-guidelines/predictability.html). These inform the questions; they are not evidence for an individual upstream implementation.

## What Astra is here to discover

Use **6.2 Astra as an engineering author**, not a cataloguer of names found in source. Ask: *If I were reviewing an unfamiliar implementation tomorrow, what would I notice because I had read this one?* Trust engineering intuition to choose where to look, recognize an unnamed design, connect examples across languages, and recommend a simpler alternative than the upstream chose. An upstream citation establishes what the code does. It is not a substitute for the author's judgment about what the reader should do.

Read at four levels. The questions below are starting points, not a taxonomy to fill. Follow a surprising choice even when it answers a better question than the one we started with.

| Level | Decisions worth extracting | What would be worth teaching? |
| --- | --- | --- |
| **System architecture patterns** | Who owns authoritative state? What must commit together? Where can work queue, be replayed, or be lost? Which reads may be stale? | Identify the smallest boundary that protects the business promise. Sometimes that means one database transaction rather than two services; sometimes independent recovery justifies separating them. Explain which fact decides. |
| **Cross-stack meta patterns** | Which obligation disappears because of how the system is represented? What can be derived instead of synchronized? What can be prepared privately before it becomes visible? | Extract the principle that survives a change of stack. Deriving a UI total and deriving a report from ledger entries can both remove a second writable truth. A historical invoice is different: it must preserve what was charged, not recompute today's price. |
| **Procedural and functional coding patterns** | Where does validation end, where is the decision made, and in what order do effects occur? Who handles failure after the second step succeeds but the third fails? | Show the actual shape of the code: for example, parse once, compute a proposed change without I/O, then apply it where concurrency can be checked. Don't extract a pure helper that hides its dependence on a stale snapshot. |
| **Language and framework idioms** | Which native construct makes the guarantee visible here? Which superficially equivalent construct would quietly weaken it? | Trace one failure in both C and C++. A C cleanup path can make the acquired resources explicit; C++ scope-bound owners can make that same obligation automatic. The lesson that travels is ownership, not the syntax of either solution. |

**Worked editorial example (illustrative, not an upstream finding):** Imagine a configuration reload that parses a candidate, validates it, and only then replaces the live configuration. "Use a builder" describes the code but misses the useful idea. The system promise is that a rejected reload leaves readers on the last valid configuration. The meta pattern is **publish only complete state**. A deliberate sequence makes parse and validation failures boring; the target runtime still needs an appropriate way to publish the replacement and keep it alive for existing readers. A revealing test holds an old reader open, attempts an invalid reload, then performs a valid reload and checks what old and new readers see. If old and new versions cannot coexist within the memory budget, the same promise may need a different design. That is a reference entry someone can use without copying the upstream class hierarchy.

**How to choose the most useful finding:** Prefer the insight that changes a consequential decision on unfamiliar code. Does it eliminate failure cases a maintainer would otherwise have to remember? Does it explain why two plausible designs behave differently? Can the reader recognize the condition that flips the answer? One such finding is worth more than a dozen familiar practices listed without a choice. A useful conclusion can also be *do not copy this*: a famous project's compatibility burden, workload, or deployment model may be exactly what our reader does not have.

## First-pass scope

These are research questions, not findings. The selected code and tests may change the eventual recommendation.

| Target | Start with this decision | Boundary to follow |
| --- | --- | --- |
| Java with Spring Boot | Two writes describe one business event. Where should the transaction begin and end? | Trace a real handler through its service and persistence layer; find what happens when the second write fails. |
| Node.js backend | Which operations must run in order, and which can safely overlap? | Follow a request or worker through validation, async work, database writes and retry. Name the actual framework and distinguish JavaScript runtime behavior from TypeScript guarantees. |
| React frontend | Should this value be stored, derived during render, or synchronized with an external system? | Trace the source state, user action, render and any effect. Look for two independently writable copies of the same fact. |
| Next.js | After a user mutates data, who authorizes the write and which read makes the new value visible? | Follow the server/client boundary and the subsequent read. Record router, framework version and cache assumptions; do not relabel ordinary React guidance as Next.js guidance. |
| C systems | If resource acquisition fails halfway, which resources have been acquired and who releases each one? | Start with a bounded Linux kernel subsystem. Separate reusable ownership decisions from conventions that only hold inside the kernel. |
| C++ systems | When should scope own a resource, and when is explicit ownership transfer necessary? | Inspect an established C++ implementation such as DuckDB. Compare its lifetime rules with C failure paths; do not transplant kernel C cleanup into C++. |
| Rust | When should a reader borrow, share, copy, buffer, or map input? | Separate allocation count from retained memory. Trace who owns the backing buffer, how long it lives, which inputs can be streamed, and what fallback preserves behavior. |

The [shallow-clone scope](CLONE_SCOPE.md) names sources, immutable revisions, starting paths, and the question that would justify each checkout.

**Peripherals are part of the stack.** Follow a claim into PostgreSQL, MySQL, or DuckDB when the engine determines whether it is true. Record the engine, dialect and relevant constraint; a PostgreSQL test does not prove MySQL behavior. Inspect DuckDB where analytical SQL, result grain, or engine internals matter. Do not invent a database dependency for a React rendering decision. [S05](../S05-backend-data-analytics-references/README.md) covers cross-system lineage and metric reconciliation; S06 explains the implementation choice in the particular stack.

## What qualifies as a source

Select the best codebase **for the decision**, not the repository with the most stars. Prefer an implementation with a real consumer, a readable execution path, relevant maintenance or release context, and evidence of how failure is handled. For framework usage, study an application that consumes the framework; use framework internals to explain guarantees that the application relies on. A tutorial can help locate a question but cannot establish a production default.

For each selected repository, record why it is unusually informative **and** one reason its practice might not transfer. A single excellent implementation can justify a scoped idiom. To recommend an ecosystem-wide default, corroborate it with another independent implementation or a maintainer contract. When credible sources disagree, identify the condition that changes the choice. If that condition is unknown, keep the observation in research notes rather than publishing an unconditional rule.

## How to extract a pattern

1. **Read for a consequential choice.** Begin with a provisional failure or an open-ended walkthrough of one operation. Note where an experienced maintainer would pause: an oddly placed boundary, a duplication the authors tolerated, or an abstraction they declined to introduce. Follow the strongest lead, not necessarily the original research question.
2. **Pin the working source.** Shallow-clone the selected upstream under `ignore-repos/`. Record its URL, full commit SHA, license and relevant stack version. The clone is disposable; evidence in the published guide must remain usable after it is deleted.
3. **Trace each checkout separately.** Use `codebase-memory-evidence-reader` on every selected repo: index its root, locate the symbol, and trace a caller through the decision to its effect or cleanup. Open the actual source and verify the lines. If the graph misses a dispatch, generated query or runtime edge, record that gap and use direct source or test evidence. A missing graph edge is not proof of absence.
4. **Try to disprove the rule.** Read a failure path, a relevant test, and a caller or contrasting implementation where available. Record what was observed, what was inferred, and what was actually run. Link to commit-pinned source and test spans. Never present a suggested check as a passing upstream test.
5. **Write the judgment in your own words.** Separate **observed** (what the pinned code and tests do), **inferred** (the invariant or tradeoff that best explains it), and **recommended** (what to do in the reader's situation). The last two need not appear in upstream documentation. Explain the mechanism and what would change your mind. Do not invent maintainer intent, benchmark results, or ecosystem consensus. Keep graph dumps, cloned code, and local filesystem paths out of the published references.

## First-pass research SOP

**Staffing:** one coordinator and four concurrent GPT-6.2 Astra researchers at **High** reasoning effort, starting with four in the first wave. The first assignments pair two contrasting pilots with two independent payment studies. Each worker owns one repo and one output at a time. Advance each column independently as slots open; these are queues, not batch barriers. The coordinator owns review and the journal, not a fifth research queue. If the specified model/effort is unavailable, report that instead of substituting silently.

| Work order | A | B | C | D |
| --- | --- | --- | --- | --- |
| 1 | `formbricks/formbricks` | `duckdb/duckdb` | `apache/fineract` | `vendurehq/vendure` |
| 2 | `excalidraw/excalidraw` | `sqlite/sqlite` | `apache/iggy` | `BurntSushi/ripgrep` |
| 3 | `LadybirdBrowser/ladybird` | `mozilla-firefox/firefox` | `debezium/debezium` | `zed-industries/zed` |
| 4 | `grafana/grafana` | `apache/iceberg` | `temporalio/temporal` | `apache/flink` |
| 5 | `metabase/metabase` | `apache/kafka` | `dbt-labs/dbt` | `getsentry/sentry` |
| 6 | `discourse/discourse` | `torvalds/linux` | `kubernetes/kubernetes` | `open-telemetry/opentelemetry-collector` |
| 7 | `zulip/zulip` | `postgres/postgres` | `lakehq/sail` | `nodejs/node` |
| 8 | `spring-projects/spring-framework` | `mysql/mysql-server` | `tokio-rs/bytes` | `hyperium/hyper` |

1. **Dispatch.** The coordinator records owner, repository, SHA, starting question and notebook path in the workstream journal using `tdd-task-progress-context-retainer`. Only the coordinator updates the shared journal; researchers write their own notebooks. Do not fill an idle slot merely because it is available.
2. **Orient.** The researcher verifies the clone's SHA, license and materialized paths. Index only that checkout with `codebase-memory-evidence-reader`. Create `<owner>--<repo>.md` directly under S06, using the [notebook template](NOTEBOOK_TEMPLATE.md) for evidence and handoff. Record what was indexed, the first direct source read and the next question, then save.
3. **Follow intuition.** Start from an operation, a surprising sequence, an abstraction deliberately absent, or a failure path. Follow callers, ownership and tests. Save after each useful path or disproved idea; no minimum idea count. A short lead with a source pointer and next question is enough. Spend the full decision template only on ideas that earn it.
4. **Checkpoint.** On each meaningful step (source path located, idea revised, test run or blocked, handoff), the researcher appends a short notebook checkpoint: what changed, evidence/test status, and where to resume. The coordinator records that event with a journal update and the notebook/idea ID. Do not have four writers race on a single journal. After an interruption, run the journal snapshot, open the named notebook and re-check the last source pointer before resuming.
5. **Stop and hand off.** After the starting decision has been investigated, stop when further reads repeat the same finding or require a different repository. A valid result is "no transferable candidate" with inspected paths and remaining uncertainty. Before batching more work, the coordinator checks that links resolve, an observation is distinct from an inference, and the stop reason is explicit. Return a file with a specific gap if a source does not support the advice.

**Artifacts:** 25 core references and seven focused comparisons from the [pinned scope](CLONE_SCOPE.md), all required. Reconcile the 32 names to 32 individually reviewed files; a partial or blocked investigation is not reviewed. Preserve important negative findings, distinguish an upstream test read from a test run, and keep unfinished work resumable. Do not produce a merged guide, skill, or copy of upstream source.

## What a reader gets

Use [A02](../A02-Mega-Idiomatic-Prompt.md) for the eventual reference: specific four-word retrieval handles, conditional defaults, failure modes, and proof. This is a publication standard, not a barrier to recording leads in a first-pass notebook. Each published entry contains:

| Entry field | Required content |
| --- | --- |
| Engineering decision and trigger | A recognizable question and the language, runtime, framework or engine condition that activates it. |
| Objective and hard constraint | **Optimize ___ for this workload, without violating ___. Accept ___ as the cost. Switch to the alternative when ___. Verify by ___.** Name the deciding variable, not just the preferred mechanism. |
| Recommended default and rationale | **When X, use A.** One concrete action; explain why it keeps the important behavior predictable. |
| Exception and alternative choice | **When Y, use B instead.** Give a genuinely good alternative under a changed condition. This is different from the tempting mistake in the next row. |
| Observable failure and verification | A plausible wrong implementation, its visible consequence, and a check that distinguishes it from the recommendation. |
| Source evidence and limits | Commit-pinned implementation and supporting evidence, plus a clear distinction between what upstream does and what S06 recommends. |

**Example of the intended specificity, not a mined finding:** "Process events sequentially" is too broad. "When two events update the same account and their order changes the balance, preserve order for that account. Independent accounts need not wait on one another. Test an out-of-order delivery and a duplicate delivery separately." That gives the reader a default, an escape from unnecessary serialization, and two different mistakes to test for. It still needs stack-specific upstream evidence before publication.

**Rust example: copy small retained slices.** If a parser uses a short field immediately, borrow it. If a small cached field is the last owner keeping a much larger shared allocation alive, copying the field can reduce retained memory. The flip is relative lifetime, not "zero-copy is better." Proposed check: keep the field, release the input, and compare live bytes for shared and copied versions under the same cache workload. This is an inference from [Bytes sharing semantics](https://docs.rs/bytes/latest/bytes/struct.Bytes.html#sharing), not a measured saving or a claim about any selected consumer.

## Delivery and acceptance

In the first four references, compare Formbricks with DuckDB: can a second reader reconstruct one end-to-end promise and one resource guarantee, including the point at which each might fail? In that same first wave, compare two concurrent deliveries of one logical payment in Fineract and Vendure; if their domain semantics differ, do not manufacture equivalence. The question-led index and standalone stack references belong to later synthesis. Contracts 001-007 and 010 apply to published guidance; 008-009 and 011 govern discovery and handoff.

| Acceptance contract | How to verify it |
| --- | --- |
| REQ-S06-001.0: A reader can choose a pattern without knowing its name. | Start at the index with a first-pass question. Follow it to an entry that names a default and a condition under which to reject it. |
| REQ-S06-002.0: A recommendation is traceable without our machine. | From the published entry alone, open the pinned implementation and supporting evidence. Locate the stated behavior, compare it to the recommendation, and identify any inference. |
| REQ-S06-003.0: A check distinguishes reliable code from plausible code. | On a fresh task outside the mined example, run the same model and task with and without the reference. Judge both against the same prewritten behavioral check, not prose style. For the payment comparison, replay concurrently and reconcile the stored and reported totals. Record ties and failures; do not claim improvement without evidence. |
| REQ-S06-004.0: A pattern stays within its proven scope. | Give the reader a counterexample: another engine, runtime, ownership model or workload. The guide must switch recommendations, explain why the same one still holds, or explicitly say the case is unverified. |
| REQ-S06-005.0: References are portable and the corpus stays local. | Read a guide without Codex or a research clone. Check that source links resolve independently, the clone paths are ignored by Git, and no upstream checkout or graph cache is staged. |
| REQ-S06-006.0: An entry teaches judgment beyond recognizing the upstream implementation. | Remove the project and pattern names. Give a reviewer two plausible designs in a new setting. Can they use the entry to choose one, predict a difference on failure, and name a changed constraint that would reverse or limit the choice? If only the vocabulary transfers, rewrite or drop the entry. |
| REQ-S06-007.0: A tradeoff has a workload, a guardrail and a reversal condition. | Change one input such as lifetime, load, freshness or storage budget. Explain whether the preferred option changes and why. A quantitative improvement needs a same-workload comparison and an observed result; mark unrun measurements as proposed. |
| REQ-S06-008.0: One owner and one notebook per checkout. | Reconcile dispatch rows with notebook metadata: distinct owner/repo paths, matching immutable pins, no overlapping writers, and no more than four live researchers. |
| REQ-S06-009.0: A different researcher can resume before synthesis. | From the latest journal snapshot, open the notebook, last evidence pointer, check status and next question. A proposed rule need not have passed a test, but no unrun test or blocked repo may be counted as verified. |
| REQ-S06-010.0: Framework guidance puts reliability before convenience. | For a proposed framework default, locate the versioned contract, application call site and failure test or counterexample. Without all three, keep it scoped to the observation or label it a hypothesis. |
| REQ-S06-011.0: The pilot exercises both dimensions. | Review the user journey in the Formbricks notebook and the mechanism under pressure in DuckDB. Can a new reader identify the promise, the enforcement point, a failure or limit, and which links are proven versus unverified? If not, revise the notebook or document the gap before accepting either reference. |

**Not in this pass:** packaging skills, installing agents, mirroring upstream code, ranking languages, collecting style trivia, or optimizing for succinctness. The measure of success is whether a reader makes a better implementation decision on code we did not use to write the guide.
