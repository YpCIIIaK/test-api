# Task API

Простой REST API для управления задачами на **NestJS + TypeScript + TypeORM (SQLite)** с веб-интерфейсом.

## Стек

- **NestJS 10** + TypeScript
- **TypeORM** + **SQLite** (`better-sqlite3`) — БД в одном файле, без отдельного сервера
- **class-validator** + глобальный `ValidationPipe`
- Веб-интерфейс на ванильном JS (раздаётся через `@nestjs/serve-static`)
- Jest — unit-тесты сервиса
- Docker / docker-compose

## Быстрый старт

### Локально

```bash
npm install
npm run start:dev
```

Откройте **http://localhost:3000** — веб-интерфейс. API доступен на `/tasks`.

### Через Docker

```bash
docker compose up --build
```

Приложение поднимется на http://localhost:3000, данные БД сохраняются в volume `task-data`.

## Модель Task

| Поле          | Тип                                | Примечание                  |
|---------------|------------------------------------|-----------------------------|
| `id`          | UUID                               | генерируется автоматически  |
| `title`       | string (≤255)                      | обязательное                |
| `description` | string \| null                     | необязательное              |
| `status`      | `TODO` \| `IN_PROGRESS` \| `DONE`  | по умолчанию `TODO`         |
| `createdAt`   | Date                               | авто                        |
| `updatedAt`   | Date                               | авто                        |

## Эндпоинты

| Метод  | Путь          | Описание                                                        |
|--------|---------------|-----------------------------------------------------------------|
| GET    | `/tasks`      | Список задач. Пагинация `?page=1&limit=10`, сортировка по `createdAt` DESC |
| GET    | `/tasks/:id`  | Одна задача. `404`, если не найдена                             |
| POST   | `/tasks`      | Создать задачу (валидация DTO)                                  |
| PATCH  | `/tasks/:id`  | Частичное обновление, в т.ч. смена статуса                      |
| DELETE | `/tasks/:id`  | Удалить задачу (`204`)                                          |

### Формат ответа GET /tasks

```json
{
  "data": [ { "id": "...", "title": "...", "status": "TODO", "...": "..." } ],
  "total": 42,
  "page": 1,
  "limit": 10,
  "totalPages": 5
}
```

## Примеры (curl)

```bash
# Создать
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Купить молоко","status":"TODO"}'

# Список
curl http://localhost:3000/tasks

# Сменить статус
curl -X PATCH http://localhost:3000/tasks/<id> \
  -H "Content-Type: application/json" \
  -d '{"status":"DONE"}'

# Удалить
curl -X DELETE http://localhost:3000/tasks/<id>
```

## Тесты

```bash
npm test
```

## Особенности реализации

- **Глобальный `ValidationPipe`** (`whitelist`, `forbidNonWhitelisted`, `transform`) в `main.ts`.
- **`LoggerMiddleware`** логирует каждый входящий запрос: метод, URL, статус, время.
- Невалидный `status` или пустой `title` → `400`; несуществующий `id` → `404`.
