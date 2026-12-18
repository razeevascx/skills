---
name: dependency-audit
description: Review package versions, advisories, outdated dependencies and upgrade compatibility.
---

# Dependency audit

Identify manifests, resolved versions, runtime constraints and the authoritative lockfile. Use existing audit and outdated tooling where permitted. Protect private dependency metadata. Record freshness and registry failures.

Trace affected transitive packages to their direct parent. Separate runtime exposure from development use. Verify advisory ranges, patched versions, peer requirements and migration notes against primary sources when available.

Prioritize reachable issues and propose the smallest compatible upgrades. For requested changes update related packages together, review lockfile changes and run affected builds and tests. Avoid forced bulk upgrades. Mark unverified versions explicitly.
