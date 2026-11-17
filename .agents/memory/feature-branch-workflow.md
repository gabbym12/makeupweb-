---
name: Feature branch workflow
description: The user's standing instruction to keep all project work and inspection off main.
---

Use `feature/restart-project` for this project. Never inspect, fetch, compare, switch to, or make changes on `main`.

**Why:** The user explicitly asked that all work stay on the feature branch and that `main` never be inspected.

**How to apply:** Keep Git reads and writes confined to `feature/restart-project`; do not run commands that inspect or update `main`.
