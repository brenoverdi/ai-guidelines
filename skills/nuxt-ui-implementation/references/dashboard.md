# Nuxt UI Dashboard Layout

Use this reference for internal admin screens.

## Structure

- Use the project's default layout and dashboard shell before inventing a new frame.
- Put page title and primary actions in the navbar/header.
- Put filters in a toolbar near the data they affect.
- Use compact spacing and stable dimensions for repeated operational workflows.
- Prefer full-width page sections over decorative floating section cards.

## States

- Loading: skeletons for page title and main content.
- Empty: clear empty state with one primary next action when appropriate.
- Error: safe message and retry path.
- Disabled/submitting: show loading on the exact action button.

## Checklist

- [ ] Primary action is visible in the first viewport.
- [ ] Filters and pagination do not shift layout unexpectedly.
- [ ] Table/list state survives expected refreshes or route changes when local convention supports it.
- [ ] Destructive actions use confirmation.
