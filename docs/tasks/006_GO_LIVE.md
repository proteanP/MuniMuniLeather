---
title: Go live on munimunileather.com
status: done
milestone: 2
---
# Go live on munimunileather.com

## Criterion
Pushing to `main` deploys from GitHub Actions to the owner's Cloudflare account. munimunileather.com and www serve the new site over HTTPS. Email Routing forwards hello@ to the owner's inbox, with the existing MX and mail records checked first. A live test form submission is sent. After the new site is live, the old GitHub Pages site is turned off and the repo is made private.

## Check
curl the live domain and www, see a push to main redeploy, and confirm the D1 row for the live test submission. Check the repo reports private. Its arrival in the owner's inbox goes in Unverified.

## Unverified

## Notes
Blocked until the owner adds Max to their Cloudflare account and gives an inbox address.

## Log

- 2026-11-28: Superseded by Max's own minimal design, shipped on GitHub Pages (PR #75).

- 2026-11-28: Repo stays public and GitHub Pages stays on: a free org can only serve Pages from a public repo.
