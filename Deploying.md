# Deploying

How to run your own Carrel server with Docker Compose or Dokploy, and how to build and ship the Android app. One person runs a server, and can [invite others](#inviting-people), each with a library of their own.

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
| `worker` | Imports, scans and backups. Same image as the server, started with the `worker` role. |

The image is built from the repository's `Dockerfile` (Node 24 with ffmpeg, and the Postgres 17 client tools for backups). GitHub builds it for each release, for amd64 and arm64, and each released `docker-compose.yml` names its image (`ghcr.io/oddrationale/carrel:0.4.0`), so your server builds nothing. To run another version or an image of your own, set `CARREL_IMAGE` in `.env`, for example `CARREL_IMAGE=carrel:latest` after `mise run image`.

Data lives in Docker volumes:

| Volume | Mounted at | Holds |
|---|---|---|
| `carrel-db` | `/var/lib/postgresql/data` | The database |
| `carrel-library` | `/data/library` | Carrel's own copy of every book, in readable `Author/Title [id]/` folders with a `book.json` each, and the database backups in `.carrel-backups/`. With a [storage bucket](#keeping-books-in-a-bucket), the book files themselves are in the bucket |
| `carrel-sources` (or a host folder) | `/data/sources` | The folders Carrel watches for new books |

No host port is published by default: a reverse proxy (Dokploy's Traefik, or your own) reaches the `server` container on port 3000.

## Configuration

Settings come from a `.env` file next to `docker-compose.yml` (Dokploy has an Environment tab for the same thing). Start from `.env.example`.

| Variable | Required | What it does |
|---|---|---|
| `PUBLIC_URL` | Yes | The address people use, e.g. `https://carrel.example.com`. An `https://` URL turns on Secure cookies and HSTS. |
| `SESSION_SECRET` | Yes | A long random string, e.g. from `openssl rand -hex 32`. Keep it stable: it signs the file links agents use, which stop working when it changes. Carrel doesn't start with the example value and warns about one shorter than 32 characters. Changing it keeps your library and sign-ins. |
| `TRUSTED_PROXIES` | No | How many reverse proxies are in front of Carrel, so that limits on sign-ins count the caller's own address. Default 1. Use `0` when Carrel is reached directly, and `2` behind a CDN plus a proxy, if the proxy is set to trust the CDN's addresses. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `MAIL_FROM` | No | A mail server, for signing in with a code by email. See [Email](#email-optional). |
| `POSTGRES_PASSWORD` | Yes | Database password. `POSTGRES_USER` and `POSTGRES_DB` default to `carrel`. |
| `SOURCES_PATH` | No | A host folder to watch for books, e.g. `/srv/carrel/sources`. A host path makes it a bind mount; without it, a named volume is used. |
| `TZ` | No | Time zone for the backup and scan schedules, and for the study day of someone whose devices haven't said where they are yet. Everyone else's study day turns at midnight in their own time zone (Settings → Study). Default `UTC`. |
| `WATCH_POLLING` | No | `true` if new files in the sources folder aren't noticed (network shares, some Docker setups). Carrel then looks at every file every 10 to 30 seconds. |
| `SCAN_CRON` | No | When the worker looks through the whole sources folder for anything that wasn't noticed, as a cron in `TZ`. Default `0 5 * * *` (05:00 every day). See [Adding books](#adding-books). |
| `LOG_LEVEL` | No | `debug`, `info` (default), `warn` or `error`. |
| `BACKUP_CRON` | No | When the worker backs up the database, as a cron in `TZ`. Default `0 3 * * *` (03:00 every day); `off` turns automatic backups off. See [Backups](#backups). |
| `BACKUP_KEEP_DAILY`, `BACKUP_KEEP_WEEKLY` | No | How many daily and weekly backups to keep. Default 7 and 4. |
| `BACKUP_S3_ENDPOINT`, `BACKUP_S3_BUCKET`, `BACKUP_S3_ACCESS_KEY_ID`, `BACKUP_S3_SECRET_ACCESS_KEY` | No | An S3-compatible bucket for off-server copies of each backup. Also `BACKUP_S3_REGION` (default `auto`), `BACKUP_S3_PREFIX` (default `carrel/`) and `BACKUP_S3_PATH_STYLE` (default `true`). |
| `LIBRARY_S3_ENDPOINT`, `LIBRARY_S3_BUCKET`, `LIBRARY_S3_ACCESS_KEY_ID`, `LIBRARY_S3_SECRET_ACCESS_KEY` | No | An S3-compatible bucket for the book files, instead of this server's disk. See [Keeping books in a bucket](#keeping-books-in-a-bucket). Also `LIBRARY_S3_REGION` (default `auto`), `LIBRARY_S3_PREFIX` (default `library/`) and `LIBRARY_S3_PATH_STYLE` (default `true`). |
| `TRASH_DAYS` | No | Days a deleted book stays in the trash before it's deleted for good. Default 30; `0` keeps it until you empty the trash. |
| `UPLOAD_MAX_MB` | No | Largest file the apps and AI agents can upload (an edition, chapter audio, a summary file), in MB. Default 4096. Unfinished uploads wait in the library volume (`.carrel-uploads`, or `UPLOAD_DIR`) and are deleted after a day. The web app sends large files in short pieces, so a reverse proxy needs no longer time limit and no larger body limit for it ([Adding books](#adding-books)). |
| `AGENT_API_READS` | No | `true` gives AI agents two more tools, which look for more to read in Carrel's API: a trial, off by default. Carrel then counts what they are used for, without titles or requests. See [the trial](AI-agent#tools). Agents that are connected already may have to load their tools again. |

Other settings the server reads (`AUTO_SOURCE`; `CORS_ORIGINS`; `SKILLS_DIR`, a folder of skills to offer agents instead of the ones in the image; and more) are listed at the bottom of `.env.example`. To pass one that the compose file doesn't list, add it to the `environment` of both `server` and `worker` in a `docker-compose.override.yml`.

## Option 1: Docker Compose

On the server:

```sh
git clone https://github.com/oddrationale/carrel.git
cd carrel
git switch --detach v0.4.0  # use the latest published release tag
cp .env.example .env     # then fill in PUBLIC_URL, SESSION_SECRET, POSTGRES_PASSWORD, SOURCES_PATH
docker compose up -d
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

Wait for a published release and check that the compose file names that version before pressing **Deploy**. Leave automatic deployment on push off. During a build, `main` may already name an unpublished image.

## First run

1. Look up the setup code in the server's log: `docker compose logs server` (or the Logs tab in Dokploy). A server without an account prints one each time it starts, so that only you can set it up.
2. Open `https://carrel.example.com`, enter the code and create the owner account (name, email, a password of at least 10 characters).
3. Setup adds the sources folder itself as a source called "Sources" and starts a scan (set `AUTO_SOURCE=false` to skip this). More watched folders can be added under Settings → Upload books; they must be inside the sources folder.

### If you can't sign in

Make a one-time link on the server, from the compose project's folder:

```sh
docker compose exec server node apps/server/dist/index.js sign-in-link
```

It prints a link and a code. Open the link, or type the code under **Use a one-time code** on the sign-in page or in the Android app. The page also lets you choose a new password, which signs out your other devices (not when [passwords are turned off](#turning-passwords-off)). The code works once, for 15 minutes, and a newer one replaces it. Anyone who has it can sign in as you, so don't share it. In Dokploy, run the part from `node` on in the server container's terminal.

## Inviting people

**Settings → People** is where whoever runs the server invites others. It works with and without [email](#email-optional).

1. Press **Invite someone** and type their name. Without email set up, also type the address they'll sign in with; Carrel never writes to it.
2. Send them the link or the code yourself, or let Carrel mail it. It works once, for 7 days. Whoever accepts it first gets the account, so send it to them alone. You can take it back until it's used.
3. They choose a name and a password (or confirm their address, when passwords are off), and see how to get Carrel on their phone.

Everyone has a library of their own, with their own places, cards, notes, statistics and connections. Nobody sees anyone else's books until they are shared: anyone can share their own with everyone on the server, from the book's ⋯ menu or with "Select books" in the library. Summaries, chapter notes and study guides are private until their maker shares them, one by one. Highlights, cards and places are never shared. Everyone, you included, can add books by choosing files in a browser (**Upload books**). You can also give someone a source folder: put it beside your own, not inside it, and choose the person when you add it. Carrel looks for new books there as it does in yours. If your whole sources folder is one source, as setup makes it, remove that source first and add its subfolders one by one; books already in your library stay there.

**What you can reach.** Carrel shows you only the books that others share, but whoever runs a server can always open its files, database and backups. People are told that before they accept.

**When someone can't sign in**, make them a link on the People page. It works for 24 hours. They're told that you made one.

**Removing someone** ends their sessions, agents and links and cancels waiting imports. An import already running can finish. Their library stays private for 30 days (720 hours). Bring them back before the deadline and they can sign in and connect their agents again. After that, a daily task deletes the account and private data for good. Downloads on their devices, files in source folders and older backups stay where they are.

**Room on the disk.** Libraries have no size limit. Each member may have 20 GiB uploaded and waiting, and 50 imports in the queue. Carrel tries to keep 2 GiB free for other work when members upload or add files. Keep an eye on disk space, especially during scans and backups. The People page shows how much room each person's books take.

## Email (optional)

Carrel works without email: you sign in with a password, and `sign-in-link` helps when you can't. With email set up, you can sign in with a 6-digit code or a link from an email instead, and turn passwords off if you like.

Any provider that offers SMTP works. Add these to your `.env`:

| Variable | What it does |
|---|---|
| `SMTP_HOST` | Your provider's mail server, e.g. `smtp.resend.com` |
| `SMTP_PORT` | `465` (TLS from the start) or `587` (STARTTLS, the default) |
| `SMTP_USER` | The SMTP user name. For Resend, it is always `resend` |
| `SMTP_PASSWORD` | The SMTP password. For Resend, an API key |
| `MAIL_FROM` | The sender, e.g. `"Carrel <carrel@mail.example.com>"`. It must be on a domain your provider has verified |

For example, with [Resend](https://resend.com), whose free plan is enough for a family:

1. Add a subdomain used only for sending, such as `mail.example.com`, so your other DNS records aren't affected.
2. Add the DNS records Resend shows you (DKIM, and SPF with the return path), then have it verify the domain.
3. Add a DMARC record: a TXT record at `_dmarc.mail.example.com` with the value `v=DMARC1; p=none;`.
4. Create an API key with **Sending access**, limited to that domain, and use it as `SMTP_PASSWORD`.
5. Leave click and open tracking off. Click tracking rewrites links, including sign-in links.

Keep the password out of version control. The connection is always encrypted and the mail server's certificate checked. If something is missing or wrong, Carrel starts all the same, and says what in **Settings → Devices and password** and in the server's log.

After the redeploy, open **Settings → Devices and password** and press **Send a test email**. Enter the code from it, and your address is confirmed: from then on the sign-in page offers **Email me a code instead**. Until then nobody can sign in with an email to it.

Carrel sends at most 90 emails in 24 hours, which fits the free plans that allow 100 a day. At most 50 of those can be asked for by people who aren't signed in and ask from a place Carrel doesn't know. Five of the 90 are reserved for signing in from a browser the server owner has used before.

### Turning passwords off

Once you have signed in by email, **Settings → Devices and password** has **Turn off passwords**. Everyone then signs in with a code by email, and passwords are refused everywhere. If anyone has no confirmed address, Carrel first says who: they stay signed in where they are, but can't sign in again until you make them a link. Devices that are signed in stay signed in. An Android app that hasn't been updated yet only knows passwords: if it has to sign in, close it and open it again until it offers a code by email.

If email stops working:

- On a device that is still signed in, press **Turn on** in the same place.
- On the server, `docker compose exec server node apps/server/dist/index.js passwords-on` turns passwords on again, the same ones as before.
- `sign-in-link` signs you in either way (see [If you can't sign in](#if-you-cant-sign-in)).

To stop using email, remove these settings and redeploy. Passwords then work again, also when they were turned off, and the server's log says so.

## Adding books

In a browser, press **Upload books** in the library and choose files, or drop them on that page. Large audiobooks work over slow connections too.

**Reverse proxies need no settings for this.** The web app sends a large file in pieces of about ten seconds each, which fit within the usual limits: 60 seconds to read a request (Traefik's default) and 1 MB or 100 MB for one request (nginx's default, and some CDNs). It makes the pieces smaller when it has to. A connection that is lost, or a server that restarts, only makes it wait and go on. Leave the proxy's time limits as they are: they protect the server.

Agents and scripts that send a whole file in one request (`POST /uploads`) do depend on those limits. It has to arrive within five minutes, or sooner behind a proxy, and the proxy has to allow its size. They can [send it in pieces](API-changes#added-at-level-8) too.

Or copy books into the sources folder on the server, for example:

```sh
rsync -av ~/Books/ your-server:/srv/carrel/sources/my-books/
```

Carrel notices new files and imports them on its own; a scan every night at 05:00 catches anything the watcher missed, and Settings → Upload books → **Scan now** scans at once. On a network drive, or wherever new files aren't noticed, set `WATCH_POLLING=true`; or, when that is too much work for a slow drive, scan more often, for example every half hour with `SCAN_CRON=*/30 * * * *`. Originals are never changed: Carrel copies each book into its library volume. Ebooks (EPUB, plus PDF metadata), M4B/M4A/MP3 audiobooks and folders of MP3s are imported; Calibre folders (`metadata.opf`) and Libation folders (`[ASIN]` in the name) are understood. A Calibre `cover.jpg` is used when an ebook has no cover of its own, and adding one later gives the book its cover at the next scan. PDFs that are encrypted or have odd details are still imported, with whatever could be read. An ebook and an audiobook of the same book become one book; volumes and editions with different subtitles stay separate books. Anything Carrel is unsure about shows under **Needs attention**.

To try Carrel with a small public-domain library (Standard Ebooks EPUBs and AI-narrated audiobooks from Project Gutenberg's open audiobook collection):

```sh
docker compose exec server sh scripts/fetch-samples.sh /data/sources
```

## Connecting an AI agent (optional)

Carrel calls no AI service and needs no AI key. To use your library from Claude or ChatGPT, or from an agent on your computer such as Claude Code or Codex, copy the MCP address from **Settings → Connections**, add it to the agent as an MCP server, and sign in when it asks. In Claude Code that is `claude mcp add --scope user --transport http carrel <address>`, then `claude mcp login carrel`; in Codex, `codex mcp add carrel --url <address>`. Signing in happens on a page of your server, which needs `PUBLIC_URL` to be the `https` address people use. Scripts, and agents that can’t sign in, use an access token from the same page as a bearer token. Agents reach Carrel at `<PUBLIC_URL>/mcp`, so the reverse proxy must pass on that path, `/oauth/` and `/.well-known/` like any other, including the `Authorization` header. When you connect an app, the server reads its maker's published details from `claude.ai` or `chatgpt.com`. See [AI agent → MCP server](AI-agent#mcp-server).

## Moving to a new domain

1. Point the new name at the server (DNS A record).
2. Add the domain to the reverse proxy (in Dokploy: service `server`, port 3000, HTTPS, Let's Encrypt).
3. Change `PUBLIC_URL` and redeploy.
4. In the Android app, open Settings → Home server and enter the new address. If it's the same server, the phone stays signed in.

## Updating

The [release notes](https://github.com/oddrationale/carrel/releases) say whether the database changes, and whether there are new settings. If the database changes, make a backup first (Settings → Backups → **Back up now**).

```sh
git fetch --tags
git switch --detach v0.4.0     # use the tag of the published release you chose
docker compose up -d
```

(In Dokploy, press Deploy.) Database migrations run when the server starts; the worker waits for them. Update when nothing is being imported: an older worker can't add books once the server has updated the database.

**The apps.** A web page left open during an update asks to be reloaded. The Android app and the server check that they fit together: if an update of the server no longer works with an app, the app says "Please update Carrel" and what to do. If you publish the app yourself, publish it before such an update, so phones can update first. From 0.25.0 the server needs an app from 0.17 on. An app after 0.25.0 needs a server from 0.17.0 on, and otherwise says "Update your Carrel server."

### Updating from a version before 0.4.0

**Update to 0.24.0 first and start it once with its worker, then go on to a newer version.** Versions 0.4.0 to 0.25.0 put right what older ones left when their worker starts; newer ones don't. The same goes for restoring a backup from before 0.4.0. If you skip it:

- A very long narration that Carrel made itself (0.2.0 and 0.3.0) stays one file, and can fail to play on Android with "Source error".
- Square covers can look smaller in the player.
- Some names in audiobook details stay wrong, until you correct them.

Nothing is lost. To do it later, [go back](#going-back) to 0.24.0, start it once, and update again.

### Updating to the version of December 23, 2026

This version takes out the built-in librarian and what was left of Carrel's own narration. Audiobooks it narrated keep working, with their voice, read-along and cost.

- **Back up first** (Settings → Backups → Back up now). The update deletes the record of past AI spending, finished narration jobs, the AI settings, and an OpenRouter key saved in Settings. Going back to an older version needs that backup.
- **The librarian's `agent` container**, if you ran it, isn't in the compose file any more: add `--remove-orphans` to `docker compose up -d` once.
- **Remove these variables**; nothing reads them: `LIBRARIAN`, `COMPOSE_PROFILES=librarian`, `AGENT_URL`, `AGENT_PORT`, `INTERNAL_URL` and every `OPENROUTER_*`.
- **Keep the pgvector image** for Postgres. Carrel doesn't use the extension now, but existing databases and older backups contain it, and restoring them needs it.
- **Backups from before** restore as usual, and are brought up to date when the server starts.
- **Android:** the app doesn't have to be updated first or at the same time. To set up a new phone, use a newer APK than v0.3.0, or open the app twice so it can update itself.

### Going back

**When the database didn't change** since the older version (the release notes say so), just run that version: `git checkout v0.4.0`, then `docker compose up -d`. From the checkout that went live, `mise run release:live -- --back` returns to the recorded previous commit. It can restore a previous phone update only if it recorded the matching group and fingerprint.

**From 0.19 to 0.18 or older**, the database is the same, but the text of PDFs stays in it. When a book has both an EPUB and a PDF, the search inside the open EPUB in the Android app then also shows passages of the PDF, and tapping one leads nowhere. To take the text of PDFs out, run this once the older version is running:

```sh
echo "delete from text_segments s using editions e where e.id = s.edition_id and e.format = 'pdf'" | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1'
```

It leaves EPUBs, transcripts and all files alone. The newer version reads those PDFs again by itself when it is back.

**When it did change**, look up each migration between the two versions here:

| Migration | An older version on the changed database | To take it back |
|---|---|---|
| `0025` (bookmarks, coming with the next release) | Works, and ignores bookmarks | `undo/0025.sql` deletes all bookmarks and their deletion markers |
| `0024` (problem reports) | Works, and ignores them | `undo/0024.sql`: deletes every report and screenshot |
| `0023` (an id for each answer to a card) | Works. An answer sent twice counts twice again, and its Undo takes back the last answer in the database, from whichever device | `undo/0023.sql`, after `0025` and `0024`: takes the ids away. Every answer that counts and every schedule stays |
| `0022` (files handed down by someone who left, and deleted files still to clear) | Works, and ignores both. Files noted for deleting stay on the disk until the newer version runs again. A file handed down while the older version runs isn't marked, so it can later go with the next owner's hidden files. | `undo/0022.sql`, after `0023`: forgets the marks and the list. Nothing people have is lost |
| `0021` (sharing summaries and notes) | Works, and shows each to its maker alone | `undo/0021.sql`, after `0022`: who shares which is forgotten. Nothing people made is lost |
| `0020` (counts how often who sees a book or edition changed) | Works, and doesn't use the count. The database goes on counting | `undo/0020.sql`: takes the count away. Nothing people have is lost |
| `0019` (shelves of the shared library) | Works, and doesn't show the shared shelves. A book that someone stops sharing and shares again meanwhile is back on them | `undo/0019.sql`: makes each shared shelf a private one of whoever made it, or of whoever runs the server when the maker is gone or removed |
| `0018` (people and invitations) | Keep it installed to block new sessions for removed people. Keep the old worker stopped | See below before using `undo/0018.sql` |
| `0017` (signing in by email) | Works. Takes passwords again, also when they were turned off | `undo/0017.sql`: forgets which addresses were confirmed, and that passwords were off |
| `0016` (one-time codes) | Works, and ignores it | `undo/0016.sql` |
| `0015` (decks, cards and notes have owners) | **Doesn't**: it can't save a review or a new card, and shows the schedules as they were at the update | `undo/0015.sql`, after `0025`, `0024`, `0023`, `0022`, `0021`, `0020`, `0019`, `0018`, `0017` and `0016`. Puts every schedule back on its card with the reviews done since. Refuses, and changes nothing, once someone has cards, reviews or notes on another person's book |
| `0014` and earlier | Not known: restore the backup | — |

The update that lets you invite people is migration `0018`. Leave it in place if you have to go back one version. The database still refuses a new session for a removed person. The previous server may send them email or show an error when they try to sign in. **Keep the old worker stopped while anyone is removed.** It can scan their folders and empty their trash. Use the new version to bring them back or let cleanup finish before going back to normal operation.

To undo the migration, stop the server and worker first. Run `apps/server/drizzle/undo/0025.sql` first, then `0024.sql`, `0023.sql`, `0022.sql`, `0021.sql`, `0020.sql`, `0019.sql` and `0018.sql`, and those before `0017.sql`. It refuses while anyone is removed. It discards unused invitations and device codes, the record of who saw a help notice and pending folder cleanup. Make a full backup first.

The automatic rollback starts the worker, so it refuses to cross `0018` even with `--accept=database`. For emergency access, keep both services stopped until you have checked the accounts and backups. Start only the previous server with `docker compose up -d --no-deps server` against the existing Postgres. See [recovering from a mistaken deletion](#recovering-from-a-mistaken-deletion).

For later migrations, if the older version works with all of them, go back as above (`mise run release:live -- --back --accept=database`; when the server is down and can't make a backup, `--accept=database,no_backup`). Otherwise take back what it doesn't work with, newest first:

1. Make a backup, and stop the server and worker: `docker compose stop server worker`.
2. Run each script: `docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1' < apps/server/drizzle/undo/0017.sql`. Each is one transaction: it does all of it or nothing.
3. Start the older version: `git checkout v0.4.0` and `docker compose up -d`, or from your computer `mise run release:live -- --back --accept=database,no_backup` (the server is down, so it can't make another backup).

If a script refuses, stop and check why. If you need to [restore](#restoring), check for removed people and keep matching copies of the database, library volume and any bucket objects first. Whatever was read, listened to and studied since is lost then, so prefer a fix in a new release when Carrel still works.

**A new migration** needs a row here in the same piece of work.

### Releases from your own fork

To have a server that follows your own releases, let the platform follow a branch called `live` instead of `main`: create it at the commit that is running, set it as the branch in Dokploy, and change the image's name in `docker-compose.yml` to your own. From then on `mise run release:live` moves the branch. It records the requested version. Check what the server actually reports after an interruption. See [Development → Going live](Development#going-live).

## Keeping books in a bucket

A large audiobook collection can outgrow a small server's disk. Set the four `LIBRARY_S3_*` variables and Carrel keeps the book files in an S3-compatible bucket (Cloudflare R2, Backblaze B2, AWS S3, MinIO). The database, covers and summary files stay on the server.

1. Create a **private** bucket, and an access key that can only read and write that bucket. It can be the bucket you use for backups: the two use different prefixes.
2. Put the values in `.env` (or Dokploy's Environment tab), for example for Cloudflare R2: `LIBRARY_S3_ENDPOINT=https://<account id>.r2.cloudflarestorage.com`, `LIBRARY_S3_BUCKET=my-carrel-library`.
3. Redeploy. The worker moves the books you already have, one file at a time, and new ones a few minutes after they are added. `mise run admin -- storage` shows how far it is.

Good to know:

- **New books land on disk first**, so leave room for the largest batch you add at once, twice if the originals sit in the sources folder on the same disk. Once a batch is imported you can empty the sources folder; Carrel keeps its own copy.
- **Each file is checked** before the local one is deleted: the worker reads the copy back and compares its hash. A file that fails stays on disk and is tried again an hour later.
- **Apps are unaffected.** They still get every file from your server, which passes the bytes on from the bucket. Pick a provider that doesn't charge for downloads, or includes enough.
- **Deleting a book** for good deletes its files in the bucket within a minute or so. Don't point a second Carrel (or a test copy of the database) at the same bucket and prefix: it would delete files the first still uses.
- **A bucket is not a backup.** Keep your originals.
- **To go back to the disk**, stop the worker, make sure there's room, and run `docker compose run --rm --no-deps worker node apps/server/dist/index.js storage-to-disk`. When it says every file is back, remove the `LIBRARY_S3_*` variables and redeploy.

## Backups

A complete backup is two things: **the database** (catalog, reading and listening places, shelves, flashcards and review history, settings) and **the book files** (in the `carrel-library` volume, or in your [bucket](#keeping-books-in-a-bucket)). Carrel backs up the database itself. Back up the library volume with your usual tools, and keep your originals.

### Database backups

The worker runs `pg_dump` every day at 03:00 in `TZ` (`BACKUP_CRON`) and writes the dump to `.carrel-backups/` in the library volume. It keeps the newest 7 daily and 4 weekly backups (`BACKUP_KEEP_DAILY`, `BACKUP_KEEP_WEEKLY`) and the newest 3 made with **Back up now**, and deletes older ones. A backup made while the last weekly one is about a week old counts as weekly.

Settings → Backups in the web app shows the backups, makes one on demand and downloads any of them. From a computer, `mise run admin -- backup` makes a backup and downloads it (`--latest` downloads the newest one instead); `mise run admin -- backups` lists them.

A backup that only lives on the server is lost with the server's disk. Turn on off-server copies, or download a backup now and then.

### Off-server copies

Set the four `BACKUP_S3_*` variables (endpoint, bucket, access key ID and secret) and the worker uploads each backup to the bucket after making it, and deletes the bucket copy when it prunes the local one. Any S3-compatible storage works: AWS S3, Backblaze B2, Cloudflare R2, MinIO.

1. Create a private bucket, and an access key that can only read and write that bucket.
2. Put the values in `.env` (or Dokploy's Environment tab), for example for Backblaze B2: `BACKUP_S3_ENDPOINT=https://s3.us-west-002.backblazeb2.com`, `BACKUP_S3_BUCKET=my-carrel-backups`. Cloudflare R2's endpoint is `https://<account id>.r2.cloudflarestorage.com`. Set `BACKUP_S3_REGION` if your provider needs the bucket's region (AWS does).
3. Redeploy, then press **Back up now**. The backup row says "Copied off the server", or shows the upload error.

A bucket lifecycle rule that keeps object versions for a while protects the copies from being deleted by mistake.

### Recovering from a mistaken deletion

If someone was removed in the last 30 days, use **People → Restore**. If cleanup has begun, stop **both the server and the worker** and preserve a copy of the current database and files. Reversing a migration cannot bring back deleted files.

1. Choose a database backup from before cleanup began, ideally before removal. Find matching copies of the library volume and any bucket objects, including older versions of objects that have been deleted. A database dump alone cannot recover book files.
2. Use the restore procedure below in an isolated copy. Use a separate database, library volume and private bucket with the same object keys. Never connect a restored worker to the live bucket. Keep email, source folders and outside access disconnected. **Leave the worker stopped.** Start only the server for migrations and inspection.
3. If the backup is from after removal, check that cleanup had not begun for that person (`deleting_at` is null). With the server stopped, a database administrator can reopen the recovery window for that one account. In a transaction, check the person's ID and removal time, then run the following with their UUID in place of the placeholder. Check that exactly one row changed before committing.

   ```sql
   UPDATE users SET removed_at = clock_timestamp()
   WHERE id = '<member-uuid>' AND role = 'member'
     AND removed_at IS NOT NULL AND deleting_at IS NULL;
   ```

   Start only the server again and use **Restore**. This emergency step resets the start of the pause for trash. Inspect the trash before restarting the worker. If deletion had begun in that backup, choose an earlier one.
4. Check books, downloads, notes and places before deciding what to recover. A full restore replaces everyone's later changes. Review all accounts, sessions, invitations, connections and pending deletions before allowing access or restarting the worker. A backup may restore access that was later revoked.

### Restoring

A restore replaces the whole database with the backup, in one transaction: if anything fails, the database is left as it was.

1. Get the backup file onto the server, into the library volume's `.carrel-backups/` folder (it's already there unless you're restoring a downloaded or bucket copy, for example with `docker compose cp carrel-….dump worker:/data/library/.carrel-backups/`).
2. Stop the server and worker: `docker compose stop server worker`.
3. Restore: `docker compose run --rm --no-deps worker node apps/server/dist/index.js restore <file name>`, or `restore latest` for the newest backup in the folder. It refuses while the server or worker is still connected (`--force` overrides).
4. Start them again: `docker compose start server worker`. Migrations newer than the backup run on start.

In Dokploy, run steps 2–4 in a terminal on the server from the compose project's folder, or stop the two services in the UI and run step 3 there.

Restoring an older backup brings back the database as it was then. Books imported later are found again by the next scan, but places and cards made since are gone. Books deleted since come back if their files still exist. So do the sign-ins, the password and the email address of that time, and whether passwords were on: afterwards, sign out the devices you no longer use, and disconnect old agents. Files that moved to a storage bucket after the backup was made are found there again within a minute of the worker starting.

The backup and restore are tested in CI against a real Postgres (`apps/server/test/backups.test.ts`).

## Logs

`docker compose logs -f server worker` (or the Logs tab in Dokploy). Set `LOG_LEVEL=debug` for more detail.

Failed sign-ins are logged as `failed sign-in` with the caller's address, never the email or password. An email that couldn't be sent is logged as `email not sent` with the kind of error, never the address or the code. The setup code of a server without an account is printed there too, and is worthless once the account exists.

## Android app releases

The Android app is sideloaded (there is no Play Store listing yet). On first launch it asks for your server's address, then you sign in. The address can be changed later in Settings → Home server.

APKs are built by GitHub for each release, on Expo's build service (EAS), or locally. The commands below are mise tasks; see [Development](Development) for the toolchain.

### Before your first release from a fork

- `apps/mobile/app.config.ts` names the Expo account (`owner`) and the EAS project (`EAS_PROJECT_ID`). Point both at your own Expo project.
- Expo access: set `EXPO_TOKEN`, or put a token in `expo.token` in the Carrel config folder (`CARREL_CONFIG_DIR`; see [Development](Development#building-the-android-app)), or run `eas login`. Never commit the token.

### A new APK

Every release has a signed APK attached; nothing has to be raised by hand. GitHub builds a new one when something native changed since the release before. Otherwise it attaches the earlier file again, under its own name, and the app updates itself to the release after it is first opened. Native changes (new dependencies with native code, or changes to `app.config.ts`) only reach people with it.

`mise run apk:eas` builds the same on Expo's servers, if you ever need to: it downloads `dist-apk/carrel-<version>-eas.apk` and checks which key signed it. `-- preview` builds the `preview` profile (channel `preview`). Expo's free plan limits the number of builds a month. APKs from GitHub, from EAS and from your computer take the same over-the-air updates: what counts is the fingerprint, the channel and the key.

An APK ignores updates that were published before it was built.

### Over-the-air updates

`mise run release:live` publishes one when the app changed. It is for changes to JavaScript, styles and images only. By hand:

```sh
mise run update -- "what changed"
```

This publishes to the `production` channel (`CHANNEL=preview` for preview builds). Installed apps check on launch, download in the background and switch on the next cold start, so an update can take two launches to show up.

Updates only reach builds with a matching runtime version. The runtime version is a fingerprint of the native project, so after a native change `eas update` publishes under a new fingerprint, and older APKs keep their current code until they are updated to a new APK.

`mise run release:live -- --back` can republish the previous update for the same fingerprint. By hand, run `eas update:republish` for an earlier update or `eas update:roll-back-to-embedded` (from `apps/mobile`), or publish a fix.

### Signing

Android only installs an update over an existing app if both are signed with the same key, so every APK you ship must use one release key.

- `mise run apk` creates the release keystore on its first run, in the Carrel config folder outside the repository. Back it up.
- EAS signs with a keystore stored on Expo's servers (`credentialsSource: remote`). To make EAS and local APKs interchangeable, upload your local keystore as the project's Android credential: write a `credentials.json` in `apps/mobile` (it is git-ignored), run `eas credentials -p android` → credentials.json → Upload, and delete the file afterwards.

### Building without Expo

`mise run apk` builds the same signed APK locally into `dist-apk/carrel-<version>.apk`, with no Expo account. Local builds also follow the `production` update channel.

### Installing

Copy the APK to the phone and open it (allow installs from that source when Android asks). The first build targets Android 10 and later.
