---
name: typescript-review
description: Review TypeScript or JavaScript code for correctness, maintainability, idiomatic structure, error handling, tests, and architecture fit.
origin: project
---

# Typescript Review

Use this skill when the `typescript-reviewer` reviews TypeScript or JavaScript code.

## When to Activate

Use this skill when:

- TypeScript or JavaScript code was written or modified.
- A language-specific bug or refactor is requested.
- The final review needs language-specific validation.
- Tests, errors, interfaces, typing, modules, or dependencies changed.

## Core Workflow

1. Inspect changed TypeScript or JavaScript files.
2. Compare the code against existing project conventions.
3. Check correctness and edge cases.
4. Check maintainability and readability.
5. Check error handling.
6. Check tests and testability.
7. Check whether architecture rules were followed.
8. Identify unnecessary refactors.
9. Classify findings by severity.

## Checklist

- [ ] Code is correct for the expected behavior.
- [ ] Code is idiomatic for TypeScript or JavaScript.
- [ ] Error handling is explicit and safe.
- [ ] Tests cover important paths.
- [ ] Public contracts are preserved unless intentionally changed.
- [ ] Architecture boundaries are respected.
- [ ] No unnecessary refactors were introduced.
- [ ] Dependencies are appropriate.
- [ ] Security-sensitive logic is delegated to `security-review` when needed.

## Anti-Patterns

- Do not approve code only because tests pass.
- Do not ignore edge cases.
- Do not accept unclear errors or swallowed failures.
- Do not accept business logic in the wrong layer.
- Do not approve unrelated rewrites.

## Best Practices

- Prefer small, targeted findings.
- Separate blocking issues from suggestions.
- Recommend tests for uncovered behavior.
- Mention files inspected.
- Escalate security, database, or performance concerns to the relevant skill.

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

- `code-review`
- `test-generation`
- `security-review`
- `performance-review`
