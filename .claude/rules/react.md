---
description: React 19 patterns for Next.js App Router (JavaScript, React Compiler)
paths:
  - "**/*.jsx"
  - "hooks/**/*.js"
---

## Version

Written for **React 19** with the **React Compiler** enabled (`reactCompiler: true`, see `.docs/stack.md`).
If the major in `.docs/stack.md` differs, its "Расхождения с правилами" section overrides this file.

## Component structure

```javascript
"use client"; // only if the component needs interactivity

import { useState } from "react";

/**
 * Collapsible block.
 * @param {Object} props
 * @param {string} props.title
 * @param {React.ReactNode} props.children
 * @param {boolean} [props.defaultOpen=false]
 */
export default function Collapsible({ title, children, defaultOpen = false }) {
  // 1. Hooks
  const [isOpen, setIsOpen] = useState(defaultOpen);

  // 2. Early returns
  if (!title) return null;

  // 3. Render
  return (
    <section className="card">
      <button
        type="button"
        className="btn btn-link text-start"
        aria-expanded={isOpen}
        onClick={() => setIsOpen((prev) => !prev)}
      >
        {title}
      </button>
      {isOpen && <div className="card-body">{children}</div>}
    </section>
  );
}
```

- One component per file, `PascalCase.jsx`, default export for components.
- Props destructured in the signature, JSDoc for props.
- Pure render: no side effects, no mutation of props / state during render.

## React Compiler — no manual memoization

- Do **not** add `useMemo`, `useCallback`, `React.memo` "just in case" — the compiler memoizes.
- Use them only with a measured reason (profiler) or for a library that requires referential stability; leave a comment why.
- Code must follow the Rules of React (pure render, hooks at top level), otherwise the compiler skips the component. Keep `eslint-config-next` React Hooks rules enabled.

## State

- Keep state minimal. **Derive** values during render instead of syncing them with `useEffect`:

```javascript
// ✅ derived
const activeItems = items.filter((item) => item.active);

// ❌ duplicated state + effect
const [activeItems, setActiveItems] = useState([]);
useEffect(() => setActiveItems(items.filter((i) => i.active)), [items]);
```

- Server data comes from Server Components or Server Actions — not from client state.
- Resetting state on prop change: use `key`, not an effect.

## Effects (`useEffect`)

Only to synchronize with something **outside React**: browser APIs, subscriptions, Bootstrap JS instances, third-party widgets.

- **Never** for initial data fetching (use a Server Component), derived state, or event handling (put the logic in the handler).
- Always return a cleanup for subscriptions, timers, listeners, Bootstrap instances (`dispose()`).

## Forms (React 19 + Server Actions)

Default pattern: `useActionState` + Server Action + Zod. The form works without JS (progressive enhancement).

```javascript
// components/forms/PostForm.jsx
"use client";

import { useActionState } from "react";
import { createPostAction } from "@/actions/posts";
import SubmitButton from "@/components/ui/SubmitButton";

export default function PostForm() {
  const [state, formAction] = useActionState(createPostAction, undefined);
  const titleError = state?.fieldErrors?.title?.[0];

  return (
    <form action={formAction}>
      {state?.error && !state.fieldErrors && (
        <div className="alert alert-danger" role="alert">{state.error}</div>
      )}
      {state?.success && (
        <div className="alert alert-success" role="status">Сохранено</div>
      )}

      <div className="mb-3">
        <label htmlFor="title" className="form-label">Заголовок</label>
        <input
          id="title"
          name="title"
          className={`form-control ${titleError ? "is-invalid" : ""}`}
          required
          maxLength={200}
          aria-invalid={Boolean(titleError)}
          aria-describedby={titleError ? "title-error" : undefined}
        />
        {titleError && (
          <div id="title-error" className="invalid-feedback">{titleError}</div>
        )}
      </div>

      <SubmitButton>Сохранить</SubmitButton>
    </form>
  );
}
```

```javascript
// components/ui/SubmitButton.jsx
"use client";

import { useFormStatus } from "react-dom";

/** Must be rendered inside a <form>. @param {{ children: React.ReactNode }} props */
export default function SubmitButton({ children }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" className="btn btn-primary" disabled={pending} aria-busy={pending}>
      {pending && <span className="spinner-border spinner-border-sm me-2" aria-hidden="true" />}
      {children}
    </button>
  );
}
```

- Uncontrolled inputs with `name` by default; controlled (`useState`) only for live UI behavior (search-as-you-type, dependent fields).
- Inputs keep their value after a server error: return the submitted values in `state` or use `defaultValue`.
- `react-hook-form` — only if chosen in `.docs/stack.md` for complex client forms; use the same Zod schema via its resolver, and the Server Action still validates.
- `useOptimistic` for instant feedback on lists / likes; the server stays the source of truth.

## Context

React 19 renders the context itself as a provider:

```javascript
"use client";

import { createContext, use, useState } from "react";

const ThemeContext = createContext(null);

/** @param {{ children: React.ReactNode }} props */
export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  return <ThemeContext value={{ theme, setTheme }}>{children}</ThemeContext>;
}

export function useTheme() {
  const context = use(ThemeContext);
  if (!context) throw new Error("useTheme must be used within ThemeProvider");
  return context;
}
```

- Context only for truly global client state (theme, toasts). Not for server data.
- Providers wrap as deep in the tree as possible, not the whole `<html>`.

## Lists and keys

- Always a stable unique `key` from the data (`item.id`), never the array index for dynamic lists.

## Conditional rendering

- Early returns for loading / empty / error.
- `{count > 0 && <Badge />}` — compare explicitly, otherwise `0` renders.

## Composition

- Prefer `children` and small components. Render props / children-as-function are legacy — use a custom hook instead.
- Server Components can be passed as `children` into Client Components (keeps them on the server).

## Custom hooks

- `hooks/useSomething.js`, name starts with `use`, returns an object or tuple, documents it with JSDoc.
- Hooks are called only at the top level of components / hooks.

## Accessibility

- Semantic elements first (`button` for actions, `a`/`Link` for navigation).
- Every input has a `<label htmlFor>`; errors are linked with `aria-describedby`.
- Icon-only buttons have `aria-label`; decorative icons have `aria-hidden="true"`.
- Status messages use `role="status"` / `role="alert"`; focus is managed for modals.
- Everything is keyboard-operable; focus is visible.
