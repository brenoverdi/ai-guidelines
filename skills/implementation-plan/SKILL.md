---
name: implementation-plan
description: Create a clear implementation plan before complex features, refactors, bug fixes, integrations, migrations, or unclear tasks.
origin: project
---

# Implementation Plan

Use this skill to turn a request into a clear, safe, testable execution plan before modifying code.

## When to Activate

Use this skill when:

- The task is complex or multi-step.
- The implementation path is unclear.
- The task may affect architecture, database, API contracts, security, performance, personal data, docs, or external integrations.
- Multiple agents or skills may be required.
- External documentation may be needed through Context7.

Do not use this skill for trivial one-line changes unless the change is security-sensitive or production-critical.

## Core Workflow

1. Understand the request and expected behavior.
2. Inspect the relevant project structure.
3. Identify affected files, modules, services, routes, tests, and docs.
4. Identify dependencies, external APIs, and documentation needs.
5. Select required agents and skills.
6. Identify security, database, performance, LGPD, integration, and documentation risks.
7. Split the work into small implementation phases.
8. Define required tests and validation commands.
9. State assumptions and unknowns explicitly.

## Checklist

- [ ] Goal is clearly stated.
- [ ] Expected behavior is described.
- [ ] Affected areas are identified.
- [ ] Required agents are listed.
- [ ] Required skills are listed.
- [ ] External documentation needs are identified.
- [ ] Risks are considered.
- [ ] Required tests are listed.
- [ ] Validation commands are listed.
- [ ] Documentation impact is considered.
- [ ] Implementation phases are small and ordered.

## Anti-Patterns

- Do not start coding before understanding affected boundaries.
- Do not create vague plans like "implement and test."
- Do not ignore security, tests, docs, or migration risks.
- Do not introduce unrelated refactors.
- Do not assume external APIs when Context7 can verify them.

## Best Practices

- Keep the plan concise but actionable.
- Prefer the smallest safe implementation path.
- Mention assumptions explicitly.
- Recommend specialist agents when useful.
- Include tests before final review.
- Include rollback or migration concerns when applicable.

## Output Format

```md
## Goal

## Expected Behavior

## Affected Areas

## Required Agents

## Required Skills

## Risks

### Security

### Database

### Performance

### LGPD

### Documentation

## Implementation Phases

1. Phase one
2. Phase two
3. Phase three

## Required Tests

## Validation Commands

```text
commands here
```

## Assumptions
```

---

## Related Skills

- `tool-usage-review`
- `context7-usage`
- `api-review`
- `database-review`
- `security-review`
- `test-generation`
- `documentation-review`
