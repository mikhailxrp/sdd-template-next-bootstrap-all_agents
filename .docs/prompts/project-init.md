# Промпт: Инициализация проекта

Запускай **один раз**, после того как `stack-check.md` пройден и `.docs/stack.md` подтверждён.
Обычно это первый таск Phase 0.

Запусти скилл `project-init` (Claude Code и Antigravity: `/project-init`, Codex: `$project-init`) или скопируй текст ниже в чат агента.

---

Инициализируй Next.js-проект по зафиксированному стеку.

Прочитай:

- `AGENTS.md`
- `.docs/stack.md` — **только эти версии**
- `.docs/prd.md` — БД, auth, деплой
- `.claude/rules/dependencies.md`, `.claude/rules/security.md`, `.claude/rules/bootstrap.md`, `.claude/rules/testing.md`

Если в `.docs/stack.md` есть `< не проверено >` — остановись и попроси запустить `stack-check.md`.

Сначала покажи план (команды + список файлов), **дождись подтверждения**, затем выполняй.

## 1. Каркас

- `npx create-next-app@<версия next из stack.md>` с опциями: JavaScript (без TypeScript), App Router, без Tailwind, ESLint — да, без `src/`, алиас `@/*`. Точные флаги CLI сверь с `npx create-next-app@<версия> --help`, не по памяти.
- Шаблон лежит в той же папке: не перезаписывай `AGENTS.md`, `CLAUDE.md`, `.docs/`, `.claude/`, `.agents/`, `scripts/`, `TASK*.md`. Если CLI требует пустую папку, создай проект во временной папке и перенеси файлы.
- Если `create-next-app` сгенерировал свои `AGENTS.md` / `CLAUDE.md` (новые версии Next.js так делают — с подсказкой читать `node_modules/next/dist/docs/`), **не заменяй ими файлы шаблона**: покажи пользователю их содержимое и перенеси полезные указания в `AGENTS.md`.
- Приведи версии `next`, `react`, `react-dom`, `eslint-config-next` в соответствие со `stack.md`.

## 2. Фиксация окружения

- `.nvmrc` — мажор Node из `stack.md`.
- `package.json` → `"engines": { "node": ">=<версия из stack.md>" }`, `"private": true`.
- `.npmrc`:
  ```
  save-exact=true
  engine-strict=true
  ```
- В `package.json` все версии точные (без `^` / `~`). `package-lock.json` коммитится.

## 3. Зависимости — точные версии из stack.md

```bash
npm install bootstrap@<v> bootstrap-icons@<v> zod@<v> server-only@<v> <БД>@<v> <auth>@<v>
npm install -D babel-plugin-react-compiler@<v> prettier@<v> vitest@<v> @playwright/test@<v>
npx playwright install --with-deps chromium
```

## 4. Скрипты package.json

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "agents:sync": "node scripts/sync-agent-config.mjs",
    "agents:check": "node scripts/sync-agent-config.mjs --check",
    "check": "npm run agents:check && npm run lint && npm run format:check && npm run test && npm run build"
  }
}
```

## 5. Конфигурация

- `eslint.config.mjs` — flat config с `eslint-config-next/core-web-vitals` (форму сверь с документацией установленной версии).
- `.prettierrc` + `.prettierignore` (`.next`, `node_modules`, `playwright-report`, `test-results`, а также сгенерированные `.agents/` и `.claude/skills/` — их формат задаёт скрипт синхронизации).
- `jsconfig.json` — `"paths": { "@/*": ["./*"] }`.
- `next.config.mjs`:
  - `reactCompiler: true` (если выбран в stack.md);
  - `cacheComponents` — по решению из stack.md;
  - `poweredByHeader: false`;
  - `headers()` с базовыми заголовками безопасности из `.claude/rules/security.md`.
- `vitest.config.mjs` — окружение `node`, алиас `@`, `include: ['tests/unit/**/*.test.js']`.
- `playwright.config.mjs` — `testDir: 'tests/e2e'`, `webServer` с `npm run build && npm run start`, `baseURL`.

## 6. Базовые файлы

- `lib/env.js` — Zod-валидация `process.env` с `import 'server-only'` (см. security.md). Приложение падает на старте, если переменных не хватает.
- `.env.example` — все переменные без значений. `.env*.local` есть в `.gitignore`.
- `lib/logger.js` — серверный логгер по решению из stack.md (с `import 'server-only'`).
- `lib/constants.js` — `ERROR_MESSAGES`, лимиты, имена маршрутов.
- `lib/db.js` — клиент БД (`import 'server-only'`, синглтон для dev hot reload — по документации клиента).
- `lib/dal/` — пустая папка с `auth.js` (`getCurrentUser`, `requireUser`) по шаблону из nextjs.md.
- `app/layout.jsx` — Bootstrap CSS, Icons, `styles/custom.css`, `<BootstrapClient />`, `lang`, metadata.
- `components/layout/BootstrapClient.jsx` — подключение Bootstrap JS (см. bootstrap.md).
- `app/error.jsx`, `app/global-error.jsx`, `app/not-found.jsx`, `app/loading.jsx`.
- `instrumentation.js` — `onRequestError` → логгер (сверь API с документацией версии).
- `proxy.js` — `matcher` на защищённые маршруты (и CSP, если выбран nonce-вариант).

## 7. CI и обновления

- `.github/workflows/ci.yml`: `actions/setup-node` с `node-version-file: .nvmrc` и `cache: npm` → `npm ci` → `npm run agents:check` → `npm run lint` → `npm run format:check` → `npm run test` → `npm run build` → `npm audit --omit=dev --audit-level=high`. E2E — отдельный job.
- `renovate.json` или `.github/dependabot.yml` — по решению из stack.md: patch группируются, major — отдельные PR.

## 8. Проверка

- `npm run check` — зелёный.
- `npm audit --omit=dev` — 0 high/critical.
- `npm run dev` → главная открывается, Bootstrap применился, в консоли нет ошибок.
- Запиши результат в `.docs/dev-log.md`.
