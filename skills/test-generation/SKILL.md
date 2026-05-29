---
name: test-generation
description: Create or update unit, integration, E2E, and regression tests for new behavior, bug fixes, and critical paths.
origin: project
---

# Test Generation

Use this skill to create or update tests for code changes.

## When to Activate

Use this skill when:

- A new feature is implemented.
- A bug is fixed.
- Existing behavior changes.
- API endpoints are added or modified.
- Database behavior changes.
- External integrations are added or modified.
- Authorization or security-sensitive logic changes.
- Coverage may fall below 80%.
- A refactor needs verification.

Do not use this skill to create superficial tests that only increase coverage without validating behavior.

## Core Workflow

1. Identify the behavior being added, changed, or fixed.
2. Choose the correct test level: unit, integration, E2E, or regression.
3. Inspect existing test patterns.
4. Reuse factories, fixtures, mocks, and helpers.
5. Add happy path tests.
6. Add edge case tests.
7. Add negative tests for validation, authorization, and error cases.
8. Mock external services.
9. Avoid real network calls.
10. Run relevant tests.
11. Check coverage when applicable.
12. Report test evidence.

## Checklist

- [ ] Unit tests cover pure logic, use cases, validators, mappers, and helpers.
- [ ] Integration tests cover APIs, repositories, DB behavior, queues, and adapters when applicable.
- [ ] E2E tests cover critical user flows when applicable.
- [ ] Regression tests protect bug fixes.
- [ ] Negative tests cover invalid, unauthorized, and forbidden cases.
- [ ] External services are mocked or faked.
- [ ] Coverage remains at or above 80%.
- [ ] Tests are deterministic and isolated.

## Anti-Patterns

- Do not test only implementation details.
- Do not weaken assertions to make tests pass.
- Do not call real external services in automated tests.
- Do not use sleeps when deterministic alternatives exist.
- Do not test only the happy path.
- Do not ignore authorization and validation failures.

## Best Practices

- Follow existing test style.
- Use arrange-act-assert.
- Test observable behavior.
- Prefer unit tests for pure logic.
- Prefer integration tests for API/repository behavior.
- Use Playwright only for real browser behavior.
- Report commands run and results.

## Output Format

```md
## Summary

## Test Plan

- Unit tests:
- Integration tests:
- E2E tests:
- Regression tests:

## Files Changed

## Coverage

## Commands Run

```text
commands here
```

## Missing Tests

## Risks
```

---

## Related Skills

- `coverage-review`
- `regression-test-review`
- `api-review`
- `security-review`
- `mock-generation`
- `playwright-usage`
