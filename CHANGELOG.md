# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.1.0] - 2026-04-05

### Added

- Initial release
- 13 configuration questions covering template, architecture, package manager, database, billing, auth, email, API layer, data fetching, deploy target, AI tool rules, provider skills, and optional extras
- Template options: Blank, Dashboard
- Architecture options: Route Colocated, Feature First, Monorepo Ready (Turborepo)
- Package managers: pnpm, npm, bun
- Database drivers: pg, postgres.js, Supabase, none
- Billing providers: Stripe, Polar, both, none
- Auth strategies: Email/Password, +GitHub, +Google, +GitHub+Google
- Email providers: Resend, none
- API layer options: Server Actions, tRPC, GraphQL (Yoga + Pothos), HTTP Route Handlers
- Client data fetching: TanStack React Query, none
- Deploy targets: Vercel, Docker
- AI coding tool rules: AGENTS.md, CLAUDE.md, Cursor rules, Gemini rules
- Provider agent skills integration: Next.js, React, shadcn/ui, Stripe, Supabase, tRPC, Better Auth, Vercel, autoskills
- Optional extras: PostHog analytics/flags, Upstash rate limiting, UploadThing uploads, Trigger.dev jobs, Sentry monitoring, OpenAPI spec
- Version resolution step that searches npm for latest stable versions before generating
- README template with conditional sections based on config choices
- 19 reference files organized into core/, api/, arch/, providers/ subdirectories
