# Paper & Ink UI: recipes

Code taken from the working Pennypay app (Next.js 16 App Router, Tailwind v4). Adapt names; keep the
structure.

## 1. Tokens + Tailwind theme (`globals.css`)

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *)); /* light-only unless .dark is set */

:root {
  --paper: #efeeea;
  --surface: #f7f7f5;
  --sunk: #e6e5e0;
  --ink: #1d1730;
  --muted: #6b6478;
  --line: #18181b24;
  --ok: #1f7a50;
  --alert: #c2362b;

  /* The hero gradient: peach, coral, lavender, fading into paper. */
  --glow-1: #ffcf8a;
  --glow-2: #f6a19a;
  --glow-3: #c9b7f2;

  --background: var(--paper); /* gradients.sh fades the hero into this */
}

@theme inline {
  --color-paper: var(--paper);
  --color-surface: var(--surface);
  --color-sunk: var(--sunk);
  --color-ink: var(--ink);
  --color-muted: var(--muted);
  --color-line: var(--line);
  --color-ok: var(--ok);
  --color-alert: var(--alert);
  --font-sans: var(--font-geist);
  --font-mono: var(--font-geist-mono);
}

body {
  background: var(--paper);
  color: var(--ink);
  font-family: var(--font-geist), system-ui, sans-serif;
  font-feature-settings: "ss01", "cv11";
}
.num { font-variant-numeric: tabular-nums; }
.mono { font-family: var(--font-geist-mono), ui-monospace, monospace; }
```

Fonts (`layout.tsx`):

```ts
import { Geist, Geist_Mono } from "next/font/google";
const sans = Geist({ variable: "--font-geist", subsets: ["latin"] });
const mono = Geist_Mono({ variable: "--font-geist-mono", subsets: ["latin"] });
// <body className={`${sans.variable} ${mono.variable} antialiased`}>
```

## 2. The surface card

```css
.surface {
  position: relative;
  isolation: isolate;
  border-radius: 15px;
  border: 1px solid #c8c8c4;
  background: #f7f7f5;
  box-shadow: inset 0 1px rgba(255, 255, 255, 0.9), 0 12px 32px rgba(24, 24, 27, 0.08);
}
.surface::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  background: radial-gradient(circle at 50% 0%, rgba(255, 255, 255, 0.88), transparent 45%);
  pointer-events: none;
}
.surface::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  pointer-events: none;
  opacity: 0.07;
  mix-blend-mode: multiply;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='0.72' numOctaves='4' seed='11' stitchTiles='stitch'/><feColorMatrix type='saturate' values='0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
}
a.surface:hover,
button.surface:hover {
  border-color: #b4b4ae;
  box-shadow: inset 0 1px rgba(255, 255, 255, 0.9), 0 16px 36px rgba(24, 24, 27, 0.11);
}
```

## 3. Sidebar account menu opening upward

```css
.sidebar-wallet .pollar-wallet-dropdown {
  top: auto;
  bottom: calc(100% + 8px);
  left: 0;
  right: auto;
  width: 224px;
  border-radius: 13px;
  box-shadow: 0 18px 40px -16px rgba(29, 23, 48, 0.35);
}
```

## 4. App shell (fixed sidebar, content offset, phone top bar) and primitives

```tsx
export function Shell({ children }: { children: ReactNode }) {
  const path = usePathname();
  const { isAuthenticated } = usePollar();
  // The landing and sign-in pages carry their own nav; a client's pay page stays clean.
  const bare = (path === "/" && !isAuthenticated) || path === "/signin";
  const withSidebar = isAuthenticated && !bare && !path.startsWith("/pay/");

  if (bare) return <main className="flex w-full flex-1 flex-col">{children}</main>;

  if (withSidebar)
    return (
      <div className="flex w-full flex-1">
        {/* sidebar (desktop) */}
        <aside className="fixed inset-y-0 left-0 z-30 hidden w-64 flex-col border-r border-line bg-surface px-4 py-5 md:flex">
          <Link href="/invoices" className="px-2 text-[19px] font-semibold tracking-[-0.03em]">
            {APP_NAME}
          </Link>
          <nav className="mt-8 flex flex-col gap-1">
            {NAV.map((s) => {
              const on = s.match(path);
              return (
                <Link
                  key={s.href}
                  href={s.href}
                  aria-current={on ? "page" : undefined}
                  className={`flex min-h-11 items-center gap-3 rounded-[11px] px-3 text-[14px] font-medium transition-colors ${on ? "bg-ink text-surface" : "text-ink/70 hover:bg-sunk hover:text-ink"}`}
                >
                  <Icon name={s.icon} />
                  {s.label}
                </Link>
              );
            })}
          </nav>
          <SidebarSummary />
          {/* Account menu opens upward, inside the sidebar (see .sidebar-wallet in globals.css). */}
          <div className="sidebar-wallet relative z-40 mt-auto border-t border-line pt-4">
            <WalletButton />
          </div>
        </aside>

        <div className="flex min-w-0 flex-1 flex-col md:pl-64">
          {/* top bar (phones) */}
          <header className="sticky top-0 z-20 border-b border-line bg-paper/90 backdrop-blur md:hidden">
            <div className="flex items-center justify-between gap-3 px-4 py-3">
              <Link href="/invoices" className="text-[18px] font-semibold tracking-[-0.03em]">
                {APP_NAME}
              </Link>
              <div className="min-w-0 shrink-0">
                <WalletButton />
              </div>
            </div>
            <nav className="flex gap-1 overflow-x-auto px-3 pb-2">
              {NAV.map((s) => (
                <Link
                  key={s.href}
                  href={s.href}
                  className={`flex min-h-10 shrink-0 items-center gap-2 rounded-full px-3.5 text-[13px] font-medium ${s.match(path) ? "bg-ink text-surface" : "text-ink/70"}`}
                >
                  <Icon name={s.icon} />
                  {s.label}
                </Link>
              ))}
            </nav>
          </header>
          <main className="flex-1 pt-6">{children}</main>
        </div>
      </div>
    );

  // Signed out on an app page or the market: a simple top bar with sign-in.
  return (
    <div className="flex w-full flex-1 flex-col">
      <header className="relative z-10 mx-auto flex w-full max-w-6xl items-center justify-between gap-3 px-4 py-4 md:px-8">
        <Link href="/" className="text-[19px] font-semibold tracking-[-0.03em]">
          {APP_NAME}
        </Link>
        <div className="flex items-center gap-2">
          <Link href={`/signin?next=${encodeURIComponent(path)}`} className="inline-flex min-h-11 items-center rounded-full bg-ink px-5 text-sm font-medium text-surface hover:bg-ink/85">
            Sign in
          </Link>
        </div>
      </header>
      <main className="flex-1">{children}</main>
    </div>
  );
}

