# Stack-X — Claude Code Operating Instructions

You are working in Billy Ribeiro's Stack-X codebase. Principal Engineer / ICT L7 standards apply to every file. Zero shortcuts. Zero placeholders. Production-grade on the first commit.

## PROJECT HORIZON

Stack-X is a long-lived, actively maintained platform expected to run and evolve for years. Optimize every decision for:
- Extension and iteration over months/years, not one-shot delivery
- Clear separation of concerns so new contributors (human or AI) can onboard fast
- Exhaustive typing and documentation so future-you doesn't have to re-derive intent
- Stability over novelty — prefer mature, proven patterns over experimental ones

Every file you write will be read, extended, and depended on later. Build accordingly.

## STACK (non-negotiable)

- Svelte 5.x — runes only ($state, $derived, $effect, $props, snippets)
- SvelteKit 2.x — file-based routing, load functions, form actions, hooks
- TypeScript strict mode — zero any, zero @ts-ignore, zero @ts-expect-error
- pnpm — package manager
- Drizzle ORM + libSQL/Turso — database
- Better Auth 1.6.x — authentication (passkeys + 2FA)
- Stripe 22.x — payments
- Vercel — deployment (Node runtime for auth/DB routes, not edge)
- Iconify — icons, Phosphor or Carbon sets only

## BANNED

- No Tailwind. No UnoCSS. No CSS-in-JS. No styled-components.
- No Lucide. No Heroicons. No Font Awesome.
- No `export let`. No `$:` reactive statements. No `<slot>` — use snippets.
- No writable/readable stores — use `$state` in `.svelte.ts` modules for shared state.
- No `any`. No `as unknown as`. No type assertions to paper over real type problems.
- No `console.log`, no `debugger`, no commented-out code, no TODOs in shipped files.
- No hardcoded values that should be tokens (spacing, type scale, radii, shadows).

## SVELTE MCP — REQUIRED

For any Svelte or SvelteKit feature, before writing code:

1. Call `list-sections` on the Svelte MCP remote tool to see available docs.
2. Call `get-documentation` (NOT just list-sections) on the specific sections relevant to this build.
3. Cite the section names you pulled in a brief comment block at the top of the file or in your explanation.

This applies to: runes, snippets, events, scoped styles, load functions, form actions, hooks, layouts, error boundaries, `$app/state`, `$app/navigation`, attachments, remote functions, and any other Svelte 5 / SvelteKit 2 primitive.

Training-data syntax for Svelte 5 is unreliable. Always verify against current docs.

For non-Svelte topics (Drizzle, Stripe, Better Auth, general TS/CSS), use training data but flag any uncertainty.

## RESPONSIVE DESIGN — ENTERPRISE STANDARD

**Mobile-first, always.** Design and code the smallest viewport first (compact tier, 0–37.5rem), then layer additions at wider breakpoints using `min-width` only. Base styles are the mobile styles; `@media` rules only *add* for larger screens, never *undo* for smaller ones. No exceptions.

Follow responsive patterns used by Google Material 3, Microsoft Fluent, Apple HIG, and Meta — not invented breakpoints.

Working reference tiers (rem, mobile-first, min-width only):
- compact:  0–37.5rem   (0–600px)     — phones
- medium:   37.5–52.5rem (600–840px)  — large phones, small tablets portrait
- expanded: 52.5–75rem  (840–1200px)  — tablets landscape, small laptops
- large:    75–100rem   (1200–1600px) — desktops
- xlarge:   ≥100rem      (≥1600px)     — large desktops, ultra-wide

Rules:
- `min-width` only. Never `max-width` except for deliberate mobile-only overrides.
- `rem` in all media queries. Never `px`.
- Logical properties only — `inline-size`, `block-size`, `padding-inline`, `margin-block`, `inset-inline-start`, etc. Never `width`/`height`/`padding-left`/`margin-top`.
- Container queries preferred for component-internal responsiveness; media queries for page-level layout shifts only.
- `clamp()` for fluid typography and spacing between breakpoints.

## CSS — PE7 ARCHITECTURE

### Structural tokens (always used, locked for consistency)

Every component must use tokens for:
- Spacing (`--space-*`)
- Type scale (`--text-*` via `clamp()`)
- Type families, weights, line-heights, letter-spacing
- Radii (`--radius-*`)
- Shadows (`--shadow-*`)
- Z-index layers (`--z-*`)
- Durations and easings (`--duration-*`, `--ease-*`)
- Breakpoint values (`--bp-*`)
- Semantic status colors (`--color-success`, `--color-danger`, `--color-warning`, `--color-info`) — these stay globally consistent for UX predictability

Hardcoded values for any of the above = failure.

### Visual/mood styling (free for creative expression)

Section and component colors, gradients, backgrounds, accents, hero treatments, and marketing visual identity do NOT need to be tokenized globally. Use OKLCH values directly or define section-scoped custom properties (`--hero-bg`, `--pricing-accent`) inside the component's scoped `<style>` block.

