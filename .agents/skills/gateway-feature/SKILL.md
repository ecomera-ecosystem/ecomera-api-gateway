---
name: gateway-feature
description: Implement a change to Spring Cloud Gateway routes, reactive filters, request forwarding, or edge authentication in this repository.
---

# Gateway feature workflow

1. Trace the request through the existing WebFlux gateway configuration and `JwtAuthGlobalFilter`; identify whether the change affects route selection, authentication, headers, or downstream errors.
2. Keep the implementation non-blocking and compatible with Spring Cloud Gateway Server WebFlux. Do not add MVC-only APIs to the gateway path.
3. Preserve established route predicates, forwarded paths, and downstream API contracts. Validate authorization at the gateway without logging JWTs or credentials.
4. Add focused reactive tests for valid requests and relevant malformed, unauthenticated, forbidden, and downstream-failure cases.
5. Run the targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report actual results.
