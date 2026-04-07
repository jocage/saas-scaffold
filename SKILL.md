---
name: saas-scaffold
description: >
  Scaffold a production-ready SaaS application from scratch using Next.js (App Router),
  TypeScript, Drizzle ORM, Better Auth, Stripe/Polar billing, and Resend email.
  Use this skill whenever the user wants to start a new SaaS project, bootstrap a web app
  with auth and billing, create a subscription-based product, generate a Next.js starter
  with authentication, set up a dashboard app, or scaffold any full-stack TypeScript web
  application. Also trigger when the user mentions "SaaS boilerplate", "SaaS starter",
  "SaaS template", "subscription app", "create a new app with auth and payments",
  "bootstrap a Next.js app", or asks to set up a project with any combination of:
  authentication, billing/payments, email, database, dashboard.
  Even if the user just says "new project" or "start a new app" in a SaaS/web context,
  consider using this skill.
---

# SaaS Scaffold

Generate a complete, opinionated SaaS starter. The output is a working codebase
the user can `git init && pnpm install && pnpm dev` immediately.

---

## Step 1 — Gather configuration

Collect user preferences. Present each group as a question with the recommended
default highlighted.

### 1.1 Template

| Choice | Key | Description |
|--------|-----|-------------|
| **Blank** | `blank` | Minimal shell: auth, billing, email, protected routes. |
| **Dashboard** | `dashboard` | App shell with sidebar, overview UI, settings, protected flows. |

### 1.2 Architecture

| Choice | Key | Description |
|--------|-----|-------------|
| **Route Colocated** | `route-colocated` | Default App Router — components/actions near their route. |
| **Feature First** | `feature-first` | Domain-oriented `src/features/` for larger products. |
| **Monorepo Ready** | `monorepo-ready` | Turborepo layout with `apps/` and `packages/`. |

### 1.3 Package manager

| Choice | Key | Description |
|--------|-----|-------------|
| **pnpm** | `pnpm` | Recommended. Fast, monorepo-friendly. |
| **npm** | `npm` | Broadest availability. |
| **bun** | `bun` | Experimental. Fastest, ecosystem parity WIP. |

### 1.4 Database / Postgres driver

| Choice | Key | Description |
|--------|-----|-------------|
| **pg** | `pg` | Battle-tested `node-postgres`. Recommended. |
| **postgres.js** | `postgres.js` | Modern ESM-native, great for serverless. |
| **Supabase** | `supabase` | Managed Postgres. Drizzle still used as query layer. |
| **None** | `db-none` | Placeholder driver — user wires their own. |

### 1.5 Billing

| Choice | Key | Description |
|--------|-----|-------------|
| **Stripe** | `stripe` | Industry standard. Recommended. |
| **Polar** | `polar` | Developer-focused, simpler API. |
| **Both** | `both` | Keep both provider entrypoints. |
| **None** | `billing-none` | Skip billing entirely. |

### 1.6 Auth strategy

| Choice | Key | Description |
|--------|-----|-------------|
| **Email + Password** | `email-password` | Recommended default. |
| **+ GitHub** | `email-password+github` | Add GitHub OAuth. |
| **+ Google** | `email-password+google` | Add Google OAuth. |
| **+ GitHub + Google** | `email-password+github+google` | Both OAuth providers. |

### 1.7 Email

| Choice | Key | Description |
|--------|-----|-------------|
| **Resend** | `resend` | Modern transactional email + React Email. Recommended. |
| **None** | `email-none` | Scaffold disabled — user plugs in later. |

### 1.8 API layer (multi-select)

| Choice | Key | Description |
|--------|-----|-------------|
| **Server Actions** | `server-actions` | Default. `"use server"` for mutations, server components for reads. |
| **tRPC** | `trpc` | E2E typesafe API, request batching. Built on React Query. |
| **GraphQL** | `graphql` | Yoga + Pothos. Schema-first, codegen for client types. |
| **HTTP Route Handlers** | `http` | Plain REST endpoints. Framework-agnostic. |

### 1.9 Client data fetching

| Choice | Key | Description |
|--------|-----|-------------|
| **React Query** | `react-query` | TanStack React Query — caching, refetch, optimistic updates. |
| **None** | `fetching-none` | Native fetch / server components only. |

If tRPC selected → React Query auto-included.

### 1.10 Deploy target

| Choice | Key | Description |
|--------|-----|-------------|
| **Vercel** | `vercel` | Zero-config Next.js deployment. Recommended. |
| **Docker** | `docker` | Self-hosted. Dockerfile + docker-compose. |

### 1.11 AI coding tool rules

`AGENTS.md` and `ARCHITECTURE.md` always included.

| Choice | Key | Files |
|--------|-----|-------|
| **Cursor** | `cursor` | `.cursor/rules/*.mdc` |
| **Claude Code** | `claude-code` | `CLAUDE.md` |
| **Gemini** | `gemini` | `.gemini/GEMINI.md` |
| **Copilot / Codex** | `copilot` | Uses shared `AGENTS.md` |

Default: all enabled.

### 1.12 Provider agent skills (toggleable)

Official skills from library maintainers. See `references/providers/provider-skills.md`.

**Always included:**

| Skill | Source |
|-------|--------|
| Next.js bundled docs | Built into Next.js 16.2+ |
| React best practices (40+ rules) | `vercel-labs/agent-skills` |
| Web design guidelines (100+ rules) | `vercel-labs/agent-skills` |
| React composition patterns | `vercel-labs/agent-skills` |
| Better Auth | `better-auth/skills` |

**Conditional on stack:**

