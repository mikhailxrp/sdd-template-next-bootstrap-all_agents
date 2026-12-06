# Pipeline — < Название проекта >

## Текущий статус
См. `.docs/phases/_status.md` и `.docs/stack.md`

---

## Старт проекта (один раз)

1. Заполнить `.docs/prd.md` и раздел «О проекте» в `AGENTS.md`
2. `.docs/prompts/stack-check.md` (первичная) → подтвердить версии → `.docs/stack.md` заполнен
3. `.docs/prompts/phase-init.md` → Phase 0; первый таск — `.docs/prompts/project-init.md`

---

## Цикл фазы

1. **Stack check на старте фазы** — `phase-init.md` сделает его сам (`npm outdated`, `npm audit`, advisories)
2. Открыть `.docs/phases/_status.md` — какая фаза в работе
3. Нет активного таска → скилл `task-init` (`.docs/prompts/task-init.md`) → подтвердить → `TASK.md`
4. Сказать агенту: «Реализуй задачу из TASK.md. Следуй AGENTS.md»
5. Агент: `npm run check` зелёный + самопроверка по DoD
6. Новая сессия (лучше — другой агент) → скилл `dod-check` → независимая проверка
7. Ручная проверка в браузере (375px, ошибки, гость, чужие данные)
8. Обновить статус таска в `phase-N.md` → коммит
9. Повторить 3–8 для следующего таска
10. Фаза готова → попросить агента создать `phase-N-report.md` → обновить `_status.md`

↑ повторить для следующей фазы

---

## Когда запускать stack-check вне очереди

- Нужна новая зависимость
- Вышел security advisory для next / react / auth / клиента БД
- Пришёл PR от Renovate / Dependabot с major-обновлением

---

## Конец сессии

- Написать в `.docs/dev-log.md`: дата, что сделано, результаты проверок, что следующее
- Закоммитить изменения с понятным сообщением
