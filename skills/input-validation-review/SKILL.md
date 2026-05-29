---
name: input-validation-review
description: Review validation of external inputs, boundary data, DTOs, schemas, file uploads, webhooks, queues, and third-party responses.
origin: project
---

# Input Validation Review

Use this skill when external input enters the system.

## When to Activate

Use this skill when changes involve:

- Request bodies, query params, path params, headers, or cookies
- File uploads
- Webhook payloads
- Queue messages
- CSV imports
- Environment variables
- Third-party API responses
- Dynamic filters, sort fields, search, or pagination

## Core Workflow

1. Identify all external inputs.
2. Check validation at system boundaries.
3. Verify types, required fields, formats, min/max, enums, and allowed values.
4. Check normalization and sanitization needs.
5. Check dangerous fields such as URLs, file paths, SQL fragments, and IDs.
6. Recommend validation tests.

## Checklist

- [ ] All external inputs are identified.
- [ ] Required fields are validated.
- [ ] Types and formats are validated.
- [ ] Values are bounded where needed.
- [ ] Enums/allowlists are used for dynamic behavior.
- [ ] File uploads validate size, type, and content where applicable.
- [ ] Third-party responses are validated before use.
- [ ] Invalid input tests exist.

## Anti-Patterns

- Do not trust client-side validation.
- Do not pass raw input deeper into the system.
- Do not allow arbitrary sort/filter fields.
- Do not accept unbounded limits or offsets.
- Do not trust third-party responses blindly.

## Best Practices

- Validate at boundaries.
- Use explicit schemas/DTOs.
- Fail safely and consistently.
- Normalize data once and pass typed/validated values inward.
- Test malformed, missing, and boundary values.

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
- `api-review`
- `test-generation`
