---
autodev: true
---
# muni·muni site: overview

Signed off by Max on 2026-11-14.

- Repo: https://github.com/proteanP/MuniMuniLeather
- Live: https://munimunileather.com (after M2)
- Etsy shop: https://www.etsy.com/shop/MuniMuniLeather

## What and why
A small website for muni·muni, a handmade leather-goods brand. It is the URL on the business card: not a store, but an entry point that sends visitors to the Etsy shop, Instagram, or a contact form. A previous attempt (React/Vite plus a CMS, in the same repo) was overengineered and never finished; this one stays small.

## Decisions
- Not a store and no mailing list (maybe later). Calls to action: Etsy shop, Instagram, contact form.
- Instagram: no handle yet. The link stays hidden until the content file has a handle.
- 2026-11-28: Shipped Max's own minimal mockup (logo, tagline, Etsy button, custom-orders line with email, product photos) on GitHub Pages, deployed from `main` by Actions. The repo stays public and contact is a mailto link. Cloudflare, the form and the A–D variations are on hold; the sections below describe that original plan.
- Page scope (links-only, one page with a small gallery, or a few pages) is chosen from the M1 variations. Max and the owner may mix and match look and scope.
- The owner edits the site with ChatGPT Codex, which opens PRs on the repo; merging to `main` deploys. So the code must be easy for an AI to edit and clean: all text, links and image lists in one content file; one component per section; colors and type as design tokens in one place; no duplication. Adding a photo must need only the image file plus one entry in the content file. `AGENTS.md` explains how to edit.
- PR safety net: every PR runs the build and gets a preview deploy, so a broken Codex PR is visible before merge.
- Stack: Astro, static output, no client JS except what the form needs.
- Hosting: Cloudflare Workers with static assets (plus the form endpoint), in the owner's Cloudflare account, where the domain's zone already lives; the owner adds Max as a member. Deploy from GitHub Actions on push to `main`. M1 previews may use our own Cloudflare account until that access exists.
- Repo: reuse `proteanP/MuniMuniLeather` (Max has admin). Keep the old code on an `old-site` branch, replace `main` with the new site in a normal commit (no force-push). The repo goes private at go-live (006), not before: the current site is GitHub Pages from this repo, and the owner's free org can only serve Pages from public repos.
- No Etsy auto-sync for now; product photos are files in the repo.
- Starting content: placeholders (Etsy blocks an automated browser). Real photos and About text come from Max before go-live (task 007). The logo is the low-res Etsy shop icon until the owner provides the hi-res file.
- Contact form: name, email, message. Cloudflare Turnstile against spam. Each submission is emailed via Cloudflare email sending to the owner's inbox (a verified destination), addressed from or to hello@munimunileather.com with reply-to set to the sender. A copy of each submission is stored in D1 as a backup; it is read in the Cloudflare dashboard, with no viewer page.
- Email Routing: hello@munimunileather.com forwards to the owner's inbox. Check the domain's existing MX and mail records before enabling, since Email Routing replaces MX.
- Quality bar: WCAG AA contrast on the beige background, alt text on every image, self-hosted fonts with licences that allow it, page metadata (title, description, favicon, social preview image).
- Out of scope: store or checkout, mailing list, Etsy sync, CMS, analytics.

## Run and check
- Run: `npm run dev` (with the form endpoint: `npx wrangler dev` once it exists)
- Check: `npm run build` succeeds. No automated tests (Max's call); QA is screenshot review.

## How QA drives it
Build and serve the site, take Playwright screenshots at desktop (1440x900) and mobile (390x844), look at them, and list visual and functional issues against the criteria. For the form, submit it against `wrangler dev` with Turnstile test keys, check the D1 row, and check the email send through a local stub that logs instead of sending. Real email delivery is Unverified until go-live.

## Design direction
The owner's aesthetic: rustic, indie, artisanal, clean, minimal; paper-ish, elegant, light beige paper-like background. It must not look like AI slop, lazy, or corporate: a contemporary site for a creative. Logo: hand-drawn squiggle glyphs with a small lowercase serif "muni·muni". Follow the app-design skill; once a direction is picked it lives in the repo's `DESIGN.md`.

## Dev process
Roles each task goes through, in order: builder, designer (visual tasks only: 002 onward where the look changes), reviewer, qa.
QA is screenshot review, not automated tests.
Worktrees: no
Milestone review: yes after M1 (Max and the owner pick a variation together). M2 ships without a pause.

## Waiting on Max or the owner
- Cloudflare membership on the owner's account (blocks 006).
- The inbox hello@ forwards to (blocks 006).
- The real product photos and About text (blocks 007).
- Codex access to the repo, the hi-res logo, the Instagram handle (none block a task).
