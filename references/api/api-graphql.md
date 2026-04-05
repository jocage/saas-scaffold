# API: GraphQL (Yoga + Pothos)

Schema-first GraphQL with Yoga as server and Pothos for type-safe schema building.
Uses GraphQL Codegen for client-side types. Pair with React Query for client fetching
(read `api-react-query.md` for provider setup).

## Packages

```
graphql
graphql-yoga
@pothos/core
@pothos/plugin-drizzle
graphql-request                   # lightweight client
@graphql-codegen/cli              # dev
@graphql-codegen/typescript       # dev
@graphql-codegen/typescript-operations  # dev
@graphql-typed-document-node/core # dev
```

## `src/lib/graphql/builder.ts`

```ts
import SchemaBuilder from "@pothos/core";
import DrizzlePlugin from "@pothos/plugin-drizzle";
import { db } from "@/lib/db";
import * as schema from "@/lib/db/schema";

export const builder = new SchemaBuilder<{
  DrizzleSchema: typeof schema;
}>({
  plugins: [DrizzlePlugin],
  drizzle: { client: db }
});

builder.queryType({});
builder.mutationType({});
```

## `src/lib/graphql/schema.ts`

```ts
import { builder } from "./builder";
import * as dbSchema from "@/lib/db/schema";
import { eq } from "drizzle-orm";
import { db } from "@/lib/db";

const UserType = builder.drizzleObject("users", {
  name: "User",
  fields: (t) => ({
    id: t.exposeString("id"),
    name: t.exposeString("name"),
    email: t.exposeString("email")
  })
});

builder.queryField("me", (t) =>
  t.field({
    type: UserType,
    nullable: true,
    resolve: async (_root, _args, ctx) => {
      if (!ctx.session) return null;
      return db.query.users.findFirst({
        where: eq(dbSchema.users.id, ctx.session.user.id)
      });
    }
  })
);

export const schema = builder.toSchema();
```

## `src/app/api/graphql/route.ts`

```ts
import { createYoga } from "graphql-yoga";
import { schema } from "@/lib/graphql/schema";
import { getServerSession } from "@/lib/auth-server";

const { handleRequest } = createYoga({
  schema,
  graphqlEndpoint: "/api/graphql",
  fetchAPI: { Response },
  context: async () => {
    const session = await getServerSession();
    return { session };
  }
});

export { handleRequest as GET, handleRequest as POST };
```

## `codegen.ts`

```ts
import type { CodegenConfig } from "@graphql-codegen/cli";

const config: CodegenConfig = {
  schema: "http://localhost:3000/api/graphql",
  documents: "src/**/*.graphql",
  generates: {
    "src/lib/graphql/generated/": {
      preset: "client",
      config: { documentMode: "string" }
    }
  }
};

export default config;
```

Add to `package.json` scripts:
```json
"codegen": "graphql-codegen",
"codegen:watch": "graphql-codegen --watch"
```

## Client usage (graphql-request + React Query)

```tsx
"use client";

import { useQuery } from "@tanstack/react-query";
import { GraphQLClient } from "graphql-request";

const client = new GraphQLClient("/api/graphql");

const ME_QUERY = /* GraphQL */ `
  query Me { me { id name email } }
`;

export function UserProfile() {
  const { data, isLoading } = useQuery({
    queryKey: ["me"],
    queryFn: () => client.request(ME_QUERY)
  });

  if (isLoading) return <div>Loading...</div>;
  return <div>{data?.me?.name}</div>;
}
```
