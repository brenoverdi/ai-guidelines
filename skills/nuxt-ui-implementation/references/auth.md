# Nuxt UI Auth Screens

Use this reference for login, account, and protected-route UI.

## Rules

- Keep authentication checks enforced server-side or in trusted middleware, not only in UI.
- Use route middleware for navigation-level protection when the project uses it.
- Store only safe client state in Pinia or `useState`.
- Keep private tokens, secrets, and privileged SDKs out of `app/`.
- Provide clear loading and error states for login/logout/check-session flows.

## Checklist

- [ ] Failed auth uses safe messages.
- [ ] Redirects preserve intended destination when local convention supports it.
- [ ] Logout clears relevant client state.
- [ ] Protected pages do not flash sensitive content before auth check completes.
- [ ] E2E covers signin and at least one protected route when auth changes.
