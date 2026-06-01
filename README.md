# Task App — Backend (NestJS)

REST API for user authentication and task management, built with **NestJS**, **TypeScript**, and **PostgreSQL**.

## Phase 1 — Authentication

- User registration and login
- JWT-based authentication
- Protected routes via JWT guard
- Request payload validation

## Phase 2 — Task Management

- Full CRUD for tasks
- Task ownership: users can only access their own tasks
- Task status: `Todo`, `In Progress`, `Done`

### User Entity

| Field      | Type     |
|------------|----------|
| ID         | UUID     |
| Name       | string   |
| Email      | string (unique) |
| Password   | string (hashed with bcrypt) |
| Created At | timestamp |

## Prerequisites

- Node.js 18+
- Docker Desktop (PostgreSQL runs in a container on port **5433**)

## Setup

1. **Install dependencies**

   ```bash
   npm install
   ```

2. **Start PostgreSQL (Docker)**

   This project uses the same Docker PostgreSQL setup as the previous NestJS project (`postgres` / `postgres` on port **5433**, not the local PostgreSQL on 5432).

   If the container is not running:

   ```bash
   docker start nest-app-postgres
   ```

   Or from the previous project folder:

   ```bash
   cd ../../260526/PostgreSQL/nest-app
   docker compose up -d
   ```

3. **Create the database** (first time only)

   ```bash
   docker exec nest-app-postgres psql -U postgres -c "CREATE DATABASE task_app;"
   ```

4. **Configure environment**

   Copy `.env.example` to `.env` if needed:

   ```bash
   cp .env.example .env
   ```

   | Variable       | Description              | Default     |
   |----------------|--------------------------|-------------|
   | `PORT`         | Server port              | `3000`      |
   | `JWT_SECRET`   | JWT signing secret       | —           |
   | `JWT_EXPIRES_IN` | Token expiry           | `7d`        |
   | `DB_HOST`      | PostgreSQL host          | `localhost` |
   | `DB_PORT`      | PostgreSQL port (Docker) | `5433`      |
   | `DB_USERNAME`  | Database user            | `postgres`  |
   | `DB_PASSWORD`  | Database password        | `postgres`  |
   | `DB_NAME`      | Database name            | `task_app`  |

5. **Run the server**

   ```bash
   npm run start:dev
   ```

   The API listens on `http://localhost:3000`.

## API Endpoints (Phase 1)

### POST `/auth/register`

Register a new user.

**Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

**Response:**
```json
{
  "accessToken": "<jwt>",
  "user": {
    "id": "uuid",
    "name": "John Doe",
    "email": "john@example.com",
    "createdAt": "2026-06-01T..."
  }
}
```

### POST `/auth/login`

Login with existing credentials.

**Body:**
```json
{
  "email": "john@example.com",
  "password": "secret123"
}
```

### GET `/auth/me`

Get the current authenticated user. Requires `Authorization: Bearer <token>` header.

## API Endpoints (Phase 2 — Tasks)

All task endpoints require `Authorization: Bearer <token>`.

### POST `/tasks`

Create a task.

**Body:**
```json
{
  "title": "My task",
  "description": "Task details",
  "status": "Todo",
  "dueDate": "2026-12-31"
}
```

`status` and `dueDate` are optional. Status values: `Todo`, `In Progress`, `Done`.

### GET `/tasks`

Get all tasks for the authenticated user.

### GET `/tasks/:id`

Get a single task by ID (only if it belongs to the user).

### PATCH `/tasks/:id`

Update a task (partial update supported).

**Body:** any of `title`, `description`, `status`, `dueDate` (set `dueDate` to `null` to clear).

### DELETE `/tasks/:id`

Delete a task (only if it belongs to the user).

## API Documentation (Swagger)

With the server running:

**http://localhost:3000/api**

1. Call `POST /auth/login` or `POST /auth/register` to get `accessToken`
2. Click **Authorize** in Swagger UI
3. Enter: `Bearer <your-accessToken>`
4. Test protected `/tasks` endpoints

## Scripts

| Command            | Description              |
|--------------------|--------------------------|
| `npm run start`    | Start production server  |
| `npm run start:dev`| Start with hot reload    |
| `npm run build`    | Compile TypeScript       |
| `npm run test`     | Run unit tests           |
