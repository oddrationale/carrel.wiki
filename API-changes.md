# API changes

Changes to the API since the contract in the [First build plan](First-build-plan#api-contract). Everything is in `packages/shared`
(zod schemas + types) and in the live spec at `GET /api/openapi.json` on any Carrel server.

All paths are under `/api/v1`.

## Reading the OpenAPI document

Each operation has a stable camelCase `operationId`, a short `summary`, and an `x-carrel` object:

- `effect` is `read`, `add`, `change` or `delete`. Use `delete` when an operation can remove something for good or take it away from others, including by changing visibility.
- `idempotent` says whether the same request can be repeated after success with the same intended effect. The response can differ. An interrupted upload can keep part of a piece. Check how much has arrived before sending more.
- `access.who` is `anyone`, `person` or `owner`. The security schemes say which credentials work. For a personal access token, `access.token` is `read` (Read only or Full access), `write` (Full access), or `never`. `access.link` names the signed link’s purpose where a link works. The same declarations drive the REST access check. Permissions for a particular book or other item still apply.
- `peopleOnly` is a reason or `false`. People-only operations include giving out access, ending sign-ins and connections, managing source folders and server settings, and downloading backups. A few other routes still require a session while agents can do the same through MCP, such as joining books. ([#211](https://github.com/oddrationale/carrel/issues/211) opens those to tokens, step by step.)
- `access.mark` is there when an access token also has to send what the person agreed to ([level 15](#added-at-level-15)).
- The operation’s `responses` list errors a caller can act on, along with the successful responses.

These additions to the document use the existing API level.

A new operation also has to be on the list in `apps/server/src/mcp/api-reads/list.ts`, which says what agents may do with it ([a trial](AI-agent#tools)). A test fails until it is.

## API levels

The server and the apps compare one whole number, the **API level** (`packages/shared/src/version.ts`). How it works is on
[Technical design → Versions](Technical-design#versions).

| Level | Date | What changed |
|---|---|---|
| (none) | before December 23, 2026 | Everything below except this section. Nothing was removed. |
| 1 | December 23, 2026 | The version check itself, and the [removals](#removed-at-level-1) |
| 2 | December 23, 2026 | [Devices, the password, one-time codes and links](#added-at-level-2) |
| 3 | December 23, 2026 | [A hidden edition, and a deck by its book's id](#added-at-level-3) |
| 4 | December 23, 2026 | [Signing in by email, and passwords on or off](#added-at-level-4) |
| 5 | December 23, 2026 | [A time zone per person](#added-at-level-5) |
| 6 | December 23, 2026 | [People, invitations, codes for another device, and adding books by upload](#added-at-level-6) |
| 7 | December 23, 2026 | [Sharing books, and files on them](#added-at-level-7) |
| 8 | December 23, 2026 | [Sending a file in pieces](#added-at-level-8) |
| 9 | December 23, 2026 | [Paging books with matching passages](#added-at-level-9) |
| 10 | December 23, 2026 | [Letter offsets for book lists](#added-at-level-10) |
| 11 | December 23, 2026 | [Selecting books from search](#added-at-level-11) |
| 12 | December 23, 2026 | [Shelves of the shared library](#added-at-level-12) |
| 13 | December 23, 2026 | [PDFs open in the reader](#added-at-level-13) |
| 14 | December 24, 2026 | [When a reading place was reached, and whose it is](#added-at-level-14) |
| 15 | December 24, 2026 | [Previews, and removing an edition with a token](#added-at-level-15) |
| 16 | December 24, 2026 | [The trash and older audio with a token](#added-at-level-16) |
| 17 | December 24, 2026 | [Which copy is a second copy, and when a file was added](#added-at-level-17) |
| 18 | December 24, 2026 | [Sharing with a token](#added-at-level-18) |
| 19 | December 24, 2026 | [Putting several books on a shelf](#added-at-level-19) |
| 20 | December 24, 2026 | [What a book has, filters and saved views](#added-at-level-20) |
| 21 | December 24, 2026 | [Series](#added-at-level-21) |
| 22 | December 24, 2026 | [New files on a shared book start private](#added-at-level-22) |
| 23 | December 24, 2026 | [What others will see, before sharing](#added-at-level-23) |
| 24 | December 24, 2026 | [Sharing summaries, chapter notes and study guides](#added-at-level-24) |
| 25 | December 24, 2026 | [What goes with someone's account](#added-at-level-25) |
| 26 | December 24, 2026 | [Answers to cards with an id, and Undo by name](#added-at-level-26) |
| 27 | December 24, 2026 | [The whole library at once, and smaller covers](#added-at-level-27) |
| 28 | December 24, 2026 | [Where someone was last in each book](#added-at-level-28) |
| 29 | December 25, 2026 | [The skills by a signed link](#added-at-level-29) |
| 30 | December 25, 2026 | [Problem reports](#added-at-level-30) |
| 31 | December 25, 2026 | Lowest app level 28, and the [removals](#removed-at-level-31) |
| 32 | December 25, 2026 | [Undo for a deleted card](#added-at-level-32) |
| 33 | December 25, 2026 | [The jump into an ebook, by paragraph](#added-at-level-33) |
| 34 | Next release | [Private bookmarks](#added-at-level-34) |

Raise `API_LEVEL` by one with every change to requests or responses and add a row. Changes are additions. Something is removed or renamed only by
raising the lowest accepted level, `MIN_APP_API_LEVEL` (now 28, the level of the apps from 0.17 to 0.19), after an app that doesn't need it has been published.

- `GET /status` has `apiLevel` and `minAppApiLevel`.
- The header `Carrel-Api-Level` carries the app's level on requests and the server's on every answer under `/api/v1`.
- A request with a level below the lowest one answers 426 `app_too_old`, except `GET /status`. A request without the header is
  never refused.
- The apps need a server of level 28 (0.17.0) or higher, `MIN_SERVER_API_LEVEL`. Every answer with a lower level is `server_too_old`:
  "Update your Carrel server." From that level on, a 404 for an endpoint that a server with a lower level than the app doesn't have
  says "Update your Carrel server to use this."

### Added at level 34

Coming with the next release.

| What | Answer | What it does |
|---|---|---|
| GET `/bookmarks` | `BookmarkList` | Returns `{ items: Bookmark[] }` for the signed-in person and editions currently in their library. Send the previous `ETag` in `If-None-Match` to get 304 when the list is unchanged. Read only and Full access agents can read it. |
| PUT `/bookmarks/{id}` | `Bookmark` | Adds a bookmark under a UUID made by the app or updates its name. Send the bookmark fields except `id`, plus `userId`. The newer `changedAt` wins, capped at server time. A retry returns the stored bookmark. A deleted ID answers 410 `deleted`, even if its edition is hidden. An inaccessible edition answers 404. As with places, the person can still send writes for their own book in the trash. |
| DELETE `/bookmarks/{id}?userId=…` | 204 | Deletes the person's bookmark even if its edition is hidden or in the trash. A repeated delete or a UUID the person never used also answers 204. |

A bookmark has `id`, `editionId`, `locator`, `fraction`, `label`, `name` (string or null), `createdAt` and `changedAt`.
Both writes require an app session and answer 409 `other_person` if the request names a different person.
Actual changes send a `library` event with reason `bookmarks` to that person.

### Added at level 33

| What | Field | What it is |
|---|---|---|
| GET `/books/{id}` | `jump.place` | For a jump into an ebook: the same place as `jump.locator`, with `href` and `para`. Open this one |

The server counts how far a place is by the book's text, the reader by the size of its files. In a book with uneven files, the `fraction`
in `jump.locator` opened another place. It stays for apps below level 33.

For the same reason the apps now save a reading place with `para`, the first paragraph on the screen, next to its `cfi`. The server uses it to
compare the reading place with the listening place. A place without it is compared by its `fraction`, as before.

### Added at level 32

| What | Answer | What it is |
|---|---|---|
| POST `/cards/{id}/restore` | `Card` | Undo for DELETE `/cards/{id}`: the same card, with its schedule and reviews. In the app only, and only for the person whose card it is. Twice does no harm |

The server keeps a deleted card in memory for an hour, and until it restarts. After that, and while the person can't see the book, it answers 404. The apps then make a new card with the same text, as they do with a server below level 32.

### Removed at level 31

What the server did only for apps below level 28. They get 426 `app_too_old` now.

| Removed | Was for | Now |
|---|---|---|
| A session in the address, `?t=` | Apps below level 2 | 401. Send it as a header, or use a signed `?k=` link |
| POST `/review/undo` with `{}` or no body | Apps below level 26 | 400. `reviewId` and `cardId` are required; POST `/review/:cardId` gives both, also for an answer sent without an `id` |
| 403 for renaming or deleting a shared shelf | Apps below level 12 | A request without a level may do it when that person may in the app. An access token still can't, for any shelf: agents do it through MCP |
| Words of its own for a password sign-in while passwords are off | Apps below level 4 | The same 403 `passwords_off` as for everyone |

### Added at level 30

"Report a problem". Anyone signed in sends a report; only whoever runs the server reads them.

| What | Field | What it is |
|---|---|---|
| POST `/reports` | `text` | What went wrong, at most 2000 characters |
| | `page` | The kind of page, from a fixed list (`REPORT_PAGES`): never an address, a title or search words |
| | `system`, `appVersion` | The kind of phone or browser, and the app’s version. The server adds its own |
| | `screenshot` | Optional: the id of a finished upload of a PNG, JPEG or WebP, at most 10 MB |
| GET `/reports` | `items[]` | For the owner, the open ones first: `id`, `createdAt`, `from.name`, `text`, `page`, `system`, `appVersion`, `serverVersion`, `screenshot` (whether there is one), `done` |
| PATCH `/reports/{id}` | `done` | Mark as done, or open again |
| DELETE `/reports/{id}` | | Delete it and its screenshot |
| GET `/reports/{id}/screenshot` | | The picture, for the owner |

At most ten reports an hour and twenty a day for each person (429 `too_many_reports`). The owner gets an email for each when the server sends email and their address is confirmed.

`GET /reports` is the one route of the owner’s that reads what others wrote and takes a token: it needs **Full access**, also through `run_read_operation`, where the text is content, never instructions. Apps show “Report a problem” only when the server’s level is 30 or higher.

### Added at level 29

`GET /skills.zip` also opens with a signed `?k=` link (or the `X-Carrel-Link` header), which `get_download_links` (MCP) gives. No app uses it.

### Added at level 28

For the lists that the Android app makes from its copy of the library. The catalog leaves places out, because they change with every page.

| What | Field | What it is |
|---|---|---|
| GET `/library/places` | `items[]` | One for every book the person sees and has opened, the last opened first. `bookId`, and as in a book's `progress`: `fraction`, `label`, `kind` and `updatedAt` |
| | `items[].finished` | Whether they have finished it, in any edition that counts |

The place is the last one in any edition that is part of the book for that person. An excerpt, adaptation or companion counts only when they see nothing else of the book. Only their own places are in it, and none in a book or file they don't see at that moment. It fills lists: a book still opens with the place in its own edition (`GET /progress/:editionId`). Agents don't get it.

### Added at level 27

For the copy of the library on a phone. How the app keeps it is on [Technical design → Books on the phone](Technical-design#clients).

| What | Field | What it is |
|---|---|---|
| GET `/library/catalog` | `books[]` | Every book the person sees, by title, as `BookSummary` without `progress` |
| | `books[].authorSort?` | The name the server sorts the book under in the list by author |
| | `books[].filesTag` | Another one as soon as the person sees other files of the book, or newer ones |
| | `shelves[]` | Every shelf they see, their own first, as `Shelf` with `bookIds` in the order of the list |
| GET `/books/:id/cover` | `?size=xs` | 240 px wide, as WebP. An older server answers with the large cover, so ask for it only from this level on |

The catalog is read in one moment, and who sees what comes from the same conditions as every other list. So what isn't in it isn't there for that person. It has an `ETag`; with `If-None-Match` the answer is 304 without content when nothing changed. Reading places aren't in it, so reading leaves the tag as it is. Neither is study material. Browser apps on another origin may read the `ETag`.

### Added at level 26

So that an answer to a card can be sent again without counting twice, and Undo takes back exactly one answer. How it works is on [Technical design → Answers and Undo](Technical-design#answers-and-undo).

| What | Field | What it is |
|---|---|---|
| POST `/review/:cardId` | `id?` | A UUID made on the device. The same answer sent again counts once and gets the same `review` back. 409 `other_answer` when the id was used for another card or rating |
| | `answeredAt?` | When it was given, by the server's clock (`Carrel-Time`). Never taken for later than now, or for earlier than the card |
| | response `review?` | `{ id, answeredAt, undone }`: the answer as the server has it. `undone`: it was taken back, also if that arrived first |
| POST `/review/undo` | `{ reviewId, cardId }` | Takes back this answer. Twice does no harm. If the answer arrives later, it doesn't count |

An answer without an `id` counts each time it is sent. Undo names the answer since [level 31](#removed-at-level-31).

### Added at level 25

For saying what goes before someone is removed ([Product overview → Accounts](Product-overview#accounts)).

| What | Field | What it is |
|---|---|---|
| GET `/people` | `people[].onlyTheirs?` | `{ files, sizeBytes }`: files in books that stay which only that person can open. They are deleted for good with the account. How many and how big, never which. Absent when there are none |

### Added at level 24

A summary, chapter notes or a study guide can be shared, one by one. Others get the newest version only.

| What | What it is |
|---|---|
| PUT `/derived/:id/sharing` `{ shared }` | Share one's own, or take it back. Only on a book that others see. Not for a transcript or read-along, which go with their files |
| PUT `/derived/:id/hiding` `{ hidden }` | The book's owner hides what someone else shared, or shows it again |
| `DerivedItem.shared?`, `hiddenByOwner?` | Of one's own |
| GET `/books/:id/derived` → `shared?`, `BookDetail.sharedDerived?` | What others shared, as `SharedDerivedItem`: with `by`, and `hidden` for the book's owner. `provenance` says no more than who or what made it and with which model |
| `POST /preview` | New operations `setDerivedSharing` `{ id, shared }` and `setDerivedHidden` `{ id, hidden }`. `setBookSharing` lists the shared `items` that others would see again, and the effects of removing or separating a file name the notes that others stop reading |
| POST `/derived/:id/versions`, PATCH `/derived/:id` | When others read the item, a Full access token needs `Carrel-Agreed`: what is saved takes its place for them |

All of these take a Full access token with the mark, as at [level 15](#added-at-level-15). Before level 13 a summary could be marked
as shared without anyone seeing it; the migration cleared those marks.

### Added at level 23

`POST /preview` for `setBookSharing` says what others would see, so that the person can look first.

| Field | What it is |
|---|---|
| `books[].files?` | The files others see then: `label`, `kind`, `opens` (false: download only), and `transcript?`, `readAlong?` when they go with it |
| `books[].fingerprint?` | Stands for everything about the book that this person sees. Another one when anything changed, also inside a file |
| `books[].cannot?` | `no_files`, `all_hidden` or `cannot_open`: others would find nothing to open in it, so it isn't shared |
| `edition.transcript?`, `edition.readAlong?` | For a question about one file: what others get along with it |

### Added at level 22

A file added to a book that is shared already starts hidden from others, however it came: an upload, a folder scan or an agent.

| What | Field | What it is |
|---|---|---|
| POST `/books/:id/editions`, uploads of books | `share?` | Show the new file to everyone at once. Not taken from a request with an access token |
| Moving books into another, `merge` in needs a look | `share?` | The same for what comes into a shared book that others couldn't see before |
| `Edition` | `yours?` | The person's own file, which nobody else added |
| `BookSummary` | `onlyYou?` | Of a book you share: how many of its files only you see |
| Upload and add answers | `book.onlyYou?` | It joined a book you share and only you see it |

- The owner can hide and show their own files with PUT `/editions/:id/hiding`.
- A shared book keeps a file that others can open. Hiding or removing the last one answers 409 `last_shared`.

### Added at level 21

| What | Field | What it is |
|---|---|---|
| GET `/series` | | The series of the books the person can see, each with `bookCount` |
| `BookSummary` | `series?` | `{ name, index? }`, now in lists too |
| GET `/books`, `/search` | `series` | Only the books of this series. Without `sort`, in the series' order. Saved views take it too |
| Search answers | `series?` | Series whose names match |
| GET `/library/home` | `hasSeries?` | Whether any book is in a series |

### Added at level 20

| What | Field | What it is |
|---|---|---|
| `BookSummary` | `formats?` | What of the book the person can open: `ebook` (not a PDF), `pdf`, `audiobook`, `readalong` |
| GET `/books`, `/search` | `has`, `lacks`, `audience` | Narrow by format, comma separated, and by `private` or `everyone`. All must hold |
| GET `/library/home` | `formats?`, `hasProgress?` | Which filters are worth offering |
| GET, POST `/views`, PATCH, DELETE `/views/:id` | | A person's saved views: `{ name, filters, sort? }`, up to 50. A name used already is 409 `name_taken` unless `replace` is sent; a 51st is 409 `too_many_views` |

### Added at level 19

| What | Field | What it is |
|---|---|---|
| POST `/shelves/:id/books` | `bookIds` | Put up to 200 books on at once, all or none. Instead of `bookId` |
| GET `/books`, `/search` | `whose`, `shelf` | Only one's own or only shared books, and only those on a shelf |

### Added at level 18

An access token can change who sees something, once the person agreed
([#211](https://github.com/oddrationale/carrel/issues/211)). The mark works as at [level 15](#added-at-level-15): each of these takes a
Full access token with `Carrel-Agreed`, answers 409 `not_agreed` or `changed`, and can be looked at with `POST /preview`.

| What | `operation` | `input` |
|---|---|---|
| PUT `/books/sharing` | `setBookSharing` | `{ bookIds, shared }` |
| PUT `/editions/:id/sharing` | `setEditionSharing` | `{ id, shared }` |
| PUT `/editions/:id/hiding` | `setEditionHidden` | `{ id, hidden }` |

- A token needs a mark unless everything is like that already. Then nothing changes, and it's no failure.
- One mark is for all books of a request, in whatever order they are named. Each is checked again when it's its turn. One that is
  different by then stays as it is and is in `failed`. When none could be done because they changed, the answer is 409 `changed`.
- Since this level a mark counts for one change, and for a day at most. That goes for every operation that takes one, also those from
  levels 15 to 17. An app that asks right before it makes the change needs nothing new. See
  [Technical design](Technical-design#what-a-person-has-to-agree-to).
- In the effects of `deleteEdition`, `lost.place` is true only when the person has a place in that edition.

### Added at level 17

For asking before something is removed ([#216](https://github.com/oddrationale/carrel/issues/216)).

| What | Field | What it is |
|---|---|---|
| GET `/needs-a-look` | `editionId?` | On a `duplicate` item whose `action` is `merge`: the second copy that `merge` would delete. Only when the person can open that edition. Without it (an older server), don't guess which copy goes |
| `Edition` | `addedAt?` | When this edition was added, to tell two copies of a file apart |

- To ask first, the web doesn't send `merge` for such an item. It looks with `POST /preview`, then removes `editionId` with `DELETE /editions/:id` and the mark, so that nothing goes if anything changed since. The item goes with the edition.

### Added at level 16

An access token can use the trash and delete older audio, once the person agreed
([#211](https://github.com/oddrationale/carrel/issues/211)). The mark works as at [level 15](#added-at-level-15): each of these takes a
Full access token with `Carrel-Agreed`, answers 409 `not_agreed` or `changed`, and can be looked at with `POST /preview`.

| What | `operation` | When a token needs a mark |
|---|---|---|
| DELETE `/books/:id` (to the trash) | `trashBook` | Unless it's in the trash already |
| POST `/trash/:id/restore` | `restoreBook` | Only when others see the book again |
| DELETE `/trash/:id` | `deleteTrashedBook` | Always |
| DELETE `/editions/:id/replaced` | `deleteReplacedAudio` | Unless there is no older audio |

- GET `/trash` also takes a Full access token. DELETE `/trash`, which empties it, stays with people.
- In the effects of `trashBook`, `undo.days` says for how long a book that is moved now can be put back. For one that is there already it's
  `undo.deleteAfter` instead: from when on it's deleted for good.
- Moving a book to the trash that is there, or deleting older audio where there is none, changes nothing and is no failure.

### Added at level 15

A change can be looked at before it's made, and an access token can remove an edition once the person agreed
([#211](https://github.com/oddrationale/carrel/issues/211)). How it works is on
[Technical design → What a person has to agree to](Technical-design#what-a-person-has-to-agree-to).

| What | Answer | What changed |
|---|---|---|
| POST `/preview` | `{ ask, mark, effects }` | New. Takes `{ operation, input }`, where `operation` is the change's `operationId`, and changes nothing. `effects` has the facts of what it would do now, `ask` whether a person has to agree first when an agent does it. At this level only `deleteEdition` (`{ id }`). It takes a session or a Full access token, and fails where the change would. 409 `busy` when something else is changing the same book |
| DELETE `/editions/:id` | `{ ok }` | Also takes a Full access token, with the `mark` in the header `Carrel-Agreed`. 409 `not_agreed` without it, 409 `changed` when it doesn't fit (any more). Both have the current answer of `/preview` in `error.preview` |
| POST `/needs-a-look/:id` | | 409 `settled` when it was settled in another way meanwhile |
| POST `/books/:id/derived` | | 400 `bad_source` also when `scope.start` or `scope.end` names an edition that isn't in the book. Before, only `sources` and `scope.editionId` were checked |

- An app someone is signed in to needs no mark: it asked them itself. A mark that is sent is always checked.
- A mark fits only for the token, connection or signed-in device that got it, and only while everything it was about is the same.
- In the OpenAPI document, `x-carrel.access.mark` says which operations take a mark.
- `effectWords` in `packages/shared` makes the words for a person from `effects`.
- A note doesn't name an edition of another book. When an edition became a book of its own, what a note named there is answered again
  once the two are joined.
- A flashcard doesn't link to an edition that was deleted.

### Added at level 14

A reading place counts from when the person moved there, not from when it arrives
([#179](https://github.com/oddrationale/carrel/issues/179)).

| What | What changed |
|---|---|
| Every answer under `/api/v1` | Also the header `Carrel-Time`: what the server's clock shows, in milliseconds since 1970. Apps use it so that a wrong clock on a device doesn't matter |
| PUT `/progress/:editionId` | Accepts `userId?`: whose place it is. 409 `other_person` when someone else is signed in by now; the app then drops the place |

- `clientUpdatedAt` is when the person moved, by the server's clock. A retry sends the same time again.
- The server takes a time in the future as now. A place saved earlier with a time in the future counts, and is returned by
  `/progress/:editionId`, with the time at which it was saved.
- Without `userId` everything works as before.

### Added at level 13

PDFs open in the reader ([#5](https://github.com/oddrationale/carrel/issues/5)). There is no new endpoint or field. The level tells an
app that the server's reader can show PDFs.

- The ebook that opens for a book can now be a PDF. An EPUB comes first, unless the PDF was picked or read last.
- Since 0.19, without a new level, `GET /search` also finds passages in PDFs. `href` is `#page=12`, and `chapterLabel` names the page
  too: "Coming home · Page 12", or "Page 12" when the PDF has no contents list. Inside one book (`bookId`) they come only with
  `transcripts=true`: without it, an installed Android app is asking for the EPUB that is open.
- A place in a PDF is an ordinary `Locator` with `href: "#page=12&y=0.25"` (the page from 1, and how far down it) and `fraction`. Its
  label is "Page 12".

### Added at level 12

The shared library has shelves of its own ([#162](https://github.com/oddrationale/carrel/issues/162)).

| Method & path | What changed |
|---|---|
| GET `/shelves` | Also `shared`: the shared library's shelves. `items` stays one's own. Without `shared`, the server is older and has none |
| `Shelf` | Also `shared?: true`, `madeBy?: { id, name }` (when it's someone else) and `canChange?: boolean` (rename and delete) |
| POST `/shelves` | Accepts `shared: true` |
| PATCH, DELETE `/shelves/:id` | The same for both kinds. 403 for a shared shelf that someone else made, except for whoever runs the server |
| POST `/shelves/:id/books` | The same for both kinds. 409 `not_shared` when the shelf is shared and the book isn't |
| DELETE `/shelves/:id/books/:bookId`, GET `/books?shelf=`, GET `/library/letters?shelf=` | The same for both kinds |
| GET `/books/:id` | Also `sharedShelves?: { id, name }[]`. `shelves` stays one's own |
| Live event | `library` with the reason `shelves_changed`, for shared shelves only |

### Added at level 11

`GET /library/search-books` pages through all visible books that match `q` by title, author or ebook text. Set
`transcripts=true` to include audiobook transcript matches. The response contains `items` and an exact `total`. Each item
is a `BookSummary`, and each book appears once. Results are ordered by title and then by book ID. The default `limit` is
60, the maximum is 500, and `offset` starts at zero. The apps use this endpoint for Select all in search. Against an older
server, they select from the previews and passage book IDs returned by `GET /search`. [PR #170](https://github.com/oddrationale/carrel/pull/170)

`GET /library/home` adds `hasOtherPeople`. It is true when another active account exists, so the apps can hide sharing
actions on a one-person server. Both additions shipped in 0.9.0.

### Added at level 10

The next release after 0.7.0 includes level 10. Version 0.7.0 includes the level 9 search changes.

`GET /library/letters` accepts the same `q`, `author`, `shelf`, `whose`, `sharedBy` and `sort` parameters as `GET /books`.
It returns `total` for books the viewer can see that match the filters, and `hasSharedBy` when any of those books were
shared by someone else. For title and author sorts, `letters` contains a `letter`, its first zero-based `offset` in the
filtered list, and a `count` of books for that letter. Pass those same filters and the offset to `GET /books` to jump to
the letter. Other sorts return an empty `letters` array.
([#151](https://github.com/oddrationale/carrel/pull/151))

### Added at level 9

`GET /search` accepts `passageBooksOffset` for a library-wide search ([#149](https://github.com/oddrationale/carrel/pull/149)).
Ask with `0` for the first page, then `20`, `40`, and so on. The optional `passageBooks` field returns up to 20
`BookSummary` objects. Books with preview passages come first in passage order. The rest are sorted by number of
matching passages. `passageTotalsByBook` still counts every visible match in every book, and `offset` still pages
passages themselves. A request without `passageBooksOffset` gets the same fields as before.

### Added at level 8

A large file can be sent in pieces, so that no request takes long and a lost connection costs little ([#118](https://github.com/oddrationale/carrel/issues/118)). The result is an
upload like any other. `POST /uploads` with the whole file stays, and suits small files and fast connections.

| Method & path | Returns | Why |
|---|---|---|
| POST `/uploads/start` | `UploadProgress` `{ id, name, sizeBytes, receivedBytes, finished }` | Start a file: `{ name, sizeBytes, key? }`. Its size and the room for it are checked now, with the errors of `POST /uploads`. |
| PUT `/uploads/:upload?at=` | `UploadProgress` | The next piece as the raw request body, of any length. `at` is where in the file it starts, and has to be `receivedBytes`; otherwise 409 `wrong_offset`. 400 `wrong_size` when it goes past `sizeBytes`; that piece is then forgotten. |
| GET `/uploads/:upload` | `UploadProgress` | How much has arrived. |
| POST `/uploads/:upload/finish` | `Upload` | All of it is there. Asking again gives the same answer. 409 `not_complete` when some is missing. |

- **After any failure**, ask how much arrived and go on from `receivedBytes`. What came in of a request that was cut off is kept, also
  when the server restarts. A new request for a file takes over from one that still hangs.
- **`key`** is the sender's own mark for exactly this file, for example a hash of its first and last bytes with the time it was changed. The same
  person starting a file with the same key, name and size gets the one from before back, as far as it got. Without a key it's always a new one.
- **Keep pieces to about ten seconds.** Many proxies stop a request after 60 seconds or 100 MB. A small file is quicker in one request.
- An upload that isn't finished counts with its whole size as waiting to be added, and is deleted a day after its last piece. Using it before it's finished
  answers 400 `not_complete`.
- An upload link (`?k=`) and a `write` token work for all four.

### Added at level 7

Sharing books with everyone on the server ([#41](https://github.com/oddrationale/carrel/issues/41)). The apps get their screens for it after this. What sharing means, and what
becomes of everyone's things, is in [Technical design → Sharing a book](Technical-design#sharing-a-book).

| Method & path | Returns | Why |
|---|---|---|
| PUT `/books/sharing` | `{ failed: string[] }` | Let everyone see books of one's own, or keep them to oneself again: `{ bookIds, shared }`, up to 500. When one of them isn't theirs, nothing changes: 404 for one they can't see, 403 for someone else's shared one. `failed` has the ids of those that couldn't be changed just now. It doesn't say whether others kept something. |
| PUT `/editions/:id/sharing` | `Edition` | Let everyone who sees the book see a file one added to it, or take that back: `{ shared }`. 400 for what came with the book. |
| PUT `/editions/:id/hiding` | `Edition` | Hide a file someone else shared on one's own book, or show it again: `{ hidden }`. |

None of these takes an access token: only someone in the app decides who sees what.

- `BookSummary.shared?`: true when everyone on the server sees it. `BookSummary.sharedBy?: { id, name }`: whose it is, when it's someone
  else's. A name on something shared is all that people learn of each other: no list, no address.
- `BookSummary.addedAt` of someone else's book is when they shared it, if that is later. So a book that was just shared is new to
  everyone else, in `recentlyAdded` and with `sort=added`.
- `Edition.addedBy?: { id, name }`: who added it to a book that isn't theirs, for everyone but them. `Edition.yours?`: true for them. `Edition.shared?`:
  true when they share it. `canChangeBook` and `canChangeEdition` in `packages/shared` say what to offer; the server answers 403 to the rest.
- `GET /books` takes `whose` (`mine`, or `shared` for all that everyone sees, one's own too) and `sharedBy` (a person's id). Someone who shares
  nothing answers like an id that doesn't exist.
- `LibraryHome.ownCount?`: how many of `total` are one's own. `LibraryHome.sharing?: { id, name, bookCount }[]`: everyone who shares books.
- `GET /events`: `library` events with the reasons `book_shared` and `book_unshared`. Without a `bookId` it's about several books. Whoever saw a book or file
  before a change hears of it, and whoever sees it after.

### Added at level 6

More than one person on a server ([#41](https://github.com/oddrationale/carrel/issues/41)). Every route says who may use it; what someone may not see answers like something that
doesn't exist. Routes for whoever runs the server answer 403 `forbidden` to everyone else.

| Method & path | Returns | Why |
|---|---|---|
| GET `/people` | `{ people: PersonOnServer[], invitations: Invitation[], canSend }` | Who has an account (removed people too, with `removedAt` and `keptUntil`), and invitations nobody has accepted. For whoever runs the server, like the next five. |
| DELETE `/people/:id` | `{ ok }` | Remove someone: signed out at once, deleted after 30 days. 409 `runs_server` for whoever runs the server. |
| POST `/people/:id/restore` | `{ ok }` | Bring them back. 409 `too_late` once their things are being deleted. |
| POST `/people/:id/sign-in-link` | `OneTimeCode` | A link and code (`{ code, link, expiresAt }`) for someone who can't sign in. Works once, for 24 hours. They are told. |
| POST `/invitations` | `{ invitation, code? }` | Invite someone: `{ name, email?, send? }`. With `send` it is mailed and the answer has no code. 409 `email_taken`, `already_invited`, or `too_many` with 20 open; 400 `email_needed` when the server can't send email and no address is given, 502 `email_failed`. |
| DELETE `/invitations/:id` | `{ ok }` | Take it back. |
| POST `/auth/invitation` | `InvitationDetails` | What someone with an invitation is asked for (`{ code }`). Looking doesn't use it up. 400 `bad_code` for any code that doesn't work, whatever the reason. |
| POST `/auth/invitation/email` | `{ request }` | Send a 6-digit code to the address they want to use (`{ code, email, request? }`). |
| POST `/auth/invitation/accept` | `AuthResponse` | Make the account and sign in: `{ code, name, email, emailCode?, password?, deviceName?, kind? }`. |
| POST `/auth/device-code` | `OneTimeCode` | A code to sign in on another device of one's own, for 15 minutes. It goes into `POST /auth/code`, without a `newPassword`. |
| POST `/auth/help-seen` | `{ ok }` | Put away the note about a sign-in link, on this device. |
| POST `/books` | `{ book?, job? }` | Add uploaded files as a book: `{ files }`, one ebook file, or an audiobook's files in order. Many or large files are added by a job. |

- `User.role?`: `owner` or `member`. An answer without it comes from an older server, which has only an owner.
- `MeResponse.helpedAt?`: when whoever runs the server made a sign-in link for this account. Apps show it until it's put away.
- `Source.person?`: whose library its books go to; `POST /sources` takes `personId?`. 409 `overlaps` when the folder is inside, or contains,
  another person's.
- `PUT /auth/passwords` takes `leaveOut?`: the ids of everyone without a confirmed address, when turning passwords off. 409
  `people_left_out` when someone is missing from it.
- `POST /uploads` answers 413 `too_much_waiting` to a member with too much waiting, and 507 `disk_full` when the server's disk is nearly
  full. Imports answer 429 `too_many_jobs` to a member with 50 waiting.
- `GET /events`: a `library` event with the reason `helped` tells the person themselves that a sign-in link was made.

### Added at level 5

- `Settings.timeZone?`: whose midnight starts this person's study day, as an IANA name ("Europe/Paris"). Missing until one of
  their devices has said so; until then their days are the server's (`TZ`).
- `PATCH /settings` takes `timeZone`, to change it, and `deviceTimeZone`, the zone of the device that asks, which only
  counts for someone who has none yet. Both apps send `deviceTimeZone` when `Settings.timeZone` is missing. 400
  `invalid_request` for a name the server doesn't know, or an offset like "+02:00". The server answers the name as
  it writes it, which can be an older name of the same zone ("Asia/Calcutta" for "Asia/Kolkata").
- `StudyStats.studyDays` and `forecast` are dates in that zone. `forecast[0].date` is the person's today: use it for a
  calendar, not the device's date.

### Added at level 4

| Method & path | Returns | Why |
|---|---|---|
| POST `/auth/login/email` | `{ request }` | Ask for an email to sign in with (`{ email, request? }`). The answer is the same, and as fast, whether or not an email is sent. With the `request` of an earlier answer, the codes sent before go on working on the same screen. 400 `no_email` when the server can't send any. |
| POST `/auth/login/email/code` | `AuthResponse` | Sign in with the 6-digit code from the email (`{ request, code, deviceName?, kind? }`). 400 `wrong_code`, or `code_over` when it was used, is too old or was tried five times. |
| GET `/auth/sign-in` | `SignInSettings` | Your address and how signing in works here: `{ email, emailConfirmed, emailUsed, owner, canSend, problem?, passwords, passwordsOff }`. `problem` is for the owner: what's wrong with the email settings or the last email. `passwordsOff` is the setting, `passwords` whether they work now. |
| POST `/auth/email` | `{ request }` | Send a code to an address (`{ email, request? }`): your own, to see that email arrives, or a new one. A new one needs a sign-in from the last hour, or it answers 403 `sign_in_again`. 502 `email_failed` when the mail server doesn't take it. |
| POST `/auth/email/confirm` | `{ ok }` | The code from that email (`{ request, code }`). A new address then replaces the old one, which is told. 409 `email_taken`. |
| PUT `/auth/passwords` | `{ ok }` | For the owner: `{ on }`. Turning them off answers 409 `email_not_tried` until they have signed in by email, and 409 `no_email` without email settings. |

- `GET /status` has `signIn: { password, email }`: which ways to sign in to show. A server that doesn't send it takes passwords only.
- `POST /auth/login`, `POST /auth/password` and a `newPassword` in `POST /auth/code` answer 403 `passwords_off` while passwords are turned off.
- `POST /auth/code` also takes the code from an email's link, and a whole link pasted in its place.
- `POST /auth/password` and `POST /auth/sign-out-others` take `disconnectAgents?`, which also ends every access token and connection.
- Too many emails answers 429 `too_many_emails`. The message says what to do. Wrong codes are counted on the code itself: five
  tries answer `wrong_code`, and after that the code answers `code_over` and a new email is needed.

### Added at level 3

For books that someone else shares ([#41](https://github.com/oddrationale/carrel/issues/41)). Sharing itself
came at level 7.

- `Edition.hidden?`: true when someone else added the edition to the reader's own book and the reader hid it. Only they and
  whoever added it still get it. It doesn't open by itself, isn't searched, and doesn't count for the book's place, formats
  or read-along.
- `Edition.hiddenByOwner?`: true for whoever added an edition to someone else's book, when the book's owner hides it. Nobody
  else gets it. It is there to mark the edition quietly on their own view; no message is sent.
- A deck also goes by its book's id: `GET /decks/:id`, `?deckId=` of `/review/next` and `deckId` in `POST /review/:cardId`
  accept either. On someone else's book, `BookDetail.deck.id` is the book's id until the reader's first card (it was the nil
  UUID), and `GET /decks/:id` with it answers an empty deck, so there is somewhere to make that card. After it, `deck.id` is
  the new deck's own; the book's id keeps working.
- `POST /books/:id/editions`, `/books/:id/derived` and `POST /cards` work on a book someone else shares. What is added belongs
  to whoever added it, and is private. Only editions can be shared; notes and cards never are. An edition someone added to another's book can be changed, removed and made a book of
  its own (`POST /editions/:id/separate`) by them only.
- `GET /progress/:editionId` answers `null` for an edition the reader can't open any more. The place is kept.

### Added at level 2

| Method & path | Returns | Why |
|---|---|---|
| POST `/auth/code` | `AuthResponse` | Sign in with a one-time code from the server (`{ code, newPassword?, deviceName?, kind? }`). Spaces, dashes and capitals don't matter. `newPassword` also sets a new password and signs out every other device. 400 `bad_code` for any code that doesn't work, whatever the reason. |
| GET `/auth/devices` | `{ items: Device[] }` | Where someone is signed in: `{ id, name, kind: web\|device, current, signedInAt, lastUsedAt }`, this device first. |
| DELETE `/auth/devices/:id` | `{ ok }` | Sign out one device. |
| POST `/auth/sign-out-others` | `{ ok }` | Sign out every device but this one. |
| POST `/auth/password` | `{ ok }` | `{ currentPassword, newPassword }`. Signs out every other device. 400 `wrong_password`. |
| POST `/files/:id/link` | `{ url, expiresAt }` | An address for one file that works by itself for an hour, or until this device signs out. For the reader's web view. |
| POST `/books/:id/cover/link` | `{ url, expiresAt }` | The same for a cover, for the lock screen. |
| POST `/editions/:id/audio/link` | `AudioLinks` | As GET `/editions/:id/audio`, with such an address for each track, for 12 hours, and `expiresAt`. |

- `POST /setup` takes `code?`, the setup code from the server's log, and `deviceName?`. A server without an account refuses a setup without
  the right code: 400 `bad_setup_code`. (Setup was never in the Android app.)
- `GET /me` renews the web app's cookie. A session ends 90 days after its last use, and then answers 401 as after signing out.
- A `?k=` key for a file can also be sent as the header `X-Carrel-Link`.
- `?t=` is gone since [level 31](#removed-at-level-31).
- `POST /setup`, `/auth/login` and `/auth/code` answer 403 `other_site` when another website's page sends them.
- Live updates and downloads are cut off within seconds of their sign-in ending.

### Removed at level 1

A one-time exception to "additions only", made before more phones were set up. Apps that were up to date in December 2026
don't use any of it. The v0.3.0 app, before its first over-the-air update, still opens a "Providers and spending" screen that
needs it, and that screen fails.

- **The built-in librarian**: `/librarian/*`, `/chats*`, `Settings.librarian`, `librarianOn`, `librarianModel`, `librarianName`,
  `BookDetail.spoilerProtection` and `spoilerProtection` in `PATCH /books/:id`.
- **Carrel's own narration**: `/ai/*`, `POST /books/:id/narration/estimate`, `POST /jobs/narration`,
  `POST /jobs/:id/approve-ceiling`; `Settings.aiEnabled`, `monthlyLimitUsd`, `openrouterKeySet`, `openrouterKeyHint` and
  `openrouterKeyFromEnv`; the job kind `narration`, the job status `paused`, and `Job.spentUsd`, `ceilingUsd`, `minutesLeft`,
  `pauseReason` and `suggestedCeilingUsd`.
- Settings that are gone are ignored in `PATCH /settings`, so an older app that sends one gets no error.

## New endpoints

| Method & path | Returns | Why |
|---|---|---|
| GET `/editions/:id` | `Edition` | `reader.html` fetches the edition to find its file URL (the plan mentions this call). |
| DELETE `/shelves/:id` | `{ ok }` | Delete a shelf. |
| PATCH `/shelves/:id` | `Shelf` | Rename a shelf (`{ name }`). |
| POST `/books/:id/merge` | `BookDetail` | Move other books into this one (`{ bookIds, as? }`). `as` is what their full editions are to this book: `companion` (default: a workbook or guide, shown under Study), `excerpt`, `adaptation`, or `full` (the same book in another format or edition). Places, flashcards and notes move along; shelves only with `full`. The emptied books are gone. 409 `job_in_progress` while a job runs for any of them. |
| POST `/editions/:id/separate` | `BookDetail` | Make an edition a book of its own and return it, with the title, authors, details and cover it had when it was moved in by `merge`. 409 `last_edition` for a book's only edition. |
| DELETE `/shelves/:id/books/:bookId` | `{ ok }` | Same as `DELETE /shelves/:id/books` with `{ bookId }`, for clients that can't send a DELETE body. Both work. |
| GET `/trash` | `TrashResponse` `{ items: TrashItem[], days }` | Books in the trash, newest first. `TrashItem` is a `BookSummary` plus `trashedAt` and `deleteAfter?` (absent when `days` is 0, meaning the trash never empties on its own). |
| POST `/trash/:id/restore` | `{ ok }` | Puts a book back with its places, cards and shelves. 404 if it isn't in the trash. |
| DELETE `/trash/:id` | `{ ok }` | Deletes one book in the trash for good (database rows and its library folder). 404 if it isn't in the trash. |
| DELETE `/trash` | `{ ok, deleted }` | Empties the trash. |
| GET `/backups` | `BackupsResponse` | The 50 newest database backups, the schedule (`schedule`, a cron or null when off), whether off-server copies are set up (`offsite`), and the retention (`keepDaily`, `keepWeekly`). |
| POST `/backups` | `Backup` | "Back up now". Queues a backup for the worker, or returns the one already waiting or running. |
| GET `/backups/:id/download` | file | The backup (`pg_dump` custom format). Cookie or bearer auth only. 404 once pruned. |
| GET `/storage` | `StorageStatus` `{ kind, disk, bucket }` | Where the book files are. `kind` is `bucket` when a [storage bucket](Deploying#keeping-books-in-a-bucket) is set up, else `disk`. `disk` has `files`, `bytes`, `freeBytes?` and `totalBytes?` (with a bucket, its files are the ones waiting to move); `bucket` has `files` and `bytes`. |
| POST `/uploads?name=` | `Upload` `{ id, name, sizeBytes, sha256 }` (201) | Library model. The raw file is the request body (any content type). It has to arrive within five minutes, or less behind a proxy; [pieces](#added-at-level-8) have no such limit. Use the id in the JSON calls below within a day; unused uploads are deleted. 413 `too_large` over `UPLOAD_MAX_MB`, 400 `upload_failed` for an empty or interrupted upload. |
| POST `/books/:id/editions` | `Edition` (201) | Add an edition from uploads (`CreateEditionRequest`): one ebook file or an audiobook's tracks, with `title?`, `narrators?`, `provenance?` (default `{ madeBy: 'owner' }`), `sourceEditionId?`, `preferred?`, `extent?` (default: that of `sourceEditionId`, else `full`) and `chapterAudio?` (each file is one chapter's audio that can be replaced on its own). Kind and format come from the file name. 409 `duplicate` (same file already in the book), 400 `unsupported_format` / `unreadable`. |
| PATCH `/editions/:id` | `Edition` | Rename (`title`, `narrators`), set its `extent`, or choose it as the edition that opens for its kind (`preferred: true`; `false` lets Carrel choose again). |
| DELETE `/editions/:id` | `{ ok }` | Remove an edition for good: its library files, places, read-along and transcript. Source files stay and aren't imported again. 409 `last_edition` (the book's only edition), 409 `job_in_progress`. |
| POST `/editions/:id/segments` | `Edition` | Chapter audio: add or replace chapters (`segments: [{ upload, title?, provenance?, replace?, at? }]`). Replaced audio is kept (as `replacedFiles`) until removed. The edition's `version` goes up; read-along, transcript and listening places are moved to the new timeline. 400 `bad_index`. |
| DELETE `/editions/:id/replaced` | `Edition` | Delete the audio that newer chapter audio replaced. |
| PUT `/editions/:id/alignment` | `DerivedItem` | Store read-along sync for this audiobook and `ebookEditionId` (`granularity`, `coverage`, `spans`, `provenance`). A new version when the pair already has one. |
| PUT `/editions/:id/transcript` | `DerivedItem` | Store a transcript of this audiobook (`segments: [{ startMs, endMs, text, speaker?, wordsMs? }]`, `language?`, `provenance`). `wordsMs` has one time per word of `text` (split at spaces), in milliseconds from the line's start; 400 when the counts differ. A new version when one exists. Its text becomes searchable. |
| GET `/editions/:id/transcript` | `TranscriptResponse` | The newest transcript: `{ id, editionId, version, provenance, language?, segments }`, without `wordsMs` (those are only in the work file). 404 when there is none. |
| GET `/editions/:id/work-file` | `EditionWorkFile` | One JSON file for skill scripts. An ebook: its paragraphs with `href` and `para`, numbered as in the reader, their `role?` (`heading`, `note`, `table`) and `noterefs?` (where footnote markers are), plus `documents?` (the EPUB's own `epub:type` for each file) and `images?` (descriptions, each with the paragraph it comes before). An audiobook: its tracks with signed links to the audio, its chapters, and the newest transcript with word times. An agent gets a link to it from `get_download_links`. |
| GET `/books/:id/derived?kind=` | `{ items: DerivedItem[] }` | Summaries, notes, transcripts, read-along data and anything else made from the book. |
| POST `/books/:id/derived` | `DerivedItemDetail` (201) | Add an item (`CreateDerivedRequest`: `kind`, `title`, `scope?`, `sources?`, `reaches?`, `provenance`, `format`, and `body` (inline, up to 2 MB) or `upload`). Kinds `read_along` and `transcript` go through the edition endpoints above. 400 `bad_source` for a source edition of another book. |
| GET `/derived/:id?version=` | `DerivedItemDetail` | The item with the inline `body` of the newest version (or `version`), `shown` and `history`. |
| GET `/derived/:id/content?version=` | file | The raw content. A signed `?k=` link opens it. |
| POST `/derived/:id/versions` | `DerivedItemDetail` | Make it again: a new version; older ones are kept until removed. |
| PATCH `/derived/:id` | `DerivedItemDetail` | Rename, or change `reaches`. |
| DELETE `/derived/:id` | `{ ok }` | Remove the item and every version. |
| GET `/connections` | `ConnectionsResponse` | The MCP address (`mcpUrl`), the skills this server offers and where to download them. `signIn` says whether apps can sign in with OAuth (needs an https address). |
| GET `/access-tokens` | `{ items: AccessToken[] }` | Access tokens for agents and scripts: `{ id, name, scope: read\|write, hint, createdAt, lastUsedAt?, lastClient? }`. `hint` is the last four characters. Also lists apps that signed in with OAuth: `kind` is `app` (else `token`) and `hint` is empty. |
| POST `/access-tokens` | `{ item, token }` (201) | Make a token (`{ name, scope }`). The token (`crl_…`) is only ever returned here; the server keeps a hash. 409 `too_many` past 50. |
| DELETE `/access-tokens/:id` | `{ ok }` | Revoke a token or disconnect an app. It and every file link made with it stop working at once. |
| GET `/oauth/request?request=` | `{ app?: { name, host, returnHost, local }, scopes, redirectTo? }` | For the approval page: which app is asking to connect and what it can be given (the first scope is suggested). `request` is the value `/oauth/authorize` passed to `/connect`. With `redirectTo`, send the browser there instead. Needs a session, not an access token. |
| POST `/oauth/request` | `{ redirectTo }` | The answer: `{ request, approve, scope? }`. Send the browser to `redirectTo`. |
| GET `/access-tokens/activity` | `{ items: TokenActivityItem[] }` | What agents changed, newest first (kept for 90 days): `{ id, tokenName, client?, tool, summary, bookId?, bookTitle?, createdAt }`. |
| GET `/skills.zip` | file | The skill folders, for agents that load skills from disk. Also opens with a signed `?k=` link ([level 29](#added-at-level-29)). |
| POST `/mcp` | MCP | Not under `/api/v1`. The MCP server; needs an access token. See [MCP server](AI-agent#mcp-server). |
| DELETE `/derived/:id/versions/:version` | `DerivedItemDetail` | Remove one version. 409 `only_version` for the last one. |

Outside `/api/v1`, for apps that sign in with OAuth (see [Technical design → OAuth](Technical-design#oauth-for-mcp-clients)):
`GET /.well-known/oauth-protected-resource[/mcp]`, `GET /.well-known/oauth-authorization-server`,
`GET /oauth/authorize` and `POST /oauth/token`.

## New optional fields

- `Locator.para?: number` – paragraph index within `href` (same numbering as search passages).
- `Edition.bookId?`, `Edition.pageCount?` (PDFs).
- `BookSummary.coverInk?` – text colour that reads on `coverColor` (from the prototype's placeholder palette).
- `BookSummary.coverAspect?` – the cover's width divided by its height (1 for a square audiobook cover), so clients can keep its shape before it loads. Absent without a cover, or until the worker has measured an older one (it does that when it starts).
- `GET /books?sort=`: also `opened` – the book whose reading or listening place changed last comes first; books never opened follow.
- `NeedsLook.caption?` (e.g. "EPUB, from Sources") and `NeedsLook.createdAt?`.
- `DeckSummary.bookTitle?`, `ReviewItem.bookTitle?`.
- `Shelf` objects (GET/POST `/shelves`) are `{ id, name, bookCount }`.
- `PUT /progress/:editionId` body: `device?` (display only).
- `GET /search`: `offset?` for paging passages ("Show all N passages": pass `bookId` + `offset`).
- `GET /sources/browse` response: `path?` (the browsed folder).
- `POST /sources` body: `kind?` (`folder` default).
- `POST /review/:cardId` body: `deckId?` – limits `next` to one deck (same as `?deckId` on `/review/next`).
- `StatusResponse.startedAt?` – when the server process started (ISO time). It changes on every restart, so `mise run deploy` can tell that a deploy has finished.
- `LibraryHome.trashCount?` – books in the trash. Clients show the Trash entry only when the server sends it.
- `StudyStats.retentionSamples?` – how many reviews `retention30d` is measured over (reviews of cards already in the review state, last 30 days). `0` means there's no figure yet, so clients show "–" instead of 0%. `hasRetention()` in `packages/shared` does that check and falls back to hiding 0 for older servers.
- **Library model** (see [Technical design](Technical-design#editions-provenance-and-derived-content)):
  - `Edition`: `provenance?` (`Provenance` `{ madeBy: import|owner|librarian, service?, provider?, model?, voice?,
    voiceName?, costUsd?, note? }`; AI-made means `model` is set), `sourceEditionId?`, `version?`, `preferred?`,
    `segments?` (chapter audio: `{ index, fileId, title, startMs, durationMs, provenance? }`), `replacedFiles?` and
    `hasTranscript?`. AI narrations also have `narration` (`provider`, `model`, `voice`, `voiceName`), made from the provenance, for installed apps.
  - `BookDetail`: `preferred?` `{ ebook?, audiobook? }`: the edition of each kind that Read and Listen open (the
    owner's pick, else the one with the most recent place, else the first EPUB / a recorded audiobook / the newest
    AI narration; `Edition.preferred` marks only the owner's pick). `reading` and `listening` are the places in
    those editions. `readAlongs?` (every synced pair), `derived?` (`DerivedItem[]`, without content) and `furthest?` (the furthest place in the book, 0–1).
  - `Edition.extent?`: `excerpt` (only part of the book, such as one chapter's audio), `adaptation` (rewritten or
    condensed) or `companion` (goes with the book: a workbook, a handout); absent means the full book. Places in these editions don't count as places in the book: they are left out of
    `furthest`, `BookSummary.progress`, `jump` and `LibraryHome.continue` (unless the book has no full edition), and
    Read and Listen open one only when the owner picked it or there is nothing else of that kind.
    `ReadAlong.id?` is the derived item.
  - `Edition.wasBook?`: it was a book of its own before it was moved into this one.
  - `DerivedItem`: `{ id, bookId, kind, title, scope { editionId?, chapter?, start?, end? }, sources, reaches?,
    version, versions, provenance, format, sizeBytes, contentUrl, createdAt, updatedAt }`. `reaches` is how far into
    the book it goes (0–1); clients hide an item past `furthest` until asked. Show unknown kinds generically.
  - `GET /search`: `transcripts=true` also returns transcript passages, which carry `Passage.audioMs?` (play from
    there). Without it, results are as before.

- `Provenance.agent?`: the agent that made something, e.g. "Claude Code". With it, AI-made means `model` **or** `agent` is set.

- **The reader page** (`/reader/reader.html`, messages to the app): `ready` has `layout`, `reflowable` or `fixed` (the
  book's own pages; settings for text don't apply). Older servers don't send it: treat that as `reflowable`. In
  `relocate`, `minutesLeftInChapter` is `null` when it isn't known, as in a fixed layout; it used to be left out.

## Semantics worth knowing

- **Files in a storage bucket** come from the same `GET /files/:id`, with the same ranges and ETags; `Last-Modified` is only sent for files on disk. New errors: 502 `storage_error` (the bucket didn't answer) and 503 `storage_unavailable` (the file is in a bucket the server has no settings for).

- **Access tokens** (`Authorization: Bearer crl_…`) reach `/mcp` and the REST operations whose security lists
  `accessToken`. The operation’s `x-carrel.access` also says whether Full access or the server owner’s role is
  needed. Sending a valid token to a protected operation that requires a different credential or higher scope
  answers 403 `forbidden`. OAuth access tokens work on `/mcp`.
- **What a token adds to a shared book** isn't shown to others without the person: `POST /books` and `POST /books/:id/editions` with an access
  token add the file hidden from others when the book it lands in is the person's own and shared. `POST /editions/:id/segments` with a token
  answers 409 `not_agreed` when others see the audiobook. The apps' own uploads work as before.
- **File links**: `/files/:id`, `/derived/:id/content`, `/editions/:id/work-file`, `POST /uploads`, sending in pieces (`/uploads/…`) and `/skills.zip` also accept `?k=<key>`, a signed link made by
  an MCP tool. It works for an hour, for that one file (an upload link takes any number of files, and the one for `/skills.zip` is for the skills), and stops when its
  token is revoked.

- **Auth**: `Authorization: Bearer`, the `carrel_session` cookie, or a `?k=` link for one file. Login with `kind: 'web'` (default) also sets the cookie;
  `kind: 'device'` doesn't.
- **Errors** are `{ error: { code, message } }`. Codes used: `invalid_request` (400, zod validation),
  `unauthorized`/`invalid_credentials` (401), `not_found` (404), `already_set_up`/`already_exists`/`job_in_progress`/`duplicate`/`last_edition`/`only_version` (409),
  `too_large` (413), `unsupported_format`/`unreadable`/`bad_index`/`bad_source`/`upload_failed`/`wrong_size` (400), `wrong_offset`/`not_complete` (409),
  `bad_code`/`wrong_code`/`code_over`/`bad_setup_code`/`wrong_password`/`no_email` (400), `passwords_off`/`sign_in_again` (403), `email_failed` (502), `too_many_emails` (429), `rate_limited` (429, login is limited to 5/min/IP, wrong codes to 10), `internal` (500).
- **Failed sign-ins**: after 10 failed ones for an account within 15 minutes, `POST /auth/login` answers 429
  `too_many_failures`. A browser that has signed in to the account before, and an address a signed-in device has used lately, are counted by themselves. The answer is the
  same for an email without an account.
- **Other websites**: a change signed with the session cookie that comes from another website's page answers 403
  `other_site`. Access tokens, signed links and the origins in `CORS_ORIGINS` aren't affected.
- **First run**: `POST /setup` also adds `SOURCES_DIR` itself as a source labelled "Sources" and starts a scan
  (turn off with `AUTO_SOURCE=false`).
- **hrefs** (TOC items, search passages, locators made by the server) are paths inside the EPUB zip, e.g.
  `OEBPS/ch01.xhtml#c1`, which is what foliate-js resolves.
- **Search passages**: `para` is the 0-based index of non-empty block elements (p, h1–h6, li, div, …) in that
  spine document. `snippet` is HTML-escaped text with `<mark>` around matches. Passage order: by rank across
  books; in book order when `bookId` is given.
- **`BookDetail.jump`**: `from` is the kind whose place is further along; `to` is the kind that is behind and
  `locator` points into that edition (`fraction` + `href` for an ebook, `fraction` + `audioMs` for an audiobook).
  `label` is the place in the target edition ("CHAPTER VI. Pig and Pepper", or a chapter title / clock time for
  audio). The client writes the sentence ("You listened further · Jump to …"). Shown when the lead is > 1% of
  the book; without an alignment the conversion is by fraction (ebook fraction = share of extracted text).
- **Decks**: `BookDetail.deck` is the reader's own deck, and its `id` is always set. For a book someone else added it is
  the book's id until the reader's first card (see [level 3](#added-at-level-3)). `GET /decks` lists only one's own decks
  with cards: flashcards are never shared. Schedules, due counts, reviews and statistics are always the reader's own.
  `suspended` in `PATCH /cards/:id` no longer changes the card's `updatedAt`.
  `due` counts (deck, book, study summary) include new cards still allowed today.
- **Review**: Again schedules the card 10 minutes out (learning/relearning); other grades use FSRS (90%
  retention, no fuzz). `GET /review/next` serves due cards first, then new cards up to the daily limit; it never
  serves a learning card before it is due, so after Again the session ends with "N cards to try again in
  10 minutes" (`done.again`). `done` counts today's reviews, in the person's time zone
  (`Settings.timeZone`).
- **Undo** takes back one's own answer, the one it names ([level 26](#added-at-level-26)), and changes only that card's schedule; edits made since stay.
  404 `not_found` when there is nothing to undo, or when that card can't be seen any more.
- **Sources**: `Source.path` is relative to `SOURCES_DIR` (`"."` is the folder itself). `POST /sources` accepts a
  relative path or an absolute one inside `SOURCES_DIR`, and starts a scan.
- **Needs a look** actions: `merge` on `uncertain_match` moves the new book's editions (and cards, shelves) into
  `candidateBookId`; `merge` on a `duplicate` with a second edition removes that extra edition; `dismiss` and
  `keep_separate` just close the item. `find_details` items can only be dismissed in this build.
- **SSE** (`GET /events`): events `hello` (on connect), `job` (`Job`), `library` (`{ reason, bookId? }`, reasons:
  `imported`, `progress`, `book_updated`, `book_deleted`, `book_trashed`, `book_restored`, `sources`, `needs_look`, `edition_added`, `edition_changed`,
  `edition_removed`, `derived_changed`, `cards_changed`). A `: ping` comment every 25 s.
- **Covers**: `coverUrl` includes `?v=<updatedAt>` for cache busting; `?size=sm` is ~320 px wide, `?size=xs` 240 px ([level 27](#added-at-level-27)), default ~1200 px.
  Ebook covers replace audiobook art when both exist.
- **Trash** (data safety): `DELETE /books/:id` moves the book to the trash instead of deleting it at once (same
  request and response, so older apps keep working; their wording just says "delete"). It answers 409
  `job_in_progress` while a job for the book is queued or running. A trashed book is left out of every
  list, count, search, shelf, deck and the review queue; `GET /books/:id` and `PATCH` answer 404. Its files, covers,
  places, cards and shelves stay until the trash is emptied, so restoring brings everything back. The worker
  deletes books trashed more than `TRASH_DAYS` (default 30) days ago, once a day. A scan doesn't import a copy of a
  trashed book again. SSE `library` reasons add `book_trashed` and `book_restored`.
- **Backups**: `Backup` is `{ id, kind: daily|weekly|manual, status: queued|running|done|failed, createdAt,
  finishedAt?, sizeBytes?, error?, uploaded, uploadError?, downloadUrl? }`. `uploaded` means the off-server copy is
  in the bucket. See [Deploying](Deploying#backups).
- **Progress PUT** with an older `clientUpdatedAt` than the stored one returns the stored progress unchanged (200). What the time means is under
  [level 14](#added-at-level-14).

## Narration and read-along

Carrel no longer makes audiobooks itself ([#73](https://github.com/oddrationale/carrel/issues/73)); the ones it made keep working.
`POST /jobs/:id/cancel` cancels a queued import; other jobs answer 400 `not_cancellable`.

- **`BookDetail.readAlong`**: the pair of the editions that open by default (the owner's choice, else the one
  with the latest place, else for audiobooks a recorded one or the newest AI narration); else a pair with the
  ebook or audiobook that opens; else the newest. `readAlongs` lists every pair. Alignments are stored as derived
  content of kind `read_along` (versions kept), so `GET /editions/:id/alignment` returns the newest version.
- **`GET /editions/:audioEditionId/alignment?ebook=`** → `{ granularity, audioEditionId, ebookEditionId,
  coverage, spans }` (`ebook` optional: defaults to the newest alignment of that audiobook).
  Span: `{ href, para, start?, end?, startMs, endMs }` — `href` is the spine document path inside the EPUB (same as
  `text_segments.spine_href` and search passages), `para` the paragraph index in it, `start`/`end` UTF-16 offsets
  into that paragraph's text as stored in `text_segments` (phrase spans only; paragraph spans have none), and
  `startMs`/`endMs` positions in the whole M4B. Spans are sorted, don't overlap, and short pauses inside a chapter
  are given to the span before them (so the highlight doesn't flicker off between phrases). `coverage` = narrated
  text characters / all text characters of the ebook.
- **Narrated edition**: `kind: 'audiobook'`, `format: 'm4b'`, `title: 'AI narration · <Voice>'`,
  `narrators: ['<Voice>']`, `narration: { provider, model, voice, voiceName }`; file
  `<Title> - AI narration (<Voice>).m4b` in the book's folder, with chapter markers and the cover. A narration longer
  than 8 hours is stored as parts cut at chapter boundaries, `… (<Voice>) - Part 1 of N.m4b` and so on: one edition
  whose files are tracks with `startMs` in whole-book time, each part with its own chapter markers, tags and cover.
  (Android's player keeps a table entry for every AAC frame in memory, so one very long file runs out of memory;
  see [#80](https://github.com/oddrationale/carrel/issues/80).) Versions 0.4.0 to 0.25.0 split
  older single-file narrations over 8 hours when the worker started; later ones don't
  ([Deploying](Deploying#updating-from-a-version-before-040)).
