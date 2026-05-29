---
name: prd-authoring
description: Create product-level PRDs with problem statement, measurable outcomes, scope boundaries, delivery slices, stable IDs, traceability, status, risks, and roadmap; output PRDs in Brazilian Portuguese when generating product documents.
origin: project
---

# Prd Authoring

Use this skill to create or refine Product Requirements Documents.

## When to Activate

Use this skill when:

- Starting a new product or feature discovery cycle.
- Turning a vague request into product scope.
- Defining measurable outcomes, non-goals, delivery slices, or traceability.
- Creating a PRD under `docs/`.

## Core Workflow

1. Ask for missing product intent when it cannot be discovered.
2. Define the problem, target users, outcomes, constraints, and non-goals.
3. Assign stable IDs for stories, requirements, non-goals, and planned slices.
4. Map each requirement to a planned or existing feature/spec slice.
5. Record current status for each item.
6. Keep implementation contracts and task lists out of the PRD.
7. Save with the next `docs/NNN - prd - <slug>.md` number when writing a file.

## Checklist

- [ ] PRD is product-level, not an implementation plan.
- [ ] Success criteria are measurable.
- [ ] Scope and non-goals are explicit.
- [ ] Requirements have stable IDs.
- [ ] Delivery slices are named and status-tracked.
- [ ] Traceability matrix links requirements to feature slices.
- [ ] AI/evaluation requirements are included only when applicable.

## Anti-Patterns

- Do not invent business constraints.
- Do not duplicate detailed API contracts or database schemas.
- Do not skip discovery when the product goal is unclear.
- Do not write generic success criteria like "fast" or "easy" without measures.

## Best Practices

- Generate PRD file content in Brazilian Portuguese.
- Keep structural identifiers stable.
- Prefer compact tables for traceability.
- State assumptions explicitly.

## Output Format

When creating a PRD, include:

1. Executive Summary
2. Product Scope & User Value
3. Delivery Slicing & Traceability
4. AI System Requirements, if applicable
5. Risks & Roadmap

## Related Skills

- `specification-authoring`
- `spec-to-feature-planning`
- `documentation-review`
