# Knot AI

Site for Knot AI, an inference layer for long-running AI agents on Indian GPUs.

Static HTML. `index.html` carries its own CSS and JS; `page.css` is shared by the
sub-pages (`privacy.html`, `research/`). No build step: serve the folder.

- Theme: dark by default, follows the system on first visit, saved in `localStorage`.
- Early-access form: Netlify Forms (`early-access`).
- New research note: copy `research/note-template.html`, then link it from 4.0.
