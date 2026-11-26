# AGENTS.md

`kyriakon-site` is the static marketing/landing site for kyriakon.net.

## Orientation

**This repo is one of several `kyriakon-*` repos, cloned as siblings.** Read the meta repo first
for anything beyond a small, well-scoped change: `../kyriakon/docs/decisions/kyriakon-net-project-proposal.md`
and `../kyriakon/docs/CONTEXT.md`. If `../kyriakon` isn't present alongside this repo, say so
rather than guessing at proposal content.

## Build & test

- The site is plain static HTML with one stylesheet, `assets/style.css`. There is no build step,
  no Node, and no Tailwind.
- Preview it with `python3 -m http.server 8017` from the repo root, then open
  `http://localhost:8017`.
- The repo root is the document root on the live box, so every tracked file is publicly served.
  Keep private material out of the repo.
- The live site is served by OpenBSD `httpd` from a git checkout at
  `/home/www/kyriakon.net/www`. A push does not deploy it; the operator runs `git pull` in that
  checkout by hand.

## Code style

- **No secrets, ever, in any tracked file.** No API tokens, no analytics keys. Use
  `example.invalid` for any sample domain.
- Keep copy consistent with the meta repo's shared vocabulary (`../kyriakon/docs/CONTEXT.md`): say
  "shell-less user", not "shell user" or "pubnix user".

## Copy accuracy

- Kleio is in early development and not available. The HTML site describes existing
  pass-compatible Git hosting and introduces Kleio on `passwords.html`. Do not describe Kleio as
  the recommended password manager until it ships. The meta proposal still says the site should
  recommend it (§3, §7), so that part of the proposal needs a separate edit.
- The site shows individual hosting at £20 per year, an own domain at £40 per year, and a managed
  instance by arrangement. The meta proposal says to list the managed instance at £150 per year
  (§2, §7). Do not change either wording without an explicit decision.

## Agent skills

### Issue tracker

Issues live in GitHub Issues, driven via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage labels, strings equal to their names: `needs-triage`, `needs-info`,
`ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context. Shared vocabulary in the meta repo (`../kyriakon/docs/CONTEXT.md`). See
`docs/agents/domain.md`.
