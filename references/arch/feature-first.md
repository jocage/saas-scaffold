# Architecture: Feature First

Domain-oriented structure. Each feature is a self-contained module with its own
components, actions, hooks, and types. Routes still live in `app/` but are thin
wrappers that delegate to feature modules.

```
src/
├── app/
│   ├── (auth)/
│   │   ├── sign-in/page.tsx      # Thin: imports from features/auth
│   │   ├── sign-up/page.tsx
│   │   └── layout.tsx
│   ├── (marketing)/
│   │   ├── page.tsx
│   │   ├── pricing/page.tsx      # Imports from features/billing
│   │   └── layout.tsx
│   ├── (app)/
│   │   ├── dashboard/
│   │   │   ├── page.tsx          # Imports from features/dashboard
│   │   │   ├── loading.tsx
│   │   │   └── error.tsx
│   │   ├── settings/page.tsx     # Imports from features/settings
│   │   ├── billing/page.tsx      # Imports from features/billing
│   │   └── layout.tsx
│   ├── api/
│   │   ├── auth/[...all]/route.ts
│   │   └── webhooks/stripe/route.ts
│   ├── layout.tsx
│   └── globals.css
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── sign-in-form.tsx
│   │   │   ├── sign-up-form.tsx
│   │   │   └── oauth-buttons.tsx
│   │   ├── actions/
│   │   │   └── auth-actions.ts
│   │   └── hooks/
│   │       └── use-auth.ts
│   ├── dashboard/
│   │   ├── components/
│   │   │   ├── overview-cards.tsx
│   │   │   └── recent-activity.tsx
│   │   ├── actions/
│   │   └── hooks/
│   ├── billing/
│   │   ├── components/
│   │   │   ├── pricing-table.tsx
│   │   │   ├── subscription-status.tsx
│   │   │   └── checkout-button.tsx
│   │   ├── actions/
│   │   │   └── billing-actions.ts
│   │   └── hooks/
│   │       └── use-subscription.ts
│   └── settings/
│       ├── components/
│       │   ├── profile-form.tsx
│       │   └── danger-zone.tsx
│       └── actions/
│           └── settings-actions.ts
├── components/                   # Truly shared UI primitives
│   ├── ui/
│   └── shared/
├── lib/                          # Infrastructure (no business logic)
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
- `features/` modules are self-contained. A feature can import from `lib/` and
  `components/` but NEVER from another feature. If two features need to share logic,
  extract it to `lib/` or `components/`.
- Route files in `app/` are thin wrappers: import the feature component, fetch data
  if needed, and render.
- Each feature folder can have `types.ts` for domain-specific types.
