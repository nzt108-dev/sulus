# Routes — API & Pages

## API Routes

| Method | Path | Handler | Описание |
|--------|------|---------|---------|
| GET | `/api/health` | `app/api/health/route.ts` | healthcheck |

## Pages

| Путь | Файл | Описание |
|------|------|---------|
| `/` | `app/page.tsx` | главная |

## Auth

- Защищённые роуты: middleware.ts
- Session: Supabase / NextAuth
