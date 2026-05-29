---
name: mock-generation
description: Create mocks, fakes, fixtures, and test doubles for external services, repositories, queues, and provider clients.
origin: project
---

# Mock Generation

Use this skill when tests need controlled replacements for dependencies.

## When to Activate

Use this skill when:

- External services are involved.
- Provider clients need tests.
- Queue workers need tests.
- Repositories or services need isolation.
- Real network/database calls should be avoided.
- Integration behavior needs controlled responses.

## Core Workflow

1. Identify dependency boundaries.
2. Choose mock, fake, fixture, stub, or spy.
3. Follow existing test patterns.
4. Model success, failure, timeout, and malformed responses.
5. Avoid over-mocking internal behavior.
6. Keep mocks reusable and readable.
7. Add tests using the generated doubles.

## Checklist

- [ ] External calls are mocked/faked.
- [ ] Success case is represented.
- [ ] Provider failure is represented.
- [ ] Timeout/error case is represented when useful.
- [ ] Malformed response is represented when useful.
- [ ] Mock matches the client interface.
- [ ] Tests remain deterministic.

## Anti-Patterns

- Do not mock the unit under test.
- Do not make real network calls in automated tests.
- Do not create mocks that do not match real interfaces.
- Do not over-specify internal calls when behavior assertions are better.

## Best Practices

- Mock at boundaries.
- Keep test doubles simple.
- Reuse factories/fixtures.
- Test observable behavior.
- Include failure modes for integrations.

## Output Format

Return results using this format:

```md
## Summary

What was checked and the overall result.

## Checklist Result

- [x] Item checked
- [ ] Item missing

## Findings

### CRITICAL

Blocking issues.

### HIGH

Important issues to fix before merge.

### MEDIUM

Non-blocking but important improvements.

### LOW

Minor recommendations.

## Required Changes

Concrete changes required.

## Suggested Tests

Tests to add or update.

## Final Recommendation

Choose one:

- APPROVE
- APPROVE WITH CHANGES
- BLOCKED
```

---

## Related Skills

- `test-generation`
- `external-integration-review`
