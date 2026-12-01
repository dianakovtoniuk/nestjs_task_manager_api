# NestJS Task Manager API

A REST API for managing tasks, built with NestJS, TypeORM and PostgreSQL. It includes JWT authentication, role-based access control, task labels, filtering, sorting and pagination.

## Features

- Task CRUD with statuses (`OPEN`, `IN_PROGRESS`, `DONE`)
- Task labels: add and remove, unique per task
- Filtering by status, text search and labels
- Sorting and offset/limit pagination
- User registration and login with JWT
- Global auth guard with a `@Public()` opt-out
- Role-based access (`user`, `admin`) via `@Roles()`
- Users can only access their own tasks
- Typed configuration with Joi validation
- TypeORM migrations
- Unit and e2e tests
- Docker support

## Tech Stack

- NestJS 10
- TypeScript
- PostgreSQL 16
- TypeORM
- JWT (`@nestjs/jwt`), bcrypt
- class-validator, class-transformer
- Joi
- Jest, Supertest

## Getting Started

### Prerequisites

- Node.js 18+
- npm
- Docker (for the local database)

### Installation

```bash
git clone https://github.com/<username>/nestjs-task-manager-api.git
cd nestjs-task-manager-api
npm install
```

### Environment

Create a `.env` file in the project root:

```env
APP_MESSAGE_PREFIX=Hello
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_DATABASE=tasks
DB_SYNC=1
JWT_SECRET=change-me
JWT_EXPIRES_IN=60m
```

`DB_SYNC` accepts `0` or `1`. Use `0` in production and rely on migrations.

### Database

```bash
docker compose up -d
npm run migration:run
```

### Run

```bash
npm run start:dev
```

The API is available at `http://localhost:3000`.

## Scripts

| Script | Description |
| --- | --- |
| `npm run start` | Start the app |
| `npm run start:dev` | Start in watch mode |
| `npm run start:prod` | Run migrations and start the compiled app |
| `npm run build` | Compile to `dist/` |
| `npm run lint` | Lint and fix |
| `npm run format` | Format with Prettier |
| `npm test` | Unit tests |
| `npm run test:cov` | Unit tests with coverage |
| `npm run test:e2e` | End-to-end tests |
| `npm run migration:generate` | Generate a migration |
| `npm run migration:run` | Apply migrations |

## API

### Auth

| Method | Route | Access | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Create a user |
| POST | `/auth/login` | Public | Get an access token |
| GET | `/auth/profile` | Authenticated | Current user |
| GET | `/auth/admin` | Admin | Admin-only check |

Send the token in the `Authorization: Bearer <token>` header.

### Tasks

| Method | Route | Description |
| --- | --- | --- |
| GET | `/tasks` | List tasks |
| GET | `/tasks/:id` | Get one task |
| POST | `/tasks` | Create a task |
| PATCH | `/tasks/:id` | Update a task |
| DELETE | `/tasks/:id` | Delete a task |
| POST | `/tasks/:id/labels` | Add labels |
| DELETE | `/tasks/:id/labels` | Remove labels |

Query parameters for `GET /tasks`:

| Param | Description |
| --- | --- |
| `status` | `OPEN`, `IN_PROGRESS` or `DONE` |
| `search` | Text in title or description (min 3 characters) |
| `labels` | Comma-separated label names |
| `sortBy` | `createdAt`, `title` or `status` |
| `sortOrder` | `ASC` or `DESC` |
| `limit` | Page size (default 10) |
| `offset` | Items to skip (default 0) |

Example response shape:

```json
{
  "data": [],
  "meta": { "total": 0, "offset": 0, "limit": 10 }
}
```

Ready-to-run requests are in the `.http` file.

## Testing

```bash
npm test
npm run test:e2e
```

The e2e tests expect a PostgreSQL database named `tasks_e2e` on `localhost:5432` (user and password `postgres`).

## Project Structure

```
src/
├── common/      # Pagination params and response
├── config/      # Typed config and validation schema
├── migrations/  # TypeORM migrations
├── tasks/       # Tasks module
├── users/       # Users, auth, guards, decorators
├── app.module.ts
└── main.ts
test/            # e2e tests
```
