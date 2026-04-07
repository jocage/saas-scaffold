# Base Structure

Shared files present in EVERY generated project.

## Root files

### `package.json`

```jsonc
{
  "name": "{{project-name}}",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "next dev --turbopack",
    "build": "next build",
    "start": "next start",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "db:generate": "drizzle-kit generate",
    "db:migrate": "drizzle-kit migrate",
    "db:push": "drizzle-kit push",
    "db:studio": "drizzle-kit studio",
    "db:seed": "tsx src/lib/db/seed.ts"
  }
}
```

### Always-included packages

**dependencies:** next, react, react-dom, drizzle-orm, better-auth, tailwindcss,
@t3-oss/env-nextjs, zod, lucide-react, clsx, tailwind-merge

**devDependencies:** typescript, drizzle-kit, @tailwindcss/postcss, eslint,
eslint-config-next, prettier, prettier-plugin-tailwindcss, vitest,
@vitejs/plugin-react, @playwright/test, @testing-library/react,
@testing-library/jest-dom, @types/react, @types/node, tsx

### Conditional packages — add ALL that match the user's choices

IMPORTANT: Every package listed below that matches a selected option MUST be
included in package.json. Do not forget devtools, type packages, or adapters.

**Database driver:**
- `pg` → dependencies: `pg` / devDependencies: `@types/pg`
- `postgres.js` → dependencies: `postgres`
- `supabase` → dependencies: `@supabase/supabase-js`, `postgres`

**Billing:**
- `stripe` → dependencies: `stripe`
- `polar` → dependencies: `@polar-sh/sdk`
- `both` → dependencies: `stripe`, `@polar-sh/sdk`

**Email:**
- `resend` → dependencies: `resend`, `@react-email/components` / devDependencies: `react-email`

**API layer:**
- `trpc` → dependencies: `@trpc/server`, `@trpc/client`, `@trpc/react-query`, `@trpc/next`, `@tanstack/react-query`, `superjson` / devDependencies: `@tanstack/react-query-devtools`
- `graphql` → dependencies: `graphql`, `graphql-yoga`, `@pothos/core`, `@pothos/plugin-drizzle`, `graphql-request` / devDependencies: `@graphql-codegen/cli`, `@graphql-codegen/typescript`, `@graphql-codegen/typescript-operations`, `@graphql-typed-document-node/core`
- `http` → no additional packages

**Client data fetching (when selected without tRPC):**
- `react-query` → dependencies: `@tanstack/react-query` / devDependencies: `@tanstack/react-query-devtools`

Note: if tRPC selected, React Query already included — do NOT duplicate.

---

### `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [{ "name": "next" }],
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### `eslint.config.mjs`

```js
import { dirname } from "path";
import { fileURLToPath } from "url";
import { FlatCompat } from "@eslint/eslintrc";

const __filename = fileURLToPath(import.meta.url);
const __dirname = dirname(__filename);
const compat = new FlatCompat({ baseDirectory: __dirname });

export default [
  ...compat.extends("next/core-web-vitals", "next/typescript"),
  {
    rules: {
      "@typescript-eslint/no-unused-vars": [
        "error",
        { argsIgnorePattern: "^_", varsIgnorePattern: "^_" }
      ],
      "@typescript-eslint/consistent-type-imports": [
        "error",
        { prefer: "type-imports" }
      ]
    }
  }
];
```

### `.prettierrc`

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "none",
  "printWidth": 88,
  "tabWidth": 2,
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

---

## Tailwind CSS 4 setup

CRITICAL: These files are required for Tailwind to work.

### `postcss.config.mjs`

```js
/** @type {import('postcss-load-config').Config} */
const config = {
  plugins: { "@tailwindcss/postcss": {} }
};
export default config;
```

### `src/app/globals.css`

```css
@import "tailwindcss";

@theme {
  --color-background: #ffffff;
  --color-foreground: #0a0a0a;
  --color-muted: #f5f5f5;
  --color-muted-foreground: #737373;
  --color-border: #e5e5e5;
  --color-input: #e5e5e5;
  --color-primary: #171717;
  --color-primary-foreground: #fafafa;
  --color-secondary: #f5f5f5;
  --color-secondary-foreground: #171717;
  --color-accent: #f5f5f5;
  --color-accent-foreground: #171717;
  --color-destructive: #ef4444;
  --color-destructive-foreground: #fafafa;
  --font-sans: "Inter", ui-sans-serif, system-ui, -apple-system, sans-serif;
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;
}

@layer base {
  *, *::before, *::after { border-color: var(--color-border); }
  body {
    font-family: var(--font-sans);
    color: var(--color-foreground);
    background-color: var(--color-background);
    -webkit-font-smoothing: antialiased;
    -moz-osx-font-smoothing: grayscale;
  }
}
```

