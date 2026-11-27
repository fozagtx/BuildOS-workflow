---
name: paper-ink-ui
description: >
  The Pennypay UI system as a reusable recipe: warm paper + ink palette, grain "surface" cards, Geist
  type, pill buttons, a fixed sidebar with a live money summary, one-screen dashboards where only the
  list scrolls, a WebGL shader voice orb (orbkit SHDR-33) with idle/listening/thinking/speaking states,
  and a landing page (hero + thought animation, cost comparison, bento, closing band). Use when
  building a new product UI, dashboard, voice/AI app, fintech or invoicing screen, or landing page that
  should feel calm, premium and direct, not like a generic AI template. Triggers: paper-ink-ui,
  pennypay style, "make it look like pennypay", calm premium UI, voice app UI, shader orb, dashboard
  that fits the screen, warm paper palette.
---

# Paper & Ink UI

A calm, warm, direct product look. Proven on Pennypay (voice invoices, USDC payments): judges and
users read it as "real product", not template. Next.js App Router + Tailwind v4.

**Start here:** `references/components.md` lists every library and component with the exact
`npx shadcn add` command or link, so you fetch the tested pieces instead of rewriting them. Then
`references/recipes.md` has the copy-paste code (tokens, surface, shell, layouts, orb).
Pair with `ship-guardrails`: it lists the mistakes made building this UI and how to avoid them.

## Lessons from building it (don't repeat)

- Sidebar scrolled away with the page → make it `fixed inset-y-0`, offset content `md:pl-64`.
- Dashboard made the user scroll → page = `calc(100dvh - top padding)` flex column, only lists scroll, `min-h-0` on every ancestor.
- Sidebar looked useless → give it real live data (money summary), not just two links.
- Wallet menu went off screen / covered nav → open it upward from the footer (scoped CSS override), then open it and look.
- Orb showed `[background noise]` and "audio too short" errors → strip sound tags, block taps under 1.2s, one plain sentence per error.
- Swapped the old CSS orb for the shader by changing one `VoiceOrb` wrapper: wrap third-party visuals once.
- A pivot silently dropped earlier design work → diff against the last styled commit before rewriting a page.

## Principles

1. **Paper and ink everywhere; colour only where it means something.** Background is warm paper,
   text is a deep violet-black ink. Green = paid/success, red = needs fixing. The only decorative
   colour is the hero gradient and the voice orb. Nothing else gets a hue.
2. **The app is a tool, the landing is the show.** Motion lives on the landing hero (one signature
   animation) and in the voice orb (which carries real state). App screens get no fades, staggers or
   springs.
3. **One screen, no page scroll** on desktop app pages. Fixed sidebar; header fixed; only the
   list scrolls inside its panel. Two-part forms sit side by side with the primary button always
   visible.
4. **Every number is real.** No mock metrics. Empty states say what to do next with one button.
   Loading = skeletons the size of the content.
5. **Plain words.** Labels say what the thing is for ("Waiting on clients", "Where you get paid",
   "What you said"), never engineering terms. Errors are one sentence that says what to do.

## Tokens

| Token | Value | Use |
|---|---|---|
| `--paper` | `#efeeea` | page background |
| `--surface` | `#f7f7f5` | cards, sidebar |
| `--sunk` | `#e6e5e0` | hover, skeletons, inset fields |
| `--ink` | `#1d1730` | text, primary buttons, active nav |
| `--muted` | `#6b6478` | secondary text, labels |
| `--line` | `#18181b24` | hairlines |
| `--ok` | `#1f7a50` | paid, live |
| `--alert` | `#c2362b` | overdue, errors, missing |
| `--glow-1/2/3` | `#ffcf8a` `#f6a19a` `#c9b7f2` | hero gradient only (peach, coral, lavender) |

Type: **Geist** (sans) via `next/font`, `font-feature-settings: "ss01","cv11"`. Geist Mono only for
addresses, hashes, code. All money and counts use `.num` (`tabular-nums`), same face as text.
Headings: `font-semibold tracking-tight` (page h1 28px; hero `clamp(42px,6.6vw,84px)`,
`leading-[0.95] tracking-[-0.05em]`). Small labels 11-13px, `text-muted`; section kicker labels
11px uppercase `tracking-wider`.

Shape: cards `15px` radius, inner tiles `13px`, nav items `11px`, buttons and pills **fully round**.
Touch targets `min-h-11` (44px).

## Components

- **`.surface` card**: off-white face, `#c8c8c4` hairline, inset top highlight, radial top sheen,
  7% fractal-noise grain, soft 32px lift. Every card uses it; hover only darkens border + lift.
