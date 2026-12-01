# <Repository>: Decisions for <engineering context>

Write directly under S06 as `<owner>--<repo>.md`. Follow [GOAL.md](GOAL.md) and [PRD.md](PRD.md). Preserve useful existing entries and IDs; expand across the declared scope instead of replacing one finding with another. This is a multi-decision reference, not one notebook per finding. Remove template instructions and placeholders before review.

## Find the Decision

| When I am doing this | Consider this decision | Use the alternative when |
| --- | --- | --- |
| A recognizable implementation task | [I-001: descriptive retrieval handle](#i-001-descriptive-retrieval-handle) | The concrete condition that flips the choice |

Group entries into useful families as needed. Each index link must reach a developed entry, not a raw lead. Remove the example row once real entries exist.

## I-001: Descriptive Retrieval Handle

**Use when / context.** Name the task, invariant and workload. **Do this.** Describe the concrete API/ownership/control-flow/query change and the enforcing owner. Show an implementation shape or source-linked example; label excerpts, partial snippets and pseudocode.

**Why / cost.** Explain the mechanism, not just the call chain. Distinguish observed behavior from the inferred principle and recommended transfer.

**Avoid / alternative.** Identify a plausible wrong implementation and visible consequence. Separately give a legitimate alternative and the changed condition that makes it preferable.

**Evidence / check.** Link pinned implementation, caller and test or counterexample. Separate source read, tests read, checks run and proposed checks. Give the scenario and expected distinction; exact command/result only if run. State version and transfer limits.

For a framework-wide default, require the installed-version contract, an application call site and a failure test/counterexample. For performance claims, require a same-workload measurement or explicitly mark it unmeasured.

Repeat only for independent decisions: could an engineer get one right and the other wrong? Preserve IDs when moving or merging entries, with redirects or a short merged-into note. Cite as `owner/repo@SHA:I-001`. There is no quota.

## Source and Declared Coverage

**Provenance.** Upstream URL, full SHA, license/per-file limits, relevant version, local pin/ignore verification and graph indexing scope. Record author, actual agent mode/effort, reviewer, status and opening question.

**Full-tree receipt.** Link the durable `coverage/<owner>--<repo>/` ledger; give the pin, tree total, text read, nontext-inspected, partial, pending and blocked. Report exactly which path/range comes next while incomplete. Identify the graph scope and gaps separately. A non-author verifies the path/object sets and complete text ranges against the pin before accepting. See the [reading SOP](GOAL.md#read-every-pinned-file) for the receipt format.

**Teaching scope.** Explain which independent workflows yielded decisions and which did not. A narrow library can teach fewer families than an application; a focused comparison narrows publication, never the full-tree census. Multiple independent decisions may come from one function. Name each decision with a descriptive handle of at least four words.

For each selected subsystem, repeat this compact record:

### <Subsystem or workflow>

- **Selected because:** Importance and distinctness from the other workflows.
- **Inspected:** Pinned entry, implementation, caller, failure/cleanup and test paths actually read.
- **Yield:** Developed decision IDs, rejected/merged leads, or an evidenced negative finding.
- **Limits:** Unread paths/ranges while incomplete, graph gaps, unverified guarantees and the conditions under which this advice no longer holds.
- **State:** Investigated / partial / blocked, with exact next read.

## Provisional and Rejected Leads

Keep raw observations, inference, source pointer and next question here. Mark revised/rejected ideas rather than silently erasing useful evidence. Do not index or count a lead as a developed decision.

## TDD Checkpoints and Handoff

Append meaningful phase changes: **time with zone | STUB/RED/GREEN/REFACTOR/VERIFY | assertion and evidence | decision/rationale | next action | blockers**. Notify the coordinator, who alone updates the shared journal.

At handoff identify ledger shard and cursor, accepted/candidate IDs, failed or pending assertions, tests read/run/proposed and the next exact action. The coordinator checkpoints these with `tdd-task-progress-context-retainer`. An author can mark ready for review, never self-accept. Record the independent reviewer's source spot-check, fresh transfer scenario, limitations and verdict.
