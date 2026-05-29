---
name: api-contract-review
description: Review public and internal API contracts for backward compatibility, request and response schemas, response envelopes, status codes, pagination metadata, versioning, and documentation impact.
origin: project
---

# Api Contract Review

Use this skill when an API contract is added or changed.

## When to Activate

Use this skill when:

- Request body, query, path, or header schemas change.
- Response schemas, envelopes, status codes, or error codes change.
- List pagination, filtering, sorting, or metadata changes.
- A public, frontend-consumed, partner, webhook, or documented API may break callers.

## Core Workflow

1. Identify all callers and documented examples for the endpoint.
2. Compare old and new request schemas, response schemas, and status codes.
3. Check backward compatibility and migration impact.
4. Verify validation failures and business errors use the project error format.
5. Verify list endpoints return stable pagination metadata when data can grow.
6. Check tests and documentation for the contract change.

## Checklist

- [ ] Contract changes are intentional and documented.
- [ ] Breaking changes are explicitly approved or versioned.
- [ ] Request validation matches the documented schema.
- [ ] Response shape is stable and does not expose extra sensitive data.
- [ ] Errors include stable codes and safe messages.
- [ ] Pagination metadata is present for growable lists.
- [ ] Frontend or external callers are updated.
- [ ] Success, validation error, authorization error, not-found, and conflict paths are tested when applicable.

## Anti-Patterns

- Do not silently change field names, nullability, or envelope shape.
- Do not mix multiple response formats for the same resource.
- Do not document a contract that implementation tests do not verify.
- Do not expose database models directly when they contain internal fields.

## Best Practices

- Keep DTOs explicit.
- Preserve backward compatibility unless the task approves a breaking change.
- Use stable error codes.
- Include examples for success and representative errors.
- Prefer additive changes over destructive contract changes.

## Output Format

Return findings using the standard agent severity format and include:

- Contract changed.
- Compatibility verdict.
- Required caller, docs, and test updates.

## Related Skills

- `api-review`
- `input-validation-review`
- `security-review`
- `test-generation`
