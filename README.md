# saas-scaffold

> An AI agent skill that scaffolds production-ready SaaS applications with Next.js, TypeScript, Drizzle ORM, Better Auth, and more.

One skill. 13 questions. A complete SaaS starter — auth, billing, email, database, tests, CI/CD, and AI agent rules — generated, formatted, and ready to run.

## What is this?

`saas-scaffold` is an [Agent Skill](https://skills.sh) — a packaged set of instructions that AI coding agents (Claude Code, Cursor, Copilot, Codex, etc.) use to generate a fully configured SaaS project from scratch.

Instead of cloning a boilerplate and ripping out what you don't need, the agent asks you 13 config questions and generates exactly the stack you chose. The generated project is install-ready: dependencies resolved, code formatted, types checked, and `.env.local` pre-filled with working dev defaults.

## Stack

| Layer | Options |
|-------|---------|
| **Framework** | Next.js 16+ (App Router, React 19, server components) |
| **Language** | TypeScript 6+ (strict mode, `noUncheckedIndexedAccess`) |
| **Database** | Drizzle ORM + PostgreSQL (`pg`, `postgres.js`, or Supabase) |
| **Auth** | Better Auth (email/password, GitHub OAuth, Google OAuth) |
| **API** | Server Actions, tRPC, GraphQL (Yoga + Pothos), or HTTP route handlers |
| **Data fetching** | TanStack React Query (optional, auto-included with tRPC) |
| **Billing** | Stripe, Polar, both, or none |
| **Email** | Resend + React Email, or none |
| **Styling** | Tailwind CSS 4 (CSS-based config, `@theme` design tokens, PostCSS) |
| **Testing** | Vitest + Playwright |
| **Deploy** | Vercel or Docker (multi-stage Dockerfile + docker-compose) |
| **CI/CD** | GitHub Actions (lint → typecheck → format → test → build) |
| **AI rules** | AGENTS.md, CLAUDE.md, Cursor rules, Gemini rules |

## Install

### Claude Code

```bash
npx skills add jocage/saas-scaffold
```

### Cursor

```bash
npx skills add jocage/saas-scaffold -a cursor
```

### All agents at once

```bash
npx skills add jocage/saas-scaffold -a '*'
```

### Manual install

```bash
# Claude Code (project-level)
cp -r saas-scaffold .claude/skills/saas-scaffold

# Claude Code (global)
cp -r saas-scaffold ~/.claude/skills/saas-scaffold

# Cursor
cp -r saas-scaffold .cursor/skills/saas-scaffold
```

## Usage

Once installed, just ask your agent:

```
Create a new SaaS app
```

or be more specific:

```
Scaffold a SaaS dashboard with tRPC, Stripe billing, GitHub OAuth, and deploy to Vercel
```

The agent will:

1. **Ask 13 config questions** — template, architecture, package manager, database driver, billing, auth strategy, email, API layer, data fetching, deploy target, AI tool rules, provider skills, and optional extras
2. **Look up latest package versions** — searches npm for the newest stable releases
3. **Generate the full project** — 20+ files including package.json, tsconfig, Tailwind CSS 4, Drizzle schema, auth, billing, routes, proxy, tests, CI, and README
4. **Run post-generation checks** — install deps, format (Prettier), lint (ESLint), type-check (tsc), generate `.env.local`
5. **Hand off a working project** — passes `install → format → lint → typecheck` with zero manual fixes

## What gets generated

```
my-saas-app/
├── src/
│   ├── app/
│   │   ├── globals.css            # Tailwind CSS 4 with @theme design tokens
│   │   ├── layout.tsx             # Root layout (imports globals.css)
│   │   ├── (auth)/sign-in/page.tsx
│   │   ├── (auth)/sign-up/page.tsx
│   │   ├── (marketing)/page.tsx   # Styled landing page
│   │   ├── (marketing)/pricing/page.tsx
│   │   ├── (app)/dashboard/page.tsx
│   │   ├── (app)/settings/page.tsx
│   │   ├── (app)/billing/page.tsx
│   │   ├── api/auth/[...all]/route.ts
│   │   └── api/webhooks/stripe/route.ts
│   ├── lib/
│   │   ├── auth.ts                # Better Auth server config
│   │   ├── auth-client.ts         # Better Auth React client
│   │   ├── auth-server.ts         # getServerSession() helper
│   │   ├── db/schema.ts           # Drizzle schema (source of truth)
│   │   ├── db/index.ts            # DB client
│   │   ├── billing/               # Stripe/Polar provider abstraction
│   │   ├── email/                 # Resend + templates
│   │   ├── trpc/                  # tRPC routers (if selected)
│   │   └── utils.ts               # cn() helper
│   ├── components/providers.tsx    # React Query / tRPC provider
│   ├── proxy.ts                   # Next.js 16 proxy (auth guards, redirects)
│   └── env.ts                     # Type-safe env vars (Zod)
├── e2e/landing.spec.ts
├── postcss.config.mjs             # @tailwindcss/postcss plugin
├── drizzle.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── .github/workflows/ci.yml
├── AGENTS.md                      # AI agent conventions
├── CLAUDE.md                      # Claude Code instructions
├── .env.example                   # All env vars documented
├── .env.local                     # Working dev defaults (gitignored)
├── README.md                      # Project README with setup guide
└── package.json
```

The exact structure depends on your choices (architecture, API layer, billing provider, etc.).

## What makes this different from a boilerplate

| Boilerplate | saas-scaffold |
|-------------|---------------|
| Clone → delete what you don't need | Agent asks what you want → generates only that |
| Versions pinned at publish time | Agent searches npm for latest stable versions |
| One-size-fits-all structure | 3 architecture options (colocated, feature-first, monorepo) |
| Manual setup, hope it works | Post-generation checks: format, lint, typecheck, `.env.local` |
| README says "configure Tailwind" | Tailwind CSS 4 works out of the box (PostCSS + `@theme` + globals.css) |
| No AI context | AGENTS.md + tool-specific rules + provider skills |

## Skill structure

```
saas-scaffold/
├── SKILL.md                          # Main entry point (~2.5K tokens)
└── references/
    ├── core/                         # Always loaded
    │   ├── base-structure.md         # package.json, tsconfig, Tailwind CSS 4, PostCSS, env, CI
    │   ├── readme-template.md        # Generated project README template
    │   ├── auth-patterns.md          # Better Auth setup
    │   ├── billing-patterns.md       # Stripe/Polar abstraction
    │   ├── testing-patterns.md       # Vitest + Playwright
    │   ├── deploy-targets.md         # Vercel + Docker
    │   ├── templates.md              # Blank + Dashboard UI
    │   └── ai-rules.md              # AGENTS.md, CLAUDE.md, Cursor rules
    ├── api/                          # Loaded per selection
    │   ├── api-layer.md             # Decision matrix + routing
    │   ├── api-server-actions.md    # Server Actions patterns
    │   ├── api-trpc.md              # tRPC + React Query
    │   ├── api-graphql.md           # GraphQL Yoga + Pothos
    │   ├── api-http.md              # REST route handlers
    │   └── api-react-query.md       # Standalone React Query
    ├── arch/                         # Loaded per selection
    │   ├── route-colocated.md       # Default App Router layout
    │   ├── feature-first.md         # Domain-oriented features/
    │   └── monorepo-ready.md        # Turborepo layout
    └── providers/
        └── provider-skills.md       # Official skills from Vercel, Stripe, Supabase, etc.
```

References use progressive disclosure — the agent loads only the files relevant to your choices (~14K tokens typical vs ~20K worst case).

## Provider skills

The generated project can optionally install official agent skills from library maintainers:

| Skill | Source | Auto-included when |
|-------|--------|--------------------|
| Next.js bundled docs | Next.js 16.2+ | Always |
| React best practices | `vercel-labs/agent-skills` | Always |
| Web design guidelines | `vercel-labs/agent-skills` | Always |
| React composition | `vercel-labs/agent-skills` | Always |
| Better Auth | `better-auth/skills` | Always |
| shadcn/ui | `shadcn/ui` | Component library selected |
| Stripe best practices | `stripe/agent-skills` | Billing = Stripe |
| Supabase Postgres | `supabase/agent-skills` | DB = Supabase |
| tRPC | `@tanstack/intent` | API = tRPC |
| Vercel deploy | `vercel-labs/agent-skills` | Deploy = Vercel |

Or install everything at once with [autoskills](https://github.com/midudev/autoskills):

```bash
npx autoskills
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT — see [LICENSE](LICENSE).
