---
name: typescript-implementation
description: Implement TypeScript or JavaScript code following the project architecture, testing rules, security requirements, and no-unnecessary-refactor policy.
origin: project
---

# Typescript Implementation

Use this skill when the `typescript-developer` writes or modifies TypeScript or JavaScript code.

## When to Activate

Use this skill when:

- Implementing a feature in TypeScript or JavaScript.
- Fixing a bug in TypeScript or JavaScript.
- Refactoring TypeScript or JavaScript code.
- Adding or changing API, service, repository, integration, or test code.
- Modifying behavior that requires tests or documentation updates.

## Core Workflow

1. Read the plan and affected files.
2. Follow existing project structure and conventions.
3. Keep changes small and focused.
4. Preserve public contracts unless explicitly changing them.
5. Keep business logic out of controllers/handlers.
6. Validate input at boundaries.
7. Use explicit interfaces/adapters for external services where useful.
8. Add or update tests.
9. Run relevant checks when possible.
10. Document behavior, env vars, or setup changes.

## Checklist

- [ ] Existing conventions were followed.
- [ ] No unrelated refactors were introduced.
- [ ] Business logic is placed in the proper layer.
- [ ] Inputs are validated.
- [ ] Errors are safe and consistent.
- [ ] External dependencies are isolated behind clients/adapters when useful.
- [ ] Tests were added or updated.
- [ ] Documentation impact was considered.
- [ ] Security-sensitive behavior was reviewed.

## Anti-Patterns

- Do not mix unrelated refactors with feature work.
- Do not put heavy business logic in controllers/handlers.
- Do not bypass existing architecture.
- Do not hardcode secrets or environment-specific values.
- Do not silently change public contracts.
- Do not skip tests for changed behavior.

## Best Practices

- Prefer explicit, readable code over clever code.
- Reuse existing patterns.
- Keep functions small and testable.
- Make dependencies injectable when useful for tests.
- Handle errors explicitly.
- Keep external integration logic out of core business logic.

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

- `implementation-plan`
- `test-generation`
- `security-review`
- `code-review`