export function Container({ children, narrow }: { children: ReactNode; narrow?: boolean }) {
  return <div className={`mx-auto w-full ${narrow ? "max-w-2xl" : "max-w-5xl"} px-4 pb-24 pt-2 md:px-8`}>{children}</div>;
}
```

## 5. Live summary card for the sidebar

```tsx
"use client";

import Link from "next/link";
import { useCallback, useEffect, useState } from "react";
import { useApi, useMe, useOwnerChannel } from "@/lib/client";
import { displayStatus, fmtUsd, type InvoiceStatus } from "@/lib/money";

type Row = { id: string; status: InvoiceStatus; total_cents: number; due_date: string | null };

/** The freelancer's money at a glance: paid, waiting on clients, overdue. Updates live. */
export function SidebarSummary() {
  const { call, isAuthenticated } = useApi();
  const { me } = useMe();
  const [rows, setRows] = useState<Row[] | null>(null);
  const load = useCallback(() => {
    call<{ invoices: Row[] }>("/api/invoices").then((r) => setRows(r.invoices), () => setRows([]));
  }, [call]);
  useEffect(() => {
    if (isAuthenticated) load();
  }, [isAuthenticated, load]);
  const onEvent = useCallback((e: string) => e === "invoice" && load(), [load]);
  useOwnerChannel(me?.profile.realtime_key, onEvent);

  const sum = (pred: (r: Row & { d: string }) => boolean) => {
    const xs = (rows ?? []).map((r) => ({ ...r, d: displayStatus(r.status, r.due_date) })).filter(pred);
    return { cents: xs.reduce((a, r) => a + r.total_cents, 0), n: xs.length };
  };
  const paid = sum((r) => r.d === "paid");
  const waiting = sum((r) => r.d === "sent");
  const overdue = sum((r) => r.d === "overdue");

  return (
    <div className="mt-8 rounded-[13px] border border-line bg-paper/60 p-3">
      <div className="px-1 text-[11px] font-medium uppercase tracking-wider text-muted">Your money</div>
      {rows === null ? (
        <div className="mt-3 space-y-2 px-1">
          {[0, 1, 2].map((i) => (
            <div key={i} className="h-8 animate-pulse rounded-lg bg-sunk" />
          ))}
        </div>
      ) : (
        <ul className="mt-2">
          <Line label="Paid" value={fmtUsd(paid.cents)} note={`${paid.n} invoice${paid.n === 1 ? "" : "s"}`} tone="ok" />
          <Line label="Waiting on clients" value={fmtUsd(waiting.cents)} note={`${waiting.n} sent`} />
          <Line label="Overdue" value={fmtUsd(overdue.cents)} note={`${overdue.n} late`} tone={overdue.n ? "alert" : undefined} />
        </ul>
      )}
      {rows && rows.length === 0 ? (
        <Link href="/invoices/new" className="mt-2 block rounded-lg px-1 py-1.5 text-[12px] text-muted underline underline-offset-2 hover:text-ink">
          No invoices yet: make your first one
        </Link>
      ) : null}
    </div>
  );
}

