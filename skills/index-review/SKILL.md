---
name: index-review
description: Review missing, unnecessary, duplicated, or inefficient indexes for joins, filters, deletes, sorting, and query performance.
origin: project
---

# Index Review

Use this skill when database indexes may be needed or changed.

## When to Activate

Use this skill when:

- New foreign keys are added.
- Queries filter, join, sort, or delete by specific columns.
- Slow queries are suspected.
- New list/search endpoints are added.
- Indexes are added or removed.

## Core Workflow

1. Identify query patterns.
2. Identify join/filter/sort/delete columns.
3. Check existing indexes.
4. Check missing foreign key indexes.
5. Check duplicate or unused indexes.
6. Check index order for composite indexes.
7. Consider write overhead.
8. Recommend index changes and tests.

## Checklist

- [ ] Foreign key indexes are considered.
- [ ] Join columns are indexed when useful.
- [ ] Filter columns are indexed when useful.
- [ ] Sort columns are considered.
- [ ] Composite index order matches query patterns.
- [ ] Duplicate indexes are avoided.
- [ ] Write overhead is considered.
- [ ] Migration safety is considered.

## Anti-Patterns

- Do not add indexes blindly.
- Do not assume every column needs an index.
- Do not ignore write overhead.
- Do not ignore foreign key lookup/delete patterns.
- Do not create redundant indexes.

## Best Practices

- Base indexes on real query patterns.
- Use composite indexes intentionally.
- Consider high-cardinality columns.
- Verify with query plans when available.
- Document why non-obvious indexes exist.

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
- `query-performance-review`
- `migration-review`
