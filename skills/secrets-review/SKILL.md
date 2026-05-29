---
name: secrets-review
description: Detect hardcoded, leaked, logged, committed, or mishandled secrets and verify safe environment configuration.
origin: project
---

# Secrets Review

Use this skill when code touches secrets, configuration, environment variables, provider credentials, tokens, or auth keys.

## When to Activate

Use this skill when:

- Environment variables are added or changed.
- Provider credentials are used.
- API keys, tokens, private keys, passwords, or certificates are involved.
- Logging or error handling could expose sensitive values.
- `.env`, config, Docker, CI, or deployment files change.

## Core Workflow

1. Search changed files for hardcoded secrets.
2. Check environment variable usage.
3. Check startup validation for required secrets.
4. Check logs and errors for leaked values.
5. Check tests, fixtures, docs, and examples.
6. Check `.gitignore` and `.env.example`.
7. Recommend rotation if a secret was exposed.

## Checklist

- [ ] No real secrets are committed.
- [ ] `.env` files with real secrets are ignored.
- [ ] `.env.example` contains safe placeholders only.
- [ ] Required secrets are validated at startup.
- [ ] Secrets are not logged.
- [ ] Secrets are not included in docs/tests/fixtures.
- [ ] CI/deployment configuration avoids exposing secrets.

## Anti-Patterns

- Do not hardcode credentials.
- Do not print environment variables.
- Do not include real secrets in examples.
- Do not return secrets in API responses.
- Do not commit private keys or tokens.

## Best Practices

- Use environment variables or a secret manager.
- Validate required secrets at startup.
- Redact sensitive config in logs.
- Rotate exposed secrets immediately.
- Keep `.env.example` safe and complete.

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
- `external-integration-review`
- `documentation-review`
