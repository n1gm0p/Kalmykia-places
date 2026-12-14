# Kalmbuddha - путеводитель по Элисте и Калмыкии

Fullstack веб-приложение (SPA) с каталогом интересных мест Элисты и Калмыкии, локальным списком избранного и модулем обратной связи с сохранением обращений в БД.

<img width="1899" height="936" alt="Снимок экрана 2026-12-14 153040" src="https://github.com/user-attachments/assets/9d32d62f-00dc-4293-8e4d-1e10b27043be" />


> Учебный проект, выполненный в рамках курсовой работы (2026, специальность 09.02.07 «Информационные системы и программирование»).

## Возможности

- **Каталог мест** - фильтрация по категориям («Достопримечательности», «Кафе и рестораны», «Активный отдых») и просмотр подробной карточки в модальном окне.
- **Избранное без регистрации** - сохранение выбранных локаций в `localStorage` между сессиями.
- **Тёмная и светлая темы** - переключение цветовой схемы на CSS-переменных с учётом системных настроек и сохранением выбора.
- **Обратная связь** - форма с клиентской (HTML5) и серверной валидацией, защитой от спама и записью сообщений в SQLite.
- **Адаптивный интерфейс** - корректное отображение на экранах от `320px` до десктопа, включая мобильную навигацию.

<img width="1895" height="941" alt="image" src="https://github.com/user-attachments/assets/11a1ec7b-c4f1-414b-a11a-390fe4e59d8e" />


## Стек

- **Frontend:** React 19, TypeScript, Vite, React Router, Axios, Lucide React, CSS (Grid / Flexbox)
- **Backend:** Node.js, Express 5, SQLite (`better-sqlite3`, режим WAL)
- **Безопасность:** `helmet`, белый список CORS, `express-rate-limit`, параметризованные SQL-запросы

## Структура проекта

```text
├── client/          # SPA (React + TypeScript + Vite)
│   └── src/
│       ├── App.tsx
│       ├── api.ts
│       ├── main.tsx
│       └── style.css
├── server/          # REST API (Express + SQLite)
│   └── src/
│       └── index.js
└── package.json     # Корневые скрипты запуска
```

## API

- `GET /api/health` - проверка доступности сервера.
- `POST /api/contact` - сохранение обращения (`name`, `email`, `message`), ограничение - до 30 запросов за 10 минут с одного IP.

## Локальный запуск

```bash
# Установка зависимостей
npm --prefix server install
npm --prefix client install

# Запуск API (http://localhost:4000)
npm run dev:server

# Запуск клиента в отдельном терминале ([http://127.0.0.1:5173](http://127.0.0.1:5173))
npm run dev:client

```

На Windows обе части можно запустить одной командой из корня: `npm run dev`.

### Переменные окружения (опционально)

- `server/.env`: `PORT` (по умолчанию `4000`), `CORS_ORIGIN`, `SQLITE_PATH` (по умолчанию `server/database.db`).
- `client/.env`: `VITE_API_URL` (по умолчанию `/api`; при локальном запуске без прокси - `http://localhost:4000/api`).
