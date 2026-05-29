---
name: regression-test-review
description: Ensure bug fixes include regression tests that prevent the same issue from returning.
origin: project
---

# Regression Test Review

Use this skill for bug fixes and incident follow-ups.

## When to Activate

Use this skill when:

- A bug is fixed.
- A production issue is corrected.
- A previously failing scenario must be protected.
- A test should fail before the fix and pass after it.

## Core Workflow

1. Identify the original bug scenario.
2. Define the minimal reproduction.
3. Check whether an existing test covers it.
4. Add or recommend a regression test.
5. Ensure the test validates behavior, not implementation.
6. Include edge cases related to the bug.

## Checklist

- [ ] Bug scenario is clearly captured.
- [ ] Regression test would fail before the fix.
- [ ] Regression test passes after the fix.
- [ ] Test name describes the scenario.
- [ ] Edge cases are considered.
- [ ] Test does not depend on external services.

## Anti-Patterns

- Do not fix bugs without tests.
- Do not add a vague test that does not reproduce the bug.
- Do not test private internals only.
- Do not skip edge cases related to the bug.

## Best Practices

- Keep regression tests focused.
- Include the broken input/state.
- Assert the expected corrected behavior.
- Link the test to the failure mode in the name or description.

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
- `coverage-review`
