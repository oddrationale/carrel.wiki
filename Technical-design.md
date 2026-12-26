# Technical design

How Carrel is built today. What it does is in the [Product overview](Product-overview); what is planned is in the [GitHub issues](https://github.com/oddrationale/carrel/issues). This page describes only what exists: when you build something, describe it here. The first, much larger design is in this page's history, from before December 23, 2026.

## Summary

Carrel is a TypeScript monorepo: a Node server and a background worker on Postgres, a React web app, and an Expo Android app that share an API contract, an API client and an ebook reader. It ships as one container image plus Postgres, and is reached at a public domain behind sign-in.

Carrel itself never calls an AI provider. AI work is done by agents the owner connects, such as Claude, ChatGPT, Claude Code and Codex, through Carrel's MCP server. See [AI agent](AI-agent).

## Architecture

```mermaid
flowchart TB
  web["Web app<br/>React in the browser"]
  android["Android app<br/>Expo"]
  mcp["Agents<br/>Claude, ChatGPT, Claude Code, Codex"]
  proxy["Reverse proxy (e.g. Dokploy · Traefik)<br/>HTTPS on your domain"]
  subgraph image["Carrel image (one image, two roles)"]
    server["Server<br/>REST API, MCP, OAuth<br/>Serves the web app, the reader and files"]
    worker["Worker<br/>Scans, imports, backups, clean-up"]
  end
  pg[("Postgres<br/>Data, search, job queue")]
  files[("Library files<br/>Local volume")]
  s3[("S3-compatible storage<br/>Optional: book files, backups")]
  web --> proxy
  android --> proxy
  mcp --> proxy
  proxy --> server
  server --> pg
  worker --> pg
  server --> files
  worker --> files
  server -.-> s3
  worker -.-> s3
```

## Stack

| Layer | Choice |
|---|---|
| Language | TypeScript everywhere |
| Monorepo | pnpm workspaces and Vite+ (`vp`) |
| Server | Node.js, Hono with `@hono/zod-openapi` |
| Database | Postgres 17, with Drizzle for the schema and migrations and `postgres` for queries |
| Search | Postgres full-text search, plus `pg_trgm` and `unaccent` |
| Job queue | pg-boss, on the same Postgres |
| MCP | The official TypeScript SDK v2 |
| Sign-in | Built in: sessions, passwords, codes by email (Nodemailer, over SMTP), one-time codes, access tokens, and a small OAuth server for MCP clients |
| Web app | React 19, Vite, TanStack Router and Query, Tailwind CSS v4 |
| Android app | Expo SDK 58, Expo Router, NativeWind v5 (pinned to a release candidate), `expo-audio` |
| Ebook reader | foliate-js, vendored in `packages/reader/vendor` |
| Spaced repetition | FSRS through ts-fsrs |
| Media tools | ffmpeg and ffprobe, in the image |

Every dependency is free and open source; Carrel is MIT-licensed.

## Repository

```
apps/
  server/      Hono API, MCP server and worker in one package (src/api, src/mcp, src/services, src/worker, src/db)
  web/         React web app
  mobile/      Expo Android app
  admin/       owner CLI (`mise run admin`) and the emulator helper
packages/
  shared/      zod schemas and types for every request and response, and the API level
  client/      typed fetch client over packages/shared
  reader/      the EPUB reader, and the reader.html page the Android app shows in a WebView
  ui-tokens/   shared design tokens (a Tailwind theme and a JS object)
skills/        Agent Skills, served over MCP and as a zip
scripts/       dev helpers and the sample-library fetcher
```

See [Development](Development) for how to work in it.

## Server and worker

One codebase runs as two processes from the same image; the command picks the role (`server`, `worker`, or `all` for both in one process). They talk through Postgres and the library files, so either can restart without losing work.

- **Services.** Behaviour lives in plain functions in `apps/server/src/services`. The REST API (`src/api`) and the MCP tools (`src/mcp`) are both built on them. The tools are written by hand, sized for a model, and leave out sign-in and handing out access on purpose. A change that a person has to agree to is checked inside the transaction, once the books are locked and before anything changes: by the service itself ([What a person has to agree to](#what-a-person-has-to-agree-to)), or still by an optional `Check` that a tool passes to it ([AI agent → Asking first](AI-agent#asking-first)).
- **The server** answers requests, streams files with HTTP range requests and conditional requests, and serves the built web app and the reader page. It queues long work instead of doing it.
- **The worker** scans the source folders (when files change, and once a night for what that missed), imports what it finds, adds large uploads, makes backups, empties old trash, deletes unused uploads, and moves book files to a bucket when one is set up.
- **Jobs** are rows in `jobs`, which the apps show. pg-boss does the queueing, the schedules and the retries.
- **Live updates** go to the apps as server-sent events (`GET /events`), carried between the processes by Postgres `LISTEN`/`NOTIFY`.

Migrations run when the server starts; the worker waits for them. What versions before 0.4.0 left is put right only by [versions 0.4.0 to 0.25.0](Deploying#updating-from-a-version-before-040).

## Data

Postgres and the library files are all the state there is. The schema is in `apps/server/src/db/schema.ts`, the migrations in `apps/server/drizzle`.

| Area | Tables |
|---|---|
| Catalog | `books`, `authors`, `book_authors`, `editions`, `files`, `shelves`, `shelf_books`, `user_books` (which edition opens, per person) |
| Import | `sources`, `source_files`, `needs_look` |
| Text | `text_segments`: one row per paragraph of an ebook (EPUB or PDF), or line of a transcript |
| Made from books | `derived_items`, `derived_versions` |
| Reading | `progress`: one row per person and edition |
| Study | `decks`, `cards`, `card_states` (one row per person and card: their schedule), `card_reviews` |
| People and agents | `users`, `user_settings`, `sessions`, `sign_in_codes`, `access_tokens`, `token_activity`, `oauth_codes`, `oauth_tokens` |
| System | `settings`, `jobs`, `backups`, `removed_objects`, `removed_folders`, `removed_files` |

### Whose everything is

Every book has an owner (`books.owner_id`), and so do places, shelves (except [the shared library's](#shelves-of-the-shared-library)), personal settings, source folders and what needs a look (`user_id`). An edition came with its book unless `editions.added_by` says that someone else added it. `books.shared_at`, `shared_at` and `hidden_at` on editions, and the same two on summaries and notes (`derived_items`), are for [sharing](#sharing-a-book). Transcripts and read-along are seen by whoever sees every edition they were made from.

Decks and notes belong to whoever made them (`owner_id`), on any book they can see. Flashcards are always private. Summaries, chapter notes and study guides are private until their maker shares them, one by one. `decks.shared_at` isn't used and goes in a later clean-up. Each person has at most one deck per book, made with their first card (or when they open or import a book of their own).

How a card goes for someone is always theirs alone: its schedule and whether it is put aside (`card_states`), their reviews (`card_reviews.user_id`), and so also undo, statistics and new cards a day. A card without a row in `card_states` is new to that person. The schedule columns on `cards` are from before, no longer used, and stay until a later clean-up.

`users.role` says who runs the server (`owner`, exactly one: the first account; everyone else is a `member`). It decides who may manage people, source folders, backups and storage, and says nothing about whose books someone sees. See [People](#people).

A scan adds what it finds to the library of whoever the source folder belongs to, and compares it only with that person's own books. The owner chooses the person when adding the folder (`services/sources.ts`). Two people's folders can't be inside each other, in either direction: links and `..` are resolved first, and every scan checks again, because a link can change. The watcher skips links. The scanner checks the saved path and the real paths of the files before importing. It holds the source row through each import so removing the folder and adding it for another person cannot redirect an unfinished scan. The server operator must still control who can change the underlying directories. One person's folders may overlap.

### People

The owner invites, removes and helps people on the People page (`services/people.ts`, `services/invitations.ts`, `api/people-routes.ts`).

- **An invitation** is a row in `sign_in_codes` of the kind `invitation`: a one-time code and a link, `/invite#ABCD-EFGH-JKMN`, for 7 days. At most 20 are open at once. Opening the link uses nothing up, so previews in mail and chat apps do no harm. Accepting deletes the row in the transaction that makes the account, so it works once. The new account is always a `member`, and always new.
- **What it tells.** Whoever holds the code sees the server's name, and the name and address the owner typed. An invitation for an address that has an account answers the same until the person has shown, with a code from an email, that they read that address's mail.
- **The address** is the name someone signs in with. The one the owner typed can be used as it is; on a server with email, another one needs a 6-digit code sent to it. An address counts as confirmed only when a mailed invitation or such a code came back. With passwords turned off, it has to be.
- **When the invitation is mailed**, the owner doesn't get to see its code. If the mail server refuses it, the invitation is taken back.
- **Helping someone in** (`sign-in-link` for a person) makes a link that works for 24 hours. For 30 days the person is told on each device they use (`users.helped_at`, `sessions.help_seen_at`), at once where Carrel is open, and by email when their address is confirmed and delivery succeeds. Whoever makes the link could use it.
- **Removing** (`users.removed_at`) ends sessions, codes, tokens and connections and cancels waiting imports. An import already running can finish. Live streams are checked immediately. Source scans and the trash clock pause for that person. Bringing them back requires a fresh sign-in and new agent connections. A database constraint protects the owner and a trigger on session creation keeps removed people signed out even on the previous server.
- **After 30 days** (720 hours by the database clock), the daily worker in `services/leaving.ts` claims the person by setting `users.deleting_at` under the same row lock that protects restoration. Only one cleanup runs at a time. The claim commits before any deletion, so even a clock correction cannot restore a partially deleted account. Each step can be repeated. A shared book passes to the server owner. A shared edition on another person's book passes to that book's owner and is marked `editions.handed_down`; one they had hidden stays hidden until they show it. Summaries and notes shared on it pass to its owner too, cut down as [below](#sharing-a-book). (Nothing was handed on unmarked before 22 January 2027. On a server that updates to migration `0022` later, such a file counts as the book owner's own hidden one, which the People page counts before they are removed.) Files the leaving person had hidden on their own shared books are deleted in the same transaction that hands the book on, so the new owner never gets them; a handed-down file is not one of those, also when its book's owner leaves later. What they kept to themselves on other people's books goes too. Each deleted file is noted in `removed_files`, with the book's `book.json` to write again, until both are done; the daily worker tries again. Warnings on the way give an error code, never a name or a path. Whole folders of deleted books are tracked in `removed_folders`. `GET /people` tells whoever runs the server how many files only a person can open and how big they are, never which. See [recovery](Deploying#recovering-from-a-mistaken-deletion).
- **Limits for members** allow 20 GiB sent but waiting and 50 queued imports per person. Counting and queuing hold the same person lock. Imports take turns. Uploads and copies reserve space within a process and aim to leave 2 GiB free. Other processes, scans and backups can still use the disk. Libraries have no quota.

### Shelves of the shared library

A shelf with a `user_id` is that person's and private. One without is the shared library's, and `made_by` says who made it (empty again when they leave). The rules are in `services/access.ts` with the others.

- Everyone sees the shared shelves and can put shared books on them or take them off. Renaming and deleting is for whoever made it and whoever runs the server.
- What shows or counts on a shared shelf is always asked with "the book is shared", whatever `shelf_books` says. So a private book can't be seen or counted there.
- A book that stops being shared leaves the shared shelves in the same transaction, and isn't back when it is shared again. One in the trash is back when it is restored. Joining a book into another moves it on the shared shelves only when both are shared.
- Putting a book on a shelf holds the shelf's row, so it can't be deleted in between. Several books are put on together or not at all.
- A change to a shared shelf sends everyone the live event `library` with the reason `shelves_changed`. A change to a private shelf sends nothing.

### Sharing a book

The API can do this from level 7, and both apps have the screens ([#41](https://github.com/oddrationale/carrel/issues/41)). The code is in `services/sharing.ts`. Two ways lead to it, and a test fails when there is another: the routes of the apps, which take no access token, and the agent tools in `mcp/sharing-tools.ts`, which ask the person first. Moving editions between books can change who sees them too; the agent tools for that ask when it does ([AI agent → Asking first](AI-agent#asking-first)).

Every file added to a book that is shared already starts private, whoever adds it and however: an upload, a folder scan or an agent. The app can ask for it to be shared at once; a token can't, and shows it afterwards, which asks first. The book's owner can hide and show their own files too. A shared book always keeps a file that others can open. A transcript or read-along follows its editions. The owner can hide an edition someone shared: then only the two of them see it, and only the owner can undo that. Whoever added it is told so quietly (`Edition.hiddenByOwner`), and nobody else is. Nobody is told that someone has something private on a book, also not by "this book already has that file". Before sharing, a preview lists what others will see, and only what was on screen is shared.

**Summaries, chapter notes and study guides** (migration `0021`) are shared one by one (`derived_items.shared_at`), on a book that others see. They read the newest version only, without its history or cost. The book's owner can hide another's (`hidden_at`), and only the two of them see it then. When a shared one changes hands because its maker's account is deleted, it is first cut down to what others read: the newest version and what made it (`keepAsRead`). Earlier versions and their files are deleted. When others read one, a token needs a yes before changing it. `derived_items.access_version` counts changes to who reads it, as on books and editions.

| What happens | The book's owner | Someone who added things | Someone who only reads |
| --- | --- | --- | --- |
| The book stops being shared | Keeps the book, without what others added | Goes on with what they added in a private book of their own: the same title, authors, details and cover, their editions, notes, cards (and how those go), and the shelves it was on | Loses the book |
| It goes in the trash | Finds it there | Loses it for now; nothing moves | Loses it for now |
| It is restored | Has it back | Has everything back | Has it back |
| It is deleted for good | Loses it | As when it stops being shared | Loses it |
| It is joined into a private book | Has one book | As when it stops being shared | Loses it |
| It is joined into a shared book | Has one book | Their things are on that book, and still theirs | Reads that book |
| An edition is taken out or removed | Whoever added it can do this, and the owner with what came with the book | The same | Loses that edition |

Places and bookmarks are kept, unseen, while someone can't open the edition they are in, and are there again when they can. They go when the edition is deleted. A place in an edition someone added moves along with it. Notes and cards about an edition that went elsewhere stay, without the link to it. Sharing the book again doesn't bring back what others took along.

**Bookmarks** (since 0.28.0, migration `0025`) use the `marks` table with a per-person key
`(user_id, id)`. Each row belongs to one edition and goes when that edition or the account is deleted.
The `bookmark` kind records a locator, fraction, label, optional name and timestamps. A rename keeps the original
place. The original client change time identifies a repeat even when the saved time was capped at server time.
Deletion scrubs the place and name and leaves a marker to reject late renames. Deleting an unknown ID writes
nothing. A person can delete their own bookmark while the edition is hidden. Only they, and agents acting
for them, can read it when the edition is visible.

When someone stops sharing, the answer doesn't say whether others kept anything, since that would tell what they have in private.

A queued or running upload to a book that stops being shared goes on in its adder's own book.

All rules are in `services/access.ts`, table by table.

Highlights, flashcards, review history, and reading and listening places always stay private.

### Editions, provenance and derived content

Built in the library-model stage ([#56](https://github.com/oddrationale/carrel/issues/56)); the endpoints are on [API changes](API-changes).

- **Provenance.** Editions, files (chapter audio) and derived versions carry one JSON structure: `madeBy` (`import`, `owner` or `librarian`; the last is what Carrel's own narration and the librarian recorded before they were removed, shown as "Made by Carrel"), and optionally `agent` (such as "Claude Code"), `service`, `provider`, `model`, `voice`, `voiceName`, `costUsd` and `note`. Something is AI-made when `model` or `agent` is set. Editions also record `source_edition_id` (the ebook a narration was read from).
- **Several editions of a kind.** A book can hold several EPUBs and several audiobooks (a bought recording and AI narrations). `user_books` holds each person's pick; without one, Read and Listen open the edition with the most recent place, else the first EPUB, else a recorded audiobook, else the newest AI narration. Only openable editions count. `editions.extent` says whether an edition is the `full` book, an `excerpt` (one chapter read aloud), an `adaptation` (a plain-English or Cliff Notes version) or a `companion` (a workbook or guide that goes with it). Places in the last three don't line up with the book, so they don't count towards the furthest place, the book's progress or the "you listened further" jump, and they open by default only when there is nothing else of that kind; an edition made from an adaptation is one too. Removing an edition deletes its library files, everyone's places in it, its transcript and read-along, and the remover's own notes about it (other people's notes stay, without naming it), marks its source file `removed` so a scan doesn't import it again, and is refused for the last edition that came with the book or while a job runs. Books can be joined (`services/move-editions.ts`): the editions move with their files, places, cards and notes (everyone's cards into their own deck), and `editions.was_book` keeps what each was (title, authors, details, cover), so it can be made a book of its own again.
- **Chapter audio.** An audiobook added with `chapterAudio` keeps one file per chapter, so an agent (or the owner) can redo a single chapter. Replaced files get `replaced_at` and stay on disk until removed; the edition's `version` goes up. Read-along spans and transcript lines move to the new timeline as new versions. Those inside replaced chapters are dropped. Since 0.28.0, listening bookmarks move in the same transaction as listening places when chapters are inserted or replaced. A place or bookmark inside the replaced audio goes to the start of its replacement. Bookmarks keep their names and rename times, and only their own readers receive the bookmark change event.
- **Derived content.** `derived_items` (book, kind, title, scope, source editions, `reaches`) and `derived_versions` (version number, provenance, format, inline body or a file under `<book>/derived/<item>-v<n>.<ext>`). Every regeneration is a new version; old ones are kept until removed. Kinds are open-ended (`summary`, `chapter_notes`, `study_guide`, …); two have fixed shapes: `read_along` (sources: the audiobook and the ebook; body `{ granularity, coverage, spans }`; this replaced the `alignments` tables) and `transcript` (scope: the audiobook; body `{ language?, segments }`). The newest transcript is indexed into `text_segments` with `start_ms`, so search can return audio hits (`?transcripts=true`). `reaches` (0–1) lets clients hide an item past the reader's furthest place.
- **Uploads.** Files come in through `POST /uploads` (the raw body is streamed to `LIBRARY_DIR/.carrel-uploads` with its SHA-256), then a JSON call refers to the upload id. The trash-cleanup job deletes uploads that nothing was added to for a day.
- **Uploads in pieces** (`services/uploads.ts`, `apps/web/src/lib/send-file.ts`, [endpoints](API-changes#added-at-level-8)). Node stops reading a request after 5 minutes, and Traefik after 60 seconds. Those limits protect the server from slow senders, so they stay, and the web app sends a file as many short requests instead.
  - *The size of `<id>.partial` on disk is the only record of how far a file got.* So whatever arrived of a request that was cut off counts, and a restart changes nothing. Pieces are written at their place, one request at a time for each upload. A newer request stops an older one, because after a lost connection the server can go on waiting for the old one for minutes.
  - The SHA-256 of the whole file is counted along as pieces arrive; after a restart, finishing reads the file for it. Then the file gets its name. Until then it can't be used.
  - Whoever goes on with an upload first marks it as used now, and the daily clean-up in the worker looks at its age once more before deleting. Both do so under a short Postgres lock for that upload, so nothing is taken in for a file that is being deleted.
  - The web app aims at pieces of ten seconds (256 KB to 64 MB, starting at 1 MB), from how fast the last ones went. A file up to 8 MB that fits in a piece goes in one request. After a failure it asks how far the server got and goes on, with pauses of up to a minute, for about 7 minutes without any progress; while the device says it's offline that time doesn't count. Coming back to the page, or online, tries at once.
  - Choosing the same file again after a reload goes on too: the server finds it by the person, name, size and a key from the file's date, first and last bytes.
  - On iPhones and iPads nothing is sent while the screen is locked or another app is open: iOS pauses web apps, and has no way for them to send in the background. It goes on when Carrel is opened again. If iOS has closed it meanwhile, the list is gone and the files have to be chosen again.

### Positions

A position is a `Locator`: `{ editionId, href?, cfi?, fraction?, audioMs?, para? }`. Each edition keeps its own, so a book has a reading place and a listening place. Read opens the ebook at its place and never converts from the audio; when the other place is further along, the app offers a jump and never makes it on its own.

With read-along data, a place in the text converts to a time in the audio and back through its spans. Without it, conversion is by share of the text: the server finds the file and the paragraph. It never opens the ebook at a `fraction` it worked out itself, because the reader counts that by the size of the files.

### Review scheduling

The scheduler is FSRS with a target of 90%. Again brings a card back in 10 minutes. Every person has their own schedule for a card. New cards have a daily limit (10, 20 or 30); reviews have none, because a cap only builds a backlog.

#### Answers and Undo

- **Every answer has an id** (`card_reviews.answer_id`), made on the device. Sent twice, or by two requests at once, it counts once. An id only means something for its own person.
- **Two real answers to one card both count,** in the order they were given (`reviewed_at`, then the order of arrival). Apps send the time by the server's clock, so a device's own wrong clock doesn't matter much. The server never takes it for later than now or earlier than the card, and it's fixed on arrival.
- **Each answer keeps the schedule from just before it** (`prev`). When one arrives late, or an older one is taken back, the later answers to that card are worked out again from there. Earlier answers and other cards aren't touched.
- **Undo names the answer** and adds a row that voids it. If it arrives before its answer, a row with that id is kept, and the answer doesn't count when it comes.
- **Taking back a late answer puts back exactly what it replaced,** which it noted on arrival (`replaced`). Answers given since go on from there. If something before or between the later answers changed meanwhile, or if the answer wasn't late, the later ones are worked out again with today's scheduler. For reviews from an older version that can give another due date.
- **An answer sent without an id** (a script) gets one from the server and `named` is false. Only going back to an older version still needs that column.
- **On the device** (`packages/client/src/answers.ts`, for both apps) loading a card, answering and undoing wait for each other. The one answer that may not have arrived is kept on the device, for the person who gave it, and is made sure of before the next card is shown. Undo goes only by ids the server confirmed. The round itself (the card on screen, the count, what is said at the end) is `createReview` in `review.ts`, also for both apps. An answer counts for one hour of study at most.
- **Undo for a deleted card** puts back the same rows: the card, its schedule and its reviews (`restoreCard` in `services/study.ts`, [level 32](API-changes#added-at-level-32)). The deck page of the Android app doesn't need it: it deletes a card only when the message with Undo has gone.

#### Study days

**Study days** turn at midnight in the person's own time zone (`services/study-day.ts`): new cards a day, today's reviews, study days and the days ahead, also in what agents are told. When a card is due doesn't depend on it.

- The zone is a setting of the person's (`timeZone` in `user_settings`), an IANA name. The first device they use sets it. Until then it is the server's (`TZ`).
- When it changes, the day they are in goes on until the next midnight in the new zone, so new cards are neither lost nor given twice. For that the setting also keeps when it was changed and when that day had started.
- Study days of the past are shown by the zone of now: a review late in the evening can move to the next day after a change.
- A day starts at its first moment there: at 01:00 where the clock skips midnight, and at the first of two midnights. Days of 23 and 25 hours count as one day.
- All of it is worked out in Node (`packages/shared/src/time-zone.ts`) and given to Postgres as moments, so the two never need the same list of zones.
- An older version of Carrel ignores the setting and goes by `TZ` again. There is no migration to take back.

### Search

Full-text search runs over `text_segments` (English stemming), and titles and authors match with trigrams, so small typing mistakes are fine. A hit carries its place, so it opens at the paragraph, at the page of a PDF, or at the time in the audio.

## File storage

Books are copied to `LIBRARY_DIR/<Author>/<Title> [<bookId>]/`, with a `book.json` that describes them (`apps/server/src/services/library.ts`), so the folders still make sense without Carrel. Files in the source folders are never changed.

With an S3-compatible bucket set up ([#51](https://github.com/oddrationale/carrel/issues/51), `apps/server/src/services/storage.ts`), the bucket is a second home for files that have already been added, not an alternative the importer writes to:

- Everything new lands on the disk volume, so importing, probing and chapter audio work the same way with or without a bucket.
- With `LIBRARY_S3_*` set, the worker looks every minute for files on disk that are more than two minutes old and whose book has no active job. It uploads each, reads it back to compare its SHA-256, sets `files.object_key`, then deletes the local file. `object_key` null means the file is on disk at `rel_path`.
- The key is `<prefix><Author>/<Title> - <book id>/<file id> <name>` in plain ASCII. It is readable without Carrel, and set once: renaming or merging a book doesn't copy objects around.
- `GET /files/:id` passes the bytes through the server, ranges included. Signed URLs would save the server's bandwidth, but need the web reader to fetch across origins and every app to follow the redirect; they can be added later without changing what is stored.
- A database trigger queues the object of every deleted `files` row in `removed_objects`, whichever way the row went (book, edition, replaced chapter audio, cascade); the worker deletes them.
- Covers, `book.json`, summary files, uploads, work files and backups stay on disk: they are small or short-lived.

**Moving files between books** (`services/file-moves.ts`). Joining, splitting, removing, and everything in [Sharing a book](#sharing-a-book) works the same way, so that no file is lost wherever it stops:

1. In one transaction, with the books locked (`lockBooks`), each file gets its new place next to the old one: a second name (hard link), or a copy where the disk has no such thing. Then the rows change.
2. Only when that is saved do the old places go. If it fails before, the new places go instead. If the server stops in between, both are there: every row still points at a file, and all that is left behind is an extra name for one.

Deleting is the other side of step 2: when a delete fails, moving leaves the file behind. For the files deleted with a removed account that isn't good enough, so `services/removed-files.ts` notes them in `removed_files` (migration `0022`) until they are gone. The sweep holds each book while it clears them, so renaming its folder waits. Removing a file by hand doesn't do this yet ([#262](https://github.com/oddrationale/carrel/issues/262)). Two names that differ only in case count as one file only when the disk says they are.

If a book's whole folder is missing, nothing moves, because then it is the disk that is missing. Files in the bucket keep their key, so only rows change; an object is deleted only after its row is. Adding something to a book holds the book meanwhile (`holdBook`), so it can't move or be deleted at that moment. An upload stays where it is until what it became is saved. A copy takes its name before it is written, so two files that get one name at the same moment end up side by side.

The worker that takes files to the bucket holds the book while it marks a file as there and clears it from the disk, and reads the file's place again under that hold. On the way back to disk (`storage-to-disk`), the book, its folder and the name are looked at again once the book is locked; a file whose book changed meanwhile stays in the bucket until the next run.

## Import

1. Hash the file, and skip it if it is already in the library.
2. Read its details: Calibre's `metadata.opf`, the EPUB package, audio tags, folder names (including `[ASIN]`).
3. Probe audio with ffprobe for duration and chapters; join a folder of MP3s into one list of tracks.
4. Extract an EPUB's text into `text_segments`. A PDF gets its details and page count here, and its text a little later ([below](#the-text-of-pdfs)).
5. Copy the files into the library and write `book.json`.
6. Link: the same title and first author joins an ebook and an audiobook into one book. Anything uncertain is imported unlinked and listed under Needs attention.

Titles match without their subtitles, so the subtitles are compared too: when both books have one and they differ (volumes, regional editions), they stay separate books. Carrel asks only when the new file could be the book's other format (an ebook for an audiobook, or the reverse), and never when the titles differ only in a number.

People in audiobook tags come as one text ("A B, C D - translator"). It is split at commas, semicolons, slashes, "&" and "and"; "Last, First" is turned round only when it can be one person's name; roles are read, and translators, editors and foreword writers are left out unless there is nobody else. In Audible files the narrator is the composer tag.

Parsing runs in a child process with limits, so a broken or hostile file can't take the worker down.

### The text of PDFs

The worker reads PDFs in the background, one at a time and the newest first (`worker/pdf-reading.ts`): those that were just added, and those that were in the library before Carrel could read them. PDF.js does it in the same child process (`worker/pdf-text.ts`), without drawing anything, running scripts of the file or fetching anything.

- **A page is a document.** `spine_index` is the page from 0, `spine_href` is `#page=12`, and `para` counts from the top of the page. So a passage, a citation or a flashcard's source opens at the page.
- **Paragraphs** are put together from the lines on the page. Words split at the end of a line are joined. Running headers and page numbers go when the same line is at the edge of three pages or more; the first one stays. A paragraph that goes on over the page stays in two.
- **Chapters** come from the PDF's contents list: the highest level, and a level deeper while its entries are longer than 30 pages on average. Without a usable list there are groups of 20 pages, "Pages 1–20", and agents are told that these aren't chapters.
- **How far someone has got** goes by pages, as in the reader, and not by the amount of text.
- **What is left to do is in the database**: a PDF is done when it has text, or a note of why it has none (the setting `pdfsWithoutText`). The reasons are no text (a scan), a password, too big (over 250 MB, more than a minute to read, or past the other limits of the child process) and damaged. Those aren't read again. To have one read again, take its edition out of that setting. When the bucket or the file can't be reached there is no note, and it is tried again after an hour.
- **A scan with a few words on it is a scan.** At least a fifth of the pages need 100 letters or more. Making text from pictures is [#38](https://github.com/oddrationale/carrel/issues/38).

Narration and read-along still need an EPUB, so a PDF's work file has no paragraphs.

## API

- Under `/api/v1`, JSON, described by an OpenAPI document made from the zod schemas and published at `/api/openapi.json`.
- Each operation has an id, summary, effect, retry information and access rules. The security schemes and access metadata come from the declarations in `apps/server/src/api/needs.ts` used by the server’s access check. See [Reading the OpenAPI document](API-changes#reading-the-openapi-document).
- `packages/client` is a typed client over the same schemas, used by the web app, the Android app and the admin CLI.
- The endpoints are in the [First build plan](First-build-plan#api-contract) and [API changes](API-changes).

### Versions

The server, the web app and the Android app are updated at different times, so they compare **API levels** (`packages/shared/src/version.ts`).

- `API_LEVEL` is one whole number, raised with every change to API requests or responses. `MIN_APP_API_LEVEL` is the lowest app level the server still accepts, and `MIN_SERVER_API_LEVEL` the lowest server level the apps still work with. Both are 28 now (0.17.0).
- The Android app sends its level in the header `Carrel-Api-Level` on every API request, and the server sends its own on every answer and in `GET /status`.
- That header also tells an answer of Carrel's from one of something in between, such as a proxy while the server restarts or a Wi-Fi's sign-in page. `packages/client` takes an answer without it as no answer. The requests that don't go through it (the pieces of an upload, and both players' check of a file after a dropped stream) go by the same rule, so a place stays waiting until Carrel itself has answered. So nothing under `/api/v1` may answer without it.
- Both apps ask again for what a change concerns (`invalidateQueries`). While something is loaded for the first time, TanStack Query waits for the answer on its way instead, which can be from before the change. So `askOvertakenAgain` in `packages/client` asks for it once more when that answer comes.
- An app below the lowest level gets 426 `app_too_old`, and shows one full screen, "Please update Carrel". It looks for an over-the-air update first; when there is none, it says to install the new version.
- Nothing that waits on the phone is given up for a 426: unsent places and answers to cards are sent once the app is updated.
- A request without a level is never refused: scripts and agents send none, nor do the web's own links and pictures. Apps from before 0.4.0 don't either, so they aren't told to update, but their books and covers don't load any more.
- **A server below the lowest level** gets "Update your Carrel server." from the app, when connecting, at the foot of the library and in Settings. It counts as no connection: what is on the phone goes on working, nothing that waits is given up, and nobody is signed out. The app asks again every 30 seconds.
- An app newer than its server works as usual from that level on. Only when it needs an endpoint the server doesn't have does it say "Update your Carrel server to use this."
- The web app comes from the server, so only a tab left open can be old. When an answer carries a newer level than the page was built with, a bar asks to reload.
- The reader page also comes from the server, and talks to the Android app with messages that carry a version of their own (`v`). See the README in `packages/reader`.

To remove or rename something: publish an app that doesn't need it, wait until it is installed, then raise `MIN_APP_API_LEVEL` to that app's level. Look first at [what each APK can still get over the air](Development#changing-the-api).

### MCP server

At `/mcp`, over Streamable HTTP, for clients on the 2025 protocol versions and on 2026-07-28. It makes no AI calls: agents pay for their own model and services. What it offers is on [AI agent → MCP server](AI-agent#mcp-server).

- Passage tools return text with a citation and a link that opens the app at that spot: passages and chapters, never a whole book in one call.
- Files move through short-lived download and upload links, not through tool calls.
- Long server work runs as MCP tasks backed by Carrel jobs.
- Each token is limited to 600 calls a minute, and every change made with one is logged for 90 days (`token_activity`).

### What a person has to agree to

An agent does some things only once its person agreed. The service that makes the change enforces that (`services/effects.ts`), so it is the same for the REST API and the MCP tools. So far that is removing an edition or older audio, the trash, and sharing; the rest follows in steps ([#211](https://github.com/oddrationale/carrel/issues/211)).

1. Inside the transaction, with everything it names held, the service works out the facts: what is changed, who sees it, what is lost, and how to undo it. They have only what this person can see.
2. From the facts, what was asked for and who asks, it makes a **mark**. Nothing is stored for it.
3. Someone in the app goes on: the app asked them. A token goes on only with the mark of exactly these facts. Otherwise nothing changes, and the answer is the facts and the mark, for the agent to tell the person.
4. A preview (`services/preview.ts`) runs the same code and always stops at this point.
5. The line for Recent changes is saved in the same transaction. When it can't be written, nothing is changed. Of several books that were agreed to in one go, each adds itself to the same line in its own transaction, so the line is right wherever it stops.

**How long a yes counts.** For one change, and for a limited time:

- Books and editions have a counter, `access_version`. A database trigger raises it whenever the owner, who sees it or the trash changes, and for an edition also when it goes to another book. It is part of what a mark is made from, so once a change was made and taken back, by anyone, the question has another mark. Being a trigger, it can't be left out by any part of the code. Summaries and notes have the same counter (`derived_items.access_version`), raised when their book, maker or audience changes. What someone has only for themselves in another person's book doesn't touch what that person's marks are made from.
- A mark also has the half day in it in which it was made, and counts in that one and the next: at least 12 hours, at most 24. The yes to chapter audio is the exception. It covers the chapters added later, and a narration can take longer than a day. It counts until who sees the book or the audiobook changes.
- Sending the same request again right after it was done changes nothing and is no failure.

A mark can't prove that the person said yes, only that whoever asks was told what the change does now. Carrel itself (the worker) can't make such a change at all: every service is told who acts, the app, a token or Carrel.

**Locks** are taken in one order, so that two changes never wait for each other: books by id, then the person and the token that asks, what needs a look, shelves, and what is in the books. The order is written down at `lockBooks` in `services/library.ts`.

**Notes when an edition becomes a book of its own.** A note keeps the ids of the editions it was made from, also of one in another book. Only those in the note's own book are answered, and removing an edition changes only what is in its book. So a note names everything again once the books are joined.

## Sign-in

| Who | Method |
|---|---|
| A person in the web app | Password, or a code by email when the server can send any; a session in a secure cookie |
| A person in the Android app | The same; a session token, kept in the phone's secure storage |
| Someone new | An invitation from the owner: a link or code (see [People](#people)) |
| One's own other device | A code made on a device that is signed in |
| Owner who can't sign in | A one-time link or code made on the server (`sign-in-link`) |
| Someone else who can't sign in | A one-time link or code from the owner |
| Claude, ChatGPT, Claude Code and Codex | OAuth 2.1; the person approves each connection to their own library and chooses Read only or Full access |
| Scripts, and agents that can't sign in | Access tokens, Read only or Full access, made in Settings → Connections |

Passwords are hashed with scrypt; tokens and codes are random and stored as SHA-256 hashes. Every request, job and agent tool says for whom it runs (`services/context.ts`), and `services/access.ts` decides what that person may see and change. Each route and tool declares who may use it. An agent someone connects can do what that person can and nothing else, and never hands out access: it can't invite people, connect other agents or change how someone signs in ([AI agent → Access levels](AI-agent#access-levels)).

### Sessions, devices and one-time codes

`services/sign-in.ts` and `api/auth.ts`. Built on what was there rather than with Better Auth, which needs an email address for everyone, can't take over sessions stored as hashes (so it would sign everyone out), and would have needed the Android app's sign-in and the OAuth layer rebuilt.

- **A session is a device.** It ends 90 days after its last use; using it renews it. The web app's cookie is renewed when the app opens. Settings → Account → Devices and password lists them and signs out one or all others.
- **A new password** signs out every other device and voids codes that weren't used yet. Agents stay connected; they have their own list under Connections.
- **One-time codes** (`sign_in_codes`): 12 letters and digits without look-alikes (60 random bits), written `ABCD-EFGH-JKMN`. The link is `/code#ABCD-EFGH-JKMN`: what comes after `#` is never sent to a server, and the page uses the code only when its button is pressed, so a mail or chat app that previews the link doesn't use it up. The row is deleted in the transaction that makes the session, so it works once. This kind, `recovery`, lasts 15 minutes and a newer one replaces it. [Emails](#signing-in-by-email) bring two more kinds, and [invitations](#people) another. A code for another device of one's own (`device`) lasts 15 minutes, ends with the session it was made in, can't change the password, and signs in with no more trust than that session had: it doesn't count as a fresh sign-in.
- **A new server** asks for a setup code that it prints when it starts without an account. It's kept in memory, so a restart prints another.
- **No sign-in in addresses.** The Android app sends its session as a header. What can't send one gets a signed link (`?k=`) to one file: the reader's web view and the lock screen's cover for an hour, an audiobook's tracks for 12 hours (expo-audio's playlist sends no headers on Android; the player gets new links when they run out). A link ends with the session it was made with. The reader page takes the key off the address and sends it as the header `X-Carrel-Link`, so the book stays in the browser's cache.
- **What is still open ends too** (`services/open-streams.ts`). Live updates, downloads, uploads and agents' streams are listed in memory with the session or connection that started them. Every 5 seconds one query looks which of those are gone, whatever ended them, and cuts the rest off.
- **Limits.** Sign-ins: 5 a minute from an address (the owner’s returning browser has its own limit), and 10 failed ones in 15 minutes for an account. A browser that has signed in before, and an address that a signed-in device has used in the last 7 days, are counted by themselves, so a stranger's guesses don't lock the owner out at home. Wrong setup and one-time codes: 10 a minute from an address. The current password, when changing it: 10 wrong ones in 15 minutes for a session. Addresses come from `TRUSTED_PROXIES`. The counts are in memory. Answers are the same whether or not an account or code exists.

### Signing in by email

`services/mail.ts`, `services/mail-texts.ts`, `services/email-codes.ts` and `api/email-routes.ts`. Optional: it needs `SMTP_*` and `MAIL_FROM` ([Deploying → Email](Deploying#email-optional)). Without them nothing about email shows. With wrong ones the server starts all the same, and the owner sees what's wrong in Settings and in the log.

- **An email has two secrets for one use.** The link has a long code, like those of `sign-in-link`, and works anywhere: `/code#…`, with a button to press. The 6-digit code could be guessed, so it only works together with `request`, a 256-bit secret that the asking screen was given. It lasts 15 minutes and five tries, counted before the code is compared. Using either uses up both.
- **Nothing shows who has an account.** Every address gets an answer and a row in `sign_in_codes`. Only a confirmed address of an account gets the email, a random moment after the answer.
- **Confirmed** means that a code sent to the address came back (`users.email_confirmed_at`), as a test email or when changing the address. The one typed at setup starts unconfirmed.
- **Asking again** never ends a code already sent. On the same screen the older and the newer code both work.
- **Changing the address** needs a sign-in from the last hour, so a borrowed device isn't enough, and a code from the new address. Then the old address is told, codes sent before stop working, and signing in by email counts as untried.
- **Addresses** are kept in lower case and plain ASCII, so no look-alike letter counts as another. The server's own address in links comes from `PUBLIC_URL`, never from a request.
- **Sending.** The connection is always encrypted and the certificate checked, except to a mail server on the same machine (for development). Every step has a time limit. The log gets the kind of error, never the address, the code or what the mail server answered.
- **Limits**, in memory. One place may ask for 10 emails in 15 minutes and 40 a day. The owner's returning browser is counted separately. To one address: 3 in 15 minutes and 6 a day when strangers ask; 5 and 10 from a browser that has signed in before or a place where Carrel is in use, each counted apart. The whole server: 90 in 24 hours, of which strangers can use up 50. Five are reserved for the owner's returning browser. Wrong 6-digit codes are counted only on the code they were tried for, five each, so nobody's wrong codes stop someone else's code. How many codes can be guessed at is how many emails an address can be sent: for strangers 30 guesses a day, each one in a million. A link goes on working when its code has used up its tries.
- **Passwords off** is one setting for the whole server (`settings`, key `passwords`), which the owner can choose after signing in by email with a confirmed address. It counts only while the server has valid email settings. If those are removed or broken, passwords work again and the log and Settings say so. If only the mail server is down, passwords stay off, because an outage could be someone's doing; signed-in devices stay signed in, one of them can turn passwords on again, and so can `passwords-on` on the server. `sign-in-link` always works. Before turning them off, the owner is told by name who has no confirmed address and couldn't sign in any more; the server refuses when the list isn't complete. Such a person stays signed in where they are, and the owner can help them with a link.

### OAuth for MCP clients

Built in December 2026 as a small layer over access tokens (`services/oauth.ts`, `services/oauth-clients.ts`, `api/oauth-routes.ts`), not with Better Auth, which would have replaced the user and session tables. The OAuth code is only handed a user id, so how people sign in can change without touching it.

- **Discovery.** A 401 from `/mcp` points to `/.well-known/oauth-protected-resource/mcp`, which points to `/.well-known/oauth-authorization-server`. Only offered on an `https` address (or localhost).
- **Which apps.** Client ID Metadata Documents only: an app is the https address of a document its maker publishes. Carrel reads those from `claude.ai` and `chatgpt.com` and nowhere else, so there is no registration endpoint and no way to make the server fetch another address. If the maker's site turns the server away, a built-in copy of the known documents is used. Supporting another agent means adding its host.
- **Approval.** `/oauth/authorize` passes the request to the web app's `/connect` page as one opaque value (the web router would otherwise re-read `state`). The server checks everything again when the owner answers. Return addresses must match the app's document exactly, except the port for a program on the user's own computer. PKCE with S256 is required, and answers carry `iss` (RFC 9207).
- **Tokens.** A code works once, for five minutes. Access tokens last an hour and work on `/mcp` only, not the REST API. Refresh tokens change with every use and expire after 90 days without one. Using a code twice, or an old refresh token more than 30 seconds after it was replaced, ends the connection. Everything is stored as hashes (`oauth_codes`, `oauth_tokens`).
- **A connection is an `access_tokens` row** with a `client_id`, so listing, revoking, file links, rate limits and recent changes work as they do for tokens.
- **For each person.** A token says whose connection it is, and what it may do is read from the database on every request. The approval page shows the signed-in account and can switch it. Scopes stay `read` and `write`.

### Hardening for a public endpoint

- Limits on sign-in by address and by account, on the emails anyone can make the server send, and on MCP calls by token.
- No public pages besides sign-in, the pages for one-time codes and invitations, and the setup of a new server; the OAuth approval page needs a signed-in person.
- Scripts only run from the server's own files (a Content-Security-Policy on every answer). Books are other people's HTML shown in frames on the same origin, so without it a script inside an EPUB could act as the owner. Interactive EPUBs that need their own scripts don't run them.
- Changes signed with the session cookie are refused when they come from another website, and so are signing in and setting up.

## Clients

`packages/ui-tokens` holds the colours, type and spacing both apps use. Type scale: display 32/40, title 22/28 semibold, heading 18/24 semibold, body 16/24, caption 14/20, label 12/16 medium (labels only) and times 13/18 tabular; the reader uses Literata 18/28. Progress bars are 4 px with no minimum fill.

| Token | Light | Dark | Use |
|---|---|---|---|
| track | `#bdbdb6` | `#4a4a51` | Passive progress bars |
| track-strong | `#8e8e87` | `#6a6a72` | Seek slider only |
| progress | `#164838` | `#81e0c5` | Filled part of bars and sliders |
| tonal | `#e3f1ec` | `#16302a` | Tonal cards, such as the Study summary |
| spoken | `#cdebe0` | `#1f4a3e` | Read-along tint on the spoken phrase |

**Web app.** A single-page app built to static files that the server serves. Audio uses the browser's media element and Media Session API. It has no offline mode.

If a stream errors or stalls, the player holds the current or requested seek position and checks the file again with increasing pauses for up to five minutes. An online or visibility event can prompt an immediate check. It checks the signed-in file and the server's newer listening places before restarting. Listening places wait in the browser like reading places: each is kept with its person and the time of the move by the server's clock, and goes out when the server answers, also after the tab was closed or the session ended. If someone listened on another device since the connection was lost, that place counts; both apps share this rule (`createPlaceSender` in `packages/client`). The web forgets when the connection was lost if the tab is closed; then the later place counts. A hidden page can send its place with a keepalive request. iOS can suspend a silent page behind the lock screen, so the checks depend on when Safari runs the page. A refused automatic start leaves Play available for a tap.

**Android app.** Its screens are native; the reader is `packages/reader` in `react-native-webview`, talking to the app over messages. `expo-audio` plays in the background with lock-screen controls. JavaScript, styles and images update over the air (EAS Update) while the native fingerprint stays the same; see [Deploying](Deploying#android-app-releases).

**Books on the phone.** EPUBs, PDFs and audiobooks can be downloaded ([#20](https://github.com/oddrationale/carrel/issues/20)). The library's lists and bookmarks work without a connection too. Everything else in the app needs the server until the rest of [offline sync](Offline-sync) ([#21](https://github.com/oddrationale/carrel/issues/21)) is built. The code is in `apps/mobile/src/offline`.

- *Where.* The app's private documents folder, under `carrel/`. `books/<person>/<book>/` has the files, the cover and an index, `book.<n>.json`, with the book's details as the server last gave them. `places/<person>/places.<n>.json` holds that person's reading places. `own/<person>.db` holds their bookmarks. Signed links are never stored.
- *Small files are never overwritten.* A new version of the index or the places gets the next number and carries its own checksum. It is read back, and only then does the older one go. So one whole version is there at any moment, also if the app is killed or the phone is full. One that can't be read is left alone and looked at again later. (Expo's overwrite on Android deletes the old file before it renames, so it isn't used for these.) Each folder has a marker file, `.here`: Android answers a listing that failed as if the folder was empty, and a listing without the marker isn't believed.
- *What may remove or replace something.* Nothing goes because of an error, a doubt or a full phone. It goes when the person says so, or when Carrel itself says that this very thing isn't there for them any more. A book file is only deleted when the index names it as one to remove. If the index is lost, the whole files in the folder are taken in again and compared with the server at the next connection. A copy that differs is replaced only once the new one is complete and checked.
- *Complete or not.* A file is fetched as `.part`. It goes on with a Range request that names the ETag (`If-Range`), and starts anew when the file on the server has changed. Only when its size is right, and its SHA-256 where the ETag has one, does it get its real name. A new version is fetched next to the old one, which stays readable until then. It replaces the old one only if the answer is Carrel's (`Carrel-Api-Level`), its size is what the book's details say, and it starts like an EPUB or a PDF. No byte for 20 seconds counts as a lost connection.
- *Downloads with Carrel closed* (from the app of 0.19 on, [#286](https://github.com/oddrationale/carrel/issues/286)). On Android 14 and later a module of our own, `apps/mobile/modules/carrel-downloads`, runs one of Android's user-initiated data transfer jobs. `offline/downloads.ts` still decides what is on the phone: it asks the server about each missing file and hands them to the job (`offline/carrier.ts`), and doesn't fetch those itself, so a `.part` file has one writer. The job has one list, for one person and one server, which is on disk before anything is fetched. Whatever it writes first asks that list whether it may, so nothing is written once a book was removed or someone signed out. It fetches with the same rules as above and always checks the SHA-256. What it has to tell (cancelled in the notification, full, gone, sign-in ended) is kept until the app has written it down. A cancel stays through the end of a sign-in: it is an empty file named after the person and the edition, which even a full phone takes. It is written before the list and goes after it, so the phone can go off at any point. It waits and tries again when the connection or the server is away, also after the phone was restarted. If Android stops it, it comes back about 5 minutes later, or when Carrel is opened. "Only on Wi-Fi" is a condition of the job itself, and the job also looks at its own network, because Android's condition is met by a VPN over Wi-Fi and mobile data. Older Androids, apps without the module and files the app began itself are fetched by the app as before.
- *Native parts that wait for their features* (same app): `expo-document-picker` and our module `carrel-sharing` ([#116](https://github.com/oddrationale/carrel/issues/116)), `expo-sharing` ([#26](https://github.com/oddrationale/carrel/issues/26)), and in `carrel-downloads` the network information and `stay`/`leave`, which keep the app going while it sends a file. Android offers Carrel for files only after the app has called `offer`.
- *The sign-in for that job* is kept apart from the app's own, in a folder that isn't backed up, sealed with AES-GCM and a key from the phone's keystore. It is there only while something is to be fetched, is sent only to the server it is for, and goes when the list is empty, at sign-out, and when Carrel answers that it isn't taken any more. If the key is lost, the job waits until Carrel is opened.
- *One store for each sign-in.* `openPhone` gives the app one object for the person who signed in, with their downloads and places. It is closed when they leave or someone else signs in, and a closed one can't write, move or remove anything. So an answer that comes late never lands with the next person. Code that waits for something keeps the object it started with. Server address, sign-in and person are one value in the secure storage, `carrel.session`, so a sign-in is there as a whole or not at all. Apps before 0.14 kept them apart. The app doesn't read those any more, and removes the old token and person at its start; someone who hasn't reached their server since signs in again. Places that such an app couldn't send are kept with the sign-in, and are still sent after that.
- *Whose.* Each person has their own folder and sees only that. Signing out asks first, then removes their books, and any places and bookmarks that haven't been sent. If someone else signs in without that, what is there stays, unseen, until its owner signs in again, and its places are only sent with the owner's own session. Settings → Downloads says how much room it takes and can remove it. A removal is written down before anything is deleted, so one that was cut off is finished at the next start, and the app says when something couldn't be removed. When the server ends a session, books and places stay on the phone and open as before. The app then asks to sign in again and sends the places after that. Only an answer from Carrel itself counts, not one from a hotel's sign-in page.
- *Gone from the server.* When Carrel answers that a book isn't there for this person any more, or no longer lists an edition, that goes from the phone at that connection. An open book's file stays until the book is closed. A file that the server can't find while it still lists the edition takes nothing away. An error or an outage never does that. Places that haven't been sent stay.
- *Places.* The place on the phone is separate from the one waiting to be sent. A book opens at the phone's place without asking the server. If the server turns out to have a later one, the app offers it.
- *Bookmarks* (since 0.30.0; in the player since the release after it) are in a database for each person, `own/<person>.db` (`expo-sqlite`), with one table: `bookmarks (id, body, waits)`. A row that waits (`save` or `delete`) is its own place in the queue, so a change and what is still to be sent are one write. It is written through to the storage before the app says "Bookmark added." It is sent as it is at that moment, as often as it takes: the ID and `changedAt` make a repeat count once. That happens after each change, at each answer of the library, at a `bookmarks` event, and 30 seconds after a failure. Then the app asks for the list with its tag, and that takes the place of everything that doesn't wait. A `deleted` answer removes the bookmark here too. One whose book isn't there for them now stays, and is tried again. Someone without bookmarks gets no database. One that is broken is kept as `.broken` beside a new one. Reading places stay in their own files.
- *Bookmarks in an audiobook* have the time in their file as well, like listening places. To send one, the app asks the server for the audiobook's current files and works out the time from those. When the list comes, bookmarks in audiobooks on the phone get the time in the file the same way. So they are at the right place on both sides while an older copy still plays. In a chapter that was replaced they go to its start, as on the server.
- *Audiobooks.* All files of an audiobook are fetched, with its tracks and chapters in the index, and it counts as here when every one is complete. It then plays from those files at the phone's place, also when the server could be reached, and only afterwards asks whether there is a later place. A stream goes on from the phone as soon as it has to wait and the whole audiobook is there. That copy must have the same files with the same lengths; otherwise the stream is left to come back by itself. It doesn't wait for an error, because Android can take minutes to call a dead connection one. The files of the audiobook in the player are held until the player lets go of them, also when it is removed or replaced meanwhile.
- *Listening places* are kept on the phone about every ten seconds, at pause, seek, change of part and when the app leaves the screen, with the time of the move by the server's clock. A jump is kept at once, but sent only when the player has got there: until then it can turn out that the connection was lost before it. The time a connection was lost is kept with the unsent place, so a later place from another device still counts after a restart. A place also says which file it is in and how far into that file, so it stays right when chapters are added or replaced while an older copy plays. While there is no connection they are sent less and less often, not every ten seconds. When the store closes (signing out, someone else signing in), the player stops first and its place is kept for its owner. When only the sign-in ends or the server moves, a stream stops and what plays from the phone goes on.
- *The catalog.* Every book and shelf the person sees is kept as the server last gave it ([`GET /library/catalog`](API-changes#added-at-level-27)), without covers and reading places. `catalog/<person>/all-<n>.json` is the answer, and `about.<n>.json` says which one counts, its size and its tag. A new one gets a name of its own and counts only once `about` names it. One that is missing, has another size or can't be read counts as nothing and is fetched again. To notice a damaged file of the same size, the app opens it once after each start or sign-in before it asks with the tag. The rest of the app only knows a small interface, `CatalogStore`, so a database can take the place of the file.
- *The lists come from the catalog*, with and without a connection (`apps/mobile/src/offline/library.ts`, `packages/shared`). `@/api/library` gives a screen its list from the copy, or page by page from the server when there is no copy yet. Without a connection the search goes by it too (`search` in `packages/shared/src/library-lists.ts`). Which editions count as the book, how names are sorted and who sees a book are the same functions as on the server or the web, and tests hold them against each other.
- *A lost connection.* The app notices that the server is gone when a request can't get through, or after 40 seconds without a sign from the live updates. An error of Carrel's own isn't a lost connection.
- *Where someone was in each book* comes from [`GET /library/places`](API-changes#added-at-level-28), which the app keeps in `view/<person>/told.<n>.json` with the time it was asked, by the server's clock, and the editions that had an unsent place then. Over that count the phone's own places that the answer couldn't know: one that waits for the server always, any other if it is later. So Continue, "Recently opened" and the short lines are the same with and without a connection. A book still opens at the place of its own edition. Until the server has told the places for the first time, the app shows the server's own front page and order, and without a connection the places this phone knows itself (`apps/mobile/src/offline/told-places.ts`).
- *How someone looks at their library* is a small file, `view/<person>/library.<n>.json`: the place, filters, search, layout, order, how far down, and their saved views as the server last gave them. It is removed when they sign out. Trouble with it is never shown; the library then opens on the front page.
- *Covers in lists* are kept in files per person, in size `xs`, only of books that were on screen. Four are fetched at once. When a whole answer no longer has a book, its cover goes, and the app's image cache is emptied once, because it can't drop a single picture. If the phone can't keep them, lists ask the server for covers as before.
- *When the catalog is asked for.* At the start, after signing in, on return to the app, when the live connection comes back, and when the library changes on the server or by the person's own doing: not more than once a minute after a changed answer, otherwise at most every 5 seconds.
- *What the catalog may take away.* Only a whole answer replaces it, and what isn't in that answer is gone from the phone's list. If the new one can't be written and the old one has something that is gone, the old one is removed. The catalog never removes a downloaded book by itself: if one is missing or has another `filesTag`, the app asks the server about that book. Signing out removes the person's catalog. When the server ends a session it stays.
- *Read-along* still needs the server: its timing data isn't downloaded yet.
- *A full phone.* Starting never depends on writing. Removing frees the files first when the index can't be written. A small file, `reserve`, is given up so that a place still fits, and if even that isn't enough the app says so.
- *The reader.* For these books the app has its own copy of the reader page, which goes out with the app's JavaScript, so it fits the app whatever version the server is. The page has no access to files or the network. It asks the app for bytes of the open book, and can't name another file. See "The page in the app" in `packages/reader/README.md`.
- *Android's own backup* may include this folder, as it does the rest of the app's data. Android leaves an app out when that is more than 25 MB, so expect to download books again on a new phone.

**Reader.** EPUBs only. It scrolls or turns pages, searches, and follows read-along spans: a tint on the spoken phrase and a rule in the margin. See [Narration and read-along](Narration-and-read-along).

## Offline sync

The planned mobile sync keeps a durable queue on the device and refreshes complete, authorized parts of the library. Postgres remains authoritative. The latest real move wins, including a deliberate move back. When the order is uncertain, keep an alternate place and offer it to the reader. A cross-format jump remains an explicit choice. The plan, data rules and tests are in [Offline sync](Offline-sync).

## Deployment

One image with the server, the worker, the web app, the reader, the skills and ffmpeg, plus Postgres; `docker-compose.yml` runs the three services. The Compose file uses the pgvector image of Postgres. Carrel doesn't use pgvector now, but databases and backups from before December 23, 2026 contain the extension, and restoring one needs an image that has it. Step by step: [Deploying](Deploying).

**Backups.** A scheduled job writes a `pg_dump` file to `.carrel-backups/` in the library volume, keeps the last 7 daily and 4 weekly ones plus 3 made on demand, and copies each to an S3-compatible bucket when one is set. `restore <file>` replaces the database in one transaction; migrations newer than the backup run at the next start. Both restoring and migrating an older backup are tested.

**Trash.** A deleted book gets `books.deleted_at`, and every query that lists, counts or searches books leaves it out. The worker deletes it for good after `TRASH_DAYS`.

## Decisions that still hold

- **Postgres alone**, for data, search and the queue: one service is easier to install, back up and reason about. A search engine can be added behind the search service if it falls short.
- **pg-boss** for jobs: Carrel runs few, long jobs, so features matter more than speed.
- **The web app always needs the server.** Offline is for the phone.
- **Reading and listening places are separate**, and a jump is only ever offered.
- **NativeWind v5 is a release candidate**: pin it exactly, and upgrade it together with Expo.
