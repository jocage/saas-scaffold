# Architecture: Monorepo Ready

Turborepo layout with shared packages. The web app lives in `apps/web/` and shared
code lives in `packages/`.

```
.
├── apps/
│   └── web/
│       ├── src/
│       │   ├── app/              # Same structure as route-colocated
│       │   ├── components/
│       │   ├── lib/
│       │   ├── env.ts
│       │   └── proxy.ts          # Next.js 16 proxy (replaces middleware.ts)
│       ├── next.config.ts
│       ├── tsconfig.json
│       └── package.json
├── packages/
│   ├── db/
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── schema.ts
│   │   │   └── migrate.ts
│   │   ├── drizzle.config.ts
│   │   └── package.json
│   ├── billing/
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── types.ts
│   │   │   ├── stripe.ts
│   │   │   ├── polar.ts
│   │   │   └── config.ts
│   │   └── package.json
│   ├── email/
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   └── templates/
│   │   └── package.json
│   ├── ui/
│   │   ├── src/
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   └── card.tsx
│   │   └── package.json
│   └── tsconfig/
│       ├── base.json
│       └── nextjs.json
├── turbo.json
├── package.json
└── pnpm-workspace.yaml
```

## Root `package.json`

```json
{
  "name": "{{project-name}}",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "typecheck": "turbo run typecheck",
    "test": "turbo run test",
    "format": "prettier --write \"**/*.{ts,tsx,md}\""
  },
  "devDependencies": {
    "turbo": "latest",
    "prettier": "latest",
    "prettier-plugin-tailwindcss": "latest"
  }
}
```

## `turbo.json`

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": [".next/**", "!.next/cache/**", "dist/**"]
    },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "typecheck": { "dependsOn": ["^build"] },
    "test": {}
  }
}
```

## `pnpm-workspace.yaml`

```yaml
packages:
  - "apps/*"
  - "packages/*"
```

## Package cross-references

In `apps/web/package.json`:
```json
{
  "dependencies": {
    "@{{project-name}}/db": "workspace:*",
    "@{{project-name}}/billing": "workspace:*",
    "@{{project-name}}/email": "workspace:*",
    "@{{project-name}}/ui": "workspace:*"
  }
}
```

**Conventions:**
- Each package extends from `packages/tsconfig/`.
- Internal packages use `"main": "./src/index.ts"` — no build step in dev.
- Add `transpilePackages` in `next.config.ts` if needed.
