---
name: dead-code-cleanup
description: Find or remove unused files, exports and dependencies in a codebase.
---

# Dead code cleanup

Map workspace boundaries, package exports, scripts, build configuration and framework entry points. Use installed static analysis tools to produce candidates.

Trace each candidate through imports, aliases, dynamic paths, glob loading, side effects, route conventions, tests and external consumers. Keep uncertain public APIs and explain what evidence is missing.

For cleanup requests remove confirmed items in small groups. Use the workspace package manager for dependency changes and inspect lockfile churn. Re-run type checks, affected tests and builds. Report removals separately from unresolved candidates.
