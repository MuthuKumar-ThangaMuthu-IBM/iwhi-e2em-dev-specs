# Coding Conventions â€” e2em Team

> **OKF document.** Curated by the team. Update via PR.
> Bob reads this during every `sdlc-code` and `sdlc-review` run.

## Language & Formatting

- **Backend:** Java 17+. Follow Google Java Style Guide.
- **Frontend:** TypeScript (strict mode). Follow Airbnb style guide.
- Line length: 120 chars max.
- No trailing whitespace. Files end with a newline.

## Naming

- Classes: `PascalCase`
- Methods / variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- REST/GraphQL endpoints: `kebab-case` nouns, plural (`/graphql`)
- Database columns: `snake_case`
- Git branches: `feature/<EPIC-ID>-<short-description>`
- Commit messages: `feat(<epic>): <description>` / `fix(<epic>): <description>`

## Package / Module Structure (Backend)

```
org.apache.skywalking/
  controller/    # REST/GraphQL controllers â€” no business logic
  service/       # Business logic
  repository/    # Data access (Spring Data JPA)
  model/         # JPA entities
  dto/           # Request / response DTOs
  exception/     # Custom exceptions + GlobalExceptionHandler
  config/        # Spring configuration
```

## API Design Rules

- GraphQL endpoint: `/graphql`
- All endpoints require authentication (use existing auth middleware â€” do not reimplement)
- Error response shape: `{ "error": "<code>", "message": "<detail>", "traceId": "<id>" }`
- No breaking changes without a version bump

## Testing

- API tests: REST Assured or equivalent. One test class per controller.
- Test class naming: `<Controller>ApiTest`
- Tests must be independent â€” no shared mutable state between tests

## Logging

- Use SLF4J + Logback
- Log at `INFO` for all inbound requests
- Log at `ERROR` for all unhandled exceptions with stack trace
- Never log PII

## PR Rules

- PRs require at least 1 human reviewer approval
- No force-push to `main`
- All CI checks must pass before merge
- PR description must reference the Jira epic: `Epic: UHM-NNN`

> **TODO:** Update this file with your team's actual conventions before running `sdlc-code`.