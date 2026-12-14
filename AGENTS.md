---
name: newkub-agents
description: Working agreements for the newkub profile/README repo
---

## Goal

Keep the newkub GitHub profile README repo consistent — it renders the github.com/newkub profile page.

## Architecture

- `README.md` — the profile README GitHub renders; content is mostly generated/maintained tables (latest commits across repos)
- No build, no code — markdown only

## Commands

- Edit `README.md` directly; generated sections (commit lists) are refreshed by whatever generator owns them — check README markers (`<!-- START COMMIT LIST -->`) before hand-editing

## Rules

- Preserve generator markers — content between `<!-- START/END ... -->` is machine-owned
- No secrets, no private repo details beyond what is already public

## Verification

- Markdown renders correctly on github.com/newkub; generated sections still refresh
