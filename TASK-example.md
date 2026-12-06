# TASK.md — Example

Пример заполненного таска для Next.js проекта.

---

## Таск: Вход по email и паролю

**Фаза:** Phase 0

**Статус:** 🔄 В работе

**Stack Gate:** `.docs/stack.md` проверен ГГГГ-ММ-ДД ✅

---

## Scope — что входит

Страница логина с формой email + пароль через Server Action и auth-библиотеку из `.docs/stack.md`.
Rate limit на попытки входа. Редирект гостей с `/dashboard` в `proxy.js` + `requireUser()` в самой странице.

---

## Out of scope — что НЕ входит

- Регистрация (следующий таск)
- OAuth, восстановление пароля, подтверждение email — Phase 1
- Профиль пользователя

---

## Файлы

| Файл | Слой / тип | Что делает |
| ---- | ---------- | ---------- |
| `lib/validations/auth.js` | Zod | `loginSchema`: `z.email()`, пароль 8–128 символов |
| `lib/dal/auth.js` | DAL, `server-only` | `getCurrentUser()` (React `cache`), `requireUser()` |
| `lib/rate-limit.js` | `server-only` | лимит 5 попыток / 15 мин по IP + email (константы в `lib/constants.js`) |
| `actions/auth.js` | Server Actions | `loginAction(prevState, formData)`: rate limit → Zod → вход → `redirect` вне try/catch; `logoutAction` |
| `components/forms/LoginForm.jsx` | Client | `useActionState`, `SubmitButton`, `is-invalid` + `invalid-feedback` |
| `app/(auth)/login/page.jsx` | Server | страница, `metadata`, редирект уже залогиненного |
| `app/(dashboard)/page.jsx` | Server | `await requireUser()` |
| `proxy.js` | Proxy | `matcher: ['/dashboard/:path*']`, редирект без cookie сессии |
| `tests/unit/auth-validation.test.js` | Vitest | граничные случаи `loginSchema` |
| `tests/e2e/auth.spec.js` | Playwright | успешный вход, неверный пароль, редирект гостя |

Новые переменные окружения: `AUTH_SECRET` → `lib/env.js`, `.env.example`.
Новые зависимости: нет (auth-библиотека уже в `stack.md`).

---

## Definition of Done

- [ ] `/login` показывает форму (email, пароль, кнопка) на Bootstrap; label у каждого поля
- [ ] Пустые или невалидные поля → `is-invalid` и текст ошибки под полем; введённый email сохраняется
- [ ] Верные данные → редирект на `/dashboard`
- [ ] Неверные данные → «Неверный email или пароль» (`alert-danger`), без уточнения, что именно неверно
- [ ] 6-я попытка за 15 минут → сообщение о лимите, вход не выполняется
- [ ] Гость на `/dashboard` → редирект на `/login` (и через proxy, и через `requireUser` при отключённом matcher)
- [ ] Кнопка заблокирована во время отправки
- [ ] Корректно на 375px
- [ ] `npm run check` и `npm run test:e2e` проходят
- [ ] Проверить все пункты из `.docs/dod-global.md`
