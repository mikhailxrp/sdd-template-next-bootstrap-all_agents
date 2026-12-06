# AGENTS.md — Project Rules

Единые правила проекта для всех AI-агентов: **Claude Code, OpenAI Codex, Google Antigravity** и любых других, которые читают `AGENTS.md`.
Это «конституция» проекта: короткие обязательные правила. Детали — в файлах правил (см. «Правила по типам файлов»).

---

## О проекте

< Название проекта > — < краткое описание в 2-3 предложения: что это, для кого, деплой >

---

## 🚦 Stack Gate — проверка стека (обязательна)

**Код не пишется, пока стек не проверен и не подтверждён пользователем.**

Остановись и выполни процедуру `.docs/prompts/stack-check.md` (скилл `stack-check`), если:

1. `.docs/stack.md` не заполнен (версии `< не проверено >`), **или**
2. дата последней проверки в `.docs/stack.md` раньше старта текущей фазы, **или**
3. нужно добавить новую зависимость или обновить существующую.

Правила:

- **Версии никогда не берутся из памяти** модели — только из npm registry, официальных release notes и security advisories на момент проверки, с указанием источника.
- Выбираем **последнюю стабильную** версию с **последним патчем безопасности** (не canary / beta / rc). Критерии — в `stack-check.md`.
- Устанавливаем только **точные версии** из `.docs/stack.md` (`npm install next@16.x.y`, без `^` и `~`).
- Если major-версия в `.docs/stack.md` отличается от той, под которую написаны правила (Next.js 16, React 19, Bootstrap 5, Zod 4), сначала прочитай upgrade guide и заполни раздел «Расхождения с правилами» в `.docs/stack.md`. **Этот раздел важнее правил.**
- **Нет доступа к сети** (например, sandbox Codex без network access)? Не подставляй версии по памяти. Остановись и попроси пользователя разрешить сеть или выполнить команды самому и прислать вывод.

---

## Правила по типам файлов — читать перед правкой

Файлы правил лежат в `.claude/rules/` — это **единственный источник**. Копии для других агентов генерируются скриптом `scripts/sync-agent-config.mjs`.

- **Claude Code** и **Antigravity** подгружают нужные правила автоматически (`.claude/rules/` и `.agents/rules/`).
- **Codex и любой агент без автоподгрузки:** перед созданием или правкой файла **прочитай** соответствующие правила из таблицы. Это обязательно, а не рекомендация.

| Если работаешь с…                                                        | Прочитай                                    |
| ------------------------------------------------------------------------ | ------------------------------------------- |
| любым кодом                                                              | `.claude/rules/general.md`                  |
| `package.json`, установкой или обновлением пакетов                       | `.claude/rules/dependencies.md`             |
| `app/**`, `components/**`, `lib/**`, `hooks/**`, `actions/**`, `proxy.js`, `instrumentation.js`, `next.config.*` | `.claude/rules/nextjs.md`                   |
| `*.jsx`, `hooks/**`                                                      | `.claude/rules/react.md`                    |
| `*.jsx`, `styles/**`                                                     | `.claude/rules/bootstrap.md`                |
| `app/**`, `actions/**`, `lib/**`, `proxy.js`, `next.config.*`, `.env.example` | `.claude/rules/security.md`             |
| `tests/**`, `lib/**`, конфигами Vitest / Playwright                      | `.claude/rules/testing.md`                  |

---

## Процедуры (скиллы)

Процедуры описаны в `.docs/prompts/` и доступны во всех агентах как скиллы с теми же именами.

| Процедура      | Файл                              | Claude Code       | Codex             | Antigravity       |
| -------------- | --------------------------------- | ----------------- | ----------------- | ----------------- |
| Проверка стека | `.docs/prompts/stack-check.md`    | `/stack-check`    | `$stack-check`    | `/stack-check`    |
| Инициализация  | `.docs/prompts/project-init.md`   | `/project-init`   | `$project-init`   | `/project-init`   |
| Новая фаза     | `.docs/prompts/phase-init.md`     | `/phase-init`     | `$phase-init`     | `/phase-init`     |
| Новый таск     | `.docs/prompts/task-init.md`      | `/task-init`      | `$task-init`      | `/task-init`      |
| Проверка DoD   | `.docs/prompts/dod-check.md`      | `/dod-check`      | `$dod-check`      | `/dod-check`      |

