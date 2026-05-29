---
name: tool-usage-review
description: Verify correct tool selection, avoid unnecessary tools, and enforce project tool rules such as Context7 and Playwright usage.
origin: project
---

# Tool Usage Review

Use this skill when deciding which tools should be used for a task.

## When to Activate

Use this skill when:

- A task may need external documentation.
- A task may need browser execution.
- A task may need Git inspection.
- A task may need MCP tools.
- The plan includes tool usage.
- Tool usage seems unnecessary or excessive.

## Core Workflow

1. Identify the task type.
2. Determine whether static code inspection is enough.
3. Determine whether Context7 is needed.
4. Determine whether Playwright is needed.
5. Determine whether Git inspection is needed.
6. Determine whether MCP tools are needed.
7. Recommend the minimal correct tool set.

## Checklist

- [ ] Context7 is used for external libraries/frameworks/SDKs/ORMs/unfamiliar APIs.
- [ ] Playwright is used only for browser behavior.
- [ ] Git is used for diffs/history/PR review when useful.
- [ ] Tools are not used unnecessarily.
- [ ] Tool choice is explained when relevant.

## Anti-Patterns

- Do not use Playwright for backend logic or API testing.
- Do not guess APIs when Context7 can verify them.
- Do not use tools when static inspection is enough.
- Do not overcomplicate simple tasks.

## Best Practices

- Choose the smallest useful tool set.
- Prefer authoritative documentation.
- Use browser tools only for browser-specific behavior.
- Use Git before large refactors or PR reviews.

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

- `context7-usage`
- `playwright-usage`
- `git-pr-review`
