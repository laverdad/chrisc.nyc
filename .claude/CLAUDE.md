# chrisc.nyc

Personal site of Christian Colón. One static page, served by GitHub Pages at https://chrisc.nyc.

## How it is published

- GitHub Pages publishes the root of `main`. Every push or merge to `main` is live within a minute or two. There is no staging site and no build step.
- `CNAME` holds the custom domain. Never delete or edit it.
- Work on a branch and open a pull request. Do not push to `main` without Christian's say-so. He merges.
- Check a change by opening `index.html` from disk. All paths are relative.

## What the site is

- `index.html` is the whole site: markup, styles and the intro script are inline. No frameworks, no build, no external requests, no analytics, no trackers, no CDNs.
- Fonts are self-hosted in `fonts/` (Inter, Space Grotesk, JetBrains Mono). Keep the license files beside them.
- `logo.svg`, `favicon.svg`, `favicon-32.png` and `apple-touch-icon.png` are the only image assets.
- This repository is public, and Pages serves every file in it except those whose names begin with a dot or an underscore. Commit nothing that should not be read by anyone.

## Content rules (Christian's decisions; ask before changing any of them)

- Detail stays below his LinkedIn profile. No internal team, committee, tool or system names from his employers. The one named exception is the Architecture Review Board.
- No dates other than the role and education ranges already on the page. No statements about availability or employment status.
- Contact: the email link stays HTML-entity-obfuscated. No phone number. Location is "New York, NY" only.
- No claim that is not already on the page or on his résumé. Ask before adding a fact.
- The lede stays in the past tense.

## Design rules

- Dark, modern look. It does not borrow the résumé's branding.
- The intro is a boot sequence: five nodes over an SVG skyline, a skip button, a replay link in the colophon, and fallbacks for reduced motion and for no script. Keep all of them working.
- No "interactive edition" label in the terminal text.
- No logo watermark in the hero. Three placements were tried and rejected. The mark lives in the header, the intro nodes and the section-index squares.
- Accessibility: semantic landmarks, a skip link, WCAG AA contrast, visible focus states, keyboard navigation, no horizontal overflow.
- The colophon ("About this site") says how the site was made. Keep it true if the way it is made changes.

## Before any change goes live

1. Show Christian the change (a screenshot or the diff) and wait for his yes.
2. Check the page at a phone width and a desktop width, with reduced motion on and with scripts off.
3. Confirm no external request was added: search the diff for `http`.
