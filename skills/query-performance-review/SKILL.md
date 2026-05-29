---
name: query-performance-review
description: Review slow queries, N+1 patterns, execution plans, ORM misuse, data loading strategies, and query efficiency.
origin: project
---

# Query Performance Review

Use this skill for query performance analysis.

## When to Activate

Use this skill when:

- A query is slow.
- A new endpoint lists/searches data.
- ORM data loading changes.
- Loops trigger database calls.
- Query plans are available.
- Indexing or pagination affects performance.

## Core Workflow

1. Identify query patterns and data volume.
2. Check for N+1 queries.
3. Check filters, joins, sorting, pagination.
4. Check indexes.
5. Review ORM generated SQL when possible.
6. Analyze execution plans when available.
7. Recommend query/index/data loading changes.
8. Recommend performance tests when useful.

## Checklist

- [ ] N+1 risks are checked.
- [ ] Query filters are selective.
- [ ] Joins are necessary and efficient.
- [ ] Pagination is bounded.
- [ ] Indexes support the query.
- [ ] ORM generated SQL is understood.
- [ ] Large result sets are avoided.
- [ ] Execution plan is reviewed when available.

## Anti-Patterns

- Do not load large datasets into memory unnecessarily.
- Do not run queries inside loops when batching is possible.
- Do not use unbounded pagination.
- Do not rely on ORM behavior without checking generated SQL for complex queries.
- Do not add indexes without understanding query patterns.

## Best Practices

- Use pagination.
- Batch database access.
- Select only needed columns.
- Use indexes intentionally.
- Verify with explain plans when possible.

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
- `performance-review`
