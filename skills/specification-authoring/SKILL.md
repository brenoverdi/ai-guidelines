---
name: specification-authoring
description: Create legacy or cross-cutting technical specifications for architecture, process, infrastructure, tool, data, or design topics that are not owned by a single active feature directory.
origin: project
---

# Specification Authoring

Use this skill to write technical specifications that should live outside a single active feature slice.

## When to Activate

Use this skill when:

- A cross-cutting architecture, process, infrastructure, tool, data, or design spec is needed.
- A legacy technical document should live under `docs/spec/`.
- A PRD exists but the next artifact is a technical contract, not implementation code.

## Core Workflow

1. Determine whether the document belongs in `docs/spec/` or an active feature spec directory.
2. Reference upstream PRDs when they exist.
3. Define purpose, scope, terms, requirements, constraints, interfaces, acceptance criteria, validation, and dependencies.
4. Keep implementation tasks out of the spec unless they are acceptance or validation criteria.
5. Save with the next `docs/spec/NNN - spec - <slug>.md` number when writing a file.

## Checklist

- [ ] The spec is self-contained.
- [ ] Requirements are explicit and testable.
- [ ] Interfaces and data contracts are clear.
- [ ] Acceptance criteria are verifiable.
- [ ] Test automation strategy is included.
- [ ] Dependencies and compliance constraints are captured.
- [ ] Related docs are linked.

## Anti-Patterns

- Do not use a legacy spec when a feature-owned Spec Kit artifact is the right target.
- Do not mix product strategy, technical contracts, and implementation tasks without boundaries.
- Do not invent exact package versions unless they are real constraints.

## Best Practices

- Write generated specification content in Brazilian Portuguese when producing project docs.
- Keep section headings stable for machine parsing.
- Use examples only when they reduce ambiguity.
- Use canonical API response formats from the project when documenting endpoints.

## Output Format

Return the file path, upstream docs referenced, key requirements, validation criteria, and open assumptions.

## Related Skills

- `prd-authoring`
- `api-contract-review`
- `documentation-review`
- `spec-to-feature-planning`
