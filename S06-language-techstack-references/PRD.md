# S06 PRD: Opinionated Idiomatic References from Production Code

**Current deliverable:** 32 standalone, multi-pattern Markdown references, one per pinned repository, directly in S06. Each repository is a source of **many implementation decisions**, not one question to answer. Start each reference with a compact decision index, then teach the distinct idioms found across its selected subsystems: when to use them, how to implement them, when to choose differently, and how to check the result. Cross-repo synthesis remains separate; these references must already be useful without it.

**Depth correction:** The existing 32 studies are starting findings, not evidence that the intended pattern library is complete. Preserve their useful observations and immutable citations; reopen their coverage under the standard below. A file count or a successful citation audit does not establish breadth or teaching value. This PRD revision defines the deeper pass; it does not claim that cloning, expanded research or runtime checks have happened on this machine.

**Execution:** [GOAL.md](GOAL.md) is the copyable goal and documentation-only TDD SOP. [PROGRESS.md](PROGRESS.md) holds current assignments, failed/pending assertions, reviews and next actions. Keep changed requirements in these documents rather than chat alone.

## Who this is for

A developer asks an LLM to change an unfamiliar service. The generated code looks plausible. The hard question is whether it preserves the behavior that matters: if a request is retried, will it write twice? If the third allocation fails, who releases the first two? The reader should be able to find that **decision** without already knowing the name of the idiom or the project we learned it from.

The reader chooses a stack, finds a question that matches their change, reads the default and its exception, then uses the proposed check in their own codebase. One reference must work on its own as plain Markdown: no agent installation, vendor-specific commands, or access to our research clones required.

## The expected insight is a reusable implementation decision

The supplied Rust catalog establishes the intended **breadth and retrieval shape**: curated idioms with *use when / context / avoid*, concrete syntax, and families that suggest where to investigate next. Borrow that shape, not every claim. Its overlapping lists are discovery prompts, not a requirement to produce the same count, repeat the same advice, or treat every listed API as current and correct.

The unit of extraction is **one distinct decision an engineer or LLM can apply**, at any of these connected levels:

- **Language construct:** Choose borrowing, ownership transfer, shared ownership or copying for a particular lifetime; show the API shape and its cost.
- **Procedure or module:** Arrange validation, state transitions, effects and cleanup so that ordering, cancellation or a partial failure has a defined outcome.
- **System guarantee:** Locate the authority for durability, uniqueness, freshness, isolation, replay or bounded resource use; explain where a local idiom is insufficient.

These refine the four reading levels below; they are not three mandatory entries for every function. A single function may yield several independent decisions. Conversely, tracing one guarantee through five functions does not create five patterns.

### Breadth comes from subsystem coverage, not a pattern quota

Before deep reading, map the repository's major responsibilities and select several independent workflows in a large codebase. For an editor, semantic highlighting, editing/undo, project loading and collaboration are possible candidates; they are not claims that those paths have been inspected. A focused library may have one central mechanism with several important API, ownership and failure decisions.

Use the graph to find boundaries and callers, then confirm them in source, configuration and tests. Record a compact coverage ledger **inside the same reference**, with one row per selected subsystem:

| Subsystem or workflow | Inspection and resulting decisions | Coverage boundary |
| --- | --- | --- |
| A named operation, with its selection reason | Pinned entry point, implementation/caller/test paths inspected, and stable decision IDs; or a negative finding with reasons | Investigated / partial / blocked / deferred, missing evidence and the next useful read |

The selection must explain why it represents the repository's responsibilities rather than several variants of the first convenient path. Record significant unselected areas and why they were deferred. A graph index covering the whole checkout is **not** a claim that the whole checkout was understood.

Use the catalog's families as search lenses, adapting them to the stack:

- **Types and APIs:** domain invariants, conversion, error models, extension points, compatibility.
- **Ownership and resources:** borrowing, copying, sharing, allocation, cleanup, pools, retained memory.
- **Control flow and state:** expressions versus explicit steps, pure decisions, state machines, absent versus unknown.
- **Concurrency and async:** task ownership, ordering, backpressure, cancellation, shutdown, synchronization.
- **Persistence and data:** transaction scope, keys and grain, query boundaries, schema evolution, reconciliation.
- **Framework and UI:** lifecycle, middleware, server authority, derived state, cache invalidation, readback.
- **Boundaries and safety:** input validation, authorization, FFI, unsafe invariants, platform assumptions.
- **Verification and delivery:** properties, fault injection, test doubles, observability, build and feature contracts.

