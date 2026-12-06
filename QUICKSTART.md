# Quick Start — Next.js SDD Template

## 6 шагов до первого таска

### 1️⃣ Скопировать шаблон в папку проекта
```bash
cp -r nextjs-sdd-docs-js-bootstrap/. /path/to/your-project/
```
Next.js-проект создавать заранее **не нужно**: агент создаст его на шаге 5 с проверенными версиями.

### 2️⃣ Заполнить PRD
Открой `.docs/prd.md`, заполни:
- [ ] Название, описание, деплой, нагрузка, персональные данные
- [ ] БД, auth, способы входа, опции (email, файлы, мониторинг)
- [ ] Роли и права
- [ ] Страницы, мутации, внешние API
- [ ] Функциональные и нефункциональные требования
- [ ] Черновик схемы БД, роадмап

### 3️⃣ Обновить AGENTS.md
В разделе «О проекте»: название, краткое описание, деплой.

### 4️⃣ Проверить стек
1. Скопируй промпт из `.docs/prompts/stack-check.md` (режим: первичная)
2. Агент проверит npm registry, Node LTS, security advisories и покажет таблицу версий
3. Проверь и подтверди → агент заполнит `.docs/stack.md`

### 5️⃣ Создать Phase 0
1. Промпт из `.docs/prompts/phase-init.md` → подтверди план → `.docs/phases/phase-0.md`
2. Первый таск Phase 0 — инициализация по `.docs/prompts/project-init.md`

### 6️⃣ Создать первый таск
1. Промпт из `.docs/prompts/task-init.md` (замени `phase-N` на `phase-0`)
2. Подтверди → агент создаст `TASK.md`
3. Скажи: **«Реализуй задачу из TASK.md. Следуй AGENTS.md»**

---

## Дальше — цикл

```
[stack check на старте фазы] → task-init → TASK.md → «Реализуй» → npm run check
→ новая сессия + dod-check → ручная проверка → статусы → dev-log → коммит
```

Фаза готова → `phase-N-report.md` → следующая фаза (снова со stack check).

---

## Полезные команды

```bash
npm run dev          # dev-сервер
npm run check        # lint + format + unit-тесты + build
npm run test:e2e     # Playwright
npm outdated         # что устарело
npm audit --omit=dev # уязвимости production-зависимостей
```

---

## Где что лежит

| Файл | Зачем |
|------|-------|
| `AGENTS.md` | Конституция проекта + Stack Gate — читают Claude Code (через `CLAUDE.md`), Codex, Antigravity |
| `CLAUDE.md` | Импорт `AGENTS.md` + особенности Claude Code |
| `scripts/sync-agent-config.mjs` | Генерирует правила и скиллы для всех агентов |
| `.docs/stack.md` | Проверенные версии и решения по стеку |
| `.docs/prd.md` | Что строим, роли, роадмап |
| `TASK.md` | Текущая задача |
| `.docs/dod-global.md` | Критерии готовности |
| `.docs/dev-log.md` | Журнал сессий |
| `.docs/phases/` | Планы фаз и статусы |
| `.docs/prompts/` | stack-check, project-init, phase-init, task-init, dod-check |
| `.claude/rules/` | Правила кода: general, nextjs, react, bootstrap, security, dependencies, testing |

---

## Если что-то пошло не так

**Агент начинает писать код без проверки стека?**
→ «Stack Gate закрыт — сначала stack-check.md»

**Агент называет версии «по памяти»?**
→ «Покажи источник: вывод `npm view` или ссылку на advisory»

**DoD не проходит?**
→ Таск не готов. Исправь, проверь заново.

**Агент выходит за scope?**
→ «Работай только в рамках TASK.md, не трогай файлы вне scope»

**Непонятно, что делать дальше?**
→ Открой `current-pipeline.md`
