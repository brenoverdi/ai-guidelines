---
name: coverage-review
description: Identify missing coverage, weak assertions, untested branches, and enforce the 80% coverage requirement.
origin: project
---

# Coverage Review

Use this skill when coverage may be incomplete or below the required threshold.

## When to Activate

Use this skill when:

- Tests were added or modified.
- Critical paths changed.
- Coverage is unknown or below 80%.
- A PR requires test evidence.
- Code has many branches or error paths.

## Core Workflow

1. Identify changed files.
2. Inspect existing tests.
3. Map changed behavior to test coverage.
4. Identify missing branches and edge cases.
5. Check meaningfulness of assertions.
6. Run coverage commands when available.
7. Recommend specific tests.

## Checklist

- [ ] New behavior is covered.
- [ ] Bug fixes have regression tests.
- [ ] Error paths are covered.
- [ ] Authorization and validation failures are covered.
- [ ] Important branches are covered.
- [ ] Coverage is at least 80%.
- [ ] Assertions validate behavior, not only execution.

## Anti-Patterns

- Do not count meaningless assertions as quality coverage.
- Do not ignore untested error branches.
- Do not remove tests to improve metrics.
- Do not approve coverage drops without justification.

## Best Practices

- Focus on behavior and risk, not only percentages.
- Prioritize critical paths.
- Recommend exact tests to add.
- Report uncovered files and branches.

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
- `regression-test-review`
- `code-review`
