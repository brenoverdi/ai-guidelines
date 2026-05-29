# Nuxt UI Overlays

Use this reference for modals, slideovers, popovers, and confirmation flows.

## Component Choice

- Use `UModal` for focused decisions, confirmations, and small create/edit forms.
- Use `USlideover` for workflows that benefit from preserving page context.
- Use `UPopover` for lightweight contextual controls.
- Use toast feedback for non-blocking success or failure messages.

## Rules

- Verify props and slots with docs/MCP before implementation.
- Put submit/cancel controls in predictable footer areas.
- Disable or show loading on submit during async work.
- Close overlays only after successful persistence unless the user cancels.
- Keep destructive confirmations explicit.

## Checklist

- [ ] Escape/cancel behavior is acceptable for unsaved data.
- [ ] Focus starts in a useful place and returns after close where practical.
- [ ] Error state stays visible without closing the overlay.
- [ ] Overlay content fits mobile and desktop widths.
