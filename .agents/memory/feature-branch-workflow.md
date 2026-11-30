---
name: Feature branch workflow
description: The user's standing instruction to keep all project work and inspection off main.
---

Use `feature/restart-project` for this project. Never inspect, fetch, compare, switch to, or make changes on `main`.

**Why:** The user explicitly asked that all work stay on the feature branch, that `main` never be inspected, and to be notified when the website is updated.

**How to apply:** Keep Git reads and writes confined to `feature/restart-project`; do not run commands that inspect or update `main`. After updating the website, tell the user what changed.
