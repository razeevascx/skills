---
name: feature-workflow
description: Implement and verify a feature end to end when the user requests a complete development workflow.
---

# Feature workflow

Translate the request into observable acceptance checks. Inspect local guidance, current changes and nearby patterns. Trace affected callers and capture any needed baseline before editing.

Implement the smallest complete change with regression coverage. Use relevant sibling instructions by reading ../<name>/SKILL.md relative to this file when available.

- For UI work use visual-regression before and after edits, design-consistency for styling and accessibility-audit for interaction changes.
- For endpoints use api-testing. For package changes use dependency-audit.
- For trust boundaries review validation, permissions and data exposure. For hot paths compare representative measurements under matching conditions.

Use pre-ship for final checks. Reuse checks already run against the final revision. If a guide is unavailable perform equivalent checks directly. Report user-visible changes, verification and residual risks. Keep commits, publication and deployments within the requested scope.
