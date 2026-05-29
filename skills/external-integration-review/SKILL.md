---
name: external-integration-review
description: Review external clients, adapters, provider errors, retries, timeouts, idempotency, mocks, configuration, and safe failure behavior.
origin: project
---

# External Integration Review

Use this skill when integrating with external services.

## When to Activate

Use this skill when changes involve:

- Payment providers
- Auth providers
- Email services
- Storage providers
- Message queues
- Webhooks
- External APIs
- Provider clients/adapters
- External configuration or credentials

## Core Workflow

1. Identify the external service boundary.
2. Check client/adapter structure.
3. Check timeout behavior.
4. Check retry behavior and idempotency.
5. Check provider error handling.
6. Check response validation.
7. Check secret/config handling.
8. Check mocks/fakes for tests.
9. Check documentation of env vars and setup.

## Checklist

- [ ] External logic is isolated in client/adapter.
- [ ] Timeouts are configured.
- [ ] Retries are safe.
- [ ] Idempotency is handled where needed.
- [ ] Provider responses are validated.
- [ ] Provider errors are sanitized.
- [ ] Secrets/config are safe.
- [ ] Tests use mocks/fakes.
- [ ] Docs include setup/env vars.

## Anti-Patterns

- Do not call external services directly from controllers.
- Do not retry non-idempotent operations blindly.
- Do not expose raw provider errors to users.
- Do not make real provider calls in tests.
- Do not hardcode credentials or provider URLs.

## Best Practices

- Use explicit clients/adapters.
- Add timeouts.
- Mock external services in tests.
- Validate responses.
- Document configuration.
- Treat provider failures as expected cases.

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

- `mock-generation`
- `secrets-review`
- `test-generation`
- `documentation-review`
- `security-review`
