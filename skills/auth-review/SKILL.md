---
name: auth-review
description: Review authentication and authorization flows, protected routes, permissions, session/token handling, and allowed/denied access behavior.
origin: project
---

# Auth Review

Use this skill when authentication or authorization behavior is added, changed, or reviewed.

## When to Activate

Use this skill when:

- Login, signup, sessions, JWTs, OAuth/OIDC, API keys, or service accounts are involved.
- Route guards or middleware change.
- Permissions, roles, or admin access changes.
- Protected endpoints are added.
- Authorization tests are missing.

## Core Workflow

1. Identify protected resources and operations.
2. Check authentication requirements.
3. Check authorization checks at backend boundaries.
4. Validate token/session handling.
5. Confirm frontend checks are not the only enforcement.
6. Check allowed and denied cases.
7. Recommend negative tests.

## Checklist

- [ ] Authentication is required where needed.
- [ ] Authorization is enforced server-side.
- [ ] Tokens/sessions are validated properly.
- [ ] Expiration and invalid token cases are handled.
- [ ] Admin/privileged operations are protected.
- [ ] Allowed and denied cases are tested.
- [ ] Error responses avoid leaking sensitive information.

## Anti-Patterns

- Do not rely only on frontend checks.
- Do not accept unsigned/unvalidated tokens.
- Do not allow privilege escalation through user-controlled fields.
- Do not expose different errors that leak account existence when unsafe.

## Best Practices

- Enforce authorization near protected operations.
- Use deny-by-default.
- Test unauthenticated and unauthorized paths.
- Keep auth concerns centralized where possible.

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

- `security-review`
- `input-validation-review`
- `test-generation`
- `api-review`
