# Carrel

Carrel is a free, open-source (MIT), self-hosted library server for your ebooks and audiobooks: a Plex for books. It imports books from folders you choose, links the ebook and audiobook of the same title into one book, and gives you a reader, a player, read-along and spaced-repetition flashcards on the web and on Android, plus an MCP server so your own AI agent can use the library.

The code is at [github.com/oddrationale/carrel](https://github.com/oddrationale/carrel). Feature requests and bugs live in [GitHub Issues](https://github.com/oddrationale/carrel/issues), and the roadmap in [milestones](https://github.com/oddrationale/carrel/milestones).

## Using and running Carrel

- [Product overview](Product-overview): what Carrel is, its principles, what's built today and the full feature design.
- [Deploying](Deploying): run your own server with Docker Compose or Dokploy, and build and ship the Android app.

## Design

- [Design decisions](Design-decisions): what the reviewed Android prototype decided about screens, copy and visual tokens.
- [Design assets](Design-assets): the design system, the prototype files and a gallery of every screen.

## Engineering

- [Technical design](Technical-design): architecture, stack, data model, AI layer, sync and deployment design.
- [AI agent](AI-agent): the AI design and plan: agents use the library through Carrel's MCP server, outside agents (Claude, ChatGPT, Claude Code, Codex) and the built-in librarian.
- [Development](Development): set up the toolchain with mise, run Carrel locally, test, and build the APK.
- [First build plan](First-build-plan): the historical spec for the first build, with its scope and API contract.
- [Narration and read-along](Narration-and-read-along): how read-along works, and the record of the narration job Carrel used to have.
- [API changes](API-changes): additions to the API since the first build plan, and the semantics worth knowing.
