# Golf Counter — Telegram Mini App

Минимальное mini app для подсчёта ударов в гольфе на двух игроков.

- Один файл `index.html`, без сборки
- Два счётчика, кнопки `+1` / `−1`, сброс с подтверждением
- Имена игроков редактируемые
- Состояние сохраняется в `localStorage`
- Подстраивается под тему Telegram, поддерживает haptic feedback

## Запуск локально

Открыть `index.html` в браузере. Вне Telegram работает как обычная веб-страница (без вибраций и подстройки темы).

## Деплой на GitHub Pages

1. Создать публичный репозиторий на GitHub и запушить туда содержимое этой папки:
   ```
   git remote add origin https://github.com/<USERNAME>/<REPO>.git
   git add .
   git commit -m "Golf counter mini app"
   git branch -M main
   git push -u origin main
   ```
2. На GitHub: **Settings → Pages**.
3. **Source**: Deploy from a branch. **Branch**: `main`, папка `/ (root)`. Save.
4. Через ~1 минуту страница будет доступна по адресу `https://<USERNAME>.github.io/<REPO>/`. Откройте её в браузере, убедитесь, что всё работает.

## Создание бота и привязка mini app

1. В Telegram открыть **@BotFather**.
2. `/newbot` → задать имя и username (должен заканчиваться на `bot`, например `golf_counter_bot`). Сохранить полученный токен (для этого приложения он не нужен, но пригодится позже).
3. Привязать mini app:
   - `/newapp` → выбрать только что созданного бота.
   - **Title**: `Golf Counter`
   - **Description**: любое короткое описание
   - **Photo**: квадратное изображение 640×360
   - **Demo GIF**: можно пропустить (`/empty`)
   - **Web App URL**: `https://<USERNAME>.github.io/<REPO>/`
   - **Short name**: например `play` (будет в ссылке `t.me/<bot_username>/play`)
4. Сделать кнопку меню (необязательно, но удобно):
   - `/setmenubutton` → выбрать бота → ввести URL `https://<USERNAME>.github.io/<REPO>/` → задать текст кнопки, например `Открыть счётчик`.
5. Открыть бота в Telegram → нажать кнопку меню (или перейти по `t.me/<bot_username>/play`).

## Обновления

Любой `git push` в `main` автоматически обновляет страницу на GitHub Pages. Telegram кэширует mini app — если изменения не видны, в кнопке меню три точки → **Reload**.
