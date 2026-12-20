# AGENTS.md — software-factory
Public repo: factory + small tools. Owner (Alexandru) doesn't code — tests/scripts stand in for review. Never deployed; no site.

## Hard Limits
- Never deploy, publish, or host (no GitHub Pages, no hosting config, no `.github/` workflows).
- Scope: this repo & its worktrees only. Never touch other projects on machine or GitHub.
- Never commit secrets, tokens, personal data, or local paths w/ username. Keep `factory/argon.local.json` & `.claude/settings.local.json` ignored.
- Never bypass `factory/bin/guard` (shell blocks) or `factory/bin/gate` (branch checks).

## Setup & Validation
- Needs Python 3.10+, Git Bash, authenticated `gh` (no extra deps/env). On Windows run via `python`: `python factory/bin/job queue`.
- Dev server: none (if added, `python -m http.server <port>` in folder).
- Validate: `bash factory/checks.sh` (validates `factory/config.json` + `python -m unittest discover -s tests`).

## Conventions
- Python stdlib only unless spec says otherwise. UTF-8, LF (`encoding="utf-8"`).
- New tools: own root folder + tests under `tests/`.
- Human-facing text in Romanian; code, commits, identifiers in English.

## Software Factory
`/factory run`: open GitHub issues labeled `factory` → `intake → spec → build → gate → review → argon → approve` (1 PR/issue). State: `factory/jobs/` (gitignored; sole writer `factory/bin/job`). Dashboard: `cd factory && python -m http.server` → `http://localhost:8000/dashboard.html`.
