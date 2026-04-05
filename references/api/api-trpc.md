# API: tRPC

End-to-end typesafe API. The router is defined on the server, the client gets full
autocompletion and type checking without code generation. tRPC's React integration
is built on React Query — no separate React Query setup needed.

## Packages

```
@trpc/server
@trpc/client
@trpc/react-query
@trpc/next
@tanstack/react-query
@tanstack/react-query-devtools
superjson
zod                            # already included
```

## `src/lib/trpc/init.ts`

```ts
import { initTRPC, TRPCError } from "@trpc/server";
import { getServerSession } from "@/lib/auth-server";
import superjson from "superjson";

const t = initTRPC.create({
  transformer: superjson
});

export const router = t.router;
export const publicProcedure = t.procedure;

export const protectedProcedure = t.procedure.use(async ({ next }) => {
  const session = await getServerSession();
  if (!session) {
    throw new TRPCError({ code: "UNAUTHORIZED" });
  }
  return next({ ctx: { session } });
});
```

## `src/lib/trpc/routers/_app.ts`

```ts
import { router } from "../init";
import { userRouter } from "./user";
import { billingRouter } from "./billing";

export const appRouter = router({
  user: userRouter,
  billing: billingRouter
});

export type AppRouter = typeof appRouter;
```

## `src/lib/trpc/routers/user.ts` — example router

```ts
import { z } from "zod";
import { router, protectedProcedure } from "../init";
import { db } from "@/lib/db";
import { users } from "@/lib/db/schema";
import { eq } from "drizzle-orm";

export const userRouter = router({
  me: protectedProcedure.query(async ({ ctx }) => {
    return db.query.users.findFirst({
      where: eq(users.id, ctx.session.user.id)
    });
  }),

  updateProfile: protectedProcedure
    .input(z.object({ name: z.string().min(1).max(100) }))
    .mutation(async ({ ctx, input }) => {
      await db
        .update(users)
        .set({ name: input.name, updatedAt: new Date() })
        .where(eq(users.id, ctx.session.user.id));
      return { success: true };
    })
});
```

## `src/app/api/trpc/[trpc]/route.ts`

```ts
import { fetchRequestHandler } from "@trpc/server/adapters/fetch";
import { appRouter } from "@/lib/trpc/routers/_app";

const handler = (req: Request) =>
  fetchRequestHandler({
    endpoint: "/api/trpc",
    req,
    router: appRouter
  });

export { handler as GET, handler as POST };
```

## `src/lib/trpc/client.ts`

```ts
"use client";

import { createTRPCReact } from "@trpc/react-query";
import type { AppRouter } from "./routers/_app";

export const trpc = createTRPCReact<AppRouter>();
```

## `src/components/providers.tsx` (tRPC + React Query combined)

```tsx
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import { httpBatchLink } from "@trpc/client";
import { trpc } from "@/lib/trpc/client";
import { useState, type ReactNode } from "react";
import superjson from "superjson";

export function Providers({ children }: { children: ReactNode }) {
  const [queryClient] = useState(() => new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60 * 1000 }
    }
  }));

  const [trpcClient] = useState(() =>
    trpc.createClient({
      links: [
        httpBatchLink({
          url: "/api/trpc",
          transformer: superjson
        })
      ]
    })
  );

  return (
    <trpc.Provider client={trpcClient} queryClient={queryClient}>
      <QueryClientProvider client={queryClient}>
        {children}
        <ReactQueryDevtools initialIsOpen={false} />
      </QueryClientProvider>
    </trpc.Provider>
  );
}
```

## Client component usage

```tsx
"use client";

import { trpc } from "@/lib/trpc/client";

export function UserProfile() {
  const { data: user, isLoading } = trpc.user.me.useQuery();
  const updateProfile = trpc.user.updateProfile.useMutation();

  if (isLoading) return <div>Loading...</div>;

  return (
    <div>
      <h1>{user?.name}</h1>
      <button onClick={() => updateProfile.mutate({ name: "New Name" })}>
        Update
      </button>
    </div>
  );
}
```

## Server-side calls (server components, no HTTP roundtrip)

```ts
import { appRouter } from "@/lib/trpc/routers/_app";

const user = await appRouter.createCaller({}).user.me();
```
