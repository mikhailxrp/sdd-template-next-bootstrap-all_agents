# Phase N — < Название фазы >

## Цель
< Одно предложение: что пользователь сможет делать после этой фазы >

## Статус
⏳ Ожидает

## Stack check на старте фазы
- Дата: < ГГГГ-ММ-ДД > · результат: < без изменений / обновлены patch: … / major вынесен в таск N >
- `npm audit --omit=dev`: < 0 high/critical >

## Таски

| # | Название | Статус |
|---|----------|--------|
| 1 | < Название таска > | ⏳ Ожидает |
| 2 | < Название таска > | ⏳ Ожидает |

## Новое в фазе
- **Server Actions / Route Handlers:** < `loginAction` — гость, rate limit; … >
- **Зависимости:** < нет / пакет — подтверждено ГГГГ-ММ-ДД >
- **Переменные окружения:** < нет / `X` — в `lib/env.js` и `.env.example` >
- **E2E-сценарии:** < логин, редирект гостя, чужая запись недоступна >

---

## Таск 1 — < Название (пример: вход по email и паролю) >

**Статус:** ⏳ Ожидает

**Цель таска:**
< Что должно работать после этого таска >

**Что нужно создать/изменить:**
- `lib/validations/auth.js` — Zod-схема `loginSchema` (email, password)
- `lib/dal/auth.js` — `getCurrentUser`, `requireUser` (`server-only`)
- `actions/auth.js` — `loginAction`, `logoutAction`: Zod → auth-библиотека → rate limit
- `components/forms/LoginForm.jsx` — Client, `useActionState`, Bootstrap form classes
- `app/(auth)/login/page.jsx` — Server, страница логина, `metadata`
- `proxy.js` — редирект гостей с `/dashboard/*`
- `tests/e2e/auth.spec.js` — логин, неверный пароль, редирект гостя

**Definition of Done:**
- [ ] < проверяемый критерий >
- [ ] Негативные сценарии: < невалидный ввод / гость / чужая запись >
- [ ] `npm run check` проходит
- [ ] Проверить `.docs/dod-global.md`

---

## Таск 2 — < Название >

**Статус:** ⏳ Ожидает

**Цель таска:**
< Что должно работать после этого таска >

**Что нужно создать/изменить:**
- `app/(dashboard)/layout.jsx` — Server, общий layout кабинета (не защита!)
- `app/(dashboard)/page.jsx` — Server, `await requireUser()`, данные через DAL
- `app/(dashboard)/loading.jsx`, `app/(dashboard)/error.jsx`
- `components/layout/Sidebar.jsx` — Server, Bootstrap nav

**Definition of Done:**
- [ ] < проверяемый критерий >
- [ ] `npm run check` проходит
- [ ] Проверить `.docs/dod-global.md`