Если скиллы недоступны — открой файл процедуры и выполни часть после первой линии `---`.

---

## Документация

| Тема                          | Файл                       |
| ----------------------------- | -------------------------- |
| Обзор продукта + фичи         | `.docs/prd.md`             |
| **Версии и решения по стеку** | `.docs/stack.md`           |
| Схема БД                      | `.docs/database.md`        |
| Текущая фаза                  | `.docs/phases/phase-N.md`  |
| Текущий таск                  | `TASK.md`                  |
| Definition of Done            | `.docs/dod-global.md`      |
| Журнал сессий                 | `.docs/dev-log.md`         |

---

## Tech Stack

Слои фиксированы шаблоном. **Конкретные версии — только в `.docs/stack.md`.**

| Слой          | Технология                                            | Комментарий                              |
| ------------- | ----------------------------------------------------- | ---------------------------------------- |
| Runtime       | Node.js Active LTS                                    | версия в `.nvmrc` и `engines`            |
| Framework     | Next.js (App Router)                                  | правила написаны под 16.x                |
| UI            | React 19 + React Compiler                             | ручная мемоизация не нужна               |
| Language      | JavaScript (ES2022+), JSDoc                           | без TypeScript                           |
| Styling       | Bootstrap 5 + Bootstrap Icons                         | без Tailwind и CSS-in-JS                 |
| Validation    | Zod (общие схемы клиент/сервер) + HTML5               | react-hook-form — опционально            |
| Database      | < выбирается в PRD >                                  | доступ только через `lib/dal/`           |
| Auth          | < выбирается в PRD >                                  | готовая библиотека, не своя криптография |
| Testing       | Vitest (unit) + Playwright (E2E)                      | см. `.claude/rules/testing.md`           |
| Quality       | ESLint (flat config, `eslint-config-next`) + Prettier | `next lint` удалён в Next 16             |

**Не используем — никогда:** TypeScript, Tailwind, CSS-in-JS, jQuery, class components, Pages Router, самописную криптографию паролей и сессий.

---

## Архитектура

```
app/
├── (auth)/login/page.jsx       → публичные страницы авторизации
├── (dashboard)/                → защищённая зона
│   ├── layout.jsx
│   ├── page.jsx
│   ├── loading.jsx
│   └── error.jsx
├── api/<route>/route.js        → только для внешних клиентов / webhooks
├── layout.jsx                  → root layout (Bootstrap CSS, BootstrapClient)
├── page.jsx
├── error.jsx                   → error boundary сегмента
├── global-error.jsx            → ошибка в root layout (свои <html>/<body>)
└── not-found.jsx

actions/                        → Server Actions ('use server'), тонкий слой
components/
├── ui/                         → атомарные (Button.jsx, Badge.jsx)
├── forms/                      → формы (LoginForm.jsx)
├── layout/                     → Header, Footer, Sidebar, BootstrapClient
└── features/                   → фиче-специфичные
lib/
├── dal/                        → Data Access Layer: 'server-only', auth + права + запросы к БД
├── validations/                → Zod-схемы (общие для клиента и сервера)
├── db.js                       → клиент БД ('server-only')
├── auth.js                     → конфигурация auth-библиотеки ('server-only')
├── env.js                      → валидация переменных окружения
├── logger.js                   → серверный логгер
├── constants.js                → константы, сообщения об ошибках, ActionResult
└── utils.js                    → чистые функции
hooks/                          → кастомные хуки (useSomething.js)
styles/custom.css               → кастомные стили поверх Bootstrap
tests/unit/, tests/e2e/
scripts/sync-agent-config.mjs   → синхронизация правил и скиллов между агентами
proxy.js                        → быстрые редиректы, CSP (не единственная защита!)
instrumentation.js              → onRequestError → логгер / Sentry
```

