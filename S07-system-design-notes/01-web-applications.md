# Web application system design

A browser may render a result, remember it, and show it to another person. Those are three different permissions. Start by naming which representation may reach which reader and which operation is allowed to replace it.

[All patterns, GitHub repositories and engineering articles](README.md). The decisions below are recommendations drawn from the linked implementations or author accounts. Checks are proposed unless explicitly marked as run.

## Find your decision

| When you are deciding... | Read |
| --- | --- |
| Two searches finish in reverse order | [Give current requests publication rights](#w01) |
| Which browser state should survive export? | [Separate local drafts from shared documents](#w02) |
| Which responses belong in the service-worker cache? | [Revalidate mutable navigation before reuse](#w03) |
| An expired listing sends every visitor to the origin | [Collapse refreshes for popular keys](#w04) |
| A submit timed out and the UI does not know whether it worked | [Read back ambiguous form submissions](#w05) |
| Two editors save from the same initial state | [Reject stale edits before overwriting](#w06) |
| A busy feed gains rows between requests | [Page through a stable ordering](#w07) |
| A user joins a group after content was published | [Authorize history at query time](#w08) |

<a id="w01"></a>

### W01 · Give current requests publication rights

For a single results pane, advance a generation before asynchronous setup. Capture it in the request and publish only if it still matches when data returns. Grafana's panel runner replaces its subscription when the stream is installed; that is a different boundary from the beginning of setup. Cancelling a browser request does not undo a server write.

**Choose differently when:** A comparison screen intentionally shows both dates. Key the two result slots independently instead of discarding the older query.

**Distinguishing check:** Hold A's setup, install B, then release A. The screen must still show B. Record backend completions separately from paint events.

Evidence: [grafana/grafana](https://github.com/grafana/grafana/blob/3545a0603c4e8cbfab4cad9c83f967d90f701c4d/public/app/features/query/state/PanelQueryRunner.ts#L368-L390); [React Router: Race Conditions](https://reactrouter.com/explanation/race-conditions).

<a id="w02"></a>

### W02 · Separate local drafts from shared documents

Define projections such as `saveLocal(scene, selection)` and `exportScene(scene)`. A user's current selection can be worth restoring locally but has no place in another person's imported drawing. Explicit field lists cost maintenance and make that boundary reviewable.

**Choose differently when:** A private draft has one owner and no sharing contract. A complete draft snapshot can be simpler until collaboration or export appears.

**Distinguishing check:** Change the background and select an object. Reopen locally, then import the export as another user. Both see the background; only the first recovers the selection.

Evidence: [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw/blob/ea74995af2260a06eae269a4fc814d7b574dbd71/packages/excalidraw/appState.ts#L260-L284).

<a id="w03"></a>

### W03 · Revalidate mutable navigation before reuse

Use content-addressed URLs for immutable assets. Treat the HTML selecting those assets as a separate freshness decision; stale-while-revalidate may deliberately serve yesterday's representation once. Workbox starts a network refresh while looking for a cached response. Do not use a generic shared cache for personalized HTML.

**Choose differently when:** A public immutable release or a versioned offline shell may be served directly. A current balance or access-dependent response needs a different key and freshness policy, often no storage.

**Distinguishing check:** Deploy HTML B referencing asset B while a browser retains HTML A. Check offline startup, online refresh, and that an account switch never reuses the previous user's private response.

Evidence: [GoogleChrome/workbox](https://github.com/GoogleChrome/workbox/blob/4ea3138a120fd2c87389b54130e25f47e0fd7089/packages/workbox-strategies/src/StaleWhileRevalidate.ts#L78-L111); [web.dev: Handling navigation requests](https://web.dev/articles/handling-navigation-requests).

<a id="w04"></a>

### W04 · Collapse refreshes for popular keys

Keep the last usable value during a bounded stale interval and elect one refresher per key. Lock or lease the refresh if duplicate recomputation is expensive; random early refresh trades coordination for a probability of zero or multiple refreshes.

**Choose differently when:** The representation cannot be stale, or reuse would violate a permission change. Coordinate a fresh read or fail explicitly; do not silently extend stale time.

**Distinguishing check:** Expire a hot key and delay its origin. Count origin computations and stale age separately. A high hit rate does not show that the refresh storm was prevented.

Evidence: [Cloudflare: Sometimes I cache](https://blog.cloudflare.com/sometimes-i-cache).

<a id="w05"></a>

### W05 · Read back ambiguous form submissions

Separate the logical submission identity from its completion state. Enforce one identity in storage, then read the saved state after an uncertain acknowledgement. A unique row can still represent an unfinished form.

**Choose differently when:** Repeated participation is intended, or two edits of the same response need distinct receipts. Introduce attempt or operation IDs rather than using the invitation for every purpose.

**Distinguishing check:** Lose the response after saving a partial submission. Reopen and verify one row, an editable draft, and zero completed submissions.

Evidence: [formbricks/formbricks](https://github.com/formbricks/formbricks/blob/c501eaad411d3fe0d81b0cf0a7ba0c40e3084b0c/packages/database/migration/20231003113835_add_single_use_id_to_survey/migration.sql#L7-L14); [Shopify: Building resilient GraphQL APIs using idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency).

<a id="w06"></a>

### W06 · Reject stale edits before overwriting

On reads return a strong version validator. Submit it with the write, check the precondition atomically with the update and return a precondition failure if it no longer matches. The first writer changes the version; the second must reconcile rather than silently replacing it.

**Choose differently when:** Independent append events or mergeable document edits do not replace one whole representation. Accept both using appropriate event identities or merge semantics.

**Distinguishing check:** Open version 7 twice. Save one edit, then the other using 7; assert the second cannot erase the first and receives enough information to reload.

Evidence: [IETF: HTTP Semantics, If-Match](https://www.rfc-editor.org/rfc/rfc9110.html#name-if-match); [automerge/automerge](https://github.com/automerge/automerge/blob/0af6d0e0dafe34d44a1547e3a2f31a431f9eae7d/rust/automerge/src/sync.rs#L4-L24).

<a id="w07"></a>

### W07 · Page through a stable ordering

Seek on a deterministic tuple such as `(created_at,id)` with a matching index and strict comparison. Include the filter and ordering in the cursor contract. This avoids moving offsets, not all changes to mutable sort keys.

**Choose differently when:** A small static admin list requires jumping to page 17: offset is straightforward. A financial export needs a stable snapshot, not merely a cursor.

**Distinguishing check:** Give three rows the same timestamp, fetch page one, insert a new head row, then continue. Compare identities, not page lengths; repeat after changing a sort key to expose the snapshot limit.

Evidence: [GitLab: Keyset pagination](https://docs.gitlab.com/development/database/keyset_pagination/).

<a id="w08"></a>

### W08 · Authorize history at query time

Let the read service apply current access and explicit history policy. Maintain personal read flags separately. A notification receipt is neither a grant to read old content nor proof that the user saw it.

**Choose differently when:** A deliberately public archive can use one public projection. Private history, membership revocation and personal filters cannot inherit that projection's rules.

**Distinguishing check:** For two fixture groups with different history policies, post before and after a user joins. Compare exact returned IDs and mention flags; changing notification settings must not grant history.

Evidence: [zulip/zulip](https://github.com/zulip/zulip/blob/4b6fbb1a8f14df85854bc734449951ff03289c18/zerver/lib/narrow.py#L784-L812).

## Worked example

A search and a save can both time out, but they need different recovery code. A search for `blue` superseded by `green` can discard the blue response. A save of `green` cannot discard the *effect* merely because the browser abandoned the request. First ask the reader what is current (W01); for a write, ask the owner of the durable record what committed (W05). The two checks should not share one generic cancellation handler.
