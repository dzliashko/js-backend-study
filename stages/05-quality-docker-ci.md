# Этап 05. Тесты, Docker, CI, фоновые задачи (недели 15–17)

## Цель
Превратить «работает у меня» в «работает у любого одной командой и проверяется автоматически».

## Неделя 15: тесты
Темы: пирамида тестов, юнит vs интеграционные, тестовая БД, фикстуры, изоляция тестов, `app.inject()` в Fastify (запросы без сети), моки (когда нужны, а когда нет).

Задания:
- Отдельная БД для тестов, миграции перед запуском, очистка между тестами.
- Интеграционные тесты: auth (регистрация, вход, refresh, logout), создание записи (успех, пересечение, прошлое, вне расписания), права доступа.
- Юнит-тесты на расчёт слотов.
- Покрытие: `node --test --experimental-test-coverage`. По документации Node.js сбор покрытия до сих пор помечен как экспериментальный (сам тест-раннер стабилен), так что флаг называется именно так. Цель: ключевая логика покрыта, не гонись за 100 %.
- Файлы тестов называй `*.test.js` и не клади в `test/` вспомогательные файлы без тестов (раннер выполнит их как тесты).

## Неделя 16: Docker
Темы: образ, контейнер, `Dockerfile` (multi-stage), `.dockerignore`, `docker-compose` (api + postgres + тома + healthcheck), переменные окружения в контейнерах.

Задания:
- `Dockerfile` для API: маленький образ, запуск от не-root пользователя. Базовый образ `node` бери той же LTS-линии, что и локально (24 или 26), с явным тегом; список тегов смотри на Docker Hub (страница при проверке не открылась, поэтому тег я не сверял).
- `docker-compose.yml`: `docker compose up` поднимает БД, прогоняет миграции и запускает API.
- Отдельный `docker-compose.dev.yml` для разработки (только БД).

## Неделя 17: CI и фоновые задачи
Темы: GitHub Actions (workflow, jobs, services для PostgreSQL, кэш npm), линтеры, очереди задач.

Задания:
- ESLint + Prettier, скрипты `npm run lint` и `npm run format`.
- Workflow: на каждый push и PR запускаются линтер и тесты с PostgreSQL-сервисом. Значок статуса в README. В официальных примерах сейчас `actions/checkout@v7` и `actions/setup-node@v7`. Заготовка `.github/workflows/ci.yml` (блок `services` я не сверял с документацией, смотри docs.github.com):
  ```yaml
  name: CI
  on: [push, pull_request]
  jobs:
    test:
      runs-on: ubuntu-latest
      services:
        postgres:
          image: postgres:18
          env:
            POSTGRES_PASSWORD: test
            POSTGRES_DB: bookit_test
          ports: ['5432:5432']
          options: >-
            --health-cmd pg_isready
            --health-interval 5s
            --health-timeout 5s
            --health-retries 10
      env:
        DATABASE_URL: postgres://postgres:test@localhost:5432/bookit_test
      steps:
        - uses: actions/checkout@v7
        - uses: actions/setup-node@v7
          with:
            node-version: 24
            cache: npm
        - run: npm ci
        - run: npm run migrate up
        - run: npm run lint
        - run: npm test
  ```
- Фоновая задача «напоминание за 24 часа»: очередь на `pg-boss` (сейчас 12.x, требует Node 22.12+ и PostgreSQL 13+) или собственный воркер с `FOR UPDATE SKIP LOCKED`. Минимальный пример из README `pg-boss`:
  ```js
  import { PgBoss } from 'pg-boss'   // именованный импорт

  const boss = new PgBoss(process.env.DATABASE_URL)
  boss.on('error', console.error)
  await boss.start()

  await boss.createQueue('booking-reminder')          // очередь создаётся до отправки задач
  await boss.send('booking-reminder', { bookingId: 1 })
  await boss.work('booking-reminder', async ([job]) => {   // обработчик получает массив задач
    console.log(job.id, job.data)
  })
  ```
  Старые примеры из интернета (до 10-й версии) могут не работать: очереди теперь создаются явно. Отложенные и повторяющиеся задания в README не описаны, их API смотри на pgboss.io.
- Письма отправляй через SMTP (`nodemailer`, сейчас 10.x), локально через MailHog или просто в лог.
- Защита `main`: merge только при зелёном CI.

## Критерии приёмки
- [ ] `npm test` проходит с нуля на чистой машине (с БД из Docker)
- [ ] `docker compose up` поднимает весь бэкенд
- [ ] CI зелёный, значок в README
- [ ] Напоминания создаются и отправляются, повторной отправки нет
- [ ] Можешь объяснить, зачем нужен multi-stage build и healthcheck