These are not boxes to fill for every repository. Investigate new consequential families the source reveals. Avoid both narrowness (one good anecdote called a library) and padding (familiar names without a decision). Hundreds of useful entries across the corpus is a reasonable ambition, **not an acceptance quota**; a browser and a small buffer library should not be judged by the same count.

### Depth explains the mechanism, the alternative and the resulting code

An entry should let the reader answer: **“What would I write differently tomorrow, and under what condition would that be wrong?”** A source citation alone does not answer it.

Progress from a topic (“copy-on-write”), through an observed use (“this code calls a mutation helper”), to a transferable choice (“preserve existing readers' snapshots while changing this owner's version; choose shared live mutation only when readers must observe the same state”). Show the concrete code shape, the relevant owner or state transition, and the constraint that selects between the alternatives.

For consequential or non-obvious decisions, include an original minimal **tempting version versus recommended version**, or two valid alternatives, with the same inputs and promised behavior. Explain the difference; do not make the bad example absurd. Straightforward entries can use a short signature or expression. Architecture decisions may need SQL, pseudocode, a sequence or a state-transition sketch instead of artificial compilable code.

Validate API availability, language edition, framework version and semantics before publishing executable examples. Label complete runnable examples, partial snippets and pseudocode differently. Record a command/result only when actually run; otherwise say “not run.” Avoid blanket rules such as “never hold any lock across await”: identify the lock type, invariant, executor impact and whether suspension inside that critical section is intentional. Do not transplant the Rust catalog's tooling or CI suggestions into requirements to add CI to this Markdown repository.

### Count decisions, not names, sources or examples

Two entries are distinct only if they would change an implementation, a failure-handling obligation, or a discriminating check independently. Apply this test: **could an engineer get one decision right and the other wrong in the same implementation?**

“Use RAII,” “use a resource guard” and “release on scope exit” usually belong in one entry. “Take ownership of a pending batch” and “restore unfinished work after cancellation” may warrant distinct entries if each teaches a different obligation. Multiple call sites supporting the same rule strengthen its evidence; they do not inflate the count. Merge synonyms and overlapping catalog entries, retaining meaningful exceptions.

### Calibration: several decisions can live in one already-read function

Direct inspection of the pinned Zed source supports three separate leads below. The recommendations and checks are our synthesis, **not claims that upstream tests were run** or that these three complete the subsystem.

