# Provider & Library Agent Skills

Agent skills give coding assistants (Claude Code, Cursor, Copilot, etc.) version-matched
docs and best practices for your stack. Install once, agent loads when relevant.

## Install CLI

```bash
npx skills add <owner/repo>                        # all skills from repo
npx skills add <owner/repo> --skill <skill-name>   # specific skill
```

## Skill catalog

Skills are organized by when to include them based on the user's config choices.

### Always included

These apply to every generated project regardless of config.

| Skill | Source | Install |
|-------|--------|---------|
| **Next.js bundled docs** | Built into Next.js 16.2+ | `npx @next/codemod@canary agents-md` |
| **React best practices** | `vercel-labs/agent-skills` | `npx skills add vercel-labs/agent-skills --skill react-best-practices` |
| **Web design guidelines** | `vercel-labs/agent-skills` | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |

### Conditional on stack choices

| Skill | Source | Install | Include when |
|-------|--------|---------|-------------|
| **shadcn/ui** | `shadcn/ui` | `npx skills add shadcn/ui` | UI library = shadcn (if user wants component library) |
| **tRPC** | `@tanstack/intent` | `npx @tanstack/intent@latest install` | API = tRPC |
| **Better Auth** | `better-auth/skills` | `npx skills add better-auth/skills` | Always (auth is always in the stack) |
| **Stripe best practices** | `stripe/agent-skills` | `npx skills add stripe/agent-skills --skill stripe-best-practices` | Billing = stripe |
| **Stripe upgrade** | `stripe/agent-skills` | `npx skills add stripe/agent-skills --skill upgrade-stripe` | Billing = stripe |
| **Supabase Postgres** | `supabase/agent-skills` | `npx skills add supabase/agent-skills --skill supabase-postgres-best-practices` | DB = supabase |
| **Drizzle ORM** | Community / bundled | Check `npx skills find drizzle` | Always (Drizzle is always in the stack) |
| **Vercel deploy** | `vercel-labs/agent-skills` | `npx skills add vercel-labs/agent-skills --skill vercel-deploy-claimable` | Deploy = vercel |
| **React composition** | `vercel-labs/agent-skills` | `npx skills add vercel-labs/agent-skills --skill react-composition-patterns` | Always recommended |
| **View Transitions** | `vercel-labs/agent-skills` | `npx skills add vercel-labs/agent-skills --skill react-view-transitions` | Optional |

### Quick install: autoskills

The `midudev/autoskills` tool can detect your stack and install all relevant skills
in one command:

```bash
npx autoskills
```

It supports: React, Next.js, Tailwind, shadcn/ui, TypeScript, Supabase, Stripe,
Drizzle ORM, Better Auth, Playwright, Vitest, and 40+ more.

## Integration in generated project

### `package.json` scripts

Generate a `setup:skills` script that chains all relevant install commands:

```json
{
  "scripts": {
    "setup:skills": "npx @next/codemod@canary agents-md && npx skills add vercel-labs/agent-skills --skill react-best-practices --skill web-design-guidelines -y && npx skills add better-auth/skills -y"
  }
}
```

Extend based on selections:
- shadcn/ui → append `&& npx skills add shadcn/ui -y`
- tRPC → append `&& npx @tanstack/intent@latest install`
- Stripe → append `&& npx skills add stripe/agent-skills --skill stripe-best-practices -y`
- Supabase → append `&& npx skills add supabase/agent-skills --skill supabase-postgres-best-practices -y`
- Vercel → append `&& npx skills add vercel-labs/agent-skills --skill vercel-deploy-claimable -y`

Or simply: `"setup:skills": "npx autoskills"` as a simpler alternative.

### In README.md

```markdown
## AI Agent Setup (optional)

Install provider skills for better AI code generation:

\`\`\`bash
pnpm run setup:skills
\`\`\`

Or use autoskills to detect and install everything automatically:

\`\`\`bash
npx autoskills
\`\`\`
```

## Key insight from Vercel's research

Vercel's evals found that embedding critical rules in AGENTS.md (always in context)
achieves 100% pass rate vs 79% for on-demand skills. The generated AGENTS.md already
contains project conventions. Provider skills complement this with specialized
knowledge for audits, migrations, and library-specific patterns.
