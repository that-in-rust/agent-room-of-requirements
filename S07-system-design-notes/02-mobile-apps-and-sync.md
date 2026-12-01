# Mobile apps and sync backends

A phone may be suspended after any local write or network request. Design the read store, outgoing work and server acknowledgement independently. Connectivity tells you when to try, not what has committed.

[All patterns, GitHub repositories and engineering articles](README.md). The decisions below are recommendations drawn from the linked implementations or author accounts. Checks are proposed unless explicitly marked as run.

## Find your decision

| When you are deciding... | Read |
| --- | --- |
| Lists must remain usable on a train | [Read screens from local state](#m01) |
| A user edits offline and the OS kills the app | [Persist outbound intent before sending](#m02) |
| A device downloads a page of changes and restarts | [Advance cursors after applying changes](#m03) |
| The backend tells sleeping devices that work exists | [Treat push as a refresh hint](#m04) |
| Two devices edit the same object offline | [Choose conflicts by domain semantics](#m05) |
| A large photo upload loses its acknowledgement | [Resume from the server offset](#m06) |
| An iOS background job reports failure after an overwrite | [Separate transport outcome from remote receipt](#m07) |
| A background queue drains after a long disconnection | [Bound retries by failure class](#m08) |

<a id="m01"></a>

### M01 · Read screens from local state

Have the UI observe a local query and let synchronization update the store. Now in Android exposes DAO-backed news flows. Represent never-synced, stale and authoritatively empty separately; a network error is not an empty result.

**Choose differently when:** The action needs a fresh server decision, such as reserving the last seat. Display cached availability as advisory and confirm online.

**Distinguishing check:** Populate three items, disconnect, and relaunch. All three remain visible with freshness information. A truly empty successful sync should produce a different state.

Evidence: [android/nowinandroid](https://github.com/android/nowinandroid/blob/2982e63cb691ad49cd009aab43dc206fee6699c2/core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/repository/OfflineFirstNewsRepository.kt#L56-L77); [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first).

<a id="m02"></a>

### M02 · Persist outbound intent before sending

In one device transaction, write the visible pending edit and a command with an operation ID. Send asynchronously and persist the receipt; the server deduplicates that operation per account. Local persistence protects intent, not server acceptance.

**Choose differently when:** A high-consequence command must be authorized online. Save a draft rather than displaying a queued transfer as confirmed; do not silently delay it indefinitely.

**Distinguishing check:** Terminate after the server commits but before storing the receipt. After restart require one server effect, no lost intent, and a pending-to-confirmed UI transition.

Evidence: [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first); [Shopify: Building resilient GraphQL APIs using idempotency](https://shopify.engineering/building-resilient-graphql-apis-using-idempotency).

<a id="m03"></a>

### M03 · Advance cursors after applying changes

Apply upserts and deletions before persisting the server-issued change position. Prefer one transaction if both live in the same database; otherwise make reapplication safe. Now in Android's change-list helper applies deletions and updates before recording the latest version, not necessarily in one transaction.

**Choose differently when:** A small replaceable dataset can be downloaded to a new generation and swapped in whole. A server-expired cursor needs a new baseline, not endless retries of the old token.

**Distinguishing check:** Stop immediately before and after the cursor write. Restart against the same feed. The former may replay; neither may permanently skip the deletion.

Evidence: [Cursor update ordering](https://github.com/android/nowinandroid/blob/2982e63cb691ad49cd009aab43dc206fee6699c2/core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/SyncUtilities.kt#L86-L104); [android/nowinandroid](https://github.com/android/nowinandroid/blob/2982e63cb691ad49cd009aab43dc206fee6699c2/core/data/src/main/kotlin/com/google/samples/apps/nowinandroid/core/data/repository/OfflineFirstNewsRepository.kt#L56-L77); [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first); [Dropbox: Rewriting the heart of our sync engine](https://dropbox.tech/infrastructure/rewriting-the-heart-of-our-sync-engine).

<a id="m04"></a>

### M04 · Treat push as a refresh hint

Push a dataset or conversation hint; on wake, launch or manual refresh, pull changes using a durable position. Coalesce repeated hints. The server's change history owns completeness, not the push transport.

**Choose differently when:** A user-facing alert is itself a product feature. Model alert delivery separately and still reconcile underlying data without assuming the alert arrived.

**Distinguishing check:** Drop every background notification, then foreground the device. It must catch up. Deliver the same hint three times; neither unread counts nor messages should triple.

Evidence: [Apple: Pushing background updates to your app](https://developer.apple.com/documentation/usernotifications/pushing-background-updates-to-your-app); [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first).

<a id="m05"></a>

### M05 · Choose conflicts by domain semantics

For genuinely collaborative text, preserve concurrent operations in a mergeable document. Automerge's sync module describes peer-specific state over an ordered reliable channel. Convergence of replicas does not by itself preserve a stock limit or approve a payment.

**Choose differently when:** Use server arbitration for scarce inventory; use last-write-wins only when overwriting a preference is an acceptable business outcome. A merge engine costs metadata and testing.

**Distinguishing check:** Edit disjoint text offline, reconnect and compare both replicas. Separately submit competing claims for one seat and verify the authoritative service accepts at most one.

Evidence: [automerge/automerge](https://github.com/automerge/automerge/blob/0af6d0e0dafe34d44a1547e3a2f31a431f9eae7d/rust/automerge/src/sync.rs#L4-L24); [Ink & Switch: Local-first software](https://www.inkandswitch.com/essay/local-first/).

<a id="m06"></a>

### M06 · Resume from the server offset

Track a server-issued upload resource, ask it how many bytes it accepted, and send the next chunk at that offset. On mismatch re-read the offset; a local progress bar counts bytes attempted, not bytes durably accepted.

**Choose differently when:** A small replaceable file can be resent atomically. After a session expires create a new upload deliberately rather than appending to an unrelated object.

**Distinguishing check:** Cut the connection after a chunk is accepted but before its reply. Resume and compare final length and digest with the source; only checking for HTTP success misses duplicated bytes.

Evidence: [tus/tusd](https://github.com/tus/tusd/blob/209b90d186d36d0935ee14ca1fc02b296d07a44c/pkg/handler/unrouted_handler.go#L770-L817); [tus: Resumable Upload Protocol](https://tus.io/protocols/resumable-upload).

<a id="m07"></a>

### M07 · Separate transport outcome from remote receipt

Classify ambiguous completion before rescheduling a whole file. Nextcloud's PhotoKit extension recognizes its server's file identifier as a confirmation signal. Persist the mapping between a local job and the remote upload operation; re-read authoritative metadata when ambiguous.

**Choose differently when:** A generic header, local job ID or old file ID cannot prove that *this version* committed. Without a documented correlation, verify the version or content before retrying.

**Distinguishing check:** Model a successful overwrite with a lost completion, then a failed overwrite where an older file already exists. Confirm only the new version, not mere existence of a destination.

Evidence: [nextcloud/ios](https://github.com/nextcloud/ios/blob/89fce45cf72922d06bbb6f05d6d659d1465c1d8e/BackgroundUploadExtension/BackgroundUploadExtension%2BResults.swift#L34-L51); [tus/tusd](https://github.com/tus/tusd/blob/209b90d186d36d0935ee14ca1fc02b296d07a44c/pkg/handler/unrouted_handler.go#L770-L817).

<a id="m08"></a>

### M08 · Bound retries by failure class

Retry transient I/O with persisted backoff; pause work that needs account reauthentication and surface the next user action. Key failure state by account so an expired credential does not stop unrelated uploads. A foreground resume can trigger re-evaluation without creating another operation.

**Choose differently when:** Replaceable status pings can be dropped in favor of one newer update. Durable drafts or user-requested uploads need visible pending and terminal states.

**Distinguishing check:** Queue work for accounts A and B, expire A, and disconnect once during B. B should recover; A should not spin or disappear. Renew A and confirm the original job resumes.

Evidence: [nextcloud/ios](https://github.com/nextcloud/ios/blob/89fce45cf72922d06bbb6f05d6d659d1465c1d8e/BackgroundUploadExtension/BackgroundUploadExtension%2BResults.swift#L34-L51); [Amazon Builders' Library: Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/); [Android Developers: Build an offline-first app](https://developer.android.com/topic/architecture/data-layer/offline-first).

## Worked example

On an offline photo submission, three identifiers serve different purposes: the local draft ID renders the screen, the operation ID identifies the intended server action across retries, and the upload URL plus offset identifies byte-transfer progress. Advancing one does not advance the others. Test by forcing a restart between file upload and attaching the photo to the post; the file may exist even though the post is still pending.
