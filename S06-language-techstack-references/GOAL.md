# S06 Goal and Research SOP

## Goal

**Turn 32 pinned production repositories into 32 multi-pattern engineering field guides that teach an LLM to make better implementation decisions in unfamiliar code.** Each repository supplies many distinct decisions across a justified selection of subsystems. Each decision teaches **when to use X, what to write or change, why it works, when Y becomes better, and which check distinguishes them**.

Keep one standalone `<owner>--<repo>.md` directly in S06. Preserve useful first-pass findings, but do not accept a repository merely because it has one good answer or valid citations. The finished references—not this SOP, a repository tour, or a merged guide—are the deliverable. Hundreds of useful entries is a reasonable corpus ambition, never a quota.

This replaces the attached old goal's “at least one investigated decision” stopping rule and machine-specific paths. It does not discard earlier evidence or claim that the deeper pass is complete.

## Read and Keep These Aligned

Run from this library's repository root; do not assume a particular home directory, client or workstation.

- [PRD.md](PRD.md): insight depth, evidence, independence test and coverage acceptance.
- [CLONE_SCOPE.md](CLONE_SCOPE.md): all 25 core repositories and seven focused comparisons, exact immutable pins and starting paths.
- [NOTEBOOK_TEMPLATE.md](NOTEBOOK_TEMPLATE.md): reader-facing reference shape plus coverage and handoff.
- [PROGRESS.md](PROGRESS.md): the existing append-only execution history, active assignments, TDD checks and next actions.
- [A02](../A02-Mega-Idiomatic-Prompt.md): conditional guidance, retrieval handles and failure modes.

When a requirement changes, update this goal/SOP or the PRD **before the next assignment**, then checkpoint the change and notify affected workers. Requirements live here and in the PRD; execution facts live in PROGRESS. Do not silently rewrite historical checkpoints, duplicate the journal, or depend on instructions that exist only in chat.

Use the invoked `tdd-workflow-for-rust-stub-red-green-refactor` philosophy for this documentation task. Use available codebase-memory guidance to operate the graph tool; do not assume another machine's Codex skill paths exist here. Discover the installed command's actual help/schema before invoking it.

## Documentation-only TDD

These are content assertions and evidence reviews, not a new test framework. Do not write product code, test programs, checker scripts or benchmarks for this task. Use existing tools/checkers, read source and tests, and describe proposed verification honestly. A workflow orchestration script, if approved, only dispatches agents and records results; it is not part of the library deliverable.

**STUB — declare the work.** Assign one file and pin to one researcher. Preserve old evidence; declare the subsystem map, selected scope, decision-index outline and checks before filling the guide. A plan or an empty template is not a finding.

**RED — record what fails.** Evaluate the existing guide against the selected scope. Name concrete missing decisions, unexamined paths, unsupported transfers and missing discriminating checks. Record evidence and pending assertions in PROGRESS before research or revision. A structural search can detect a missing index; it cannot judge the truth of a recommendation.

**GREEN — earn each entry.** Shallow-clone or verify the exact local pin under ignored `ignore-repos/<owner>--<repo>/`. Map responsibilities with the graph and confirm them in direct source. Read implementation, caller, failure/cleanup and test or counterexample. Write decision-ready entries incrementally, with original explanation and source-linked implementation shapes. Record what was observed, inferred, recommended, read, run and proposed separately. Do not invent execution to make a check green.

**REFACTOR — improve without losing evidence.** Merge synonyms and repeated decisions, preserve stable IDs, group related entries, improve the task-led index and tighten changed-condition exceptions. Compare the refactored guide against the same checks; do not shrink coverage to hide a failure.

**VERIFY — review the declared scope.** A different researcher reviews the candidate when agents are available; the coordinator resolves acceptance and reopens gaps. Check source accuracy, coverage and transfer to a new task separately. Existing local checks detect link/index/Rust-sync errors, not insight quality. Cargo gates and new GitHub CI are not applicable.

After every phase, checkpoint **phase, assertion/result, decision and rationale, exact next action, owner and blockers**. For a failed check, give the missing condition or source path; “needs more depth” alone is not actionable. Keep a failed or unrun assertion red/pending even if other entries are good.

## Multi-Agent Execution

**Proposed launch:** two concurrent research agents on the current VM, with this session coordinating. Respect the one-VM boundary. Do not inherit the old goal's four GPT-6.2 Astra High workers by accident: use only an approved, available agent mode and record the actual mode/effort. Approval of this workflow and its orchestration-only script is pending; do not dispatch until that is resolved.

