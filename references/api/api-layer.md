# API Layer — Overview

The API layer choice determines how the frontend talks to the backend.
Read ONLY the reference file(s) matching the user's selection.

## Decision matrix

| Approach | Best for | Trade-offs |
|----------|----------|------------|
| **Server Actions only** | Form-heavy, content sites, simple SaaS | Simplest; tightly coupled to Next.js; no external API |
| **tRPC** | Data-intensive dashboards, multi-client apps | E2E type safety; request batching; JS/TS clients only |
| **GraphQL** | Complex data graphs, public APIs, mobile + web | Flexible queries; requires codegen; more boilerplate |
| **HTTP route handlers** | REST APIs, webhooks, third-party integrations | Framework-agnostic; manual type safety |

## Which reference to read

| User selection | Read |
|---------------|------|
| Server Actions | `references/api/api-server-actions.md` |
| tRPC | `references/api/api-trpc.md` (includes React Query setup) |
| GraphQL | `references/api/api-graphql.md` |
| HTTP | `references/api/api-http.md` |
| React Query (standalone) | `references/api/api-react-query.md` |

If tRPC is selected, skip `api-react-query.md` — it is already embedded in `api-trpc.md`.

## Combination patterns

| Combo | Use case |
|-------|----------|
| Server Actions + React Query | Default SaaS: server-side reads, optimistic client mutations |
| tRPC + Server Actions | tRPC for reads/complex mutations, Server Actions for simple forms |
| HTTP handlers + tRPC | Public REST API + internal typesafe procedures |
| GraphQL + Server Actions | GraphQL for external/mobile clients, Server Actions for web forms |

When generating, if multiple API layers are selected, scaffold all of them and
document the intended separation in `AGENTS.md`.
