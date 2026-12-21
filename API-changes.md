# API changes

Additive changes to the API contract in the [First build plan](First-build-plan#api-contract). Everything is in `packages/shared`
(zod schemas + types) and in the live spec at `GET /api/openapi.json` on any Carrel server. Nothing was renamed or removed.

All paths are under `/api/v1`.

## New endpoints

| Method & path | Returns | Why |
|---|---|---|
| GET `/editions/:id` | `Edition` | `reader.html` fetches the edition to find its file URL (the plan mentions this call). Accepts `?t=`. |
| DELETE `/shelves/:id` | `{ ok }` | Delete a shelf. |
| DELETE `/shelves/:id/books/:bookId` | `{ ok }` | Same as `DELETE /shelves/:id/books` with `{ bookId }`, for clients that can't send a DELETE body. Both work. |
| GET `/trash` | `TrashResponse` `{ items: TrashItem[], days }` | Books in the trash, newest first. `TrashItem` is a `BookSummary` plus `trashedAt` and `deleteAfter?` (absent when `days` is 0, meaning the trash never empties on its own). |
| POST `/trash/:id/restore` | `{ ok }` | Puts a book back with its places, cards and shelves. 404 if it isn't in the trash. |
| DELETE `/trash/:id` | `{ ok }` | Deletes one book in the trash for good (database rows and its library folder). 404 if it isn't in the trash. |
| DELETE `/trash` | `{ ok, deleted }` | Empties the trash. |
| GET `/backups` | `BackupsResponse` | The 50 newest database backups, the schedule (`schedule`, a cron or null when off), whether off-server copies are set up (`offsite`), and the retention (`keepDaily`, `keepWeekly`). |
| POST `/backups` | `Backup` | "Back up now". Queues a backup for the worker, or returns the one already waiting or running. |
| GET `/backups/:id/download` | file | The backup (`pg_dump` custom format). Cookie or bearer auth only (no `?t=`). 404 once pruned. |
| POST `/uploads?name=` | `Upload` `{ id, name, sizeBytes, sha256 }` (201) | Library model. The raw file is the request body (any content type). Use the id in the JSON calls below within a day; unused uploads are deleted. 413 `too_large` over `UPLOAD_MAX_MB`, 400 `upload_failed` for an empty or interrupted upload. |
| POST `/books/:id/editions` | `Edition` (201) | Add an edition from uploads (`CreateEditionRequest`): one ebook file or an audiobook's tracks, with `title?`, `narrators?`, `provenance?` (default `{ madeBy: 'owner' }`), `sourceEditionId?`, `preferred?` and `chapterAudio?` (each file is one chapter's audio that can be replaced on its own). Kind and format come from the file name. 409 `duplicate` (same file already in the book), 400 `unsupported_format` / `unreadable`. |
| PATCH `/editions/:id` | `Edition` | Rename (`title`, `narrators`) or choose it as the edition that opens for its kind (`preferred: true`; `false` lets Carrel choose again). |
| DELETE `/editions/:id` | `{ ok }` | Remove an edition for good: its library files, places, read-along and transcript. Source files stay and aren't imported again. 409 `last_edition` (the book's only edition), 409 `job_in_progress`. |
| POST `/editions/:id/segments` | `Edition` | Chapter audio: add or replace chapters (`segments: [{ upload, title?, provenance?, replace?, at? }]`). Replaced audio is kept (as `replacedFiles`) until removed. The edition's `version` goes up; read-along, transcript and listening places are moved to the new timeline. 400 `bad_index`. |
| DELETE `/editions/:id/replaced` | `Edition` | Delete the audio that newer chapter audio replaced. |
| PUT `/editions/:id/alignment` | `DerivedItem` | Store read-along sync for this audiobook and `ebookEditionId` (`granularity`, `coverage`, `spans`, `provenance`). A new version when the pair already has one. |
| PUT `/editions/:id/transcript` | `DerivedItem` | Store a transcript of this audiobook (`segments: [{ startMs, endMs, text, speaker? }]`, `language?`, `provenance`). A new version when one exists. Its text becomes searchable. |
| GET `/editions/:id/transcript` | `TranscriptResponse` | The newest transcript: `{ id, editionId, version, provenance, language?, segments }`. 404 when there is none. |
| GET `/books/:id/derived?kind=` | `{ items: DerivedItem[] }` | Summaries, notes, transcripts, read-along data and anything else made from the book. |
| POST `/books/:id/derived` | `DerivedItemDetail` (201) | Add an item (`CreateDerivedRequest`: `kind`, `title`, `scope?`, `sources?`, `reaches?`, `provenance`, `format`, and `body` (inline, up to 2 MB) or `upload`). Kinds `read_along` and `transcript` go through the edition endpoints above. 400 `bad_source` for a source edition of another book. |
| GET `/derived/:id?version=` | `DerivedItemDetail` | The item with the inline `body` of the newest version (or `version`), `shown` and `history`. |
| GET `/derived/:id/content?version=` | file | The raw content. Accepts `?t=`. |
| POST `/derived/:id/versions` | `DerivedItemDetail` | Make it again: a new version; older ones are kept until removed. |
| PATCH `/derived/:id` | `DerivedItemDetail` | Rename, or change `reaches`. |
| DELETE `/derived/:id` | `{ ok }` | Remove the item and every version. |
| DELETE `/derived/:id/versions/:version` | `DerivedItemDetail` | Remove one version. 409 `only_version` for the last one. |

## New optional fields

