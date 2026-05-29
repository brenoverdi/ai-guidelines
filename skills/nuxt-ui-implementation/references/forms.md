# Nuxt UI Forms

Use this reference when building `UForm` workflows.

## Required Pattern

- Define a Zod schema near the form.
- Initialize form state with stable defaults:
  - strings: `''`
  - optional strings: `''` unless the API explicitly needs `undefined`
  - arrays: `[]`
  - booleans: `false` or the business default
  - numbers: a sensible default or an explicit nullable pattern
- Use a dedicated `submitting` or `saving` ref for submit button loading.
- Use the project toast composable when one exists.
- Map known backend error codes to user-friendly messages.
- Focus and scroll to the first invalid field after validation errors when the app pattern expects it.

## Validation Rules

- Required text: `z.string().trim().min(1, '...')`
- Required email: `z.string().min(1, '...').email('...')`
- Optional email: use an explicit optional-or-empty-string pattern.
- Numeric values from form controls should be normalized before submit or validated as numbers.

## Checklist

- [ ] Every external input is validated on the server too.
- [ ] Error messages match the product language.
- [ ] Submit cannot double-fire.
- [ ] Success redirects or refresh behavior is explicit.
- [ ] API contract and frontend form fields match.
