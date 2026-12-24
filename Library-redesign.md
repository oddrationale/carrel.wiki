# Library redesign

This is the design for the web and Android apps, decided on 24 December 2026. The web has it (steps 1 to 4 of the [build order](#build-order)). The Android app has it too (step 5). A few smaller parts are left there, as sub-issues of [#215](https://github.com/oddrationale/carrel/issues/215). Each step should be useful on its own, and reading should take no extra step. [Library redesign (#215)](https://github.com/oddrationale/carrel/issues/215)

## What was hard

In an audit with a made-up library of a few hundred books, readers had to remember who added a book, who could see it, and which shelf they were in. Search could broaden beyond the visible library. A shelf picker could lose the filters and sorting that helped a reader find books in the first place. On a book page two related items could appear in different sections with little indication of who could see them. Some consequential actions, such as joining books, gave too little information before committing.

## Libraries, shelves and views

**My library** and **Shared library** are places with their own shelves. Every shelf names its library and says who can see it. “Added by me” describes ownership, “Only you” describes visibility, and “Shared by Sam” identifies who shared a book. A private shelf can include a shared book. **All books I can open** is a shortcut across both libraries.

**Covers** is the everyday reading view, organized by shelf. Keep Continue within easy reach. Show a visible Select control beside the layout switch, while retaining shortcuts such as touch and hold, Shift for a range and Select all with a count.

<img src="design/library-redesign/ideas/a-library.png" width="720" alt="Generated covers idea with separate groups of shelves and a shelf-level search">

*Generated idea for Covers and shelf navigation.*

**List** is the view for organizing the same books. Show ebook, audiobook, PDF, read-along and audience as columns on a wide screen or a short line under the title on a phone. Support combined filters, including by contributor, and let readers save a filter as a private view. Find a series by name and let readers select all its volumes. Switching views keeps the same books, filters, sorting, place and selection.

<img src="design/library-redesign/ideas/b-library.png" width="720" alt="Generated list idea with format, read-along and audience columns">

*Generated idea for List and its filters.*

Search stays within the current shelf or library unless the reader changes the visible scope. Remember the library, shelf, search, filters, sorting, layout and scroll position on each device. **Choose from library** opens the usual library view with the shelf already selected as the destination. Mark books already there, let the reader inspect the selected titles, and save the batch in one action. Return to the shelf or filtered view where the action began. Use **Upload books**, **Add to shelf**, **Take off shelf**, **Stop sharing**, **Move to trash** and **Add a file** consistently.

## The book page

Keep Read and Listen first, with independent places and an explicit Read along action when available. Make the chosen edition easy to find. List each item once. Show full editions in the files section and give companions and private study a clear home. Show the format, contributor where relevant, and actual audience next to each file or study item the viewer can see. An edition’s details can show its original filename, default choice and read-along pairing. A guide names its parent book and who can see it.

<img src="design/library-redesign/ideas/a-book.png" width="720" alt="Generated book page idea with reading actions and an audience beside each item">

*Generated idea for the book page. The sharing rules below govern the planned behavior.*

Before joining books or making an edition its own book, show which title will remain and what happens to access and read-along. Make warnings and action buttons fit on a narrow phone. Keep **Needs a look** and **Trash** easy to find.

## Who can see what

The owner can choose separately which ebooks, audiobooks and PDFs on a shared book are visible to everyone. A new file on an already shared book starts private, with **Share it with everyone here** where it is added. Files shared before stay shared. A shared book keeps at least one edition that can be read or played; to hide the last one, the owner stops sharing the book. Read-along and transcripts require access to all their sources.

Study guides, summaries, workbooks and similar materials can be shared one at a time, whether uploaded, generated or written in Carrel. A shared guide stays one guide and readers who have access see later versions. For example, Jo can share a guide to *Moby-Dick* with Lee. Jo’s personal notes and highlights on the guide stay with Jo.

**Always private.** Highlights, personal notes, flashcards, review history, and reading and listening places stay with the reader. Sharing controls and previews leave these out, and other readers see no indication they exist.

Show **What everyone will see** at the point where a change would affect the audience. List the actual titles and items affected and check the audience again when saving. An agent with Full access must ask first. Shelf membership alone never shares a book.

## Build order

1. Give the web library clear places, consistent words, a visible Select button, accurate audience labels and readable narrow-screen actions. Confirm joins and splits. This step uses today’s access rules. [Clear places and words (#216)](https://github.com/oddrationale/carrel/issues/216)
2. Fill shelves from the current library view. Keep search in scope and remember where the reader left off. Let readers inspect a selection before applying it. [Fill a shelf and restore the last view (#217)](https://github.com/oddrationale/carrel/issues/217)
3. Make List an organizing view with formats, combined filters, saved private views and series. [List view (#218)](https://github.com/oddrationale/carrel/issues/218)
4. Add per-file and study-material sharing and the audience preview. Verify access changes with older apps and with an agent. [Per-item sharing (#219)](https://github.com/oddrationale/carrel/issues/219)
5. Bring the same library, layouts and book page to Android after offline books and after each part has proved itself on the web. [Android redesign (#220)](https://github.com/oddrationale/carrel/issues/220), [Offline books (#20)](https://github.com/oddrationale/carrel/issues/20)
   - Built: the libraries and their shelves in one tab, covers and list, combined filters, saved views, series, search that stays where one is, and opening where one left off. All of it also works without a connection, but for searching inside books. How it looks is on [Design decisions](Design-decisions#product-decisions-final).
   - Built: reading places from every device in the lists, Continue and "Recently opened".
   - Built: who sees each file and each thing made from a book on the book page, sharing and hiding them one by one, and what everyone will see before books are shared.
   - Next: choosing books for a shelf in the library itself ([#297](https://github.com/oddrationale/carrel/issues/297)), several books on a shelf in one go ([#298](https://github.com/oddrationale/carrel/issues/298)), the chosen books as a list ([#299](https://github.com/oddrationale/carrel/issues/299)), the last different words ([#300](https://github.com/oddrationale/carrel/issues/300)), and asking before a merge ([#229](https://github.com/oddrationale/carrel/issues/229)).

Check that a reader can shelve ten titles without searching again, explain why the same title appears on two shelves, and predict what someone else will see. Compare that prediction with the other reader’s view. Check actions at 390 pixels wide and make sure Continue takes the same number of steps.

## Still open

When a selection for a shared shelf includes private titles, should Carrel add only the shared titles, or offer a review of which private titles the reader wants to share? Nothing is shared silently in either case. [Shelf selection (#217)](https://github.com/oddrationale/carrel/issues/217)
