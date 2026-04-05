# Auth Patterns (Better Auth)

## Server config — `src/lib/auth.ts`

```ts
import { betterAuth } from "better-auth";
import { drizzleAdapter } from "better-auth/adapters/drizzle";
import { db } from "@/lib/db";
import * as schema from "@/lib/db/schema";

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: "pg", schema }),
  emailAndPassword: { enabled: true },
  session: {
    expiresIn: 60 * 60 * 24 * 7,
    updateAge: 60 * 60 * 24,
    cookieCache: { enabled: true, maxAge: 60 * 5 }
  },
  // socialProviders: {
  //   github: { clientId: process.env.GITHUB_CLIENT_ID!, clientSecret: process.env.GITHUB_CLIENT_SECRET! },
  //   google: { clientId: process.env.GOOGLE_CLIENT_ID!, clientSecret: process.env.GOOGLE_CLIENT_SECRET! },
  // },
});
```

Uncomment social providers based on auth strategy choice.

## Client — `src/lib/auth-client.ts`

```ts
import { createAuthClient } from "better-auth/react";
export const { signIn, signUp, signOut, useSession, getSession } = createAuthClient({
  baseURL: process.env.NEXT_PUBLIC_APP_URL!
});
```

## API handler — `src/app/api/auth/[...all]/route.ts`

```ts
import { auth } from "@/lib/auth";
import { toNextJsHandler } from "better-auth/next-js";
export const { GET, POST } = toNextJsHandler(auth);
```

## Server session — `src/lib/auth-server.ts`

```ts
import { auth } from "@/lib/auth";
import { headers } from "next/headers";

export async function getServerSession() {
  return auth.api.getSession({ headers: await headers() });
}
```

## Sign-in page — `src/app/(auth)/sign-in/page.tsx`

```tsx
"use client";
import { signIn } from "@/lib/auth-client";
import { useState } from "react";
import { useRouter } from "next/navigation";
import Link from "next/link";

export default function SignInPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");
  const [loading, setLoading] = useState(false);
  const router = useRouter();

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError("");
    const result = await signIn.email({ email, password });
    if (result.error) { setError(result.error.message ?? "Something went wrong"); setLoading(false); return; }
    router.push("/dashboard");
  }

  return (
    <div className="flex min-h-screen items-center justify-center">
      <div className="w-full max-w-sm space-y-6">
        <h1 className="text-center text-2xl font-bold">Sign in</h1>
        <form onSubmit={handleSubmit} className="space-y-4">
          {error && <div className="bg-destructive/10 text-destructive rounded-md p-3 text-sm">{error}</div>}
          <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} required placeholder="Email" className="border-input w-full rounded-md border px-3 py-2" />
          <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} required placeholder="Password" className="border-input w-full rounded-md border px-3 py-2" />
          <button type="submit" disabled={loading} className="bg-primary text-primary-foreground w-full rounded-md py-2 font-medium disabled:opacity-50">
            {loading ? "Signing in..." : "Sign in"}
          </button>
        </form>
        <p className="text-center text-sm">No account? <Link href="/sign-up" className="text-primary underline">Sign up</Link></p>
      </div>
    </div>
  );
}
```

Sign-up: same pattern, use `signUp.email({ email, password, name })` + name field.

## OAuth buttons (when GitHub/Google selected)

```tsx
"use client";
import { signIn } from "@/lib/auth-client";

export function OAuthButtons() {
  return (
    <div className="space-y-2">
      <div className="relative my-4"><div className="absolute inset-0 flex items-center"><div className="border-border w-full border-t" /></div><div className="relative flex justify-center text-xs uppercase"><span className="bg-background text-muted-foreground px-2">Or continue with</span></div></div>
      <button onClick={() => signIn.social({ provider: "github" })} className="border-input w-full rounded-md border px-4 py-2 text-sm font-medium">GitHub</button>
      <button onClick={() => signIn.social({ provider: "google" })} className="border-input w-full rounded-md border px-4 py-2 text-sm font-medium">Google</button>
    </div>
  );
}
```
