# Paper & Ink UI: every library and component

Everything the Pennypay UI uses, with the exact command or link to fetch it again.
Fetch before writing your own: these are tested in the real app.

## Install commands (shadcn registries)

```bash
# Voice orb (WebGL shader). 33 variants: shdr-01 … shdr-33. We use shdr-33.
npx shadcn@latest add zzzzshawn/orbkit/shdr-33          # adds ui/orbkit-core.tsx + ui/shdr-33.tsx

# VengeanceUI (landing pieces)
npx shadcn@latest add https://raw.githubusercontent.com/Ashutoshx7/VengeanceUI/main/public/r/awwwards-nav.json
npx shadcn@latest add https://raw.githubusercontent.com/Ashutoshx7/VengeanceUI/main/public/r/twisting-ribbon.json
npx shadcn@latest add https://raw.githubusercontent.com/Ashutoshx7/VengeanceUI/main/public/r/research-bento-grid.json
npx shadcn@latest add https://raw.githubusercontent.com/Ashutoshx7/VengeanceUI/main/public/r/kinetic-text-loader.json
npx shadcn@latest add https://raw.githubusercontent.com/Ashutoshx7/VengeanceUI/main/public/r/magnetic-spotlight-marquee.json

# gradients.sh (animated gradient backgrounds). Add the registry to components.json:
#   "registries": { "@gradients": "https://gradients.sh/r/{name}.json" }
npx shadcn@latest add https://gradients.sh/r/hero-background.json   # hero + closing band (kind="mesh")
npx shadcn@latest add https://gradients.sh/r/grain-gradient.json
npx shadcn@latest add https://gradients.sh/r/radial-glow.json
# also available: mesh-gradient, aurora, waves, linear-flow, section-fade,
#                 gradient-text, gradient-card, gradient-border, gradient-button
```

Links to browse more:
- orbkit shader orbs: https://github.com/zzzzshawn/orbkit (credit note: some orbs are XorDev ports, non-commercial with attribution; read each file's header)
- VengeanceUI: https://github.com/Ashutoshx7/VengeanceUI
- gradients.sh: https://gradients.sh
- 21st.dev component search (MCP): https://21st.dev/mcp

## npm libraries

| Package | What for | Docs |
|---|---|---|
| `next` 16 (App Router, cacheComponents) | framework | https://nextjs.org/docs |
| `react` / `react-dom` 19 | UI | https://react.dev |
| `tailwindcss` 4 + `@tailwindcss/turbopack` | styling, `@theme inline` tokens | https://tailwindcss.com/docs |
| `next/font` Geist, Geist Mono | type | https://vercel.com/font |
| `framer-motion` | landing motion only | https://motion.dev |
| `gsap` | ribbon / marquee animation | https://gsap.com/docs |
| `lenis` | smooth scroll on the landing (off for reduced motion) | https://github.com/darkroomengineering/lenis |
| `@phosphor-icons/react` | icons | https://phosphoricons.com |
| `react-icons` | brand icons | https://react-icons.github.io/react-icons |
| `@pollar/react`, `@pollar/core`, `@pollar/solana-wallet-standard-adapter` | sign-in, wallet button, payments | https://docs.pollar.xyz |
| `@supabase/supabase-js` | data + realtime broadcast for live UI | https://supabase.com/docs |
| `@solana/web3.js`, `@solana/spl-token` | USDC checks | https://solana.com/docs |
| `@anthropic-ai/sdk` | AI parsing (via OpenServ SERV base URL) | https://docs.anthropic.com |
| `zod` | schemas | https://zod.dev |
| ElevenLabs (REST: STT `scribe_v2`, TTS `eleven_multilingual_v2`) | voice | https://elevenlabs.io/docs |
| Firecrawl (REST `/v2/scrape` with JSON schema) | read client/work pages | https://docs.firecrawl.dev |
| `vitest` | tests | https://vitest.dev |

## Components we built (in `src/components/`)

