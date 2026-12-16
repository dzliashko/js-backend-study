# Этап 00. Окружение (неделя 1)

## Цель
Рабочая среда, в которой можно писать и версионировать код без трения.

## Задания

1. **WSL2 и Ubuntu.** Проверь: `wsl --version` в PowerShell и `lsb_release -a` внутри Ubuntu. Проект храни **внутри файловой системы WSL** (`~/`), а не в `/mnt/c/`: так быстрее.
2. **Node.js LTS через менеджер версий** `fnm` (команды ниже сверены с документацией fnm). Нужны `curl` и `unzip`.
   ```bash
   curl -fsSL https://fnm.vercel.app/install | bash
   # добавь в ~/.bashrc и перезапусти терминал:
   eval "$(fnm env --use-on-cd --shell bash)"
   fnm install --lts      # ставит последнюю LTS (сейчас это линия v26, v24 тоже LTS)
   fnm list               # найди номер версии
   fnm default <ВЕРСИЯ>   # сделать версией по умолчанию
   ```
   Проверь `node -v` и `npm -v`. Подходит любая актуальная LTS (24 или 26): все пакеты проекта на ней работают. Таблица версий в `VERSIONS.md`.
3. **Git.** Задай `user.name` и `user.email`. Настрой SSH-ключ для GitHub.
4. **Репозиторий** `bookit` на GitHub: README, `.gitignore` (Node), лицензия MIT.
5. **VS Code из WSL:** `code .`. Поставь расширения из README.
6. **Терминал:** потренируйся с `cd`, `ls`, `cat`, `grep`, `curl`, `|`, `>`, переменными окружения (`export`, `.env`).
7. **Hello world:** `npm init -y`, файл `index.js`, запуск `node index.js`, первый коммит и push.

## Критерии приёмки
- [ ] `node -v` показывает LTS, `git -v` работает
- [ ] Репозиторий на GitHub, есть первый коммит из WSL
- [ ] Можешь объяснить, чем `npm` отличается от `node` и что такое `package.json`
- [ ] `curl https://example.com` отрабатывает из терминала

## Конспект (напиши в `notes/00-setup.md`)
- Что такое PATH и переменные окружения?
- Что такое `.gitignore` и почему `node_modules` туда попадает?
