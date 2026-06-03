# Краткий гайд по NestJS (для тех, кто не пользовался)

## Что такое NestJS одной фразой

Это **фреймворк для бэкенда на Node.js (TypeScript)**, который навязывает архитектуру.
Express — «коробка деталей, собирай как хочешь». Nest — «готовый каркас дома, где уже размечено, где кухня, где спальня».

Под капотом Nest по умолчанию использует **тот же Express** (можно переключить на Fastify). То есть Nest не заменяет Express, а **надстраивается над ним** и добавляет структуру.

---

## Главная идея: структура из коробки

Проблема Express: на маленьком проекте всё хорошо, но когда файлов 200 — каждый раскладывает код по-своему, получается хаос. Nest **заставляет** делить код на одни и те же слои:

```
Module      — «папка-сборка» фичи
  ├─ Controller   — принять HTTP-запрос, отдать ответ
  ├─ Service      — бизнес-логика
  └─ Repository   — работа с базой
```

В любом Nest-проекте это выглядит одинаково. Новый человек сразу понимает, где что лежит. Это и есть главная ценность.

---

## 4 кита, на которых стоит Nest

### 1. Dependency Injection (DI) — самое важное
Ты не создаёшь объекты вручную (`new Service()`). Говоришь «мне нужен сервис» в конструкторе — Nest сам его создаёт и подставляет:
```ts
constructor(private tasksService: TasksService) {}
```
**Зачем:** легко подменять зависимости. В тестах подсунуть «фейковую» базу вместо настоящей. Без DI пришлось бы руками перестраивать пол-проекта.

### 2. Декораторы — метки вместо ручной возни
`@Get()`, `@Post()`, `@Body()`, `@Injectable()` — ты *помечаешь* код, а Nest сам понимает, что с ним делать. Не нужно вручную писать `app.get('/tasks', ...)`.

### 3. Модули — изоляция фич
Каждая фича (задачи, пользователи, оплата) живёт в своём модуле. Можно подключать/отключать блоками.

### 4. Pipes / Guards / Interceptors — конвейер вокруг запроса
Прослойки, которые срабатывают автоматически на каждый запрос:
- **Pipe** — проверка/преобразование данных (`ValidationPipe`, `ParseUUIDPipe`).
- **Guard** — «охранник»: пускать запрос или нет (авторизация, токен).
- **Interceptor** — обернуть запрос (логирование, замер времени, изменение ответа).

Пишешь один раз, вешаешь глобально — работает для всех маршрутов.

---

## Nest против конкурентов

| | NestJS | Express (голый) | Fastify | Next.js (API) |
|---|---|---|---|---|
| **Что это** | Каркас + структура | Минимальная библиотека | Быстрая библиотека | Фреймворк фронта + лёгкий бэк |
| **Структура** | Навязана (плюс для команд) | Никакой (свобода/хаос) | Никакой | Минимальная |
| **TypeScript** | Родной, в основе всего | Прикручивается сбоку | Хорошая поддержка | Хорошая |
| **Скорость старта** | Медленнее (boilerplate) | Мгновенно | Мгновенно | Быстро |
| **Когда брать** | Средние/крупные API, команды | Скрипты, прототипы | Когда важна производительность | Бэк — «прицеп» к фронту |

### Чем Nest реально выигрывает
- **Командная разработка** (5+ человек — все в одних рамках).
- **Большие проекты на годы** (структура не разваливается).
- **Сложная логика** (авторизация, очереди, микросервисы, WebSocket, GraphQL) — для всего есть официальные модули (`@nestjs/jwt`, `@nestjs/graphql`, `@nestjs/microservices`).
- **TypeScript-first** — всё типизировано, автодополнение идеально.

### Где Nest проигрывает
- **Перебор для мелочи** — бот в 100 строк или прототип на вечер быстрее на Express.
- **Порог входа** — нужно понять DI, декораторы, модули. Express учится за час, Nest — за дни.
- **Магия** — многое «само» (DI, метаданные). Когда ломается, новичку трудно понять почему.

---

## Аналогия, чтобы запомнить

- **Express** = свобода и хаос.
- **NestJS** = «**Angular для бэкенда**» (его делали по образу Angular: те же модули, DI, декораторы).
- Сравнение из фронта: `Express : Nest ≈ React : Angular`. Один даёт свободу, другой — правила и масштаб.

---

# Один и тот же код: голый Node → Express → NestJS

Задача: эндпоинт `GET /tasks` (отдать список) и `POST /tasks` (создать). Смотри, как растёт удобство и как меняется объём «ручной работы».

## Вариант 1 — голый Node.js (модуль `http`)

Никаких библиотек. Видно, сколько всего приходится делать руками: разбирать URL, метод, читать тело по кускам, парсить JSON, ставить заголовки.

