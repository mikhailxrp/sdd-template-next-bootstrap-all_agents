---
description: Security rules — auth, authorization (IDOR), validation, DTO, secrets, headers, rate limiting
paths:
  - "app/**/*.{js,jsx}"
  - "actions/**/*.js"
  - "lib/**/*.js"
  - "proxy.js"
  - "instrumentation.js"
  - "next.config.{js,mjs}"
  - ".env.example"
---

## Threat model in one paragraph

Every Server Action and Route Handler is a public HTTP endpoint: anyone can call it with any payload,
without going through the UI. Hiding a button, rendering a form only for admins, a check in `layout.jsx`
or a redirect in `proxy.js` are **UX, not security**. Security lives in the code that touches data.

## 1. Authentication

- Use the auth library chosen in `.docs/prd.md` / `.docs/stack.md`. **Never** write your own password hashing, session tokens or JWT signing.
- If the project still requires its own credentials: hashing with argon2id (or bcrypt), only through a maintained library, and the user must approve this in the PRD.
- Session cookies: `HttpOnly`, `Secure` (production), `SameSite=Lax` or stricter, limited lifetime, rotate on login, invalidate on logout and password change.
- Login / register / reset responses do not reveal whether an email exists ("Неверный email или пароль").

## 2. Authorization (checked in the DAL)

- `getCurrentUser()` / `requireUser()` from `lib/dal/auth.js` in every page, action and route handler that is not public.
- **Ownership / role is part of the query** (`where: { id, authorId: user.id }`), not a check on the client. This prevents IDOR (changing an id in the request to access someone else's record).
- Roles are read from the server session / DB, never from form data, query params or `localStorage`.
- Admin-only operations check the role inside the action, even when the page is admin-only.

## 3. Input validation (Zod)

- Schemas live in `lib/validations/<domain>.js` and are shared between client and server.
- The server **always** runs `schema.safeParse()`; HTML5 validation is UX only.
- Whitelist the fields: the schema describes exactly what may come in. Never spread `formData` or a request body into a DB call (mass assignment: `role`, `userId`, `isAdmin`).
- Limit lengths, ranges, enums, file sizes and MIME types. Coerce types explicitly (`z.coerce.number()`).
- IDs from the client are validated (`z.uuid()` / format of your DB) and then checked for ownership.

```javascript
// lib/validations/post.js
import { z } from "zod";

export const POST_TITLE_MAX = 200;
export const POST_BODY_MAX = 10_000;

export const createPostSchema = z.object({
  title: z.string().trim().min(1, "Введите заголовок").max(POST_TITLE_MAX),
  body: z.string().trim().max(POST_BODY_MAX).default(""),
});
```

## 4. Output: DTO and data leaks

- DAL functions `select` only the fields the UI needs. Never return full user rows (password hash, tokens, emails of other users).
- Server Action return values and Client Component props are visible in the browser — treat them as public.
- Errors to the user: friendly text from `ERROR_MESSAGES`. Stack traces, SQL errors and `error.message` go to the logger only.

## 5. Server-only code

- `import 'server-only'` at the top of `lib/db.js`, `lib/auth.js`, `lib/env.js`, `lib/logger.js`, `lib/dal/*`.
- Secrets have no `NEXT_PUBLIC_` prefix. `NEXT_PUBLIC_*` is inlined into the client bundle at build time — only truly public values.

## 6. Environment variables

```javascript
// lib/env.js
import "server-only";
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
  DATABASE_URL: z.url(),
  AUTH_SECRET: z.string().min(32),
  // add every variable the project uses
});

const parsed = envSchema.safeParse(process.env);

if (!parsed.success) {
  console.error("Invalid environment variables", z.flattenError(parsed.error).fieldErrors);
  throw new Error("Invalid environment variables");
}

export const env = parsed.data;
```

- Code reads `env.X`, not `process.env.X` (except `next.config` and `NEXT_PUBLIC_*` on the client).
- `.env.example` lists every variable without values; `.env*.local` is git-ignored.
- Production secrets live in the hosting platform's env settings, never in the repo.

## 7. Injection & XSS

- DB access only through the client / ORM with parameters. String-concatenated SQL is forbidden; raw SQL only through tagged templates / placeholders of the client.
- React escapes output. `dangerouslySetInnerHTML` only for trusted content or after DOMPurify sanitization.
- URLs from users: validate the protocol (`https:` / `http:`) before putting them in `href` (blocks `javascript:`).
- Redirect targets from query params (`?next=`) — only relative paths from an allowlist (open redirect).

## 8. CSRF

- Server Actions: POST only + Origin / Host check built into Next.js. If the app runs behind a proxy with another host, configure `serverActions.allowedOrigins` deliberately — never `*`.
- Route Handlers with cookie auth that change state: check `Origin`, or use tokens. GET handlers never change state.

## 9. Rate limiting

- Mandatory for: login, register, password reset, email sending, public forms, public API.
- Solution from `.docs/stack.md` (e.g. `@upstash/ratelimit` + Redis, or a DB table). In-memory limits work only on a single instance — not on serverless.
- Example limit for login: 5 attempts / 15 minutes per IP + per account. Put the numbers in `lib/constants.js`.
- On limit: 429 / friendly message, no details.

## 10. Security headers

`next.config.mjs`:

```javascript
const securityHeaders = [
  { key: "Strict-Transport-Security", value: "max-age=63072000; includeSubDomains; preload" },
  { key: "X-Content-Type-Options", value: "nosniff" },
  { key: "X-Frame-Options", value: "DENY" },
  { key: "Referrer-Policy", value: "strict-origin-when-cross-origin" },
  { key: "Permissions-Policy", value: "camera=(), microphone=(), geolocation=()" },
];

/** @type {import('next').NextConfig} */
const nextConfig = {
  poweredByHeader: false,
  async headers() {
    return [{ source: "/:path*", headers: securityHeaders }];
  },
};

export default nextConfig;
```

- Add `preload` to HSTS only once HTTPS works on all subdomains.
- **Content-Security-Policy** — option from `.docs/stack.md`:
  - nonce-based CSP generated in `proxy.js` (strict; requires dynamic rendering of pages) — follow the official "Content Security Policy" guide of the installed Next.js version;
  - or a static CSP in `headers()` (works with static / cached pages, less strict).
  - Always: `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`, `form-action 'self'`. Test in production mode — dev needs `'unsafe-eval'`.

## 11. Files and uploads

- Check size and MIME type on the server, generate your own file names, never trust the client's file name / path.
- Store outside `public/` or in object storage; serve private files through an authorized handler or signed URLs.

## 12. Logging & errors

- `lib/logger.js` on the server; `instrumentation.js` → `onRequestError` for unhandled errors; Sentry (or similar) in production if chosen.
- Log: event, user id, route, error. **Do not log:** passwords, tokens, cookies, full bodies, personal data beyond the id.

## 13. Dependencies

See `.claude/rules/dependencies.md`. `npm audit --omit=dev` with 0 high/critical before every release.

## Checklist for every action / route handler

- [ ] authentication (`getCurrentUser`)
- [ ] authorization / ownership in the DAL query
- [ ] Zod `safeParse` with a field whitelist
- [ ] rate limit (if public or sensitive)
- [ ] DTO in the response, no raw records
- [ ] try/catch + logger + friendly error
- [ ] `revalidate*` after a mutation
