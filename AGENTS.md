# Ecomera API Gateway

## Project context

This Java 17 / Spring Boot 3.5.11 application is the edge API gateway. It uses Spring Cloud Gateway Server WebFlux, Eureka and Config client dependencies, JWT validation, Actuator, and Micrometer/Brave Zipkin tracing. The Java code is under `src/main/java/com/ecomera/gateway` (`security` and reactive `filter`); configuration is in `src/main/resources/application.yml`; tests are under `src/test/java`. There is no application database or MVC controller layer in this repository.

The code imports Config Server configuration and includes a Eureka client. These integrations and tracing dependencies are present in code; their external services are not guaranteed to be running.

## Engineering conventions

- Keep gateway behavior reactive. Do not introduce blocking calls into WebFlux filters or handlers.
- Preserve existing route and security behavior. Inspect the effective route configuration and `JwtAuthGlobalFilter` before changing request forwarding, headers, authentication, or error handling.
- Keep JWT parsing and validation in the existing security boundary. Never log tokens or credentials, and fail closed for invalid authentication.
- Prefer constructor injection, focused components, and the existing Spring configuration style. Avoid adding controllers or persistence layers without a concrete requirement.
- Treat Config Server, Eureka, Vault, and Zipkin as external integrations. Distinguish configured clients from available runtime infrastructure.

## Testing and workflow

- Tests use JUnit 5 and Spring Boot test support; existing tests cover application startup, JWT utility behavior, and the global auth filter. Add focused reactive tests for changed filter and routing behavior, including denied and malformed requests.
- Inspect the route/security flow and tests before editing. Keep changes focused and preserve downstream API contracts.
- Run `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual results and review the full diff.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Gateway routing and authentication meet the stated acceptance criteria without breaking existing routes or downstream contracts.
- Relevant tests cover normal and failure paths; required verification is run and reported.
- The diff contains no credentials, unrelated changes, or unreviewed security behavior.
