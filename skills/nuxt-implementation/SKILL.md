---
name: nuxt-implementation
description: Implement Nuxt 4, Vue 3, Nitro, Pinia, TypeScript, runtime config, data fetching, server routes, and Prisma-backed application work while preserving Nuxt app/server boundaries.
origin: project
---

# Nuxt Implementation

Use this skill for Nuxt 4 application work.

## When to Activate

Use this skill when:

- Editing Nuxt app code under `app/`, `server/`, `shared/`, or `nuxt.config.ts`.
- Adding pages, layouts, components, composables, middleware, Pinia stores, or server routes.
- Handling runtime config, authentication state, data fetching, SSR/SPA behavior, or Prisma-backed server logic.

## Core Workflow

1. Inspect existing Nuxt structure and preserve local conventions.
2. Use Context7 or configured Nuxt MCP before relying on framework APIs.
3. Keep client code in `app/` and server-only logic in `server/`.
4. Use `shared/` only for code safe in both client and server runtimes.
5. Use TypeScript with explicit DTOs for API-facing data.
6. Add loading, empty, and error states for user-facing async behavior.
7. Run the cheapest relevant validation: typecheck, lint, focused tests, build, or E2E.

## Checklist

- [ ] Nuxt 4 `app/` and `server/` boundaries are preserved.
- [ ] Private runtime config and secrets stay server-only.
- [ ] Browser-only APIs are guarded by `import.meta.client`, `onMounted`, or `ClientOnly`.
- [ ] Data fetching uses `useFetch`, `useAsyncData`, or `$fetch` intentionally.
- [ ] Async data keys are stable where needed.
- [ ] Pinia is used only for state that benefits from a store.
- [ ] API response types match server contracts.
- [ ] Validation commands are reported.

## Anti-Patterns

- Do not put database clients, private SDKs, or secrets in `app/`.
- Do not invent framework APIs or component props.
- Do not over-centralize all remote data in Pinia.
- Do not perform unrelated Nuxt migration or formatting work.

## Best Practices

- Prefer small page-local state until behavior needs reuse.
- Prefer composables for reusable client logic.
- Prefer server utilities for repeated server-only concerns.
- Preserve SPA mode when an existing internal app has `ssr: false`, unless the task explicitly changes rendering strategy.

## Output Format

Return changed surfaces, validation commands, and any SSR/client/runtime assumptions.

## Related Skills

- `typescript-implementation`
- `nuxt-server-api`
- `nuxt-ui-implementation`
- `context7-usage`
- `test-generation`