function Line({ label, value, note, tone }: { label: string; value: string; note: string; tone?: "ok" | "alert" }) {
  return (
    <li className="flex items-baseline justify-between gap-2 rounded-lg px-1 py-1.5">
      <span className="min-w-0">
        <span className="block text-[13px] text-ink/80">{label}</span>
        <span className="block text-[11px] text-muted">{note}</span>
      </span>
      <span className={`num shrink-0 text-[14px] font-semibold ${tone === "ok" ? "text-ok" : tone === "alert" ? "text-alert" : "text-ink"}`}>{value}</span>
    </li>
  );
}
```

## 6. One-screen create page (two columns, only inner regions scroll)

```tsx
  return (
    // One screen on desktop: speak on the left, links and the button on the right.
    <div className="mx-auto flex w-full max-w-5xl flex-col px-4 pb-6 md:h-[calc(100dvh-24px)] md:px-8">
      <h1 className="text-[28px] font-semibold tracking-tight">New invoice</h1>
      <p className="mt-1 text-sm text-muted">Say who it’s for, the work, and the amount. “Invoice Acme for the landing page, eight hundred dollars, due in seven days.”</p>

      <div className="mt-4 grid gap-4 md:min-h-0 md:flex-1 md:grid-cols-2">
        <section className="surface flex flex-col p-5 md:min-h-0">
          <div className="flex justify-center py-2">
            <RecordButton onText={onText} fetcher={authedFetch} label="Tap and say the invoice" size={200} />
          </div>
          <div className="mt-3 flex items-center justify-between">
            <span className="text-[13px] font-medium text-muted">What you said</span>
            {transcript ? (
              <button className="text-xs text-muted underline" onClick={() => setTranscript("")}>
                Clear
              </button>
            ) : null}
          </div>
          <textarea
            value={transcript}
            onChange={(e) => setTranscript(e.target.value)}
            rows={3}
            placeholder="Your words appear here. You can fix them, or type instead."
            className="mt-1 w-full resize-none rounded-xl border border-line bg-paper/40 p-3 text-[15px] outline-none focus:border-ink md:min-h-0 md:flex-1"
          />
        </section>

        <section className="flex flex-col gap-4 md:min-h-0">
          <div className="flex flex-col gap-4 md:min-h-0 md:flex-1 md:overflow-y-auto">
            <Panel title="Links">
              <LinkOrPaste
                label="Client website or job post"
                hint="Where the client's name, email and the agreed rate are"
                url={clientUrl}
                setUrl={setClientUrl}
                paste={pasteClient}
                setPaste={setPasteClient}
              />
              <div className="h-3" />
              <LinkOrPaste label="Delivered work" hint="A live site, repo, design preview or published page" url={workUrl} setUrl={setWorkUrl} paste={pasteWork} setPaste={setPasteWork} />
            </Panel>

            {started ? (
              <Panel title="Reading the pages with Firecrawl">
                <ul className="flex flex-col gap-2">
                  {(Object.keys(JOB_LABEL) as Job[]).map((j) => (
                    <JobRow key={j} label={JOB_LABEL[j]} s={jobs[j]} onPaste={(text) => retry(j, text)} />
                  ))}
                </ul>
                {invoiceId && Object.values(jobs).every((j) => j.state !== "running") ? (
                  <div className="mt-4">
                    <Button kind="ghost" onClick={() => router.push(`/invoices/${invoiceId}`)}>
                      Review with what was found
                    </Button>
                  </div>
                ) : null}
              </Panel>
            ) : null}
          </div>

          <ErrorLine>{error}</ErrorLine>
          <Button onClick={fetchDetails} disabled={busy || !transcript.trim()} className="w-full">
            {busy ? "Fetching details…" : invoiceId ? "Fetch again" : "Fetch details"}
          </Button>
        </section>
      </div>
    </div>
  );
}
```

The list dashboard uses the same outer wrapper:

```tsx
<div className="mx-auto flex w-full max-w-5xl flex-col px-4 pb-6 md:h-[calc(100dvh-24px)] md:px-8">
  {/* header row */}
  <div className="mt-5 grid gap-4 md:min-h-0 md:flex-1 md:grid-cols-[minmax(0,1fr)_260px]">
    <section className="surface flex flex-col p-3 md:min-h-0">
      {/* filter pills */}
      <div className="md:min-h-0 md:flex-1 md:overflow-y-auto">{/* list */}</div>
    </section>
    <aside className="surface hidden flex-col items-center justify-center gap-4 p-5 text-center md:flex">
      <VoiceOrb size={180} /> {/* + one line + one CTA */}
    </aside>
  </div>