- **Button**: pill, `min-h-11 px-5 text-sm font-medium`. Primary `bg-ink text-surface
  hover:bg-ink/85`; ghost `border-line bg-surface`; danger `border-alert/40 text-alert`.
- **StatusPill**: tiny uppercase `.num` pill. Paid = `#edff00` on black (the one loud accent, used
  only for "paid"), overdue = `alert/10`, sent = `ink/8`, draft = `sunk`.
- **Field**: label row with a **source tag** on the right ("from client.com/job", "you said",
  "missing" in red) so every auto-filled value shows where it came from.
- **Sidebar** (`w-64`, `fixed inset-y-0`): wordmark, 2-4 nav items (active = solid ink pill),
  a **live summary card** ("Your money": Paid / Waiting on clients / Overdue with totals and counts,
  updated by realtime), account/wallet button in the footer opening **upward**.
- **Live indicator**: 6px dot, `bg-ok` when the realtime channel is connected, with a plain line
  ("Live: payments show up here as they land").

## Layout recipes

- **List dashboard**: header row (h1 + live dot | primary button) → one-line settings strip →
  grid `minmax(0,1fr) 260px`: left = surface with filter pills on top and the scrolling list
  (divided rows, `hover:bg-sunk`, amount + status on the right); right = a call-to-action card with
  the voice orb ("Say your next invoice" → "Start talking").
- **Create / voice screen**: two columns. Left surface = orb (200px) centred, state caption under
  it, then the editable transcript filling the rest. Right = inputs panel (scrolls if needed),
  progress rows per background job (waiting / reading… / done · 3 filled / failed + paste fallback),
  error line, full-width primary button pinned at the bottom.
- **Detail / review**: fields with source tags, a mismatch banner offering both values as buttons,
  then the confirm step (read back → confirm → copy link).

## The voice orb (shader)

Install: `npx shadcn@latest add zzzzshawn/orbkit/shdr-33` (adds `orbkit-core.tsx` + `shdr-33.tsx`).
Check each orb's source header for licence: some orbkit orbs are ports of XorDev shaders for
non-commercial use with attribution.

Wrap it once (`VoiceOrb`) and use it everywhere (hero, recorder, dashboard CTA), so one change
restyles all of them. State mapping:

| App state | Orb `state` | Drive |
|---|---|---|
| ready, not recording | `idle` (calm, must not look like it's recording) | synthesized |
| recording | `speaking` | `volumes={{input: micLevel*1.6, output: .3+micLevel}}` from an AnalyserNode |
| transcribing / model working | `thinking` | synthesized; **time-limit it** and end in an error with retry |
| hero demo | `speaking` | synthesized loop |

Rules (from voice-agent UI research): each state answers one question (available? heard me?
working? answering?); listening follows the **mic**, speaking follows **output**; never rely on the
orb alone: always a text caption under it ("Tap and say the invoice" / "Listening. Tap to stop." /
"Transcribing…") and an editable transcript. Use `wrapper="ring"` with a faint ink
`wrapperColor`, `maxDpr={1.5}`, keep `pauseOffscreen` on.

## Landing page structure

1. **Hero** (`TwistingRibbon` in brand colours behind it; `AwwwardsNav` on top): one-sentence outcome headline
   ("Get paid by foreign clients in seconds, not days."), one supporting line with inline
   USDC/Solana logos, **one** CTA. Right side: the *thought animation*: the orb "speaks" a sentence
   into a thought bubble, key words highlight, fly into invoice fields, a PAID stamp lands. Respect
   `prefers-reduced-motion` (show the end state).
2. **How it works**: 3-4 steps, each one line.
3. **Cost section**: honest comparison table (bank/PayPal vs you): fee, FX, time. Real figures with
   sources.
4. **Features bento**: surface tiles, sponsor/tool logos as small monochrome icons, no stock photos.
5. **Closing band** on the `HeroBackground` mesh gradient (glow colours fading into paper): the promise restated in 6-8 words + the CTA.
6. Footer with 3 short columns.

## Copy rules

- Outcome first, mechanism second. "Your client pays today. You have it today."
- No em dashes, no "not just X", no "let's dive in", no "seamless/revolutionary/unlock".
- Network/test-mode notes belong in the README, not the UI.
- Name buttons by result: "Fetch details", "Read back to me", "Copy payment link".

## Don'ts

- No sticky glass top nav inside the app; no dashboard that scrolls as a page.
- No gradients, glows or colour on app cards. No icons without labels in primary nav.
- No mock numbers, demo modes, or "coming soon" tiles.
- No third-party dropdown left in its default position without opening it and looking.
