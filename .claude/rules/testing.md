---
description: Testing rules — Vitest (unit) and Playwright (E2E)
paths:
  - "tests/**/*.js"
  - "lib/**/*.js"
  - "vitest.config.{js,mjs}"
  - "playwright.config.{js,mjs}"
---

## What to test

| Level | Tool | What |
| ----- | ---- | ---- |
| Unit | Vitest | Zod schemas (`lib/validations`), pure functions in `lib/utils.js`, calculations, business rules, permission helpers |
| E2E  | Playwright | Critical user flows: register / login / logout, access to protected pages, the main product flow, irreversible actions |

**Not tested:** simple presentational components, layout-only pages, framework behavior.

## Mandatory E2E security scenarios (when auth exists)

- A guest opening a protected URL is redirected to `/login`.
- User A cannot see or change user B's record by changing the id in the URL (IDOR).
- Invalid form input shows field errors and nothing is written.

## Unit tests (Vitest)

- Files: `tests/unit/<module>.test.js`. Environment `node`.
- Test modules without `server-only` (validations, utils). Business logic that matters is extracted into pure functions so it can be tested without a DB.
- If a test must import a module with `server-only`: `vi.mock("server-only", () => ({}))`.
- One behavior per test; names describe the behavior: `it("rejects a title longer than 200 characters")`.

```javascript
// tests/unit/post-validation.test.js
import { describe, it, expect } from "vitest";
import { createPostSchema, POST_TITLE_MAX } from "@/lib/validations/post";

describe("createPostSchema", () => {
  it("accepts a valid post", () => {
    expect(createPostSchema.safeParse({ title: "Hello", body: "" }).success).toBe(true);
  });

  it("rejects a title longer than the limit", () => {
    const title = "a".repeat(POST_TITLE_MAX + 1);
    expect(createPostSchema.safeParse({ title }).success).toBe(false);
  });
});
```

## E2E tests (Playwright)

- Files: `tests/e2e/<flow>.spec.js`. Run against a production build (`webServer: npm run build && npm run start`).
- Locators by role / label / text (`getByRole`, `getByLabel`), not CSS classes.
- Test users and data are created by a seed / setup step and are isolated per test; never run against the production DB.
- Authenticated state via `storageState` set up once, not by logging in through the UI in every test.
- No fixed `waitForTimeout` — use auto-waiting assertions (`await expect(locator).toBeVisible()`).

## Commands

```bash
npm run test       # vitest run
npm run test:e2e   # playwright test
npm run check      # lint + format + unit + build
```

A task is not done if tests it touches are red or were skipped / deleted to make it pass.
