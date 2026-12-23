# Narration and read-along

> **The narration job was removed** in December 2026 ([#73](https://github.com/oddrationale/carrel/issues/73)). Read-along in the reader and the narrated editions already made keep working. Syncing an audiobook you own with its ebook is now a skill that agents run over Carrel's MCP server ([#30](https://github.com/oddrationale/carrel/issues/30)), and so is narrating a book ([#70](https://github.com/oddrationale/carrel/issues/70)); see [AI agent → Skills](AI-agent#skills). Everything here about keys, voices, estimates, approval, the job and spending is a record of what was built, kept because the narration skill grew out of it. The [Reader](#reader) section and the `GET`/`PUT` alignment endpoints are current; [API changes](API-changes#narration-and-read-along) says what the old endpoints answer now.

AI narration and read-along were pulled forward from Phase 3 and built in December 2026 (decided on 2026-12-19). This page is the plan they were built from, updated where the code now differs. It extends the [First build plan](First-build-plan); where they differ for these features, this page wins. What was built differently or added is listed under [API changes](API-changes#narration-and-read-along).

Product behaviour and copy follow [Design decisions](Design-decisions) (heavy-job approval, ceiling, Stop, spending, read-along) and the prototype (`design/prototype/proto_logic.js`: approval sheet, job card, Stop sheet, read-along bar, reader tint and margin rule). Screenshots:

| Approval | Stop | Running job | Read-along |
|---|---|---|---|
| ![Approval sheet](design/screens/05-approve.png) | ![Stop sheet](design/screens/05b-stop-job.png) | ![Job card on the book page](design/screens/03c-book-job.png) | ![Reader with read-along](design/screens/07b-reader-along.png) |

## What the owner gets

1. **Settings → Librarian → Providers and spending**: paste an OpenRouter API key (stored encrypted on the server, shown masked, replaceable, removable) and set the monthly limit (default $10). The **AI features** switch can be turned on once a key is saved. The Settings line reads "$3.10 of your $10 monthly limit". Caption: "You approve audiobook costs first. Chats and AI-made cards use your monthly budget."
2. **Book page ⋯ → Make a new audiobook** (only when AI is on and the book has an EPUB): a sheet to pick a voice, grouped by provider and how closely read-along follows it:
   - "ElevenLabs · follows each phrase"
   - "Fish Audio · follows each phrase"
   - "Microsoft · follows each paragraph"

   A short **Preview** plays one sentence (a few tenths of a cent, counted toward the monthly total). Then comes **the approval sheet**: "About $5.80 · about 25 minutes to make", button "Approve up to $7" (ceiling = estimate × 1.1 rounded **up** to whole dollars), what's left this month, and the over-limit warning ("Approving lets this one job spend up to $7") when the ceiling exceeds what's left.
3. **While it runs**: the book page shows the tonal job card "Making an audiobook · 12% · $0.70 so far · up to $7 · about 20 minutes left" with **Stop**. Stop confirms ("12% complete. Stopping discards the new audio, and the $0.70 already spent isn't refunded. Your existing audiobook stays." – "Keep going" primary, "Stop" danger-outlined). If the next chunk would pass the ceiling, the job pauses and the card asks to approve a new ceiling.
4. **When done**: a new audiobook edition "AI narration · <voice name>" on the same book, with chapters and cover, and the book shows **Read-along ready**. If the book already had an audiobook, both stay; the player uses the narrated one when read-along is on.
5. **Read-along** in the reader (web and Android): the headphones toggle appears in the reader app bar when the book has an aligned audiobook. When it is on:
   - audio plays from the current reading place;
   - the spoken text gets the calm `spoken` tint **and** a 3px accent rule in the left margin;
   - the page follows the voice;
   - the read-along bar shows replay 30 · play/pause · "Reading along"/"Paused" + time left · speed chip · close;
   - tapping a paragraph jumps the audio there;
   - outside the covered ranges nothing is highlighted and the bar says "This part isn't synced".

   ElevenLabs and Fish Audio narrations highlight **phrases** (a sentence is split at commas, semicolons, colons and dashes when it is longer than about 12 words); Microsoft narrations highlight **paragraphs**.

## Models and API

Verify every detail against current OpenRouter docs before changing this code; versions move.

- Endpoint: `POST https://openrouter.ai/api/v1/audio/speech` (OpenAI-compatible). Model list with voices and supported parameters: `GET https://openrouter.ai/api/v1/audio/speech/models` (public). Only English voices are offered.
- **ElevenLabs** `elevenlabs/eleven-v4-turbo` (default) and `elevenlabs/eleven-v4`: support `timestamp_granularities: ["word"]` (and `stream_format: sse`). The word timings build phrase spans. About $0.04 / $0.08 per 1,000 characters.
- **Fish Audio** `fish-audio/s3-pro`: word timings like ElevenLabs, so phrase spans. $0.015 per 1,000 characters. OpenRouter publishes no voice list for Fish, so Carrel offers Fish's official English voices by reference ID (Adrian, Ethan, Jordan, Laura, Sarah, Selene, Hannah).
- **Microsoft** `microsoft/mai-voice-2.1-flash` (default) and `microsoft/mai-voice-2.1` (via Azure): **no timestamps**. Carrel synthesizes **one paragraph per request** (long paragraphs split at sentences) and measures each clip's duration with ffprobe → paragraph spans. About $0.015 / $0.022 per 1,000 characters.
- Prices come from OpenRouter's public models API; a built-in price table is the fallback, and the UI then marks the price as an estimate.
- Cost actually charged: OpenRouter's reported usage/cost for each request when available (response body/headers or `GET /api/v1/generation?id=`); otherwise characters × price. Each request's cost is written to `ai_usage` as it happens (charges count as they happen).
- Character limits per request: chunks are cut at paragraph boundaries. ElevenLabs requests are at most 4,000 characters (Eleven v4 accepts 10,000, but OpenRouter caps buffered responses with word timestamps at 10 MiB of audio); Fish Audio and Microsoft requests at most 3,000.

## Server

Code: `apps/server`, `packages/shared`, `packages/client`.

- `settings`: `aiEnabled` can now be true (only with a key), `monthlyLimitUsd` (default 10), `openrouterKeySet: boolean` (never return the key). The key is stored encrypted (AES-256-GCM with a key derived from `SESSION_SECRET` via HKDF); the env var `OPENROUTER_API_KEY` also works and wins if set.
- `GET /ai/spending` → `{ monthUsd, limitUsd, leftUsd, running: { jobId, spentUsd, ceilingUsd }[] }` — the single source for every spending figure.
- `PUT /ai/key { key }`, `DELETE /ai/key`, `POST /ai/key/test` (calls OpenRouter `/api/v1/key`, returns ok + label, no cost).
- `GET /ai/voices` → `{ groups: [{ provider: 'elevenlabs'|'fish'|'microsoft', label, sync: 'phrase'|'paragraph', pricePer1kUsd, voices: [{ id /* model:voice */, model, voice, name, accent }] }] }`.
- `POST /ai/voices/preview { model, voice, text? }` → audio/mpeg (short; counts toward spending).
- `POST /books/:id/narration/estimate { ebookEditionId, model, voice }` → `{ estimateId, characters, chapters, costUsd, ceilingUsd, minutes, monthLeftUsd, overLimit }` (stored in `cost_estimates`; spends nothing).
- `POST /jobs/narration { estimateId }` → `Job` (refuses without an estimate; up to two narrations at a time).
- `POST /jobs/:id/cancel`, `POST /jobs/:id/approve-ceiling { ceilingUsd }` (resume a job paused at its ceiling).
- `Job` gains: `kind: 'narration'`, `bookId`, `spentUsd`, `ceilingUsd`, `minutesLeft`, `status` incl. `'paused'` and `'cancelled'`, `pauseReason`. `BookDetail` gains `jobs: Job[]` (active ones) and `readAlong: { audioEditionId, ebookEditionId, granularity: 'phrase'|'paragraph', coverage } | null`. `Edition` gains `narration?: { provider, model, voice, voiceName }`.
- `GET /editions/:audioEditionId/alignment?ebook=<ebookEditionId>` → `{ granularity, spans: { href, para, start?, end? /* char offsets in the paragraph text */, startMs, endMs }[] }` sorted by time; `para` uses the same paragraph indexing as `text_segments` and the reader's locator.
- Worker job (pg-boss, up to two narrations at once, with a per-job advisory lock so one job never runs twice):
  - build the script from `text_segments` per chapter, skipping front and back matter (Standard Ebooks marks it with `epub:type`: titlepage, imprint, colophon, copyright-page, endnotes, loi) and footnote markers;
  - synthesize chunks, checking spent + next chunk ≤ ceiling before each request (else pause);
  - write each chapter's audio and **checkpoint after every chapter** (resume after restart);
  - join with ffmpeg into one M4B with chapter markers and the book's cover (or, past 8 hours, parts cut at chapter boundaries, so Android's player doesn't run out of memory: [#80](https://github.com/oddrationale/carrel/issues/80)), write the edition (with provenance `{ madeBy: 'librarian', service: 'openrouter', provider, model, voice, voiceName, costUsd }` and `sourceEditionId`) and files into the library layout, and save the spans as a `read_along` derived item (the `alignments` tables were replaced by derived content in [#56](https://github.com/oddrationale/carrel/issues/56); `PUT /editions/:id/alignment` stores sync made elsewhere);
  - cancel: stop at the next chunk, delete partial audio, keep usage.
- The workflow is a **LangGraph.js** graph with its Postgres checkpointer (schema `langgraph`), one chapter per step. The plan allowed a plain resumable state machine as a fallback; it wasn't needed.
- Job progress is published over SSE (`job` events) at least every few seconds.
- Tests: ceiling rounding, chunking, phrase splitting from word timings, paragraph spans from durations, cancel discards audio, resume after restart. The HTTP API is mocked; no test makes a paid call.

## Reader

Code: `packages/reader`.

- `readAlong.setSpans(spans, granularity)`, `readAlong.highlight(spanIndex | null)` (tint + margin rule, scroll to keep it in view unless the user scrolled in the last few seconds), `readAlong.spanAt(locator)` (to start audio from the reading place), and a tap on a paragraph → event `{ type: 'readAlongSeek', spanIndex }` while read-along is on.
- Character-range highlighting within a paragraph for phrase spans (wrap ranges with a span, or use the CSS Highlight API / foliate overlayer).
- `readAlong.spokenAt(ms)`: where the audio is, a few times a second. A phrase can run over the end of a page, so the page turns when the voice gets there (judged by how many letters of the phrase it has read), not when the next phrase starts. Scrolling works the same way, once the voice is near the bottom of the screen.
- Bridge messages for the Android WebView mirror these (`setSpans`, `highlight`, `spokenAt` in; `readAlongSeek` out).

## Clients

Web and Android both have:

- Settings: key, limit, spending line, AI switch.
- Make a new audiobook: voice sheet with preview, then the approval sheet.
- The job card with Stop, and the paused state with "approve a new ceiling".
- Read-along ready on the book page, the reader's headphones toggle and read-along bar, and a player that follows the narrated edition.

Copy is as above and in [Design decisions](Design-decisions).

## Spending discipline while building

While this was built, real calls were allowed only for: a key test (free), one voice preview per provider, and **one short end-to-end narration** of a small Standard Ebooks text (a single short chapter, under 10,000 characters per provider). Usage was checked with `GET https://openrouter.ai/api/v1/key` before and after, with a hard stop if the work's total usage passed **$1.50**.

The API key was read into an environment variable at run time from a private file outside the repository. Never print or log a key, and never write it into the repo, test fixtures, screenshots or any committed database.
