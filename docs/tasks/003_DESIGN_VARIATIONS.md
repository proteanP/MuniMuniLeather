---
title: Make three design variations to pick from
status: done
milestone: 1
---
# Make three design variations to pick from

## Criterion
Three variations, each a distinct direction within the design brief in OVERVIEW.md, together covering the three page scopes: links-only, one page with a gallery, and a few pages. Each is at its own preview URL. The designer agent has critiqued each, and its critique and the fixes are in the Log.

## Check
QA screenshots each variation at desktop and mobile and lists issues. The designer's sign-off for each is in the Log.

## Unverified

## Notes
Milestone review follows: Max and the owner pick, possibly mixing look and scope.
Cloudflare secrets aren't set yet, so serve the variations from a private preview server, one URL per variation.

## Log
- 2026-11-14 builder: merged PR #74 (BASE_PATH plus a `url()` helper, so builds can be served from a subfolder). Each variation is an unmerged branch off main, and 004 merges the chosen one.
  - A "Calling card" (`design/a-calling-card`): links only. A ruled journal page with an oxblood margin line, Cormorant Garamond italic and Spectral, and a ruled-line contact form.
  - B "Specimen sheet" (`design/b-specimen`): one page with a gallery. Young Serif, Newsreader and DM Mono specimen labels, a staggered gallery, a stitched seam and a cognac leather-tag Etsy block.
  - C "Atelier" (`design/c-atelier`): a few pages (Home, Work, About, Contact). Gloock and Hanken Grotesk, olive leather blocks, and the hero photo set on an offset olive slab.
- 2026-11-14 designer: PASS on all three; WCAG AA passes everywhere (lowest ratio is 4.77, C's brick on paper-deep). Critique and fixes:
  - A: text didn't sit on the ruled lines; there was dead space top-right and before the form; the textarea resize handle broke the ruling; mobile link rows were sparse; the mobile headline was small; there were two load animations; the footer repeated the About copy. Fixed: rules offset so baselines sit on them, link rows exactly 3 lines, About moved level with the headline, gaps cut, resize off, numeral column narrowed, larger headline minimum, only the margin-line draw kept, footer changed to "© muni·muni". Exact baseline snapping for every element is left for 004 if A is picked.
  - B: hole at the end of the desktop gallery; mono labels wrapped badly on mobile; the divider stitch was inconsistent (dashes on desktop, dots on mobile); Young Serif body text was heavy; the About text wasn't aligned with the headline. Fixed: the last odd item fills the row, labels put "No." on its own line with tighter tracking, one CSS 6/4 cognac seam, Newsreader for body text, baseline alignment. Not done (nice-to-have): a punched hole on the Etsy tag.
  - C: an orphan tile in the mobile Work grid; captions misaligned per row on desktop; uneven home thumbnails on mobile; the mobile footer rule was short and text ran together; "Write to me" wrapped; subtitles floated; there was a big gap between the mobile logo and nav; no paper texture. Fixed all eight (the About subtitle was dropped).
- 2026-11-14 reviewer: PASS on all three as M1 prototypes; the structure rules hold and the branching approach is sound. Follow-ups for 004 are recorded in 004's Notes.
- 2026-11-14 qa: PASS. Three distinct directions covering the three scopes: A links-only (ruled journal page), B one page with a staggered gallery (specimen sheet), C four pages (Home, Work, About, Contact; Gloock plus olive blocks). Each has its own preview URL, and an index links all three. Designer critique and fixes for each are in the Log above. Evidence:
  - Playwright full-page screenshots of all 6 pages at 1440x900 and 390x844 (2.5s wait), reviewed by eye: no broken images, overlap or clipped text. There's no horizontal scroll at 390px (scrollWidth equals clientWidth on every page), no 4xx responses or failed requests, and no console errors.
  - Every img has alt text: descriptive on the photos, "muni·muni" or "muni·muni, home" on the logo. Each page has a title and meta description. C's nav (Work/About/Contact plus the logo home link) resolves on every page and marks the current page. The "#write" anchors in A and B exist.
  - `npm ci && npm run build` succeeds on a clean `git archive` of each branch (A 1 page, B 1 page, C 4 pages).
  - Minor and non-blocking: on C's Contact page at desktop the headline wraps as "Write to / me". No page has an og:image yet (that's the quality bar, for 004).
- 2026-11-14 builder: QA passed. The variation branches stay unmerged by design until the milestone pick; 004 merges the chosen one. Set to done.
