---
name: nuxt-form-validation
description: Standardize Nuxt UI UForm validation with Zod schemas, user-friendly Portuguese validation messages when appropriate, toast feedback, submit loading state, and first-invalid-field focus.
origin: project
---

# Nuxt Form Validation

Use this skill for Nuxt UI forms that submit user input.

## When to Activate

Use this skill when:

- Creating or editing `UForm` forms.
- Adding Zod validation to create/edit pages.
- Mapping backend error codes to user-facing toast messages.
- Improving invalid-submit focus and scroll behavior.

## Core Workflow

1. Inspect the project's existing form pattern and toast composable.
2. Define a Zod schema close to the form.
3. Initialize string state as empty strings, arrays as empty arrays, booleans as explicit booleans, and numbers with sensible defaults.
4. Wire `@submit` and `@error` handlers.
5. Show submit loading state and prevent duplicate submits.
6. Map known API error codes to friendly messages.
7. Focus and scroll to the first invalid field after submit errors.

## Checklist

- [ ] Required text fields use trimmed non-empty validation.
- [ ] Optional strings are normalized consistently.
- [ ] Email fields distinguish required and optional behavior.
- [ ] Submit button has a loading state.
- [ ] Form errors are visible through the project-approved pattern.
- [ ] First invalid field receives focus.
- [ ] Backend error codes are mapped before falling back to generic errors.
- [ ] Success and error states are tested or manually verified.

## Anti-Patterns

- Do not call a raw toast API when the project has an app toast composable.
- Do not initialize string form fields with `null` or `undefined`.
- Do not weaken validation only to satisfy current UI behavior.
- Do not duplicate backend-only validation rules without server enforcement.

## Best Practices

- Keep field names aligned with API DTOs.
- Keep validation messages in the product language of the screen.
- Keep submit handlers short and extract mapping helpers only when reused.

## Output Format

Return form fields, validation rules, submit behavior, error mapping, and verification evidence.

## Related Skills

- `nuxt-ui-implementation`
- `input-validation-review`
- `api-contract-review`
- `test-generation`
