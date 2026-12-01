# S06 Goal and Research SOP

## Goal

**Turn 32 pinned production repositories into 32 multi-pattern engineering field guides that teach an LLM to make better implementation decisions in unfamiliar code.** Each repository supplies many distinct decisions across a justified selection of subsystems. Each decision teaches **when to use X, what to write or change, why it works, when Y becomes better, and which check distinguishes them**.

Keep one standalone `<owner>--<repo>.md` directly in S06. Preserve useful first-pass findings, but do not accept a repository merely because it has one good answer or valid citations. The finished references—not this SOP, a repository tour, or a merged guide—are the deliverable. Hundreds of useful entries is a reasonable corpus ambition, never a quota.

Start all six research lanes together for the full 32-repository queue. There is no pilot, approval gate between rows, or one-question stopping rule. [FINAL_GOAL.md](FINAL_GOAL.md) is the paste-ready launch instruction; this file is the operating procedure.

## Read and Keep These Aligned

Run from this library's repository root; do not assume a particular home directory, client or workstation.

- [PRD.md](PRD.md): insight depth, evidence, independence test and coverage acceptance.
- [CLONE_SCOPE.md](CLONE_SCOPE.md): all 25 core repositories and seven focused comparisons, exact immutable pins and starting paths.
- [NOTEBOOK_TEMPLATE.md](NOTEBOOK_TEMPLATE.md): reader-facing reference shape plus coverage and handoff.
- [PROGRESS.md](PROGRESS.md): the existing append-only execution history, active assignments, TDD checks and next actions.
- [A02](../A02-Mega-Idiomatic-Prompt.md): conditional guidance, retrieval handles and failure modes.

When a requirement changes, update this goal/SOP or the PRD **before the next assignment**, then checkpoint the change and notify affected workers. Requirements live here and in the PRD; execution facts live in PROGRESS. Do not silently rewrite historical checkpoints, duplicate the journal, or depend on instructions that exist only in chat.

Two skills are required throughout: `codebase-memory-evidence-reader` for repository-scoped graph discovery and pinned source confirmation; `tdd-task-progress-context-retainer` for the append-only progress journal. Read their installed `SKILL.md` files. Use the retainer's `snapshot` before resuming and `update` at each checkpoint; do not reinitialize the existing journal. A missing required skill or unavailable worker mode is a blocker, not permission to substitute silently.

## Documentation-only TDD

These are content assertions and evidence reviews, not a new test framework. Do not write product code, test programs, checker scripts or benchmarks for this task. Use existing tools/checkers, read source and tests, and describe proposed verification honestly. Use native agent dispatch; no orchestration script is required.

**STUB — declare the work.** Assign one file and pin to one researcher. Preserve old evidence; declare the subsystem map, selected scope, decision-index outline and checks before filling the guide. A plan or an empty template is not a finding.

**RED — record what fails.** Evaluate the existing guide against the selected scope. Name concrete missing decisions, unexamined paths, unsupported transfers and missing discriminating checks. Record evidence and pending assertions in PROGRESS before research or revision. A structural search can detect a missing index; it cannot judge the truth of a recommendation.

**GREEN — earn each entry.** Shallow-clone or verify the exact local pin under ignored `ignore-repos/<owner>--<repo>/`. Map responsibilities with the graph and confirm them in direct source. Read implementation, caller, failure/cleanup and test or counterexample. Write decision-ready entries incrementally, with original explanation and source-linked implementation shapes. Record what was observed, inferred, recommended, read, run and proposed separately. Do not invent execution to make a check green.

**REFACTOR — improve without losing evidence.** Merge synonyms and repeated decisions, preserve stable IDs, group related entries, improve the task-led index and tighten changed-condition exceptions. Compare the refactored guide against the same checks; do not shrink coverage to hide a failure.

**VERIFY — review the declared scope.** A different researcher reviews the candidate; the coordinator resolves acceptance and reopens gaps. Check source accuracy, coverage and transfer to a new task separately. Existing local checks detect link/index/Rust-sync errors, not insight quality. Cargo gates and new GitHub CI are not applicable.

After every phase, checkpoint **phase, assertion/result, decision and rationale, exact next action, owner and blockers**. For a failed check, give the missing condition or source path; “needs more depth” alone is not actionable. Keep a failed or unrun assertion red/pending even if other entries are good.

## Six Research Lanes

