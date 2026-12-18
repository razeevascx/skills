---
name: api-testing
description: Write or run API contract and integration tests for endpoints, validation, permissions and error handling.
---

# Api testing

Read the route, schema, callers and existing test setup. Use local or isolated test services with disposable fixtures. Keep credentials out of logs. Avoid live writes.

Derive expected responses from the contract. Cover success, invalid input, missing resources and applicable permission boundaries using test identities. Include pagination, duplicate submissions or retry behavior where defined.

Assert status, response shape, relevant headers and persisted effects. Verify rejected writes leave state unchanged. Clean up only test-owned fixtures even on failure. Repeat tests to check isolation and report contract mismatches with sanitized examples.
