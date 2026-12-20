# Deploying

How to run your own Carrel server with Docker Compose or Dokploy, and how to build and ship the Android app. Carrel is single-user: one server holds one owner's library.

Throughout this page, `carrel.example.com` stands for your domain and `your-server` for your server's SSH name. Replace both.

## What you need

- A Linux server with Docker and Docker Compose, or with [Dokploy](https://dokploy.com) installed (Dokploy brings Docker and a Traefik proxy).
- A domain or subdomain pointing at the server (a DNS A record), so Carrel can run over HTTPS. The Android app talks HTTPS only, except to an emulator or localhost.
- Enough disk for your books. A small server (2 vCPU, 4 GB RAM) is plenty for one person; storage is the real limit. Audiobooks average a few hundred megabytes each, so size the disk for your audiobook collection first.

## What runs

`docker-compose.yml` in the repository defines three services:

| Service | What it does |
|---|---|
| `postgres` | Postgres 17 with pgvector (`pgvector/pgvector:pg17`). Holds the catalog, progress, cards, search index and job queue. |
| `server` | The API, the web app and the reader bundle on port 3000. Runs database migrations on start. Health check: `GET /healthz`. |
| `worker` | Imports, scans and narration jobs. Same image as the server, started with the `worker` role. |

The image is built from the repository's `Dockerfile` (Node 24 with ffmpeg). There is no published image yet, so the first deploy builds it on the server.

Data lives in Docker volumes:

| Volume | Mounted at | Holds |
|---|---|---|
| `carrel-db` | `/var/lib/postgresql/data` | The database |
| `carrel-library` | `/data/library` | Carrel's own copy of every book, in readable `Author/Title [id]/` folders with a `book.json` each |
| `carrel-sources` (or a host folder) | `/data/sources` | The folders Carrel watches for new books |

No host port is published by default: a reverse proxy (Dokploy's Traefik, or your own) reaches the `server` container on port 3000.

## Configuration

Settings come from a `.env` file next to `docker-compose.yml` (Dokploy has an Environment tab for the same thing). Start from `.env.example`.

| Variable | Required | What it does |
|---|---|---|
| `PUBLIC_URL` | Yes | The address people use, e.g. `https://carrel.example.com`. An `https://` URL turns on Secure cookies and HSTS. |
| `SESSION_SECRET` | Yes | A long random string, e.g. from `openssl rand -hex 32`. Keep it stable: the OpenRouter key you save in Settings is encrypted with a key derived from it. |
| `POSTGRES_PASSWORD` | Yes | Database password. `POSTGRES_USER` and `POSTGRES_DB` default to `carrel`. |
| `SOURCES_PATH` | No | A host folder to watch for books, e.g. `/srv/carrel/sources`. A host path makes it a bind mount; without it, a named volume is used. |
| `TZ` | No | Time zone for "today" in study stats and the new-cards-a-day limit. Default `UTC`. |
| `WATCH_POLLING` | No | `true` if new files in the sources folder aren't noticed (network shares, some Docker setups). |
| `LOG_LEVEL` | No | `debug`, `info` (default), `warn` or `error`. |

Other settings the server reads (`SCAN_CRON`, default every 30 minutes; `AUTO_SOURCE`; `CORS_ORIGINS`; and more) are listed at the bottom of `.env.example`. To pass one that the compose file doesn't list, add it to the `environment` of both `server` and `worker` in a `docker-compose.override.yml`.

## Option 1: Docker Compose

On the server:

```sh
git clone https://github.com/oddrationale/carrel.git
cd carrel
cp .env.example .env     # then fill in PUBLIC_URL, SESSION_SECRET, POSTGRES_PASSWORD, SOURCES_PATH
docker compose up -d --build
```

Then put a reverse proxy with HTTPS in front of the `server` container's port 3000. Any proxy works (Caddy, Traefik, nginx). To reach Carrel directly on `http://localhost:3000`, for testing or for a proxy running on the host, copy `docker-compose.override.example.yml` to `docker-compose.override.yml`: it publishes port 3000 and shows how to bind-mount a local sources folder.

With Caddy on the host, for example, the whole proxy config is:

```
carrel.example.com {
	reverse_proxy localhost:3000
}
```

## Option 2: Dokploy

1. In Dokploy, create a project and add a **Compose** service.
2. Source: Git, repository `https://github.com/oddrationale/carrel.git` (or your fork), branch `main`, compose path `./docker-compose.yml`. For a private fork, add a read-only deploy key in GitHub and the matching SSH key in Dokploy.
3. Environment: paste your settings (see Configuration above).
4. Domains: add `carrel.example.com` for service `server`, port 3000, with HTTPS and a Let's Encrypt certificate. Dokploy's Traefik handles TLS.
5. Deploy. Logs show in Dokploy; its health checks use `/healthz`.

To redeploy, push to the branch and press **Deploy** in Dokploy, or call Dokploy's `compose.deploy` API with a Dokploy API key. You can also turn on Dokploy's auto-deploy on push.

## First run

1. Open `https://carrel.example.com` and create the owner account (name, email, a password of at least 10 characters).
2. Setup adds the sources folder itself as a source called "Sources" and starts a scan (set `AUTO_SOURCE=false` to skip this). More watched folders can be added under Settings → Sources; they must be inside the sources folder.

## Adding books

Copy books into the sources folder on the server, for example:

```sh
rsync -av ~/Books/ your-server:/srv/carrel/sources/my-books/
```

Carrel notices new files and imports them on its own; a scheduled rescan (every 30 minutes) catches anything the watcher misses, and Settings → Sources → **Scan now** scans at once. Originals are never changed: Carrel copies each book into its library volume. Ebooks (EPUB, plus PDF metadata), M4B/M4A/MP3 audiobooks and folders of MP3s are imported; Calibre folders (`metadata.opf`) and Libation folders (`[ASIN]` in the name) are understood. Anything Carrel is unsure about shows under **Needs a look**.

To try Carrel with a small public-domain library (Standard Ebooks EPUBs and AI-narrated audiobooks from Project Gutenberg's open audiobook collection):

```sh
docker compose exec server sh scripts/fetch-samples.sh /data/sources
```

## AI narration (optional)

Every AI feature is off until you add a key. In Settings → Librarian → Providers and spending, paste an [OpenRouter](https://openrouter.ai) API key and set a monthly limit; then turn on AI features. The key is stored encrypted and never shown again in full. Alternatively, set `OPENROUTER_API_KEY` for both `server` and `worker` in a compose override; it wins over a saved key.

Narration uses ElevenLabs, Fish Audio or Microsoft MAI-Voice voices through OpenRouter, and every audiobook needs your approval of a cost ceiling first. See [Narration and read-along](Narration-and-read-along).

## Moving to a new domain

1. Point the new name at the server (DNS A record).
2. Add the domain to the reverse proxy (in Dokploy: service `server`, port 3000, HTTPS, Let's Encrypt).
3. Change `PUBLIC_URL` and redeploy.
4. In the Android app, open Settings → Home server and enter the new address. If it's the same server, the phone stays signed in.

## Updating

```sh
git pull
docker compose up -d --build
```

(In Dokploy, press Deploy.) Database migrations run when the server starts; the worker waits for them.

## Backups

Built-in scheduled backups are planned (see the [issues](https://github.com/oddrationale/carrel/issues)). Until then, back up two things with your usual tools, and keep the copies off the server:

- **The database**, for example `docker compose exec postgres pg_dump -U carrel carrel > carrel.sql`.
- **The library volume** (`carrel-library`), which holds Carrel's copy of every book and each book's `book.json`. Your sources folder holds the originals.

## Logs

`docker compose logs -f server worker` (or the Logs tab in Dokploy). Set `LOG_LEVEL=debug` for more detail.

## Android app releases

The Android app is sideloaded (there is no Play Store listing yet). On first launch it asks for your server's address, then you sign in. The address can be changed later in Settings → Home server.

APKs are built either on Expo's build service (EAS) or locally. The commands below are mise tasks; see [Development](Development) for the toolchain.

### Before your first release from a fork

- `apps/mobile/app.config.ts` names the Expo account (`owner`) and the EAS project (`EAS_PROJECT_ID`). Point both at your own Expo project.
- `apps/mobile/src/lib/url.ts` sets the server address the Connect screen is prefilled with (`DEFAULT_SERVER_URL`). Change it to your server.
- Expo access: set `EXPO_TOKEN`, or put a token in `expo.token` in the Carrel config folder (`CARREL_CONFIG_DIR`; see [Development](Development#building-the-android-app)), or run `eas login`. Never commit the token.

### A new APK

Build a new APK for native changes: new dependencies with native code, changes to `app.config.ts`, or a new version.

1. Bump `version` in `apps/mobile/package.json` and `android.versionCode` in `apps/mobile/app.config.ts`. `app.config.ts` is the source of truth (`eas.json` uses `appVersionSource: local`).
2. Run `mise run apk:eas`. It builds the `production` profile (a signed APK on the `production` update channel), waits, downloads it to `dist-apk/carrel-<version>-eas.apk`, and checks which key signed it.
3. `mise run apk:eas -- preview` builds the `preview` profile (channel `preview`) instead.

Expo's free plan limits the number of builds a month and queues them at low priority, so a build can take a while to start.

### Over-the-air updates

For changes to JavaScript, styles and images only:

```sh
mise run update -- "what changed"
```

This publishes to the `production` channel (`CHANNEL=preview` for preview builds). Installed apps check on launch, download in the background and switch on the next cold start, so an update can take two launches to show up.

Updates only reach builds with a matching runtime version. The runtime version is a fingerprint of the native project, so after a native change `eas update` publishes under a new fingerprint, and older APKs keep their current code until they are updated to a new APK.

To roll back a bad update, run `eas update:republish` for an earlier update or `eas update:roll-back-to-embedded` (from `apps/mobile`), or publish a fix.

### Signing

Android only installs an update over an existing app if both are signed with the same key, so every APK you ship must use one release key.

- `mise run apk` creates the release keystore on its first run, in the Carrel config folder outside the repository. Back it up.
- EAS signs with a keystore stored on Expo's servers (`credentialsSource: remote`). To make EAS and local APKs interchangeable, upload your local keystore as the project's Android credential: write a `credentials.json` in `apps/mobile` (it is git-ignored), run `eas credentials -p android` → credentials.json → Upload, and delete the file afterwards.

### Building without Expo

`mise run apk` builds the same signed APK locally into `dist-apk/carrel-<version>.apk`, with no Expo account. Local builds also follow the `production` update channel.

### Installing

Copy the APK to the phone and open it (allow installs from that source when Android asks). The first build targets Android 10 and later.
