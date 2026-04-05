# Billing Patterns

Provider abstraction in `src/lib/billing/`. App code never imports Stripe/Polar directly.

## Structure

```
src/lib/billing/
├── index.ts    # Re-exports active provider
├── types.ts    # Shared types
├── stripe.ts   # Stripe impl (if selected)
├── polar.ts    # Polar impl (if selected)
└── config.ts   # Plans and pricing
```

## `types.ts`

```ts
export interface BillingPlan {
  id: string; name: string; description: string;
  priceMonthly: number; priceYearly: number; features: string[];
  stripePriceId?: string; polarProductId?: string;
}

export interface BillingProvider {
  createCheckoutSession(params: {
    planId: string; userId: string; email: string;
    successUrl: string; cancelUrl: string; interval: "month" | "year";
  }): Promise<{ url: string }>;
  createPortalSession(params: { customerId: string; returnUrl: string }): Promise<{ url: string }>;
  getSubscription(customerId: string): Promise<{
    status: "active" | "canceled" | "past_due" | "trialing" | "none";
    planId: string | null; currentPeriodEnd: Date | null;
  }>;
}
```

## `config.ts`

```ts
import type { BillingPlan } from "./types";

export const plans: BillingPlan[] = [
  { id: "free", name: "Free", description: "Get started", priceMonthly: 0, priceYearly: 0,
    features: ["Up to 3 projects", "Basic analytics", "Community support"] },
  { id: "pro", name: "Pro", description: "For growing teams", priceMonthly: 19, priceYearly: 190,
    features: ["Unlimited projects", "Advanced analytics", "Priority support", "Custom domains"],
    stripePriceId: process.env.STRIPE_PRO_MONTHLY_PRICE_ID, polarProductId: process.env.POLAR_PRO_PRODUCT_ID },
  { id: "enterprise", name: "Enterprise", description: "For orgs", priceMonthly: 99, priceYearly: 990,
    features: ["Everything in Pro", "SSO / SAML", "Audit logs", "Dedicated support"],
    stripePriceId: process.env.STRIPE_ENTERPRISE_MONTHLY_PRICE_ID, polarProductId: process.env.POLAR_ENTERPRISE_PRODUCT_ID },
];
```

## `stripe.ts` (when Stripe selected)

```ts
import Stripe from "stripe";
import type { BillingProvider } from "./types";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export const stripeBilling: BillingProvider = {
  async createCheckoutSession({ planId, userId, email, successUrl, cancelUrl }) {
    const plan = (await import("./config")).plans.find((p) => p.id === planId);
    if (!plan?.stripePriceId) throw new Error(`No Stripe price for plan: ${planId}`);
    const session = await stripe.checkout.sessions.create({
      mode: "subscription", customer_email: email,
      line_items: [{ price: plan.stripePriceId, quantity: 1 }],
      success_url: successUrl, cancel_url: cancelUrl,
      metadata: { userId, planId }, subscription_data: { metadata: { userId, planId } }
    });
    return { url: session.url! };
  },
  async createPortalSession({ customerId, returnUrl }) {
    const session = await stripe.billingPortal.sessions.create({ customer: customerId, return_url: returnUrl });
    return { url: session.url };
  },
  async getSubscription(customerId) {
    const subs = await stripe.subscriptions.list({ customer: customerId, limit: 1, status: "all" });
    const sub = subs.data[0];
    if (!sub) return { status: "none", planId: null, currentPeriodEnd: null };
    return { status: sub.status as any, planId: sub.metadata.planId ?? null, currentPeriodEnd: new Date(sub.current_period_end * 1000) };
  }
};
```

## `polar.ts` (when Polar selected)

```ts
import { Polar } from "@polar-sh/sdk";
import type { BillingProvider } from "./types";

const polar = new Polar({ accessToken: process.env.POLAR_ACCESS_TOKEN! });

export const polarBilling: BillingProvider = {
  async createCheckoutSession({ planId, userId, email, successUrl }) {
    const plan = (await import("./config")).plans.find((p) => p.id === planId);
    if (!plan?.polarProductId) throw new Error(`No Polar product for plan: ${planId}`);
    const checkout = await polar.checkouts.create({
      productId: plan.polarProductId, successUrl, customerEmail: email, metadata: { userId, planId }
    });
    return { url: checkout.url };
  },
  async createPortalSession({ customerId }) {
    const session = await polar.customerSessions.create({ customerId });
    return { url: session.customerPortalUrl };
  },
  async getSubscription(customerId) {
    const subs = await polar.subscriptions.list({ customerId, limit: 1 });
    const sub = subs.result.items[0];
    if (!sub) return { status: "none", planId: null, currentPeriodEnd: null };
    return { status: sub.status as any, planId: sub.metadata?.planId ?? null,
      currentPeriodEnd: sub.currentPeriodEnd ? new Date(sub.currentPeriodEnd) : null };
  }
};
```

## `index.ts`

```ts
// Swap import based on billing choice:
// import { stripeBilling as billing } from "./stripe";
// import { polarBilling as billing } from "./polar";
export type { BillingProvider, BillingPlan } from "./types";
export { plans } from "./config";
```

## Stripe webhook — `src/app/api/webhooks/stripe/route.ts`

```ts
import { headers } from "next/headers";
import { NextResponse } from "next/server";
import Stripe from "stripe";

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function POST(request: Request) {
  const body = await request.text();
  const signature = (await headers()).get("stripe-signature")!;
  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, signature, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }
  switch (event.type) {
    case "checkout.session.completed":
    case "customer.subscription.updated":
    case "customer.subscription.deleted":
      // TODO: Sync subscription status to DB
      break;
  }
  return NextResponse.json({ received: true });
}
```
