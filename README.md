# Zone Task

Production-ready full-stack TypeScript monorepo with clean architecture.

## Stack

- React + TypeScript + Vite
- Node.js + Express + TypeScript
- PostgreSQL + Prisma ORM
- Socket.IO (real-time)
- TailwindCSS
- React Query
- Axios
- Zod validation

## Project Structure

```
.
├── apps
│   ├── api
│   └── web
├── packages
│   └── shared
├── .env.example
├── package.json
└── tsconfig.base.json
```

## Setup

1. Install dependencies:

```bash
npm install
```

2. Create env files:

```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
```

3. Generate Prisma client and run migration:

```bash
npm run prisma:generate -w apps/api
npm run prisma:migrate -w apps/api -- --name init
```

4. Start both apps:

```bash
npm run dev
```

## Commands

- `npm run dev`
- `npm run build`
- `npm run typecheck`

## Documentation

- Flow and URL map: `docs/flow-with-urls.md`
