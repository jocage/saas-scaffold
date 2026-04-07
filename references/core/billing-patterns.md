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
  id: string;
  name: string;
  description: string;
  priceMonthly: number;
  priceYearly: number;
  features: string[];
  stripePriceId?: string;
  polarProductId?: string;
}

export interface BillingProvider {
  createCheckoutSession(params: {
    planId: string;
    userId: string;
    email: string;
    successUrl: string;
    cancelUrl: string;
    interval: "month" | "year";
  }): Promise<{ url: string }>;
  createPortalSession(params: {
    customerId: string;
    returnUrl: string;
  }): Promise<{ url: string }>;
  getSubscription(customerId: string): Promise<{
    status: "active" | "canceled" | "past_due" | "trialing" | "none";
    planId: string | null;
    currentPeriodEnd: Date | null;
  }>;
}
```

## `config.ts`

```ts
import type { BillingPlan } from "./types";

export const plans: BillingPlan[] = [
  {
    id: "free",
    name: "Free",
    description: "Get started with the basics",
    priceMonthly: 0,
    priceYearly: 0,
    features: ["Up to 3 projects", "Basic analytics", "Community support"]
  },
  {
    id: "pro",
    name: "Pro",
    description: "For growing teams",
    priceMonthly: 19,
    priceYearly: 190,
    features: [
      "Unlimited projects",
      "Advanced analytics",
      "Priority support",
      "Custom domains"
    ],
    stripePriceId: process.env.STRIPE_PRO_MONTHLY_PRICE_ID,
    polarProductId: process.env.POLAR_PRO_PRODUCT_ID
  },
  {
    id: "enterprise",
    name: "Enterprise",
    description: "For large organizations",
    priceMonthly: 99,
    priceYearly: 990,
    features: [
      "Everything in Pro",
      "SSO / SAML",
      "Audit logs",
      "Dedicated support"
    ],
    stripePriceId: process.env.STRIPE_ENTERPRISE_MONTHLY_PRICE_ID,
    polarProductId: process.env.POLAR_ENTERPRISE_PRODUCT_ID
  }
];
```

## `stripe.ts` (when Stripe selected)

IMPORTANT: Use lazy initialization for the Stripe client. Do NOT initialize at
module level with `process.env.STRIPE_SECRET_KEY!` — this crashes the build when
env vars are not set (e.g. during `next build` in CI without secrets).

```ts
import Stripe from "stripe";
import type { BillingProvider } from "./types";

function getStripeClient() {
  const key = process.env.STRIPE_SECRET_KEY;
  if (!key) throw new Error("STRIPE_SECRET_KEY is not set");
  return new Stripe(key);
}

export const stripeBilling: BillingProvider = {
  async createCheckoutSession({
    planId,
    userId,
    email,
    successUrl,
    cancelUrl
  }) {
    const stripe = getStripeClient();
    const plan = (await import("./config")).plans.find(
      (p) => p.id === planId
    );
    if (!plan?.stripePriceId) {
      throw new Error(`No Stripe price for plan: ${planId}`);
    }

    const session = await stripe.checkout.sessions.create({
      mode: "subscription",
      customer_email: email,
      line_items: [{ price: plan.stripePriceId, quantity: 1 }],
      success_url: successUrl,
      cancel_url: cancelUrl,
      metadata: { userId, planId },
      subscription_data: { metadata: { userId, planId } }
    });

    return { url: session.url! };
  },

  async createPortalSession({ customerId, returnUrl }) {
    const stripe = getStripeClient();
    const session = await stripe.billingPortal.sessions.create({
      customer: customerId,
      return_url: returnUrl
    });
    return { url: session.url };
  },

  async getSubscription(customerId) {
    const stripe = getStripeClient();
    const subs = await stripe.subscriptions.list({
      customer: customerId,
      limit: 1,
      status: "all"
    });

    const sub = subs.data[0];
    if (!sub) {
      return { status: "none", planId: null, currentPeriodEnd: null };
    }

    return {
      status: sub.status as
        | "active"
        | "canceled"
        | "past_due"
        | "trialing",
      planId: (sub.metadata.planId as string) ?? null,
      currentPeriodEnd: new Date(sub.current_period_end * 1000)
    };
  }
};
```

## `polar.ts` (when Polar selected)

Same pattern — lazy initialization.

```ts
import { Polar } from "@polar-sh/sdk";
import type { BillingProvider } from "./types";

function getPolarClient() {
  const token = process.env.POLAR_ACCESS_TOKEN;
  if (!token) throw new Error("POLAR_ACCESS_TOKEN is not set");
  return new Polar({ accessToken: token });
}

export const polarBilling: BillingProvider = {
  async createCheckoutSession({ planId, userId, email, successUrl }) {
    const polar = getPolarClient();
    const plan = (await import("./config")).plans.find(
      (p) => p.id === planId
    );
    if (!plan?.polarProductId) {
      throw new Error(`No Polar product for plan: ${planId}`);
    }

    const checkout = await polar.checkouts.create({
      productId: plan.polarProductId,
      successUrl,
      customerEmail: email,
      metadata: { userId, planId }
    });

    return { url: checkout.url };
  },

  async createPortalSession({ customerId }) {
    const polar = getPolarClient();
    const session = await polar.customerSessions.create({ customerId });
    return { url: session.customerPortalUrl };
  },

  async getSubscription(customerId) {
    const polar = getPolarClient();
    const subs = await polar.subscriptions.list({
      customerId,
      limit: 1
    });

    const sub = subs.result.items[0];
    if (!sub) {
      return { status: "none", planId: null, currentPeriodEnd: null };
    }

    return {
      status: sub.status as
        | "active"
        | "canceled"
        | "past_due"
        | "trialing",
      planId: (sub.metadata?.planId as string) ?? null,
      currentPeriodEnd: sub.currentPeriodEnd
        ? new Date(sub.currentPeriodEnd)
        : null
    };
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

Also uses lazy initialization — the route handler only runs when a request
hits it, so env vars will be available at runtime.

```ts
import { headers } from "next/headers";
import { NextResponse } from "next/server";
import Stripe from "stripe";

export async function POST(request: Request) {
  const stripeKey = process.env.STRIPE_SECRET_KEY;
  const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET;

  if (!stripeKey || !webhookSecret) {
    return NextResponse.json(
      { error: "Stripe not configured" },
      { status: 500 }
    );
  }

  const stripe = new Stripe(stripeKey);
  const body = await request.text();
  const signature = (await headers()).get("stripe-signature")!;

  let event: Stripe.Event;

  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret);
  } catch {
    return NextResponse.json(
      { error: "Invalid signature" },
      { status: 400 }
    );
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
