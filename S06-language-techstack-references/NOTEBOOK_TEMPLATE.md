# <Repository>: Decisions for <engineering context>

Use this layout in the existing guide. Preserve valuable prose and stable IDs; remove placeholders. For a very small library the orientation and walkthrough may be short. For a complex system spend words explaining real ownership boundaries rather than listing directories.

## Architecture and Guarantees

What does the system promise? Identify the caller, state/effect owner, major boundaries, and the condition under which the promise no longer holds. Cite pinned entry points and implementations. Describe graph scope or gaps, separating source-confirmed relationships from hypotheses.

### Journey: <a real operation>

Trace request/event -> decision -> effect -> failure or contrasting case. Identify the point where two plausible implementations would behave differently. Cite the caller, implementation and test/counterexample. Refer to the decision IDs below rather than repeating their full entries.

## Find the Decision

| When I am doing this | Consider this decision | Choose differently when |
| --- | --- | --- |
| An implementation task | [I-001: Descriptive four-word retrieval handle](#i-001-descriptive-four-word-retrieval-handle) | A changed constraint favors the alternative |

## I-001: Descriptive four-word retrieval handle

**Use this when.** Give the context, invariant and objective. **Write this.** Describe the API shape, ownership transfer, state transition or query. Explain the mechanism and accepted cost.

**Avoid this mistake.** Show a plausible implementation, not a straw man; predict what a caller sees on failure. **Choose differently when.** Name a legitimate alternative and the precise condition that makes it better.

**Evidence and check.** Link the pinned implementation, caller and relevant test or counterexample. Describe the discriminating scenario. Say which evidence was observed, which conclusion transfers by inference, and which checks were read, run or only proposed.

## Coverage and Handoff

Link the existing per-pin ledger. Name workflows investigated and unexplored, graph limitations, reviewer status, and next exact read. Keep old checkpoints historical rather than presenting their verdicts as fresh. An incomplete census or one good walkthrough is not final acceptance.
