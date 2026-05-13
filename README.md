# Backend Reusable Template

A simple reusable backend starter built with Express, TypeScript, Prisma, and PostgreSQL.

Use this when you want to start a backend project without repeating the same setup every time.

## Tech Stack

- Node.js
- TypeScript
- Express
- Prisma
- PostgreSQL
- Zod
- pnpm

## Project Structure

```txt
.
├── prisma/
│   └── schema.prisma        # Prisma database schema
├── src/
│   ├── index.ts             # Express app entry point
│   ├── lib/
│   │   └── prisma.ts        # Prisma client setup
│   └── validators/          # Keep Zod validators here
├── generated/
│   └── prisma/              # Generated Prisma client
├── prisma.config.ts         # Prisma config
├── package.json
└── tsconfig.json
```

## Prerequisites

Install these before running the project:

- Node.js
- pnpm
- PostgreSQL database

If pnpm is not installed:

```bash
npm install -g pnpm
```

## Setup

Install dependencies:

```bash
pnpm install
```

Create a `.env` file in the root folder:

```env
PORT=5000
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/DATABASE_NAME"
```

Example:

```env
PORT=5000
DATABASE_URL="postgresql://postgres:password@localhost:5432/my_backend_db"
```

## Prisma Setup

After changing `prisma/schema.prisma`, generate the Prisma client:

```bash
pnpm prisma generate
```

If you add models and want to create a migration:

```bash
pnpm prisma migrate dev --name init
```

To open Prisma Studio:

```bash
pnpm prisma studio
```

## Run The Project

Start the development server:

```bash
pnpm dev
```

The server will run on the port from your `.env` file.

Example:

```txt
Server is running on 5000 succesfully
```

## Build

Compile TypeScript:

```bash
pnpm build
```

The compiled output will be created in the `dist/` folder.

## Available Scripts

```bash
pnpm dev
```

Runs the backend in development mode with file watching.

```bash
pnpm build
```

Builds the TypeScript project.

```bash
pnpm test
```

Currently not configured.

## How To Reuse This Template

1. Copy or clone this project.
2. Rename the project in `package.json`.
3. Update `.env` with your own `PORT` and `DATABASE_URL`.
4. Add your Prisma models in `prisma/schema.prisma`.
5. Run `pnpm prisma generate`.
6. Create routes, controllers, services, and validators inside `src/`.
7. Start the server with `pnpm dev`.

## Notes

- Keep `.env` private. It is already ignored by Git.
- Generated Prisma files are ignored by Git through `/generated/prisma`.
- Add Zod schemas inside `src/validators`.
- Use `src/lib/prisma.ts` whenever you need database access.

## License

ISC
