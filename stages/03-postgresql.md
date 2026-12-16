# Этап 03. PostgreSQL (недели 9–12)

## Цель
Заменить заглушки в памяти настоящей базой и реализовать главное бизнес-правило: **нельзя записать двух клиентов на одно время одного сотрудника**.

## Неделя 9: SQL
Темы: `SELECT`, `WHERE`, `ORDER BY`, `LIMIT`, `JOIN` (inner/left), `GROUP BY`/`HAVING`, подзапросы, CTE (`WITH`), оконные функции (`ROW_NUMBER`, `SUM() OVER`), `INSERT/UPDATE/DELETE ... RETURNING`, `NULL`.

Практика (до перехода к коду): pgexercises.com, разделы про Joins, Aggregates, Window functions. Цель: 40+ задач.

Установка: PostgreSQL в Docker (`docker run` или `docker-compose`), подключение из VS Code (SQLTools) и `psql`.

Версия: сейчас поддерживаются PostgreSQL 15–19, последняя это 19 (вышла 19 ноября 2026). Для учёбы бери 18 или 19 и указывай мажорную версию явно, не `latest`. Пример (тег проверь на странице образа `postgres` в Docker Hub):
```bash
docker run --name bookit-db -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=bookit -p 5432:5432 -d postgres:18
```
Для новых мажорных версий образа на странице Docker Hub могут отличаться инструкции по тому с данными, прочитай их перед настройкой `docker-compose`.

## Неделя 10: проектирование схемы и миграции
Темы: типы данных (`timestamptz`, `numeric`, `text`, `uuid`/`bigint`), первичные и внешние ключи, `UNIQUE`, `CHECK`, `NOT NULL`, нормализация, связи 1:N и N:M, `ON DELETE`.

Задания:
- Нарисуй ER-диаграмму по `PROJECT_SPEC.md` (dbdiagram.io или Mermaid в `docs/db.md`).
- Подключи `node-pg-migrate` (сейчас 9.x, требует Node 20.11+). Каждая правка схемы это файл миграции с `up` и `down`.
  ```bash
  npm i pg
  npm i -D node-pg-migrate
  ```
  В `package.json` добавь скрипт `"migrate": "node-pg-migrate"`. Дальше по документации:
  ```bash
  npm run migrate create init-schema     # создаст файл в папке migrations/
  DATABASE_URL=postgres://postgres:dev@localhost:5432/bookit npm run migrate up
  ```
  В проекте с `"type": "module"` миграция это ESM-файл:
  ```js
  export const up = (pgm) => {
    pgm.createTable('users', {
      id: 'id',
      name: { type: 'varchar(1000)', notNull: true },
      createdAt: {
        type: 'timestamp',
        notNull: true,
        default: pgm.func('current_timestamp'),
      },
    })
  }

  export const down = (pgm) => {
    pgm.dropTable('users')
  }
  ```
  В README пакета команда отката (`down`) не описана: проверь `npx node-pg-migrate --help`. Для времени в проекте используй `timestamptz`, как в схеме, а не `timestamp` из примера.
- Напиши миграции для всех таблиц и сиды (`seeds/`) с тестовыми услугами, сотрудниками и расписанием.

## Неделя 11: работа из Node.js
Темы: драйвер `pg`, пул соединений, **параметризованные запросы** (никогда не склеивай SQL строками!), транзакции в `pg` (`BEGIN/COMMIT/ROLLBACK`), обработка ошибок БД (код `23505` для уникальности и т. д.).

Задания:
- Плагин Fastify `db` с пулом, закрытие пула при остановке.
- Репозитории для `services`, `users`, `staff`, `schedules`: чистый SQL.
- Замени заглушки этапа 02 на настоящую БД.

## Неделя 12: запись и защита от пересечений
Темы: индексы (B-tree, составные), `EXPLAIN ANALYZE`, уровни изоляции, блокировки строк (`SELECT ... FOR UPDATE`), **exclusion constraint** с `tstzrange` и расширением `btree_gist`.

Задания:
- Эндпоинт свободных слотов: `GET /staff/:id/slots?date=&serviceId=` (рабочие часы минус записи минус `time_off`).
- `POST /bookings` в транзакции с проверкой всех правил из спецификации.
- Ограничение в БД, которое физически не даёт сохранить пересекающиеся записи. Синтаксис `EXCLUDE USING gist (... WITH оператор)` сверен с документацией PostgreSQL (оператор `&&` проверяет пересечение). Заготовка для миграции (проверь на своей БД; расширение `btree_gist` нужно, чтобы сравнивать обычные колонки через `=` внутри GiST-индекса):
  ```sql
  CREATE EXTENSION IF NOT EXISTS btree_gist;

  ALTER TABLE bookings ADD CONSTRAINT bookings_no_overlap
    EXCLUDE USING gist (
      staff_id WITH =,
      tstzrange(starts_at, ends_at) WITH &&
    )
    WHERE (status IN ('pending', 'confirmed'));
  ```
  Условие `WHERE` нужно, чтобы отменённые записи не блокировали время. В миграции `node-pg-migrate` это `pgm.sql(...)`.
- Тест-«гонка»: 10 параллельных запросов на один слот, успешным должен быть ровно один.
- Добавь индексы под реальные запросы и покажи `EXPLAIN ANALYZE` до и после в `docs/performance.md`.
- Отчёт `GET /reports/summary`: записи и выручка по услугам и сотрудникам (агрегаты, `GROUP BY`).

## Критерии приёмки
- [ ] Вся схема создаётся с нуля командой миграций
- [ ] Нет ни одного запроса со склейкой пользовательских данных в SQL
- [ ] Двойная запись на одно время невозможна даже при параллельных запросах
- [ ] Можешь объяснить, что такое транзакция, и почему здесь нужна
- [ ] Есть `docs/db.md` с ER-диаграммой и `docs/performance.md`