On launch, start **six GPT-6.2 Astra researchers at High reasoning effort** on this VM, one author per lane in the [PRD assignment table](PRD.md#deeper-pass-research-sop). A starts Formbricks, B DuckDB, C Fineract, D Vendure, E Excalidraw and F SQLite. Each owns five or six repositories in order; lanes advance independently without batch gates. Record actual model, effort and worker IDs; if these cannot be selected, report the precise blocker rather than substituting or claiming dispatch.

Only the owner writes their guide, ledger and ignored checkout. The coordinator owns the shared journal and resolves acceptance. Use the same six slots for independent review. The PRD assigns a non-author reviewer to every lane. Send candidates at a saved file boundary without waiting for an entire lane. A reviewer returns exact gaps; the author corrects them. After two unsuccessful rounds record partial/blocked with the next exact read, and advance other work. On restart, restore identities, pins, ledger cursors and reviews from disk before replacing a worker; never double-assign a repo.

## Read Every Pinned File

1. **Freeze the denominator.** Verify origin and full SHA. Set `scratch` to a per-repository, per-pin ignored directory outside the checkout and create it. Write the tree: `git -C "$clone" ls-tree -r -z --full-tree "$sha" > "$scratch/tree.nul"`. This records mode, type, object ID and path, including hidden files and paths outside sparse checkout. Record the full SHA and path count in the ledger manifest before starting. A pretty `tree` is optional; never enumerate only visible files. Rebuild the inventory at the same pin on resume.
2. **Record a receipt per path.** Maintain a durable ledger under `S06-language-techstack-references/coverage/<owner>--<repo>/`. Shard by directory or bounded batches so it remains usable for Linux and Firefox. Use JSON Lines with a losslessly escaped path (base64 for non-UTF-8), Git mode/type and object ID, status, inspected line/byte spans, and a short path-specific finding, decision ID or reason there is no transferable decision. The guide links its ledger. The key is (repo, pin, path), not blob ID; keep one current row per key. Missing rows are pending, never implicitly read.
3. **Read the contents.** For every tracked text blob, read the pinned contents from beginning to end, including docs, tests, config, migrations, fixtures, generated and vendored text. Use `git -C "$clone" cat-file blob "$oid"` or verify a materialized file against the pin. For large files use adjacent numbered line/byte ranges; record the next unread range and mark `read` only when the actual reads cover the whole file without gaps. A hash, grep hit, sample, bulk command that discards content, truncated output or graph summary is not a read. Record an empty blob explicitly.
4. **Handle what cannot be read as text.** For a binary, inspect its type/metadata and role; for a symlink, read its stored target without following it; for a gitlink, record the external commit boundary without recursing into another repo. Label these `nontext-inspected` with the method and reason; do not call them text reads. An LFS pointer alone does not establish payload inspection: classify the payload or mark it blocked. Missing objects, unreadable text or unsupported formats are `blocked`, never exclusions. Do not execute unfamiliar files to inspect them.
5. **Find decisions, not just files.** Use `codebase-memory-evidence-reader` on the selected clone, never the parent collection. Verify coverage; trace caller, implementation, state/failure/cleanup and test or counterexample. Open the pinned source spans even if the graph looks conclusive. Document graph gaps and investigate with direct reads. Use the Rust catalog's *use when / context / avoid* granularity across each stack: a single function may contain several independent choices; many files may support one. No pattern quota and no entry required for a file with nothing useful to teach.
6. **Persist and reconcile.** Save file receipts after each bounded read batch, and save candidate entries as soon as supported. Checkpoint completed receipts, changed conclusions, checks, blockers and the next exact path/range through `tdd-task-progress-context-retainer`; only the coordinator writes `PROGRESS.md`. On review, compare the exact tree and ledger keys and object identities, not just equal totals. Reject duplicates, omissions, stale pins, uncovered text ranges and unexplained non-text classifications. Report totals for read, nontext-inspected, partial, pending and blocked; they sum to the pinned inventory. Acceptance requires zero partial, pending and blocked paths. Passing this check proves reading coverage, not that the guide teaches sound decisions.

## What Every Guide Must Teach

Start with a compact **task → linked decision → condition selecting the alternative** index. Group developed entries into navigable families. Cover language/API choices, procedure/module organization and system guarantees where the selected workflows reveal them; these are lenses, not mandatory filler.

For each distinct entry, require:

- A recognizable task, activating context and invariant.
- A concrete implementation shape, mechanism, owner and accepted cost.
- A plausible mistake, observable failure and discriminating check.
- A legitimate alternative and the condition that makes it better.
- Pinned source support, version limits and explicit evidence status.

Use source-linked signatures, sequences or state transitions to explain what changes; no new implementation/test code is required in this pass. Any excerpt or illustrative snippet must be clearly labeled, technically checked and license-compatible. A proposed verification scenario is not a test run. Count two entries separately only when a reader could implement one correctly and the other incorrectly.

At the end, link the file ledger and report its reconciled totals. List investigated workflows, inspected implementation/caller/test paths, corresponding decision IDs, negative findings and limits of interpretation. Pin provenance once, with entry-specific evidence beside each claim. A whole-repo graph does not establish whole-repo understanding.

## Completion and Reporting

**Reviewed requires both a complete file census and independent teaching review.** Every tracked path must be accounted for under the rules above. Explain which workflows yield transferable entries and which do not. Focused comparisons narrow the guidance published, never the files read. A reviewer challenges source accuracy, missing consequential decisions and transfer to a fresh task. Unread text or an unresolved review finding keeps the repo partial or blocked.

The goal is complete only when all 32 pins reconcile to standalone guides accepted against the revised PRD, with their decision indexes, bodies, coverage and evidence consistent. Report queued, researching, partial, blocked and reviewed counts separately; they must sum to 32. Report distinct accepted decisions separately from files and provisional leads; repeated sources do not create new decisions. Preserve older first-pass counts as history, not current acceptance.

At every meaningful handoff, update PROGRESS with the current goal, assignments, assertion outcomes, scope changes and the next exact reads. Report unresolved evidence and unrun verification rather than a blanket success claim. During this run the coordinator commits and pushes verified S06 progress to origin/main at two-minute progress checkpoints. Skip empty commits; never stage unrelated work, upstream source or caches. Researchers do not publish. No new skills, merged reference or CI.
