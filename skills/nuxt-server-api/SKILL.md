---
name: nuxt-server-api
description: Create or refactor Nitro server API endpoints with authentication, authorization, Zod validation, Prisma access, soft-delete filters, pagination, and canonical success/error responses.
origin: project
---

# Nuxt Server Api

Use this skill for Nuxt/Nitro endpoints in `server/api`.

## When to Activate

Use this skill when:

- Creating or changing `server/api/**/*.ts`.
- Adding CRUD endpoints, status toggles, filters, pagination, or relationship loading.
- Changing API responses consumed by Nuxt pages.

## Core Workflow

1. Inspect the canonical resource in the target repo before creating a new endpoint.
2. Authenticate first in every protected handler.
3. Validate query, path, body, headers, and external payloads at the boundary with the project validation tool.
4. Use project response helpers for success, list success, validation errors, and business errors.
5. Keep business logic out of handlers when it grows beyond simple orchestration.
6. Apply soft-delete and tenant filters consistently when the project uses them.
7. Add tests for success, validation failure, not-found/conflict, and authorization failure where applicable.

## Checklist

- [ ] Auth is the first meaningful handler step.
- [ ] Authorization is enforced server-side.
- [ ] Inputs are validated with clear messages.
- [ ] Prisma/database access stays in `server/`.
- [ ] Growable lists have bounded pagination.
- [ ] List queries fetch rows and count safely, preferably in parallel when local convention allows.
- [ ] Soft-deleted records are excluded when the model has `deletedAt`.
- [ ] Response and error formats match project helpers.
- [ ] API contract changes are reviewed with `api-contract-review`.

## Anti-Patterns

- Do not use raw `createError` when the project has canonical error helpers.
- Do not return ad hoc envelopes that differ from project helpers.
- Do not trust frontend checks for authorization.
- Do not expose internal provider/database errors.
- Do not query soft-deleted rows accidentally.

## Best Practices

- Use stable error codes such as `domain/not-found` and `domain/validation-body-error`.
- Keep selects explicit when returning user-facing data.
- Keep endpoint behavior documented when contracts change.
- Prefer repository/service extraction only when complexity is real.

## Output Format

Return endpoint list, contract changes, validation and auth behavior, tests, and risks.

## Related Skills

- `api-review`
- `api-contract-review`
- `auth-review`
- `input-validation-review`
- `database-review`
- `tenant-isolation-review`
