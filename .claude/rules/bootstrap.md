---
description: Bootstrap 5 + Bootstrap Icons in Next.js App Router
paths:
  - "**/*.jsx"
  - "styles/**/*.{css,scss}"
---

## Version

Written for **Bootstrap 5.3**. The actual version is in `.docs/stack.md`; if the major differs, its "Расхождения с правилами" section overrides this file. If unsure about a class or component — Context7 MCP `/twbs/bootstrap` (if available) or getbootstrap.com docs of that version.

## Setup

```javascript
// app/layout.jsx (Server Component)
import "bootstrap/dist/css/bootstrap.min.css";
import "bootstrap-icons/font/bootstrap-icons.min.css";
import "@/styles/custom.css"; // after Bootstrap, so overrides win
import BootstrapClient from "@/components/layout/BootstrapClient";

export const metadata = { title: "< Название >", description: "< Описание >" };

/** @param {{ children: React.ReactNode }} props */
export default function RootLayout({ children }) {
  return (
    <html lang="ru" data-bs-theme="light">
      <body>
        {children}
        <BootstrapClient />
      </body>
    </html>
  );
}
```

```javascript
// components/layout/BootstrapClient.jsx
"use client";

import { useEffect } from "react";

/** Loads Bootstrap JS (dropdowns, collapse, modals via data-bs-*) in the browser only. */
export default function BootstrapClient() {
  useEffect(() => {
    import("bootstrap/dist/js/bootstrap.bundle.min.js").catch((error) => {
      console.error("Failed to load Bootstrap JS", error);
    });
  }, []);
  return null;
}
```

- If Sass customization is chosen in `stack.md`: `styles/custom.scss` with variable overrides before `@import`/`@use` of Bootstrap, and import it instead of `bootstrap.min.css` (requires the `sass` dev dependency — via dependencies.md).

## Bootstrap JS vs React

Bootstrap JS mutates the DOM itself; React does not know about it.

- **Simple, stateless UI** (navbar collapse, dropdown, tooltip on static content): `data-bs-*` attributes + `BootstrapClient`.
- **Components whose state React must control** (modal opened after a Server Action, toast from code, offcanvas with a form): either `react-bootstrap` (if chosen in `stack.md`), or the instance API inside `useEffect` with cleanup:

```javascript
useEffect(() => {
  let instance;
  import("bootstrap/js/dist/modal").then(({ default: Modal }) => {
    instance = Modal.getOrCreateInstance(modalRef.current);
  });
  return () => instance?.dispose();
}, []);
```

- Never mix both approaches on one component. Never use jQuery.

## Layout

- Mobile-first: `col-12 col-md-6 col-lg-4`. Check at 375px, 768px, 1200px.
- `container` / `row` / `col-*`, `g-*` for gaps; utilities (`d-flex`, `gap-3`, `mb-3`, `text-body-secondary`) instead of custom CSS.
- Colors through semantic classes / CSS variables (`text-body`, `bg-body-tertiary`, `--bs-primary`), so dark mode works (`data-bs-theme="dark"`).

## Forms

- `form-label`, `form-control` / `form-select` / `form-check`, `mb-3`.
- Server errors: `is-invalid` on the input + `.invalid-feedback` right after it (with `id` for `aria-describedby`).
- Do not add `was-validated` together with server errors — it styles every field.
- Submit button: `btn btn-primary`, disabled + `spinner-border-sm` while pending (see react.md `SubmitButton`).
- Form-level messages: `alert alert-danger` with `role="alert"`, success — `alert alert-success` with `role="status"`.

## Icons

- `<i className="bi bi-trash" aria-hidden="true" />` + visible text or `aria-label` on the button.
- Icon-only buttons: `aria-label` is mandatory.

## Custom styles

- Only in `styles/custom.css` (or `.scss`) and CSS Modules for component-specific cases.
- Override through Bootstrap CSS variables (`--bs-*`), not by copying selectors. Avoid `!important`.
- **No inline styles.** The only exception: a truly dynamic value (e.g. progress bar width `style={{ width: \`${percent}%\` }}`) — with a comment.

## Accessibility

- Use Bootstrap's accessible markup from the docs (`aria-expanded`, `aria-controls`, `visually-hidden`, `role="alert"`).
- Check contrast of custom colors (WCAG AA).
