---
name: performance-review
description: Review runtime performance, memory usage, concurrency, caching, queue behavior, hot paths, and bottlenecks.
origin: project
---

# Performance Review

Use this skill when performance may be affected.

## When to Activate

Use this skill when changes involve:

- Hot paths
- Large datasets
- Database queries
- Loops over large collections
- Caching
- Queue workers
- API latency-sensitive endpoints
- Memory usage
- Startup time
- Concurrency
- Timeouts and retries

## Core Workflow

1. Identify hot paths and expected workload.
2. Check algorithmic complexity.
3. Check database/query behavior.
4. Check memory allocation and large objects.
5. Check blocking I/O.
6. Check concurrency limits.
7. Check caching correctness.
8. Check queue retry/concurrency behavior.
9. Recommend benchmarks or load tests when useful.

## Checklist

- [ ] Complexity is reasonable.
- [ ] Large datasets are handled safely.
- [ ] Database queries are efficient.
- [ ] N+1 queries are avoided.
- [ ] Memory usage is bounded.
- [ ] Blocking I/O is controlled.
- [ ] Concurrency is bounded.
- [ ] Timeouts are present where needed.
- [ ] Cache behavior is correct.
- [ ] Queue retries are safe.

## Anti-Patterns

- Do not optimize prematurely without risk or evidence.
- Do not load unbounded data.
- Do not add unbounded concurrency.
- Do not cache without invalidation strategy.
- Do not retry non-idempotent operations blindly.

## Best Practices

- Optimize high-risk paths first.
- Use bounded pagination and concurrency.
- Add timeouts.
- Batch where appropriate.
- Measure when possible.
- Keep performance changes covered by tests or benchmarks.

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

- `query-performance-review`
- `index-review`
- `test-generation`
