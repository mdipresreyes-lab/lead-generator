# lead-generator wiki

## Protocol

Every AI working in this repo follows these steps before any task.

1. Read this whole wiki first.
2. Verify it against `git log` and the open PRs (`gh pr list --repo mdipresreyes-lab/lead-generator`). Fix every disagreement before you start. The repo wins over the wiki.
3. Update this wiki before ending any session that changed code, config or state.
4. Sign and date-stamp every entry with agent name, machine, date and why. Format: `[2026-12-24, Claude Code on M5] Changed X because Y`. For a recorded fact, the why is its source.
5. Keep this file under 200 lines. Shorten old Session log entries first.
6. Never delete a locked decision or a dead end without Manny's word. Mark it SUPERSEDED, sign the mark, and leave the entry in place.
7. Mark anything you could not verify UNVERIFIED. Never put secrets, tokens, passwords or personal data in this file.

This repo is public. Write only what may be public here. Never add a real person's or business's name, email, phone or address (`CONTRIBUTING.md`).

## What this is

[2026-12-24, Claude Code on M5] Section written from `README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `harvey.yaml`, `pyproject.toml` and the last 30 commits at 4237f07, because this wiki is new.

- **Purpose:** Harvey, an autonomous sales agent. It finds businesses, writes cold email, sends it after approval, reads replies and books meetings. It runs on a Claude Code or Codex subscription, not on a paid model API.
- **Fork of:** `ethanplusai/sellbird` (MIT). This copy still uses the name Harvey. `main` has no changes of its own besides this wiki.
- **Runs at:** the user's computer: `harvey run` for the loop and `harvey dashboard` at `127.0.0.1:5555`. Data is in `data/harvey.db`, which is not in git.
- **Deployed by:** nothing. `Dockerfile` and `docker-compose.yml` are for running it locally.
- **Depends on:** Python 3.11 or newer, the `claude` or `codex` command, a mailbox (Gmail, Microsoft 365 or SMTP), and optional search and email-check services.
- **Depended on by:** no other repo of this account checks it out or imports it (searched 2026-12-24).
- **Check before committing:** `python -m pip install -e ".[dev]"`, then `python -m pytest -q`.
- **Secret names:** in `.env` on the user's computer, listed in `.env.example`. Settings are in `harvey.yaml`, and `harvey.local.yaml` wins when it exists.
- **Read next:** `CLAUDE.md` to help someone use Harvey, `CONTRIBUTING.md` before changing its code.

## Locked decisions

- [2026-12-24, Claude Code on M5] No real contact data in commits, tests, docs or pull requests. Use `example.com` style data and report live results as counts. Source: `CONTRIBUTING.md`.
- [2026-12-24, Claude Code on M5] Test email goes only to an address you own, and tests never send real email. Source: `CONTRIBUTING.md`.
- [2026-12-24, Claude Code on M5] Every email waits for approval in the Outbox by default (`require_approval: true`). Source: `harvey.yaml`.
- [2026-12-24, Claude Code on M5] Harvey proposes signals and a person confirms them. Nothing is collected before that. Source: `CLAUDE.md`, Step 4.
- [2026-12-24, Claude Code on M5] If plain code can get an answer, do not use a model for it. Source: `README.md`, Philosophy.
- [2026-12-24, Claude Code on M5] Harvey always tells the truth when someone asks if it is an AI. Source: `README.md`, Legal and deliverability.
- [2026-12-24, Claude Code on M5] No autonomous AI cold calls. Voice will need consent first. Source: `README.md`, Roadmap.

## Current state

- [2026-12-24, Claude Code on M5] `main` was the original's 4237f07 (2026-10-27) before this wiki, 210 commits behind the original on 2026-12-24.
- [2026-12-24, Claude Code on M5] Version 0.3.0 in `pyproject.toml`. `README.md` still says the current release is 0.2.1.
- [2026-12-24, Claude Code on M5] No pull requests are open. GitHub Actions has never run in this fork, so run the tests by hand.
- [2026-12-24, Claude Code on M5] Whether Harvey is in use, and with which settings: UNVERIFIED here. That lives outside git, and this file is public.

## Dead ends

- [2026-12-24, Claude Code on M5] Asking Serper for more than 10 results at a time: free accounts refuse it, so requests are capped at 10. Source: commit 3421164.
- [2026-12-24, Claude Code on M5] Codex versions other than 0.159.3 are refused. Source: `CLAUDE.md`, Explaining Harvey to Users.

## Gotchas

- [2026-12-24, Claude Code on M5] LinkedIn automation breaks LinkedIn's terms and can get the account restricted. It is off by default. Source: `README.md`, Legal and deliverability.
- [2026-12-24, Claude Code on M5] Send cold email from a separate domain that has been warmed up for 2 to 4 weeks, never from the main domain. Source: `README.md`, Legal and deliverability.
- [2026-12-24, Claude Code on M5] On macOS with Python 3.13, "No module named harvey" after an install is a hidden-file problem. Run `harvey install` again. Source: `CLAUDE.md`, Common Issues.
- [2026-12-24, Claude Code on M5] Never read out or paste the dashboard token. It unlocks the dashboard. Source: `CLAUDE.md`.
- [2026-12-24, Claude Code on M5] Harvey starts Claude without `CLAUDE.md`, hooks or tools, so the agents inside Harvey never see this wiki. Source: `README.md`, Why the subscription thing matters.
- [2026-12-24, Claude Code on M5] `main` now carries this wiki on top of the original. When you sync with the original, merge. Never choose "Discard commits", because that deletes the wiki. If `CLAUDE.md` conflicts, keep the original's text and the wiki rule.
- [2026-12-24, Claude Code on M5] `gh pr create` in a fork can target the original project. Always pass `--repo mdipresreyes-lab/lead-generator`.

## Session log

- [2026-12-24, Claude Code on M5] Created this wiki and `AGENTS.md`, and added the wiki rule to `CLAUDE.md`, because every AI working here needs the same context. No code changed.
