# Carrel

Carrel is a free, open-source (MIT), self-hosted library server for your ebooks and audiobooks: a Plex for books. It imports books from folders you choose, links the ebook and audiobook of the same title into one book, and gives you a reader, a player, read-along and spaced-repetition flashcards on the web and on Android, plus an MCP server so your own AI agent can use the library.

The code is at [github.com/oddrationale/carrel](https://github.com/oddrationale/carrel). Feature requests and bugs live in [GitHub Issues](https://github.com/oddrationale/carrel/issues), and the roadmap in [milestones](https://github.com/oddrationale/carrel/milestones).

## Using and running Carrel

- [Product overview](Product-overview): what Carrel is, its principles, what's built today and the full feature design.
- [Deploying](Deploying): run your own server with Docker Compose or Dokploy, and build and ship the Android app.

## Design

- The library views, shelf tools and per-item sharing are described in [Library redesign](Library-redesign): the web has them, Android is still to come.
- [Design decisions](Design-decisions): what the reviewed Android prototype decided about screens, copy and visual tokens.
- [Design assets](Design-assets): the design system, the prototype files and a gallery of every screen.

## Engineering

- The mobile queue, reading places and review rules are described in [Offline sync](Offline-sync).
- [Technical design](Technical-design): how Carrel is built: architecture, stack, data, API and versions, sign-in.
- [AI agent](AI-agent): how agents (Claude, ChatGPT, Claude Code, Codex) use the library through Carrel's MCP server, and the skills it offers them.
- [Development](Development): set up the toolchain with mise, run Carrel locally, test, and build the APK.
- [First build plan](First-build-plan): the historical spec for the first build, with its scope and API contract.
- [Narration and read-along](Narration-and-read-along): how read-along works, and what is left of the audiobooks Carrel narrated itself.
- [API changes](API-changes): API levels, what was added and removed since the first build plan, and the semantics worth knowing.