### Root layout MUST import globals.css

```tsx
import "./globals.css";
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (<html lang="en"><body>{children}</body></html>);
}
```

Without this import, NO Tailwind classes will render.

---

## Config files

### `drizzle.config.ts`

```ts
import { defineConfig } from "drizzle-kit";
export default defineConfig({
  schema: "./src/lib/db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: { url: process.env.DATABASE_URL! },
  verbose: true,
  strict: true
});
```

### `src/env.ts`

```ts
import { createEnv } from "@t3-oss/env-nextjs";
import { z } from "zod";

export const env = createEnv({
  server: {
    DATABASE_URL: z.string().url(),
    BETTER_AUTH_SECRET: z.string().min(32),
    BETTER_AUTH_URL: z.string().url()
  },
  client: { NEXT_PUBLIC_APP_URL: z.string().url() },
  runtimeEnv: {
    DATABASE_URL: process.env.DATABASE_URL,
    BETTER_AUTH_SECRET: process.env.BETTER_AUTH_SECRET,
    BETTER_AUTH_URL: process.env.BETTER_AUTH_URL,
    NEXT_PUBLIC_APP_URL: process.env.NEXT_PUBLIC_APP_URL
  }
});
```

### `.env.example` / `.env.local`

See env vars section — generate `.env.local` with working dev defaults,
`BETTER_AUTH_SECRET` via `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`.

### `.gitignore`

```
node_modules/
.next/
.env
.env.local
*.tsbuildinfo
drizzle/meta/
.vercel
dist/
coverage/
playwright-report/
test-results/
```

### `next.config.ts`

```ts
import type { NextConfig } from "next";
const nextConfig: NextConfig = { reactStrictMode: true };
export default nextConfig;
```

---

## Core source files

### `src/lib/db/index.ts`

**pg:** `import { drizzle } from "drizzle-orm/node-postgres";`
**postgres.js:** `import { drizzle } from "drizzle-orm/postgres-js";` + `import postgres from "postgres";`

### `src/lib/db/schema.ts`

Better Auth tables: `users`, `sessions`, `accounts`, `verifications`.
All with `id text PK`, `createdAt`, `updatedAt`. See auth-patterns.md for full schema.

### `src/lib/utils.ts`

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";
export function cn(...inputs: ClassValue[]) { return twMerge(clsx(inputs)); }
```

### `src/proxy.ts` — Next.js 16 Proxy (replaces deprecated middleware.ts)

IMPORTANT: Next.js 16 renamed `middleware.ts` to `proxy.ts` and the export
function from `middleware()` to `proxy()`. The runtime is now Node.js by default
(not Edge). Do NOT create a `middleware.ts` file — it is deprecated.

```ts
import { NextRequest, NextResponse } from "next/server";

const protectedRoutes = ["/dashboard", "/settings", "/billing"];

export function proxy(request: NextRequest) {
  const { pathname } = request.nextUrl;

  const isProtected = protectedRoutes.some((route) =>
    pathname.startsWith(route)
  );

  if (!isProtected) {
    return NextResponse.next();
  }

  const sessionCookie = request.cookies.get("better-auth.session_token");

  if (!sessionCookie) {
    const signInUrl = new URL("/sign-in", request.url);
    signInUrl.searchParams.set("callbackUrl", pathname);
    return NextResponse.redirect(signInUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/((?!api|_next/static|_next/image|favicon.ico).*)"]
};
```

---

## GitHub Actions CI — `.github/workflows/ci.yml`

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm format:check
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test
      - run: pnpm build
        env:
          DATABASE_URL: "postgresql://fake:fake@localhost:5432/fake"
          BETTER_AUTH_SECRET: "ci-test-secret-at-least-32-chars-long"
          BETTER_AUTH_URL: "http://localhost:3000"
          NEXT_PUBLIC_APP_URL: "http://localhost:3000"
```