**Именование:** компоненты — `PascalCase.jsx`; хуки — `useCamelCase.js`; остальное — `camelCase.js` / `kebab-case` для маршрутов. Алиас импорта `@/` настроен в `jsconfig.json`.

---

## Ключевые правила (кратко — детали в файлах правил)

1. **Server Component по умолчанию.** `'use client'` — только для интерактивности, на самом нижнем возможном уровне дерева.
2. **Мутации — через Server Actions**, API routes — только для внешних клиентов и webhooks.
3. **Каждый Server Action и Route Handler — публичный endpoint.** Внутри: аутентификация → авторизация (владение ресурсом) → Zod-валидация → вызов DAL → `revalidate*`. Проверка в `proxy.js` или layout — **не защита**.
4. **К БД обращается только `lib/dal/*`** (с `import 'server-only'`). Компоненты и actions не импортируют `lib/db.js` напрямую.
5. **Наружу отдаём DTO**, а не сырые записи БД: только поля, нужные UI.
6. **Единый контракт Server Action:** `{ success: true, data? }` | `{ success: false, error, fieldErrors? }`. Ожидаемые ошибки возвращаются, неожиданные — логируются, пользователь видит дружелюбный текст.
7. **Секреты** — только в env, валидируются в `lib/env.js`; на клиент — только `NEXT_PUBLIC_*`.
8. **Bootstrap-классы вместо inline-стилей**, mobile-first, доступность (семантика, `label`, `aria-*`).
9. **Ошибки не глотаются молча:** try/catch + логгер + fallback UI.

---

## API библиотек — не по памяти

API Next.js меняется между major-версиями. Не угадывай: async `params` / `searchParams` / `cookies()` / `headers()`, `proxy.js`, `revalidateTag(tag, profile)`, `updateTag`, `'use cache'` / `cacheComponents`.

Источники по приоритету:

1. `node_modules/next/dist/docs/` — документация установленной версии
2. Context7 MCP (`/vercel/next.js`, `/twbs/bootstrap`, `/colinhacks/zod` …) с версией из `.docs/stack.md`, если подключён в твоём окружении
3. Официальная документация и upgrade guide на сайте проекта

То же для Bootstrap, Zod, auth-библиотеки и клиента БД. Если не удалось проверить — скажи об этом пользователю, а не угадывай.

---

## Команды

```bash
npm run dev          # dev-сервер
npm run build        # production build
npm run lint         # eslint .
npm run format       # prettier --write .
npm run test         # vitest run
npm run test:e2e     # playwright test
npm run check        # agents:check + lint + format:check + test + build — перед каждым «готово»
npm run agents:sync  # пересоздать правила и скиллы для Codex / Antigravity / Claude
npm audit --omit=dev # уязвимости production-зависимостей
```

Скрипты создаются в `.docs/prompts/project-init.md`. До инициализации проекта синхронизация запускается напрямую: `node scripts/sync-agent-config.mjs`.

---

## Правила работы агента

- Перед задачей: Stack Gate → `TASK.md` → `phase-N.md` → правила для файлов, которые будешь трогать.
- Сначала анализ → план → список файлов → **подтверждение пользователя** → код.
- Работать только в scope текущего таска. Не рефакторить попутно, не трогать файлы вне scope.
- Не добавлять зависимости без процедуры из `.claude/rules/dependencies.md`.
- Не выдумывать API: если не уверен — документация установленной версии.
- Перед словом «готово»: `npm run check` проходит, DoD из `TASK.md` и `.docs/dod-global.md` пройден. Если что-то не проверено (нет сети, нельзя запустить браузер) — так и сказать.
- Не отключать линтер, тесты, валидацию или security-правила, чтобы «прошло».
- Всегда JavaScript (`.js` / `.jsx`), никогда TypeScript.

### Изменение правил

- Правила для всех агентов меняются **только** в `AGENTS.md`, `.claude/rules/*.md` и `.docs/prompts/*.md`.
- Файлы в `.agents/rules/`, `.agents/skills/`, `.claude/skills/` — **сгенерированные**: не редактируй их, а запусти `npm run agents:sync`.
- `CLAUDE.md` содержит только импорт этого файла и особенности Claude Code.
