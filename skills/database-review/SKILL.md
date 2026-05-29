---
name: database-review
description: Review schema, constraints, relationships, data access, repositories, transactions, query safety, and database correctness.
origin: project
---

# Database Review

Use this skill when database behavior changes.

## When to Activate

Use this skill when changes involve:

- Tables, columns, indexes, foreign keys, constraints
- Migrations
- Repositories
- ORM models
- Query builders
- Transactions
- Data loading strategies
- Database-backed API behavior

## Core Workflow

1. Inspect schema and data access changes.
2. Check constraints, nullability, defaults, and relationships.
3. Check repository/query correctness.
4. Check transaction safety.
5. Check indexes for joins/lookups/deletes.
6. Check migration implications.
7. Escalate query security issues to `security-review`.
8. Escalate query speed issues to `query-performance-review`.

## Checklist

- [ ] Primary keys are appropriate.
- [ ] Foreign keys are appropriate.
- [ ] Indexes exist where needed.
- [ ] Unique constraints are correct.
- [ ] Nullable fields are intentional.
- [ ] Defaults are safe.
- [ ] Data access is correct.
- [ ] Transactions are safe where needed.
- [ ] Migration strategy is safe.

## Anti-Patterns

- Do not assume foreign keys are automatically indexed.
- Do not rely only on application code for critical integrity.
- Do not make unsafe production migrations.
- Do not mix unrelated schema changes.
- Do not ignore rollback/backfill implications.

## Best Practices

- Use constraints for data integrity.
- Add indexes for common joins/lookups/deletes.
- Keep migrations small and reversible where possible.
- Test repositories and migrations.
- Review raw queries for security and performance.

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

- `migration-review`
- `index-review`
- `query-performance-review`
- `security-review`
- `test-generation`