| Component | File | Role |
|---|---|---|
| `Shell` | `shell.tsx` | picks layout: bare (landing/sign-in), sidebar app, or signed-out top bar; fixed `w-64` sidebar, phone top bar with pill nav |
| `Container`, `Panel` | `shell.tsx` | page width (`max-w-5xl` / narrow `max-w-2xl`); titled `.surface` section |
| `Button` | `shell.tsx` | pill button: primary / ghost / danger, `min-h-11` |
| `StatusPill` | `shell.tsx` | draft / sent / overdue / paid pill (paid = `#edff00` on black) |
| `Field` + `SourceTag` | `shell.tsx` | input with "from host/path", "you said", "missing" provenance tag |
| `ErrorLine`, `SignedOut` | `shell.tsx` | one-sentence error; sign-in prompt card |
| `SidebarSummary` | `sidebar-summary.tsx` | live "Your money" card: Paid / Waiting on clients / Overdue |
| `VoiceOrb` | `voice-orb.tsx` | wraps `Shdr33`; idle / speaking (mic level) / thinking |
| `RecordButton` | `record-button.tsx` | tap to talk, tap to stop, caption + error under the orb |
| `ThoughtAnimation` | `thought-animation.tsx` | hero: orb speaks a sentence into a bubble → words fly into invoice → PAID stamp |
| `HeroBackground` | `hero-background.tsx` | gradients.sh mesh gradient in glow colours, fades into paper |
| `GradientBackground` / `GradientCanvas` | `gradient-surface.tsx` | gradients.sh engine |
| `AsciiField` | `ascii-field.tsx` | animated ASCII interference pattern (sign-in side panel) |
| `SolanaLogo`, `UsdcLogo`, `UsdcOnSolana` | `brand-logos.tsx` | inline brand marks for copy lines |
| `PageLoader` | `page-loader.tsx` | app loading state (uses `KineticTextLoader`) |
| `SmoothScroll` | `smooth-scroll.tsx` | Lenis for the landing |
| `Md` | `md.tsx` | safe tiny markdown renderer (no HTML) |
| `Providers` | `providers.tsx` | Pollar provider mounted after hydration (wallet adapters) |

Registry components in `src/components/ui/`: `awwwards-nav`, `twisting-ribbon`, `research-bento-grid`,
`kinetic-text-loader`, `magnetic-spotlight-marquee`, `orbkit-core`, `shdr-33`.

## Landing page, top to bottom (as shipped)

1. `AwwwardsNav`: logo, menu with columns (Explore / App / Paid in), Sign in.
2. Hero `<section min-h-[92svh]>`: `TwistingRibbon` (brand colours: coral face, peach/lavender/paper
   folds) behind; left = h1 + line with `UsdcOnSolana` + one `CTA` ("Start talking"); right =
   `ThoughtAnimation` with the shader orb.
3. `HowItWorks`: steps in one line each, sponsor icons.
4. `CostSection` (`id="cost"`): bank/PayPal vs Pennypay: $50-100 vs under $0.01, 3-5 days vs seconds.
5. `Features`: `ResearchBentoGrid` tiles.
6. Closing band on `HeroBackground kind="mesh"` (`#ffcf8a #f6a19a #c9b7f2 #f4f1ec`, speed .35):
   "Your client pays today. You have it today." + CTA.
7. Footer: border-top, 13px muted, two sides.

Sign-in page: split screen, Pollar sign-in on one side, `AsciiField` + headline on the other.

## Dashboard, as shipped

- Fixed sidebar: wordmark → nav (Invoices, New invoice) → `SidebarSummary` → wallet button in the
  footer, menu opening upward.
- `/invoices`: header (h1 + live dot | New invoice) → "Paid to 4RQh…D6eq as NAME · change" →
  grid: list panel (filter pills + scrolling rows) | orb CTA card. Page height `calc(100dvh-24px)`.
- `/invoices/new`: two columns: orb + transcript | links panel + Firecrawl job rows + Fetch details.
