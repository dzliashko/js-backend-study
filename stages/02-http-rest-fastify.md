# Этап 02. HTTP, REST, Fastify (недели 6–8)

## Цель
Построить каркас API проекта BookIt: структурированный, документированный, с валидацией и логами.

## Неделя 6: HTTP и REST
Темы: методы и идемпотентность, статус-коды (2xx/3xx/4xx/5xx), заголовки (`Content-Type`, `Authorization`, `Cache-Control`), куки, CORS, JSON, REST-ресурсы и именование, пагинация (limit/offset и курсорная), фильтры, единый формат ошибок.

Задания:
- Поиграй с API через `curl` и REST Client: смотри заголовки (`curl -i`).
- Спроектируй на бумаге (в `docs/api-design.md`) эндпоинты проекта по `PROJECT_SPEC.md`: URL, метод, тело, ответы, ошибки.

## Неделя 7: Fastify
Темы: инициализация, роуты, плагины и инкапсуляция, хуки (`onRequest`, `preHandler`, `onError`), декораторы, **валидация и сериализация через JSON Schema**, `setErrorHandler`, жизненный цикл запроса, `pino`-логи, `@fastify/env` или собственный конфиг из `process.env`.

Задания:
- Установка (сейчас актуальна Fastify 5, требует Node 20+; в проекте `"type": "module"`):
  ```bash
  npm i fastify @fastify/swagger @fastify/swagger-ui @fastify/env
  ```
- Минимальный сервер из официальной документации:
  ```js
  import Fastify from 'fastify'

  const fastify = Fastify({ logger: true })

  fastify.get('/', async () => ({ hello: 'world' }))

  fastify.listen({ port: 3000 }, (err) => {
    if (err) {
      fastify.log.error(err)
      process.exit(1)
    }
  })
  ```
- Перепиши список дел из этапа 01 на Fastify и сравни объём кода.
- Подключи `@fastify/swagger` (регистрируй его **первым**) и `@fastify/swagger-ui`, чтобы схемы попали в документацию. По умолчанию страница открывается на `/documentation`; чтобы было `/docs`, передай `routePrefix: '/docs'`:
  ```js
  await app.register(import('@fastify/swagger'), {
    openapi: { info: { title: 'BookIt API', version: '0.1.0' } }
  })
  await app.register(import('@fastify/swagger-ui'), { routePrefix: '/docs' })
  ```
- Сделай общий обработчик ошибок с форматом `{ error: { code, message } }`.

Заметки по Fastify 5 (из официального руководства по миграции): `listen` принимает только объект (`listen({ port: 3000 })`), схемы для `querystring`, `params` и `body` пиши полностью (`type: 'object'`, `properties`, `required`), а свой логгер передаётся через опцию `loggerInstance`, не `logger`. Старые туториалы под Fastify 3 и 4 часто с этим расходятся.

## Неделя 8: каркас проекта
Структура репозитория:

```
bookit/
  apps/api/         # бэкенд
    src/
      app.js        # сборка Fastify-приложения
      server.js     # запуск
      config.js     # переменные окружения
      plugins/      # db, auth, swagger...
      modules/
        services/   # routes.js, schemas.js, service.js, repository.js
        bookings/
        ...
    test/
  apps/web/         # фронтенд (позже)
  docs/
```

Задания:
- Создай `apps/api`, endpoint `GET /health`, конфиг из env (`.env.example` в Git, `.env` в `.gitignore`).
- Добавь модуль `services` с заглушкой в памяти: `GET/POST/PATCH/DELETE /services` по слоям routes → service → repository.
- Все ответы и входы описаны схемами, Swagger открывается на `/docs`.
- Graceful shutdown (обработка `SIGTERM`).

## Критерии приёмки
- [ ] API стартует командой `npm run dev` (с автоперезапуском через `node --watch`)
- [ ] Swagger-документация показывает все эндпоинты и схемы
- [ ] Невалидный запрос возвращает 400 в едином формате, неизвестный маршрут 404
- [ ] В хендлерах нет бизнес-логики, она в `service.js`
- [ ] У каждого запроса в логах есть request id
- [ ] Можешь объяснить, чем плагин Fastify отличается от middleware Express
