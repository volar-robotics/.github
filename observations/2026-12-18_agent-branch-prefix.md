---
date: 2026-12-18
trigger: contradiction
target: NAMING.md
resolved: 2a60c0add14b4d201feba7868692596229cf5250
---

- **Doing:** Starting a branch in a personal repository for a Raspberry Pi home
  hub, named `claude/pi-os-hub` per NAMING.md.
- **Hit:** NAMING.md says "`claude/` is reserved for agents", and
  `scripts/check_naming.py` accepts `claude` as a branch prefix. The user
  corrected that a `claude/` branch credits the agent, which BEHAVIOR.md
  forbids: "Never credit yourself as an author or co-author of a commit, pull
  request, or any other artifact".
- **Did:** Renamed the branch to `feat/pi-os-hub` and proposed removing the
  `claude/` prefix from NAMING.md and the checker.
