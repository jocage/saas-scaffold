# Testing Patterns

## Vitest config — `vitest.config.ts`

```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import { resolve } from "path";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./src/test/setup.ts"],
    include: ["src/**/*.test.{ts,tsx}"],
    coverage: {
      provider: "v8",
      reporter: ["text", "json", "html"],
      exclude: ["node_modules/", "src/test/"]
    }
  },
  resolve: {
    alias: {
      "@": resolve(__dirname, "./src")
    }
  }
});
```

## Setup — `src/test/setup.ts`

```ts
import "@testing-library/jest-dom/vitest";
```

## Example unit test — `src/lib/utils.test.ts`

```ts
import { describe, it, expect } from "vitest";
import { cn } from "./utils";

describe("cn", () => {
  it("merges class names", () => {
    expect(cn("px-2", "py-1")).toBe("px-2 py-1");
  });

  it("handles conditional classes", () => {
    expect(cn("px-2", false && "py-1")).toBe("px-2");
  });

  it("resolves Tailwind conflicts", () => {
    expect(cn("px-2", "px-4")).toBe("px-4");
  });
});
```

## Playwright config — `playwright.config.ts`

```ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry"
  },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } }
  ],
  webServer: {
    command: "pnpm dev",
    url: "http://localhost:3000",
    reuseExistingServer: !process.env.CI
  }
});
```

## Example E2E — `e2e/landing.spec.ts`

```ts
import { test, expect } from "@playwright/test";

test("landing page loads", async ({ page }) => {
  await page.goto("/");
  await expect(page.getByRole("heading", { level: 1 })).toBeVisible();
});
```

## Email — `src/lib/email/index.ts`

IMPORTANT: Use lazy initialization. Do NOT create the Resend client at module
level — this crashes the build when RESEND_API_KEY is not set.

**When Resend is selected:**

```ts
import { Resend } from "resend";

function getResendClient() {
  const key = process.env.RESEND_API_KEY;
  if (!key) throw new Error("RESEND_API_KEY is not set");
  return new Resend(key);
}

export async function sendEmail({
  to,
  subject,
  html
}: {
  to: string;
  subject: string;
  html: string;
}) {
  const resend = getResendClient();
  const { data, error } = await resend.emails.send({
    from: "App <noreply@yourdomain.com>",
    to,
    subject,
    html
  });

  if (error) {
    console.error("Failed to send email:", error);
    throw error;
  }

  return data;
}
```

**When email is "none" — no-op stub:**

```ts
export async function sendEmail({
  to,
  subject
}: {
  to: string;
  subject: string;
  html: string;
}) {
  console.log(`[email disabled] Would send "${subject}" to ${to}`);
  return { id: "noop" };
}
```
