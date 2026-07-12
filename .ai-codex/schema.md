# Schema — Database

## Supabase / PostgreSQL Tables

### `users`
| Поле | Тип | Описание |
|------|-----|---------|
| `id` | uuid | PK, auth.users |
| `created_at` | timestamptz | дата создания |

## RLS Policies

| Таблица | Policy | Rule |
|---------|--------|------|
| `users` | select | `auth.uid() = id` |

## Миграции

- Инструмент: Supabase CLI
- Down-команды: записывать сюда перед каждой миграцией
