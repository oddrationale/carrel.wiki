# Offline sync

The design was decided on 24 December 2026. Offline sync is for the mobile app, and is being built step by step (see [Build order](#build-order)). The web app continues to need the server, with local protection for interrupted saves. [Decision and build order (#21)](https://github.com/oddrationale/carrel/issues/21)

## Decision

Use one way to save changes on the phone and deliver them until the server acknowledges them. Postgres decides what is accepted. Carrel applies the rules for each kind of change, using its existing services and access checks. Start with small, complete views of the data the reader can see. This fits the existing deployment without another service. Consider a change feed or a PowerSync trial if keeping those views current becomes the main cost.

Keep both versions of a conflicting note and let the reader choose. A test with Yjs merged one device’s change to “Meet on Friday” and another device’s change to “Meet on Tuesday” into “Meet on FridayTuesday.” Agreement between devices is useful only when the result makes sense to the reader. Revisit automatic text merging if readers regularly edit the same long notes together.

## What readers notice

- A downloaded book opens at its saved place. The latest real move wins, even if it goes back a chapter. When the order is uncertain, Carrel keeps the other place and offers it. An open book or player stays where the reader put it.
- A retried answer counts once. **Two real answers to the same card both count, each with its own Undo.** Due dates may change on reconnection. The daily number of new cards is a goal while offline.
- Notes and marks made independently appear together. If both devices changed the same text, “Two versions saved” offers a choice. “Waiting to sync” means there is still work on this device.
- **Shared downloads stay readable until the phone next reaches the server.** Once the phone confirms that access ended, it removes the shared material it can no longer show and preserves the reader’s own unsent work.
- Sharing, deleting library items, changing shelves, and editing book details require a connection. Work awaiting sync can be lost with the phone, so the app offers a local recovery export.

## Data and rules

Offline changes are personal. The same person may write from several devices, from an older app, or through an agent with Full access where a tool exists. Sharing changes can affect what another reader’s work refers to. See the current rules for [sharing a book](Technical-design#sharing-a-book) and [who can see what](Library-redesign#who-can-see-what).

| Data | Offline behavior | Rule |
| --- | --- | --- |
| EPUB and PDF places | Save for downloaded editions | Keep a place per reader and edition. Latest real move wins. Keep an alternate if uncertain. |
| Listening place and read-along | Use the matching downloaded files and alignment | Store a separate audio place tied to the media version. Respect pause and seek intent. Offer cross-format jumps explicitly. |
| Preferred edition | Use cached choice | Change online, checking current visibility and the prior choice. Opening an alternative once leaves the preference alone. |
| Finished, unread, abandoned and dates | Display offline. Explicit changes can follow when built. | Track explicit status apart from place, compare revisions and preserve conflicting choices. Unread keeps places. A destructive reset is online. |
| Card reviews and due dates | Answer offline, including Again and new cards | Give each answer an ID. Count distinct answers and replay the schedule. Keep track of the wording reviewed. |
| Review Undo | Undo a known answer offline | Void that exact answer once and replay later answers. |
| Card wording, source links, decks and suspension | Read cached cards. Create and edit online initially. | Version wording and source together. Preserve conflicting versions and keep suspension separate from scheduling. The server assigns one deck per reader and book. |
| Highlights, color and tags | Create and edit offline | Keep distinct IDs and allow overlaps. Treat an anchor as a unit. Combine independent changes and flag conflicting edits to the same field. |
| Page and audio bookmarks | Create, name and delete offline. Built. From playback controls later. | Allocate the ID when captured. Separate captures at the same position stay distinct. Keep the source version and whole-audio time. Any voice attachment needs its own durable file and receipt. |
| Typed notes | Create and edit offline | Keep text revisions with their parent. Preserve both branches privately. A missing parent leaves a recoverable draft. |
| Existing derived notes, summaries and files | Read cached material if included | Generate, replace or remove online. Preserve versions, provenance and cost. Check the current revision before making a replacement current. |
| Private and shared shelves | Read cached shelves | Write online. Add or remove individual memberships and check their prior state. Protect renames and reordering with revisions. Shared shelf membership requires a currently shared book. |
| Catalog, authors, series, covers and details | Browse and search cached metadata. Search downloaded text locally. | Publish only visible summaries. Edit online against the fields the editor saw. Combine independent edits and check related fields together. |
| Files, chapters, alignments, transcripts, joins and splits | Use a matching downloaded set | Make changes online. Recheck access to every source, follow surviving items after a move, and invalidate stale media or anchors. |
| Sharing, hiding and unsharing | Online | Recheck audience before accepting a change. Refresh affected views and keep private contributions private. |
| Trash, restore, permanent deletion and edition removal | Online | Distinguish hidden, restorable and removed items. An update cannot recreate its missing parent. Keep unsent personal work separately. |
| Theme, daily limit and study zone | Use cached settings | Change server settings online initially. Patch individual keys and keep the server’s study-day rules. |
| Reader layout, playback rate, library view and download choices | Change on this device | Keep device preferences local and serialize writes to each setting. |
| Downloaded files, covers and index | Use or remove this phone’s copy | Fetch online. Verify the bytes and version before publishing. Ignore late callbacks for cancelled downloads. |
| Sign-in, people, sessions and agent connections | Online | The server decides access. Keep each local account’s data and work isolated. |
| Sources, uploads, imports, jobs, backups and exports | Online, with a separate local recovery export | Keep existing job and storage checks. Give delayed work explicit IDs and recheck permissions before applying it. |

## Design

### 1. Share a contract and keep one authority

Put versioned wire schemas in the shared package and transport in the client package. Share the pure queue and replay logic as features adopt it. Keep device storage, player recovery and reader movement detection in their own components. Route accepted commands through existing services.

Keep three records of state independently. The **confirmed copy** holds the last complete server view with opaque revisions. The **outbox** holds original pending changes with base revisions or base fields, plus dependencies. The app overlays these on the confirmed copy. **Recovery** holds conflicting versions, blocked work and alternate places. Record every relevant revision change, including legacy and agent writes. Compare the fields a command changes, combine independent edits, and preserve both versions when the same meaningful field conflicts or its base is unknown.

### 2. Save once, deliver as often as needed

Save the local edit, operation ID and installation sequence in one durable write. A new object also has a stable ID. Send version, expected server and restore generation, account, installation and sequence, operation ID, kind, target, base revision, dependencies and any clock evidence. The session determines who is acting.

Retry the same operation after a timeout or restart, backing off and respecting dependencies. Let unrelated work proceed past a blocked item. Serialize dependent edits. Once sent, an operation keeps its original contents. Coalesce only superseded, unsent place samples or intermediate drafts from the same editing session.

At acceptance, check identity, reserve a unique receipt per account and operation, and recheck access and domain rules. Commit the effect, revision, receipt and any required activity together. A repeat ID with the same input gets the same logical outcome, subject to current visibility. A repeat ID with different input is invalid. Keep only the receipt information needed to do this.

Apply an acknowledgment locally with its confirmed state or recovery outcome, and clear only that operation. Ignore stale responses and old session generations. Keep review identities and void targets with their history. Retain compact receipts for irreplaceable work and use a per-installation counter for frequent place samples. If the app cannot tell whether a change was accepted, keep it for reconciliation. Sign-in and update requirements pause delivery. Permanent rejections leave a way to recover the work.

### 3. Refresh complete parts of the library

Begin with authenticated snapshots of bounded scopes such as download eligibility, the compact catalog, one book’s annotations or a deck and its schedules. Take a consistent view. Include a format version and a tag that reflects the exact visible contents and their dependencies, including removals. Keep files and large histories separate. Stage and verify the whole response before replacing a scope. Only a complete authoritative response proves absence. An authoritative refusal can stop a specific item from being served immediately.

At launch and reconnection, confirm the account and check eligibility first. Refresh the confirmed copy, send still-valid work against its original base, then refresh affected scopes. Live events can prompt a refresh. Foreground and reconnect checks cover missed events. For larger scopes, fetch a compact manifest and retrieve bodies in groups against the advertised revisions, revalidating the manifest before publishing. Downloads can open while the catalog and study data are still being prepared.

Measure server time, bytes, refresh time, power use and failures before adding a feed. If one is justified, keep a committed cursor and retention floor per visible scope. Record changes or invalidations with the transaction, apply each transaction as a unit, and advance the cursor with the local update. Recheck current access on reads, account for changes from old apps, workers and agents, and fall back to a complete snapshot when a cursor is too old or visibility is hard to track.

### 4. Order by what is known

For places, use the movement recorded when it happened, the base revision and the installation’s local sequence. A move based on the current place can supersede it, including a deliberate rewind. Opening a book, relayout and visiting a search result do not count as moves. Across devices, use server clock samples and record how uncertain the movement time is. If the plausible times overlap, keep the confirmed place and privately offer the alternate. Preserve playback recovery checks so an interrupted stream does not override a newer seek or pause. Save listening checkpoints periodically and at seeks, pauses, track changes and backgrounding.

For reviews, use the same versioned FSRS scheduler on the device and server. The on-device schedule is a prediction. A review records its ID, card and wording revision, observed predecessor, grade, duration and captured time. Freeze an effective time and stable ordering key on acceptance, preserving known order and using a deterministic tie-break. Replay from a checkpoint before the earliest affected answer, skipping precisely the answers that were undone. Recompute due dates, daily counts and statistics together. Retain the old wording and offer a choice if the question changed materially. Keep existing schedules stable through migration and preserve older apps’ review behavior. Use the reader’s study zone and day boundary. If offline devices go over the daily new-card goal, accept the answers and stop offering more new cards that day after reconciliation.

### 5. Handle lost access, deletion and long absences

Recompute the reader’s visible set after unsharing, hiding, moves and restoration. Follow surviving items into authorized private copies. Clear revoked files, covers, alignment, snippets and search entries, and conceal trashed books from normal views. Keep blocked work available for recovery or restoration. Recovery keeps the reader’s own words or grades and excludes revoked excerpts and metadata. Check media versions before applying an anchor. Offer uncertain anchors for manual placement.

A phone returning after months refreshes confirmed scopes and checks pending work individually. A restore or server replacement changes the server’s restore generation. Hold the old queue for reconciliation or export if the generation changes, even when some record IDs match. A server backup may predate changes that were already acknowledged.

### 6. Store and upgrade safely

Start downloads and places in private persistent storage. Verify partial downloads and media versions, stage each generation before switching to it, and keep the last valid copy through interruption. Reconcile the index on startup. Bind the reader bundle and alignment to the matching editions. Cancellation persists across restarts. Report a full disk or a failed save.

What someone makes on the phone is in Expo SQLite, with the local edit and its place in the outbox in one transaction. Places, the catalog and the download index are files ([steps 3 and 4](#build-order)). Keep binaries outside the database. Keep web protection small, using local storage for pending places and IndexedDB for recoverable drafts where needed.

Scope files, caches and queues to the verified server and signed-in person. Invalidate callbacks from an old session before showing another account. An outage keeps the local profile usable. Session expiry pauses delivery and confirmed revocation removes readable cached material while protecting unsent work. Before a voluntary sign-out, offer sync, export or explicit discard.

Negotiate capabilities and keep older API contracts. Version the disk schema, command, snapshot, reader bridge and scheduler independently. Preserve original commands through migration and retries. An older app or server leaves unsupported work available for recovery. Test rollback and follow the [API version policy](Technical-design#versions).

### 7. Show status and offer recovery

Stay quiet when everything is saved. Show “Saved on this phone” and a pending count during an outage, and distinguish work that needs attention from work still retrying. Show both note versions and their common base if available. Apply a resolution only to the versions shown. If the book is no longer available, make the reader’s own work recoverable. Explain when a change needs a connection.

Provide a local export for unsent work before a reset. The planned server export covers the reader’s visible data, including places, annotations, note branches, review history and provenance, in documented readable formats. Keep credentials and other readers’ activity out of both exports. [Personal data export (#18)](https://github.com/oddrationale/carrel/issues/18)

## Build order

1. **Done.** Alongside offline books, make ebook and audiobook places survive interruption, restart and reconnection. [Offline books (#20)](https://github.com/oddrationale/carrel/issues/20)
2. **Done.** Add stable review identities, retry receipts and exact Undo for online study. Prove that existing schedules survive the transition. How it works: [Answers and Undo](Technical-design#answers-and-undo). A device keeps one unconfirmed answer; several waiting answers come with step 5.
3. **Begun.** The library's lists and title search without a connection. The catalog alone doesn't need a database, so this goes over the air first, with the catalog in a file. [The plan](https://github.com/oddrationale/carrel/issues/21#issuecomment-8037965688)
   - Done: the server gives the whole catalog with a tag, and the app keeps it. How it works: [Books on the phone](Technical-design#clients).
   - Done, for the release after 0.16.0: the library's lists, shelves, authors, series, filters and saved views come from the copy, with and without a connection. Covers someone has looked at in a list are kept too. ([Android redesign (#220)](https://github.com/oddrationale/carrel/issues/220))
   - Done, for the same release: where they were in each book, from [`GET /library/places`](API-changes#added-at-level-28), in Continue, "Recently opened" and the lists. A place that hasn't been sent from this phone always counts before the server's. How it works: [Books on the phone](Technical-design#clients).
   - Done, for the release after 0.17.1: searching titles, authors and series without a connection, in the copy. Searching inside books needs the server.
   - Waits for an app that is installed by hand: the covers of the whole library, only on a connection that isn't metered. The installed app can't tell. ([#285](https://github.com/oddrationale/carrel/issues/285))
4. **Done for bookmarks.** Deliver one bookmark end to end, including retry, another device, a missing source and recovery. Use that path for notes and highlights. [Annotations (#22)](https://github.com/oddrationale/carrel/issues/22)
   - Bookmarks in the Android readers came with 0.30.0, and in the audio player with the release after it. Adding, naming and deleting one all work without a connection. How it works: [Books on the phone](Technical-design#clients).
   - Simpler than planned: the row itself is the outbox, and the server keeps no receipts. The ID and the time of the change make a repeat harmless. If two devices rename the same bookmark, the later name wins.
   - The database holds only what someone makes on the phone. Reading places and the catalog stay in files: moving them would bring risk and nothing that readers notice.
   - Next: highlights and notes.
5. Prepare decks offline, predict schedules locally, and reconcile answers and exact Undo on reconnect.

## Tests to require

- Compare a deterministic model against devices, browser tabs, agents and workers. Reorder delivery and acknowledgments, drop live events, and check that all accepted data matches a fresh authorized snapshot. Every durable change should be accepted, pending, explicitly resolved or recoverable.
- Verify database atomicity for receipts, effects and activity, including interruptions and duplicate delivery. Check visibility after unsharing, hiding, trash, restore and media replacement. Verify that private data leaves no identifiers, excerpts or counts in another reader’s view.
- Interrupt before and after local writes, server acknowledgments, snapshot replacement and file verification. Include low storage, a corrupt index, interrupted migration, account change, background playback and cancelled downloads.
- Cover bad clocks, equal times, sleep, reboot, daylight saving, zone changes, long absences and two devices reaching the new-card goal. Compare full schedule replay with checkpoint replay.
- Exercise supported old apps and servers, rollback, restore, and export and reimport of pending work. Measure refresh cost and verify that a cache rebuild preserves unsent edits and existing schedules.

## Ready-made tools considered

The comparison records package versions and release dates observed on **24 December 2026**. These are dated findings. The options all leave Carrel responsible for sharing, downloads, review semantics and recovery.

| Tool | Version and release date | Fit |
| --- | --- | --- |
| [Expo SQLite](https://docs.expo.dev/versions/latest/sdk/sqlite/) | 58.0.20 · 22 Dec 2026 | Chosen for local storage alongside Carrel’s queue and snapshots. Requires a native build. |
| [PowerSync](https://github.com/powersync-ja/powersync-js) | React Native 2.4.4 and web 2.7.2 · 9 Dec 2026 | Strongest ready-made option. Local SQLite and queued writes, with an additional service and Postgres logical replication. Trial it if refresh becomes the bottleneck. |
| [Electric](https://github.com/neondatabase/electric) | JS client 1.5.28 · 9 Sep 2026 | Streams selected rows from Postgres through an additional service. Carrel would still own offline writes and reconciliation. |
| [Zero](https://zero.rocicorp.dev/docs/connection#offline) | 1.13.0 · 11 Dec 2026 | Requires a cache service and new query and mutation integration. Its connection behavior at review time did not support disconnected writes. |
| [WatermelonDB](https://watermelondb.dev/docs/Sync/Backend) | 0.28.0 · 7 Apr 2025 | Local database with no side service. Carrel would build push, pull and access handling. The default field merge needs adaptation for text conflicts and reviews. |
| [TanStack DB](https://tanstack.com/db/latest/docs/guides/offline-transactions) | Offline transactions 1.2.1 · 11 Nov 2026. DB 1.0.0-rc.1.10 · 16 Dec 2026. | Queue helpers for retries and coordination. Useful if Carrel adopts collections and can prove the local edit and outbox survive a crash together. |
| [Yjs](https://github.com/yjs/yjs), [Automerge](https://github.com/automerge/automerge), [Loro](https://github.com/loro-dev/loro) | 13.6.33 · 23 Sep 2026, 3.6.0 · 18 Dec 2026, JS 1.21.2 · 19 Dec 2026, respectively | Possible tools for collaborative editing of a single long note. Library visibility and review ordering still need their own rules. |

Before adopting a sync engine, measure compressed app size, memory and server cost using the same fixtures. Verify access changes and legacy writes, and rehearse switching away with work still pending.
