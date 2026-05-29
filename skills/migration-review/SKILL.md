---
name: migration-review
description: Review migration safety, rollback strategy, defaults, locking, backfills, data integrity, and production deployment risk.
origin: project
---

# Migration Review

Use this skill for database migrations.

## When to Activate

Use this skill when:

- Tables or columns are added, changed, or removed.
- Indexes, constraints, or foreign keys change.
- Backfills are needed.
- Data transformations are performed.
- Production deployment risk exists.

## Core Workflow

1. Inspect migration up/down behavior.
2. Check reversibility and rollback strategy.
3. Check locking and table rewrite risks.
4. Check defaults and nullable transitions.
5. Check data backfill strategy.
6. Check indexes and constraints.
7. Check whether migration can run safely in production.
8. Recommend tests and deployment notes.

## Checklist

- [ ] Migration is small and focused.
- [ ] Rollback/down migration exists when applicable.
- [ ] Existing data is handled safely.
- [ ] Defaults and nullability are safe.
- [ ] Locking risk is considered.
- [ ] Backfill strategy is safe.
- [ ] Index creation strategy is safe.
- [ ] Migration tests or repository tests exist.
- [ ] Deployment notes are added when needed.

## Anti-Patterns

- Do not combine unrelated schema changes.
- Do not add non-null columns without handling existing rows.
- Do not perform huge blocking backfills without strategy.
- Do not drop data without explicit approval.
- Do not ignore rollback implications.

## Best Practices

- Prefer expand/contract migrations for risky changes.
- Add nullable fields first, backfill, then enforce constraints.
- Use concurrent index creation when supported and appropriate.
- Document manual steps.
- Test migration behavior.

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

- `database-review`
- `index-review`
- `test-generation`
- `documentation-review`