| Skill | Source | When |
|-------|--------|------|
| shadcn/ui | `shadcn/ui` (official) | User wants component library |
| Stripe best practices | `stripe/agent-skills` | Billing = stripe |
| Supabase Postgres | `supabase/agent-skills` | DB = supabase |
| tRPC | `@tanstack/intent` | API = tRPC |
| Vercel deploy | `vercel-labs/agent-skills` | Deploy = vercel |

Alternative: `npx autoskills` auto-detects stack and installs all.

### 1.13 Optional extras (toggleable)

| Extra | Key | Description |
|-------|-----|-------------|
| Analytics (PostHog) | `analytics-posthog` | Client + server events, cookie consent |
| Feature flags (PostHog) | `flags-posthog` | Feature flag hooks + server eval |
| Rate limiting (Upstash) | `rate-limit` | Redis rate limiting via Upstash |
| File uploads (UploadThing) | `uploads` | Presigned S3 URLs |
| Background jobs (Trigger.dev) | `jobs` | Background task scaffold |
| Monitoring (Sentry) | `sentry` | Error tracking + perf monitoring |
| OpenAPI spec | `openapi` | Auto-generated schema from route handlers |

---

## Step 2 — Resolve versions

Look up LATEST stable versions before generating. These snapshots WILL be outdated.

| Package | Snapshot (Apr 2026) |
|---------|---------------------|
| next | 16.2.x |
| react | 19.x |
| typescript | 6.0.x |
| drizzle-orm | 0.45.x |
| better-auth | 1.5.x |
| @trpc/server | 11.x |
| @tanstack/react-query | 5.x |
| graphql-yoga | 5.x |
| tailwindcss | 4.x |
| vitest | 3.x |
| eslint | 9.x |

**Always** web search to confirm actual latest before emitting `package.json`.

---

## Step 3 — Generate the project

Read the reference files matching user's selections BEFORE generating code.

### Reference files

```
references/
├── core/
│   ├── base-structure.md      ← Always read
│   ├── readme-template.md     ← Always read
│   ├── auth-patterns.md       ← Always read
│   ├── billing-patterns.md    ← When billing ≠ none
│   ├── testing-patterns.md    ← Always read
│   ├── deploy-targets.md      ← Always read
│   ├── templates.md           ← Always read
│   └── ai-rules.md            ← Always read
├── api/
│   ├── api-layer.md           ← Always read (routing)
│   ├── api-server-actions.md  ← API = server-actions
│   ├── api-trpc.md            ← API = trpc
│   ├── api-graphql.md         ← API = graphql
│   ├── api-http.md            ← API = http
│   └── api-react-query.md     ← React Query AND NOT tRPC
├── arch/
│   ├── route-colocated.md     ← Arch = route-colocated
│   ├── feature-first.md       ← Arch = feature-first
│   └── monorepo-ready.md      ← Arch = monorepo-ready
└── providers/
    └── provider-skills.md     ← Always read
```

### Generation order

1. `package.json` with resolved versions
2. `tsconfig.json` (strict mode)
3. `postcss.config.mjs` + `src/app/globals.css` (Tailwind CSS 4)
4. ESLint 9 flat config + `.prettierrc`
5. Drizzle config + schema
6. Better Auth setup (`auth.ts`, `auth-client.ts`, `auth-server.ts`)
7. API layer (tRPC / GraphQL / HTTP routes)
8. React Query provider (if enabled)
9. Billing abstraction (`src/lib/billing/`)
10. Email abstraction (`src/lib/email/`)
11. Routes and pages (per template)
12. **Proxy (`src/proxy.ts`)** — Next.js 16 renamed middleware → proxy. Export `proxy()` not `middleware()`. Runtime: Node.js. Do NOT create middleware.ts.
13. CI/CD (`.github/workflows/ci.yml`)
14. AI rules (AGENTS.md, ARCHITECTURE.md, tool-specific)
15. Provider skills `setup:skills` script
16. Deploy config
17. `.env.example` + `.env.local` with working dev defaults
18. `README.md` (from `readme-template.md`)

### Post-generation checks (run before presenting to user)

1. **Install dependencies** — `{{pm}} install`
2. **Format all code** — `{{pm}} format` (Prettier)
3. **Lint** — `{{pm}} lint`, fix any issues
4. **Type check** — `{{pm}} typecheck`, fix any errors
5. **Build** — `{{pm}} build`
6. **`.env.local`** — generate with working dev defaults

If any step fails, fix before presenting. Zero manual fixes for the user.

### Key conventions

- Server components by default. `"use client"` only for hooks/browser APIs.
- Drizzle schema = single source of truth.
- Type-safe env via `@t3-oss/env-nextjs` or Zod in `src/env.ts`.
- No barrel exports. Import from specific files.
- Double quotes, no trailing commas, 88-char line width.
- Path alias: `@/` → `src/`.
- Every route group: `error.tsx` + `loading.tsx`.
- **NEVER initialize third-party clients at module level with `process.env.X!`.** Use lazy `getClient()` functions that read env at call time.
- **Use `src/proxy.ts` NOT `middleware.ts`.** Next.js 16 deprecated middleware.ts and renamed it to proxy.ts. Export `proxy()` function. Runtime is Node.js by default, not Edge.

---

## Step 4 — Hand off to user

Present the project folder via `present_files` and walk the user through:

1. Check `.env.local` exists and has sane defaults
2. Start Postgres — `docker compose up db -d` or cloud DB
3. `{{pm}} db:push`
4. `{{pm}} dev`
5. Visit `http://localhost:3000`
6. Create account at `/sign-up`, verify auth
7. (Optional) `{{pm}} run setup:skills` or `npx autoskills`

Confirm the project runs. If errors — fix immediately.
