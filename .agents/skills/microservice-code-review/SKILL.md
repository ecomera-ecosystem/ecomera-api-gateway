---
name: microservice-code-review
description: Review a gateway change for reactive correctness, route and API compatibility, security, observability, and regression risks.
---

# Gateway code review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check WebFlux non-blocking behavior, filter ordering, route predicates, path rewriting, and forwarded headers.
- Check JWT validation and authorization for bypasses, fail-open behavior, or token/credential leakage.
- Check downstream status/error handling and compatibility with existing service contracts.
- Check tracing context and request correlation are preserved through filters.
- Check tests cover changed success and failure paths; state what was not verified.
