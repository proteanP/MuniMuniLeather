---
title: Contact form that emails the owner
status: todo
milestone: 2
---
# Contact form that emails the owner

## Criterion
The form takes name, email and message, with validation, Turnstile, and success and error states. Each valid submission is emailed to the owner's inbox via hello@munimunileather.com with reply-to set to the sender, and a copy is stored in D1.

## Check
QA submits valid and invalid input against `wrangler dev` with Turnstile test keys, sees the right states, finds the D1 row, and sees the stubbed email send logged. Real delivery goes in Unverified until go-live.

## Unverified

## Notes


## Log

- 2026-11-28: On hold. The site shipped on GitHub Pages, which cannot run the form backend; contact is a mailto link to hello@. Needs the move to Cloudflare first.
