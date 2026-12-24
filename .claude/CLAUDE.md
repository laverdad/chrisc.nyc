# chrisc.nyc

Personal site of Christian Colón: a one-page home page and an essay section, all static files, served by GitHub Pages at https://chrisc.nyc.

## How it is published

- GitHub Pages publishes the root of `main`. Every push or merge to `main` is live within a minute or two. There is no staging site and no build step.
- `CNAME` holds the custom domain. Never delete or edit it.
- Work on a branch and open a pull request. Do not push to `main` without Christian's say-so. He merges.
- All paths are relative. The home page can be checked by opening `index.html` from disk. The essay section links to folders (`essay/`, `../`), so check it through a local static server run from the repository root, for example `python3 -m http.server`.

## What the site is

- `index.html` is the whole home page: markup, styles and the intro script are inline. No frameworks, no build, no external requests, no analytics, no trackers, no CDNs. The same holds for the essay section.
- `crossing-the-event-horizon/` is the essay section. See "The essay section" below.
- Fonts are self-hosted in `fonts/`. Inter, Space Grotesk and JetBrains Mono are the home page's. Noto Serif (variable, upright and italic) and Lato (400 and 700) are the essay section's. All are under the SIL Open Font License. Keep the license files beside them.
- `logo.svg`, `favicon.svg`, `favicon-32.png` and `apple-touch-icon.png` are the only image assets outside the essay section.
- This repository is public, and Pages serves every file in it except those whose names begin with a dot or an underscore. Commit nothing that should not be read by anyone.

## The essay section

*Crossing the Event Horizon: How Artificial Intelligence Is Transforming Our Past, Present, and Future*, published December 15, 2026 under the masthead "A Civilization in Transition".

