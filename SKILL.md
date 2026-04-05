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
| **Blank** | `blank` | Minimal shell: auth, billing, email, protected routes. Full control. |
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
| **bun** | `bun` | Experimental. Fastest, but ecosystem parity WIP. |

### 1.4 Database / Postgres driver

| Choice | Key | Description |
|--------|-----|-------------|
| **pg** | `pg` | Battle-tested `node-postgres`. Recommended. |
| **postgres.js** | `postgres.js` | Modern ESM-native driver, great for serverless. |
| **Supabase** | `supabase` | Managed Postgres via Supabase. Drizzle still used as query layer. |
| **None** | `db-none` | Scaffold DB layer with a placeholder driver. |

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

If tRPC is selected → React Query is auto-included.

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

Official skills from library maintainers. See `references/providers/provider-skills.md`
for install commands and details.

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
| Stripe SDK upgrade | `stripe/agent-skills` | Billing = stripe |
| Supabase Postgres | `supabase/agent-skills` | DB = supabase |
| tRPC | `@tanstack/intent` | API = tRPC |
| Vercel deploy | `vercel-labs/agent-skills` | Deploy = vercel |
| View Transitions | `vercel-labs/agent-skills` | Optional |

Alternative: `npx autoskills` auto-detects stack and installs all relevant skills.

### 1.13 Optional extras (toggleable)

| Extra | Key | Description |
|-------|-----|-------------|
| Analytics (PostHog) | `analytics-posthog` | Client + server events, cookie consent |
| Feature flags (PostHog) | `flags-posthog` | Feature flag hooks + server eval |
| Rate limiting (Upstash) | `rate-limit` | Redis rate limiting middleware |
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

**Always** run a web search to confirm actual latest before emitting `package.json`.

---

## Step 3 — Generate the project

Read the reference files matching the user's selections BEFORE generating code.

### Reference files

```
references/
├── core/
│   ├── base-structure.md      ← Always read
│   ├── readme-template.md     ← Always read (for final README.md)
│   ├── auth-patterns.md       ← Always read
│   ├── billing-patterns.md    ← When billing ≠ none
│   ├── testing-patterns.md    ← Always read
│   ├── deploy-targets.md      ← Always read
│   ├── templates.md           ← Always read
│   └── ai-rules.md            ← Always read
├── api/
│   ├── api-layer.md           ← Always read (decision matrix + routing)
│   ├── api-server-actions.md  ← API = server-actions
│   ├── api-trpc.md            ← API = trpc (includes React Query)
│   ├── api-graphql.md         ← API = graphql
│   ├── api-http.md            ← API = http
│   └── api-react-query.md     ← React Query AND NOT tRPC
├── arch/
│   ├── route-colocated.md     ← Arch = route-colocated
│   ├── feature-first.md       ← Arch = feature-first
│   └── monorepo-ready.md      ← Arch = monorepo-ready
└── providers/
    └── provider-skills.md     ← Always read (setup:skills + autoskills)
```

### Generation order

1. `package.json` with resolved versions
2. `tsconfig.json` (strict mode)
3. Tailwind CSS 4 config
4. ESLint 9 flat config + Prettier config (`.prettierrc`)
5. Drizzle config + schema + initial migration
6. Better Auth setup (`auth.ts`, `auth-client.ts`, `auth-server.ts`)
7. API layer (tRPC routers / GraphQL schema / HTTP routes)
8. React Query provider (if enabled)
9. Billing abstraction (`src/lib/billing/`)
10. Email abstraction (`src/lib/email/`)
11. Routes and pages (per template choice)
12. Middleware (`src/middleware.ts`)
13. CI/CD (`.github/workflows/ci.yml`)
14. AI rules (AGENTS.md, ARCHITECTURE.md, tool-specific files)
15. Provider skills `setup:skills` script in `package.json`
16. Deploy config (`vercel.json` / `Dockerfile` + `docker-compose.yml`)
17. `.env.example` with all required vars documented
18. `.env.local` — **copy from `.env.example` and fill with working dev defaults**
19. `README.md` (from `readme-template.md`)

### Post-generation checks (run before presenting to user)

After all files are generated, run these steps in order:

1. **Install dependencies** — run `{{pm}} install` to generate lockfile
2. **Format all code** — run `{{pm}} format` (Prettier) to ensure consistent style
3. **Lint check** — run `{{pm}} lint` and fix any issues
4. **Type check** — run `{{pm}} typecheck` and fix any errors
5. **Verify build** — run `{{pm}} build` (requires working env vars)
6. **Create `.env.local`** — copy `.env.example` and fill dev defaults:
   - `DATABASE_URL` → `postgresql://postgres:postgres@localhost:5432/{{project-name}}`
   - `BETTER_AUTH_SECRET` → generate random 32-char hex
   - `BETTER_AUTH_URL` → `http://localhost:3000`
   - `NEXT_PUBLIC_APP_URL` → `http://localhost:3000`
   - Billing/email/OAuth keys → leave as placeholders with `# TODO: fill in` comments

If any step fails, fix the issue before presenting the project. The goal is that
the user receives a project that passes `install → format → lint → typecheck`
out of the box with zero manual fixes.

### Key conventions

- Server components by default. `"use client"` only for hooks/browser APIs.
- Drizzle schema = single source of truth.
- Type-safe env via `@t3-oss/env-nextjs` or Zod schema in `src/env.ts`.
- No barrel exports. Import from specific files.
- Double quotes, no trailing commas, 88-char line width.
- Path alias: `@/` → `src/`.
- Every route group: `error.tsx` + `loading.tsx`.

---

## Step 4 — Hand off to user

Present the project folder via `present_files` and walk the user through:

1. Check that `.env.local` exists and has sane defaults
2. Start Postgres — `docker compose up db -d` (if Docker) or use cloud DB
3. Push schema — `{{pm}} db:push`
4. Start dev server — `{{pm}} dev`
5. Visit `http://localhost:3000` — should see landing page
6. Create account at `/sign-up`, verify auth flow works
7. (Optional) Install provider skills — `{{pm}} run setup:skills` or `npx autoskills`

Confirm with the user that the project runs. If there are errors, fix them
immediately — the user should never have to debug generated code.
