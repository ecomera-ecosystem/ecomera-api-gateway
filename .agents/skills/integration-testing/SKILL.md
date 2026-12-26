---
name: integration-testing
description: Test gateway behavior involving WebFlux filters, routing, JWT validation, or Spring application wiring.
---

# Gateway integration testing

1. Use the existing JUnit 5 and Spring Boot test conventions. Inspect current global-filter tests before selecting a test boundary.
2. Exercise the reactive request/response path and assert status, forwarded path, relevant headers, and authentication outcome. Avoid blocking in test code unless the existing test API requires it.
3. Cover valid JWTs and malformed, expired, missing, and unauthorized cases as applicable. Never include real tokens in fixtures or output.
4. Run targeted tests, then `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report environmental limitations separately.
