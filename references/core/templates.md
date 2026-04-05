# Templates

## Blank

Minimal SaaS shell. Pages: `/`, `/pricing`, `/sign-in`, `/sign-up`, `/dashboard`, `/settings`, `/billing`.

### Landing — `src/app/(marketing)/page.tsx`

```tsx
import Link from "next/link";

export default function HomePage() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center px-4">
      <div className="max-w-2xl text-center">
        <h1 className="text-4xl font-bold tracking-tight sm:text-6xl">Build your SaaS faster</h1>
        <p className="text-muted-foreground mt-6 text-lg">Production-ready starter with auth, billing, and email.</p>
        <div className="mt-10 flex items-center justify-center gap-4">
          <Link href="/sign-up" className="bg-primary text-primary-foreground rounded-md px-6 py-3 font-medium">Get Started</Link>
          <Link href="/pricing" className="text-primary rounded-md border px-6 py-3 font-medium">View Pricing</Link>
        </div>
      </div>
    </main>
  );
}
```

### Marketing layout — `src/app/(marketing)/layout.tsx`

```tsx
import Link from "next/link";

export default function MarketingLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex min-h-screen flex-col">
      <header className="border-b px-6 py-4">
        <nav className="mx-auto flex max-w-6xl items-center justify-between">
          <Link href="/" className="text-xl font-bold">{{AppName}}</Link>
          <div className="flex items-center gap-6">
            <Link href="/pricing" className="text-sm">Pricing</Link>
            <Link href="/sign-in" className="bg-primary text-primary-foreground rounded-md px-4 py-2 text-sm font-medium">Sign In</Link>
          </div>
        </nav>
      </header>
      <main className="flex-1">{children}</main>
      <footer className="border-t px-6 py-8">
        <div className="text-muted-foreground mx-auto max-w-6xl text-center text-sm">&copy; {new Date().getFullYear()} {{AppName}}</div>
      </footer>
    </div>
  );
}
```

---

## Dashboard

Everything in Blank + richer app shell, overview stats, analytics placeholder, tabbed settings.

### App layout — `src/app/(app)/layout.tsx`

```tsx
import { getServerSession } from "@/lib/auth-server";
import { redirect } from "next/navigation";
import { Sidebar } from "./_components/sidebar";

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const session = await getServerSession();
  if (!session) redirect("/sign-in");
  return (
    <div className="flex h-screen">
      <Sidebar user={session.user} />
      <main className="flex-1 overflow-y-auto p-6">{children}</main>
    </div>
  );
}
```

### Sidebar — `src/app/(app)/_components/sidebar.tsx`

```tsx
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";
import { cn } from "@/lib/utils";
import { LayoutDashboard, BarChart3, Settings, CreditCard, LogOut } from "lucide-react";
import { signOut } from "@/lib/auth-client";

const nav = [
  { name: "Dashboard", href: "/dashboard", icon: LayoutDashboard },
  { name: "Analytics", href: "/dashboard/analytics", icon: BarChart3 },
  { name: "Billing", href: "/billing", icon: CreditCard },
  { name: "Settings", href: "/settings", icon: Settings }
];

export function Sidebar({ user }: { user: { name: string; email: string } }) {
  const pathname = usePathname();
  return (
    <aside className="flex w-64 flex-col border-r bg-gray-50/50">
      <div className="border-b px-6 py-4"><Link href="/dashboard" className="text-lg font-bold">{{AppName}}</Link></div>
      <nav className="flex-1 space-y-1 px-3 py-4">
        {nav.map((item) => (
          <Link key={item.href} href={item.href} className={cn("flex items-center gap-3 rounded-md px-3 py-2 text-sm font-medium", pathname === item.href ? "bg-primary/10 text-primary" : "text-muted-foreground hover:bg-gray-100")}>
            <item.icon className="h-4 w-4" />{item.name}
          </Link>
        ))}
      </nav>
      <div className="border-t px-3 py-4">
        <p className="px-3 text-sm font-medium">{user.name}</p>
        <p className="text-muted-foreground px-3 text-xs">{user.email}</p>
        <button onClick={() => signOut()} className="text-muted-foreground mt-2 flex w-full items-center gap-3 rounded-md px-3 py-2 text-sm hover:bg-gray-100"><LogOut className="h-4 w-4" />Sign out</button>
      </div>
    </aside>
  );
}
```

### Dashboard — `src/app/(app)/dashboard/page.tsx`

```tsx
import { getServerSession } from "@/lib/auth-server";

const stats = [
  { name: "Total Users", value: "0", change: "+0%" },
  { name: "Revenue", value: "$0", change: "+0%" },
  { name: "Active Subscriptions", value: "0", change: "+0%" },
  { name: "Churn Rate", value: "0%", change: "0%" }
];

export default async function DashboardPage() {
  const session = await getServerSession();
  return (
    <div className="space-y-8">
      <div>
        <h1 className="text-2xl font-bold">Welcome back, {session?.user.name}</h1>
        <p className="text-muted-foreground">Here&apos;s what&apos;s happening today.</p>
      </div>
      <div className="grid gap-4 sm:grid-cols-2 lg:grid-cols-4">
        {stats.map((s) => (
          <div key={s.name} className="rounded-lg border p-6">
            <p className="text-muted-foreground text-sm font-medium">{s.name}</p>
            <p className="mt-2 text-3xl font-bold">{s.value}</p>
            <p className="text-muted-foreground mt-1 text-xs">{s.change} from last month</p>
          </div>
        ))}
      </div>
      <div className="rounded-lg border p-6">
        <h2 className="text-lg font-semibold">Getting started</h2>
        <p className="text-muted-foreground mt-2 text-sm">Replace these placeholders with your actual metrics.</p>
      </div>
    </div>
  );
}
```
