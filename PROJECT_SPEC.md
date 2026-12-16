# Проект: сервис онлайн-записи (BookIt)

Универсальный сервис бронирования для малого бизнеса: салон, автосервис, клиника, репетитор. Клиент выбирает услугу, сотрудника и время, админ управляет расписанием.

## Роли

- **client**: регистрируется, записывается, отменяет свои записи.
- **staff**: видит своё расписание, отмечает визит выполненным.
- **admin**: управляет услугами, сотрудниками, расписанием, видит все записи и отчёты.

## Сущности (черновик схемы)

- `users` (id, email, password_hash, name, phone, role, created_at)
- `services` (id, name, description, duration_min, price, is_active)
- `staff_services` (staff_id, service_id): кто какую услугу оказывает
- `work_schedules` (id, staff_id, weekday, start_time, end_time)
- `time_off` (id, staff_id, starts_at, ends_at, reason): отпуска и выходные
- `bookings` (id, client_id, staff_id, service_id, starts_at, ends_at, status, created_at)
- `refresh_tokens` (id, user_id, token_hash, expires_at, revoked_at)
- `notifications` (id, booking_id, type, send_at, sent_at)

Статусы записи: `pending` → `confirmed` → `completed` / `cancelled` / `no_show`.

## Ключевые бизнес-правила

1. Запись не может пересекаться с другой записью того же сотрудника (проверка на уровне БД, например exclusion constraint, плюс проверка в коде).
2. Запись возможна только в рабочие часы сотрудника и вне `time_off`.
3. Длительность записи берётся из услуги.
4. Клиент может отменить запись не позднее чем за N часов (настройка).
5. За 24 часа до визита клиенту уходит напоминание (фоновая задача).
6. Нельзя записаться в прошлое.

## API (черновик)

**Auth:** `POST /auth/register`, `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`

**Каталог:** `GET /services`, `GET /staff?serviceId=`, `GET /staff/:id/slots?date=&serviceId=` (свободные слоты)

**Записи:** `POST /bookings`, `GET /bookings/my`, `PATCH /bookings/:id/cancel`, `GET /bookings` (admin/staff, фильтры и пагинация), `PATCH /bookings/:id/status`

**Админ:** CRUD для `/services`, `/staff`, `/schedules`, `/time-off`; `GET /reports/summary?from=&to=` (записи, выручка по услугам и сотрудникам)

**Служебное:** `GET /health`, `GET /docs` (Swagger)

## Нефункциональные требования

- Валидация всех входных данных через JSON Schema.
- Единый формат ошибок: `{ "error": { "code": "...", "message": "..." } }`.
- Пагинация и фильтры в списках.
- Логи через pino, у каждого запроса есть request id.
- Конфигурация только через переменные окружения.
- Покрытие тестами: бизнес-правила записи, авторизация, основные эндпоинты.
- Запуск одной командой: `docker compose up`.

## Фронтенд (минимум)

- Вход / регистрация
- Выбор услуги → сотрудника → даты → свободного слота
- Личный кабинет: мои записи, отмена
- Админ-панель: список записей, управление услугами и расписанием

## Что войдёт в README

Описание, скриншоты, схема архитектуры, диаграмма БД, команды запуска, ссылка на демо, раздел «Технические решения» (почему транзакции, почему Fastify, как защищено от двойной записи).
