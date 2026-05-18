# 🗨️ Multiplatform Chat

Реалтайм-чат на Node.js с веб, десктоп (Tauri) и мобильными (Expo) клиентами.

## 🧱 Стек

- **Backend:** Node.js + TypeScript + Fastify + Socket.io
- **DB:** PostgreSQL + Prisma ORM
- **Frontend:** React + Vite + Tailwind
- **Desktop:** Tauri v2
- **Mobile:** React Native + Expo

## 🚀 Быстрый старт

\`\`\`bash
npm install
docker compose up -d
cp .env.example .env
npm run dev
\`\`\`

## 📂 Структура

- `backend/` — API и WebSocket сервер
- `frontend/` — Веб-клиент
- `packages/` — Shared-модули (Prisma, типы, утилиты)
- `docs/` — Архитектура, контракты API, роадмап
