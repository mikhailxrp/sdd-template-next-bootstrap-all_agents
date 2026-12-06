# CLAUDE.md

Все правила проекта — общие для Claude Code, Codex и Antigravity — находятся в `AGENTS.md`:

@AGENTS.md

---

## Особенности Claude Code

- Правила из `.claude/rules/*.md` подгружаются автоматически по полю `paths` — читать их вручную не нужно.
- Процедуры доступны как скиллы: `/stack-check`, `/project-init`, `/phase-init`, `/task-init`, `/dod-check`.
- `/dod-check` запускай в чистой сессии (`/clear`), чтобы ревьюер не проверял собственный код.
- Документация библиотек — через Context7 MCP с версией из `.docs/stack.md`.
- Не редактируй `CLAUDE.md`, чтобы поменять общие правила: правь `AGENTS.md` или `.claude/rules/`, затем `npm run agents:sync`.
