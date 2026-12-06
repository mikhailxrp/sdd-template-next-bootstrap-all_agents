---
description: Next.js App Router rules — rendering, data, caching, Server Actions, routing files
paths:
  - "app/**/*.{js,jsx}"
  - "components/**/*.{js,jsx}"
  - "lib/**/*.js"
  - "hooks/**/*.js"
  - "actions/**/*.js"
  - "proxy.js"
  - "instrumentation.js"
  - "next.config.{js,mjs}"
---

## Version

These rules target **Next.js 16**. The actual version is in `.docs/stack.md`.
If its major differs, the "Расхождения с правилами" section in `.docs/stack.md` **overrides this file**.
Never guess an API: read `node_modules/next/dist/docs/` or Context7 MCP `/vercel/next.js` (if available) for the installed version.

## Next.js 16 — differences that break code

- `params`, `searchParams`, `cookies()`, `headers()`, `draftMode()` are Promises — always `await`
- `middleware.js` → `proxy.js`, exported function `proxy`, Node.js runtime only
- Turbopack is the default bundler; a custom `webpack` config makes `next build` fail
- `next lint` is removed and `next build` does not lint — run `npm run lint` (ESLint CLI, flat config)
- `revalidateTag(tag, profile)` takes two arguments; `updateTag(tag)` exists for read-your-own-writes in Server Actions
- Parallel route slots (`@slot`) require `default.jsx`
- `images.domains` is deprecated → `images.remotePatterns`; local images with a query string need `images.localPatterns`

## Layers (who may call whom)

```
page.jsx / layout.jsx (Server)  ─┐
actions/*.js ('use server')      ├─→ lib/dal/*.js ('server-only') ─→ lib/db.js ('server-only')
app/api/**/route.js              ─┘
Client Components ─→ Server Actions only (never lib/dal, never lib/db)
```

- `lib/dal/*` is the **only** place that touches the database. Every DAL function checks the user and their rights itself and returns a DTO.
- Server Actions are thin: auth → validation → DAL → revalidate → result.
- Client Components never import anything from `lib/dal`, `lib/db`, `lib/auth`, `lib/env` (the `server-only` import makes this a build error).

## Data Access Layer

```javascript
// lib/dal/auth.js
import "server-only";
import { cache } from "react";
import { redirect } from "next/navigation";
import { getSession } from "@/lib/auth"; // API depends on the auth library chosen in the PRD

/** @typedef {{ id: string, email: string, role: 'user' | 'admin' }} CurrentUser */

/**
 * Current user or null. Cached per request (React `cache`).
 * @returns {Promise<CurrentUser | null>}
 */
export const getCurrentUser = cache(async () => {
  const session = await getSession();
  if (!session?.user) return null;
  const { id, email, role } = session.user;
  return { id, email, role };
});

/** For pages: redirect guests. @returns {Promise<CurrentUser>} */
export async function requireUser() {
  const user = await getCurrentUser();
  if (!user) redirect("/login");
  return user;
}
```

```javascript
// lib/dal/posts.js
import "server-only";
import { db } from "@/lib/db";

// Explicit list of fields that may leave the server (DTO)
const POST_PUBLIC_FIELDS = { id: true, title: true, body: true, createdAt: true };

/**
 * Only the owner's non-deleted post. Ownership is part of the query (IDOR protection).
 * Query syntax depends on the DB client from the PRD (Prisma shown here).
 * @param {string} userId
 * @param {string} postId
 */
export async function getOwnPost(userId, postId) {
  return db.post.findFirst({
    where: { id: postId, authorId: userId, deletedAt: null },
    select: POST_PUBLIC_FIELDS,
  });
}
```

## Server Components (default)

- No directive. May be `async` and read data via DAL.
- Run independent requests in parallel: `const [a, b] = await Promise.all([getA(), getB()])`. No sequential waterfalls.
- Stream slow parts with `<Suspense>` / `loading.jsx`.
- Props passed to a Client Component are serialized and visible in the browser — pass only what the UI needs.
- Protected pages call `await requireUser()` themselves, even when `proxy.js` already redirects.

## Client Components (`'use client'`)

Only for: event handlers, state, effects, browser APIs, hooks-based libraries.
Put `'use client'` on the smallest leaf (button, form), not on the page or layout.

## Caching

The mode is chosen in `.docs/stack.md` (`cacheComponents`).

- **With `cacheComponents: true`:** cache shared, non-personal data with `'use cache'` + `cacheLife()` + `cacheTag()` from `next/cache`. Do not read `cookies()` / `headers()` inside a cached scope — pass the needed values as arguments. Never cache per-user data in a shared cache.
- **Without it:** pages that read cookies / headers / searchParams are dynamic; check the docs of the installed version for how `fetch` and segment config cache.
- After a mutation: `revalidatePath(path)`, `revalidateTag(tag, 'max')`, or `updateTag(tag)` (Server Actions only, when the user must see their own change immediately).

## Server Actions

