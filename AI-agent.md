# AI agent

The design for Carrel's AI: a separate agent that uses the library app as a tool. Decided in December 2026, not built yet. It replaces the AI parts of [Technical design](Technical-design#ai-layer) (the built-in librarian and the AI workflows) and, once built, the narration and read-along pipeline described in [Narration and read-along](Narration-and-read-along). Work is tracked in [GitHub issues](https://github.com/oddrationale/carrel/issues).

## The idea

Carrel splits into two layers.

**The library app manages your library and nothing else.** It imports, stores and organizes books and every file that belongs to them; it reads, plays and keeps your places; it makes, reviews and manages flashcards; it searches. It has no AI features of its own, with one kind of exception: representations of a book that the library itself keeps, such as embeddings for meaning search (see [Library model](#library-model)).

**The agent is a layer on top.** It is Carrel's AI librarian: a LangChain deep agent that acts on your behalf through the app's API, with:

- its own **memory** for each user;
- its own **sandbox** for each user, with tools for audio and ebooks (ffmpeg, ebook conversion and so on) and access to that user's library files;
- **skills** for the bigger workflows: narration, read-along sync, flashcards, conversions.

Because it combines tools rather than running fixed features, it can take on open-ended requests: "make flashcards from chapter 3", "narrate this book in George", "re-record chapters 4 and 9 with another voice", "turn this PDF into an EPUB". Whatever it makes goes back into the library as new files or new versions; originals are never touched.

## Decisions

| Question | Decision |
|---|---|
| Who does AI work | Only the agent. The app does none. |
| How AI appears in the app | Turning AI on in Settings shows the chat. It can also show buttons such as **Make an audiobook**, but a button only opens a new chat thread with a prepared prompt; everything after that happens in the chat. |
| How the agent acts | Through the same REST API as the apps, as the signed-in user, plus access to that user's library files in its sandbox. |
| Language and framework | TypeScript, on Deep Agents (JS), in this monorepo. |
| Where it runs | Self-hosted first, next to Carrel. LangSmith Managed Agents comes later as an optional backend. |
| Cost approval | Lives in the agent's skills and instructions: make an estimate, show it, ask, and only then start. Not enforced in code for now; the provider key's own spending cap is the backstop. |
| Spending | Still recorded and shown in the app, as an information-only dashboard. No monthly limit or job ceiling stops anything, for now. |
| Built-in pipelines | Removed. Narration, read-along sync and conversions become skills, and a skill can bundle scripts that run in the sandbox. |
| Embeddings | Made and stored by the app as library data. The embedder is pluggable: a local model running on the server is the default, and an API model is an option. Each vector records which model made it, because changing models means re-embedding. |
| Chat entry points | As in the reviewed design: the sparkle in the top bar on Library and Study, and **Ask Carrel** on the book page. The agent's default name is Carrel. |
| Sandbox | One locked-down Docker container per user. MicroVM sandboxes (Firecracker, libkrun) need `/dev/kvm`, which typical VPSes, including the reference server, don't have. gVisor (`runsc`) can add isolation without KVM. |

## Architecture

```mermaid
flowchart TB
  web["Web app"]
  android["Android app"]
  subgraph carrel["Carrel (library app)"]
    api["Server · REST API<br/>library, files, flashcards<br/>agent chat front door"]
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
  api <--> da
  da -->|"REST as the user"| api
  da --> sandbox
  sandbox -.-> files
  sandbox --> proxy --> ai
  api --> pg
  da --> pg
  api --> files
  worker --> files
```

- **The apps talk only to Carrel.** Chat goes to Carrel's API, which forwards it to the configured agent backend. The apps never hold an agent credential, and switching backends is a server setting.
- **The chat UI** uses `useStream` from `@langchain/react` with a custom transport: each run is a `POST` to Carrel that returns the graph's server-sent events. On Android it uses `expo/fetch` (see [Chat client](#chat-client)).
- **The agent calls Carrel as the user.** Each run gets a short-lived token scoped to that user, so the agent can do exactly what the user can do in the app, no more.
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

The managed profile sends library files to LangSmith, so it has to be something the owner turns on knowingly. The official Agent Server needs a paid licence to self-host, so the self-hosted profile doesn't use it: Carrel runs the graph itself and exposes the small chat API the `useStream` adapter needs.

### Chat client

Two options were researched in December 2026.

| | `useStream` with a custom transport | CopilotKit (AG-UI) |
|---|---|---|
| Backend | One Hono route that streams the graph's output (`FetchStreamTransport`) | Its runtime mounts in Hono, but reaching a TypeScript LangGraph agent without an Agent Server needs our own AG-UI adapter, including interrupts |
| Web | Official LangChain package | Good, with ready-made components |
| Android (Expo) | Not confirmed in React Native; needs a spike with `expo/fetch` | Has a React Native SDK, but no Expo example and open bugs with Expo's streaming `fetch` |
| Thread list | Ours to build | Ours to build too, unless we pay for CopilotKit Intelligence |
| Extra weight | None | A heavy runtime, telemetry on by default (can be turned off) |
| Managed backend later | Point it at the LangSmith deployment | Point it at the LangSmith deployment |
| Maturity | Stable | Very frequent releases, 2.0 in release candidates |

**Decision: `useStream`.** A spike ([#76](https://github.com/oddrationale/carrel/issues/76)) ran it in an Expo SDK 58 release build on the Android emulator against a Hono route. Tokens streamed as they arrived, `stop()` ended the run on the server, a 90-second run and a run with a 75-second silent gap both finished, and an approval interrupt round trip worked. CopilotKit stays a fallback.

What the spike showed the chat needs:

- **Thread ids from Carrel.** Hermes has no `crypto.randomUUID`, which `useStream` uses to name a new thread. Carrel creates threads and the app passes `threadId` to `submit`, so no native polyfill is needed.
- **Keep-alive events.** A reverse proxy may close a server-sent-events response that stays quiet too long, so the chat API sends a small event about every 15 seconds during long tool calls.
- **History and rejoining from Carrel.** A custom transport streams runs but doesn't load past messages. Carrel serves the thread list, the history and the state of a run still in progress, so the app can show it after coming back from the background.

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

Skills hold the workflows and their rules, and can bundle scripts that run in the sandbox. Each one that spends money starts with an estimate and asks before doing paid work.

- **Narration:** pick voices, estimate, ask, then run the skill's scripts: split the text, call text to speech chapter by chapter with word timings, assemble the audiobook with ffmpeg, and add it as a new audiobook version with read-along data. This replaces today's narration job.
- **Read-along sync:** align an existing audiobook with its ebook (transcribe if needed, then align).
- **Summaries and chapter notes:** summarise the whole book, a chapter, a range or "everything up to where I am", in a chosen style (short summary, chapter-by-chapter notes, study guide). It avoids spoilers past your position unless you ask, estimates and asks first for long books, and saves the result as derived content ([#78](https://github.com/oddrationale/carrel/issues/78)).
- **Flashcards:** draft cards following the twenty rules of formulating knowledge and save them to the book's deck as ordinary cards, with no AI label and no accept step.
- **Conversions:** PDF to EPUB, format changes, splitting or joining audio.

## What changes

- The built-in librarian (top-bar sparkle and **Ask Carrel** button), the narration job and the read-along job are replaced by the agent and its skills. The voice, estimate and spending APIs stay for older Android apps (API changes are additive) but stop being how AI work starts.
- Two rules change once this is built: "heavy jobs start only after you approve a cost ceiling" becomes "the agent asks before paid work", and spending becomes an information-only dashboard with no monthly limit or ceiling enforced. [Product overview](Product-overview#principles) and the repo's `AGENTS.md` get updated then.
- The MCP endpoint stays a separate surface for outside AI tools.

## Open questions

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
