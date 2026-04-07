# Architecture: Route Colocated

Default App Router layout. Each route owns its components, actions, and loaders.

```
src/
├── app/
│   ├── (auth)/
│   │   ├── sign-in/
│   │   │   └── page.tsx
│   │   ├── sign-up/
│   │   │   └── page.tsx
│   │   └── layout.tsx            # Centered auth layout
│   ├── (marketing)/
│   │   ├── page.tsx              # Landing page
│   │   ├── pricing/
│   │   │   └── page.tsx
│   │   └── layout.tsx            # Marketing layout with header/footer
│   ├── (app)/
│   │   ├── dashboard/
│   │   │   ├── page.tsx
│   │   │   ├── loading.tsx
│   │   │   ├── error.tsx
│   │   │   └── _components/      # Route-local components
│   │   │       └── overview-cards.tsx
│   │   ├── settings/
│   │   │   ├── page.tsx
│   │   │   ├── _components/
│   │   │   │   └── profile-form.tsx
│   │   │   └── _actions/
│   │   │       └── update-profile.ts
│   │   ├── billing/
│   │   │   └── page.tsx
│   │   └── layout.tsx            # App shell with sidebar/nav
│   ├── api/
│   │   ├── auth/[...all]/route.ts
│   │   └── webhooks/
│   │       └── stripe/route.ts
│   ├── layout.tsx                # Root layout
│   └── globals.css
├── components/                   # Shared UI components
│   ├── ui/                       # Primitives (button, input, card)
│   └── shared/                   # Composed components (nav, footer)
├── lib/
│   ├── auth.ts
│   ├── auth-client.ts
│   ├── db/
│   ├── billing/
│   ├── email/
│   └── utils.ts
├── env.ts
└── proxy.ts                      # Next.js 16 proxy (replaces middleware.ts)
```

**Conventions:**
- `_components/` prefix = route-local, not a route segment
- `_actions/` prefix = server actions colocated with their route
- Shared components go in `src/components/`
- Library code goes in `src/lib/`
