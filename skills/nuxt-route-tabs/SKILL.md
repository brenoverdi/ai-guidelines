---
name: nuxt-route-tabs
description: Build Nuxt detail pages with nested route tabs, parent-loaded entity state, typed provide/inject context, shared refresh handlers, and URL-addressable tab sections.
origin: project
---

# Nuxt Route Tabs

Use this skill for entity detail screens split into routed tabs.

## When to Activate

Use this skill when:

- A detail page has two or more independent sections that need URLs.
- Child tabs share the same parent-loaded entity.
- Browser back/forward and direct deep links should select the active tab.

## Core Workflow

1. Create the parent `[id].vue` page to load the entity once.
2. Create child routes under `[id]/`, with `index.vue` as the default tab.
3. Define one typed injection key for shared context.
4. Provide entity data, loading state, and a refresh function from the parent.
5. Keep tab-specific state and mutation handlers inside each tab.
6. Drive `UTabs` from the route path and navigate on tab change.
7. Verify direct URLs, back/forward navigation, and refresh-after-mutation behavior.

## Checklist

- [ ] The parent owns entity loading.
- [ ] Tabs do not re-fetch shared entity data on mount.
- [ ] One typed `InjectionKey` object is used for the shared context.
- [ ] The default tab maps to `[id]/index.vue`.
- [ ] Active tab is derived from the route.
- [ ] `UTabs` renders as navigation, with content handled by `<NuxtPage />`.
- [ ] Loading and not-found states are handled.

## Anti-Patterns

- Do not create multiple injection keys for one page context.
- Do not put one-tab-only state into the shared context.
- Do not use non-existent custom tab wrappers in Nuxt UI projects.
- Do not use plain visual tabs when URL semantics are required.

## Best Practices

- Keep context types close to the route folder.
- Include `refresh()` so child mutations can update shared data.
- Prefer short, stable route segment names.

## Output Format

Return route structure, shared context shape, tab list, verification steps, and risks.

## Related Skills

- `nuxt-ui-implementation`
- `nuxt-implementation`
- `api-contract-review`
- `playwright-e2e-generation`
