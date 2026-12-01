# S06 Research Launch Prompt

Paste the block below as the goal from the library root.

```text
Run the S06 research goal to completion for all 32 repositories pinned in S06-language-techstack-references/CLONE_SCOPE.md. Follow PRD.md, GOAL.md (the SOP), NOTEBOOK_TEMPLATE.md and PROGRESS.md in that folder. Start six GPT-6.2 Astra researchers at High reasoning effort in parallel on the PRD's six lanes: A Formbricks, B DuckDB, C Fineract, D Vendure, E Excalidraw, F SQLite. No pilots or batch gates. Advance lanes independently; use the same six researchers for non-author review. Record actual worker IDs and settings. Report an unavailable model or effort; do not substitute.

For each pin, use codebase-memory-evidence-reader. Save the full recursive Git tree, read every tracked text file end to end, and keep a durable per-path ledger with object IDs, actual read ranges and a content-specific finding or reason there is none. Inspect and classify non-text entries separately. Sparse checkouts, graph hits and filename lists do not count as reads. Never accept a repo with an omitted, partial or blocked file.

Evolve one standalone Markdown guide per repo directly in S06. Use the supplied Rust catalog as the depth standard, not a quota: give each independent decision a task, when to use it, what to write, why it works, when another choice wins, and a failure or check that distinguishes them. Trace callers, implementations and tests or counterexamples; cite pinned source. Distinguish observed behavior from inference and tests read from tests run.

Use tdd-task-progress-context-retainer throughout. Save receipts after each bounded file batch and checkpoint findings, blockers and the next exact path/range in PROGRESS.md. Resume from disk. Finish only when all 32 ledgers reconcile to their pins and all 32 guides pass independent source, coverage and transfer review. Report any remaining work honestly. Only the coordinator commits and pushes verified S06 progress to origin/main at two-minute progress checkpoints. Skip empty commits; researchers never stage or push.
```
