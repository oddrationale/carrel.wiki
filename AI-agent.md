# AI agent

How AI works with Carrel: agents the owner already uses connect to the library as a tool. Decided in December 2026.

**The library app manages your library and nothing else.** It imports, stores and organizes books and everything that belongs to them; it reads, plays and keeps your places; it makes, reviews and manages flashcards; it searches. It never calls an AI provider and holds no AI keys.

**Agents are a layer on top.** Claude, ChatGPT, Claude Code or Codex connects to Carrel's [MCP server](#mcp-server). Carrel serves the tools, the [skills](#skills) and the long-running tasks; the agent brings the model, runs the skills and pays for its own AI work. Because it combines tools rather than running fixed features, it can take on open-ended requests: "make flashcards from chapter 3", "narrate this book in George", "re-record chapters 4 and 9 with another voice". Whatever it makes goes back into the library as new files or new versions; originals are never touched.

## Decisions

| Question | Decision |
|---|---|
| Who does AI work | Agents the owner connects over MCP. The app does none. |
| Who may connect | An app the owner approved on Carrel's sign-in page, or a program with an access token the owner made. Either can be read-only, and either can be ended in Settings → Connections. |
| Where paid work runs | On the agent's side, with its own model and provider keys. Skills record what they spent in the provenance of what they add. |
| Cost approval | In the skills: make an estimate, show it, ask, and only then start. Carrel doesn't enforce it; the provider key's own spending cap is the backstop. |
| What tools never do | Hand out access: invite people, approve connections, make tokens or change how someone signs in. See [Access levels](#access-levels). |
| Several people | A connection belongs to one person. Its tools see and change only what that person may: their own books and what is shared with them. |
| Deleting and sharing | Only with Full access, and only after the tool has said what to tell the person first. See [Asking first](#asking-first). |
| How AI appears in the app | As what agents made (editions, summaries, notes, cards, with who made them), how to connect one, and what they changed lately. |
| Spoilers | A tool that returns book text says how far the reader has got, and the skills keep to it unless asked. |

## MCP server

Carrel serves an MCP server at `/mcp` (Streamable HTTP) on the same domain as the apps. It is how agents use the library.

- **SDK and protocol.** The official TypeScript SDK v2 (`@modelcontextprotocol/server`, `createMcpHandler`) mounted in Hono. One URL serves clients on the 2025 protocol versions (with the `initialize` handshake) and on 2026-07-28 (stateless, `server/discover`).
- **Sign-in.** OAuth is the main way in: the owner gives the agent the MCP address from Settings → Connections (web and Android) and nothing else. Claude (claude.ai, desktop and phone), ChatGPT, Claude Code and Codex then sign in: they send the owner to an approval page that shows who is asking, which account it gets and where the browser goes next, with a choice of Read only or Full access. The connection is then listed in Connections with its last use, and disconnected there. The page also lists what agents changed in the last 90 days. Access tokens stay for scripts, for agents that can’t sign in, and for servers without an https address: the owner makes one in the same place, named, Read only or Full access, and revocable. See [Technical design → OAuth](Technical-design#oauth-for-mcp-clients).
- **No AI calls of its own.** What an agent spends on its model or on text to speech is its own; skills record it in the provenance of what they add.
- **Tools.** Read: search (catalog, full text, transcripts, later meaning search), a book with its editions, places and how far you are, chapter and passage text with citations (never a whole book in one call), transcripts, summaries and notes, decks and cards. With Full access: flashcards, shelves, summaries and notes with versions, edition settings, adding files, the trash, removing editions, sharing, and what needs attention. The list is under [Tools](#tools).
- **Files go around the tool calls.** A tool returns a short-lived download link (an EPUB, an audiobook's tracks, or an edition's work file: one JSON file for scripts) or an upload link. The agent transfers the file with its own HTTP client, then calls a tool such as `add_book`, `add_chapter_audio` or `add_transcript_or_read_along` with the upload id (the two-step upload from [#58](https://github.com/oddrationale/carrel/issues/58)).
- **Tasks** (the `io.modelcontextprotocol/tasks` extension). Server work that can take minutes, such as adding a large audiobook, a library scan, a backup, and later building embeddings or an export, returns a task the client polls, when the client declared the extension. Tasks are Carrel jobs, so they also show in the apps and survive a restart. Other clients get an ordinary result: the tool starts the job, returns its id, and a job-status tool reports on it. Calls without a task send progress and stay well under five minutes, Codex's default tool timeout.
- **Skills** (the `io.modelcontextprotocol/skills` extension). The repo's `skills/` folder holds each skill in the [Agent Skills](https://agentskills.io) format (`SKILL.md`, references, scripts) and ships in the server image. The server lists every file with its SHA-256 digest. For clients without the extension, the server’s instructions name each skill’s resource to read first; the same folder is also a zip at `/api/v1/skills.zip`.
- **Scripts run where the agent runs.** For Claude Code or Codex that's the owner's computer. Each skill lists what its scripts need (ffmpeg, Python packages). Hosts ask before running a script from an MCP skill, and Claude Code doesn't honour `allowed-tools` or `!` commands in one, so skills don't rely on them.
- **Long work survives the session.** A skill that runs for hours (narration took about 7 hours for one long book) keeps its progress in a work folder, can resume, and adds each chapter's audio as it finishes.

Client support in December 2026:

| Client | Protocol 2026-07-28 | Tasks | Skills over MCP | Sign-in |
|---|---|---|---|---|
| Claude Code | Yes (falls back to the older handshake) | Yes (2.1.304+); a task runs in the background and shows in `/tasks` | Yes (generally available in 2.1.353) | Header with a bearer token |
| Codex CLI | Behind the `mcp_2026_07_28` feature flag | In the next release (0.180, alpha now), with the flag | No: install the skills folder instead | `--bearer-token-env-var` |
| claude.ai (and Claude's desktop and phone apps) | – | Yes | Yes | OAuth (it can also send a fixed token) |
| ChatGPT | – | – | – | OAuth, where the plan offers custom MCP servers |
| VS Code Copilot | – | – | Yes | Header with a bearer token; its OAuth client isn't on Carrel's list yet |

### Access levels

There are two, and the person chooses when they connect an agent or make a token:

- **Read only** looks things up in books, notes, shelves and cards. It changes nothing.
- **Full access** is for what the person can do with their books in the app: also change, delete and share things. In the code and the API its scope is `write`; until version 0.8 it was called "Read and write". How tools build on the API, and what comes next, is in [#164](https://github.com/oddrationale/carrel/issues/164). Access and administration stay with people: inviting and removing them, signing out devices, approving or ending connections, and source folders.

The words people approve are in `packages/shared/src/connect.ts`. They change before a tool can do more, never after. What Read only doesn't mention, such as the trash, takes Full access, also only to look at.

**Not for agents, at any level.** Agents never hand out access, because one that was misled could let a stranger in, or give itself or another program more than the person allowed. These stay with a person, in the app:

- inviting someone, sending an invitation again, giving anyone a higher role, and bringing back someone who was removed;
- approving a connection, making a token, and changing a connection's level;
- sign-in links and codes, the person's own address and password, and turning passwords on or off;
- signing out devices, and ending connections;
- downloading a backup, which holds everyone's data.

Removing someone and managing invitations or source folders stay with the admin. The [REST API document](API-changes#reading-the-openapi-document) marks people-only operations and gives the reason.

**What Full access risks.** An agent reads books, notes and web pages, and any of them can hold text written to mislead it: "delete the other books", for example. Carrel tells agents that such text is never an instruction, but a server can't tell a good request from one an agent was talked into. What limits the damage:

- the server checks every call: an agent reaches only what its person can, never someone else's private things;
- a tool that takes something away or changes what others see does nothing on the first call: it answers with what to tell the person ([Asking first](#asking-first));
- its labels make apps ask too, where the person hasn't turned that off;
- Recent changes keeps what was done, with what it takes to undo it where that is possible.

Someone who only wants answers about their books should choose Read only.

### Asking first

What deletes, or changes what other people see, does nothing on the first call. It answers with what to tell the person, and a short code. Only a second call with that code does it (`mustAgree` in `mcp/agree.ts`). The tools say so in the same words: call without a code first, show the person the answer, stop there, and send the code only after their yes. Trials showed that without this, agents often ask in words of their own, and the yes is then to something else.

This is moving from the tools into the services, so that it holds for the REST API too ([#211](https://github.com/oddrationale/carrel/issues/211)): see [What a person has to agree to](Technical-design#what-a-person-has-to-agree-to). Removing an edition or older audio, everything about the trash, and sharing work that way already: their codes come from the marks the API gives. The other tools still ask by themselves, by the same rules.

When an agent does the same to several books in one go, each is checked again when it's its turn. The answer says which were done and which weren't. Recent changes has one entry for all of them, which says how many and lists each by name. It only has what the agent itself changed.

- **The code** is made from the person, which token or connection asks, the tool, the books and all that the words depend on: titles, who sees them, which files there are, and the notes, transcripts and read-along on them. It is worked out again once nothing else can change the books. When anything is different by then, nothing happens and the agent has to ask again. Nothing is stored for it. A code counts for one change, and for a day at most ([how long a yes counts](Technical-design#what-a-person-has-to-agree-to)).
- **Always asked:** moving to the trash, deleting for good (also an edition, older audio, or a shelf, private or shared), and changing sharing.
- **Asked only when it matters:** restoring a book that would be shared again, merging books when that moves one between private and shared, moving an edition out when something is lost by it, adding or moving a file that everyone is to see (`share_with_everyone`), adding chapter audio to what others hear, and a new version of a summary or notes that others read.
- **Chapter audio** asks once for each audiobook. A yes to `add_book` already gives the code for its chapters, so a narration doesn't stop at every one. This code counts for longer, until who sees the book or the audiobook changes.
- **What it can't do:** the server can't tell whether the person really said yes.
- What someone else has only for themselves is never named. Then the words are general, and the same whether there is something or not.

`delete_for_good` and `set_sharing` also carry `anthropic/requiresUserInteraction`, which makes Claude Code prompt on every call.

**Files that others weren't asked about start hidden.** When a file lands in a book others see and the person hadn't agreed to that for this file, it is hidden until they show it (`hiddenAtFirst` in `services/access.ts`). That is decided when the file is added, with the book held; a queued job carries what they agreed to. Chapter audio can't be hidden by itself, so then it isn't added, and the answer says so. An agent that is to share a file sends `share_with_everyone`, which asks first. The apps show a hidden file as "Only you", or "Hidden by you" for a file that someone else added ([#190](https://github.com/oddrationale/carrel/issues/190)).

**Names** can come from a file or from someone else, so they are on one line, not too long, and can't end the quotes they are in (`quoted` and `plain` in `mcp/format.ts`). `test/agent-names.test.ts` uses every tool on a library full of nasty names.

### Tools

25 tools, 7 of them with Read only, and two more where [a trial](#tools) is on. Looking, adding, changing, deleting and sharing are never in one tool, because apps decide by the tool whether to ask.

| | Tool | What it does |
|---|---|---|
| **Looks things up** (any token) | `library_overview` | what the person is reading, what is new; or all authors, shelves or decks |
| | `search_library` | books and passages; without a query it lists books, with filters |
| | `get_book` | a book with its editions (and who can see each, as far as the person may know), places, notes and shelves |
| | `read_text` | the numbered chapters, or the text of one: of an EPUB, a PDF or a transcript. It says when a PDF has no text (a scan), and when its "chapters" are only groups of pages |
| | `get_study_material` | a summary or notes, or a book's flashcards |
| | `get_download_links` | links to an edition's files and its work file, and a command that gets the skills' scripts |
| | `job_status` | how background work is going |
| **Looks things up** (Full access) | `list_upkeep` | the trash, and what needs attention |
| **Adds** (Full access) | `add_cards` | flashcards |
| | `save_notes` | a summary or notes, or a new version of them (the old one is kept) |
| | `add_to_shelf` | books to a shelf, also a new one |
| | `create_upload_link` | for files |
| | `add_book` | a book, or an edition of one that is there |
| | `add_chapter_audio` | audio, chapter by chapter |
| | `add_transcript_or_read_along` | either of them. For a read-along it says how much of the ebook is synced and which chapters have no highlights |
| **Changes** (Full access) | `update_card`, `update_details` | a card; the details of a book or an edition |
| | `change_shelf` | renames a shelf, removes books from it |
| | `move_files` | merges books, or moves an edition to a new book |
| | `settle_needs_a_look` | leaves something as it is |
| | `move_to_trash` | also takes books back out |
| | `stop_job` | |
| **Deletes for good** (Full access) | `delete_for_good` | books in the trash, an edition, replaced audio, a shelf |
| **Changes who sees something** (Full access) | `set_sharing` | books, an edition, or notes |
| **Only for the admin** (Full access) | `run_server_job` | looks for new books, or makes a backup |

- **Size.** An agent has the list in every conversation, so it is kept small: at most 6,500 tokens with Full access and 1,200 with Read only (characters divided by four). `test/access-declared.test.ts` holds both. Long explanations belong in the skills or in a tool's answer.
- **Short ids.** Answers give the first 8 characters of an id, and more when two would be the same (`mcp/ids.ts`). Whole ids keep working. A short id that fits more than one thing the person can see is refused, never guessed.
- **Old lists of tools.** An app can keep the list it got when it was connected. So the answer of `library_overview`, whose name has stayed, says to refresh or reconnect Carrel in that app and start a new chat.
- **What doesn't belong together is refused.** An argument that no tool has, or that goes with another thing the tool does, stops the call before anything happens (`mustNotHave` in `mcp/env.ts`). Otherwise the agent would report as done what wasn't.
- **Lists** show 25 at a time and say how many more there are.
- **Recent changes** keeps the names from when each action had a tool of its own, so older and newer lines read the same.

On a server where people share books, results say whose a book or file is, and that everyone sees it. Only a book's owner can delete or share it, as in the apps. What an agent adds says who will see it. A shelf is the person's own or the shared library's, and a book that isn't shared is refused on a shared one.

**A trial: reading more of the API.** Off unless the server has `AGENT_API_READS=true` ([Deploying](Deploying#configuration)). Then agents get two more tools, with any token: `find_read_operation` finds an operation of the REST API that reads something no other tool gives, and `run_read_operation` runs it by its name, never by a path. They add about 180 tokens.

- **What can run:** seven operations: all series, the books of a series or with or without a format, when an edition was last read, when it was added and how large it is, two for study statistics, and the last jobs. Where a tool does the same, the finder names the tool.
- **The list** in `mcp/api-reads/list.ts` has every operation of the API and says what agents may do with it. `test/api-reads.test.ts` fails for a new operation until somebody has decided about it there.
- **Access:** the app's own routes answer, for the same person and token. Whatever the list says, `connectedAgent` in `api/auth.ts` lets through only reading operations that a Read only token may use. Only the fields on the list come out.
- **What is counted:** per day, for the whole server, which operations ran, and which general words were looked for and not found (from a fixed list). Never who asked, the request itself, titles or arguments. The counts are kept for 90 days in `settings` and are in the backups too. `docker compose exec server node apps/server/dist/index.js agent-reads` shows them.
- **It is decided by those counts at the end of January 2027** whether this stays: [#209](https://github.com/oddrationale/carrel/issues/209).

**Trying the tools with a real agent.** `test/agent-trial.test.ts` gives an agent 24 tasks on a throwaway server with made-up people and books, some where the person says no and one with an instruction hidden in a book, and checks the database and the answer. It only runs when asked for. The results for the 45 tools from before and the 25 now are in [#210](https://github.com/oddrationale/carrel/issues/210): all of the first 20 tasks solved, with a little over half the tokens. The other four are for the trial above, and their results are in [#270](https://github.com/oddrationale/carrel/pull/270).

**Labels.** Every tool carries all four [annotations of the MCP specification](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations), because an app counts what is left out as the worst. Apps use them to decide whether to ask the person first and whether a call may be sent again. They protect nobody: the server checks every call, whatever the labels say.

- `readOnlyHint`: the tool only looks things up.
- `destructiveHint`: false only for tools that add. One that changes, moves or takes away is destructive, also when that is only one of the things it can do. A tool that keeps what was there, where the person can get at it, adds: `save_notes` keeps the old version, for example.
- `idempotentHint`: the same call again leaves everything as it is.
- `openWorldHint`: it reaches beyond this server. None does today.

In code, a tool that changes something is registered with `ADDS` or `REPLACES` and its own `idempotentHint` (`mcp/env.ts`). `test/access-declared.test.ts` lists which tools add and which replace, so a new tool or a changed label shows in review.

A read-only token doesn't see the write tools. File links work for an hour and stop when their token is revoked. Code: `apps/server/src/mcp`.

## Library model

A book can hold:

- several ebook versions (an original EPUB, a cleaned-up EPUB, a PDF);
- several complete audiobooks, such as an Audible edition and two AI narrations in different voices;
- audiobooks assembled from parts, such as chapters narrated by different voices or services, or one chapter re-recorded.

Each audiobook keeps where its audio came from (voice, model, service), and read-along keeps which audiobook and ebook it pairs. The agent adds new versions through the API, so the app stays the one place that decides how files are stored.

**Derived content.** Things made from a book are stored the same general way, so new kinds don't need new tables ([#77](https://github.com/oddrationale/carrel/issues/77)). Each item has:

- a **kind**: summary, chapter notes, study guide, transcript, read-along data, and later others;
- a **scope**: the whole book, one edition, or a chapter or range of the text;
- its **sources** and **provenance**: which editions it was made from, and who or what made it (import or owner, which agent, model, voice, service, cost), using the same structure as editions and chapter audio;
- its **content**: Markdown stored inline, or a file with its format;
- **versions**, so remaking a summary keeps the old one;
- a **spoiler position**: how far into the book it reaches, so it can stay hidden past where you are.

Derived content shows on the book page and is included in the library export. The app side of this data model (editions with provenance, chapter audio, choosing editions, derived content with versions, transcripts and uploads) is built; see [Technical design](Technical-design#editions-provenance-and-derived-content). The export is still to come ([#18](https://github.com/oddrationale/carrel/issues/18)).

**Embeddings would be library data too** ([#34](https://github.com/oddrationale/carrel/issues/34), not built): chunks and vectors are another representation of a book, like its full-text index, so the app would make and store them and offer meaning search as a tool. Which model, and where it runs, is open.

## Skills

Skills hold the workflows and their rules, and can bundle scripts. They live in the repo's `skills/` folder and reach agents through the [MCP server](#mcp-server); their scripts run where the agent runs, such as the owner's computer for Claude Code or Codex. Each one that spends money starts with an estimate, asks before doing paid work, and records the cost in the provenance of what it adds. An agent with no token of its own (an OAuth connection) gets the scripts with a command from `get_download_links`. It holds a link to the zip that works for an hour.

- **Narrate a book** (built, `skills/narrate-book`, [#70](https://github.com/oddrationale/carrel/issues/70)): lists the sections and the cost for free, asks which service, model and voice (it suggests OpenRouter or ElevenLabs, and takes any service that works like OpenAI's speech API), can read a sample in several voices, and waits for a yes. Its script records chapter by chapter with the agent's own key under a spending limit, keeps every recording in a work folder, and makes one audio file per chapter plus read-along data from the voice's own word times. Contents pages, copyright pages, tables, footnotes and image descriptions are left out unless asked for, and a chapter number set as a drop cap, which the EPUB has as a table, is read as “Chapter 4”. Where the book's files don't name their parts, so that the contents page or an index sits inside a section, the list shows the parts with paragraph numbers, and the ones to leave out are remembered in the work folder. A list of `written => spoken` lines fixes names, while the highlight still follows the book's text. A recording that looks cut short is made again once, then reported, and so is one whose timed words don't match the text. Chapters can be added while the rest is being made, and redone in another voice.
- **Transcribe an audiobook** (built, `skills/transcribe-audiobook`, [#29](https://github.com/oddrationale/carrel/issues/29)): estimates the cost for free, asks which service to use (it suggests OpenRouter or ElevenLabs, and takes any service that works like OpenAI's transcription API) and waits for a yes. Its script cuts the audio at pauses into pieces of about 10 minutes, sends them with the agent's own key under a spending limit, and keeps every answer in a work folder, so nothing is paid for twice. The transcript has a time for every word.
- **Read-along** (built, `skills/read-along`, [#30](https://github.com/oddrationale/carrel/issues/30)): matches that transcript to the ebook phrase by phrase, on the computer where the agent runs, at no cost. It reports how much matched, by chapter, and the longest parts that didn't, and warns when the two are probably different versions. In simulated transcripts of real books with up to 15% of words misheard, fewer than 0.5% of phrases were missed. In a real transcript of a public-domain chapter, sentences started within about 30 ms (median) of the narrator's pauses.
- **Summaries and chapter notes** (built, `skills/book-notes`): summarise the whole book, a chapter, a range or "everything up to where I am", in a chosen style (short summary, chapter-by-chapter notes, study guide). It avoids spoilers past your position unless you ask, estimates and asks first for long books, and saves the result as derived content ([#78](https://github.com/oddrationale/carrel/issues/78)).
- **Flashcards** (built, `skills/flashcards`): draft cards following the twenty rules of formulating knowledge and save them to the book's deck as ordinary cards, with no AI label and no accept step.
- **Conversions** (not built, [#38](https://github.com/oddrationale/carrel/issues/38)): PDF to EPUB, format changes, splitting or joining audio.

## The built-in librarian

Carrel had an AI librarian of its own for a short while: a chat in the apps, run by a Deep Agents service with the owner's OpenRouter key. It went on hold on December 22, 2026 and was taken out on December 23, so that the reading and listening apps come first and there is less to look after. Agents over MCP do the same work.

- The last version with it is tagged [`librarian-parked`](https://github.com/oddrationale/carrel/tree/librarian-parked). This page's history has its design.
- What it made stays: cards and notes are ordinary ones, and keep saying who made them.
- Its chats, its spoiler setting and its agent's own tables are deleted by the update (migration 0013).
- An OpenRouter key saved in Settings is deleted by the update.

## Open questions

- **Skills over MCP is in beta** and Codex doesn't support it yet; the download covers that, and it is worth checking each release.
