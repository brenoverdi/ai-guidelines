---
name: git-pr-review
description: Review diffs, commit history, PR summaries, test evidence, risks, documentation impact, and follow-up recommendations.
origin: project
---

# Git Pr Review

Use this skill before preparing or reviewing a PR.

## When to Activate

Use this skill when:

- Preparing a PR summary.
- Reviewing a branch.
- Analyzing commit history.
- Checking test evidence.
- Summarizing risks and follow-ups.

## Core Workflow

1. Inspect the full diff.
2. Review commit history.
3. Identify behavior changes.
4. Identify tests run and missing tests.
5. Identify documentation impact.
6. Identify risks and assumptions.
7. Produce a concise PR summary.

## Checklist

- [ ] Diff was reviewed.
- [ ] Commit history was reviewed.
- [ ] Behavior changes are summarized.
- [ ] Tests are listed.
- [ ] Risks are listed.
- [ ] Docs impact is listed.
- [ ] Follow-ups are listed.
- [ ] PR summary is clear.

## Anti-Patterns

- Do not summarize only file names.
- Do not omit test evidence.
- Do not hide risks.
- Do not include unrelated changes without noting them.

## Best Practices

- Summarize from user/business impact first.
- Include technical details second.
- Mention commands run.
- Mention unverified areas.
- Keep PR summary concise and reviewable.

## Output Format

```md
## Summary

- Change 1
- Change 2

## Tests

- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests
- [ ] Lint
- [ ] Typecheck
- [ ] Build

## Risks

- Risk or assumption 1
- Risk or assumption 2

## Follow-ups

- Follow-up 1
```

---

## Related Skills

- `code-review`
- `documentation-review`
- `test-generation`