- `Locator.para?: number` – paragraph index within `href` (same numbering as search passages).
- `Edition.bookId?`, `Edition.pageCount?` (PDFs).
- `BookSummary.coverInk?` – text colour that reads on `coverColor` (from the prototype's placeholder palette).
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
    those editions. `readAlongs?` (every synced pair), `derived?` (`DerivedItem[]`, without content) and `furthest?` (the furthest place in any edition, 0–1).
    `ReadAlong.id?` is the derived item.
  - `DerivedItem`: `{ id, bookId, kind, title, scope { editionId?, chapter?, start?, end? }, sources, reaches?,
    version, versions, provenance, format, sizeBytes, contentUrl, createdAt, updatedAt }`. `reaches` is how far into
    the book it goes (0–1); clients hide an item past `furthest` until asked. Show unknown kinds generically.
  - `GET /search`: `transcripts=true` also returns transcript passages, which carry `Passage.audioMs?` (play from
    there). Without it, results are as before.

## Semantics worth knowing

- **Auth**: `Authorization: Bearer`, the `carrel_session` cookie, or `?t=<token>` (only on GET `/files/*`,
  `/books/:id/cover`, `/editions/*`, `/events`). Login with `kind: 'web'` (default) also sets the cookie;
  `kind: 'device'` doesn't.
- **Errors** are `{ error: { code, message } }`. Codes used: `invalid_request` (400, zod validation),
  `unauthorized`/`invalid_credentials` (401), `not_found` (404), `already_set_up`/`already_exists`/`job_in_progress`/`duplicate`/`last_edition`/`only_version` (409),
  `too_large` (413), `unsupported_format`/`unreadable`/`bad_index`/`bad_source`/`upload_failed` (400),
  `rate_limited` (429, login is limited to 5/min/IP), `internal` (500).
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
  `edition_removed`, `derived_changed`). A `: ping` comment every 25 s.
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

The endpoints and fields in [Narration and read-along](Narration-and-read-along#server) are built as written. What differs or was added:

- **`Settings`**: `aiEnabled` (true only while a key is set; `PATCH` with `aiEnabled: true` and no key → 400 `no_key`),
  `monthlyLimitUsd` (default 10, `PATCH` accepts 0–100000), `openrouterKeySet`. Additions: `openrouterKeyHint?`
  (masked, `sk-or-…` + last 4) and `openrouterKeyFromEnv?` (the key comes from `OPENROUTER_API_KEY`, which wins
  over a saved key; `DELETE /ai/key` then only removes the saved one).
- **`PUT /ai/key`** → `{ ok }`; **`DELETE /ai/key`** → `{ ok }` (also turns AI off if no key is left);
  **`POST /ai/key/test`** → `{ ok, label?, message? }` (a bad key is `ok: false` with a message, not an HTTP error).
- **`GET /ai/voices`**: each group also has `models: [{ model, name, pricePer1kUsd, default }]` (Eleven v4 Turbo
  default + v4; MAI-Voice-2.1-Flash default + 2.1) and `priceIsEstimate?` (live prices unavailable). `voices` and
  `pricePer1kUsd` are for the group's default model; a voice id is `model:voice` and the same voice works with the
  other model of the group. English voices only. Prices come from OpenRouter's public models API.
- **`POST /ai/voices/preview`** → `audio/mpeg`. 400 `ai_disabled` / `unknown_model` / `unknown_voice`, 402
  `monthly_limit`. Repeats of the same model + voice + text come from a cache and cost nothing.
- **`POST /books/:id/narration/estimate`**: body also takes `chapterRange?: { from, to }` (0-based chapter indexes
  of the narration script, inclusive; for tests and trial runs — the app doesn't need it). Response adds
  `audioMinutes?` (about how long the audiobook will be). `characters` are the billed characters (request texts,
  paragraphs joined by blank lines), so `costUsd = characters × price`. `ceilingUsd = ceil(cost × 1.1)`, at least $1.
  `overLimit` = the ceiling is more than what's left this month.
- **`POST /jobs/narration`** → `Job`. 409 `narration_running` (two at a time, paused ones count), 409
  `estimate_used`, 400 `estimate_expired` (older than 7 days), 404 for an unknown estimate.
- **`POST /jobs/:id/cancel`** → the `Job`. A queued or paused job is `cancelled` at once; a running one stays
  `running` until the current request finishes (then `cancelled`, partial audio deleted, money spent stays counted).
  Only narration jobs can be stopped (400 `not_cancellable`).
- **`POST /jobs/:id/approve-ceiling { ceilingUsd }`** → the `Job` (status `queued` again). 400 `ceiling_too_low`
  if not more than `spentUsd`; 409 `not_paused` if the job isn’t paused.
- **`Job`**: as planned, plus `suggestedCeilingUsd?` when paused at the ceiling (whole dollars, enough to finish
  with the usual 10% headroom). `GET /jobs` lists paused jobs among the active ones.
- **Fish Audio** (`fish-audio/s3-pro`, provider `fish`) is a third voice group: word timings like ElevenLabs
  (`sync: phrase`), $0.015 per 1K characters. OpenRouter publishes no voice list for Fish, so the server offers
  Fish's official English voices by reference id (Adrian, Ethan, Jordan, Laura, Sarah, Selene, Hannah).
- The worker runs **two narrations at once**; a per-job advisory lock keeps one job from running twice.
- **`Job.pauseReason`** is `ceiling`, `credits` (OpenRouter answered 402: out of credit) or `error` (the provider
  failed after some audio was paid for; `error` says why). Credit and error pauses keep the audio made so far
  instead of failing the job; `approve-ceiling` with the same `ceilingUsd` resumes it without paying twice.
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
- **Errors**: 402 `monthly_limit`; 400 `ai_disabled`, `no_key`, `invalid_key`, `not_epub`, `no_text`.
- Chunking: ElevenLabs requests are at most 4,000 characters (not 10,000): OpenRouter caps buffered responses with
  word timestamps at 10 MiB of audio. Microsoft: one paragraph per request (long paragraphs split at sentences).
