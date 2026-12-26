# Product overview

What Carrel is, the principles behind it, and the full feature design. How it is built is on [Technical design](Technical-design).

## What Carrel is

Carrel is a self-hosted home for every book you own, in text or audio. It works like a personal Plex for books: one server holds the library, and web and mobile apps read from it.

It treats a book as one thing, whatever form it comes in. When you own the ebook and the audiobook of the same title, Carrel knows they belong together. You can switch between reading and listening without losing your place, or follow the text while the narration plays.

> **How AI works in Carrel:** agents you already use, such as Claude, ChatGPT, Claude Code and Codex, work with the library through Carrel's MCP server. The library app itself does no AI work. A built-in librarian and built-in audiobook narration existed for a while in December 2026 and were taken out. See [AI agent](AI-agent).

Agents can search and quote the library, including the full text, make flashcards and notes, and make what's missing, such as an audiobook from an ebook or read-along sync for a matching pair.

Around that sit the study features serious reading needs: highlights, notes and spaced-repetition flashcards. The mobile apps can download books for offline use.

Carrel is free and open source (MIT), for anyone to run on their own server. It is not a hosted service.

## What's built today

The first build (December 2026) covers:

- Watched source folders with automatic import of EPUB, PDF, M4B, M4A and MP3 audiobooks, linking of an ebook and audiobook into one book, and a Needs attention list.
- The library: Continue, Recently added, all books, authors, basic shelves, and search over titles, authors and the full text of ebooks.
- An EPUB reader and an audiobook player on the web and Android, with separate reading and listening places and the "jump" prompt.
- Study: hand-made flashcards reviewed with FSRS.
- Read-along on the web and Android, for audiobooks that have sync data.
- Bookmarks with optional names in the ebook and PDF readers on the web and Android, and in the audio player on the web. In the Android app they work without a connection too. Its audio player doesn't have them yet.
- Several ebooks and audiobooks per book, chapter audio, summaries and notes with versions, a trash and scheduled backups.
- An MCP server for outside agents such as Claude, ChatGPT, Claude Code and Codex, which sign in from its address (or use an access token), a list of what agents changed, and skills for flashcards, chapter notes, narration, transcription and read-along sync.

