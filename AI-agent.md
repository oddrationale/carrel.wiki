# AI agent

The design for Carrel's AI: agents that use the library app as a tool. Decided in December 2026. It replaces the AI parts of [Technical design](Technical-design#ai-layer) (the built-in librarian and the AI workflows) and the narration and read-along pipeline described in [Narration and read-along](Narration-and-read-along). Work is tracked in [GitHub issues](https://github.com/oddrationale/carrel/issues); the order is under [Plan](#plan).

**MCP first.** Every AI feature is first built and proven with an outside agent, such as Claude Code or Codex, connected to Carrel's [MCP server](#mcp-server). Carrel serves the tools, the skills and the long-running tasks; the outside agent brings the model, runs the skills and pays for its own AI work. The built-in librarian is built on the same MCP server and the same skills (decided on 2026-12-21); its first version is [built](#the-built-in-librarian).

> **The librarian is on hold** (2026-12-22). The reading and listening apps come first, so servers leave it out unless they set `LIBRARIAN=true`: its service doesn't run and the apps show nothing of it. The code, its tests and this design stay for when work on it resumes. See [Deploying → The librarian](Deploying#the-librarian-optional).

## The idea

Carrel splits into two layers.

**The library app manages your library and nothing else.** It imports, stores and organizes books and every file that belongs to them; it reads, plays and keeps your places; it makes, reviews and manages flashcards; it searches. It has no AI features of its own, with one kind of exception: representations of a book that the library itself keeps, such as embeddings for meaning search (see [Library model](#library-model)).

**Agents are a layer on top.** First an outside agent you already use (Claude Code, Codex), then Carrel's own AI librarian: a LangChain deep agent that acts on your behalf through the app's MCP server, with:

- its own **memory** for each user;
- its own **sandbox** for each user, with tools for audio and ebooks (ffmpeg, ebook conversion and so on) and access to that user's library files;
- **skills** for the bigger workflows: narration, read-along sync, flashcards, conversions.

Because it combines tools rather than running fixed features, it can take on open-ended requests: "make flashcards from chapter 3", "narrate this book in George", "re-record chapters 4 and 9 with another voice", "turn this PDF into an EPUB". Whatever it makes goes back into the library as new files or new versions; originals are never touched.

## Decisions

| Question | Decision |
|---|---|
| Who does AI work | Only agents: an outside agent connected over MCP, or the built-in librarian, which is off until the owner turns it on. The app itself does none. |
| Order | MCP first. Tools, skills and tasks are built for outside agents and tested with Claude Code and Codex; the built-in librarian comes after and reuses them. |
| MCP and the AI setting | The MCP server is not behind the AI setting. It makes no AI calls itself; it gives an outside agent access to the library, the skills and the tasks. Access needs a token the owner created. |
| Where paid work runs | On the agent's side, with the agent's own model and provider keys. Carrel never calls an AI provider for MCP work. Skills record what they spent in the provenance of what they add. |
| How AI appears in the app | Turning AI on in Settings shows the built-in librarian's chat (stage 4). It can also show buttons such as **Make an audiobook**, but a button only opens a new chat thread with a prepared prompt; everything after that happens in the chat. Until then the app shows what agents made (editions, summaries, notes, cards, with their provenance) and how to connect one. |
| How the agent acts | Through Carrel's MCP server, as the user who created its token. The built-in librarian uses the same server with a short-lived token, plus that user's library files in its sandbox. |
| Language and framework | TypeScript, on Deep Agents (JS), in this monorepo. |
| Where it runs | Self-hosted first, next to Carrel. LangSmith Managed Agents comes later as an optional backend. |
| Cost approval | Lives in the agent's skills and instructions: make an estimate, show it, ask, and only then start. Not enforced in code for now; the provider key's own spending cap is the backstop. |
| Spending | Recorded and shown in the app, as an information-only dashboard, from the costs skills write into provenance (and, later, the built-in librarian's own usage). No monthly limit or job ceiling stops anything, for now. |
| Built-in pipelines | Removed. The narration job went first, in stage 2, before its skill exists; narration comes back as a skill in stage 3. Read-along sync and conversions become skills too, and a skill can bundle scripts that run where the agent runs. |
| Embeddings | Made and stored by the app as library data. The embedder is pluggable: a local model running on the server is the default, and an API model is an option. Each vector records which model made it, because changing models means re-embedding. |
| Chat entry points | As in the reviewed design: the sparkle in the top bar on Library and Study, and **Ask Carrel** on the book page. The agent's default name is Carrel. |
| Sandbox | One locked-down Docker container per user. MicroVM sandboxes (Firecracker, libkrun) need `/dev/kvm`, which typical VPSes, including the reference server, don't have. gVisor (`runsc`) can add isolation without KVM. |

## Architecture

```mermaid
flowchart TB
  web["Web app"]
  android["Android app"]
  ext["Outside agent<br/>Claude Code, Codex<br/>runs skills on its own machine"]
  subgraph carrel["Carrel (library app)"]
    api["Server · REST API and MCP<br/>library, files, flashcards<br/>tools · skills · tasks<br/>agent chat front door"]
    worker["Worker · import, scans"]
  end
  subgraph agent["Agent service (self-hosted profile)"]
    da["Deep agent (TypeScript)<br/>skills · memory · tools"]
    proxy["Egress proxy<br/>adds provider keys, allowlist"]
  end
  sandbox["Per-user sandbox<br/>Docker container, no keys<br/>ffmpeg, ebook tools<br/>library mounted read-only + scratch"]
  pg[("Postgres<br/>library data · agent threads and memory")]
  files[("Library files")]
  ai["AI providers (OpenRouter)"]
  web --> api
  android --> api
  ext -->|"MCP with an access token"| api
  api <--> da
  da -->|"MCP as the user"| api
  da --> sandbox
  sandbox -.-> files
  sandbox --> proxy --> ai
  api --> pg
  da --> pg
  api --> files
  worker --> files
```

- **The apps talk only to Carrel.** Chat goes to Carrel's API, which forwards it to the configured agent backend. The apps never hold an agent credential, and switching backends is a server setting.
- **The chat UI** is Carrel's own small client, shared by the web and Android apps (see [Chat client](#chat-client)). On Android it streams with `expo/fetch`.
- **Agents call Carrel as the user.** An outside agent uses an access token the owner created (read, or read and write). The built-in librarian gets a short-lived token for each run. Either way an agent can do what that user can do in the app, no more.
- **The sandbox never holds secrets.** Skill scripts that call a provider (text to speech, transcription) reach it through an egress proxy in the agent service that adds the key on the way out and allows only known hosts, the same approach as LangSmith's managed sandboxes. Everything else has no network.

### Runtime profiles

One agent definition, with the parts that differ by host supplied by a runtime profile (the pattern of LangChain's [design agent](https://github.com/langchain-ai/design-agent/blob/main/docs/architecture/README.md)).

| Part | Self-hosted (first) | LangSmith Managed Agents (later) |
|---|---|---|
| Agent definition | `createDeepAgent` | `define_deep_agent` (same parameters) |
| Threads | LangGraph checkpointer on Carrel's Postgres | LangSmith Agent Server |
| Memory | Store backend on Postgres, routed at `/memories/` | Context Hub memory layers |
| Sandbox | Docker container per user on the same host | LangSmith Sandboxes (deleted after 10 idle minutes) |
| Library files | Mounted read-only; new files written to scratch, then added through the API | Downloaded from and uploaded to Carrel's API, so files leave your server |
| How Carrel reaches it | Internal service on the Compose network | Agent Server API in "backend identity" mode (Carrel passes the user's id) |

The managed profile sends library files to LangSmith, so it has to be something the owner turns on knowingly. The official Agent Server needs a paid licence to self-host, so the self-hosted profile doesn't use it: Carrel runs the graph itself and serves its own chat API.

### Chat client

**Decision: Carrel's own client** (`ChatSession` in `packages/client/src/chat.ts`, about 300 lines), changed from `useStream` on 2026-12-21 while building it. Carrel's server owns the conversation: it stores the messages, keeps writing the reply when the app is closed, and lets any device follow it. `useStream` with a custom transport streams one run but doesn't load a conversation or rejoin a run, so those parts were ours to write either way, and what was left didn't justify a large dependency in both apps. The server still streams in the format `useStream` reads (`metadata`, `values`, `messages`, `custom`, `error`), so going back stays possible.

The research that came first, from December 2026:

| | `useStream` with a custom transport | CopilotKit (AG-UI) |
|---|---|---|
| Backend | One Hono route that streams the graph's output (`FetchStreamTransport`) | Its runtime mounts in Hono, but reaching a TypeScript LangGraph agent without an Agent Server needs our own AG-UI adapter, including interrupts |
| Web | Official LangChain package | Good, with ready-made components |
| Android (Expo) | Not confirmed in React Native; needs a spike with `expo/fetch` | Has a React Native SDK, but no Expo example and open bugs with Expo's streaming `fetch` |
| Thread list | Ours to build | Ours to build too, unless we pay for CopilotKit Intelligence |
| Extra weight | None | A heavy runtime, telemetry on by default (can be turned off) |
| Managed backend later | Point it at the LangSmith deployment | Point it at the LangSmith deployment |
| Maturity | Stable | Very frequent releases, 2.0 in release candidates |

**The first decision was `useStream`.** A spike ([#76](https://github.com/oddrationale/carrel/issues/76)) ran it in an Expo SDK 58 release build on the Android emulator against a Hono route. Tokens streamed as they arrived, `stop()` ended the run on the server, a 90-second run and a run with a 75-second silent gap both finished, and an approval interrupt round trip worked. CopilotKit stays a fallback.

What the spike showed the chat needs, and what was built:

- **Thread ids from Carrel.** Hermes has no `crypto.randomUUID`, which `useStream` uses to name a new thread. Carrel creates threads and the app passes `threadId` to `submit`, so no native polyfill is needed.
- **Keep-alive events.** A reverse proxy may close a server-sent-events response that stays quiet too long, so the chat API sends a small event about every 15 seconds during long tool calls.
- **History and rejoining from Carrel.** A custom transport streams runs but doesn't load past messages. Carrel serves the thread list, the history and the state of a run still in progress, so the app can show it after coming back from the background.

## The built-in librarian

The first version is built (stage 4, December 2026), on the web and Android. It is off until the owner adds an OpenRouter key and turns it on in Settings → Librarian.

- **Service.** `apps/agent` holds the deep agent and a small HTTP service. It ships in the server image and runs as the role `agent` (the `agent` service in the Compose file); the role `all` starts it in the same process. It has no access to the library's files and keeps no keys: the server sends the provider key and a token with each run. Both sides derive the key they talk with from `SESSION_SECRET`.
- **State.** The agent's checkpoints and memory live in Carrel's Postgres, in the schema `agent`. What the apps show (`chats`, `chat_messages`) is Carrel's own data in the main schema.
- **Runs.** The server starts a run and stores the reply as it arrives, so it goes on when the app is closed. One run at a time in a chat, 15 minutes at most, and it can be stopped. After a restart, a reply that was being written is marked stopped and can be asked for again.
- **Acting as the user.** Each run gets its own MCP token, kept only in the server's memory and dropped when the run ends. It never appears under Connections. What the librarian adds records its provenance with its name and model.
- **What it can do.** Everything the MCP server offers, except what needs files or a computer: the skills with scripts (narration, transcription, read-along) wait for the sandbox. Flashcards, notes and shelves are added right away. Changing a book's details, an edition or existing notes, moving books into another book or taking an edition out, taking books off a shelf and backing up show a card first: **Go ahead** or **Don't**.
- **Spoilers.** In a book chat the server itself cuts what the reading tools return at the furthest place read or listened to, so it doesn't depend on the model behaving. The librarian asks before it looks further, and then says so in the call (`past_place`). On by default, except for books whose tags say non-fiction; the owner can switch it per book from the chat's header.
- **Citations.** Every passage a tool returns carries a code. The model cites with a link such as `[Chapter 3, paragraph 12](cite:1a2b3c4d-7-12)`; the server turns the code into a place in the ebook, or a time in the audiobook, and finds the quoted words to underline. Opening a citation or a search hit doesn't move the reading place until you've read on for about a hundredth of the book.
- **Memory.** One text per user that the agent keeps up to date. Settings → Librarian → Memory shows and clears it.
- **Models.** Any OpenRouter model that can call tools. The default is `anthropic/claude-sonnet-5.6`; Haiku 5.5 (cheaper) and Opus 5.6 (more careful) are suggested, and the picker shows each price. What a chat costs comes from OpenRouter's own usage figures and is shown for the month in Settings. The key's credit limit at OpenRouter is the backstop.

Not built yet: [the sandbox](https://github.com/oddrationale/carrel/issues/66) and [egress proxy](https://github.com/oddrationale/carrel/issues/67), [buttons that open a prepared chat](https://github.com/oddrationale/carrel/issues/72), [voice](https://github.com/oddrationale/carrel/issues/82), keys for other services and a separate model for subagents ([#36](https://github.com/oddrationale/carrel/issues/36)).

## MCP server

Carrel serves an MCP server at `/mcp` (Streamable HTTP) on the same domain as the apps. It is how agents use the library, outside agents and the built-in librarian alike.

- **SDK and protocol.** The official TypeScript SDK v2 (`@modelcontextprotocol/server`, `createMcpHandler`) mounted in Hono. One URL serves clients on the 2025 protocol versions (with the `initialize` handshake) and on 2026-07-28 (stateless, `server/discover`).
- **Sign-in.** OAuth is the main way in: the owner gives the agent the MCP address from Settings → Connections (web and Android) and nothing else. Claude (claude.ai, desktop and phone), ChatGPT, Claude Code and Codex then sign in: they send the owner to an approval page that shows who is asking, which account it gets and where the browser goes next, with a choice of read or read and write. The connection is then listed in Connections with its last use, and disconnected there. The page also lists what agents changed in the last 90 days. Access tokens stay for scripts, for agents that can’t sign in, and for servers without an https address: the owner makes one in the same place, named, read or read and write, and revocable. See [Technical design → OAuth](Technical-design#oauth-for-mcp-clients).
- **Not behind the AI setting.** The server makes no AI calls, so it works with AI off. What an outside agent spends on its model or on text to speech is its own; skills record it in provenance so the spending dashboard can show it.
- **Tools.** Read: search (catalog, full text, transcripts, later meaning search), a book with its editions, places and how far you are, chapter and passage text with citations (never a whole book in one call), transcripts, summaries and notes, decks and cards. Write (read-and-write tokens): flashcards, shelves, summaries and notes with versions, edition settings, and adding files. Removing books or editions isn't offered. The list is under [Tools](#tools).
- **Files go around the tool calls.** A tool returns a short-lived download link (an EPUB, an audiobook's tracks, or an edition's work file: one JSON file for scripts) or an upload link. The agent transfers the file with its own HTTP client, then calls a tool such as "add edition", "add chapter audio", "add read-along" or "add transcript" with the upload id (the two-step upload from [#58](https://github.com/oddrationale/carrel/issues/58)).
- **Tasks** (the `io.modelcontextprotocol/tasks` extension). Server work that can take minutes, such as adding a large audiobook, a library scan, a backup, and later building embeddings or an export, returns a task the client polls, when the client declared the extension. Tasks are Carrel jobs, so they also show in the apps and survive a restart. Other clients get an ordinary result: the tool starts the job, returns its id, and a job-status tool reports on it. Calls without a task send progress and stay well under five minutes, Codex's default tool timeout.
- **Skills** (the `io.modelcontextprotocol/skills` extension). The repo's `skills/` folder holds each skill in the [Agent Skills](https://agentskills.io) format (`SKILL.md`, references, scripts) and ships in the server image. The server lists every file with its SHA-256 digest. For clients without the extension, the server’s instructions name each skill’s resource to read first; the same folder is also a zip at `/api/v1/skills.zip`.
- **Scripts run where the agent runs.** For Claude Code or Codex that's the owner's computer; for the built-in librarian, its sandbox. Each skill lists what its scripts need (ffmpeg, Python packages). Hosts ask before running a script from an MCP skill, and Claude Code doesn't honour `allowed-tools` or `!` commands in one, so skills don't rely on them.
- **Long work survives the session.** A skill that runs for hours (narration took about 7 hours for one long book) keeps its progress in a work folder, can resume, and adds each chapter's audio as it finishes.

Client support in December 2026:

| Client | Protocol 2026-07-28 | Tasks | Skills over MCP | Sign-in |
|---|---|---|---|---|
| Claude Code | Yes (falls back to the older handshake) | Yes (2.1.304+); a task runs in the background and shows in `/tasks` | Yes (generally available in 2.1.353) | Header with a bearer token |
| Codex CLI | Behind the `mcp_2026_07_28` feature flag | In the next release (0.180, alpha now), with the flag | No: install the skills folder instead | `--bearer-token-env-var` |
| claude.ai (and Claude's desktop and phone apps) | – | Yes | Yes | OAuth (it can also send a fixed token) |
| ChatGPT | – | – | – | OAuth, where the plan offers custom MCP servers |
| VS Code Copilot | – | – | Yes | Header with a bearer token; its OAuth client isn't on Carrel's list yet |

### Tools

| Token | Tools |
|---|---|
| Any | `library_overview`, `list_books`, `list_authors`, `get_book`, `get_contents`, `read_text`, `search_library`, `get_notes`, `list_shelves`, `list_decks`, `get_deck`, `get_download_links`, `job_status` |
| Read and write | `add_cards`, `update_card`, `create_shelf`, `add_to_shelf`, `remove_from_shelf`, `save_notes`, `update_notes`, `update_edition`, `update_book`, `move_into_book`, `separate_edition`, `create_upload_link`, `add_book`, `add_edition`, `add_chapter_audio`, `add_read_along`, `add_transcript`, `scan_library`, `back_up` |

A read-only token doesn't see the write tools. File links work for an hour and stop when their token is revoked. Code: `apps/server/src/mcp`.

## Plan

Each stage ends with something the owner can use. Issue numbers link to GitHub.

1. **Library model** ([#56](https://github.com/oddrationale/carrel/issues/56)). Built: editions with provenance, chapter audio, choosing editions, removing editions, derived content with versions, read-along and transcripts as library data, uploads. Still open: EPUB 3 media overlays ([#31](https://github.com/oddrationale/carrel/issues/31)) and meaning search ([#34](https://github.com/oddrationale/carrel/issues/34)).
2. **MCP server and the first skills** ([#84](https://github.com/oddrationale/carrel/issues/84)). Built: access tokens and Settings → Connections ([#85](https://github.com/oddrationale/carrel/issues/85)); the MCP server ([#23](https://github.com/oddrationale/carrel/issues/23)) with read tools, then write tools ([#65](https://github.com/oddrationale/carrel/issues/65), [#35](https://github.com/oddrationale/carrel/issues/35)) and file tools ([#69](https://github.com/oddrationale/carrel/issues/69)); tasks ([#86](https://github.com/oddrationale/carrel/issues/86)); skills served over MCP with the download fallback ([#87](https://github.com/oddrationale/carrel/issues/87)); removing the built-in narration job ([#73](https://github.com/oddrationale/carrel/issues/73)); the flashcards ([#33](https://github.com/oddrationale/carrel/issues/33)) and summaries and chapter notes ([#78](https://github.com/oddrationale/carrel/issues/78)) skills. *Gate:* from both Claude Code and Codex, make flashcards and chapter notes for a book, and see them in the apps. Passed on 2026-12-21 with Claude Code 2.1.348 and Codex 0.178.0 against a test library, on the web and Android.
3. **Audio skills over MCP.** Built: the transcription, read-along and narration skills, and the work files their scripts use. Next: the spending dashboard. Transcription ([#29](https://github.com/oddrationale/carrel/issues/29)), read-along sync ([#30](https://github.com/oddrationale/carrel/issues/30)) and narration ([#70](https://github.com/oddrationale/carrel/issues/70)) as skills with scripts, and the spending dashboard ([#74](https://github.com/oddrationale/carrel/issues/74)). Meaning search ([#34](https://github.com/oddrationale/carrel/issues/34)) can run alongside. *Gate:* an audiobook narrated and synced entirely through Claude Code, and read-along working on books owned in both forms.
4. **The built-in librarian** ([#28](https://github.com/oddrationale/carrel/issues/28)). [Built](#the-built-in-librarian): the agent service on the same MCP server and skills ([#62](https://github.com/oddrationale/carrel/issues/62)), the chat API ([#63](https://github.com/oddrationale/carrel/issues/63)) and chat ([#32](https://github.com/oddrationale/carrel/issues/32)), memory ([#68](https://github.com/oddrationale/carrel/issues/68)), and the key and model settings (part of [#36](https://github.com/oddrationale/carrel/issues/36)). Next: the sandbox and egress proxy ([#66](https://github.com/oddrationale/carrel/issues/66), [#67](https://github.com/oddrationale/carrel/issues/67)), AI buttons ([#72](https://github.com/oddrationale/carrel/issues/72)), then voice ([#82](https://github.com/oddrationale/carrel/issues/82), [#83](https://github.com/oddrationale/carrel/issues/83)) and the managed profile ([#75](https://github.com/oddrationale/carrel/issues/75)). The AI setting and the provider key come back to the app here, for the built-in librarian.

**Settings.** Settings has **Librarian** (the switch, the key, the model, the name, the memory) and **Agents → Connections** (the MCP address, connected apps, access tokens, recent changes by agents). The settings, voice and narration endpoints of the old narration job keep answering for installed Android apps ([API changes](API-changes#narration-and-read-along)).

## Library model

The agent design needs a richer library model, which is worth doing on its own. A book can hold:

- several ebook versions (an original EPUB, a cleaned-up EPUB, a PDF);
- several complete audiobooks, such as an Audible edition and two AI narrations in different voices;
- audiobooks assembled from parts, such as chapters narrated by different voices or services, or one chapter re-recorded.

Each audiobook keeps where its audio came from (voice, model, service), and read-along keeps which audiobook and ebook it pairs. The agent adds new versions through the API, so the app stays the one place that decides how files are stored.

**Derived content.** Things made from a book are stored the same general way, so new kinds don't need new tables ([#77](https://github.com/oddrationale/carrel/issues/77)). Each item has:

- a **kind**: summary, chapter notes, study guide, transcript, read-along data, and later others;
- a **scope**: the whole book, one edition, or a chapter or range of the text;
- its **sources** and **provenance**: which editions it was made from, and who or what made it (import, owner or librarian; model, voice, service, cost), using the same structure as editions and chapter audio;
- its **content**: Markdown stored inline, or a file with its format;
- **versions**, so remaking a summary keeps the old one;
- a **spoiler position**: how far into the book it reaches, so it can stay hidden past where you are.

Derived content shows on the book page and is included in the library export. The app side of this data model (editions with provenance, chapter audio, choosing editions, derived content with versions, transcripts and uploads) is built; see [Technical design](Technical-design#editions-provenance-and-derived-content). The export is still to come ([#18](https://github.com/oddrationale/carrel/issues/18)).

**Embeddings are library data.** Chunks and vectors are another representation of a book, like its full-text index, so the app makes and stores them and offers vector and hybrid search. The agent uses that search as a tool. Whether the embedding model runs locally on the server or through a provider API is still open (see [Open questions](#open-questions)).

## Skills

Skills hold the workflows and their rules, and can bundle scripts. They live in the repo's `skills/` folder and reach agents through the [MCP server](#mcp-server); their scripts run where the agent runs (the owner's computer for Claude Code or Codex, the sandbox for the built-in librarian). Each one that spends money starts with an estimate, asks before doing paid work, and records the cost in the provenance of what it adds.

- **Narrate a book** (built, `skills/narrate-book`, [#70](https://github.com/oddrationale/carrel/issues/70)): lists the sections and the cost for free, asks which service and voice (it suggests OpenRouter or ElevenLabs, and takes any service that works like OpenAI's speech API), can read a sample in several voices, and waits for a yes. Its script records chapter by chapter with the agent's own key under a spending limit, keeps every recording in a work folder, and makes one audio file per chapter plus read-along data from the voice's own word times. Contents pages, copyright pages, tables, footnotes and image descriptions are left out unless asked for. A list of `written => spoken` lines fixes names, while the highlight still follows the book's text. A recording that looks cut short is made again once, then reported. Chapters can be added while the rest is being made, and redone in another voice.
- **Transcribe an audiobook** (built, `skills/transcribe-audiobook`, [#29](https://github.com/oddrationale/carrel/issues/29)): estimates the cost for free, asks which service to use (it suggests OpenRouter or ElevenLabs, and takes any service that works like OpenAI's transcription API) and waits for a yes. Its script cuts the audio at pauses into pieces of about 10 minutes, sends them with the agent's own key under a spending limit, and keeps every answer in a work folder, so nothing is paid for twice. The transcript has a time for every word.
- **Read-along** (built, `skills/read-along`, [#30](https://github.com/oddrationale/carrel/issues/30)): matches that transcript to the ebook phrase by phrase, on the computer where the agent runs, at no cost. It reports how much matched, by chapter, and the longest parts that didn't, and warns when the two are probably different versions. In simulated transcripts of real books with up to 15% of words misheard, fewer than 0.5% of phrases were missed. In a real transcript of a public-domain chapter, sentences started within about 30 ms (median) of the narrator's pauses.
- **Summaries and chapter notes** (built, `skills/book-notes`): summarise the whole book, a chapter, a range or "everything up to where I am", in a chosen style (short summary, chapter-by-chapter notes, study guide). It avoids spoilers past your position unless you ask, estimates and asks first for long books, and saves the result as derived content ([#78](https://github.com/oddrationale/carrel/issues/78)).
- **Flashcards** (built, `skills/flashcards`): draft cards following the twenty rules of formulating knowledge and save them to the book's deck as ordinary cards, with no AI label and no accept step.
- **Conversions:** PDF to EPUB, format changes, splitting or joining audio.

## What changes

- The narration job and its screens (Make an audiobook, the cost approval sheet, the job card) were removed in stage 2. Existing narrated editions and their read-along keep working. The voice, estimate and spending APIs keep answering for older Android apps (API changes are additive) but no longer start anything.
- The built-in librarian (top-bar sparkle and **Ask Carrel** button) is an agent on the MCP server.
- Two rules change: "heavy jobs start only after you approve a cost ceiling" becomes "the agent asks before paid work", and spending becomes an information-only dashboard with no monthly limit or ceiling enforced. [Product overview](Product-overview#principles) and the repo's `AGENTS.md` are updated as these land.
- The MCP endpoint is no longer a side surface: it is how every agent, outside or built in, uses Carrel.

## Open questions

- **Skills over MCP is in beta** and Codex doesn't support it yet; the download fallback covers that, and it is worth checking each release.

- **Memory and CPU:** the reference server has 2 vCPUs and about 7 GB of RAM for Carrel, Postgres, the agent and sandboxes running ffmpeg. Sandboxes should start on demand and stop when idle.
- **Sandbox lifetime:** how long a user's container and scratch files live, and how big scratch may grow.
- **More than one user:** the design is per user from the start, but Carrel is single-user today.
- **Default local embedding model:** a spike on the reference server compares a few small local models (speed, RAM, search quality on real books) with one API model.

## Sources

- [LangSmith Managed Agents](https://www.langchain.com/blog/langsmith-managed-agents) (December 2026) and its [docs](https://docs.langchain.com/langsmith/python/managed-agents-overview)
- [Design agent](https://github.com/langchain-ai/design-agent), especially its architecture and self-hosting docs
- [Deep Agents for JavaScript](https://docs.langchain.com/oss/javascript/deepagents/overview): backends, sandboxes, skills, interrupts
- [`@langchain/react`](https://reference.langchain.com/javascript/langchain-react) (`useStream`) and its [custom transport](https://github.com/langchain-ai/langgraphjs/blob/main/libs/sdk-react/docs/custom-transport.md)
- [CopilotKit for React Native](https://docs.copilotkit.ai/react-native), [deep agents with AG-UI](https://docs.langchain.com/oss/javascript/deepagents/ag-ui) and [ag-ui #952](https://github.com/ag-ui-protocol/ag-ui/issues/952) (no in-process TypeScript LangGraph agent yet)
- [Standalone Agent Server](https://docs.langchain.com/langsmith/deploy-standalone-server) (licence requirement for self-hosting)
- [gVisor platforms](https://gvisor.dev/docs/architecture_guide/platforms/) (systrap needs no KVM)
