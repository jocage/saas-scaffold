# AI Coding Tool Rules

`AGENTS.md` and `ARCHITECTURE.md` are ALWAYS generated. Tool-specific files based on selection.

## `AGENTS.md` (always)

```markdown
# Agents

## Project overview

SaaS app built with Next.js 16+ (App Router), TypeScript (strict), Drizzle ORM + PostgreSQL,
Better Auth, Tailwind CSS 4.

## Key conventions

### File structure
- Server components default. `"use client"` only for hooks/browser APIs.
- Server actions in `_actions/` directories or inline.
- Route-local components use `_components/` prefix.
- Shared UI in `src/components/ui/`.

### Code style
- Double quotes, no trailing commas, 88-char lines (Prettier).
- `import type { ... }` for type imports.
- No barrel exports. Import from specific files.
- Path alias: `@/` → `src/`.

### Database
- Schema: `src/lib/db/schema.ts` (source of truth).
- `pnpm db:generate` after changes, `pnpm db:push` for quick dev.

### Auth
- Config: `src/lib/auth.ts` (server), `src/lib/auth-client.ts` (client).
- Handler: `src/app/api/auth/[...all]/route.ts`.
- `getServerSession()` in server components.
- Protected routes defined in `src/proxy.ts` (Next.js 16 proxy, NOT middleware.ts).

### Proxy (Next.js 16 — replaces deprecated middleware.ts)
- File: `src/proxy.ts`. Export: `export function proxy()`.
- Runtime: Node.js (not Edge). Do NOT create `middleware.ts`.
- Use for auth guards, redirects, header modification.
- Do NOT use for heavy logic, database queries, or session validation.

### Billing
- Abstraction in `src/lib/billing/`. Never import Stripe/Polar directly.
- Plans in `src/lib/billing/config.ts`.
- Use lazy initialization for clients (no module-level `new Stripe()`).

### Testing
- Unit: Vitest (`*.test.ts`). E2E: Playwright (`e2e/*.spec.ts`).
- `pnpm test` / `pnpm test:e2e`.

### Environment
- Type-safe env: `src/env.ts`. Copy `.env.example` → `.env.local`.
- NEVER use `process.env.X!` at module level for third-party clients.

## Common tasks

### Add a page
1. Create `src/app/(app)/your-page/page.tsx`
2. Add `loading.tsx` + `error.tsx`

### Add a table
1. Define in `src/lib/db/schema.ts`
2. `pnpm db:generate` → `pnpm db:migrate`

### Add a server action
1. `_actions/your-action.ts` with `"use server"`
2. Validate with Zod
```

## `ARCHITECTURE.md` (always)

Generate dynamically based on config. Include: architecture variant, directory tree,
data flow (request → proxy → route → DB), key abstractions, module dependencies.

## `.cursor/rules/general.mdc` (if Cursor)

```markdown
---
description: General project conventions
globs: ["**/*.ts", "**/*.tsx"]
---
- Server components default. "use client" only when needed.
- `import type { ... }` for types.
- `@/` path alias. No barrel exports.
- Double quotes, no trailing commas.
- Next.js 16: use `proxy.ts` NOT `middleware.ts`.
```

## `.cursor/rules/database.mdc` (if Cursor)

```markdown
---
description: Database conventions
globs: ["**/db/**", "**/schema*"]
---
- Schema is source of truth. No manual SQL.
- `drizzle-kit generate` for migrations.
- All tables: `createdAt` + `updatedAt` timestamps.
- IDs: `text("id").primaryKey().$defaultFn(() => crypto.randomUUID())`.
```

## `.cursor/rules/auth.mdc` (if Cursor)

```markdown
---
description: Auth and proxy patterns
globs: ["**/auth*", "**/proxy*", "**/sign-*/**"]
---
- Server: `src/lib/auth.ts`. Client: `src/lib/auth-client.ts`.
- `getServerSession()` server-side. `useSession()` client-side.
- Protected routes in `src/proxy.ts` (NOT middleware.ts — deprecated in Next.js 16).
```

## `CLAUDE.md` (if Claude Code)

```markdown
# Claude Code

## Commands
- `pnpm dev` / `pnpm build` / `pnpm lint` / `pnpm typecheck` / `pnpm test`

## Patterns
- Server components default. Type imports. `@/` alias.
- Drizzle schema in `src/lib/db/schema.ts`.
- Auth: Better Auth `src/lib/auth.ts`. Billing: `src/lib/billing/`.
- Proxy: `src/proxy.ts` (NOT middleware.ts). Export `proxy()` function.

## Style
- Double quotes, no trailing commas, 88-char width. No barrel exports. Tailwind only.
```

## `.gemini/GEMINI.md` (if Gemini)

```markdown
# Gemini Code Assist
See `AGENTS.md` in the project root for all conventions and guidelines.
```