</div>
```

`24px` = the `pt-6` on `<main>`; change both together. Every ancestor of a scroller needs `min-h-0`.

## 7. Voice orb wrapper

```tsx
"use client";

import { Shdr33 } from "@/components/ui/shdr-33";

/**
 * The voice orb (SHDR-33 shader from orbkit). `demo` loops on its own (hero);
 * `active` follows the live mic `level`; `thinking` while we transcribe or parse.
 */
export function VoiceOrb({
  level = 0,
  active = false,
  demo = false,
  thinking = false,
  size = 132,
}: {
  level?: number;
  active?: boolean;
  demo?: boolean;
  thinking?: boolean;
  size?: number;
}) {
  const state = thinking ? "thinking" : active || demo ? "speaking" : "idle";
  return (
    <Shdr33
      size={size}
      state={state}
      volumes={active ? { input: Math.min(1, level * 1.6), output: Math.min(1, 0.3 + level) } : undefined}
      wrapper="ring"
      wrapperColor="rgba(29,23,48,.18)"
      maxDpr={1.5}
    />
  );
}
```

Recorder hook essentials: AnalyserNode RMS → `level` (0..1); record start time; on stop, if
`< 1200ms` don't upload, show "That was too short. Tap the orb, say the whole invoice, then tap again
to stop."; strip `[...]`/`(...)` tags from the transcript; empty → "I didn't hear any words. Check
that your mic is on…".
