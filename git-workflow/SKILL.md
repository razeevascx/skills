---
name: git-workflow
description: Draft commit messages, pull request descriptions and changelogs or perform requested Git operations.
---

# Git workflow

Check branch, status, recent conventions and repository templates. Use the staged diff for commits, the merge-base diff for pull requests and the requested release range for changelogs. Flag ambiguous scope and unrelated changes.

Write a concise subject and explain behavior, motivation, verification and migration impact where relevant. Separate user-facing release notes from implementation details. Include only checks actually run.

For requested commits stage only intended changes, inspect the index and verify the resulting commit and status. Preserve unrelated staged work. Drafting leaves Git untouched. Push or publish only when authorized.
