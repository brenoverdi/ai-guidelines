---
name: playwright-usage
description: Use Playwright only for browser behavior, rendering issues, user flows, and E2E browser execution; avoid it for backend/API/static analysis.
origin: project
---

# Playwright Usage

Use this skill to decide whether Playwright is appropriate.

## When to Activate

Use this skill when a task involves:

- Browser UI behavior
- User flows
- Rendering issues
- Browser-specific bugs
- E2E flows that require a real browser

Do not use Playwright for backend logic, API testing, database validation, static code analysis, or unit testing.

## Core Workflow

1. Determine whether browser execution is required.
2. Identify the user flow or UI behavior.
3. Use existing E2E patterns when available.
4. Keep tests stable and deterministic.
5. Avoid testing backend behavior through browser flows when integration tests are better.
6. Report what browser behavior was verified.

## Checklist

- [ ] Browser execution is actually required.
- [ ] Test focuses on user-visible behavior.
- [ ] Selectors are stable.
- [ ] Test avoids unnecessary sleeps.
- [ ] Backend/API behavior is not over-tested through UI.
- [ ] Test is deterministic.

## Anti-Patterns

- Do not use Playwright for backend-only logic.
- Do not use Playwright for static code analysis.
- Do not use brittle selectors.
- Do not rely on arbitrary sleeps.
- Do not create slow E2E tests for logic better covered by unit/integration tests.

## Best Practices

- Use role/text/test-id selectors where appropriate.
- Prefer deterministic waits.
- Cover critical flows, not every detail.
- Keep E2E tests few and valuable.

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
- `tool-usage-review`
