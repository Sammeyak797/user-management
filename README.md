# User Management API

A hands-on NestJS learning project demonstrating core backend development concepts — Controllers, Providers, Modules, DTOs, Validation Pipes, and Dependency Injection — built through two parallel implementations of the same CRUD domain.

Built for developers who want to see NestJS fundamentals in practice, from a simple in-memory data layer through to a real database-backed module using Prisma and PostgreSQL.

## Overview

This repo contains two feature modules that both manage user-style records, at different levels of maturity:

- **`users`** — an in-memory CRUD module. No database, no persistence — data lives in a class property and resets on server restart. This is the "fundamentals" module: Controllers, Services, DTOs, `class-validator` decorators, and Nest's built-in `ValidationPipe` and `ParseIntPipe`.
- **`employees`** — a database-backed CRUD module using **Prisma** as the ORM against **PostgreSQL**, wired through a shared `DatabaseModule`/`DatabaseService`.

Having both side by side is useful for seeing how the same request/response shape changes once a real database and an ORM enter the picture.

## Tech Stack

- [NestJS](https://nestjs.com/) 11
- TypeScript
- Prisma ORM 6 + `@prisma/adapter-pg`
- PostgreSQL
- `class-validator` / `class-transformer`
- Jest (unit + e2e tests)
- ESLint + Prettier

## Project Structure

```
src/
├── app.module.ts              # Root module — wires up Users, Database, Employees
├── app.controller.ts
├── app.service.ts
├── main.ts                    # Application entry point
│
├── users/                     # In-memory CRUD module
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── users.module.ts
│   └── dto/
│       ├── create-user.dto.ts
│       └── update-user.dto.ts
│
├── employees/                 # Prisma/Postgres-backed CRUD module
│   ├── employees.controller.ts
│   ├── employees.service.ts
│   └── employees.module.ts
│
└── database/                  # Shared Prisma client wrapper
    ├── database.service.ts
    └── database.module.ts

prisma/
├── schema.prisma              # Employee model + Role enum
└── migrations/                # SQL migration history

test/
└── app.e2e-spec.ts
```

## Getting Started

### Prerequisites

- Node.js
- A PostgreSQL database (local or hosted)

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root with your database connection string:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:PORT/DATABASE"
```

### Database Setup

Apply the existing Prisma migrations to your database:

```bash
npx prisma migrate deploy
```

This creates the `Employee` table used by the `employees` module. The `users` module needs no setup — it stores data in memory.

### Running the App

```bash
# development
npm run start

# watch mode
npm run start:dev

# production mode
npm run start:prod
```

The app listens on `PORT` (defaults to `3000`).

### Running Tests

```bash
npm run test        # unit tests
npm run test:e2e    # end-to-end tests
npm run test:cov    # coverage report
```

## API Reference

### Users (`/users`) — in-memory

| Method | Route        | Description                                                              |
| ------ | ------------ | ------------------------------------------------------------------------ |
| GET    | `/users`     | List all users. Optional `?role=` filter (`INTERN`, `ENGINEER`, `ADMIN`) |
| GET    | `/users/:id` | Get a single user by numeric ID                                          |
| POST   | `/users`     | Create a user (validated via `CreateUserDto`)                            |
| PATCH  | `/users/:id` | Partially update a user (`UpdateUserDto`)                                |
| DELETE | `/users/:id` | Delete a user                                                            |

**Create/update payload:**

```json
{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "role": "ENGINEER"
}
```

`role` must be one of `INTERN`, `ENGINEER`, `ADMIN` — enforced by `@IsEnum`. `email` is validated with `@IsEmail`, `name` with `@IsString`/`@IsNotEmpty`.

### Employees (`/employees`) — Prisma + PostgreSQL

| Method | Route            | Description                               |
| ------ | ---------------- | ----------------------------------------- |
| POST   | `/employees`     | Create an employee record in the database |
| GET    | `/employees`     | List employees. Optional `?role=` filter  |
| GET    | `/employees/:id` | Get a single employee by ID               |
| PATCH  | `/employees/:id` | Update an employee                        |
| DELETE | `/employees/:id` | Delete an employee                        |

**Employee model (`prisma/schema.prisma`):**

```prisma
model Employee {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  role      Role
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

enum Role {
  INTERN
  ENGINEER
  ADMIN
}
```

## Key Concepts Demonstrated

- **Modules** — feature isolation via `UsersModule`, `EmployeesModule`, `DatabaseModule`
- **Dependency Injection** — services injected into controllers, `DatabaseService` injected into `EmployeesService`
- **DTOs & Validation** — `class-validator` decorators, `ValidationPipe`, and `PartialType` for update DTOs
- **Pipes** — `ParseIntPipe` for route param coercion
- **Prisma integration** — a `DatabaseService` that extends `PrismaClient` and connects on module init (`OnModuleInit`)
- **REST conventions** — standard `GET`/`POST`/`PATCH`/`DELETE` verbs mapped to resource routes

## License

UNLICENSED — personal learning project.