```mermaid
flowchart TD
    A[Read goal, pins and current journal] --> B[Two contrasting pilot guides]
    B --> C[Cross-review after authors finish]
    C --> D{Coverage and teaching bar met?}
    D -->|No| E[Return exact gaps for revision]
    E -->|At most two revision rounds| C
    D -->|Yes| F[Remaining pinned queue, two active agents maximum]
    F --> G[Per-repo source, coverage and transfer review]
    G --> H{Accepted for declared scope?}
    H -->|No| I[Bounded revision or partial/blocked handoff]
    H -->|Yes| J[Coordinator journal and final reconciliation]
    I --> J
```

Start with **Zed** (broad application: multiple independent workflows) and **DuckDB** (engine: mechanisms and resource boundaries). Confirm their subsystem maps from source rather than treating these labels as inspected coverage. Their first-pass guides and the PRD calibration are useful starting evidence. Pilot acceptance tests the extraction method, not just the two opening findings.

Only after pilot review accepts the method should the remaining 30 repositories enter active research. All 32 remain in scope, including the seven comparisons. Keep a focused comparison bounded to its stated domain, but look for distinct decisions within that boundary; do not expand a transaction study into all of Spring.

**Ownership:** One author per repo/file and one reviewer assigned per candidate. Authors never edit another active author's file, change branches or shared Git state, write the coordinator's journal, or interfere with another graph/index process. The coordinator alone edits shared goal/template/scope/progress documents. Reviewers initially return findings without editing the candidate.

**Review loop:** Pass the candidate's entry IDs, coverage, source pointers and unresolved assertions to the reviewer. Return exact failures to its author, then re-review only the affected entries plus shared invariants. After two unsuccessful revision rounds, mark partial or blocked with a precise next action; do not accept by exhaustion. Never exceed two live agents across research, review and revision stages.

**Resume:** Read the latest deeper-pass checkpoint and active assignment before dispatch. Verify whether its worker is still running; resume or review its saved work instead of starting a duplicate. Recheck pin, graph coverage and last source pointer. If a prerequisite, graph feature or source object is unavailable, record the limitation and use direct source where sufficient; do not quietly substitute another revision or tool result.

## What Every Guide Must Teach

Start with a compact **task → linked decision → condition selecting the alternative** index. Group developed entries into navigable families. Cover language/API choices, procedure/module organization and system guarantees where the selected workflows reveal them; these are lenses, not mandatory filler.

For each distinct entry, require:

- A recognizable task, activating context and invariant.
- A concrete implementation shape, mechanism, owner and accepted cost.
- A plausible mistake, observable failure and discriminating check.
- A legitimate alternative and the condition that makes it better.
- Pinned source support, version limits and explicit evidence status.

Use source-linked signatures, sequences or state transitions to explain what changes; no new implementation/test code is required in this pass. Any excerpt or illustrative snippet must be clearly labeled, technically checked and license-compatible. A proposed verification scenario is not a test run. Count two entries separately only when a reader could implement one correctly and the other incorrectly.

At the end, include the declared subsystem coverage, inspected implementation/caller/test paths, corresponding decision IDs, negative findings and unexamined areas. Pin provenance once, with entry-specific evidence beside each claim. A whole-repo graph does not establish whole-repo understanding.

## Completion and Reporting

**Reviewed means reviewed for a justified, declared scope—not exhaustively understood.** Every selected subsystem must have developed, independently useful entries or an evidenced negative finding. Explain significant deferred subsystems; a reviewer must challenge whether selection is representative. If selected work is partial or blocked, the repo is not reviewed. Do not downgrade scope after the fact without recording why and reviewing that change.

The goal is complete only when all 32 pins reconcile to standalone guides accepted against the revised PRD, with their decision indexes, bodies, coverage and evidence consistent. Report queued, researching, partial, blocked and reviewed counts separately; they must sum to 32. Report distinct accepted decisions separately from files and provisional leads; repeated sources do not create new decisions. Preserve older first-pass counts as history, not current acceptance.

At every meaningful handoff, update PROGRESS with the current goal, assignments, assertion outcomes, scope changes and the next exact reads. Report unresolved evidence and unrun verification rather than a blanket success claim. Keep work local: no automatic staging, commits or pushes, no new skills, no merged reference, no vendored upstream source and no new CI.
