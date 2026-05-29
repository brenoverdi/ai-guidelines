# Nuxt UI Conventions

Use this reference for general Nuxt UI implementation.

## Core Rules

- Verify component props, slots, events, and examples with Context7 or the configured Nuxt UI MCP before writing component code.
- Wrap the app in `UApp` when toasts, tooltips, overlays, or app-level Nuxt UI providers are needed.
- Prefer Nuxt UI components before custom UI primitives.
- Use semantic color classes such as `text-default`, `text-muted`, `bg-elevated`, and `border-muted`.
- Avoid raw palette classes such as `text-gray-500` when semantic tokens exist.
- Use icons in `i-{collection}-{name}` format; prefer `lucide`.
- Use generated theme files or docs to confirm slot names before overriding slots.
- Keep admin and internal tooling screens dense, predictable, and easy to scan.

## Common Component Choices

- `UButton` for actions.
- `UInput`, `USelect`, `UTextarea`, `UCheckbox`, and `UFormField` for form controls.
- `UForm` for schema-backed forms.
- `UTable` or the project's table wrapper for tabular data.
- `UModal` for focused confirmation or create/edit flows.
- `USlideover` for side tasks that preserve page context.
- `UDashboardPanel`, `UDashboardNavbar`, and dashboard layout components for internal apps when available.
- `UTabs` for section switching; use routed tabs when sections need URLs.

## Implementation Notes

- Prefer `<script setup lang="ts">`.
- Keep identifiers in English; UI text may follow the product language.
- Include loading, empty, error, disabled, and submitting states.
- Use accessible labels, roles, and visible text that make Playwright tests stable.
