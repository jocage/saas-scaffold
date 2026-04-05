# API: Server Actions

Default approach. Mutations use `"use server"` functions, reads use server
components that query the DB directly. No API layer to maintain.

## Example: server action for profile update

```ts
// src/app/(app)/settings/_actions/update-profile.ts
"use server";

import { db } from "@/lib/db";
import { users } from "@/lib/db/schema";
import { getServerSession } from "@/lib/auth-server";
import { eq } from "drizzle-orm";
import { revalidatePath } from "next/cache";
import { z } from "zod";

const updateProfileSchema = z.object({
  name: z.string().min(1).max(100)
});

export async function updateProfile(formData: FormData) {
  const session = await getServerSession();
  if (!session) throw new Error("Unauthorized");

  const parsed = updateProfileSchema.safeParse({
    name: formData.get("name")
  });

  if (!parsed.success) {
    return { error: parsed.error.flatten().fieldErrors };
  }

  await db
    .update(users)
    .set({ name: parsed.data.name, updatedAt: new Date() })
    .where(eq(users.id, session.user.id));

  revalidatePath("/settings");
  return { success: true };
}
```

## Conventions

- One `_actions/` directory per route group (colocated with the page).
- Always validate input with Zod before touching the DB.
- Call `revalidatePath()` or `revalidateTag()` after mutations.
- Return `{ success }` or `{ error }` — never throw from actions consumed by forms.
- Use `useActionState` (React 19) for form state in client components.