The rest of this page is the full design, from before AI work moved to outside agents: where it describes the librarian, AI settings, cost ceilings or jobs that Carrel runs itself, [AI agent](AI-agent) describes what is true today. Features not built yet are tracked as [GitHub issues](https://github.com/oddrationale/carrel/issues). See the [First build plan](First-build-plan) and [Narration and read-along](Narration-and-read-along) for exactly what was built.

## Goals and principles

### Goals

- One library for ebooks and audiobooks, on one server you control.
- Read and listen on desktop, web and phone, with progress that follows you between devices.
- Treat the ebook and audiobook of a title as one book, including synchronized read-along.
- Search everything: titles, metadata, full text of ebooks, and transcripts of audiobooks.
- Make AI a working part of reading: ask, summarize, clarify, quiz, and convert.
- Keep what you create (highlights, notes, flashcards) as first-class data you can export.
- Work offline on mobile for any book you choose to download.

### Non-goals (for now)

- A store. Carrel never buys, rents or lends books.
- Removing DRM. Books enter the library already DRM-free; how they got that way is outside the app.
- Social features: public profiles, reviews, reading challenges.
- A hosted service. There is no SaaS version, no account with the project, and no paid tier.
- Replacing Calibre's editing tools on day one.
- More than one user in the first version. Family accounts came later (see Users, privacy and data ownership).
- Finding or downloading books from the internet. Books come from the owner's own sources.

### Principles

- **Your files stay yours.** Books stay in open formats on disk. Carrel's data can always be exported, and the library is still usable if Carrel goes away.
- **Never touch originals.** Conversions, fixes and AI output are new files or new versions. The source file is kept.
- **AI is optional and visible.** AI work is done by agents you connect, with their own models and accounts. An agent asks before paid work and says what it will cost, and what it spent is recorded on what it made. Anything the AI made, except flashcards, is labeled as such, and its sources are shown.
- **Offline is normal.** The mobile plan lets readers open downloaded books without a connection and sync supported changes when it returns.
- **One place per thing.** Progress, highlights and notes for a book live with the book, not with a file or a device.
- **Agents do what you can, but never hand out access.** Through the MCP endpoint an agent with Full access can look things up, add, change, delete and share, and is told to ask you before it deletes or shares. It can't invite people, make access tokens or change how you sign in. A Read only agent changes nothing.
- **The library is the archive.** Every imported file is kept, including formats Carrel can't open, such as KFX. The server is the long-term home and backup of everything you own.

## Open source and self-hosting

Carrel is built for one owner's library first, but nothing in it should assume a particular person's files, devices or AI accounts. What that means for features:

- **Easy to install and update** on a home server or a small cloud server, with a first-run setup that walks through creating the owner account, pointing at book folders, and (optionally) adding AI. See [Deploying](Deploying).
- **Bring your own AI.** Each owner supplies their own AI provider keys. Carrel ships with every AI feature off and is fully usable without AI.
- **No phoning home.** No telemetry, analytics or accounts with the project. Update checks, if any, can be turned off.
- **Works for other libraries.** Import from Calibre and from common audiobook layouts (Libation, Audiobookshelf-style author/title folders, plain MP3 folders).
- **Scales past one person's shelf**, to libraries of thousands of books.
- **Documented**: a user guide, an admin guide, and API and MCP documentation.
- **Open to feedback**, with a public issue tracker and roadmap. While Carrel is early in development, pull requests are limited to collaborators; anyone can open an issue.

## Designed around a real library

Carrel was designed around a real collection: a Calibre library, mostly backed up from Kindle (EPUB, KFX and a few PDFs, in Calibre's author/title folders with `metadata.db`, an OPF file and a cover per book), and Audible audiobooks downloaded with Libation (one M4B per book with chapters, in `Title [ASIN]` folders, some with companion PDFs). About ten titles existed in both. This is how files arrive, not how they must stay: the books move to the server, and Carrel decides how to store and organize them there.

What that taught the design:

- **Calibre libraries can be large.** Import must handle hundreds of books and Calibre's existing metadata, tags and series.
- **Ebooks often exist in several formats.** Many books have both EPUB and KFX. Carrel shows one book with several files, keeps every format as part of the archive, and prefers EPUB for reading. The book page shows only whether an ebook and an audiobook are available; the formats are one tap away.
- **Some "ebooks" are PDFs** that are better converted to EPUB, at the quality of Standard Ebooks (for example, a three-volume Tao of Seneca combined into one EPUB). Carrel should make that conversion a built-in feature.
- **Audiobooks carry an ASIN** in the folder name, and Kindle ebooks have ASINs too. That makes automatic ebook–audiobook matching realistic for most of a library.
- **Audiobooks come with extras.** Companion PDFs (charts, workbooks) belong to the audiobook and should be shown with it.
- **New books keep arriving** from the same tools (Calibre, Libation). Import has to be ongoing, not one-time.

## Core concepts

The library is organized around the **book**, not the file. A book can have an ebook edition, an audiobook edition, or both, and each edition can have several files.

| Term | Meaning | Example |
|---|---|---|
| Book | One title as a reader thinks of it. Progress, highlights, notes, flashcards and librarian chats attach here. | Deep Work |
| Edition | One version of the book in one medium: an ebook edition or an audiobook edition. Has its own metadata (narrator, publisher, length, ISBN or ASIN). | The Audible audiobook, narrated by Jeff Bottoms |
| File | A concrete file of an edition. An ebook edition may have EPUB, KFX and PDF files. An audiobook may be one M4B or many MP3s. | Deep Work.epub |
| Companion | A supporting file attached to an edition, not read on its own. | The PDF that comes with an audiobook |
| Version | One of several copies of the same file in an edition: the original, a cleaned-up copy, an EPUB converted from the PDF, a read-along EPUB. Each version records where it came from, and one is marked preferred. | Tao of Seneca EPUB, made from three PDF volumes |
| Position | A place in the book that works across media: a spot in the text, a time in the audio, or both when they are synced. | Chapter 3, paragraph 12 = 1:42:10 |
| Series | An ordered group of books. | The Expanse #1–9 |
| Shelf | A group of books made by hand or with a saved filter. | "To read", "Stoicism", "Unread audiobooks" |
| Annotation | A highlight, note or bookmark at a position. | A highlight in chapter 2 with a note |
| Flashcard | A question and answer, usually tied to a passage, reviewed on a spaced-repetition schedule. | "What are the four rules of deep work?" |

## Library management

The server keeps the library in a watched folder structure and a catalog of metadata. Books arrive by import, are described by metadata, and are browsed through shelves and filters.

### Supported formats

| Kind | Read or play in the app | Store and download only |
|---|---|---|
| Ebooks | EPUB 2 and 3 (including fixed layout and media overlays), PDF | KFX, AZW3, MOBI, CBZ, TXT, DOCX |
| Audiobooks | M4B, M4A, MP3 (single file or a folder of tracks), AAC, OGG/Opus, FLAC | — |
| Companions | PDF, images | Any file |

Unsupported files are kept with the book and can be downloaded, so nothing is lost on import. Audio lectures and courses are treated as audiobooks.

### Import

- **Calibre import.** Point Carrel at a Calibre library. It reads titles, authors, series, tags, ratings, identifiers, covers, descriptions and custom columns. Calibre is an import source; after import, Carrel owns the library.
- **Audiobook folder import.** Point Carrel at an audiobook folder, such as Libation's output. It reads embedded tags and chapters, folder names (including `[ASIN]`), cover art and companion PDFs. A folder of MP3s becomes one audiobook, with tracks in order.
- **Sources.** Calibre libraries, audiobook folders and other folders are added as sources in settings. Carrel watches them, and new files appear in the library on their own, the way Plex libraries work. This covers new Libation downloads and books saved by other tools.
- **Upload.** Everyone, whoever runs the server included, chooses files under Upload books, or drops them there on the web. A large audiobook may take hours over a slow connection: it goes on after interruptions. The Android app has the same page, and also takes files shared from other apps.
- **Needs attention.** Nothing waits in a queue. A book Carrel is unsure about (a possible duplicate, an unmatched pair, missing metadata) is added anyway and listed under Needs attention (in Settings, with how many), with its reason, the evidence and a fix (Merge, Find details). Merging two books and deleting a second copy ask first and say what is lost. Nothing is guessed silently.

### Metadata

- Edit any field by hand: title, subtitle, authors, narrators, series and number, publisher, date, language, identifiers (ISBN, ASIN, others), tags, description, cover.
- Fetch metadata and covers from online sources, with a side-by-side view to accept field by field.
- Bulk edit many books at once.
- Merge duplicates and split books that were merged by mistake.
- Track reading status per book: want to read, reading, finished, abandoned, with start and finish dates.
- Rating and personal tags.

### Browsing

- Views by book, author, narrator, series, tag, shelf and recently added.
- Filters that combine: medium (ebook, audiobook, both), status, language, length, has highlights, has flashcards, downloaded on this device.
- Saved filters become smart shelves.
- Grid (covers) and list (details) layouts.
- A Continue reading/listening row at the top of the home screen.
- On a server with more than one person, **My library** (books one added) and the **Shared library** are separate places, each with its own shelves, and **All books** covers both. A shelf's page says which library it is in and who sees it.

### Selecting books

Select several books directly in the library to share them, stop sharing, add them to a shelf or take them off the current
shelf. On the web there is a Select button beside the layout controls, and a tick on each book. On Android or touch
screens, long-press; the Android ⋯ menu also offers “Select”. The selection
stays while you browse, filter or search. The action bar shows the total selected, and each action confirms how many books
it can change. If the connection drops while sharing, you can check how many are done and choose “Share the rest”.

### Library storage

Carrel owns the library. Books move to the server, and Carrel decides how files are stored and organized there; Calibre and Libation folders are only import sources. Every imported file is kept, including formats Carrel can't read, so the library is also the archive and backup of everything the owner has. Export to a Calibre-compatible library would mean the books are never locked in.

## Linking ebooks and audiobooks

When Carrel finds an ebook and an audiobook of the same title, it joins them into one book. From then on the two share progress, annotations and AI context.

### How matches are found

- Shared identifiers first: ASIN, ISBN, or Audible–Kindle companion links from online metadata.
- Then title, author and series, allowing for subtitles, punctuation and "(Unabridged)" style suffixes.
- Then content, when titles are ambiguous: the opening of the audiobook transcript is compared with the opening of the ebook text, when a transcript already exists.

### Confidence and review

- Strong matches (identifier or exact title and author) are linked automatically, and can be undone.
- Weaker matches stay unlinked and are listed under Needs attention with the evidence shown.
- Linking and unlinking by hand is always possible, from either side.

### When editions don't line up

- Abridged audio, a different translation, or an audiobook that includes extra material (an author interview, a foreword) is still linkable. Carrel flags the mismatch so features like read-along can say coverage is partial.
- A book can have more than one edition of each kind, such as two translations of Meditations or a dramatized and an unabridged audiobook. One is marked preferred.

### What a linked book gets

- One entry in the library, with both covers available and a badge showing it has text and audio.
- **Two places, one book.** The ebook and the audiobook each keep their own place, so Read always opens the ebook where you stopped reading, never where the audio is. Switching is explicit: read-along, or switching at a sentence, starts the other medium at the matching point. When the other format is further along, a dismissible one-tap prompt offers to jump there (in the player: "You’re further in the ebook · Go there"; in the reader: "You’re further in the audiobook · Go to …"); it never jumps on its own. Before sync data exists, that point maps by chapter; with sync data, it maps to the sentence.
- Annotations made while listening show up in the text, and vice versa.
- The librarian and search treat the text and the transcript as one book.

## Reading experience

The reader opens EPUB and PDF in the app on every platform, and should feel as good as a dedicated ereader app.

### EPUB

- Paginated or continuous scroll.
- Font, size, line spacing, margins, justification and hyphenation controls, with per-book overrides.
- Themes: light, sepia, dark, true black; follow the system setting.
- Publisher styles on or off.
- Table of contents, page numbers (from the publisher's page list when present), percentage and time left in chapter and book.
- Footnotes and endnotes open in a popup without losing your place.
- Images and tables can be opened full screen and zoomed.
- Tap a word to look it up in a dictionary, Wikipedia, or ask the librarian.
- Two-page spread on wide screens.

### PDF

- Page view with zoom, fit width and fit page, and continuous scroll.
- Reflow mode for text PDFs, so they read like an EPUB on a phone.
- Text selection, highlights and notes, like EPUB.
- Outline (bookmarks) as a table of contents.
- A clear "convert to EPUB" action for PDFs that read poorly on a phone (see AI conversion tools).

### Accessibility

- Works with screen readers.
- Dyslexia-friendly font option.
- Built-in read-aloud with a system or AI voice for any ebook, even one without an audiobook, starting from any sentence.

### Navigation and memory

- Progress is saved as you read. Across devices the latest real move wins, including a move back. The app can offer an alternate place when it is unsure which move came last.
- Opening a book lands on the last sentence you read, about a third of the way down, with a mark in the margin until you scroll. Tapping the book's title in the top bar opens the chapter list.
- Go back after following a link or footnote.
- Search within the book (see Search).
- Reading statistics: time read per day, pages per session, estimated time to finish.

## Listening experience

The player handles single-file M4B audiobooks and multi-file MP3 folders the same way: as one continuous book with chapters.

### Playback

- Play, pause, skip back and forward (30 s each way by default, configurable).
- Speed from 0.5× to 3× in small steps, saved per book.
- Chapter list with jump, and a progress bar for both the chapter and the whole book.
- Sleep timer: by minutes, or at the end of the chapter; shake to extend on mobile.
- Optional voice boost and silence trimming.
- Background playback, lock-screen and notification controls, headphone and car buttons.
- Car and watch support: CarPlay, Android Auto, and a simple watch remote.
- Cast to speakers and TVs where the platform allows.

### Position and history

- Position saved every few seconds and synced across devices.
- Listening history, so an accidental skip can be undone ("jump back to where I was 10 minutes ago").
- Auto-rewind a few seconds after a long pause.

### Bookmarks and clips

- One-tap bookmark from the lock screen or headphones, with an optional voice or typed note.
- Clip a range of audio as an audio highlight. If the audiobook has a transcript or sync data, the clip also shows its text.

### Companions and extras

- Companion PDFs open from the player.
- Chapter names can be fixed by hand, or, on request, improved by AI from the transcript when the audiobook only has "Chapter 1, 2, 3".

### Transcripts

- On request, after showing the estimated cost, the server transcribes an audiobook with AI. A transcript makes the audiobook searchable, lets the librarian answer questions about it, and is the basis for aligning it with the ebook.
- For an audiobook without an ebook, the transcript is shown as scrolling text that follows the narration.

## Synchronized read-along

For a linked book, Carrel aligns the audiobook with the ebook sentence by sentence, so you can read and listen at once or switch between them at the exact sentence. It works like Whispersync for Voice, but for books you own, and it uses the EPUB 3 media overlay standard so the result is portable.

### Modes

| Mode | What happens |
|---|---|
| Read-along | Audio plays and the spoken phrase is tinted in the text, with a rule in the left margin so the place never relies on colour alone; pages turn on their own. Where the text isn't synced, nothing is highlighted and the read-along bar says so. |
| Switch | Move between reading and listening at the same sentence when you ask: Read along in the player opens the text at the spoken sentence, and the headphones button in the reader turns on read-along. Read and Listen on their own each resume their own place. |
| Listen with text | Audio-first view on the phone: large text scrolls with the narration, like lyrics. |
| Tap to hear | Tap any sentence in the ebook to start the narration there. |

### Creating sync

Sync is generated on the server only when you request it for a linked pair, after showing the estimated cost.

1. Transcribe the audiobook (or reuse an existing transcript).
2. Align the transcript with the ebook text, sentence by sentence.
3. Report coverage: how much of the ebook text and the audio matched. Front matter, credits and author's notes that exist in only one edition are expected gaps.
4. Save the result as sync data for the book and, on request, as an exportable EPUB 3 with media overlays that other read-along apps can open.

An ebook with no audiobook can get the same experience from an AI-narrated audiobook (see AI conversion tools); that sync is exact because Carrel made the audio from the text. This path is built: see [Narration and read-along](Narration-and-read-along).

### Quality and control

- A coverage score per book, and a list of unmatched stretches you can jump to.
- Manual nudge: "the highlight is running ahead" adjusts locally.
- Partial coverage (abridged audio, a different translation) is allowed; Carrel drops back to chapter-level sync where sentences can't be matched.
- Existing media overlay EPUBs are honored as-is when imported.

## Search

One search box covers the whole library: metadata, the full text of every ebook, audiobook transcripts, and your own highlights, notes and flashcards. Results open at the exact place, in text or audio.

### What can be searched

| Source | Examples |
|---|---|
| Metadata | Title, author, narrator, series, tags, description, identifiers |
| Ebook text | Every word of every EPUB and text PDF; scanned PDFs after OCR ([#38](https://github.com/oddrationale/carrel/issues/38), not built) |
| Audiobook transcripts | Every word spoken, once transcribed |
| Your content | Highlights, notes, bookmarks with notes, flashcards, saved librarian answers |

### Kinds of search

- **Keyword**, with exact phrases, filters (author, tag, medium, shelf) and fuzzy matching for typos.
- **Meaning**, so "books about building habits" or "the passage where the stoic talks about anger" finds relevant passages without the exact words.
- **In this book**, from inside the reader or player, with every hit listed in context.

### Results

- Books first ("Books · 3"), then passages ("In the text · 12") under a small heading for each book, each passage showing its chapter with the hit highlighted. A long list ends in "Show all 12 passages". When nothing matches, a single empty state says so.
- While selecting, “Books · 20 of 600” shows how many books are in the title and author preview and how many match in all. “Select all 600” includes books found in the text or audio.
- For linked books, one result per passage, opened in text or audio as you choose; audio hits start a few seconds before the match.
- Sort by relevance, recently read, or position in book.

### Offline

On mobile, search works offline for metadata and for the full text of downloaded books. Library-wide full-text and meaning search need the server.

## Highlights, notes and bookmarks

Annotations belong to the book, sync across devices, and work the same whether you're reading or listening.

### Creating

- Highlight text in EPUB or PDF in several colors; each color can carry a meaning you define (for example yellow = key idea, blue = quote, red = disagree).
- Add a note to a highlight, or a standalone note at any position.
- Bookmark a page or an audio moment.
- While listening: one tap marks the current sentence (with sync data) or the last 30 seconds (without). A voice note can be attached and is transcribed.
- Tags on highlights and notes, such as #quote or #to-research.

### Reviewing

- A notebook view per book: all highlights and notes in order, filterable by color and tag, each linking back to its place.
- A library-wide view of every highlight, searchable and filterable by book, tag and date.
- An optional "daily highlights" resurfacing of past highlights.

### Using

- Turn a highlight into a flashcard in one tap, or ask the librarian to draft cards from it.
- Share a highlight as a quote image or text with the book's title and author.
- Export per book or for the whole library as Markdown (Obsidian-friendly), CSV and JSON.

### Staying put

Annotations survive a file being replaced by a better edition or an EPUB converted from a PDF. Carrel re-anchors them by matching the surrounding text, and lists any it couldn't place.

## Flashcards and spaced repetition

Flashcards turn what you read into what you remember. Each card links back to the passage it came from, and reviews are scheduled by a spaced-repetition algorithm.

### Cards

- Types: basic (front/back), reversible and cloze (fill in the blank from a sentence).
- Each card stores its source: book, position, and the highlighted passage. "Show source" opens the book there, or plays the audio.
- Cards are grouped into decks. By default each book is a deck; you can make cross-book decks ("Stoicism", "Agile") and subdecks.
- Tags, suspend, bury, and edit history.

### Creating cards

- By hand from a highlight or from scratch.
- From the librarian: "make 10 cards from chapter 3", "turn my highlights into cards". The librarian's cards go straight into the book's deck, with no AI label, and you can edit, suspend or delete any of them later. Drafting cards needs no cost approval. The librarian confirms in the chat ("Added 4 cards from what you've read. 12 are due today.") with Review and View deck buttons.
- Every card the librarian drafts follows the twenty rules of formulating knowledge: understand before memorizing, one small fact per card, cloze deletions over long answers, no sets or enumerations, short wording, and a link back to the source passage.
- A "Make cards from this chapter" button at the end of each chapter; nothing is drafted until you press it.

### Reviewing

- A Study screen leads with a summary card ("8 cards due · About 4 minutes · all from Moby-Dick" and Start review, or "Caught up for now" with when cards come back), then lists every deck with when it is next due. It starts a review across all decks or one deck at a time. From there you can browse, edit, suspend and delete cards.
- A deck lists its cards in groups: New, Due now, Later (in date order, "In 10 minutes", "In 3 days") and Suspended, with All, Due and Suspended filters. Editing a card opens a sheet with the question, the answer, a Suspended switch and Delete.
- Grade each answer with Again, Hard, Good or Easy; each button shows when the card comes back (10 min, 1 day, 3 days, 6 days), and the schedule adapts. Again really brings the card back 10 minutes later. Undo takes back the grades of this review one by one, the last one first, including from the done screen.
- A done screen ends each review: "You remembered 6 of 8 on the first try.", how many cards come back in 10 minutes, and a way back to the book.
- A daily limit for new cards (10, 20 or 30); reviews of cards you've already seen are never limited. A review cap would only build a backlog (Anki has one but advises keeping it high); the new-card limit is what paces future workload.
- Works fully offline on mobile; reviews sync later.
- Optional review by voice: the card is read aloud and you answer out loud, useful while walking or driving.
- Calm stats: cards reviewed, retention, time spent, and a calendar of study days with nothing to break. There are no streaks anywhere.

### Export

Export decks to Anki (`.apkg`) and CSV, from settings.

Scheduling uses FSRS, aiming for 90% recall by default and tuning itself to your own review history once there is enough of it (see [Technical design](Technical-design#review-scheduling)). Review history is kept so the schedule can be recomputed later.

## AI librarian

> Taken out on December 23, 2026 (see [AI agent](AI-agent#the-built-in-librarian)). This section is the original design.

The librarian is an assistant inside the app that knows your library and where you are in it. It answers from the books themselves and cites the passages it used, each a link back to the text or audio.

The librarian is off until you enable it in settings, because every question costs money. Once on, it opens from a sparkle button at the end of the Library and Study top bars, and from an "Ask Carrel" button on each book's page, which picks up that book's latest chat. It is not a tab, and Settings has no button for it. The web app works the same way; on wide screens the chat opens as a panel on the right, and in narrow windows as a full page. It is called Carrel by default, and you can rename it.

### Two scopes

| Scope | Opened from | Example questions |
|---|---|---|
| This book | The book's page ("Ask Carrel"), or a selected passage | "Summarize this chapter." "What does eudaimonia mean here?" "Who is Ged talking to?" "Explain this paragraph more simply." |
| Whole library | The sparkle button on Library or Study | "Which of my books discuss deliberate practice?" "Compare what Newport and Allen say about email." "What should I read next on Stoicism?" "Where did I read about the Lindy effect?" |

### Capabilities

- **Summarize** a passage, chapter, book or a range ("what happened since I last read").
- **Clarify**: define terms, explain references and allusions, translate quotes, simplify dense prose.
- **Recap** before resuming a book put down weeks ago.
- **Discuss**: answer open questions, argue the other side, connect ideas across books.
- **Study**: draft flashcards, quiz you on a chapter, build a study guide from your highlights.
- **Find**: locate a half-remembered passage across books, in text or audio.
- **Recommend** from your own unread books first, matched to what you're reading.
- **Act** on the library when asked: create a shelf, tag books, start a conversion. It can do anything you can do in the app; changes are proposed for you to confirm.

### Rules

- **No spoilers in fiction.** With spoiler protection on, the librarian only uses text up to your current position. It is on by default for fiction and off for nonfiction, can be switched per book, and can be overridden for a single question. The chat header shows the scope ("Moby-Dick · no spoilers"); tapping it explains that the librarian reads only as far as you've got, in the book or the audiobook, whichever is further.
- **Grounded first.** Answers draw on the book's text and your annotations. When it adds outside knowledge, it says so.
- **Cited.** Every claim about a book links to the passage it came from ("Chapter 1, paragraph 1"). Opening a citation shows the passage with the quoted phrases underlined, and your own reading place stays where it was.
- **Uses your notes.** It can see your highlights and notes, so "what did I think about chapter 4?" works.
- **Saved conversations.** Chats are kept per book and for the library; a good answer can be saved as a note in the book. A searchable chat history lists past conversations by last activity, grouped Today, This week and Earlier; an empty new chat isn't listed.
- **Voice.** On mobile you can ask by voice while listening; the audiobook pauses, the answer is spoken, and playback resumes.

### Librarian name

There is one personal librarian for all your reading and the whole library; there are no per-book librarians. In version 1 it is called Carrel and speaks in a plain, neutral voice. You can rename it in Settings (Librarian's name, with "Use "Carrel"" to put the default back), and the name shows in chats and on the Ask button. Personalities, including named literary librarians, were meant for a later version; they are no longer planned.

## AI conversion tools

> **Before the MCP-first plan.** This section describes the original design, where Carrel did the AI work itself behind cost ceilings and a monthly limit. Those rules no longer apply, and none of it is in the apps today; the current design is on [AI agent](AI-agent).

Conversion tools make the editions and files you're missing. Each runs as a background job on the server, shows progress, and adds a new version or edition linked to its source; the original is never changed. You start one from the book's actions menu or by asking the librarian, and it runs only after you approve a cost ceiling (see Jobs).

| Tool | Input | Output | Notes |
|---|---|---|---|
| Ebook to audiobook | EPUB (or PDF after conversion) | Chaptered audiobook, plus exact read-along sync | Choose a voice, speed and pronunciation. Built (EPUB only) |
| PDF to EPUB | Text or scanned PDF, one or several volumes | Clean, reflowable EPUB 3 | Modeled on Standard Ebooks-quality conversions |
| Audiobook transcript | Audiobook | Timed transcript | Enables search, the librarian and read-along |
| Read-along sync | Linked ebook + audiobook | Sync data; optional EPUB 3 with media overlays | See Synchronized read-along |
| OCR | Scanned PDF | Searchable PDF; then PDF to EPUB | |
| Cleanup | Any EPUB | Fixed EPUB | Broken formatting, missing table of contents, bad hyphenation, poor cover |

### Ebook to audiobook

- Pick from a set of AI voices, preview a passage, then generate the whole book or one chapter to try.
- A pronunciation list per book for names and invented words ("Ged", "Earthsea", Greek terms), which the librarian can draft.
- Skips or includes front and back matter, footnotes and tables by choice; reads image alt text optionally.
- Shows the estimated cost and time ("About $58") and starts only after you approve a ceiling ("Approve up to $64"), which is the estimate plus 10%, rounded up to whole dollars. The approval sheet names the voice and the provider, and says that only the book's text is sent. If the job would cost more than the ceiling, Carrel stops and asks again.
- Output is an audiobook edition labeled "AI narration", with sync to the source text built in.

### PDF to EPUB

This should reproduce careful manual conversions as a repeatable feature:

- Extract the text, or OCR it if the pages are images.
- Remove page headers, footers and page numbers; rejoin hyphenated words and paragraphs split across pages.
- Rebuild the structure: parts, chapters, headings, block quotes, lists, poetry.
- Turn footnotes into linked endnotes; keep images and tables.
- Combine several volumes into one book, keeping repeated front matter once.
- Make or adapt a cover.
- Validate the EPUB and show a before/after preview, page by page, before it's added to the library.
- Keep the full conversion history, so a conversion can be re-run with different choices.

### Jobs

- A jobs screen with queue, progress, estimated time and AI cost, and logs.
- Jobs can be paused, stopped and retried. Stop asks first and says what has already been charged; you pay only for the work done, and the partial output is discarded ("12% complete. Stopping discards the new audio. You've already been charged $4.20. Your existing audiobook stays."). "Keep going" is the default. Charges count toward the monthly total as they happen, so Stop adds nothing new, and what was already spent isn't refunded.
- Each heavy job runs under the ceiling you approved. If it would take you over your monthly limit, the approval sheet says so and shows what's left; the sheet warns first ("Approving lets this one job spend up to $64"), and approving lets that one job go past the limit, up to its ceiling. Chats and AI-made cards still stop at the limit.
- A running job also shows on its book's page as a card with progress, the charges so far, its ceiling and time left ("$4.20 so far · up to $64 · about 3 hours left"), and a Stop button. Turning AI off doesn't stop it: it carries on and can be stopped from the book.
- A notification when a long job finishes.

## Apps, devices and offline

The library is used from a web app and phones, with web and Android first. All of them offer the same core features; mobile adds offline use, and the server's admin tasks live on the web.

| Client | Priority | Main uses | Offline |
|---|---|---|---|
| Web (installable as a desktop app, including on Linux) | First | Everything, including admin: import, metadata, jobs, settings | No |
| Android | First | Listening, reading on the go, flashcard review | Yes, downloaded books |
| iOS and iPadOS | Later | Same as Android | Yes, downloaded books |
| Native desktop apps | Later, if the web app falls short | Long reading sessions, study | Optional |
| Ereaders (Kobo, Kindle, Boox) | Low | Reading on e-ink, through the OPDS feed or sending files | Device's own |

### Android app

> The parts about the librarian, making an audiobook, cost approval and running jobs aren't in the app today; Settings has Agents → Connections in their place (see [Design decisions](Design-decisions)).

The Android screens follow the clickable prototype that went through seven rounds of UI review in December 2026; the details are on [Design decisions](Design-decisions) and the screenshots on [Design assets](Design-assets). The app uses Material 3, follows the system light or dark theme, and keeps the reader and player free of clutter.

- **Navigation.** Three tabs: Library, Study and Settings. When AI is on, the librarian opens from a sparkle button at the end of the Library and Study top bars, and from an extended "Ask Carrel" button on a book's page that shrinks to an icon on scroll and hides while a snackbar shows. Settings has no librarian button, and the librarian is never a tab.
- **Mini player.** Shows on the three tabs, in a deck and in Upload books. It also shows on the book page. It is hidden on the reader, the full player, review and the librarian.
- **Library.** A large "Library" title, a search field that stays pinned while a query is active, and chips for Downloads, Shelves, Series and Authors. All books is a gallery or a list, sorted by title, author, recently added or recently opened, with a letter strip to jump through it. Shelves below: Continue (with progress bars and a downloaded mark) and Recently added ("All 412 ›"). Search results are described under Search.
- **Book page.** Cover, title, author and year, what's available (Ebook, Audiobook, Read-along ready) and whether it is downloaded ("Downloaded · 412 MB"). Two buttons: Read (filled) and Listen, which becomes Pause while playing. Read always opens the ebook at its own place; read-along starts only when asked for. Listen starts the audiobook and opens the player. Under the buttons: a row for the ebook and one for the audiobook, each with its progress. A row opens Files: every file of the book, and which one Read or Listen opens. Then Study, with everything made from the book: condensed versions, podcasts, summaries, Flashcards (with the number due) and Notes and highlights.
- **Book actions (⋯).** Download or remove from this phone, put on shelves, merge into another book (as a workbook, or as the same book), edit details, convert, delete, and, when AI is on, "Make a new audiobook" ("About $58. You approve the cost first."). While a job runs, its card takes that place. "Sync text and audio" is hidden while the two are already in sync.
- **Cost approval.** A sheet with the estimate ("About $58"), the voice and provider, and one button that names the ceiling: "Approve up to $64" (the estimate plus 10%, rounded up). If the job would cost more, Carrel stops and asks again. Over the monthly limit, the sheet says so, shows what's left and warns "Approving lets this one job spend up to $64".
- **Running job.** A tonal card on the book page with progress and "$4.20 so far · up to $64 · about 3 hours left", and a Stop text button. Stop confirms first: "Keep going" is the main button, Stop is outlined in red, and the text says what was already charged.
- **Reader.** Literata 18/28, with indented paragraphs rather than spaced ones. Top bar: back, the title button ("Moby-Dick / Chapter 1 · Loomings ⌄") that opens the chapter list, headphones for read-along, text settings (Aa) and search. Footer: "3% of book · About 6 min left in chapter". The book opens at the last sentence read, marked in the margin until you scroll. Text settings switch between scrolling and pages. In a synced book, selecting text offers "Listen from here". If you listened further, a dismissible prompt offers "You’re further in the audiobook · Go to …". Read-along tints the spoken phrase and adds a margin rule; search hits are filled and underlined. Citations open with the quoted phrases underlined and leave your reading place alone. The read-along bar has back 30 s, play/pause, its status and time left, speed and close; tapping it opens the player.
- **Player.** Large cover, chapter title, "Chapter 1 of 135", a seek bar with recording-time labels, previous and next chapter, back and forward 30 s, and Speed, Sleep, Chapters and Read along. The chapter list shows the time left in the book. If you read further in the ebook, a dismissible prompt offers "You’re further in the ebook · Go there".
- **Review.** Close, "Review · 1 of 8", Undo (after a grade) and an edit pencil; a thin progress bar; the card fills the screen, with its source pinned at the bottom. "Show answer", then Again, Hard, Good and Easy, each with its interval. No streaks and no overflow menu: the pencil opens the card editor, which has Suspend and Delete.
- **Settings.** Server (with a connected dot); Library (Needs attention with its number, Upload books and Downloads); Study (New cards per day, Export to Anki); Librarian (the AI features switch, Librarian's name, and Providers and spending, "$3.10 of your $10 monthly limit"); App (Appearance: System, Light or Dark); then the version and license line. The AI caption reads "You approve audiobook costs first. Chats and AI-made cards use your monthly budget."
- **Upload books.** Choosing files comes first; then a row to Needs attention, while there is something; then, for the admin, Watched folders (Add folder in the web app, Scan now); then Added this week.
- **Snackbars.** Material 3 inverse surface. One with an action, such as Undo, stays 10 seconds and pauses while focused; others go after 4 seconds. They never appear over a sheet.

### Downloads on mobile

The Android app can keep EPUBs, PDFs and audiobooks on the phone. Tap Download on the book page, choose the ebook, the audiobook or both, and see there how far it is and when the book is really on the phone. Settings → Downloads lists the books on this phone with the space each one takes, and removes them. A download goes on by itself after a lost connection, from where it was. It needs the app to be open: if Carrel is closed, it goes on the next time it's opened, and the app says so.

The rest of this list is planned ([#20](https://github.com/oddrationale/carrel/issues/20)):

- Download the read-along data too, so read-along works offline.
- Download whole shelves or series; "keep the next 2 books in this series downloaded".
- Choose audio quality to save space, and Wi-Fi-only downloads.
- Storage screen: space used per book, and optionally remove finished books automatically.
- Downloads that go on while the app is closed.

### What works offline

In the Android app, a downloaded EPUB, PDF or audiobook opens without a connection at the place where the phone was, also after a restart or when the sign-in has ended. An audiobook plays with the screen locked and from headphone buttons as usual. Places reached offline are kept on the phone with the time of the move and sent when the connection returns. If the reader has got further on another device meanwhile, the app offers that place and never jumps to it. The rest of this table is planned. The web app continues to need the server.

| Offline | Needs the server |
|---|---|
| Reading downloaded books (EPUB and PDF are built) | Reading and streaming books not downloaded |
| Listening to downloaded books | |
| Read-along for downloaded linked books | Library-wide full-text and meaning search |
| Creating and editing highlights, notes and bookmarks | Agent connections and AI work |
| Flashcard review | Conversion jobs |
| Search within downloaded books and the catalog | Sharing, deletion, shelf changes and book details |

Carrel queues supported changes and sends them when the connection returns. The latest real move wins, even when it goes back. If the order is unclear, Carrel keeps and offers the other place. Independent annotations appear together and conflicting edits keep both versions. Shared downloads stay readable until the phone next reaches the server, when Carrel removes material the reader can no longer access and preserves their own unsent work. See [Offline sync](Offline-sync).

### Access away from home

The apps must reach the server from outside the home network, safely, and work on mobile data with no extra steps once set up. Carrel does this by running at a public domain over HTTPS, behind sign-in (see [Deploying](Deploying)).

## Integrations

The library is open to outside tools. The most important is an MCP endpoint, so Claude (in Claude.ai, Claude Code, the desktop app or the mobile app) can use your library as a source.

### MCP endpoint

What Claude can do through it:

| Capability | Example request to Claude |
|---|---|
| Search the catalog | "Which of my books are by Ryan Holiday?" |
| Search full text and transcripts | "Find passages in my library about the dichotomy of control." |
| Read a passage or chapter | "Pull up chapter 2 of Deep Work and outline it." |
| Read your annotations | "What did I highlight in Getting Things Done?" |
| See your reading state | "What am I reading right now, and how far along am I?" |
| Add things, with permission | "Make flashcards from my notes on chapter 3 and add them to the deck." "Add a note to this passage." "Put these five books on a 'Stoicism' shelf." |
| Remove and share, after asking | "Delete the second copy of Dracula." "Share these three books with everyone." |

Since December 2026 the endpoint is also how agents do AI work for the library: an outside agent such as Claude Code or Codex gets Carrel's skills (flashcards, summaries and chapter notes, later transcription, read-along sync and narration) and long-running tasks through it, and adds what it makes back to the library. See [AI agent → MCP server](AI-agent#mcp-server).

Requirements:

- **Not behind the AI setting.** The endpoint makes no AI calls itself; whatever the agent spends is its own, and is recorded on what it adds.
- **Changing things is a separate permission.** The owner chooses Read only or Full access for each access token and each connected app. Full access is for what the person can do in the app, except hand out access: see [AI agent → Access levels](AI-agent#access-levels).
- **Citations.** Every passage returned carries the book, position and a link that opens the app at that spot.
- **Sensible limits.** Claude gets passages and chapters, not whole books in one call.
- **Per-connection control.** The owner sees each connected app and access token, which client last used it and when, and what agents changed in the last 90 days, and can revoke it.
- **Works away from home**, under the same access rules as the apps.

### Other integrations

- **OPDS catalog feed**, so ereader apps (KOReader, Moon+ Reader, Thorium) and e-ink devices can browse and download from the library.
- **Send to device**: email a book to a Kindle or upload it to a Kobo (low priority).
- **Notes export** to Markdown for Obsidian.
- **Anki** export for flashcards.
- **Calibre and Libation** as sources, through import and watch folders.
- **Public API**, so the library can be scripted (the same API the apps use).

### Export everything

One action exports the whole library's data: catalog, progress, annotations, flashcards and review history, and sync data, in open formats (JSON, CSV, Markdown, EPUB). The book files themselves are already plain files on disk.

## Users, privacy and data ownership

Carrel works for one person, and for a family on one server. Everything personal stays on that server except what they choose to send to an AI service.

### Accounts

- One person runs the server: the first account. They manage people, source folders and backups.
- They can invite others ([#41](https://github.com/oddrationale/carrel/issues/41)), by a link or code they send themselves or by email. Each has a private library, with their own progress, notes, flashcards, statistics and connected agents.
- Someone who is removed is signed out at once and can be brought back for 30 days. Then their private things are deleted for good, with the files only they could open, also in books that stay. Whoever runs the server is told how many such files there are and how big, never which.
- Whoever runs the server can reach its files and backups. People are told so before they accept.
- Each server also has one shared library. Anyone can share their own books, one at a time or many at once, and stop again. A shared book shows in everyone's library, with who shared it.
- Readers share books, edition files, and summaries, chapter notes and study guides one by one. Highlights, flashcards, review history, and reading and listening places always stay private.
- A new file on a shared book starts private. Anyone can add one, such as a narration, to a book someone else shared: it is theirs until they share it, and the book's owner can hide it from others.
- Before sharing, one sees what others will see. A shared guide stays up to date for everyone who can read it.
- On the web, the book page says who sees each file and study item: everyone, only you, or you and one other person.
- The shared library has shelves of its own. Everyone sees them, and anyone can make one and put shared books on it. Whoever made a shelf, and whoever runs the server, can rename or delete it. Everyone's own shelves stay private, and can hold shared books too.
- When someone stops sharing a book, or deletes it for good, the others keep what they added, in a book of their own. What a removed person shared stays shared and becomes the server owner's. A summary or notes they shared stay as others read them, without earlier versions.
- Sign-in that is easy on mobile and stays signed in; device list with remote sign-out.

The [library redesign](Library-redesign) adds Covers and List for the same books and remembers where the library was left. Sharing one file, or one summary or notes, works on the web and in the Android app.

### AI and privacy

> **Before the MCP-first plan.** This section describes the original design, where Carrel did the AI work itself behind cost ceilings and a monthly limit. Those rules no longer apply, and none of it is in the apps today; the current design is on [AI agent](AI-agent).

- A settings page lists every AI feature, which AI service it uses, and whether it is on.
- Text sent to an AI service is the minimum needed: the relevant passages, not whole libraries.
- AI usage and cost are tracked per feature and per month, with an optional monthly limit. One spending total is shown everywhere: in Settings ("$3.10 of your $10 monthly limit"), on the approval sheet (what's left) and on a running job's card. A heavy job's charges count as they happen, so every "left" figure includes them.
- Everything that costs money is off by default and runs only when enabled or requested. Heavy jobs (transcription, sync, narration, conversions) show their estimate and wait for approval of a ceiling; chats and AI-made cards run right away and use the monthly budget without asking, up to the limit. Carrel does not use local AI models; they aren't good enough yet.

### Data safety

- Built-in backups of Carrel's own data (catalog, progress, annotations, flashcards), on a schedule, with restore.
- Book files are never deleted without confirmation; removed books go to a trash first.
- An activity log: imports, conversions, deletions, MCP and API access.

## Roadmap

The first phase replaces a desktop ebook viewer and a folder of M4B files with one library; each later phase adds a layer that is useful on its own. Phases and planned features (including podcasts, iOS and more) are tracked as [GitHub issues](https://github.com/oddrationale/carrel/issues) and [milestones](https://github.com/oddrationale/carrel/milestones).

## Decisions

| Topic | Decision |
|---|---|
| Name | Carrel. |
| Distribution | Free and open source under the MIT license, self-hosted by each owner. No SaaS. |
| Calibre's role | Carrel owns the library. Calibre and Libation folders are watched sources only. |
| Where books live | On the server, organized by Carrel. |
| File formats | Every format is kept, KFX included. The library is the archive and backup. |
| Users | One person runs the server and can invite others, each with a private library, and share books in the server's one shared library. |
| Platforms | Web and Android first. iOS, native desktop and e-ink later. |
| AI spending | Off by default. Heavy jobs (transcription, sync, narration, conversions) need a cost ceiling approved first ("Approve up to $64" for an estimate of about $58: the estimate plus 10%, rounded up to whole dollars) and stop to ask again if they would cost more. Their charges count as they happen; Stop adds nothing and refunds nothing. Chats and AI-made cards use the monthly budget without asking. One spending total covers all of it, up to a monthly limit. |
| When AI runs | Only on demand: transcription, read-along sync, narration, conversions, chapter names and flashcard drafts each run when asked, never automatically. |
| AI and the app | The AI can do anything the UI can, through the librarian, MCP and API. |
| Librarian | One personal librarian for all your reading, called Carrel by default and renameable. Taken out since, and not planned (see [AI agent](AI-agent#the-built-in-librarian)). |
| Spoiler protection | On by default for fiction, off for nonfiction, switchable per book. |
| Offline librarian | Not planned. Local models aren't good enough yet. |
| AI-narrated audiobooks | No restrictions; they are ordinary files in the owner's library. |
| Audiobook to ebook | Dropped. Transcripts are shown as follow-along text instead. |
| Kindle highlight import | Low priority, later. |
| Anki | Export only. |
| Lectures | Treated as audiobooks. |
| Podcasts | A future phase, with real podcast features (subscriptions, episode lists, new-episode downloads). |
| Prototype review (2026-12-19) | The Android prototype, after seven rounds of UI review, sets the app's screens (see [Design decisions](Design-decisions)): the librarian opens from the Library and Study top bars and the book page, not Settings; the mini player hides on the reader, player, review, librarian and book page; Read and Listen keep separate places; cost approval names a ceiling and asks again; Stop charges only for work done; one spending total; Again returns a card in 10 minutes, with Undo; only new cards have a daily limit; Needs a look leads Sources. Librarian personas are tabled for a later version. |
| Cost ceiling (2026-12-19) | The estimate plus 10%, rounded up to whole dollars: "About $58" becomes "Approve up to $64". A job that would cost more stops and asks again. |
| Over-limit jobs (2026-12-19) | One approved heavy job may go past the monthly limit, after the sheet warns ("Approving lets this one job spend up to $64"). Chats and AI-made cards still stop at the limit. |
| Job charges (2026-12-19) | Count toward the monthly total as they happen. Stop adds nothing and refunds nothing; every "left" figure includes charges so far. |
| Reading and listening places (2026-12-19) | Kept separate; Read never jumps on its own. When the other format is further along, a dismissible one-tap prompt offers the jump. |
| Review limits (2026-12-19) | New cards a day (10, 20 or 30), and no cap on reviews: a review cap only builds a backlog, and the new-card limit is what paces future workload. |
| Streaks (2026-12-19) | None anywhere. Stats are cards reviewed, retention, time spent and a calendar of study days with nothing to break. |
| Web librarian (2026-12-19) | Mirrors the phone: sparkle on Library and Study, "Ask Carrel" on the book page, none on Settings. The chat opens as a right-hand panel on wide screens and as a full page in narrow windows. |
| Scheduler (2026-12-19) | FSRS with a 90% target retention by default, tuned from the owner's own reviews once there is enough data. Again is a 10-minute learning step. |
