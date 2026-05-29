---
name: api-review
description: Review API design, route structure, request/response behavior, status codes, validation, errors, pagination, auth, and documentation impact.
origin: project
---

# Api Review

Use this skill when API endpoints are added or modified.

## When to Activate

Use this skill when:

- Routes/controllers/handlers change.
- Request or response schemas change.
- Status codes or error formats change.
- Validation or authorization is added.
- Pagination, filtering, or sorting changes.
- Public API contracts may be affected.

## Core Workflow

1. Identify the endpoint contract.
2. Check route naming and structure.
3. Check request validation.
4. Check response shape and status codes.
5. Check error format and safe error messages.
6. Check auth/authorization.
7. Check pagination/filtering/sorting safety.
8. Check tests and docs.

## Checklist

- [ ] Route follows project conventions.
- [ ] Request body/query/path/header inputs are validated.
- [ ] Response format is consistent.
- [ ] Status codes are appropriate.
- [ ] Errors are safe and consistent.
- [ ] Auth/authorization is enforced.
- [ ] Pagination exists when data can grow.
- [ ] Public contract changes are documented.
- [ ] Tests cover success and failure cases.

## Anti-Patterns

- Do not expose internal errors.
- Do not skip validation.
- Do not return unnecessary personal data.
- Do not make breaking changes without documentation.
- Do not put business logic in controllers/handlers.

## Best Practices

- Keep controllers/handlers thin.
- Use DTOs/schemas.
- Document API changes.
- Add allowed/denied tests.
- Keep backward compatibility unless explicitly changed.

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

- `input-validation-review`
- `auth-review`
- `security-review`
- `test-generation`
