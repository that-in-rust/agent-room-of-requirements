# Research notebook: <owner/repo>

Write the standalone reference directly under S06 as `<owner>--<repo>.md`. Lead with the most useful engineering choice, the condition that reverses it, and a discriminating check. Keep the research provenance and handoff below the guidance. Capture a promising observation early; expand it into a recommendation only where evidence supports it.

| Provenance | Value |
| --- | --- |
| Upstream and revision | Repository URL, full SHA, license/per-file limits, relevant package or engine version |
| Assignment | Researcher, actual model/effort, batch, lane, opening question |
| Research lens | Which user promise can be followed across the stack? Which guarantee can be traced to its enforcing mechanism? Identify the stronger lead and any boundary outside the checkout. |
| Coverage | Paths present/indexed, gaps or sparse exclusions, first source permalink |
| Status | Researching / ready for review / blocked / reviewed |

## Idea log

### I-001: <specific decision or surprising observation>

- **Observed:** What actually happens? Link to the pinned implementation, caller or test. Give a case that distinguishes the behavior.
- **Inferred:** What constraint might explain the choice? A one-line intuition and next source to inspect are enough for a lead.
- **Candidate guidance, if earned:** Under X, use A. Under Y, use B instead. Name the invariant, objective, accepted cost and the variable that flips the answer.
- **Check:** Proposed / run / failed / blocked. Record exact command and result only if run. Record contradicting evidence or a reason to reject the idea.
- **For a framework default:** Link the contract for the installed version, the application call site and a failure test or counterexample. Which obligation does the shortcut remove or hide? Which effect survives a retry or partial failure? Leave incomplete claims as leads.

Add further ideas in discovery order. Keep IDs stable; mark an older idea revised or rejected instead of erasing it. Cite as `owner/repo@SHA:I-001`. There is no quota.

## Checkpoints and handoff

Append a line at each meaningful step: **time (with zone) | path or idea ID | change/evidence | test state | next read**. Notify the coordinator for the shared journal.

At handoff name the strongest lead (or none), the most important uncertainty, what was not inspected, and the next precise action. Say why to stop or why a conditional repository is needed. Do not merge with another notebook here.
