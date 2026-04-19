# Better Auth + Next.js Prototype

This subproject is an authentication-focused prototype built with Next.js, Better Auth, Drizzle ORM, and PostgreSQL. It is a sandbox for testing modern auth architecture and schema-driven user/session management.

## Stack

- Next.js 15 (App Router)
- Better Auth
- Drizzle ORM + Drizzle Kit
- PostgreSQL 17 (via Docker Compose)
- TypeScript

## Current Scope

- Better Auth server integration via Next.js route handler
- Email/password auth enabled in Better Auth config
- Drizzle adapter wired to PostgreSQL
- Auth schema defined for users, sessions, accounts, and verification records

## Backend-Relevant Concepts

- auth provider abstraction over custom database schemas
- persistent session modeling (user/session/account/verification tables)
- migration-driven schema evolution with Drizzle Kit
- API-route-based auth handling in App Router projects

## Important Paths

- `src/lib/auth.ts` - Better Auth setup
- `src/app/api/auth/[...all]/routes.ts` - Next.js auth route handler
- `src/drizzle/schemas/auth.ts` - Drizzle auth-related tables
- `drizzle.config.ts` - Drizzle migration config
- `docker-compose.yml` - local PostgreSQL service

## Prerequisites

- Node.js 20+
- npm
- Docker (for local PostgreSQL)

## Environment Variables

Create a `.env` file in this folder:

```env
DATABASE_URL="postgresql://<user>:<password>@localhost:5432/<db_name>"
DB_USER="postgres"
DB_PASSWORD="postgres"
DB_NAME="better_auth"
```

`DATABASE_URL` is required by both `src/drizzle/db.ts` and `drizzle.config.ts`.

## Local Setup

### 1) Start PostgreSQL

```bash
docker compose up -d
```

### 2) Install dependencies

```bash
npm install
```

### 3) Generate and apply schema

```bash
npm run db:generate
npm run db:migrate
```

### 4) Start app

```bash
npm run dev
```

Open `http://localhost:3000`.

## Available Scripts

- `npm run dev` - start development server
- `npm run build` - production build
- `npm run start` - run production build
- `npm run db:generate` - generate Drizzle migration files
- `npm run db:migrate` - apply migrations
- `npm run db:push` - push schema directly to DB
- `npm run db:studio` - open Drizzle Studio
- `npm run auth:generate` - generate Better Auth schema artifacts

## Notes

- This repository section is a prototype and still evolving.
- Keep all secrets in local environment files only.

## Current Limitations

- UI/auth flows are still in prototype stage and not finalized for production.
- No dedicated test suite is configured yet for this subproject.
