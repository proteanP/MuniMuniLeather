---
title: Placeholder starting content
status: done
milestone: 1
---
# Placeholder starting content

## Criterion
8 neutral placeholder product photos (web-optimized, around 200 KB or less each, with licences that allow use, e.g. self-generated or public-domain leather-goods shots), placeholder About text clearly marked as such, the logo (the Etsy shop icon, which loads fine from i.etsystatic.com: https://i.etsystatic.com/66775541/r/isla/0a17a5/87191207/isla_200x200.87191207_i487k0o8.jpg) and the Etsy shop URL are in the repo and the content file. Adding a photo needs only the image file plus one content-file entry.

## Check
Files are present, the content file references them, the build passes, and QA adds a test photo by following AGENTS.md and sees it in the build.

## Unverified

## Notes
Etsy 403s an automated browser, so Max chose placeholders for now (2026-11-14). Real photos and text come in task 007.

## Log
- 2026-11-14 builder: Etsy shop page returns 403 "Access is temporarily restricted" (bot detection) to headless Playwright Chromium . Handed back: Max needs to supply 6 to 12 photos, the About text and the shop icon. No repo changes.
- 2026-11-14 qa: PASS on build/002-placeholder-content @ 88e8b77. `npm run build` passes. 8 placeholder photos in `public/photos/` (all 1000x1000 JPEG, 42 to 111 KB; commit says AI-generated with FLUX.1 schnell, whose outputs are free to use), each referenced in `src/content/site.json` with descriptive alt text; About text starts "[Placeholder About text: replace before launch.]"; logo `public/brand/logo-etsy-icon.jpg` (200x200, visually the Etsy shop icon) referenced via `brand.logo.file`; Etsy link https://www.etsy.com/shop/MuniMuniLeather in `links.etsy`. Served `dist` with `astro preview`, Playwright at 1440x900 and 390x844: all 9 images load, no 4xx or console errors, no horizontal overflow, photos look like neutral leather goods. Followed AGENTS.md only: added `public/photos/qa-test-wallet.jpg` (1000x750, 16 KB) plus one `photos` entry, rebuilt; it appeared as the 9th gallery tile at both sizes with its alt text (non-square image is cropped to a square tile). Reverted; working tree clean.
- 2026-11-14 builder: 8 AI-generated (FLUX.1 schnell) placeholder photos, placeholder About text, Etsy icon as logo, all in site.json; page split into section components; AGENTS.md updated. Designer and reviewer passed after fixes (link labels moved to site.json, logo no longer cropped). Merged in PR #73. Preview deploy fails until Cloudflare secrets exist.