**Move Pending Batch Ownership.** [Zed takes the pending refresh set](https://github.com/zed-industries/zed/blob/c7bb7fe2f8138f8c5fc4cd09a780833530aaea44/crates/project/src/lsp_store/semantic_tokens.rs#L95-L131), leaving the stored collection empty and processing the owned batch. Use this shape when one pass takes responsibility for the batch; a clone would leave two apparent copies of pending work. Ownership transfer alone does not guarantee completion. If failed work must survive, define requeue, acknowledgement or durable recovery separately. Proposed check: add new work during processing and fail the current batch; check which items remain pending and who owns the unfinished ones.

**Distinguish Unknown From Empty.** [The same path tests whether the server set is authoritative](https://github.com/zed-industries/zed/blob/c7bb7fe2f8138f8c5fc4cd09a780833530aaea44/crates/project/src/lsp_store/semantic_tokens.rs#L97-L143) before treating an empty set as grounds to clear caches. Model absence of knowledge separately from knowledge of absence; collection length cannot express both. In a different system, an unavailable source may justify retaining a stale snapshot, marking it unknown, or failing closed—not silently asserting there are no records. Proposed check: present equal-length empty collections with different authority states and assert the intended cache and caller-visible outcomes.

**Preserve Readers During Mutation.** [The delta path uses `Arc::make_mut`](https://github.com/zed-industries/zed/blob/c7bb7fe2f8138f8c5fc4cd09a780833530aaea44/crates/project/src/lsp_store/semantic_tokens.rs#L193-L222) before updating cached tokens. Copy-on-write preserves other strong owners' versions; it does not broadcast a mutation to every owner. Use it for snapshots, accepting a clone when other strong owners exist; consider a shared synchronized owner when readers require live shared state. Account separately for weak references and the cost of cloning the value. Proposed check: hold another strong reader during an update, then repeat without it; assert old/new values and measure copying only if making a cost claim.

An ownership operation, a state-modeling distinction and a snapshot strategy should not disappear merely because a researcher was originally sent to investigate stale replies. Discover them, test their independence, and expand the ones whose evidence earns a recommendation.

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

## Starting stack questions

These are opening questions, not findings or limits on what to extract. The selected code and tests may change the eventual recommendation. Each row starts exploration; completing it does not complete that stack or repository.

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

1. **Pin and orient locally.** Shallow-clone the selected upstream under this machine's ignored `ignore-repos/`, or verify a reusable checkout already here. Record its URL, full commit SHA, license and relevant stack version. Prior notebooks are leads, not proof that their clones or graph indexes exist here. Preserve the recorded pin when extending a study; label any deliberate revision change and revalidate affected claims. The clone is disposable; published evidence must remain usable after it is deleted.
2. **Map before narrowing.** Use `codebase-memory-mcp` (through `codebase-memory-evidence-reader` where available) to map responsibilities and independent workflows. Confirm graph coverage, especially sparse exclusions. Select representative subsystems and record the coverage ledger before deep reading. Use direct source and tests for graph gaps; a missing edge is not proof of absence.
3. **Read for multiple consequential choices.** Trace an entry point through its decision, effects and cleanup. At each meaningful boundary, inspect the language construct, the procedure/module and the system guarantee. Note surprising ownership transfers, representations, tolerated duplication, omitted abstractions and failed hypotheses. Follow sibling workflows rather than ending with the opening answer.
4. **Try to disprove each candidate rule.** Read a failure path, a relevant test, and a caller or contrasting implementation where available. Check the actual library/runtime contract when it determines the advice. Separate observed behavior, inferred explanation and actual execution. Link to commit-pinned source and test spans; never present a suggested check as a passing upstream test.
5. **Teach and consolidate.** Write the judgment in your own words, including a concrete implementation shape, a good alternative and the condition that selects it. Separate **observed**, **inferred** and **recommended**; do not invent maintainer intent, benchmarks or ecosystem consensus. Merge overlapping candidates while preserving their evidence and exceptions. Keep graph dumps, cloned code and local filesystem paths out of the published guidance.
6. **Close the declared coverage, not the first question.** For every selected subsystem, reconcile inspected paths to decision IDs or a reasoned negative finding. Name remaining uncertainty and significant deferred areas. A stopped or handed-off investigation can still be partial; only the review criteria below permit “reviewed.”

## Deeper-pass research SOP

**Execution boundary:** The user has requested execution under the revised goal, using the TDD philosophy without new implementation code. Keep work on the current VM. Resolve the proposed resumable workflow, concurrency and orchestration-only script approval in [GOAL.md](GOAL.md) before dispatch; do not start agents merely because the earlier pass used them. Use one owner per repo/file and the agreed available mode; report unavailable capabilities rather than silently substituting.

The earlier pass used four GPT-6.2 Astra High research queues. The table preserves its assignment history and repository scope, **not an instruction to launch four researchers now**:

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

1. **Dispatch.** Record owner, repository, SHA, selected subsystems and notebook path in the workstream journal; use `tdd-task-progress-context-retainer` if available. Only the coordinator updates the shared journal; researchers write their own files. Do not fill an idle slot merely because it is available.
2. **Orient.** Verify the local clone's SHA, license and materialized paths. Index only that checkout. Extend `<owner>--<repo>.md` directly under S06, preserving existing useful entries and stable idea IDs. Use the [notebook template](NOTEBOOK_TEMPLATE.md) for provenance and handoff, adding the decision index and coverage ledger required here; its initial single-lead wording is not a completion rule. Record what was indexed, the first source read and the next question, then save.
3. **Follow intuition across the map.** Inspect several independent workflows in a large repository; inspect the relevant API, mechanism and failure boundaries of a small one. Extract multiple decisions from a path when they pass the independence test. Save after each useful path or disproved idea; no minimum idea count. Short leads stay provisional until they earn the full entry.
4. **Checkpoint.** On each meaningful step (source path located, idea revised, test run or blocked, handoff), the researcher appends a short notebook checkpoint: what changed, evidence/test status, and where to resume. The coordinator records that event with a journal update and the notebook/idea ID. Do not have multiple writers race on a single journal. After an interruption, read the latest journal snapshot, open the named notebook and re-check the last source pointer before resuming.
5. **Stop and hand off honestly.** A bounded session may stop for time, a missing dependency, repetitive findings within a subsystem, or a need for another source. Record that as a handoff, not completion. A repository earns **reviewed for the declared scope** only when every selected subsystem has inspected-path evidence and distinct developed entries or a justified negative finding, the decision index agrees with the body, and material gaps/deferred areas are explicit. Repetition in one workflow is not a reason to skip another selected workflow. A reviewer must challenge the representativeness of the selected scope, not merely check its boxes. If a selected subsystem is partial or blocked, so is the repository; deferring it later requires a stated reason and renewed scope review.

**Artifacts:** 25 core references and seven focused comparisons from the [pinned scope](CLONE_SCOPE.md), all required, each capable of containing many decisions. Reconcile 32 names to 32 files **and** reconcile each file's scope to its actual investigations. The existing journal's completed first-pass status records that earlier pass; do not erase it or use it to claim the deeper standard has passed. Preserve important negative findings, distinguish tests read from tests run, and keep unfinished work resumable. Do not produce a merged guide, skill, or copy of upstream source.

## What a reader gets

Use [A02](../A02-Mega-Idiomatic-Prompt.md) for specific four-word retrieval handles, conditional defaults, failure modes and proof. Start each repo reference with a compact table: **When I am doing this → consider this pattern (linked entry ID) → use the alternative when…** Group entries into navigable families as their number grows. Keep provenance, coverage and handoff after the reader-facing guidance, not between every two recommendations.

Below the index, use *use when / context / avoid* as the fast scan, then expand the decisions that need mechanism, code or counterexample explanation. A long reference is acceptable when it earns its length; a larger vocabulary list is not. This is a publication standard, not a barrier to recording provisional leads. Each published entry contains:

| Entry field | Required content |
| --- | --- |
| Engineering decision and trigger | A recognizable question and the language, runtime, framework or engine condition that activates it. |
| Objective and hard constraint | **Optimize ___ for this workload, without violating ___. Accept ___ as the cost. Switch to the alternative when ___. Verify by ___.** Name the deciding variable, not just the preferred mechanism. |
| Recommended default and rationale | **When X, use A.** One concrete action; explain why it keeps the important behavior predictable. |
| Exception and alternative choice | **When Y, use B instead.** Give a genuinely good alternative under a changed condition. This is different from the tempting mistake in the next row. |
| Implementation shape | A minimal original example, API signature, SQL, sequence or state transition showing what the reader would change; compare plausible alternatives where the distinction is non-obvious. Name the relevant version and whether the example is runnable, partial or pseudocode. |
| Observable failure and verification | A plausible wrong implementation, its visible consequence, and a check that distinguishes it from the recommendation. |
| Source evidence and limits | Commit-pinned implementation and supporting evidence, plus a clear distinction between what upstream does and what S06 recommends. |

Entries need not repeat these field labels mechanically, but must contain their substance. Repeated provenance belongs in shared file metadata; entry-specific evidence and limitations remain beside the claim. Write original examples and synthesis; link upstream code instead of reproducing it, respecting source and per-file licenses.

**Example of the intended specificity, not a mined finding:** "Process events sequentially" is too broad. "When two events update the same account and their order changes the balance, preserve order for that account. Independent accounts need not wait on one another. Test an out-of-order delivery and a duplicate delivery separately." That gives the reader a default, an escape from unnecessary serialization, and two different mistakes to test for. It still needs stack-specific upstream evidence before publication.

**Rust example: copy small retained slices.** If a parser uses a short field immediately, borrow it. If a small cached field is the last owner keeping a much larger shared allocation alive, copying the field can reduce retained memory. The flip is relative lifetime, not "zero-copy is better." Proposed check: keep the field, release the input, and compare live bytes for shared and copied versions under the same cache workload. This is an inference from [Bytes sharing semantics](https://docs.rs/bytes/latest/bytes/struct.Bytes.html#sharing), not a measured saving or a claim about any selected consumer.

## Delivery and acceptance

Reopen a contrasting pilot before repeating the process across all 32: use a broad application and an infrastructure/library study to calibrate coverage, distinctness and teaching depth. The Zed calibration above shows why an already-read path can yield more decisions without another repository. The original Formbricks/DuckDB breadth-versus-mechanism comparison and Fineract/Vendure payment comparison remain useful, but one traced promise does not finish any of those references. Do not manufacture equivalence between different payment semantics.

The repo-level decision index is required **now**; a cross-repo question-led index and standalone stack synthesis can come later. Review three independent things: **source accuracy**, **coverage of the declared scope**, and **usefulness on a new implementation decision**. Passing one does not pass the others. Contracts 001-007, 010 and 013-015 apply to published guidance; 008-009, 011-012 and 016 govern discovery, coverage and handoff.

| Acceptance contract | How to verify it |
| --- | --- |
| REQ-S06-001.1: A reader can choose a pattern without knowing its name. | Start at the repo reference's decision index with a practical task. Follow its entry link to a conditional default and a condition under which to reject it. A repo list alone fails. |
| REQ-S06-002.0: A recommendation is traceable without our machine. | From the published entry alone, open the pinned implementation and supporting evidence. Locate the stated behavior, compare it to the recommendation, and identify any inference. |
| REQ-S06-003.0: A check distinguishes reliable code from plausible code. | On a fresh task outside the mined example, run the same model and task with and without the reference. Judge both against the same prewritten behavioral check, not prose style. For the payment comparison, replay concurrently and reconcile the stored and reported totals. Record ties and failures; do not claim improvement without evidence. |
| REQ-S06-004.0: A pattern stays within its proven scope. | Give the reader a counterexample: another engine, runtime, ownership model or workload. The guide must switch recommendations, explain why the same one still holds, or explicitly say the case is unverified. |
| REQ-S06-005.0: References are portable and the corpus stays local. | Read a guide without Codex or a research clone. Check that source links resolve independently, the clone paths are ignored by Git, and no upstream checkout or graph cache is staged. |
| REQ-S06-006.0: An entry teaches judgment beyond recognizing the upstream implementation. | Remove the project and pattern names. Give a reviewer two plausible designs in a new setting. Can they use the entry to choose one, predict a difference on failure, and name a changed constraint that would reverse or limit the choice? If only the vocabulary transfers, rewrite or drop the entry. |
| REQ-S06-007.0: A tradeoff has a workload, a guardrail and a reversal condition. | Change one input such as lifetime, load, freshness or storage budget. Explain whether the preferred option changes and why. A quantitative improvement needs a same-workload comparison and an observed result; mark unrun measurements as proposed. |
| REQ-S06-008.1: One owner and one reference per checkout. | Reconcile dispatch rows with file metadata: distinct owner/repo paths, matching immutable pins, no overlapping writers, and execution within the user-approved machine, model and concurrency limits. |
| REQ-S06-009.0: A different researcher can resume before synthesis. | From the latest journal snapshot, open the notebook, last evidence pointer, check status and next question. A proposed rule need not have passed a test, but no unrun test or blocked repo may be counted as verified. |
| REQ-S06-010.0: Framework guidance puts reliability before convenience. | For a proposed framework default, locate the versioned contract, application call site and failure test or counterexample. Without all three, keep it scoped to the observation or label it a hypothesis. |
| REQ-S06-011.0: The pilot exercises both dimensions. | Review the user journey in the Formbricks notebook and the mechanism under pressure in DuckDB. Can a new reader identify the promise, the enforcement point, a failure or limit, and which links are proven versus unverified? If not, revise the notebook or document the gap before accepting either reference. |
| REQ-S06-012.0: A repository is reviewed by declared subsystem coverage, not its opening answer. | Inspect the coverage ledger and source paths. Every selected subsystem must have developed entries or a justified negative result. Challenge missing independent workflows; mark partial/blocked scope honestly. Answering the opening question or indexing the whole repo cannot pass this check. |
| REQ-S06-013.0: Each counted entry represents an independent implementation decision. | Compare adjacent entries and synonymous catalog terms. Keep two only if an engineer could implement one correctly and the other incorrectly; otherwise merge their evidence and exceptions. Multiple citations or renamed versions do not count as new patterns. |
| REQ-S06-014.0: The insight is concrete enough to change code. | Apply an entry to an unfamiliar task: identify the changed signature, ownership, control flow, state representation, resource boundary or query. Inspect its example and alternate condition. Pattern names, paraphrased call chains and “best practice” slogans without that change fail. |
| REQ-S06-015.0: Examples and rules survive technical scrutiny. | Check relevant API/runtime versions and distinguish runnable code, partial snippets and pseudocode. For runnable examples, report what was actually executed or explicitly say not run. Challenge universal advice with a legitimate counterexample; unverified APIs, unmeasured speed claims and proposed tests reported as passing fail. |
| REQ-S06-016.0: Completion claims separate old audits from the deeper pass. | Reconcile the current decision index, coverage ledger and entry review with the new research journal checkpoint. Existing first-pass completion and valid source URLs are not evidence of expanded coverage. Leave unresolved scope partial; do not use a target pattern count as a substitute. |

**Not in this pass:** packaging skills, installing agents, mirroring upstream code, ranking languages, collecting style trivia, adding CI to this Markdown library, or optimizing for succinctness. The measure of success is whether a reader makes a better implementation decision on code we did not use to write the guide—not how many repositories, citations, lines or pattern names we accumulated.
