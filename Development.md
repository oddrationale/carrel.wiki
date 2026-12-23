# Development

How to work on Carrel's code: set up the toolchain, run the server and apps locally, test, and build the Android app. For how the code is organized, see [Technical design](Technical-design#repository).

## Prerequisites

You need only two things:

- **[mise](https://mise.jdx.dev)**, which installs every other tool at the version pinned in `mise.toml`.
- **A container runtime, Docker or Podman**, for the dev database and the tests. Rootless Podman works without sudo; Docker works once your user can run it without sudo.

mise installs the rest:

| Tool | Version | Used for |
|---|---|---|
| Node | 24 | Everything JavaScript (matches the server image) |
| pnpm | 12.30.1 | Workspace packages (matches `packageManager` in `package.json`) |
| Vite+ (`vp`) | 1.11.1 | Task runner, build, test, format, lint and type-check |
| eas-cli | 28.5.0 | Expo Build and Expo Update |
| Java | Temurin 21 | Android/Gradle builds |
| Android SDK | command-line tools 24.0 | Sets `ANDROID_HOME`; SDK packages come from `mise run setup:android` |
| ffmpeg | 9.1.0 | ffprobe/ffmpeg for importing audiobooks |
| Python | 3.13 | Used by `scripts/fetch-samples.sh` |
| Postgres client tools | 17.12 | `pg_dump`, `pg_restore` and `psql` for database backups and their test (no Postgres server runs from mise) |

pnpm refuses package versions published less than one week ago, so that a compromised fresh release can't slip in: `minimumReleaseAge` in `pnpm-workspace.yaml` covers new versions and every lockfile entry, in CI and the Docker build too. For an urgent security fix, add exactly that version to `minimumReleaseAgeExclude`; the comment there says how.

## First-time setup

```sh
git clone https://github.com/oddrationale/carrel.git
cd carrel
mise trust && mise install   # tools from mise.toml
mise run setup               # JS deps, test browser, Android SDK packages (one time, about 3 GB)
mise run samples             # optional: a small public-domain library in data/sources
```

`mise run setup` runs three steps, which you can also run on their own:

- `setup:js`: `pnpm install`, then builds the shared workspace packages.
- `setup:browser`: downloads the headless Chromium used by the reader tests and web screenshots.
- `setup:android`: installs the Android SDK packages and creates the `carrel-test` emulator. `WITH_EMULATOR=0` skips the emulator.

`mise run samples` downloads three Standard Ebooks EPUBs and one AI-narrated audiobook into `data/sources`. `SAMPLES_SMALL=0 mise run samples` fetches the whole sample set.

## Running Carrel locally

```sh
mise run dev                 # Postgres container + server and worker on http://localhost:3000
mise run dev:web             # optional: Vite dev server for the web app with hot reload
```

`mise run dev` starts the dev database, then runs the server and the worker in one watching process against it, with:

- the database at `postgres://carrel:carrel@localhost:55432/carrel`;
- `PUBLIC_URL=http://localhost:3000` and a dev-only session secret;
- the library in `data/library` and the watched sources in `data/sources`, inside the repository.

Open http://localhost:3000 and create the owner account, with the setup code `mise run dev` prints. Local overrides (for example `LOG_LEVEL`) can go in `apps/server/.env.local`, which the dev server reads if it exists.

To try email, run a mail catcher and point the dev server at it. Never use a real mail service for this.

```sh
docker run --rm -d --name carrel-mail -p 127.0.0.1:1025:1025 -p 127.0.0.1:8025:8025 docker.io/axllent/mailpit
SMTP_HOST=127.0.0.1 SMTP_PORT=1025 MAIL_FROM='Carrel <carrel@example.com>' mise run dev
```

The emails show at http://localhost:8025. A mail server on the same machine is the only one that may do without encryption.

`mise run dev:web` serves the web app at http://localhost:5173 with hot reload and proxies `/api`, `/reader` and `/healthz` to the server on port 3000 (set `CARREL_SERVER` to point it elsewhere). Run `mise run dev` alongside it.

### Several worktrees at once

```sh
git worktree add ../carrel-my-change -b my-change && cd ../carrel-my-change
mise trust && mise run worktree      # once: dependencies, builds, test browser
mise run worktree:info               # this checkout's ports, database and data folder
mise run worktree:clean              # before `git worktree remove`
mise run worktree:clean -- --gone    # leftovers of worktrees already deleted
```

The main checkout uses ports 3000 and 5173 and the `carrel-dev-pg` container on 55432. Each worktree gets a slot from 1 to 99, picked from its path: the server is on `4000 + 10 × slot` and the web app on the next port. Its database is in `carrel-worktrees-pg` (port 55431), which all worktrees share. `worktree:clean` deletes the worktree's database and `data/` folder, and refuses to run in the main checkout.

In T3 Code, the Carrel project's setup script runs `mise trust && mise run worktree` in each new worktree and sweeps up after deleted ones, so you don't need to run it yourself. Run it by hand in worktrees made any other way. Before removing a worktree, use the "Clean up worktree" action (`mise run worktree:clean`).

**Outside contributors:** setting up a worktree runs that branch's install and build scripts on your machine. Before opening a thread on an outside contributor's branch or PR, read their changes to `mise.toml`, the `package.json` files and `scripts/`, or use the main checkout.

Browsers share cookies between ports, so signing in to one `localhost` server signs you out of another. Open `http://<any-name>.localhost:<port>` to keep them apart.

### The dev database

| Task | What it does |
|---|---|
| `mise run db` | Start the dev Postgres container (`carrel-dev-pg`, pgvector on Postgres 17, `localhost:55432`) |
| `mise run db:down` | Stop it |
| `mise run db:reset` | Delete and recreate the dev database |
| `mise run db:psql` | Open `psql` in it |

This table describes the main checkout. In a git worktree the same tasks act on that worktree's own database, and `db:down` leaves the shared container running while another worktree uses it.

The scripts use Docker when it works without sudo and Podman otherwise; set `CONTAINER_RUNTIME` to choose.

## All tasks

`mise tasks` lists them:

| Task | What it does |
|---|---|
| `setup` | One-time setup: JS dependencies, test browser and Android SDK packages |
| `setup:js` | Install JS dependencies and build the shared workspace packages |
| `setup:browser` | Download the headless Chromium used by the reader test and web screenshots |
| `setup:android` | Install the Android SDK packages and the `carrel-test` emulator (into mise's `ANDROID_HOME`); `WITH_EMULATOR=0` skips the emulator |
| `worktree` | Get a fresh git worktree ready: JS dependencies, built packages and web app, test browser |
| `worktree:info`, `worktree:clean` | Show, or remove, what this worktree has outside git: ports, dev database and `data/` |
| `samples` | Download a small public-domain sample library into `data/sources` (`SAMPLES_SMALL=0` for all of it) |
| `rehearse` | Try this version, with its database update if it has one, on a copy of a backup: `-- backup.dump`, or `-- --made-up 400` for a made-up library. Compares all data, every card's schedule and all the owner can read, before and after, and again after the same reviews in both, and after joining, splitting, trashing and deleting the same books; `--times` measures too. For an update that is out already, use the script of that version |
| `dev` | Run the server and worker on http://localhost:3000 against the dev database |
| `dev:web` | Run the web app's Vite dev server (proxies the API to :3000; start `mise run dev` too) |
| `db`, `db:down`, `db:reset`, `db:psql` | Manage the dev Postgres container (see above) |
| `check` | Format check, lint and type-check the whole repo in one pass (`vp check`); `--fix` to fix |
| `fmt` | Format the whole repo in place (`vp fmt`); `--check` to only report |
| `lint` | Lint the whole repo (`vp lint`); `--fix` to apply fixes |
| `typecheck` | Build the shared packages, then run `tsc` in every package and app |
| `build` | Build every package and app (except the APK), dependencies first; cached by `vp` |
| `test` | Run the tests (the server's API test starts a throwaway Postgres container) |
| `test:fresh` | The same, without reusing remembered passes of the reader's browser tests |
| `image` | Build the server Docker image (tagged `carrel`) |
| `emulator` | Start a headless Android test emulator (`carrel-test`); add `-- --window` for a window |
| `emulator:ui` | Read or tap the app on the emulator over adb (see [Android emulator](#android-emulator)) |
| `emulator:take`, `emulator:release` | Reserve the one emulator for this checkout, or let others use it |
| `admin` | Check a running server's settings, access tokens and jobs (see [Checking a running server](#checking-a-running-server)) |
| `check:live` | Look at the live server in a headless browser without changing anything on it (see [Looking at a live server in a browser](#looking-at-a-live-server-in-a-browser)) |
| `apk` | Build the release-signed APK locally into `dist-apk/` |
| `apk:eas` | Build the release APK on Expo Build (EAS) and download it to `dist-apk/`; `-- preview` for the preview profile |
| `update` | Publish an over-the-air update (EAS Update) to the production channel: `mise run update -- "message"` |

`apps/web/e2e/iphone.mjs` opens every web screen at an iPhone's size in Playwright's WebKit and reports things under the notch or the home indicator, sideways scrolling and fields that make iOS zoom in. It isn't part of `mise run setup`: WebKit is a large download and needs system libraries that Playwright only supports on Ubuntu and Debian (`playwright-core install webkit`). It isn't Safari. Sound with the screen locked, the lock screen's buttons, calls, the keyboard and iOS's own gestures need a real iPhone.

## Checks: format, lint and type-check

The JavaScript toolchain is [Vite+](https://viteplus.dev) (`vp`), pinned in `mise.toml` and as the root `vite-plus` devDependency; mise still manages Node and pnpm.

```sh
mise run check               # format check, lint and type-check everything in one pass (vp check)
mise run check --fix         # ...and fix what can be fixed; or `mise run fmt` / `mise run lint`
mise run typecheck           # tsc in every package
mise run build               # build all packages and apps, dependencies first (vp run, cached)
```

Workspace format and lint settings live in the root `vite.config.ts`; package `vite.config.ts` files hold only Vite and Vitest config. Linting is Oxlint with type-aware checks, and correctness findings are errors. Markdown files, `mise.toml`, the vendored foliate-js, generated files and Drizzle migrations are left alone by the formatter.

`vp run <script>` runs a `package.json` script with Vite+'s task runner. From the root, `vp run -r build` runs it in every package in dependency order, and `vp run --filter @carrel/web build` in one package. The Android app builds with Expo and Metro (`mise run apk`), not Vite+, but `vp check` covers its code.

## Tests

```sh
mise run test
```

This builds the shared packages, then runs every package's tests at the same time (about a minute). The reader's browser tests remember a pass until something they use changes; `mise run test:fresh` runs them all again. They open two public-domain books, downloaded once into `~/.cache/carrel/test-books`.

- **Server** (`apps/server`): Vitest through `vp test run`. The API test starts a throwaway Postgres container, so Docker or Podman must be available. The migration tests start from older schemas, and a backup made with an older one is restored and brought up to date. A new route or agent tool needs a declaration (`needs`, or `readTool`, `writeTool`, `ownerTool`) and a sample in `test/access-samples.ts`, or the tests fail. Those samples are asked by, and about, three people with a library each (`test/access-three.test.ts`, `test/access-own.test.ts`), and by someone who has none (`test/access.test.ts`); `test/access-shared.test.ts` has a book that two people read, and `test/access-study.test.ts` a deck that two people study. A new table needs a line in `WHOSE` (`test/access-world.ts`) that says whose its rows are. The tests of book files in a bucket use a small stand-in. To try them against a real S3-compatible server on your computer (MinIO in a throwaway container, say), set `CARREL_TEST_S3=http://key:secret@127.0.0.1:port` and give them more time (`--testTimeout`); `test/real-s3.ts` has the commands. Only a local address is accepted, and the tests make and empty a bucket of their own, so never point them at one that holds anything.
- **Reader** (`packages/reader`): rendering, read-along, pages, books that try to do more than be read, and chapters that are still loading while the page changes size, in headless Chromium and with the server's own content policy (installed by `mise run setup:browser`).
- **API client** (`packages/client`): Vitest for the version check, against made-up answers.
- **Admin CLI** (`apps/admin`): Vitest against a fake server; no network. One test runs headless Chromium behind the live check's guard, and shows that saves made while a tab closes don't get through.

## CI and releases

GitHub Actions runs three workflows from `.github/workflows/`:

- **CI** (`ci.yml`) on every pull request and push to `main` runs four jobs side by side: `check` (format, lint, types), `test`, `image` (builds the server image for amd64 and starts a server and worker from it against an empty database) and `android` (bundles the app's JavaScript, and on pull requests compares the app's fingerprint with `main`'s). Chromium and the test books are cached between runs, and the API test uses the runner's Docker for Postgres.
- **Updates** (`updates.yml`) merges routine dependency updates: see [Dependency updates](#dependency-updates).
- **Release** (`release.yml`) on a version tag such as `v0.4.0`:
  - builds the server image for amd64 and arm64 and pushes it to `ghcr.io/oddrationale/carrel` with the tags `0.4.0`, `0.4` and `latest` (the image reports the version through `CARREL_VERSION`);
  - builds the Android APK signed with the release key;
  - creates a GitHub release for the tag with generated notes and the APK attached.

  Starting it by hand (**Actions → Release → Run workflow**) is a dry run: it builds the image and the APK, keeps the APK as a workflow artifact, and publishes nothing.

To release, make sure `main` is green, then tag and push:

```sh
git tag v0.4.0 && git push origin v0.4.0
```

The APK's own version comes from `apps/mobile/package.json` and `versionCode` in `app.config.ts`, so bump those first when the release includes a new APK.

The release key lives in four repository secrets: `ANDROID_KEYSTORE_BASE64` (the keystore, base64), `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS` and `ANDROID_KEY_PASSWORD`. They hold the same key as `carrel-release.keystore` in the Carrel config folder, so release APKs update apps installed from local or EAS builds. Forks don't get these secrets; a fork's release builds need its own key.

The first push to GHCR creates the package as private. Make it public once under the package's settings on GitHub so self-hosters can pull it without logging in.

Pushing or merging to `main` deploys nothing and publishes no Android update; both happen separately, with a release.

## Dependency updates

Dependabot opens updates on Mondays, for versions that have been out for a week (the same week as `minimumReleaseAge` in `pnpm-workspace.yaml`). When CI finishes, and once a day, `updates.yml` goes through them:

- **These merge themselves** when every CI job passed on exactly that commit: patch and minor updates of npm packages, of the actions used in `.github/actions/`, and of the server image's Node (within its major version). After merging, it starts CI on `main`.
- **These wait** with the label `updates: waiting` and a comment that says why: major versions; minor updates of 0.x packages; anything that belongs to the Expo SDK; pg-boss, Drizzle and the Postgres driver; nodemailer; Vite+; the actions named in the workflow files (checkout, and what only a release runs); and any update that fails CI, for example because it changes the Android app's fingerprint.
- **Left alone**: pull requests by anybody else, from forks, or on other branches. An update waits too when it has any commit besides the one Dependabot made and GitHub signed, or changes files it shouldn't.

The rules are in `apps/admin/src/updates/policy.ts`, and the groups in `.github/dependabot.yml` follow them. To see what would happen now: `GH_TOKEN=$(gh auth token) node apps/admin/src/updates/merge.ts --dry-run`.

**Taking on a waiting one.** Read the release notes, try it on a branch, make the changes it needs, and merge the pull request or push the same update to `main` (Dependabot then closes its own).

- *Expo*: `pnpm exec expo install --check` in `apps/mobile` says which versions go with the SDK, and `--fix` takes them. If the fingerprint changes, keep it for the next APK. React Native and its libraries only get patches from Dependabot; a new SDK comes as one pull request for `expo`, as a reminder.
- *Vite+*: `vite-plus`, `vite` and `vitest` in `pnpm-workspace.yaml` and `vp` in `mise.toml` go together.

**Security fixes** come at once and follow the same rules. One that is less than a week old fails to install; its CI is tried again every day and it merges itself when the week is over. If it can't wait: add exactly that version to `minimumReleaseAgeExclude` on `main`, as described there, and comment `@dependabot rebase` on the pull request.

Not updated by Dependabot: `react-native-css` (a nightly version that goes with nativewind), the tools in `mise.toml`, `packageManager` in `package.json`, the Postgres image in `docker-compose.yml`, the vendored foliate-js, and Node's major version.

GitHub also scans for secrets (and refuses a push that has one), for known problems in dependencies, and the code itself with CodeQL: see the repository's **Security** tab. `main` can't be deleted and its history can't be overwritten; ordinary pushes work as always.

## Changing the API

- Add fields and endpoints in `packages/shared`, raise `API_LEVEL` in `packages/shared/src/version.ts` by one, and add a row to [API changes](API-changes#api-levels).
- **To remove or rename something**, publish an app that no longer needs it first. Once phones have it, raise `MIN_APP_API_LEVEL` to that app's level and remove the thing in the same release. Apps below it show "Please update Carrel".
- Before raising it, make sure there is an app to update to: an over-the-air update for the current native fingerprint, and an APK on the [releases page](https://github.com/oddrationale/carrel/releases/latest), where the app sends people when it can't update itself.
- **To see that screen**, set `MIN_APP_API_LEVEL` higher than the app's level in a dev server and open the app.
- Changing the messages between the reader page and the app has a number of its own, `MESSAGES_VERSION` in `packages/reader/src/standalone.ts`. See the README there.

## Docker image

`mise run image` builds the same image that `docker compose` uses, tagged `carrel`. To run the full stack in containers, see [Deploying](Deploying#option-1-docker-compose).

## Android emulator

```sh
mise run emulator            # headless
mise run emulator -- --window
```

This starts `carrel-test`, a Pixel 7 emulator on an Android 15 (API 35) Google APIs x86_64 image, creating it first if needed. It needs KVM (`/dev/kvm`).

From the emulator, your machine's `localhost` is `10.0.2.2`, so connect the app to `http://10.0.2.2:3000` while `mise run dev` is running. Release builds allow plain HTTP only to `10.0.2.2` and `localhost`; every other server must use HTTPS.

There is one emulator per machine. `mise run emulator` and `mise run emulator:ui` reserve it for your checkout until 20 minutes after the last use, and fail while another checkout has it. Run `mise run emulator:take` before using `adb` directly, and `mise run emulator:release` when you are done. In a worktree, connect the app to `http://10.0.2.2:<server port>`. Run one local APK build at a time.

To read or drive the app on the emulator (or a phone connected with adb) from the terminal, for example while testing a change:

```sh
mise run emulator:ui -- texts              # every text and label on screen
mise run emulator:ui -- tap "Library"      # tap the element with that text or label (--last for the last match)
mise run emulator:ui -- type "moby dick"   # type into the focused field
mise run emulator:ui -- clear              # clear the focused field
mise run emulator:ui -- shot screen.png    # save a screenshot
```

The mobile package also has Expo's own scripts: `pnpm --filter @carrel/mobile start` (`expo start`) and `pnpm --filter @carrel/mobile android` (`expo run:android`).

## Checking a running server

`mise run admin` checks a Carrel server from the terminal: your own deployment or the local dev server. It signs in as the owner through the API.

```sh
mise run admin -- check            # version, settings, access tokens and active jobs
mise run admin -- jobs             # active jobs and their progress
mise run admin -- jobs --all       # the 50 most recent jobs
mise run admin -- job d827e7ea     # one job (an id prefix is enough)
mise run admin -- books thousand   # books matching a search, with their ids
mise run admin -- book 4a2f7c31    # a book's editions, read-along pairing and active jobs
mise run admin -- storage          # where the book files are, and free disk space
mise run admin -- tokens           # access tokens for agents, and what they changed lately
mise run admin -- backups          # database backups, the schedule and off-server copies
mise run admin -- backup           # make a backup now, wait and download it to <config dir>/backups (--latest, --out=<dir>)
mise run admin -- trash            # books in the trash
mise run admin -- sign-in          # sign in with a code by email, where passwords are turned off
mise run admin -- logout           # end the CLI's session
```

Add `--json` to any command for the raw API response. Every command only reads, except `backup` (it makes a backup), `deploy`, `sign-in` and `logout`. Backups hold the whole database, so the downloaded files are saved private (chmod 600).

The CLI needs the server address and the owner's login. Set `CARREL_URL`, `CARREL_EMAIL` and `CARREL_PASSWORD` in the environment, or put them in `~/.config/carrel/admin.env` (or in `$CARREL_CONFIG_DIR/admin.env`) and keep the file private:

```sh
# ~/.config/carrel/admin.env  (chmod 600)
CARREL_URL=https://carrel.example.com
CARREL_EMAIL=you@example.com
CARREL_PASSWORD='your password'
```

The CLI signs in once and keeps that session's token in `admin-session.json` in the same folder, because the server allows only five sign-ins a minute. It shows up as "Carrel admin CLI" among your devices.

**Where passwords are turned off**, leave `CARREL_PASSWORD` out and run `mise run admin -- sign-in` once. It has the server send you an email and asks for the 6-digit code. The code from `sign-in-link` works too: `mise run admin -- sign-in ABCD-EFGH-JKMN`. The session lasts until it hasn't been used for 90 days, and `check:live` uses it as well. An access token wouldn't do: those are for agents, and don't open settings, backups or jobs.

## Looking at a live server in a browser

`mise run check:live` opens a running server in a headless browser, looks at the main pages, and proves that it changed nothing. Run it after each release. It takes about a minute.

```sh
mise run check:live                # book titles are left out of the output
mise run check:live -- --titles    # say which books were opened
```

**This is the only way to check a live server in a browser.** The web app saves your place when a tab closes. Playwright's own request blocking doesn't see those requests, so a check that relied on it moved real reading places.

What it looks at:

- the library with its covers, a book page, an ebook, a fixed-layout ebook, an audiobook that has to really play, and a narrated book reading along (a kind the library doesn't have is skipped);
- study, settings, connections and backups;
- errors in the console and on the pages;
- `/healthz`, and that `/mcp` refuses a call without a token.

How it stays harmless:

- **A guard outside the page.** The browser's only way out is a small proxy on your computer. It passes on `GET` and `HEAD`, and exactly the requests to sign in and sign out. It refuses everything else with status 423, including WebSockets and every other address. The guard also keeps the session: the browser never gets the cookie or the token.
- **Proof.** It reads every saved place through the API before it opens a book and again after the last tab has closed. It fails loudly if a place in one of the opened books differs. A change in another book is only mentioned, because you may be reading at the time. It prefers books you haven't opened for a few days.
- **What it does change.** Only its own session, which it ends by signing out. Reading a book's details also gives the book an empty deck if it has none, as opening it in the app does; books get one when they are added, so normally nothing happens.
- **It cleans up.** It closes every tab and signs out, also after a failure or Ctrl+C. Its session is called "Carrel live check".

It ends with a list of what passed and failed, and exits with 1 if anything failed. It uses the same address and login as `mise run admin` and never prints them. Without a password it borrows the session that `mise run admin -- sign-in` saved: then it doesn't sign in or out at all, the guard refuses those requests too, and the session stays. Screenshots go to `data/live-check/`, which git ignores. They show your library, so don't share them.

If the first two lines (`healthz` and `mcp without a token`) fail and the rest passes, the server was still restarting. Run it again.

To look at something else, add it to `apps/admin/src/live/walk.ts` rather than writing a separate script. Try it on your dev server first by setting `CARREL_URL`, `CARREL_EMAIL` and `CARREL_PASSWORD`.

## Deploying from the terminal

`mise run deploy` deploys your server through your hosting platform's **deploy webhook** and waits until it is back:

```sh
mise run deploy                # deploy main and wait for the server to restart
mise run deploy -- --force     # deploy even while jobs are running
mise run deploy -- --no-wait   # return once the deploy has started
```

It shows the commit it will deploy (the tip of `origin/main`, with a note if you have local commits that aren't pushed), refuses while jobs are running, calls the webhook with a push event for the branch, and waits until `GET /status` reports a new `startedAt`. A scan that was running starts again after the restart.

The webhook URL is the only deploy credential it needs, and it can only start a deploy of that one app. Put it in `CARREL_DEPLOY_WEBHOOK`, in the environment or in `admin.env` or `dokploy.env` in the Carrel config folder, and keep the file private. Set `CARREL_DEPLOY_BRANCH` if the platform deploys a branch other than `main`.

```sh
# ~/.config/carrel/dokploy.env  (chmod 600)
CARREL_DEPLOY_WEBHOOK=https://dokploy.example.com/api/deploy/compose/<token>
```

On **Dokploy** the URL is on the app's **Deployments** tab. Dokploy only accepts it while the app's **Autodeploy** setting is on. That doesn't make pushes deploy on their own unless something else calls the webhook, such as a GitHub webhook on the repository, so with none set up, deploys still happen only when you run `mise run deploy`. Other platforms with a deploy webhook that accepts a GitHub-style push work the same way.

## Building the Android app

### Locally

```sh
mise run apk
```

This runs `expo prebuild --clean` and a Gradle release build, and writes a signed APK to `dist-apk/carrel-<version>.apk`. No Expo account is needed. Options: `SKIP_PREBUILD=1` reuses the existing `android/` folder, `SKIP_DEPS=1` skips rebuilding the workspace packages.

The APK is signed with a release key kept outside the repository, in the Carrel config folder: `~/.config/carrel` by default, or wherever `CARREL_CONFIG_DIR` points. The first `mise run apk` creates `carrel-release.keystore` and its password file `keystore.env` there. Back up that folder and copy it to any machine you build releases on: Android only installs an update signed with the same key.

### On Expo Build (EAS)

```sh
mise run apk:eas                          # build the signed APK on Expo Build -> dist-apk/carrel-<version>-eas.apk
mise run update -- "Fix the reader font"  # ship JS/asset changes over the air to installed production builds
```

These need Expo access: `EXPO_TOKEN`, or a token in `expo.token` (chmod 600) in the Carrel config folder, or an `eas login` session. EAS signs with the same release key once it is uploaded as the project's Android credential, so EAS and local APKs install over each other.

Updates only reach builds with the same native fingerprint: anything that changes native code or `app.config.ts` needs a new APK (bump `version` and `versionCode`). The full release flow, including forks, channels, rollbacks and signing, is on [Deploying](Deploying#android-app-releases).

## Working with Claude Code

The repository enables Expo's official Claude Code skills in `.claude/settings.json`.

## Reporting bugs and requesting features

Use [GitHub Issues](https://github.com/oddrationale/carrel/issues).