- Addresses: the landing page is `/crossing-the-event-horizon/`, the full essay is `/crossing-the-event-horizon/essay/`, the 10-minute essay is `/crossing-the-event-horizon/life-and-liberty/`, its Spanish edition is `/crossing-the-event-horizon/vida-y-libertad/` and the executive summary is `/crossing-the-event-horizon/summary/`. The canonical address and `og:url` of the landing page is https://chrisc.nyc/crossing-the-event-horizon/. These addresses have been shared; do not move them.
- Files, all inside `crossing-the-event-horizon/`: `index.html`, `essay/index.html`, `life-and-liberty/index.html`, `vida-y-libertad/index.html`, `summary/index.html`, the shared `style.css`, `images/` (the `.webp` artwork, `social-share.jpg` and the 10-minute essay's `short-*` files), `video/` (see "The trailers" below), `crossing-the-event-horizon.pdf` (the official publication), `crossing-the-event-horizon-life-and-liberty.pdf` (the 10-minute essay), `cruzando-el-horizonte-de-eventos-vida-y-libertad.pdf` (its Spanish edition) and `executive-summary.pdf`. The artwork masters, the alternate trailer and the brand style guide stay out of the repository.
- The text is Christian's and is published exactly as he supplied it. The pages are plain static HTML made once from his Markdown; there is no build step and the Markdown is not in the repository. Do not rewrite, shorten, add to or "fix" the essay, the 10-minute essay or the summary. If the text changes, he supplies it, and each PDF changes together with its page.
- The Spanish edition of the 10-minute essay, *Cruzando el horizonte de eventos: Vida y libertad en una civilización dependiente de la IA*, lives at `vida-y-libertad/`. The site has no language folders: English pages carry no `/en/`, so the Spanish page carries no `/es/`. It shares `style.css`, the `short-hero-*` artwork and the short trailer with the English page, and has its own text-free link preview image, `images/short-social-share-es.jpg`. The page is `lang="es-US"`; its navigation, controls and accessible names are in Spanish, and anything that leads to an English page says so. The Spanish text is Christian's and is carried as supplied, like the English. Its publication date is December 17, 2026; December 15 belongs to the original work.
- The two short editions link to each other near the byline ("Leer en español", "Read in English") and carry reciprocal `hreflang` entries (`en-US`, `es-US`, and `x-default` pointing at the English page), each with its own canonical address. The Spanish Article data names the English short essay in `translationOfWork` and the full essay in `isBasedOn`. The landing page links to the Spanish edition in two places, beside each "Read the 10-Minute Essay" button ("Ensayo breve en español"); the full essay and the summary do not link to it. The full essay and the summary exist in English only.
- The trailers, in `video/`: `official-trailer-35s.mp4` is the full essay's trailer, shown on the landing page. `life-and-liberty-trailer-15s.mp4` is the short essay's trailer, shown at the end of both short editions from the same file. Its on-screen text is in English, so the Spanish page labels it "Tráiler en inglés con subtítulos en español" and turns on `life-and-liberty-trailer-es.vtt` by default. The subtitle cues are placed clear of the English lettering in the frame; check them at a phone width if either file changes. `official-trailer-37s.mp4` is the earlier cut, kept so old direct links work and for rollback; no page uses it. Do not recompress any of them. Each player has a text alternative beside it, supplied by Christian.
- The essay keeps its stable anchors: one `id` per section, `note-N` on each of the 49 endnotes and `ref-N-K` on each reference to one. Every reference links to its note and every note links back to each of its references. Keep both directions working.
- The 10-minute essay, *Crossing the Event Horizon: Life and Liberty in an AI-Dependent Civilization*, is an adaptation of the full essay, not a replacement for it and not an executive summary. It has its own subtitle, artwork (the `short-*` images, shown whole and never cropped, so the amber ring reflected in the glass stays visible), canonical address, link preview and PDF, and one `id` per section. It links to the full publication near its opening and in its closing adaptation note, and the landing page, the full essay, the summary and the Spanish edition all link to it. It carries the same publication date as the full essay, December 15, 2026.
- Link preview: `images/social-share.jpg` (1200 by 630) is the `og:image` of the landing page, the essay and the summary, and `images/short-social-share.jpg` is the 10-minute essay's and the text-free `images/short-social-share-es.jpg` is its Spanish edition's, each as an absolute URL with width, height and alt text. `og:type` is `article`. Each page has its own title, canonical address, Open Graph and Twitter card tags and Article structured data. The wording comes from the metadata Christian supplied with the essay.
- Scripts: the essay page has one small inline script that marks the current section in the contents list. Everything reads and works without it. The landing page, both editions of the 10-minute essay and the summary page have no script.
- No trailer plays by itself. Each loads no video until asked (`preload="none"`) and has a text alternative beside it. The Spanish page's small subtitle file is the one thing a player fetches up front.

## Content rules (Christian's decisions; ask before changing any of them)

- Detail stays below his LinkedIn profile. No internal team, committee, tool or system names from his employers. The one named exception is the Architecture Review Board.
- No dates other than the role and education ranges already on the page. No statements about availability or employment status. The one exception is the essay section, which may carry its publication date, December 15, 2026, the Spanish edition's own publication date, December 17, 2026, and the dates inside the essays' own text. The home page's date rule does not change.
- Contact: the email link stays HTML-entity-obfuscated. No phone number. Location is "New York, NY" only.
- No claim that is not already on the page or on his résumé. Ask before adding a fact. The essay and its summary are his own published text and are carried as written.
- The lede stays in the past tense.

## Design rules

- The home page has a dark, modern look. It does not borrow the résumé's branding.
- The essay section has its own look and does not use the home page's: midnight navy for the landing page, light ivory for reading, the palette at the top of `crossing-the-event-horizon/style.css`, Noto Serif for headings and text, Lato for navigation and labels. It keeps the site's header mark, which links back to the home page. It has no boot-sequence intro.
- The home page's intro is a boot sequence: five nodes over an SVG skyline, a skip button, a replay link in the colophon, and fallbacks for reduced motion and for no script. Keep all of them working.
- No "interactive edition" label in the terminal text.
- The home page hero carries one link to the essay, below the lede.
- No logo watermark in the hero. Three placements were tried and rejected. The mark lives in the header, the intro nodes and the section-index squares.
- Accessibility: semantic landmarks, a skip link, WCAG AA contrast, visible focus states, keyboard navigation, no horizontal overflow.
- The colophon ("About this site") says how the site was made. Keep it true if the way it is made changes.

## Before any change goes live

1. Show Christian the change (a screenshot or the diff) and wait for his yes.
2. Check the page at a phone width and a desktop width, with reduced motion on and with scripts off.
3. Confirm no external request was added: search the diff for `http`. Ordinary links out (the essay's source links in its endnotes, the share links, LinkedIn) are fine; anything a page would load from another host is not.
