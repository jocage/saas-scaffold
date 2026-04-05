# saas-scaffold

> An AI agent skill that scaffolds production-ready SaaS applications with Next.js, TypeScript, Drizzle ORM, Better Auth, and more.

One skill. 13 questions. A complete SaaS starter — auth, billing, email, database, tests, CI/CD, and AI agent rules — generated and ready to run.

## What is this?

`saas-scaffold` is an [Agent Skill](https://skills.sh) — a packaged set of instructions that AI coding agents (Claude Code, Cursor, Copilot, Codex, etc.) can use to generate a fully configured SaaS project from scratch.

Instead of cloning a boilerplate and ripping out what you don't need, the agent asks you 13 config questions and generates exactly the stack you chose.

## Stack

| Layer | Options |
|-------|---------|
| **Framework** | Next.js 16+ (App Router, React 19, server components) |
| **Language** | TypeScript 6+ (strict mode) |
| **Database** | Drizzle ORM + PostgreSQL (`pg`, `postgres.js`, or Supabase) |
| **Auth** | Better Auth (email/password, GitHub OAuth, Google OAuth) |
| **API** | Server Actions, tRPC, GraphQL (Yoga + Pothos), or HTTP route handlers |
| **Data fetching** | TanStack React Query (optional, auto-included with tRPC) |
| **Billing** | Stripe, Polar, both, or none |
| **Email** | Resend + React Email, or none |
| **Styling** | Tailwind CSS 4 |
| **Testing** | Vitest + Playwright |
| **Deploy** | Vercel or Docker |
| **CI/CD** | GitHub Actions |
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

Copy the `saas-scaffold/` folder into your agent's skills directory:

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
2. **Look up latest package versions** — searches npm to ensure you get the newest stable releases
3. **Generate the full project** — 15-20+ files including package.json, tsconfig, schema, auth, billing, routes, middleware, tests, CI, and README
4. **Walk you through setup** — env vars, database, first run

## What gets generated

```
my-saas-app/
├── src/
│   ├── app/
│   │   ├── (auth)/sign-in/page.tsx
│   │   ├── (auth)/sign-up/page.tsx
│   │   ├── (marketing)/page.tsx
│   │   ├── (marketing)/pricing/page.tsx
│   │   ├── (app)/dashboard/page.tsx
│   │   ├── (app)/settings/page.tsx
│   │   ├── (app)/billing/page.tsx
│   │   ├── api/auth/[...all]/route.ts
│   │   └── api/webhooks/stripe/route.ts
│   ├── lib/
│   │   ├── auth.ts              # Better Auth server config
│   │   ├── auth-client.ts       # Better Auth React client
│   │   ├── db/schema.ts         # Drizzle schema (source of truth)
│   │   ├── db/index.ts          # DB client
│   │   ├── billing/             # Stripe/Polar abstraction
│   │   ├── email/               # Resend + templates
│   │   ├── trpc/                # tRPC routers (if selected)
│   │   └── utils.ts
│   ├── components/providers.tsx  # React Query / tRPC provider
│   ├── middleware.ts
│   └── env.ts                   # Type-safe env vars
├── e2e/landing.spec.ts
├── drizzle.config.ts
├── vitest.config.ts
├── playwright.config.ts
├── .github/workflows/ci.yml
├── AGENTS.md
├── CLAUDE.md
├── .env.example
├── README.md
└── package.json
```

The exact structure depends on your choices (architecture, API layer, billing provider, etc.).

## Skill structure

```
saas-scaffold/
├── SKILL.md                          # Main skill file (~2.5K tokens)
└── references/
    ├── core/                         # Shared patterns (loaded always)
    │   ├── base-structure.md         # package.json, tsconfig, eslint, prettier, env, CI
    │   ├── readme-template.md        # Generated README template
    │   ├── auth-patterns.md          # Better Auth setup
    │   ├── billing-patterns.md       # Stripe/Polar abstraction
    │   ├── testing-patterns.md       # Vitest + Playwright
    │   ├── deploy-targets.md         # Vercel + Docker
    │   ├── templates.md              # Blank + Dashboard UI
    │   └── ai-rules.md              # AGENTS.md, CLAUDE.md, Cursor rules
    ├── api/                          # Loaded per selection
    │   ├── api-layer.md             # Decision matrix
    │   ├── api-server-actions.md    # Server Actions patterns
    │   ├── api-trpc.md              # tRPC + React Query
    │   ├── api-graphql.md           # Yoga + Pothos
    │   ├── api-http.md              # REST route handlers
    │   └── api-react-query.md       # Standalone React Query
    ├── arch/                         # Loaded per selection
    │   ├── route-colocated.md       # Default App Router layout
    │   ├── feature-first.md         # Domain-oriented features/
    │   └── monorepo-ready.md        # Turborepo layout
    └── providers/
        └── provider-skills.md       # Third-party agent skills catalog
```

References use progressive disclosure — the agent only loads the files relevant to your choices, keeping token usage efficient (~14K tokens typical vs ~20K worst case).

## Provider skills

The generated project can optionally install official agent skills from library maintainers:

| Skill | Source | Auto-included when |
|-------|--------|--------------------|
| Next.js bundled docs | Next.js 16.2+ | Always |
| React best practices | `vercel-labs/agent-skills` | Always |
| Web design guidelines | `vercel-labs/agent-skills` | Always |
| shadcn/ui | `shadcn/ui` | Component library selected |
| Stripe | `stripe/agent-skills` | Billing = Stripe |
| Supabase Postgres | `supabase/agent-skills` | DB = Supabase |
| tRPC | `@tanstack/intent` | API = tRPC |
| Better Auth | `better-auth/skills` | Always |

Or install everything at once with [autoskills](https://github.com/midudev/autoskills):

```bash
npx autoskills
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT — see [LICENSE](LICENSE).
