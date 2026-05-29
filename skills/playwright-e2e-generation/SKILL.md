---
name: playwright-e2e-generation
description: Generate, update, and validate Playwright E2E tests for browser user flows, rendering behavior, navigation, forms, tables, auth flows, and regression scenarios.
origin: project
---

# Playwright E2e Generation

Use this skill for browser-level E2E tests.

## When to Activate

Use this skill when:

- A browser user flow must be verified.
- A UI regression needs an automated test.
- Forms, navigation, auth, tables, modals, or route tabs need end-to-end coverage.

## Core Workflow

1. Confirm the scenario and acceptance criteria.
2. Inspect existing Playwright test style, fixtures, setup, selectors, and data seeding.
3. Use Playwright MCP only when browser execution is required.
4. Prefer accessible locators and stable user-visible flows.
5. Add the smallest test that proves the behavior.
6. Run the focused test and iterate until it passes.
7. Report command, result, and any environment setup used.

## Checklist

- [ ] Test belongs in the existing `tests/` structure.
- [ ] Scenario covers user-visible behavior.
- [ ] Selectors are accessible and stable.
- [ ] Test data setup is deterministic.
- [ ] The test avoids depending on unrelated ordering or timing.
- [ ] Focused command was run.

## Anti-Patterns

- Do not use Playwright for backend-only API validation.
- Do not generate test code before inspecting existing test conventions.
- Do not use brittle CSS selectors when roles, labels, or text work.
- Do not hide failures with arbitrary long waits.

## Best Practices

- Prefer one user journey per test.
- Use existing login helpers and seeded users.
- Keep assertions tied to business-visible results.
- Pair with `regression-test-review` for bug fixes.

## Output Format

Return scenario, file path, command run, pass/fail result, and remaining untested areas.

## Related Skills

- `playwright-usage`
- `test-generation`
- `regression-test-review`
- `nuxt-ui-implementation`
