---
title: Build out the chosen design
status: done
milestone: 2
---
# Build out the chosen design

## Criterion
The chosen variation is complete: logo, short about, gallery if the chosen scope has one, Etsy link, Instagram link (hidden while the content file has no handle), and a contact section. All copy, links and images come from the content file. There is no horizontal scroll at 390px wide, contrast meets WCAG AA, every image has alt text, fonts are self-hosted, and no client JS ships except the form's. It has a title, description, favicon and social preview image. `DESIGN.md` records the direction.

## Check
QA screenshots at desktop and mobile, changes one string in the content file and rebuilds to see it change, and checks the built HTML for alt text, metadata and script tags.

## Unverified

## Notes
The variations are unmerged branches `design/a-calling-card`, `design/b-specimen` and `design/c-atelier` (see the 003 Log). Start from the chosen branch. Their `site.json` shapes differ, so mixing a look with another scope means porting by hand around the chosen schema. Reviewer follow-ups from 003:
- All: rewrite `AGENTS.md` for the chosen structure, and add a `DESIGN.md`.
- A: the roman-numeral list in `Links.astro` stops at six. The About offset `calc(10rem + ...)` depends on the logo size. Gallery was deleted.
- B: move the hard-coded "pieces" and "No." into `site.json`. Check the `nth-child` gallery layout with 1, 7 and 13 photos.
- C: the Contact headline leaves "me" on its own line at desktop. Pull the repeated `.page-head` markup into a component. The hero uses `photos[0]` and Featured uses `photos[1..3]`, so make that explicit or document it. Turn the raw rgb in `Footer.astro` into a token. Each `nav` entry needs a page file, which `AGENTS.md` should say.


## Log

- 2026-11-28: Superseded by Max's own minimal design, shipped on GitHub Pages (PR #75).
