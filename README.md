# Kalmbuddha - путеводитель по Элисте и Калмыкии
<img width="1899" height="936" alt="Снимок экрана 2026-12-14 153040" src="https://github.com/user-attachments/assets/820e31ad-4cb6-43a3-818b-0556ca3aa6c5" />

Fullstack веб-приложение (SPA) с каталогом интересных мест Элисты и Калмыкии, локальным списком избранного и модулем обратной связи с сохранением обращений в БД.

> Учебный проект, выполненный в рамках курсовой работы (2026, специальность 09.02.07 «Информационные системы и программирование»).

## Возможности

- **Каталог мест** - фильтрация по категориям («Достопримечательности», «Кафе и рестораны», «Активный отдых») и просмотр подробной карточки в модальном окне.
- **Избранное без регистрации** - сохранение выбранных локаций в `localStorage` между сессиями.
- **Тёмная и светлая темы** - переключение цветовой схемы на CSS-переменных с учётом системных настроек и сохранением выбора.
- **Обратная связь** - форма с клиентской (HTML5) и серверной валидацией, защитой от спама и записью сообщений в SQLite.
- **Адаптивный интерфейс** - корректное отображение на экранах от `320px` до десктопа, включая мобильную навигацию.
<img width="1895" height="941" alt="Снимок экрана 2026-12-14 153458" src="https://github.com/user-attachments/assets/ed454b69-a0c4-4ab6-acae-1b5e3d58ac46" />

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
npm --prefix server install
npm --prefix client install

npm run dev:server

npm run dev:client
```

На Windows обе части можно запустить одной командой из корня: `npm run dev`.

### Переменные окружения (опционально)

- `server/.env`: `PORT` (по умолчанию `4000`), `CORS_ORIGIN`, `SQLITE_PATH` (по умолчанию `server/database.db`).
- `client/.env`: `VITE_API_URL` (по умолчанию `/api`; при локальном запуске без прокси - `http://localhost:4000/api`).