- Files `actions/<domain>.js` with `'use server'` at the top. **Every exported function is a public POST endpoint** — even if no UI calls it.
- Fixed order: **authenticate → authorize → validate (Zod) → DAL → revalidate → return**.
- Signature for forms with `useActionState`: `(prevState, formData)`.
- `redirect()` and `notFound()` throw — call them **outside** `try/catch` (or rethrow), otherwise the redirect is swallowed.
- `Object.fromEntries(formData)` drops repeated keys — use `formData.getAll(name)` for multi-value fields.

### Result contract

```javascript
// lib/constants.js
/**
 * @typedef {Object} ActionResult
 * @property {boolean} success
 * @property {any} [data]                                 - DTO only, never a raw DB record
 * @property {string} [error]                             - user-friendly message
 * @property {Record<string, string[]>} [fieldErrors]     - per-field validation errors
 */
```

### Template

```javascript
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { getCurrentUser } from "@/lib/dal/auth";
import { createPost } from "@/lib/dal/posts";
import { createPostSchema } from "@/lib/validations/post";
import { logger } from "@/lib/logger";
import { ERROR_MESSAGES } from "@/lib/constants";

/**
 * @param {import('@/lib/constants').ActionResult | undefined} _prevState
 * @param {FormData} formData
 * @returns {Promise<import('@/lib/constants').ActionResult>}
 */
export async function createPostAction(_prevState, formData) {
  const user = await getCurrentUser();
  if (!user) return { success: false, error: ERROR_MESSAGES.UNAUTHORIZED };

  const parsed = createPostSchema.safeParse(Object.fromEntries(formData));
  if (!parsed.success) {
    return {
      success: false,
      error: ERROR_MESSAGES.VALIDATION,
      fieldErrors: z.flattenError(parsed.error).fieldErrors,
    };
  }

  try {
    const post = await createPost(user.id, parsed.data);
    revalidatePath("/dashboard/posts");
    return { success: true, data: { id: post.id } };
  } catch (error) {
    logger.error("createPostAction failed", { error, userId: user.id });
    return { success: false, error: ERROR_MESSAGES.GENERIC };
  }
}
```

## Route Handlers (`app/api/**/route.js`)

- Only for external clients, webhooks, file downloads. Internal UI → Server Actions.
- Same order as actions: auth → authorization → Zod validation → DAL. Webhooks verify the signature.
- Correct status codes (400 / 401 / 403 / 404 / 429 / 500), JSON body `{ error }` without stack traces.
- Public endpoints have rate limiting (see security.md).

## Routing files

| File               | Rules |
| ------------------ | ----- |
| `page.jsx`         | Server by default; `params` / `searchParams` are awaited |
| `layout.jsx`       | Shared UI. **Not an auth boundary** — it does not re-render on navigation |
| `loading.jsx`      | Bootstrap spinner / placeholders (`placeholder-glow`) |
| `error.jsx`        | `'use client'`, **default export**, props `{ error, reset }`; shows a friendly message, never `error.message` in production; logs the error |
| `global-error.jsx` | `'use client'`, default export, renders its own `<html>` and `<body>` (root layout is replaced) |
| `not-found.jsx`    | Used by `notFound()` and unknown routes |
| `default.jsx`      | Required for every parallel route slot |

Check the props of `error.jsx` against the installed version's docs.

```javascript
// app/(dashboard)/error.jsx
"use client";

import { useEffect } from "react";

/**
 * @param {{ error: Error & { digest?: string }, reset: () => void }} props
 */
export default function DashboardError({ error, reset }) {
  useEffect(() => {
    console.error(error); // the server side is already logged via instrumentation.js
  }, [error]);

  return (
    <section className="container py-5" role="alert">
      <div className="alert alert-danger">
        <h2 className="h5">Что-то пошло не так</h2>
        <p className="mb-3">Попробуйте ещё раз. Если ошибка повторится — напишите в поддержку.</p>
        {error.digest && <p className="small text-body-secondary mb-3">Код ошибки: {error.digest}</p>}
        <button type="button" className="btn btn-primary" onClick={reset}>
          Повторить
        </button>
      </div>
    </section>
  );
}
```

## Proxy (formerly middleware)

```javascript
// proxy.js — project root, next to app/
import { NextResponse } from "next/server";

const SESSION_COOKIE = "session"; // name depends on the auth library

export function proxy(request) {
  const hasSession = request.cookies.has(SESSION_COOKIE);
  if (!hasSession) {
    return NextResponse.redirect(new URL("/login", request.url));
  }
  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

- Optimistic check only (is a cookie present). Real checks happen in DAL / pages / actions.
- Always set `matcher`; without it proxy runs on every request including static files.
- No DB queries in proxy.
- Migration from middleware: `npx @next/codemod@canary middleware-to-proxy .`

## Observability

- `instrumentation.js` → `onRequestError` sends server errors to `lib/logger.js` / Sentry (check the API for the installed version).
- Never log secrets, passwords, tokens or full request bodies.

## Metadata & performance

- `export const metadata` / `generateMetadata` on every public page (title, description).
- `next/image` with `width`/`height` (or `fill` + `sizes`) for all images; `next/font` for fonts.
- `next/dynamic` for heavy client-only components.
- Bootstrap CSS once in the root layout; Bootstrap JS only through `BootstrapClient` (see bootstrap.md).
