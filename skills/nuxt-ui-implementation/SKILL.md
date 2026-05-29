---
name: nuxt-ui-implementation
description: Build Nuxt UI interfaces with @nuxt/ui components, semantic theme tokens, accessible forms, tables, dashboards, navigation, overlays, and compact reference-driven component guidance.
origin: project
---

# Nuxt Ui Implementation

Use this skill for Nuxt UI pages and components.

## When to Activate

Use this skill when:

- Building or reviewing Vue interfaces in a Nuxt UI project.
- Creating forms, tables, dashboard panels, navigation, modals, slideovers, or toast flows.
- Customizing theme colors or component `ui` slots.

## Core Workflow

1. Read only the relevant reference file in `references/`.
2. Use Context7 or the configured Nuxt UI MCP before relying on component props, slots, events, or examples.
3. Prefer Nuxt UI components before custom primitives.
4. Use project semantic colors and theme tokens.
5. Include loading, empty, error, disabled, and submitting states where the workflow expects them.
6. Validate text fit and responsive layout for the target view.

## Reference Routing

- General conventions: `references/conventions.md`
- Forms: `references/forms.md`
- Dashboard layout: `references/dashboard.md`
- Data tables: `references/data-tables.md`
- Navigation: `references/navigation.md`
- Overlays: `references/overlays.md`
- Auth screens: `references/auth.md`

## Checklist

- [ ] App root uses `UApp` when toasts, tooltips, or overlays are used.
- [ ] Component APIs were verified with docs or MCP.
- [ ] Icons use `i-{collection}-{name}` and prefer `lucide`.
- [ ] UI uses semantic colors, not raw palette classes.
- [ ] Forms use the project validation pattern.
- [ ] Tables include scan-friendly columns, filters, empty states, and pagination when data can grow.
- [ ] Modals/slideovers have clear submit/cancel/loading states.

## Anti-Patterns

- Do not invent Nuxt UI props, slots, or component names.
- Do not create custom wrappers when a standard Nuxt UI component fits.
- Do not use raw Tailwind palette classes where semantic tokens exist.
- Do not hide important workflow controls inside purely decorative layouts.

## Best Practices

- Keep admin screens dense, quiet, and scan-friendly.
- Use icons for common actions and text labels for ambiguous commands.
- Keep cards for repeated items, modals, and genuinely framed tools.
- Prefer route-level tabs when sections need shareable URLs.

## Output Format

Return changed UI surfaces, docs/MCP checked, responsive or E2E validation, and remaining risks.

## Related Skills

- `nuxt-implementation`
- `nuxt-form-validation`
- `nuxt-route-tabs`
- `playwright-e2e-generation`
