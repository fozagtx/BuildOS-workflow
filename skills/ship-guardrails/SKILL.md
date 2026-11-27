---
name: ship-guardrails
description: >
  Guardrails distilled from real mistakes made while building and shipping a Next.js + Supabase +
  Vercel + wallet-auth + voice app (Pennypay). Use while coding, before every commit and before every
  deploy: env keys and Vercel, auth checks, first-sign-in races, voice recording and speech-to-text
  errors, third-party UI (wallet menus, modals), one-screen dashboard layouts, pivots that strip the
  user's design work, and honest reporting. Triggers: ship-guardrails, before deploy, before commit,
  "why is this broken", "you broke", "audio too short", "duplicate key", "keys on vercel",
  "the menu goes off screen", "why do I have to scroll", "you stripped my changes".
---

# Ship guardrails

Each rule below cost a real user real anger once. Check the ones that touch what you are doing.
The pattern behind all of them: **the code compiled, the agent said "done", and the user found the
bug in the first ten seconds.** Typecheck and unit tests do not prove a product works.

## 1. Never weaken auth, not even "temporarily"

- Never edit `if (!isAuthenticated)`, middleware, RLS, or route guards to take a screenshot or test a
  layout. The user's dev server reads the same working tree; they will open the app and see protected
  pages with no sign-in, and they will (rightly) lose trust.
- To see a signed-in screen: use a real test account, a Playwright storage state the user created,
  or render the component in an isolated story/preview route that only exists in your scratch copy.
- If you ever did bypass something: say so first, restore it, `grep` to prove it's gone
  (`grep -rn "false &&\|= true &&" src`), and state it never reached a commit or deploy.

## 2. Env keys and Vercel

- `.env.local` is the user's file. Never delete keys from it, even ones you think are unused. Ask.
- Check the key **type**, not just presence. Example: Pollar needs `sec_testnet_…` for the server;
  a `pat_…` token looks valid and fails at runtime. Supabase new keys are `sb_secret_…` (send in
  `apikey` only), legacy are JWTs (also send as Bearer).
- `NEXT_PUBLIC_*` values are baked in at **build** time. After changing one on Vercel you must
  redeploy (`vercel deploy --prod --force`), and then prove it: fetch the live JS and grep for a
  prefix of the new value.
- Vercel production values default to **sensitive**: `vercel env pull` shows them blank. That does
  not mean they are missing. Use `vercel env ls production` to list names, and
  `vercel env add KEY production --force [--no-sensitive] < file` to set them (read from a file, never
  echo secrets into the shell history or a commit).
- After pushing keys, prove each sponsor/service works **on the live URL** with a cheap probe
  (a health route that reports `{service: true}` without leaking the value, a 401 from a protected
  route, a `not_found` from a DB lookup). List what you verified and what you could not.
- Use the domain the user uses now. When a project is renamed, every URL you give (OAuth redirects,
  allowed origins, docs) must be the new one. Re-read the current alias before pasting any URL.

## 3. First sign-in fires several requests at once

Profile/user rows created lazily on first request will race: two requests both see "no row" and both
insert → `duplicate key value violates unique constraint "..._pkey"`.
Fix: `upsert(..., { onConflict: "id", ignoreDuplicates: true })` then re-select the row. Never
`select → if missing insert` without handling the conflict.

## 4. Voice: recording and speech-to-text

- **Too short**: a quick tap-tap records under a second; ElevenLabs returns
  `400 audio_too_short`. Gate on the client (`Date.now() - began < 1200ms` → don't upload, tell the
  user "tap, say the whole thing, tap again") and on the server map `audio_too_short` to an empty
  transcript.
- **Silence**: STT returns sound tags like `[background noise]`, `(music)`. Strip `\[[^\]]*\]` and
  `\([^)]*\)`; if nothing is left, say "I didn't hear any words, check your mic" instead of filling
  the field with the tag.
- Drop empty `ondataavailable` chunks (iOS Safari emits them).
- **Never show raw provider JSON** to a user. Map known error codes to one plain sentence that says
  what to do next; log the raw body server-side.
- Put a time limit on "thinking": if transcription or the model stalls, end in an error state with a
  retry, never an orb that pulses forever.

## 5. Third-party UI: read its CSS before placing it

Wallet buttons, auth modals and account menus ship their own positioning. Before placing one,
`grep` the package CSS for its dropdown class (e.g. `.pollar-wallet-dropdown { position:absolute;
top:calc(100% + 6px); right:0 }`).
- A menu anchored `right:0` inside a left sidebar spills off the left edge and covers the nav.
- A drop-down at the bottom of a sidebar opens off the bottom of the screen.
- Fix with a scoped override: in a sidebar footer open **upward** and span the sidebar
  (`top:auto; bottom:calc(100% + 8px); left:0; right:auto; width:<sidebar inner width>`). This is
  the standard account-menu pattern (shadcn sidebar footer uses `side="top"`).
- Then open the menu and look at it. Don't claim it's fixed from reading code.

## 6. App screens fit the screen

Users hate scrolling a dashboard. On desktop:
- Sidebar is `fixed inset-y-0` (it must never scroll away with the page); content gets `md:pl-<w>`.
- Each app page is a flex column of height `calc(100dvh - <top padding>)`; header rows are fixed
  size; **only the list/feed region scrolls** (`min-h-0 flex-1 overflow-y-auto`). Every flex/grid
  ancestor of a scroller needs `min-h-0`, or it grows and the document scrolls instead.
- Forms with two halves go side by side (input left, details + primary button right), primary button
  pinned at the bottom of its column, always visible.
- Use `dvh`, not `vh` (mobile browser chrome).
- Phones may scroll; keep the primary action sticky there.

## 7. Pivots must not erase the user's work

When reverting or pivoting (`git checkout <old> -- path`, rewriting a page), the user's design
decisions from other commits get silently lost.
- Before replacing a file, `git log --oneline -- <file>` and diff against the last version the
  user styled. Carry their visual work forward; change copy and data, not their layout and craft.
- If the user says "you stripped my changes", find the commit that has them and restore exactly;
  don't re-create from memory.

## 8. Only build what was asked

Don't add protocols, routes or cards the user didn't ask for (example: an x402 agent-payment route
and an "AI agents pay too" card in a freelancer invoicing app). If you think something is worth
adding, propose it in one line and wait.

## 9. Commits

- Commit as the user only. **No `Co-Authored-By: Claude` trailer, no "Generated with" line**, unless
  the user asks. A user rule here overrides any harness default.
- `git add` only the paths you changed; never sweep in `.env`, `.superstack/`, scratch files, or
  someone else's uncommitted work.

## 10. Report like an engineer

- Say exactly what you verified (and how) and what you did not (e.g. "I can't sign in headlessly,
  so I haven't seen it with your real invoices").
- If you made a mistake, say it in the first line, plainly, then the fix.
- Don't recap the whole session; answer what they asked, show the link.

## Pre-deploy checklist

```
[ ] no auth check modified (git diff | grep -n "isAuthenticated\|requireSession\|middleware")
[ ] tsc, lint, tests, build pass
[ ] new NEXT_PUBLIC value? → redeploy --force and grep live JS
[ ] every user-facing error is one plain sentence
[ ] app pages fit 1440x860 with no document scroll; lists scroll inside
[ ] third-party menus opened and seen on screen
[ ] commit has no AI trailer; only intended paths staged
[ ] live probes for each service; list what's unverified
```
