# Design assets

The design hand-off for Carrel's apps: the design-system files, the clickable Android prototype that went through seven rounds of UI review, and screenshots of every screen and state. What the prototype decided is written up in [Design decisions](Design-decisions); that page is the one to read first.

All files live in the `design/` folder of this wiki's repository, unchanged from the hand-off. To get them locally, clone the wiki:

```sh
git clone https://github.com/oddrationale/carrel.wiki.git
```

## What each folder holds

| Folder | Contents |
|---|---|
| `design/ds/` | The design system as exported from the design tool. `tokens.css` defines every color (light and dark), type, spacing and radius token as CSS custom properties. `components/bundle.css` and `components/bundle.js` are the component bundle (Icon, Button, IconButton, Fab, Badge, ProgressBar, SeekSlider, BookCover, ListRow, BookRow, Shelf, TopAppBar, NavigationBar, SearchField, Chip, SegmentedControl, Switch, BottomSheet, Snackbar, TonalCard, MiniPlayer, CostApproval, LibrarianMessage, Flashcard, Logo). |
| `design/prototype/` | The clickable Android prototype. See below. |
| `design/screens/` | 76 PNG screenshots of the prototype at 390×844 @2x (an Android phone). Files ending in `-scrollN` continue the screen above them, scrolled down. |

The apps take their tokens from `packages/ui-tokens` in the code repository, which started from `design/ds/tokens.css` plus the prototype's overrides listed in [Design decisions](Design-decisions#visual-tokens-the-prototype-settled-on-adopt-into-the-design-system).

## The prototype files

These are reference files. They are not runnable on the wiki: GitHub shows HTML and JavaScript files as source, not as pages.

| File | What it is |
|---|---|
| `proto_template.html` | The prototype's markup plus its own CSS. The `<style>` block in `<helmet>` overrides much of the design-system bundle; those overrides are what the design system adopted. Icons appear as placeholders such as `[[icon:NAME:24]]`. |
| `proto_logic.js` | State, copy and behaviour: every screen's text, the approval and Stop sheets, the job card, the read-along bar, review scheduling labels. Read it for exact wording. |
| `icons_and_build.py` | The build step: it fills the icon placeholders in `proto_template.html` and inlines `proto_logic.js` to produce `Prototype.built.html`. It reads icon definitions from the design tool's `build.py`, which isn't included, so it can't be re-run from these files alone. |
| `Prototype.built.html` | The built prototype. It was made to run inside the design tool: it loads that tool's `support.js` runtime and the design-system bundle from `ds/carrel/`, neither of which is next to it, so opening it straight from a clone won't give a working click-through. |

For exact values (sizes, colors, copy), read `proto_template.html` and `proto_logic.js`. For how a screen looks, use the screenshots below.

## Screenshots

All screenshots are from the Android prototype. The book used throughout is Moby-Dick.

### Library

|  |  |  |  |
|---|---|---|---|
| ![Library](design/screens/01-library.png)<br>Library<br>`01-library.png` | ![Library, scrolled](design/screens/01-library-scroll1.png)<br>Library, scrolled<br>`01-library-scroll1.png` | ![On this phone](design/screens/02b-library-downloaded.png)<br>On this phone<br>`02b-library-downloaded.png` | ![Search: one passage in the text](design/screens/02-library-search.png)<br>Search: one passage in the text<br>`02-library-search.png` |
| ![Search: another single passage](design/screens/02c-library-search-wharves.png)<br>Search: another single passage<br>`02c-library-search-wharves.png` | ![Search: books, then passages](design/screens/02d-library-search-all.png)<br>Search: books, then passages<br>`02d-library-search-all.png` | ![Search results, scrolled](design/screens/02d-library-search-all-scroll1.png)<br>Search results, scrolled<br>`02d-library-search-all-scroll1.png` | ![Search results, scrolled further](design/screens/02d-library-search-all-scroll2.png)<br>Search results, scrolled further<br>`02d-library-search-all-scroll2.png` |
| ![Search results, end of list](design/screens/02d-library-search-all-scroll3.png)<br>Search results, end of list<br>`02d-library-search-all-scroll3.png` | ![No results](design/screens/02e-library-search-none.png)<br>No results<br>`02e-library-search-none.png` | ![Library, dark](design/screens/22-library-dark.png)<br>Library, dark<br>`22-library-dark.png` | ![Library, dark, scrolled](design/screens/22-library-dark-scroll1.png)<br>Library, dark, scrolled<br>`22-library-dark-scroll1.png` |
| ![Snackbar with Undo](design/screens/24b-snackbar-library.png)<br>Snackbar with Undo<br>`24b-snackbar-library.png` | ![Snackbar, scrolled](design/screens/24b-snackbar-library-scroll1.png)<br>Snackbar, scrolled<br>`24b-snackbar-library-scroll1.png` |  |  |

