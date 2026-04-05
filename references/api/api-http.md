# API: HTTP Route Handlers

Plain Next.js route handlers for REST-style endpoints. Best when external clients
(mobile apps, CLI tools, third parties) need to consume the API. Pair with React
Query for client-side fetching (read `api-react-query.md` for provider setup).

## `src/app/api/v1/users/route.ts`

```ts
import { NextRequest, NextResponse } from "next/server";
import { db } from "@/lib/db";
import { users } from "@/lib/db/schema";
import { getServerSession } from "@/lib/auth-server";
import { eq } from "drizzle-orm";
import { z } from "zod";

export async function GET() {
  const session = await getServerSession();
  if (!session) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const user = await db.query.users.findFirst({
    where: eq(users.id, session.user.id)
  });

  return NextResponse.json({ data: user });
}

const updateSchema = z.object({
  name: z.string().min(1).max(100)
});

export async function PATCH(request: NextRequest) {
  const session = await getServerSession();
  if (!session) {
    return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
  }

  const body = await request.json();
  const parsed = updateSchema.safeParse(body);

  if (!parsed.success) {
    return NextResponse.json(
      { error: parsed.error.flatten().fieldErrors },
      { status: 400 }
    );
  }

  await db
    .update(users)
    .set({ name: parsed.data.name, updatedAt: new Date() })
    .where(eq(users.id, session.user.id));

  return NextResponse.json({ success: true });
}
```

## Type-safe API client — `src/lib/api/client.ts`

```ts
type ApiResponse<T> = { data: T } | { error: string };

export async function apiFetch<T>(
  path: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(path, {
    headers: {
      "Content-Type": "application/json",
      ...options?.headers
    },
    ...options
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.error ?? "Request failed");
  }

  const json: ApiResponse<T> = await response.json();
  if ("error" in json) throw new Error(json.error);
  return json.data;
}
```

## Usage with React Query

```tsx
"use client";

import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { apiFetch } from "@/lib/api/client";

interface User { id: string; name: string; email: string }

export function UserProfile() {
  const queryClient = useQueryClient();

  const { data: user, isLoading } = useQuery({
    queryKey: ["user", "me"],
    queryFn: () => apiFetch<User>("/api/v1/users")
  });

  const updateProfile = useMutation({
    mutationFn: (name: string) =>
      apiFetch<{ success: boolean }>("/api/v1/users", {
        method: "PATCH",
        body: JSON.stringify({ name })
      }),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["user"] });
    }
  });

  if (isLoading) return <div>Loading...</div>;
  return <div>{user?.name}</div>;
}
```

## Conventions

- Version API routes: `/api/v1/...`
- Always validate request body with Zod.
- Return consistent shape: `{ data }` on success, `{ error }` on failure.
- Use proper HTTP status codes (200, 201, 400, 401, 404, 500).
