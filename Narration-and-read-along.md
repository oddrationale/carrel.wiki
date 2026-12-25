# Narration and read-along

How read-along works, and what is left of the audiobooks Carrel used to narrate itself.

![Reader with read-along](design/screens/07b-reader-along.png)

## Read-along

The headphones in the reader's bar show when the book has an audiobook that is synced with the ebook. While reading along:

- audio plays from the current reading place;
- the spoken text gets the calm `spoken` tint **and** a 3px accent rule in the left margin;
- the page follows the voice;
- the bar shows replay 30, play/pause, "Reading along" or "Paused" with the time left, speed and close;
- tapping a sentence or paragraph moves the audio there;
- outside the covered ranges nothing is highlighted, and the bar says "This part isn't synced".

Sync data comes from an agent: the **read-along** skill matches a transcript to the ebook, and the **narrate-book** skill makes it together with the audio. See [AI agent → Skills](AI-agent#skills).

## Sync data

- A `read_along` item belongs to an audiobook and an ebook, and has versions, like everything made from a book ([Technical design](Technical-design#editions-provenance-and-derived-content)).
- `PUT /editions/:id/alignment` stores it; `GET /editions/:id/alignment?ebook=` returns the newest version. The shape of a span is on [API changes](API-changes#narration-and-read-along).
- Spans follow **phrases** (a long sentence is split at its punctuation) or whole **paragraphs**, whichever the source could time.
- The narrate-book skill matches the service's timed words to the text it sent letter by letter, because services don't return the text as sent (straight apostrophes for curly ones, numbers read out, words cut at dashes). Narrations made with an earlier copy of the script can have highlights far from the voice: running the script again in the same work folder rebuilds the timings from the saved recordings, and `read-along.json` is then added again. The read-along and transcribe-audiobook skills never searched for exact words.

## Reader

Code: `packages/reader`.

- `readAlong.setSpans(spans, granularity)`, `readAlong.highlight(spanIndex | null)` (tint + margin rule, scroll to keep it in view unless the user scrolled in the last few seconds), `readAlong.spanAt(locator)` (to start audio from the reading place), and a tap on a paragraph → event `{ type: 'readAlongSeek', spanIndex }` while read-along is on.
- Character-range highlighting within a paragraph for phrase spans (wrap ranges with a span, or use the CSS Highlight API / foliate overlayer).
- `readAlong.spokenAt(ms)`: where the audio is, a few times a second. A phrase can run over the end of a page, so the page turns when the voice gets there (judged by how many letters of the phrase it has read), not when the next phrase starts. Scrolling works the same way, once the voice is near the bottom of the screen.
- Bridge messages for the Android WebView mirror these (`setSpans`, `highlight`, `spokenAt` in; `readAlongSeek` out).

Messages between the reader page and the Android app carry a version (`v`), because the page comes from the server and the app is updated separately. See the README in `packages/reader`.

## Audiobooks Carrel narrated itself

Until December 2026 Carrel had a job that narrated an ebook through OpenRouter. The job was removed first ([#73](https://github.com/oddrationale/carrel/issues/73)), then its settings, spending records and endpoints. Narrating is now a skill for agents ([#70](https://github.com/oddrationale/carrel/issues/70)).

The audiobooks it made are ordinary editions and work as before: named "AI narration · <Voice>", with their read-along, voice, model and cost. The database keeps those in the edition's `provenance`; the API also still sends them as `Edition.narration`, which installed apps read.

How the job worked is in this page's history.
