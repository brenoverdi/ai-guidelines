# Nuxt UI Data Tables

Use this reference for table-heavy admin screens.

## Core Pattern

- Use the existing project table wrapper when present.
- Otherwise use `UTable` with typed columns.
- Keep column definitions close to the page unless reused.
- Include search and filters for lists that can grow.
- Include pagination for server-backed growable lists.
- Show status with badges and stable semantic colors.
- Put row actions in a predictable actions column or dropdown.

## API Expectations

- List endpoints should support bounded `page` and `pageSize`.
- Query params should be validated server-side.
- Responses should include total count metadata when paginated.

## Checklist

- [ ] Search is debounced or intentionally submitted for expensive endpoints.
- [ ] Filters are reflected in query state when deep-linking matters.
- [ ] Empty state distinguishes no data from no filtered results.
- [ ] Row actions respect authorization and disabled states.
- [ ] E2E tests cover at least one create/list/detail or list/filter path when business-critical.