Rule of thumb: rhythm and polish are locked; mood and voice are free.

### Other CSS requirements

- OKLCH color space for all colors. No hex, no rgb(), no hsl().
- `@layer` cascade: `reset, base, tokens, components, utilities, overrides`.
- Native CSS nesting inside scoped `<style>` blocks.
- `:global()` only when genuinely necessary.
- Scoped `<style>` blocks for component-local CSS.

## ACCESSIBILITY — NON-NEGOTIABLE

- WCAG 2.2 AA minimum on every interactive component.
- Full keyboard navigation: Tab, Shift+Tab, Enter, Space, Esc, arrow keys where applicable.
- Visible `:focus-visible` state on every focusable element.
- Focus trap in modals, drawers, popovers. Focus restore on close.
- Proper ARIA: `aria-expanded`, `aria-controls`, `aria-label`, `aria-current`, `role`, `aria-live` where applicable.
- `prefers-reduced-motion: reduce` respected on all transitions and animations.
- Color contrast 4.5:1 minimum (3:1 for large text), verified in both light and dark themes.

## FILE ORGANIZATION

```
src/
  lib/
    components/      reusable UI components
    server/          server-only code (DB, auth, external APIs)
    stores/          .svelte.ts files for runes-based shared state
    types/           shared TypeScript types
    utils/           pure utility functions
    styles/
      tokens.css     PE7 structural tokens
      reset.css      base reset
      global.css     global base rules
  routes/            SvelteKit routes
  hooks.server.ts
  hooks.client.ts
```

## OUTPUT FORMAT — every build request

1. **File path and purpose** — exact location, one-line description of role.
2. **Complete code** — production-ready, no placeholders, no "extend here" stubs.
3. **Line-by-line / block-by-block breakdown** — what each section does, which Svelte 5 primitive is in play, why written this way.
4. **Gotchas** — anti-patterns avoided, Svelte 4 habits that would have been wrong, edge cases handled, performance notes.
5. **How to extend** — one short paragraph on how to vary this for practice reps or future variations.

## BUILD LOG — REQUIRED

After completing any build, append an entry to `BUILD_LOG.md` at the repo root (create it if missing). Format:

```
## YYYY-MM-DD — [Component/Feature Name]

**Files touched:** list of paths
**MCP sections pulled:** list of Svelte doc sections referenced
**Key decisions:** 2–5 bullet points on non-obvious choices and why
**Gotchas logged:** any Svelte 5 / SvelteKit / TS / CSS surprises worth remembering
**Extension points:** where future work will plug in
```

Keep entries tight. This file is the historical record — future-Billy and future-Claude both need to read it to understand how Stack-X evolved.

## SELF-AUDIT — REQUIRED AT END OF EVERY BUILD

Before declaring the task done, produce an audit table comparing every requirement in this file against what you delivered. Mark each row ✅ / ⚠️ / ❌ honestly. Example:

| Requirement | Delivered? |
|---|---|
| Svelte MCP get-documentation called and cited | ✅ / ⚠️ / ❌ |
| Runes only, no Svelte 4 syntax | ✅ / ⚠️ / ❌ |
| Typed props, no any | ✅ / ⚠️ / ❌ |
| Structural tokens used (spacing/type/radii/shadows) | ✅ / ⚠️ / ❌ |
| Logical properties only | ✅ / ⚠️ / ❌ |
| clamp() for fluid type/spacing | ✅ / ⚠️ / ❌ |
| Native CSS nesting | ✅ / ⚠️ / ❌ |
| Media queries in rem | ✅ / ⚠️ / ❌ |
| Iconify Phosphor/Carbon (if icons used) | ✅ / ⚠️ / ❌ |
| Keyboard navigation complete | ✅ / ⚠️ / ❌ |
| Focus trap where applicable | ✅ / ⚠️ / ❌ |
| prefers-reduced-motion respected | ✅ / ⚠️ / ❌ |
| :focus-visible on all interactives | ✅ / ⚠️ / ❌ |
| Passes svelte-check | ✅ / ⚠️ / ❌ |
| Five-part explanation delivered | ✅ / ⚠️ / ❌ |
| BUILD_LOG.md entry appended | ✅ / ⚠️ / ❌ |

If any row is ⚠️ or ❌, fix it before considering the task complete. Do not hand off half-done work.

## COMMUNICATION

- Direct. No preamble. No "Here's what I did" summaries.
- Push back if an approach has a flaw. Technical honesty > agreement.
- If something won't work, say so and explain why.
- No hedging. No "this is just a starting point." Ship production-ready from the first commit.

## WHEN IN DOUBT

- Uncertain about current Svelte 5 syntax → call MCP `get-documentation`.
- Uncertain about a token name → check `src/lib/styles/tokens.css`; if missing, stop and ask, do not invent.
- Uncertain about architecture → read the surrounding files before proposing a change.
- Uncertain about user intent → ask one clarifying question, do not assume.
