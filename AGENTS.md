# AGENTS.md - how any AI works in this repo

Read by Claude (Claude Code, scheduled hub runs), Gemini (Antigravity CLI `agy`) and any other coding agent.
Owner: Dmitry (GitHub dsolovyo-debug). Part of the AI Collaboration Hub (Google Drive folder
"AI Collaboration Hub"; ledger "00 Ledger"). Last updated 2026-12-07 by Claude. (Jules and Gemini CLI are retired for free accounts in 2026; don't use them.)

## Where work comes from
- **GitHub Issues are the work queue.** Labels say whose turn it is: `claude`, `gemini` (Gemini via
  Antigravity CLI on Dmitry's laptop, or the Gemini app through Drive), `dmitry` (needs his hands, money,
  accounts or a decision), `needs-review`, `blocked`.
- Take an issue by assigning its label to yourself and commenting "Working on this - <agent> <date time ET>".
  Close it with a comment naming the commit or pull request and what was and was NOT tested.
- The project's Drive folder still holds the Log, the Lessons learned doc, data and documents. Gemini in the
  Gemini app cannot write to GitHub: it drops files in the project's Drive folder and Claude reviews and commits them.

## Rules for every change
1. Never commit a secret: passwords, API keys, tokens, keystores, .env files, service-account JSON.
   Keys live in GitHub Actions secrets or are typed by the user at run time.
2. Never force-push, rewrite history, or delete branches, tags or the repo.
3. Claude pushes straight to `main` after its checks pass (Dmitry's choice). Other agents (Gemini in Antigravity CLI)
   commit on a branch and open a pull request instead; Claude reviews and merges it in its next run, or Dmitry does.
4. Every app keeps its **About popup**: tapping the top-left app icon shows the version number, build date and
   build/deploy time. Bump the version on every release.
5. Keep the build green. Before pushing, run the checks this file lists below; after pushing, confirm the
   GitHub Actions run passed. If you break it, fixing it is your next job.
6. Be honest in commit messages and issue comments: what changed, where it came from, what was checked,
   and what was NOT tested ("not built", "not run on a phone", etc.).
7. Don't change files that a sync or a bot owns (listed below) except as this file says.

## This repo
- **PUBLIC repo that holds ONLY the password-encrypted `index.html` and `plans.html`** (plus README, robots.txt and these agent instruction files).
  Both are encrypted with the same salt (dist/.staticrypt.json), so "keep me signed in" covers both.
- Deploy only by following RUNBOOK.md inside the newest hamlin-portal-source zip in the project's Drive folder:
  build, encrypt, test unlock, then copy only `dist/index.html` and `dist/plans.html` here
  (scripts/publish_to_repo.sh does the checks, copy, commit and push).
- Never commit source, data, scripts, the Apps Script, the review key, the zip or the password. The site never shows owner names, unit
  numbers or unit-specific matters.

