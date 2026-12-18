---
name: pre-ship
description: Verify release readiness or run final checks before merging, shipping or handing off changes.
---

# Pre ship

Inspect staged, unstaged and relevant untracked changes plus the requested branch range. Identify the package manager, workspace filters and CI commands from the repo. Read scripts for side effects before execution.

Run applicable formatting checks, lint, type checks, tests and production build in CI order using local tools. Include dependent packages for shared changes. Smoke test the changed flow. Check the final diff for accidental files, secrets and whitespace problems without printing sensitive values.

Continue independent checks after failures. Distinguish reproduced baseline failures from unknown causes. Report commands, outcomes, skipped coverage and blockers. Only claim readiness for verified scope. Leave publishing, deployment and Git writes to explicit requests.
