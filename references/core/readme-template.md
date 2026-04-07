# README Template

Generate as `README.md`. Replace `{{placeholders}}`. Include conditional sections only when selected.

---

```markdown
# {{project-name}}

{{one-line description}}

## Tech Stack

| Layer | Technology |
|-------|-----------| 
| Framework | Next.js {{version}} (App Router, React {{version}}) |
| Language | TypeScript {{version}} (strict) |
| Database | Drizzle ORM {{version}} + PostgreSQL ({{driver}}) |
| Auth | Better Auth {{version}} ({{strategy}}) |
| API | {{api-description}} |
| Billing | {{billing or "—"}} |
| Email | {{email or "—"}} |
| Styling | Tailwind CSS {{version}} |
| Testing | Vitest + Playwright |
| Deploy | {{target}} |

## Getting Started

### Prerequisites
- Node.js 22+, {{pm}}, PostgreSQL 16+

### Setup

\`\`\`bash
git clone {{repo}} && cd {{project-name}}
{{pm}} install
cp .env.example .env.local   # fill in secrets
docker compose up db -d       # or use cloud Postgres
{{pm}} db:push
{{pm}} dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000). Sign up at `/sign-up`.

## Scripts

| Command | Description |
|---------|-------------|
| `{{pm}} dev` | Dev server (Turbopack) |
| `{{pm}} build` | Production build |
| `{{pm}} lint` | ESLint |
| `{{pm}} typecheck` | TypeScript check |
| `{{pm}} test` | Unit tests (Vitest) |
| `{{pm}} test:e2e` | E2E tests (Playwright) |
| `{{pm}} db:generate` | Generate migrations |
| `{{pm}} db:push` | Push schema (dev) |
| `{{pm}} db:studio` | Drizzle Studio |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `BETTER_AUTH_SECRET` | Min 32 chars (`openssl rand -hex 32`) |
| `BETTER_AUTH_URL` | App URL |
| `NEXT_PUBLIC_APP_URL` | Public app URL |
{{#if stripe}}
| `STRIPE_SECRET_KEY` | `sk_test_...` |
| `STRIPE_WEBHOOK_SECRET` | Webhook signing secret |
{{/if}}
{{#if polar}}
| `POLAR_ACCESS_TOKEN` | Polar token |
{{/if}}
{{#if resend}}
| `RESEND_API_KEY` | `re_...` |
{{/if}}
{{#if github-oauth}}
| `GITHUB_CLIENT_ID` / `_SECRET` | OAuth app credentials |
{{/if}}
{{#if google-oauth}}
| `GOOGLE_CLIENT_ID` / `_SECRET` | OAuth credentials |
{{/if}}

## Project Structure

\`\`\`
{{insert tree from chosen architecture reference}}
\`\`\`

## Auth

[Better Auth](https://better-auth.com) — `src/lib/auth.ts` (server), `src/lib/auth-client.ts` (client).
Protected routes are defined in `src/proxy.ts` (Next.js 16 proxy, replaces deprecated middleware.ts).
{{#if github-oauth}}GitHub callback: `{{url}}/api/auth/callback/github`{{/if}}
{{#if google-oauth}}Google callback: `{{url}}/api/auth/callback/google`{{/if}}

{{#if billing}}
## Billing

Provider abstraction: `src/lib/billing/`. Plans: `src/lib/billing/config.ts`.
{{#if stripe}}Webhook: `{{url}}/api/webhooks/stripe`. Local: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`{{/if}}
{{/if}}

{{#if trpc}}
## API (tRPC)

Router: `src/lib/trpc/routers/_app.ts` · Endpoint: `/api/trpc`
\`\`\`tsx
const { data } = trpc.user.me.useQuery();
\`\`\`
{{/if}}

{{#if graphql}}
## API (GraphQL)

Schema: `src/lib/graphql/schema.ts` · Endpoint: `/api/graphql`
After changes: `{{pm}} codegen`
{{/if}}

## Database

Schema: `src/lib/db/schema.ts`. After changes: `{{pm}} db:generate` → `{{pm}} db:migrate`.

## Deployment

{{#if vercel}}`npx vercel` — set env vars in dashboard.{{/if}}
{{#if docker}}`docker compose up --build`{{/if}}

## AI Agent Setup

\`\`\`bash
{{pm}} run setup:skills
\`\`\`

## License

MIT
```

---

**Notes:** `{{pm}}` = `pnpm`/`npm run`/`bun`. Keep under 200 lines. Insert actual tree from arch ref.