### Book page

|  |  |  |  |
|---|---|---|---|
| ![Book page](design/screens/03-book.png)<br>Book page<br>`03-book.png` | ![Audiobook playing](design/screens/03b-book-playing.png)<br>Audiobook playing<br>`03b-book-playing.png` | ![Audiobook paused](design/screens/03e-book-paused.png)<br>Audiobook paused<br>`03e-book-paused.png` | ![Book actions (⋯)](design/screens/04-book-actions.png)<br>Book actions (⋯)<br>`04-book-actions.png` |
| ![Formats](design/screens/06-formats.png)<br>Formats<br>`06-formats.png` | ![Book page, dark](design/screens/23b-book-dark.png)<br>Book page, dark<br>`23b-book-dark.png` | ![Snackbar on the book page](design/screens/24-snackbar-book.png)<br>Snackbar on the book page<br>`24-snackbar-book.png` | ![Snackbar, scrolled](design/screens/24-snackbar-book-scroll1.png)<br>Snackbar, scrolled<br>`24-snackbar-book-scroll1.png` |

### Making an audiobook

|  |  |  |  |
|---|---|---|---|
| ![Cost approval sheet](design/screens/05-approve.png)<br>Cost approval sheet<br>`05-approve.png` | ![Approval over the monthly limit, dark](design/screens/27-sheet-dark.png)<br>Approval over the monthly limit, dark<br>`27-sheet-dark.png` | ![Running job card](design/screens/03c-book-job.png)<br>Running job card<br>`03c-book-job.png` | ![Running job, scrolled](design/screens/03c-book-job-scroll1.png)<br>Running job, scrolled<br>`03c-book-job-scroll1.png` |
| ![Running job, page scrolled](design/screens/03d-book-job-page.png)<br>Running job, page scrolled<br>`03d-book-job-page.png` | ![Running job, page scrolled further](design/screens/03d-book-job-page-scroll1.png)<br>Running job, page scrolled further<br>`03d-book-job-page-scroll1.png` | ![Stop confirmation](design/screens/05b-stop-job.png)<br>Stop confirmation<br>`05b-stop-job.png` | ![Stop confirmation, scrolled](design/screens/05b-stop-job-scroll1.png)<br>Stop confirmation, scrolled<br>`05b-stop-job-scroll1.png` |

### Reader

|  |  |  |  |
|---|---|---|---|
| ![Reader](design/screens/07-reader-quiet.png)<br>Reader<br>`07-reader-quiet.png` | ![Read-along](design/screens/07b-reader-along.png)<br>Read-along<br>`07b-reader-along.png` | ![Search hit](design/screens/07c-reader-search-hit.png)<br>Search hit<br>`07c-reader-search-hit.png` | ![Search hit, next page](design/screens/07d-reader-search-hit-p2.png)<br>Search hit, next page<br>`07d-reader-search-hit-p2.png` |
| ![Citation from the librarian](design/screens/16b-citation-reader.png)<br>Citation from the librarian<br>`16b-citation-reader.png` | ![Reader, dark](design/screens/23-reader-dark.png)<br>Reader, dark<br>`23-reader-dark.png` |  |  |

### Player

|  |  |  |  |
|---|---|---|---|
| ![Player](design/screens/08-player.png)<br>Player<br>`08-player.png` | ![Speed](design/screens/08b-speed.png)<br>Speed<br>`08b-speed.png` | ![Chapters](design/screens/09-chapters.png)<br>Chapters<br>`09-chapters.png` |  |

### Study and review

