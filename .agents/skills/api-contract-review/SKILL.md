---
name: api-contract-review
description: Review gateway route and forwarding changes that can alter client-visible HTTP paths, headers, status codes, or downstream API behavior.
---

# Gateway API contract review

1. Inspect the route configuration, `JwtAuthGlobalFilter`, and affected downstream contract.
2. Verify HTTP method/path matching, forwarded path and headers, authentication requirements, status codes, and error behavior.
3. Assess compatibility for existing clients and downstream services; call out any breaking change and affected route explicitly.
4. Add or update reactive tests for route matching and relevant authorization/error responses. Do not expose JWTs or internal exception details.
