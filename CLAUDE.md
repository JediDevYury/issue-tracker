# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager is **bun** (see `bun.lock`).

- `bun install` — install dependencies
- `bun run dev` — start Next.js dev server on http://localhost:3000
- `bun run build` — production build
- `bun run start` — run the production build
- `bun run typecheck` — `tsc --noEmit` (there is no test runner or linter configured)

## Architecture

Next.js 15 App Router + React 19 kanban board. State is **in-memory only**, so everything resets on server restart.

### Server-side store (`lib/store.ts`)

A single `IssueStore` class instance backs every API route. The instance is cached on `globalThis.__issueStore` so Next.js dev hot-reloads don't wipe state mid-session. It seeds three example issues in its constructor.

Ordering rules encoded in the store:
- `create` assigns `order = max(order in target column) + 1`.
- `update` auto-bumps `order` to the end of the new column when `status` changes and no explicit `order` is given.
- `reorder(status, orderedIds)` rewrites both `status` and `order` for every id in the list, using the array index as the new order.

### API routes (`app/api/**`)

Thin wrappers around the store. Dynamic route params are Promises (Next 15 convention): `const { id } = await params;`.

- `GET/POST /api/issues`
- `GET/PATCH/DELETE /api/issues/:id`
- `PUT /api/columns/:status/reorder` — body `{ orderedIds: string[] }`, replaces the column's ordering wholesale

### Client board (`components/Board.tsx`)

Single client component owns the full `issues` array and derives per-column lists via `byStatus` memo. Drag-and-drop uses `@dnd-kit/core` + `@dnd-kit/sortable`:

- `handleDragOver` moves an issue between columns **optimistically in local state only** — no network call. This is what makes cross-column drags feel instant.
- `handleDragEnd` computes the final `orderedIds` for the destination column, updates local state, then `PUT`s `/api/columns/:status/reorder` to persist. A cross-column drag therefore produces exactly one network request (the reorder) — the interim `PATCH` is skipped.
- The `IssueCard` status dropdown uses a separate `PATCH /api/issues/:id` path via `handleStatusChange`.

Column droppable ids are the `Status` strings themselves (`"backlog" | "todo" | "in_progress" | "done"`), so `findContainer` has to disambiguate: if the id matches a status it's the column, otherwise it's an issue and we look up its status.

### Types (`lib/types.ts`)

`STATUSES` is the single source of truth for column order and labels — iterate it rather than hardcoding the four statuses elsewhere.

## Conventions

- Import alias `@/*` → repo root (configured in `tsconfig.json`).
- Styling is plain CSS in `app/globals.css`, referenced by class names. No CSS modules or Tailwind.
- The `documents/` directory contains user notes unrelated to the app — don't treat it as source.
