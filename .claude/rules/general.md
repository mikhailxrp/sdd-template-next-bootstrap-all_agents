## Universal

- One file = one responsibility
- Always handle errors explicitly (try/catch, fallback UI) — never swallow them silently
- No magic numbers or strings — named constants in `lib/constants.js` or next to the schema
- Prefer simple over clever; no premature abstractions
- Never hardcode secrets — env variables validated in `lib/env.js`
- Before writing code — make sure you understand the task fully
- If the task is unclear — ask ONE question before coding
- Never invent library APIs or versions — check the installed version's docs, Context7 MCP (if available) or official docs, and `.docs/stack.md`

## Naming

- Components: `PascalCase.jsx` (`LoginForm.jsx`), one component per file, default export
- Hooks: `useCamelCase.js` in `hooks/`
- Other modules: `camelCase.js`; route folders: `kebab-case`
- Server Actions: verb + `Action` (`createPostAction`); DAL: verb + noun (`getOwnPost`)
- Constants: `UPPER_SNAKE_CASE`
- Imports through the `@/` alias, no deep `../../../`

## JavaScript

- ES2022+: async/await, optional chaining, destructuring, spread
- `const` by default, `let` when reassigned, never `var`
- Strict equality (`===`), no implicit type coercion
- JSDoc for component props, Server Actions, DAL functions and complex logic (`@param`, `@returns`, `@typedef`)
- Runtime validation (Zod) for every external input: forms, request bodies, query params, env, third-party API responses
- Explicit return values; no functions that sometimes return a value and sometimes nothing

## React / Next.js

- Functional components only
- Server Component by default — `'use client'` only when needed, on the smallest leaf
- Props destructuring in the function signature
- Early returns for conditional rendering
- Details: `nextjs.md`, `react.md`, `security.md`

## HTML / JSX

- Semantic tags first: `<main>`, `<section>`, `<article>`, `<nav>`, `<header>`, `<footer>`
- Accessibility required: `alt` on images, `<label>` for inputs, `aria-*` and `role` where needed
- No inline styles — Bootstrap classes or CSS variables from `styles/custom.css` (exception: truly dynamic values, see bootstrap.md)

## CSS / Bootstrap

- Mobile-first: `col-12` → `col-md-6` → `col-lg-4`
- Bootstrap 5 utility classes for layout
- Bootstrap Icons (`bi bi-*`)
- Custom styles only in `styles/custom.css` via CSS variables; avoid `!important`
- Details: `bootstrap.md`

## Error Handling

- Wrap async operations in try/catch where you can do something meaningful (log + fallback)
- User sees: a friendly message. Server log sees: the full error with context
- `redirect()` / `notFound()` are not errors — keep them outside try/catch

## Before saying "done"

- `npm run check` passes (lint + format + unit tests + build)
- No new warnings in the terminal or browser console
- No unused imports, variables, commented-out code or `console.log` left for debugging
