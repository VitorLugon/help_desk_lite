# HelpDesk Lite portfolio case study

## Project overview

HelpDesk Lite demonstrates role-based ticket workflows and an auditable status history.

## Problem addressed

Small teams need a consistent way to assign support requests and see who changed each ticket.

## Implemented solution

A Next.js application lets requesters open tickets, administrators assign work, and technicians progress tickets. Role and record ownership are checked on the server.

## Technology stack

Next.js App Router, React, TypeScript, Prisma, Neon-compatible PostgreSQL, Zod, Recharts and Vitest.

## Architecture

App Router pages and ticket route handlers authenticate the session, validate input, enforce permissions, and reach PostgreSQL through Prisma. See the [implementation diagram](../README.md#portfolio-architecture).

## Key engineering decisions

Keep transition and permission rules independently testable. Record status changes in dedicated relational history rows. Restrict seed execution to an explicit disposable database.

## Technical challenges

Apply both role and record-level permissions, and maintain a reliable typecheck when Next.js development route artifacts are stale.

## Verified results

PORT-02 recorded 15 unit tests passing, a reproducible standalone typecheck, ESLint, and a completed Next.js production build.

## Testing and reliability

Vitest covers ticket visibility, comments, transitions, and demo target guards. Typecheck regenerates route declarations and validates application source.

## Screenshots

Screenshots use the running application and disposable PostgreSQL data. The local demo uses a loopback WebSocket relay for the existing Neon adapter.

- [Demo operational dashboard](portfolio-assets/operational-dashboard.png)

- [Requester creating a fictitious ticket](portfolio-assets/ticket-creation.png)

- [Administrator assigning a technician](portfolio-assets/ticket-assignment.png)

- [Technician selecting a valid status transition](portfolio-assets/status-update.png)

- [Status history on a fictitious ticket](portfolio-assets/ticket-history.png)

## Known limitations

AI Service classification remains planned. Writes in public demonstrations require dedicated, disposable demo data.

## Future improvements

Add route-level integration coverage and review role-specific demo account access before a hosted demonstration.
