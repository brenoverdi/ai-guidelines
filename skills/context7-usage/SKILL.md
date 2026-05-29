---
name: context7-usage
description: Use current documentation before working with external libraries, frameworks, SDKs, ORMs, validation tools, cloud APIs, or unfamiliar APIs.
origin: project
---

# Context7 Usage

Use this skill to decide when and how to consult current documentation.

## When to Activate

Use this skill before working with:

- External libraries
- Frameworks
- ORMs
- SDKs
- Validation tools
- Authentication libraries
- Authorization libraries
- Cloud provider APIs
- Unfamiliar APIs
- Version-sensitive behavior

## Core Workflow

1. Identify the library/framework/API.
2. Determine the version when possible.
3. Retrieve current documentation using Context7.
4. Verify API names, options, patterns, and examples.
5. Apply docs to the implementation or review.
6. Note any assumptions if version is unknown.

## Checklist

- [ ] External API/library is identified.
- [ ] Version is identified when possible.
- [ ] Current docs were checked.
- [ ] Implementation follows documented APIs.
- [ ] No guessed API usage remains.

## Anti-Patterns

- Do not guess method names or options.
- Do not rely on outdated memory for version-sensitive APIs.
- Do not copy patterns without checking compatibility.
- Do not skip docs for unfamiliar libraries.

## Best Practices

- Prefer official docs.
- Match examples to the project version.
- Keep usage minimal and idiomatic.
- Cite or reference docs in the plan when useful.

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

- `tool-usage-review`
- `implementation-plan`
