---
name: spec-to-feature-planning
description: Convert a PRD, specification, or technical design into executable implementation slices, dependencies, agent routing, required skills, validation commands, risks, and acceptance criteria.
origin: project
---

# Spec To Feature Planning

Use this skill to turn product or technical docs into implementable work.

## When to Activate

Use this skill when:

- A PRD or specification needs implementation planning.
- Scope spans backend, frontend, database, tests, docs, or rollout.
- A broad feature must be broken into small verifiable slices.

## Core Workflow

1. Read the source PRD/spec and identify goal, deliverables, constraints, acceptance criteria, and gaps.
2. Choose the starting point: existing spec, new technical design, or direct executable plan.
3. Slice by dependency order: data/contracts, backend/API, state/composables, UI, validation/tests, docs.
4. Route each slice to the smallest useful set of agents and skills.
5. Define validation commands and acceptance checks per slice.
6. Stop and ask only for missing decisions that materially affect implementation.

## Checklist

- [ ] Scope is interpreted without expanding the request.
- [ ] Gaps and assumptions are explicit.
- [ ] Slices are independently verifiable where possible.
- [ ] API/data contracts are planned before dependent UI.
- [ ] Tests and documentation are planned.
- [ ] Required agents and skills are listed.
- [ ] Risks include security, database, performance, LGPD, and rollout where applicable.

## Anti-Patterns

- Do not reopen settled requirements without concrete conflict.
- Do not create one giant implementation phase.
- Do not skip validation planning.
- Do not route every task to every agent.

## Best Practices

- Prefer the smallest mergeable sequence.
- Preserve existing repo architecture and local conventions.
- Use Context7 before framework, ORM, SDK, or validation-tool decisions.
- Treat PRD/spec docs as source material, not executable truth when code has diverged.

## Output Format

Return:

- Interpreted scope.
- Implementation slices.
- Required agents and skills.
- Validation plan.
- Risks and assumptions.

## Related Skills

- `implementation-plan`
- `prd-authoring`
- `specification-authoring`
- `tool-usage-review`
