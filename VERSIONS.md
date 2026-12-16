# Версии и команды установки

Сверено с документацией и реестром пакетов **2 декабря 2026**. Версии меняются, поэтому перед установкой проверяй сам:

```bash
npm view fastify version          # последняя версия
npm view fastify engines          # требования к Node.js
npm view fastify peerDependencies # требования к другим пакетам
```

Ставь пакеты без номера версии (`npm i fastify`): npm возьмёт последнюю, а точные версии зафиксирует `package-lock.json`. Его всегда коммить.

## Платформа

| Что | Версия | Заметки |
|---|---|---|
| Node.js | LTS-линии **v26 (Lithium)**, **v24 (Krypton)**, **v22 (Jod)** | Ставь последнюю LTS: `fnm install --lts`. Ветка v27 пока Alpha, не используй |
| PostgreSQL | поддерживаются 19, 18, 17, 16, 15; последняя **19** (выпущена 19.11.2026) | Для учёбы бери 18 или 19 и фиксируй мажорную версию в Docker, а не `latest` |

Минимальные версии Node.js у пакетов проекта: Fastify 5 требует Node 20+, Vite 8 требует 20.19+ или 22.12+, `pg-boss` 12 требует 22.12+, `react-router` 8 требует 22.22+, `argon2` по README работает на Node 22+. **Любая актуальная LTS (24 или 26) подходит под всё сразу.**

## Бэкенд

| Пакет | Версия на 02.12.2026 | Для чего |
|---|---|---|
| `fastify` | 5.12.x | Фреймворк |
| `@fastify/swagger` | 9.9.x | Генерация OpenAPI |
| `@fastify/swagger-ui` | 6.1.x | Страница документации |
| `@fastify/cors` | 11.4.x | CORS |
| `@fastify/helmet` | 13.2.x | Заголовки безопасности |
| `@fastify/rate-limit` | 11.3.x | Ограничение частоты запросов |
| `@fastify/cookie` | 11.1.x | Куки |
| `@fastify/jwt` | 10.2.x | JWT (поддержка Fastify 5 есть с v9) |
| `@fastify/env` | 7.0.x | Проверка переменных окружения |
| `pg` | 8.23.x | Драйвер PostgreSQL |
| `node-pg-migrate` | 9.0.x | Миграции |
| `argon2` | 0.45.x | Хеширование паролей |
| `pg-boss` | 12.38.x | Очередь задач на PostgreSQL |
| `nodemailer` | 10.2.x | Отправка писем |

## Фронтенд

| Пакет | Версия | Заметки |
|---|---|---|
| `vite` | 8.4.x | Шаблон `react` это JavaScript, `react-ts` это TypeScript |
| `react` | 19.3.x | |
| `@tanstack/react-query` | 5.108.x | Работает с React 18 и 19 |
| `react-router` | 8.5.x | Требует Node 22.22+ и React 19.2.7+ |

## CI

В официальных примерах сейчас `actions/checkout@v7` и `actions/setup-node@v7`.

## Команды установки по этапам

**Этап 00 (fnm и Node.js):**
```bash
sudo apt update && sudo apt install -y curl unzip
curl -fsSL https://fnm.vercel.app/install | bash
# добавь в ~/.bashrc, затем перезапусти терминал:
eval "$(fnm env --use-on-cd --shell bash)"
fnm install --lts
fnm list              # увидишь номер установленной версии
fnm default <ВЕРСИЯ>  # подставь номер из списка
node -v
```

**Этап 02:**
```bash
npm i fastify @fastify/swagger @fastify/swagger-ui @fastify/env
```

**Этап 03:**
```bash
npm i pg
npm i -D node-pg-migrate
```

**Этап 04:**
```bash
npm i argon2 @fastify/jwt @fastify/cookie @fastify/cors @fastify/helmet @fastify/rate-limit
```

**Этап 05:**
```bash
npm i pg-boss nodemailer
npm i -D eslint prettier
```

**Этап 06 (из папки `apps`):**
```bash
npm create vite@latest web -- --template react
cd web && npm i
npm i @tanstack/react-query react-router
```

## Что не удалось проверить

Честный список, чтобы ты знал, где смотреть сам:

- **Теги Docker-образов** (`node`, `postgres`): страница Docker Hub не открылась. Тег выбирай по hub.docker.com, мажорную версию указывай явно.
- **Команда `down` в `node-pg-migrate`**: в README её нет. Проверь `npx node-pg-migrate --help`.
- **Планировщик в `pg-boss`** (повторяющиеся задания): в README его нет, смотри документацию на pgboss.io.
- **Certbot, nginx и настройка VPS** (этап 07): не сверялись. Бери инструкции на certbot.eff.org и docs.docker.com.
- **`@fastify/env` в ESM**: в документации пример на `require`, подключи через `import` по аналогии.
- **`argon2`**: в `package.json` указан Node 16.17+, в README Node 22+. На LTS 24 или 26 проблем быть не должно.
- Страницы README у `@fastify/cors` и `@fastify/helmet` открылись устаревшими, поэтому для них я опирался только на номера версий из реестра. Параметры (`origin`, `credentials`) сверь с актуальным README на GitHub.
