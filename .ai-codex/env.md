# Env Variables — auto-transport-marketplace

## Обязательные

| Переменная | Где используется | Пример |
|-----------|-----------------|--------|
| `DATABASE_URL` | `lib/db.ts` | `postgres://...` |
| `NEXT_PUBLIC_API_URL` | `lib/api.ts` | `https://api.example.com` |

## Опциональные

| Переменная | По умолчанию | Описание |
|-----------|-------------|---------|
| `LOG_LEVEL` | `info` | уровень логов |

## Только для разработки

| Переменная | Описание |
|-----------|---------|
| `NEXT_PUBLIC_DEBUG` | включить debug панель |

## Где взять

- `.env.example` — шаблон
- Vercel Dashboard → Settings → Environment Variables
- Supabase Dashboard → Settings → API
