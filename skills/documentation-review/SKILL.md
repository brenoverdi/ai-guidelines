---
name: documentation-review
description: Review README, setup docs, API docs, environment docs, codemaps, operational notes, and behavior-change documentation.
origin: project
---

# Documentation Review

Use this skill when code changes require documentation updates.

## When to Activate

Use this skill when changes involve:

- Setup or installation
- Environment variables
- API behavior
- Commands/scripts
- Architecture
- External integrations
- Deployment
- Migrations
- Operational workflows
- Public behavior changes

## Core Workflow

1. Identify behavior or setup changes.
2. Check README and relevant docs.
3. Check env var examples.
4. Check API docs/OpenAPI/Postman if applicable.
5. Check architecture notes/codemaps if structure changed.
6. Check deployment/migration notes.
7. Recommend doc updates.

## Checklist

- [ ] README is updated when needed.
- [ ] API docs are updated when needed.
- [ ] Env vars are documented.
- [ ] Setup steps are current.
- [ ] Commands are current.
- [ ] Architecture notes are updated when needed.
- [ ] Migration/deployment notes are included when needed.
- [ ] Docs do not expose secrets.

## Anti-Patterns

- Do not let docs drift from behavior.
- Do not document real secrets.
- Do not leave obsolete setup steps.
- Do not change APIs without updating docs.

## Best Practices

- Keep docs practical.
- Include commands users can run.
- Use safe placeholders.
- Document risks and migration steps when relevant.
- Update examples with behavior changes.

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

- `git-pr-review`
- `api-contract-review`
- `external-integration-review`
- `secrets-review`
