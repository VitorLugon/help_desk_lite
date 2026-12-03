# HelpDesk Lite

A support-ticket system for small teams that need to track requests, assign work and see who can act on a ticket. It demonstrates a full-stack workflow from sign-in through resolution, with server-side authorization and a relational audit trail for status changes.

## Implemented

- Requesters open tickets, view their own requests and add comments where permitted.
- Technicians view assigned tickets, comment and progress tickets through allowed status transitions.
- Administrators see all tickets, assign technicians and manage ticket status.
- Ticket views support status and priority filters. The dashboard displays operational totals, charts and recent tickets.

Next.js App Router serves the React UI and ticket route handlers. Server-side checks enforce requester ownership, technician assignment and administrator privileges. Login verifies bcrypt password hashes and uses an HTTP-only session cookie. Prisma models users, tickets, comments and status history in PostgreSQL. Forms and endpoints use Zod schemas.

## Stack and local setup

Node.js 22.20+, npm, Next.js, React, TypeScript, Prisma, PostgreSQL, Tailwind CSS, Zod, Recharts and Vitest. The runtime uses Prisma's Neon adapter. Use a compatible development database and keep it separate from production.

```bash
cd helpdesklite
cp .env.example .env
# Set DATABASE_URL and AUTH_SECRET. Set DATABASE_URL_UNPOOLED if needed.
npm ci
npx prisma migrate dev
npm run dev
```

Open `http://localhost:3000`. To exercise all three roles, provision a disposable Neon-compatible database named `helpdesklite_demo`. Apply the migrations there, set `DEMO_DATABASE_URL` to that database for the seed command, and run `npm run db:seed` outside production. The seed recreates demo data. The [application README](helpdesklite/README.md#logins-de-demonstração) lists the non-production example accounts.

## Quality and status

Run `npm test`, `npm run lint`, `npm run typecheck` and `npm run build` from `helpdesklite/`. The Vitest suite covers role permissions, ticket visibility, comment restrictions and status transitions. API integration coverage remains limited.

The ticketing MVP is implemented. AI Service integration, admin user management, ticket priority editing and attachments remain follow-up work. See the [application README](helpdesklite/README.md), [setup notes](helpdesklite/docs/SETUP.md), [database model](helpdesklite/docs/DATABASE_MODEL.md) and [roadmap](helpdesklite/docs/ROADMAP.md).

## Portfolio evidence

PORT-02 recorded 15 unit tests passing, a reproducible standalone typecheck, ESLint, and a completed Next.js production build.

AI Service classification remains planned. Writes in public demonstrations require dedicated, disposable demo data.

[Read the case study and screenshot inventory](docs/portfolio-case-study.md).

![Demo operational dashboard](docs/portfolio-assets/operational-dashboard.png)

## Portfolio architecture

```mermaid
flowchart LR
  Browser[Requester, technician or admin] --> App[Next.js pages and React forms]
  App --> Routes[Ticket route handlers and server queries]
  Routes --> Auth[Session, role permissions and Zod validation]
  Auth --> Prisma[Prisma with Neon adapter]
  Prisma --> DB[(PostgreSQL: tickets, comments and history)]
  Vitest[Vitest rules and demo seed guards] --> Auth
  Future[AI Service classification planned] -.-> Routes
```
