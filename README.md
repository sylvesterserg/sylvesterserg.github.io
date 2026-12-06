# sylvesterserg.github.io

Sylvester Sergeant's terminal-style portfolio one-pager, served by GitHub Pages from this repo.

Status: live — 2026-12-06

Visual model: Nika Tolordava's portfolio (https://nitaru.github.io/) — dark terminal window, monospace, numbered sections (01 About – 06 Contact), clickable skills colour-coded by where they were used (Production / Lab / Learning), and a Postmortems section. Content is Sylvester's own: the same material as his GitHub profile README (SlyBuilds + Sylvect only, no employers named).

## Files

- `index.html` — the whole page: inline CSS and one small inline script for the skill → project filter. No build step, no dependencies.
- `.nojekyll` — serve the file verbatim on GitHub Pages.

## Update

Edit `index.html`, push to `main`, and GitHub Pages republishes. Verify the live URL with a cache-busting query (`?t=<epoch>`) after each push.
