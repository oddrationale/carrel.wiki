# API changes

Additive changes to the API contract in the [First build plan](First-build-plan#api-contract). Everything is in `packages/shared`
(zod schemas + types) and in the live spec at `GET /api/openapi.json` on any Carrel server. Nothing was renamed or removed.

All paths are under `/api/v1`.

## New endpoints

| Method & path | Returns | Why |
|---|---|---|
| GET `/editions/:id` | `Edition` | `reader.html` fetches the edition to find its file URL (the plan mentions this call). Accepts `?t=`. |
| DELETE `/shelves/:id` | `{ ok }` | Delete a shelf. |
| PATCH `/shelves/:id` | `Shelf` | Rename a shelf (`{ name }`). |
| POST `/books/:id/merge` | `BookDetail` | Move other books into this one (`{ bookIds, as? }`). `as` is what their full editions are to this book: `companion` (default: a workbook or guide, shown under Study), `excerpt`, `adaptation`, or `full` (the same book in another format or edition). Places, flashcards, notes and chats move along; shelves only with `full`. The emptied books are gone. 409 `job_in_progress` while a job runs for any of them. |
| POST `/editions/:id/separate` | `BookDetail` | Make an edition a book of its own and return it, with the title, authors, details and cover it had when it was moved in by `merge`. 409 `last_edition` for a book's only edition. |
| DELETE `/shelves/:id/books/:bookId` | `{ ok }` | Same as `DELETE /shelves/:id/books` with `{ bookId }`, for clients that can't send a DELETE body. Both work. |
| GET `/trash` | `TrashResponse` `{ items: TrashItem[], days }` | Books in the trash, newest first. `TrashItem` is a `BookSummary` plus `trashedAt` and `deleteAfter?` (absent when `days` is 0, meaning the trash never empties on its own). |
| POST `/trash/:id/restore` | `{ ok }` | Puts a book back with its places, cards and shelves. 404 if it isn't in the trash. |
| DELETE `/trash/:id` | `{ ok }` | Deletes one book in the trash for good (database rows and its library folder). 404 if it isn't in the trash. |
| DELETE `/trash` | `{ ok, deleted }` | Empties the trash. |
| GET `/backups` | `BackupsResponse` | The 50 newest database backups, the schedule (`schedule`, a cron or null when off), whether off-server copies are set up (`offsite`), and the retention (`keepDaily`, `keepWeekly`). |
| POST `/backups` | `Backup` | "Back up now". Queues a backup for the worker, or returns the one already waiting or running. |
| GET `/backups/:id/download` | file | The backup (`pg_dump` custom format). Cookie or bearer auth only (no `?t=`). 404 once pruned. |
| GET `/storage` | `StorageStatus` `{ kind, disk, bucket }` | Where the book files are. `kind` is `bucket` when a [storage bucket](Deploying#keeping-books-in-a-bucket) is set up, else `disk`. `disk` has `files`, `bytes`, `freeBytes?` and `totalBytes?` (with a bucket, its files are the ones waiting to move); `bucket` has `files` and `bytes`. |
| POST `/uploads?name=` | `Upload` `{ id, name, sizeBytes, sha256 }` (201) | Library model. The raw file is the request body (any content type). Use the id in the JSON calls below within a day; unused uploads are deleted. 413 `too_large` over `UPLOAD_MAX_MB`, 400 `upload_failed` for an empty or interrupted upload. |
| POST `/books/:id/editions` | `Edition` (201) | Add an edition from uploads (`CreateEditionRequest`): one ebook file or an audiobook's tracks, with `title?`, `narrators?`, `provenance?` (default `{ madeBy: 'owner' }`), `sourceEditionId?`, `preferred?`, `extent?` (default: that of `sourceEditionId`, else `full`) and `chapterAudio?` (each file is one chapter's audio that can be replaced on its own). Kind and format come from the file name. 409 `duplicate` (same file already in the book), 400 `unsupported_format` / `unreadable`. |
| PATCH `/editions/:id` | `Edition` | Rename (`title`, `narrators`), set its `extent`, or choose it as the edition that opens for its kind (`preferred: true`; `false` lets Carrel choose again). |
| DELETE `/editions/:id` | `{ ok }` | Remove an edition for good: its library files, places, read-along and transcript. Source files stay and aren't imported again. 409 `last_edition` (the book's only edition), 409 `job_in_progress`. |
| POST `/editions/:id/segments` | `Edition` | Chapter audio: add or replace chapters (`segments: [{ upload, title?, provenance?, replace?, at? }]`). Replaced audio is kept (as `replacedFiles`) until removed. The edition's `version` goes up; read-along, transcript and listening places are moved to the new timeline. 400 `bad_index`. |
| DELETE `/editions/:id/replaced` | `Edition` | Delete the audio that newer chapter audio replaced. |
| PUT `/editions/:id/alignment` | `DerivedItem` | Store read-along sync for this audiobook and `ebookEditionId` (`granularity`, `coverage`, `spans`, `provenance`). A new version when the pair already has one. |
| PUT `/editions/:id/transcript` | `DerivedItem` | Store a transcript of this audiobook (`segments: [{ startMs, endMs, text, speaker?, wordsMs? }]`, `language?`, `provenance`). `wordsMs` has one time per word of `text` (split at spaces), in milliseconds from the line's start; 400 when the counts differ. A new version when one exists. Its text becomes searchable. |
| GET `/editions/:id/transcript` | `TranscriptResponse` | The newest transcript: `{ id, editionId, version, provenance, language?, segments }`, without `wordsMs` (those are only in the work file). 404 when there is none. |
| GET `/editions/:id/work-file` | `EditionWorkFile` | One JSON file for skill scripts. An ebook: its paragraphs with `href` and `para`, numbered as in the reader, their `role?` (`heading`, `note`, `table`) and `noterefs?` (where footnote markers are), plus `documents?` (the EPUB's own `epub:type` for each file) and `images?` (descriptions, each with the paragraph it comes before). An audiobook: its tracks with signed links to the audio, its chapters, and the newest transcript with word times. An agent gets a link to it from `get_download_links`. |
| GET `/books/:id/derived?kind=` | `{ items: DerivedItem[] }` | Summaries, notes, transcripts, read-along data and anything else made from the book. |
| POST `/books/:id/derived` | `DerivedItemDetail` (201) | Add an item (`CreateDerivedRequest`: `kind`, `title`, `scope?`, `sources?`, `reaches?`, `provenance`, `format`, and `body` (inline, up to 2 MB) or `upload`). Kinds `read_along` and `transcript` go through the edition endpoints above. 400 `bad_source` for a source edition of another book. |
| GET `/derived/:id?version=` | `DerivedItemDetail` | The item with the inline `body` of the newest version (or `version`), `shown` and `history`. |
| GET `/derived/:id/content?version=` | file | The raw content. Accepts `?t=`. |
| POST `/derived/:id/versions` | `DerivedItemDetail` | Make it again: a new version; older ones are kept until removed. |
| PATCH `/derived/:id` | `DerivedItemDetail` | Rename, or change `reaches`. |
| DELETE `/derived/:id` | `{ ok }` | Remove the item and every version. |
| GET `/connections` | `ConnectionsResponse` | The MCP address (`mcpUrl`), the skills this server offers and where to download them. `signIn` says whether apps can sign in with OAuth (needs an https address). |
| GET `/access-tokens` | `{ items: AccessToken[] }` | Access tokens for agents and scripts: `{ id, name, scope: read\|write, hint, createdAt, lastUsedAt?, lastClient? }`. `hint` is the last four characters. Also lists apps that signed in with OAuth: `kind` is `app` (else `token`) and `hint` is empty. |
| POST `/access-tokens` | `{ item, token }` (201) | Make a token (`{ name, scope }`). The token (`crl_…`) is only ever returned here; the server keeps a hash. 409 `too_many` past 50. |
| DELETE `/access-tokens/:id` | `{ ok }` | Revoke a token or disconnect an app. It and every file link made with it stop working at once. |
| GET `/oauth/request?request=` | `{ app?: { name, host, returnHost, local }, scopes, redirectTo? }` | For the approval page: which app is asking to connect and what it can be given (the first scope is suggested). `request` is the value `/oauth/authorize` passed to `/connect`. With `redirectTo`, send the browser there instead. Needs a session, not an access token. |
| POST `/oauth/request` | `{ redirectTo }` | The answer: `{ request, approve, scope? }`. Send the browser to `redirectTo`. |
| GET `/access-tokens/activity` | `{ items: TokenActivityItem[] }` | What agents changed, newest first (kept for 90 days): `{ id, tokenName, client?, tool, summary, bookId?, bookTitle?, createdAt }`. |
| GET `/skills.zip` | file | The skill folders, for agents that load skills from disk. |
| POST `/mcp` | MCP | Not under `/api/v1`. The MCP server; needs an access token. See [MCP server](AI-agent#mcp-server). |
| DELETE `/derived/:id/versions/:version` | `DerivedItemDetail` | Remove one version. 409 `only_version` for the last one. |

Outside `/api/v1`, for apps that sign in with OAuth (see [Technical design → OAuth](Technical-design#oauth-for-mcp-clients)):
`GET /.well-known/oauth-protected-resource[/mcp]`, `GET /.well-known/oauth-authorization-server`,
`GET /oauth/authorize` and `POST /oauth/token`.

### The librarian and its chats

Unless the server has `LIBRARIAN=true`, `/librarian/*` and `/chats*` answer 404, and `settings.librarian` says
`available: false` and `keySet: false`.

They need a signed-in user (not an access token). While the librarian is off, starting a reply answers 400 `librarian_off`.

| Method & path | Returns | Why |
|---|---|---|
| PUT `/librarian/key` | `LibrarianSettings` | Save the OpenRouter key (`{ key }`), checked with OpenRouter first and stored encrypted. |
| DELETE `/librarian/key` | `LibrarianSettings` | Remove it, which turns the librarian off. |
| GET `/librarian/models` | `{ items: LibrarianModel[] }` | OpenRouter's models that can call tools, with prices per million tokens; a few have `suggested`. |
| GET, DELETE `/librarian/memory` | `{ text }`, `{ ok }` | What the librarian remembers about the user. |
| GET `/librarian/citations/:code?quote=` | `Citation` | Where a `cite:` link in an answer points: `href` and `phrase` for an ebook, `audioMs` for an audiobook. Repeat `quote` for the words quoted beside it. |
| GET `/chats?q=&bookId=` | `{ items: Chat[] }` | Chats by last activity. Chats without a message aren't listed. |
| POST `/chats` | `ChatDetail` | A new chat, about a book (`{ bookId }`) or the library. |
| GET, PATCH, DELETE `/chats/:id` | `ChatDetail`, `Chat`, `{ ok }` | Read it (with `running` and any `approval` it waits for), rename it, delete it. |
| POST `/chats/:id/runs` | event stream | Ask for a reply: `{ message }`, `{ retry: true }` after a failed or stopped one, or `{ approval: { id, approve: [true] } }` to answer the card. 409 `busy` while a reply is being written. |
| GET `/chats/:id/stream` | event stream | Follow the reply being written, from any device. |
| POST `/chats/:id/stop` | `{ ok }` | Stop it. |

A reply goes on when nobody listens. The stream has the events `metadata`, `values` (the whole conversation, first and last), `messages` (more text), `custom` (the steps so far) and `error`, with a comment every 15 seconds to keep proxies from closing it. The types are in `packages/shared/src/librarian.ts`; `ChatSession` in `packages/client` does all of this for the apps.

## New optional fields

- `Locator.para?: number` – paragraph index within `href` (same numbering as search passages).
- `Edition.bookId?`, `Edition.pageCount?` (PDFs).
- `BookSummary.coverInk?` – text colour that reads on `coverColor` (from the prototype's placeholder palette).
- `BookSummary.coverAspect?` – the cover's width divided by its height (1 for a square audiobook cover), so clients can keep its shape before it loads. Absent without a cover, or until the worker has measured an older one (it does that when it starts).
- `GET /books?sort=`: also `opened` – the book whose reading or listening place changed last comes first; books never opened follow.
- `NeedsLook.caption?` (e.g. "EPUB, from Sources") and `NeedsLook.createdAt?`.
- `DeckSummary.bookTitle?`, `ReviewItem.bookTitle?`.
- `Shelf` objects (GET/POST `/shelves`) are `{ id, name, bookCount }`.
- `PUT /progress/:editionId` body: `device?` (display only).
- `GET /search`: `offset?` for paging passages ("Show all N passages": pass `bookId` + `offset`).
- `GET /sources/browse` response: `path?` (the browsed folder).
- `POST /sources` body: `kind?` (`folder` default).
- `POST /review/:cardId` body: `deckId?` – limits `next` to one deck (same as `?deckId` on `/review/next`).
- `StatusResponse.startedAt?` – when the server process started (ISO time). It changes on every restart, so `mise run deploy` can tell that a deploy has finished.
- `LibraryHome.trashCount?` – books in the trash. Clients show the Trash entry only when the server sends it.
- `StudyStats.retentionSamples?` – how many reviews `retention30d` is measured over (reviews of cards already in the review state, last 30 days). `0` means there's no figure yet, so clients show "–" instead of 0%. `hasRetention()` in `packages/shared` does that check and falls back to hiding 0 for older servers.
- **Library model** (see [Technical design](Technical-design#editions-provenance-and-derived-content)):
  - `Edition`: `provenance?` (`Provenance` `{ madeBy: import|owner|librarian, service?, provider?, model?, voice?,
    voiceName?, costUsd?, note? }`; AI-made means `model` is set), `sourceEditionId?`, `version?`, `preferred?`,
    `segments?` (chapter audio: `{ index, fileId, title, startMs, durationMs, provenance? }`), `replacedFiles?` and
    `hasTranscript?`. AI narrations keep `narration` for older apps.
  - `BookDetail`: `preferred?` `{ ebook?, audiobook? }`: the edition of each kind that Read and Listen open (the
    owner's pick, else the one with the most recent place, else the first EPUB / a recorded audiobook / the newest
    AI narration; `Edition.preferred` marks only the owner's pick). `reading` and `listening` are the places in
    those editions. `readAlongs?` (every synced pair), `derived?` (`DerivedItem[]`, without content) and `furthest?` (the furthest place in the book, 0–1).
  - `Edition.extent?`: `excerpt` (only part of the book, such as one chapter's audio), `adaptation` (rewritten or
    condensed) or `companion` (goes with the book: a workbook, a handout); absent means the full book. Places in these editions don't count as places in the book: they are left out of
    `furthest`, `BookSummary.progress`, `jump` and `LibraryHome.continue` (unless the book has no full edition), and
    Read and Listen open one only when the owner picked it or there is nothing else of that kind.
    `ReadAlong.id?` is the derived item.
  - `Edition.wasBook?`: it was a book of its own before it was moved into this one.
  - `DerivedItem`: `{ id, bookId, kind, title, scope { editionId?, chapter?, start?, end? }, sources, reaches?,
    version, versions, provenance, format, sizeBytes, contentUrl, createdAt, updatedAt }`. `reaches` is how far into
    the book it goes (0–1); clients hide an item past `furthest` until asked. Show unknown kinds generically.
  - `GET /search`: `transcripts=true` also returns transcript passages, which carry `Passage.audioMs?` (play from
    there). Without it, results are as before.

- **The librarian**: `Settings.librarian?` is `{ available, on, keySet, keyHint?, keyFromEnv?, model, monthUsd }`; hide the
  librarian when it is absent or `available` is false (the server runs no agent service). `PATCH /settings` takes `librarianOn` (400
  without a key) and `librarianModel`. `BookDetail.spoilerProtection?` says whether the librarian keeps to what the
  user has read in this book, and `PATCH /books/:id` takes `spoilerProtection` to change it.
- `Provenance.agent?`: the agent that made something, e.g. "Claude Code". With it, AI-made means `model` **or** `agent` is set.

- **The reader page** (`/reader/reader.html`, messages to the app): `ready` has `layout`, `reflowable` or `fixed` (the
  book's own pages; settings for text don't apply). Older servers don't send it: treat that as `reflowable`. In
  `relocate`, `minutesLeftInChapter` is `null` when it isn't known, as in a fixed layout; it used to be left out.

## Semantics worth knowing

- **Files in a storage bucket** come from the same `GET /files/:id`, with the same ranges and ETags; `Last-Modified` is only sent for files on disk. New errors: 502 `storage_error` (the bucket didn't answer) and 503 `storage_unavailable` (the file is in a bucket the server has no settings for).

- **Access tokens** (`Authorization: Bearer crl_…`, never in a URL or cookie) reach `/mcp` and a fixed list of REST
  endpoints: reading the library, and, with a `write` token, adding and changing cards, shelves, editions, derived
  content, read-along and transcripts, starting a scan or a backup. Everything else (settings, tokens, sources,
  backup files, the trash, removing anything) answers 403 `forbidden`. A `read` token gets 403 for every change.
- **File links**: `/files/:id`, `/derived/:id/content`, `/editions/:id/work-file` and `POST /uploads` also accept `?k=<key>`, a signed link made by
  an MCP tool. It works for an hour, for that one file (an upload link takes any number of files), and stops when its
  token is revoked.

- **Auth**: `Authorization: Bearer`, the `carrel_session` cookie, or `?t=<token>` (only on GET `/files/*`,
  `/books/:id/cover`, `/editions/*`, `/events`). Login with `kind: 'web'` (default) also sets the cookie;
  `kind: 'device'` doesn't.
- **Errors** are `{ error: { code, message } }`. Codes used: `invalid_request` (400, zod validation),
  `unauthorized`/`invalid_credentials` (401), `not_found` (404), `already_set_up`/`already_exists`/`job_in_progress`/`duplicate`/`last_edition`/`only_version` (409),
  `too_large` (413), `unsupported_format`/`unreadable`/`bad_index`/`bad_source`/`upload_failed` (400),
  `rate_limited` (429, login is limited to 5/min/IP), `internal` (500).
- **Failed sign-ins**: after 10 failed ones for an account within 15 minutes, `POST /auth/login` answers 429
  `too_many_failures`. A browser that has signed in to the account before is counted by itself. The answer is the
  same for an email without an account.
- **Other websites**: a change signed with the session cookie that comes from another website's page answers 403
  `other_site`. Access tokens, signed links and the origins in `CORS_ORIGINS` aren't affected.
- **First run**: `POST /setup` also adds `SOURCES_DIR` itself as a source labelled "Sources" and starts a scan
  (turn off with `AUTO_SOURCE=false`).
- **hrefs** (TOC items, search passages, locators made by the server) are paths inside the EPUB zip, e.g.
  `OEBPS/ch01.xhtml#c1`, which is what foliate-js resolves.
- **Search passages**: `para` is the 0-based index of non-empty block elements (p, h1–h6, li, div, …) in that
  spine document. `snippet` is HTML-escaped text with `<mark>` around matches. Passage order: by rank across
  books; in book order when `bookId` is given.
- **`BookDetail.jump`**: `from` is the kind whose place is further along; `to` is the kind that is behind and
  `locator` points into that edition (`fraction` + `href` for an ebook, `fraction` + `audioMs` for an audiobook).
  `label` is the place in the target edition ("CHAPTER VI. Pig and Pepper", or a chapter title / clock time for
  audio). The client writes the sentence ("You listened further · Jump to …"). Shown when the lead is > 1% of
  the book; without an alignment the conversion is by fraction (ebook fraction = share of extracted text).
- **Decks**: every book has a deck (`BookDetail.deck.id` is always set); `GET /decks` lists only decks with cards.
  `due` counts (deck, book, study summary) include new cards still allowed today.
- **Review**: Again schedules the card 10 minutes out (learning/relearning); other grades use FSRS (90%
  retention, no fuzz). `GET /review/next` serves due cards first, then new cards up to the daily limit; it never
  serves a learning card before it is due, so after Again the session ends with "N cards to try again in
  10 minutes" (`done.again`). `done` counts today's reviews (server time zone, `TZ`).
- **Undo** voids the most recent review (any deck) and restores only that card's schedule; edits made since stay.
  404 `not_found` when there is nothing to undo.
- **Sources**: `Source.path` is relative to `SOURCES_DIR` (`"."` is the folder itself). `POST /sources` accepts a
  relative path or an absolute one inside `SOURCES_DIR`, and starts a scan.
- **Needs a look** actions: `merge` on `uncertain_match` moves the new book's editions (and cards, shelves) into
  `candidateBookId`; `merge` on a `duplicate` with a second edition removes that extra edition; `dismiss` and
  `keep_separate` just close the item. `find_details` items can only be dismissed in this build.
- **SSE** (`GET /events`): events `hello` (on connect), `job` (`Job`), `library` (`{ reason, bookId? }`, reasons:
  `imported`, `progress`, `book_updated`, `book_deleted`, `book_trashed`, `book_restored`, `sources`, `needs_look`, `edition_added`, `edition_changed`,
  `edition_removed`, `derived_changed`, `cards_changed`). A `: ping` comment every 25 s.
- **Covers**: `coverUrl` includes `?v=<updatedAt>` for cache busting; `?size=sm` is ~320 px wide, default ~1200 px.
  Ebook covers replace audiobook art when both exist.
- **Trash** (data safety): `DELETE /books/:id` moves the book to the trash instead of deleting it at once (same
  request and response, so older apps keep working; their wording just says "delete"). It answers 409
  `job_in_progress` while a job for the book is queued, running or paused. A trashed book is left out of every
  list, count, search, shelf, deck and the review queue; `GET /books/:id` and `PATCH` answer 404. Its files, covers,
  places, cards and shelves stay until the trash is emptied, so restoring brings everything back. The worker
  deletes books trashed more than `TRASH_DAYS` (default 30) days ago, once a day. A scan doesn't import a copy of a
  trashed book again. SSE `library` reasons add `book_trashed` and `book_restored`.
- **Backups**: `Backup` is `{ id, kind: daily|weekly|manual, status: queued|running|done|failed, createdAt,
  finishedAt?, sizeBytes?, error?, uploaded, uploadError?, downloadUrl? }`. `uploaded` means the off-server copy is
  in the bucket. See [Deploying](Deploying#backups).
- **Progress PUT** with an older `clientUpdatedAt` than the stored one returns the stored progress unchanged (200).

## Narration and read-along

**Carrel no longer makes audiobooks itself** ([#73](https://github.com/oddrationale/carrel/issues/73)). Narrated editions, their read-along and the record of
what they cost stay. The endpoints of the narration job stay too, marked deprecated, so older Android apps get a clear answer:

| Endpoint | Now |
|---|---|
| `PUT /ai/key`, `POST /ai/voices/preview`, `POST /books/:id/narration/estimate`, `POST /jobs/narration`, `POST /jobs/:id/approve-ceiling` | 410 `narration_removed`, "Carrel no longer makes audiobooks itself. The ones you have keep working." |
| `PATCH /settings` with `aiEnabled: true` | 410 `narration_removed`. `Settings.aiEnabled` is always false, so older apps hide their narration screens. |
| `POST /ai/key/test` | `{ ok: false, message }` |
| `GET /ai/voices` | `{ groups: [] }` |
| `GET /ai/spending` | Past narration costs this month; nothing new is added. |
| `DELETE /ai/key` | Removes an OpenRouter key saved by an earlier version. Nothing uses it. |
| `POST /jobs/:id/cancel` | Cancels a queued import job; other jobs answer 400 `not_cancellable`. |

What applies to read-along and to narrated editions:

- **`BookDetail.readAlong`**: the pair of the editions that open by default (the owner's choice, else the one
  with the latest place, else for audiobooks a recorded one or the newest AI narration); else a pair with the
  ebook or audiobook that opens; else the newest. `readAlongs` lists every pair. Alignments are stored as derived
  content of kind `read_along` (versions kept), so `GET /editions/:id/alignment` returns the newest version.
- **`GET /editions/:audioEditionId/alignment?ebook=`** → `{ granularity, audioEditionId, ebookEditionId,
  coverage, spans }` (`ebook` optional: defaults to the newest alignment of that audiobook). Accepts `?t=`.
  Span: `{ href, para, start?, end?, startMs, endMs }` — `href` is the spine document path inside the EPUB (same as
  `text_segments.spine_href` and search passages), `para` the paragraph index in it, `start`/`end` UTF-16 offsets
  into that paragraph's text as stored in `text_segments` (phrase spans only; paragraph spans have none), and
  `startMs`/`endMs` positions in the whole M4B. Spans are sorted, don't overlap, and short pauses inside a chapter
  are given to the span before them (so the highlight doesn't flicker off between phrases). `coverage` = narrated
  text characters / all text characters of the ebook.
- **Narrated edition**: `kind: 'audiobook'`, `format: 'm4b'`, `title: 'AI narration · <Voice>'`,
  `narrators: ['<Voice>']`, `narration: { provider, model, voice, voiceName }`; file
  `<Title> - AI narration (<Voice>).m4b` in the book's folder, with chapter markers and the cover. A narration longer
  than 8 hours is stored as parts cut at chapter boundaries, `… (<Voice>) - Part 1 of N.m4b` and so on: one edition
  whose files are tracks with `startMs` in whole-book time, each part with its own chapter markers, tags and cover.
  (Android's player keeps a table entry for every AAC frame in memory, so one very long file runs out of memory;
  see [#80](https://github.com/oddrationale/carrel/issues/80).) Older single-file narrations over 8 hours are split
  once when the worker starts.
