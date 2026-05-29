---
name: tenant-isolation-review
description: Review multi-tenant, customer, organization, company, workspace, or account data boundaries for authorization filters, cross-tenant leaks, unsafe joins, logs, caches, exports, and tests.
origin: project
---

# Tenant Isolation Review

Use this skill when code handles data scoped by tenant, customer, organization, company, workspace, account, clinic, merchant, or similar ownership boundaries.

## When to Activate

Use this skill when:

- A query, API, report, export, background job, cache key, or authorization rule uses tenant-scoped data.
- A user can access resources owned by an organization or customer.
- A migration or backfill touches tenant-owned rows.
- Logs, analytics, notifications, or third-party integrations include tenant identifiers or tenant data.

## Core Workflow

1. Identify the tenant boundary and source of tenant identity.
2. Trace every read, write, list, export, and background path.
3. Verify server-side authorization uses the tenant boundary, not only frontend checks.
4. Verify database filters, joins, includes, and counts include tenant scope where required.
5. Verify cache keys, queues, logs, files, and external calls cannot mix tenant data.
6. Check tests for allowed same-tenant access and denied cross-tenant access.

## Checklist

- [ ] Tenant identity is derived from trusted auth/session context.
- [ ] Reads and writes filter by tenant boundary.
- [ ] Nested relations, counts, and includes preserve tenant scope.
- [ ] Admin bypasses are explicit, authorized, and tested.
- [ ] Background jobs and scheduled tasks preserve tenant context.
- [ ] Cache keys include tenant scope when values are tenant-specific.
- [ ] Logs and errors do not leak another tenant's data.
- [ ] Tests cover cross-tenant denial.

## Anti-Patterns

- Do not trust tenant IDs from request bodies without authorization checks.
- Do not rely on hidden form fields or route params as authorization.
- Do not filter the parent query while leaving nested relation queries unscoped.
- Do not use shared cache keys for tenant-specific values.

## Best Practices

- Centralize tenant-aware access helpers when the project has repeated patterns.
- Prefer deny-by-default authorization.
- Test one positive and one negative tenant boundary case per sensitive path.
- Pair this skill with LGPD review when tenant data includes personal data.

## Output Format

Return findings using the standard agent severity format and call out:

- Boundary inspected.
- Paths that are scoped correctly.
- Paths with possible cross-tenant exposure.
- Required tests.

## Related Skills

- `security-review`
- `auth-review`
- `database-review`
- `lgpd-review`
