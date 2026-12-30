---
title: Reset the repo to a fresh Astro site
status: done
milestone: 1
---
# Reset the repo to a fresh Astro site

## Criterion
The old code is on an `old-site` branch. `main` is a fresh Astro skeleton with one content file, one design-tokens file, an `AGENTS.md` telling Codex where to edit text, links and photos, and the agent harness `CLAUDE.md` pointing at this KB folder. Every PR runs the build and gets a preview deploy.

## Check
The `old-site` branch exists, `npm run build` passes, the files exist, and a test PR shows a passing build check and a preview URL.

## Unverified

## Notes
Hand-back (2026-11-14):
- Making the repo private will take down the current live munimunileather.com: `proteanP` is a free org, and GitHub Pages on a free plan only serves public repos (the live site is Pages from `gh-pages`, proxied by Cloudflare). Make it private now (site down until M2) or wait until go-live (006)?
- Preview deploys need GitHub secrets `CLOUDFLARE_API_TOKEN` (Workers Scripts: Edit) and `CLOUDFLARE_ACCOUNT_ID` on the repo, from our Cloudflare account for M1. After they're set, run one `npx wrangler deploy` so the `munimunileather` Worker exists, then re-run the preview job on a PR.
Section components come with the chosen design (004), not here. Harness CLAUDE.md template: `~/.claude/skills/new-project/harness/CLAUDE.md`.

Max (2026-11-14): make the repo private at go-live (moved to 006), not now.

## Log
- 2026-11-14 builder: `old-site` branch pushed; Astro skeleton (site.json, tokens.css, AGENTS.md, harness CLAUDE.md, wrangler.jsonc, PR workflow) merged via PR #72 (main requires PRs). Reviewer approved; nits applied. Build check passes on PR #72; preview job fails until Cloudflare secrets exist. Repo still public. QA not run: two criteria blocked on Max.

- 2026-11-28: Superseded by Max's own minimal design, shipped on GitHub Pages (PR #75).
