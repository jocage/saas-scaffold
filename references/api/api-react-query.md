# React Query (TanStack)

Client-side data fetching, caching, background refetching, and mutation state.
Include when the user selects React Query OR when tRPC/GraphQL is chosen.

## Packages

```
@tanstack/react-query
@tanstack/react-query-devtools
```

## Provider — `src/components/providers.tsx`

```tsx
"use client";

import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ReactQueryDevtools } from "@tanstack/react-query-devtools";
import { useState, type ReactNode } from "react";

export function Providers({ children }: { children: ReactNode }) {
  const [queryClient] = useState(
    () =>
      new QueryClient({
        defaultOptions: {
          queries: {
            staleTime: 60 * 1000,
            refetchOnWindowFocus: false
          }
        }
      })
  );

  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  );
}
```

## Wire into root layout

```tsx
import { Providers } from "@/components/providers";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

## Usage with Server Actions (optimistic mutations)

```tsx
"use client";

import { useMutation, useQueryClient } from "@tanstack/react-query";
import { updateProfile } from "./_actions/update-profile";

export function ProfileForm({ user }: { user: { name: string } }) {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: async (name: string) => {
      const formData = new FormData();
      formData.set("name", name);
      return updateProfile(formData);
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["user"] });
    }
  });

  // ... form JSX using mutation.mutate()
}
```