|  |  |  |  |
|---|---|---|---|
| ![Study](design/screens/10-study.png)<br>Study<br>`10-study.png` | ![Caught up, cards coming back soon](design/screens/10b-study-soon.png)<br>Caught up, cards coming back soon<br>`10b-study-soon.png` | ![Deck](design/screens/11-deck.png)<br>Deck<br>`11-deck.png` | ![Deck, scrolled](design/screens/11-deck-scroll1.png)<br>Deck, scrolled<br>`11-deck-scroll1.png` |
| ![Deck after a review](design/screens/11b-deck-after-review.png)<br>Deck after a review<br>`11b-deck-after-review.png` | ![Deck after a review, scrolled](design/screens/11b-deck-after-review-scroll1.png)<br>Deck after a review, scrolled<br>`11b-deck-after-review-scroll1.png` | ![Card editor](design/screens/12-edit-card.png)<br>Card editor<br>`12-edit-card.png` | ![Card editor, scrolled](design/screens/12-edit-card-scroll1.png)<br>Card editor, scrolled<br>`12-edit-card-scroll1.png` |
| ![Card editor with a field error](design/screens/12b-edit-card-error.png)<br>Card editor with a field error<br>`12b-edit-card-error.png` | ![Field error, scrolled](design/screens/12b-edit-card-error-scroll1.png)<br>Field error, scrolled<br>`12b-edit-card-error-scroll1.png` | ![Card editor, dark](design/screens/12c-edit-card-dark.png)<br>Card editor, dark<br>`12c-edit-card-dark.png` | ![Card editor, dark, scrolled](design/screens/12c-edit-card-dark-scroll1.png)<br>Card editor, dark, scrolled<br>`12c-edit-card-dark-scroll1.png` |
| ![Review: question](design/screens/13-review-front.png)<br>Review: question<br>`13-review-front.png` | ![Review: answer and grades](design/screens/14-review-back.png)<br>Review: answer and grades<br>`14-review-back.png` | ![Next card, with Undo](design/screens/14b-review-next-undo.png)<br>Next card, with Undo<br>`14b-review-next-undo.png` | ![Review complete](design/screens/15-review-done.png)<br>Review complete<br>`15-review-done.png` |
| ![Review complete, with Undo](design/screens/15b-review-done-undo.png)<br>Review complete, with Undo<br>`15b-review-done-undo.png` | ![Review, dark](design/screens/25-review-dark.png)<br>Review, dark<br>`25-review-dark.png` |  |  |

### Librarian

|  |  |  |  |
|---|---|---|---|
| ![Librarian chat](design/screens/16-librarian.png)<br>Librarian chat<br>`16-librarian.png` | ![New chat](design/screens/17b-librarian-new-chat.png)<br>New chat<br>`17b-librarian-new-chat.png` | ![Cards added from a chat](design/screens/17-librarian-cards.png)<br>Cards added from a chat<br>`17-librarian-cards.png` | ![Deck after the librarian added cards](design/screens/17c-deck-after-cards.png)<br>Deck after the librarian added cards<br>`17c-deck-after-cards.png` |
| ![Deck after cards, scrolled](design/screens/17c-deck-after-cards-scroll1.png)<br>Deck after cards, scrolled<br>`17c-deck-after-cards-scroll1.png` | ![Deck after cards, scrolled further](design/screens/17c-deck-after-cards-scroll2.png)<br>Deck after cards, scrolled further<br>`17c-deck-after-cards-scroll2.png` | ![Chat history](design/screens/18-chats.png)<br>Chat history<br>`18-chats.png` | ![Chat history with the new chat on top](design/screens/29-chats-after-send.png)<br>Chat history with the new chat on top<br>`29-chats-after-send.png` |
| ![Librarian, dark](design/screens/26-librarian-dark.png)<br>Librarian, dark<br>`26-librarian-dark.png` |  |  |  |

### Settings and sources

|  |  |  |  |
|---|---|---|---|
| ![Settings](design/screens/19-settings.png)<br>Settings<br>`19-settings.png` | ![Settings, scrolled](design/screens/19-settings-scroll1.png)<br>Settings, scrolled<br>`19-settings-scroll1.png` | ![Librarian's name](design/screens/20-profiles.png)<br>Librarian's name<br>`20-profiles.png` | ![Librarian's name, scrolled](design/screens/20-profiles-scroll1.png)<br>Librarian's name, scrolled<br>`20-profiles-scroll1.png` |
| ![Export to Anki](design/screens/20b-anki.png)<br>Export to Anki<br>`20b-anki.png` | ![Export to Anki, scrolled](design/screens/20b-anki-scroll1.png)<br>Export to Anki, scrolled<br>`20b-anki-scroll1.png` | ![Sources and Needs a look](design/screens/21-sources.png)<br>Sources and Needs a look<br>`21-sources.png` | ![Sources, scrolled](design/screens/21-sources-scroll1.png)<br>Sources, scrolled<br>`21-sources-scroll1.png` |
| ![Snackbar, dark](design/screens/28-snackbar-dark.png)<br>Snackbar, dark<br>`28-snackbar-dark.png` | ![Snackbar, dark, scrolled](design/screens/28-snackbar-dark-scroll1.png)<br>Snackbar, dark, scrolled<br>`28-snackbar-dark-scroll1.png` |  |  |

