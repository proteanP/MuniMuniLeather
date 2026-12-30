---
title: Make an even more minimal variation
status: done
milestone: 1
---
# Make an even more minimal variation

## Criterion
A fourth variation, more minimal than A, B and C: a big logo, 1 to 2 sentences of prose, photos, and links (Etsy, Instagram, contact), and nothing else. Contact stays reachable as one of the links. It is at its own preview URL.

## Check
QA screenshots it at desktop and mobile and lists issues. The designer's sign-off is in the Log.

## Unverified
- Whether Max and the owner like the look; that is the M1 milestone review.

## Notes
Max's feedback on the M1 variations (2026-11-15): "I kinda want one that is even more minimal. Big logo. Literally like 1-2 sentences prose. Photos. Links." Build on the existing variations' work where it fits (branches design/*). Previews are temporary.

## Log
- 2026-11-15 builder: built variation D "Maker's mark" on branch `design/d-minimal` (unmerged, like A to C). A big vector logo (traced from the Etsy icon, with the wordmark set in Libre Caslon Text), one sentence, "Shop on Etsy" and "Write to us" links, and a photo grid with a wide first photo.
- 2026-11-15 designer: PASS after three rounds; WCAG AA passes (ink 14.0:1, accent 5.85:1). Critique and fixes: the right half of the desktop fold was empty and the links drifted away from the logo, fixed by setting the sentence and links beside the logo as one lockup with a max width; the mobile links were 35px tall, now 46px; a uniform 4x2 grid became 3 columns with a wide first photo (a tall hero tile cropped the product out, so it was changed to wide); the logo's box was tightened so its ink lines up with the text; the paper grain was made visible; the arrows on the links were dropped; an unused color token was removed.
- 2026-11-15 reviewer: PASS with optional findings. Fixed: layout rules now live only in the page (no grid areas inside components), the wide first photo stays visible when it's the only one, the unused display-font token, the stale comment and the unused `brand.tagline` were removed, and AGENTS.md notes the wide first photo and the original logo file. Not fixed: the sentence is invented placeholder copy without a marker (it would spoil the preview); task 007 replaces it.
- 2026-11-15 qa: PASS. Branch `design/d-minimal` at 45c7fd8. `npm run build` passes in the repo, and `npm ci && npm run build` passes on a clean `git archive` of the branch. The preview returns 200 and matches the fresh `dist/index.html` byte for byte. Playwright at 1440x900, 390x844, 800x1000 and 320x640: the page has only a big logo (an inline SVG with `role="img"` and `aria-label="muni·muni"` in the h1), one sentence, the links "Shop on Etsy" (goes to the Etsy shop) and "Write to us" (`mailto:hello@munimunileather.com`), and 8 photos. There is nothing else on the page: no header nav and no footer. All 8 images load with descriptive alt text. There are no console errors, no failed requests and no horizontal scroll (scrollWidth equals clientWidth at every width). Links are 58px tall on desktop and 46px on mobile. Instagram is hidden because `links.instagram.url` is empty, as the spec says. In a throwaway copy, setting that URL and rebuilding makes an "Instagram" link appear between the other two. Fonts are self-hosted (Libre Caslon Text woff2 in `_astro/`), and the page has no `<script>`. The designer's PASS is in the Log. Screenshots are in the QA scratch dir (desktop.png, mobile.png, and full-page versions). Minor, not blocking: the italic sentence's first glyph sits a few px left of the links' left edge (italic overhang).
- 2026-11-15 builder: QA passed. Pushed `design/d-minimal`; it stays unmerged until the pick, like A to C. The contact link is a mailto to hello@munimunileather.com, which won't deliver until Email Routing is set up in 006.