```js
const http = require('http');

const tasks = [];

const server = http.createServer((req, res) => {
  // 1. Роутинг руками: разбираем метод и URL сами
  if (req.method === 'GET' && req.url === '/tasks') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify(tasks));
    return;
  }

  if (req.method === 'POST' && req.url === '/tasks') {
    // 2. Тело запроса приходит кусками — собираем вручную
    let body = '';
    req.on('data', (chunk) => (body += chunk));
    req.on('end', () => {
      // 3. Парсим JSON сами, ошибки ловим сами
      let data;
      try {
        data = JSON.parse(body);
      } catch {
        res.writeHead(400);
        res.end('Bad JSON');
        return;
      }
      // 4. Валидацию пишем руками
      if (!data.title) {
        res.writeHead(400, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ error: 'title обязателен' }));
        return;
      }
      const task = { id: Date.now(), title: data.title };
      tasks.push(task);
      res.writeHead(201, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify(task));
    });
    return;
  }

  // 5. 404 тоже руками
  res.writeHead(404);
  res.end('Not found');
});

server.listen(3000);
```
**Боль:** роутинг, чтение тела, парсинг, заголовки, 404 — всё вручную. На 10 эндпоинтах это превратится в кашу.

## Вариант 2 — Express

Библиотека берёт на себя роутинг, парсинг тела и заголовки. Кода в разы меньше.

```js
const express = require('express');
const app = express();
app.use(express.json()); // парсит JSON-тело автоматически

const tasks = [];

// Роутинг — одной строкой
app.get('/tasks', (req, res) => {
  res.json(tasks); // заголовки и JSON.stringify — сам
});

app.post('/tasks', (req, res) => {
  const { title } = req.body; // тело уже распарсено
  if (!title) {
    return res.status(400).json({ error: 'title обязателен' });
  }
  const task = { id: Date.now(), title };
  tasks.push(task);
  res.status(201).json(task);
});

app.listen(3000);
```
**Уже хорошо:** мало кода. **Но:** структуры нет. Логика, валидация и роутинг свалены в один обработчик. На большом проекте файлы разрастаются, и каждый организует их по-своему. Валидацию всё ещё пишем руками в каждом эндпоинте.

## Вариант 3 — NestJS

Тот же функционал, но разложен по слоям. Кода больше, зато каждый кусок на своём месте, валидация — декларативная, и это масштабируется на сотни эндпоинтов без хаоса.

**DTO — правила входящих данных (валидация декларативно):**
```ts
// create-task.dto.ts
import { IsString, IsNotEmpty } from 'class-validator';

export class CreateTaskDto {
  @IsString()
  @IsNotEmpty({ message: 'title обязателен' }) // проверка = одна метка
  title: string;
}
```

**Controller — только маршруты, без логики:**
```ts
// tasks.controller.ts
import { Controller, Get, Post, Body } from '@nestjs/common';
import { TasksService } from './tasks.service';
import { CreateTaskDto } from './create-task.dto';

@Controller('tasks')              // префикс /tasks
export class TasksController {
  constructor(private tasksService: TasksService) {} // DI: сервис подставит Nest

  @Get()                          // GET /tasks
  findAll() {
    return this.tasksService.findAll(); // JSON, заголовки, 200 — Nest сам
  }

  @Post()                         // POST /tasks
  create(@Body() dto: CreateTaskDto) {  // тело распарсено И провалидировано до входа сюда
    return this.tasksService.create(dto);
  }
}
```

**Service — вся логика:**
```ts
// tasks.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class TasksService {
  private tasks = [];

  findAll() {
    return this.tasks;
  }

  create(dto) {
    const task = { id: Date.now(), title: dto.title };
    this.tasks.push(task);
    return task;
  }
}
```

**Module — сборка:**
```ts
// tasks.module.ts
import { Module } from '@nestjs/common';
import { TasksController } from './tasks.controller';
import { TasksService } from './tasks.service';

@Module({
  controllers: [TasksController],
  providers: [TasksService],
})
export class TasksModule {}
```

### Что Nest сделал за тебя по сравнению с Express
- **Роутинг** — через декораторы `@Get`/`@Post`, не руками.
- **Валидация** — декларативно в DTO + глобальный `ValidationPipe`, не `if (!title)` в каждом обработчике.
- **Парсинг тела, заголовки, коды ответов, JSON.stringify** — автоматически.
- **Структура** — логика (Service) отделена от транспорта (Controller). На 100 эндпоинтах это спасает.
- **Ошибки** — `throw new NotFoundException()` сам превращается в 404 JSON.

### Вывод по примерам
- **Голый Node** — учебно понять, что происходит внутри, но в проде так не пишут.
- **Express** — отлично для маленького/среднего, быстрый старт, но структуру держишь сам.
- **Nest** — больше кода на старте, но он окупается на размере и в команде: предсказуемость, валидация, тестируемость.

---

## С чего начать (практический план)

1. **Освой тройку:** Controller → Service → Module (80% работы).
2. **Пойми DI** — почему `constructor(private x: X)` работает без `new`. Это фундамент.
3. **Поиграй с Pipes** — валидация через DTO + `ValidationPipe`.
4. **Дальше по надобности:** Guards (авторизация) → Interceptors (логи) → БД через TypeORM.
5. **CLI экономит время:**
   ```bash
   nest g module users        # создать модуль
   nest g controller users    # создать контроллер
   nest g service users       # создать сервис
   ```
   CLI сам создаёт файлы и прописывает их в модули.

---

## Шпаргалка: когда брать Nest

✅ **Бери:** REST/GraphQL API средней+ сложности, командная разработка, проект «надолго», авторизация/очереди/микросервисы, любишь строгий TypeScript.

❌ **Не бери:** одноразовый скрипт, прототип на вечер, сервис в пару эндпоинтов, или если в команде никто не знает DI/декораторы и нет времени учить.
