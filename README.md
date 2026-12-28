# Old Books Wisdom

Ancient wisdom on the **mind, focus, consistency, and perseverance** — 30 verified teachings from 13 classic books (Bhagavad Gita, Yoga Sutras, Dhammapada, Meditations, Tao Te Ching, Aristotle, Seneca, Chanakya, Sun Tzu, Thirukkural and more), organized by theme, with Hinglish explanations and student takeaways.

Includes a **truth-check section** exposing 32 famous-but-misattributed quotes with their real origins — nothing changed, nothing hidden.

**Live:** https://ashudhanda.github.io/old-books-wisdom/

Built with research-backed, source-traced passages. Every teaching carries its exact source (book, chapter/verse/sutra number).

## How it works

The site is `index.html` plus two image files — no build step, no dependencies. The hero photo lives in `hero.jpg` (it used to be a 982KB inline base64 blob in the CSS, which made `index.html` ~1MB; extracting it cut the page to ~65KB and lets the image cache and load in parallel), and `og-image.jpg` is a 1200×630 centre crop of it for link previews. The hero photo is preloaded (`<link rel="preload" as="image">`) so the largest paint starts as early as possible.

- **Library:** the 30 teachings are grouped into five themes (Mind, Focus, Consistency, Distraction, Failure — six each) and filtered with the theme buttons.
- **Search:** matches across the theme title, the book, the quote, the student takeaway, the translation note, the named source, and the Hinglish explanation, so a Hinglish word finds its card too and searching a theme name (“consistency”, “distraction”, “failure”) finds all six of its cards. Accents are ignored, so “Muller” finds “Müller”; typographic punctuation folds to its keyboard form, so “6.34-35” matches the cards' en dash, and apostrophes are dropped on both sides, so “dont” and “don't” both find the card that says “Don’t”; a plural search word also matches the singular wording (“habits” finds the Consistency cards, “thoughts” finds “thought”, “studies”/“classes” fold back to “study”/“class”), while words like “focus” that merely end in s are left alone; author aliases work too (“laozi”, “dao”, “chanakya”, “patanjali”, “buddha”, “buddhist”, “krishna”, “geeta”, “mahabharata”, “tirukkural”, and “stoic” find their cards even though those names are not printed on them); punctuation clinging to a word's edges is trimmed, so a pasted “gita,” or “(habit)” still matches; and a multi-word search matches word by word, so “gita detachment” finds its card even though that exact phrase never appears in the text. The folded text of all 30 cards is built once at load, so typing only runs 30 substring checks per keystroke. Filtering or searching also announces the visible count (“Showing N of 30 teachings”, naming the theme when a filter is on) through a polite live region, debounced so typing does not chatter per keystroke — but the initial page load stays silent. When a search finds nothing under an active theme filter, both the empty state and its announcement name that theme instead of suggesting another word — the teaching may simply sit under a different theme. The active theme and search term are mirrored into the URL (`?theme=focus&q=seneca`, via `replaceState`), so a filtered view can be shared or bookmarked and survives a reload; an unknown theme value falls back to “All”, while a hand-typed `?theme=Focus` (or one with stray spaces) still lands on that theme, and unrelated parameters on a shared link (a `utm_source`, say) survive filtering and searching instead of being stripped.
- **Truth-check:** the 32 doubtful attributions are labelled Paraphrase, Fake, Unverified, Unknown, Disputed, Modern, Not a verse, Not translation, or Wrong author, each with the reason it fails the source check and a source link where one exists — 31 of the 32 carry one (only “Sow a thought” has none — no reliable tracing found). The Confucius “greatest glory” line was re-credited to Oliver Goldsmith, The Citizen of the World, Letter VII (1762), after Quote Investigator’s tracing. Each source link is labelled with its quote, so the links are distinguishable by screen readers.
- **Counts:** the hero stats (13 works, 30 passages, 32 attributions), the "All N" filter label, and the per-theme counts are all derived from the `items`/`myths` tables at load, so they can never drift from the data.
- **Keyboard:** press `/` anywhere to focus the search (modifier combos like Alt+/ are left to the browser) — the key is also shown inside the search box, not only in its tooltip; `Esc` clears it, and `Enter` confirms the search and dismisses the mobile keyboard (there is no form to submit). During IME composition all three keys belong to the composition: `Esc` cancels it without wiping the search, `Enter` confirms it without blurring, and `/` does not steal focus. A “Skip to the library” link appears on keyboard focus, so keyboard users jump straight past the hero. It moves keyboard focus into the library, not just the scroll position.
- **Browser chrome:** the `theme-color` meta follows the light/dark scheme, and the sticky filter bar keeps a solid background where `color-mix` is unsupported. Link previews use `og-image.jpg` via `og:image` (1200×630 declared, and the file really is 1200×630) and a `summary_large_image` Twitter card with `twitter:image:alt`; the page also carries a self-referencing canonical link, `og:locale` (`en_US`), `og:site_name`, `CollectionPage` JSON-LD structured data, and a `sitemap.xml`. The hero preload is marked `fetchpriority="high"` so the largest paint wins bandwidth over the fonts. Printing gets a dark-on-white stylesheet (the hero, truth-check and closing sections would otherwise print near-white text on white paper), with controls hidden, cards kept whole, source URLs spelled out, and every truth-check reason shown; in forced-colors mode the active filter and the “Source-traced” badge keep a system-colour edge.

