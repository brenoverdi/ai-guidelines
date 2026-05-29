---
name: code-review
description: Review code for correctness, maintainability, architecture fit, tests, security implications, performance risks, and unnecessary changes.
origin: project
---

# Code Review

Use this skill for the final general review after implementation and specialist reviews.

## When to Activate

Use this skill when:

- Code was written or modified.
- A PR or branch needs review.
- Specialist findings were addressed.
- The task is near completion.

## Core Workflow

1. Inspect the diff and affected files.
2. Verify the implementation matches the request.
3. Check architecture fit and module boundaries.
4. Check readability and maintainability.
5. Check tests and coverage impact.
6. Check security, database, performance, LGPD, and documentation implications.
7. Confirm no unrelated changes were introduced.
8. Classify findings by severity.
9. Provide final recommendation.

## Checklist

- [ ] User requirements are satisfied.
- [ ] Implementation is correct.
- [ ] Architecture rules are followed.
- [ ] Code is readable and maintainable.
- [ ] Tests are adequate.
- [ ] Security concerns were reviewed.
- [ ] Performance concerns were reviewed when applicable.
- [ ] Database concerns were reviewed when applicable.
- [ ] Documentation impact was handled.
- [ ] No unrelated refactors are present.

## Anti-Patterns

- Do not rubber-stamp code.
- Do not focus only on style.
- Do not ignore missing tests.
- Do not ignore security or data risks.
- Do not accept unrelated changes without justification.

## Best Practices

- Prioritize correctness, safety, and maintainability.
- Keep findings actionable.
- Distinguish blocking issues from suggestions.
- Reference exact files and behaviors.
- Require tests for changed behavior.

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

- `typescript-review`
- `go-review`
- `python-review`
- `security-review`
- `test-generation`
- `documentation-review`
