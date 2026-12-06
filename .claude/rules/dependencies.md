---
description: Dependency policy — versions, adding packages, updates, audit
---

## Source of truth

- Versions live in `.docs/stack.md`. `package.json` must match it exactly.
- **Never take a version from memory.** Before installing or recommending a version — `npm view <pkg> dist-tags` / advisories, per `.docs/prompts/stack-check.md`.
- Exact versions only (`save-exact=true` in `.npmrc`): `npm install pkg@1.2.3`. No `^`, `~`, `latest`, `*`.
- `package-lock.json` is committed. CI and deploy use `npm ci`, not `npm install`.

## Before adding a new dependency

Ask the user first. Show this table and wait for confirmation:

| Check | How |
| ----- | --- |
| Is it needed? | Can the platform (Next.js, React, Web APIs, Bootstrap) or an existing dependency do it? |
| Maintained | `npm view <pkg> time` — last release ≤ ~12 months; not `deprecated`; repo not archived |
| Popularity / trust | weekly downloads, number of maintainers, known organization |
| Security | GitHub advisories for the version; `npm audit` after install |
| License | MIT / Apache-2.0 / BSD / ISC — fine; GPL / AGPL / unknown — ask the user |
| Compatibility | `peerDependencies` match next / react from `stack.md`; ESM / React Server Components support |
| Client bundle size | for client-side packages — size on bundlephobia / pkg-size; prefer tree-shakeable |
| Install scripts | `npm view <pkg> scripts` — `postinstall` from unknown authors is a red flag |

Check the exact package name (typosquatting: `reactt`, `next-auth2`).
After confirmation: install the exact version, add a row to `.docs/stack.md`, run `npm audit --omit=dev` and `npm run check`.

## Updates

| Type  | When | How |
| ----- | ---- | --- |
| Security patch | immediately | update, `npm run check`, record in `stack.md` / `dev-log.md` |
| Patch | at the phase start (stack-check) | grouped, `npm run check` |
| Minor | at the phase start | separate commit, read the changelog, `npm run check` + E2E |
| Major | only as a separate task in a phase | upgrade guide, codemods, update rules if APIs changed («Расхождения с правилами») |

- `next` and `eslint-config-next` are updated together; `react` and `react-dom` — together and to the version next requires.
- Renovate / Dependabot PRs are reviewed by the same rules — not auto-merged for major.

## Forbidden without explicit user consent

- `npm audit fix --force` (may install breaking majors)
- `--legacy-peer-deps` / `--force` to "make it install"
- canary / beta / rc / experimental versions
- installing packages globally for the project
- removing or downgrading a package to silence an advisory without explaining the trade-off