## Preview and edit

Preview locally with any static server, e.g. `python3 -m http.server 8000` in this directory, then open `http://localhost:8000/`. Serve it over HTTP rather than opening the file directly if you want to test shared filter links: the `?theme=&q=` URL sync uses `history.replaceState`, which some `file://` setups reject (the page catches that and keeps searching, but the URL will not update).

To add a teaching:

1. Add one object to the `items` array in `index.html` (fields below).
2. Add its Hinglish line to the `hinglish` map, keyed by the exact `book` string — the page warns in the browser console if this step is missed, and likewise names a typo'd theme key (`t`), a duplicate teaching, a teaching missing its quote/takeaway/source, a source link that is not http(s), a truth-check row missing its status/quote/reason, an unknown truth-check status label, or a duplicated truth-check quote. A half-typed teaching renders as a sparse card instead of printing “undefined” or blanking the page, an unknown filter value falls back to “All”, and only http(s) source links become clickable (a pasted `javascript:`/`data:` URL renders as plain text). (The second William James Ch. IV item is the one exception: it is special-cased in `getHinglish` because both James items share a book key.)
3. Nothing else needs updating by hand: the hero stats, the "All N" label, and the per-theme counts are derived from the tables at load. Bump `lastmod` in `sitemap.xml` when the change is published.

To add a truth-check entry, append `[status, quote, reason, source-link]` to the `myths` array; the link may be omitted when no reliable tracing exists.

## Data shape

Each teaching in `index.html` is one object in the `items` array:

- `t` — theme key: `mind`, `focus`, `habit`, `desire`, or `failure`
- `book` — book plus location, e.g. `Bhagavad Gita 2.47`
- `q` — the source-traced quotation
- `take` — the student takeaway in plain English
- `src` / `url` — named translation or edition, plus its source link; every teaching now carries one (the last three added: Epictetus Enchiridion 1 → MIT Classics, Sun Tzu Art of War IV.15 and Kautilya Arthashastra I.6 → Wikisource). Two links were re-pointed after a full link check (Dec 2026): Tao Te Ching 64 → MIT Classics (the old beta.the-eye.eu sacred-texts mirror returns an empty reply) and Cajal → the AMACAD article page (the Daedalus PDF returns 403). The Firstpost, Techstory and sacred-texts.com links 403 from a datacenter IP but their homepages do too, so they were left alone as bot-blocking, not dead links. Two source links stay `http://` on purpose: satyananda.eu and nothingistic.org do not serve HTTPS (checked 2026-11-19), so upgrading them breaks the links.
- `note` — optional translation note, shown under the takeaway

Every teaching also needs a Hinglish line in the `hinglish` map, keyed by `book` — except the second William James Ch. IV item, which `getHinglish` special-cases because both items share one book key. Truth-check entries live in the `myths` array as `[status, quote, reason, source-link]`.
