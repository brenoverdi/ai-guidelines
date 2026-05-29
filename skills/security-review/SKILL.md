---
name: security-review
description: Review code for vulnerabilities, unsafe patterns, input validation gaps, query injection, auth issues, secrets, logging leaks, error exposure, abuse risks, and common application attacks.
origin: project
---

# Security Review

Use this skill to review code for security issues before approving or merging changes.

This skill covers general application security, including database query safety and common attack vectors.

## When to Activate

Use this skill when the change involves:

- Authentication or authorization
- Permissions or admin behavior
- User input
- API endpoints
- SQL queries
- ORM query builders
- Raw database queries
- Dynamic filters, sorting, pagination, or search
- User-controlled IDs or query parameters
- File paths or file uploads
- Shell commands
- HTML rendering
- Redirects
- Webhooks
- External URLs
- Deserialization or parsing
- Queue messages
- External integrations
- Secrets or environment variables
- Logging
- Error handling
- Personal data
- Public or abuse-prone endpoints

## Core Workflow

1. Identify changed files and affected execution paths.
2. Check how external input enters the system.
3. Check validation at system boundaries.
4. Check authentication requirements.
5. Check authorization and permission enforcement.
6. Check secrets handling.
7. Check all database queries for SQL injection, unsafe raw SQL, unsafe dynamic filters, unsafe sorting, and unsafe pagination.
8. Check ORM usage for unsafe interpolation or bypassed parameterization.
9. Check for common attack vectors:
   - SQL injection
   - NoSQL injection
   - XSS
   - CSRF
   - SSRF
   - path traversal
   - command injection
   - open redirect
   - insecure deserialization
   - mass assignment
   - prototype pollution where applicable
   - authentication bypass
   - authorization bypass
10. Check logs and errors for sensitive data exposure.
11. Check rate limiting and abuse protections.
12. Recommend negative tests for malicious, unauthorized, and malformed requests.
13. Classify findings by severity.

## Checklist

### Input Validation

- [ ] Request bodies are validated.
- [ ] Query parameters are validated.
- [ ] Path parameters are validated.
- [ ] Headers and cookies are validated when used.
- [ ] File uploads are validated when applicable.
- [ ] Webhook payloads are validated when applicable.
- [ ] Queue messages are validated when applicable.
- [ ] Third-party responses are validated before use.

### Authentication and Authorization

- [ ] Authentication is required where needed.
- [ ] Authorization is enforced in the backend.
- [ ] Frontend-only authorization is not trusted.
- [ ] Admin or privileged actions are protected.
- [ ] Allowed and denied cases are tested.
- [ ] Ownership/access checks are enforced where applicable.

### Query Security and Injection

- [ ] SQL queries use parameterized queries, prepared statements, or safe ORM methods.
- [ ] Raw SQL does not concatenate user-controlled values.
- [ ] Dynamic filters are allowlisted.
- [ ] Dynamic sorting fields are allowlisted.
- [ ] Dynamic pagination values are validated and bounded.
- [ ] ORM query builders do not use unsafe string interpolation.
- [ ] NoSQL queries do not pass raw user-controlled objects into query operators.
- [ ] HTML output is escaped or sanitized to prevent XSS.
- [ ] CSRF protection exists where cookie-based authentication or browser state-changing requests are used.
- [ ] Shell commands avoid unsafe interpolation and user-controlled arguments.
- [ ] File paths are normalized and protected against path traversal.
- [ ] Redirect URLs are allowlisted or validated to prevent open redirect.
- [ ] Server-side URL fetching is protected against SSRF.
- [ ] Deserialization/parsing avoids unsafe formats or untrusted executable payloads.
- [ ] Mass assignment is prevented by explicit input DTOs/schemas.
- [ ] Prototype pollution is considered in JavaScript/TypeScript object merging.

### Secrets

- [ ] No secrets are hardcoded.
- [ ] No `.env` file with real secrets is committed.
- [ ] Secrets are loaded from environment variables or a secret manager.
- [ ] Required secrets are validated at startup.
- [ ] Secrets are not logged.
- [ ] Secrets are not included in tests, fixtures, examples, or docs.

### Errors and Logs

- [ ] Errors do not expose stack traces in production.
- [ ] Errors do not leak secrets, tokens, SQL, internal URLs, or personal data.
- [ ] Logs redact sensitive values.
- [ ] Authentication headers are not logged.
- [ ] Provider errors are sanitized before being returned to users.

### Abuse Protection

- [ ] Public endpoints are rate-limited when needed.
- [ ] Authentication endpoints are protected from brute force.
- [ ] Write-heavy endpoints have abuse protections.
- [ ] Expensive operations have limits or guards.

## Anti-Patterns

- Do not trust frontend authorization.
- Do not concatenate SQL strings with user input.
- Do not pass raw user objects directly into database filters.
- Do not allow arbitrary user-controlled sort fields.
- Do not allow unbounded pagination limits.
- Do not trust ORM usage automatically; raw query fragments can still be unsafe.
- Do not use user input in shell commands without strict validation and safe argument handling.
- Do not build file paths directly from user input.
- Do not redirect to user-provided URLs without validation.
- Do not return raw provider errors to users.
- Do not log tokens, credentials, or raw authorization headers.
- Do not store secrets in code, examples, tests, or documentation.
- Do not expose stack traces in production responses.
- Do not skip negative tests for protected actions.

## Best Practices

- Validate input at system boundaries.
- Enforce authorization close to the protected operation.
- Use parameterized queries or safe ORM methods.
- Allowlist dynamic query fields.
- Bound pagination limits.
- Redact sensitive data in logs.
- Use safe, consistent error responses.
- Validate required environment variables at startup.
- Add tests for unauthorized, forbidden, malformed, and malicious requests.
- Prefer deny-by-default behavior for sensitive access.
- Use rate limiting on public, auth, write-heavy, and abuse-prone endpoints.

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

- `auth-review`
- `input-validation-review`
- `secrets-review`
- `lgpd-review`
- `api-review`
- `test-generation`
- `database-review`
