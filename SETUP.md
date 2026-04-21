# StreamRush — Установка на своём сервере

## Требования
- **Node.js** 20+ (https://nodejs.org)
- **pnpm** 9+ (`npm install -g pnpm`)
- **PostgreSQL** 14+ (локально или облако: Neon, Supabase, Railway)
- **Telegram-бот** (создать у @BotFather)

---

## 1. Настройка переменных окружения

Скопируй файл и заполни:
```bash
cp .env.example .env
```

Обязательно заполни:
| Переменная | Где взять |
|---|---|
| `TELEGRAM_BOT_TOKEN` | @BotFather → /newbot |
| `APP_DOMAIN` | Твой домен (без https://) |
| `DATABASE_URL` | Строка подключения к PostgreSQL |
| `SESSION_SECRET` | Любая случайная строка |
| `PORT` | Порт API (по умолчанию 8080) |

---

## 2. Установка зависимостей

```bash
pnpm install
```

---

## 3. Создание таблиц в базе данных

```bash
cd lib-db
pnpm run push
cd ..
```

---

## 4. Запуск в режиме разработки

Открой **два** терминала:

**Терминал 1 — API-сервер:**
```bash
cd api-server
PORT=8080 APP_DOMAIN=твой_домен TELEGRAM_BOT_TOKEN=... DATABASE_URL=... pnpm run dev
```

**Терминал 2 — Фронтенд:**
```bash
cd frontend
pnpm run dev
```

Открой http://localhost:5173

---

## 5. Production-сборка (для деплоя)

```bash
# Собрать фронтенд в статику
cd frontend
pnpm run build
# Статические файлы будут в frontend/dist/public/

# Запустить API
cd ../api-server
pnpm run build
PORT=8080 APP_DOMAIN=твой_домен TELEGRAM_BOT_TOKEN=... DATABASE_URL=... node dist/index.mjs
```

Раздавай `frontend/dist/public/` через nginx и проксируй `/api/` на порт 8080.

---

## Пример nginx-конфига

```nginx
server {
    listen 80;
    server_name твой_домен;

    # Фронтенд
    root /path/to/frontend/dist/public;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # API
    location /api/ {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 6. Настройка Telegram-бота

После запуска API-сервера зарегистрируй вебхук:
```bash
curl -X POST https://твой_домен/api/payments/setup-webhook
```

---

## Структура проекта

```
streamrush/
├── api-server/     ← Express API + Telegram-бот
├── frontend/       ← React + Vite (Telegram Mini App)
├── lib-db/         ← Drizzle ORM + схема PostgreSQL
└── .env            ← Твои секреты (не коммить!)
```
