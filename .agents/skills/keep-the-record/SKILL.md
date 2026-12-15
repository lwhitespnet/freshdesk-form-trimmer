---
name: keep-the-record
description: Keeping a solo repo's docs current when code changes. Use when changing code, configuration or deployment in one of Landon's repos.
---

Landon doesn't read the code, so a fresh session holding only the repo has to be able to build, deploy, change and troubleshoot it.
In the same change as the code, update what moved:

- `docs/state.md`: what is live and where (URLs, IDs, accounts, versions, never secrets), what is in progress or blocked, and what is next.
- `docs/decisions.md`: dated, newest last, with the reasons and what was rejected.
- `docs/manual-steps.md`: anything done by hand in a dashboard, with exact names and values.
- `docs/troubleshooting.md`: each failure's symptom, cause and fix.
- Setup from zero: pinned dependencies, and the build, test and deploy commands with how to tell each worked.

A doc that describes an older state misleads the next session, so fix stale lines you notice.
