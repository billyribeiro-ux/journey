# Build Log

Historical record of every build in Stack-X. Keep entries tight; focus on non-obvious decisions.

---

## 2026-04-23 — Navbar + Hero + Logo + Favicons + Tokens foundation

**Files touched:**
- `src/lib/styles/tokens.css` (new) — PE7 structural tokens
- `src/lib/components/Navbar.svelte` — mobile drawer → floating translucent card; full token adoption; tiered breakpoints
- `src/lib/components/Hero.svelte` — 50/50 split hero with typed props (prior build)
- `src/routes/+layout.svelte` — imports `tokens.css`; hex → OKLCH; logical props
- `src/app.html` — `<link>` tags for `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `apple-touch-icon-precomposed.png`; `theme-color` meta
- `static/favicon.ico` (new, 2 KB — ICO wrapper around 32×32 PNG)
- `static/favicon.svg` (copied from `src/lib/assets/`)
- `static/apple-touch-icon.png` (new, 180×180, logo mark flattened on `#14141f`)
- `static/apple-touch-icon-precomposed.png` (new, same bytes as above for legacy iOS)
- `static/revolution-trading-pros-logo.png` — rendered in navbar brand slot

**MCP sections pulled:** `$state`, `$props`, `$derived`, `@attach` attachments, snippet/`{@render}`, `each`/`if`/`class`, basic-markup, `svelte:window`, scoped-styles, custom-properties, TypeScript, kit/accessibility (prior build, re-verified via `svelte-autofixer` this pass — zero issues).

**Key decisions:**
- **Tokens scope (CLAUDE.md §71).** Introduced `tokens.css` with spacing, type scale, font stack, weights, leading, tracking, radii, shadows, z-layers, durations, easings, breakpoint reference values, and semantic status colors. Mounted via `import` in `+layout.svelte` so tokens cascade to every route. Section-scoped mood colors (navbar surface, accent green) stay **inside** the component's `<style>` per CLAUDE.md §88 (rhythm locked, mood free).
- **Mobile drawer restructure.** Dropped the full-width pane in favor of a right-aligned floating card: `position: fixed`, `inline-size: min(22rem, …)`, rounded `--radius-xl`, `backdrop-filter: blur(1.5rem) saturate(150%)`, 0.78 OKLCH alpha. Paired with a translucent scrim (`oklch(0 0 0 / 0.45)` + tiny blur) that sits at `--z-backdrop` behind the drawer at `--z-drawer`. Scrim is a real `<button>` (not a div) with `tabindex="-1"` so it's clickable-to-close but skipped by the focus trap.
- **Nav-height as a computed custom property.** The drawer anchors at `calc(var(--nav-block-size) + var(--space-2xs))`, where `--nav-block-size` is a `calc()` over the same `clamp()` values the bar uses for padding/logo. One source of truth, fluid across viewport.
- **Breakpoints aligned to CLAUDE.md tiers.** Moved desktop-nav reveal from `64rem` → `75rem` (the "large" tier = 1200 px) and the nav-item type bump from `80rem` → `100rem` (the "xlarge" tier = 1600 px). CLAUDE.md §55 forbids invented thresholds.
- **Favicon pipeline without ImageMagick.** `pnpm dlx sharp-cli` extracted the left `835×835` mark from the 3163×835 lockup, flattened transparency onto `#14141f` to match the navbar surface, and resized to `180×180` (apple-touch-icon) and `32×32` (favicon payload). Wrapped the 32×32 PNG in a hand-built ICO container via inline `node --input-type=module` — 22-byte header (ICONDIR + ICONDIRENTRY) pointing at the embedded PNG, total 2 KB.
- **Apple touch icon opaque on brand dark.** Per Apple HIG, apple-touch-icons should not rely on transparency — iOS composites them against arbitrary backgrounds. Flattened to the navbar surface color so the icon reads as the brand on every background.

**Gotchas logged:**
- `sips --cropOffset` is measured from **center**, not top-left. `--cropOffset 0 0` is a no-op (same as no flag). Had to use `pnpm dlx sharp-cli extract 0 0 835 835` for deterministic corner extraction.
- `sharp-cli` does not chain operations on a single CLI invocation the way `sharp` JS does. `flatten --background X resize 180 180` fails to parse; must be two separate invocations piped via a `/tmp` intermediate.
- ICO format accepts PNG directly inside an ICONDIRENTRY if `BitCount = 32` and the entry points past the 22-byte header. Avoids needing a BMP encoder for small favicons.
- `static/*` files are served at site root; use root-relative URLs (`/favicon.ico`). Don't `import` them from `$lib` — only `src/lib/assets/*` goes through Vite's fingerprinting pipeline.
- Svelte accessibility lint flags `<div onclick>` scrims (`a11y-no-static-element-interactions`). Use `<button>` with `aria-label` and `tabindex="-1"` — interactive semantics, focus-trap-safe.

**Extension points:**
- `tokens.css` is where any new design primitive lands (e.g. container-query breakpoints, motion preset bundles). Do not add mood colors there.
- Replace the PNG logo with an SVG lockup when available; the `<img>` swap in `Navbar.svelte` is a 6-line change, and the SVG can inherit `currentColor` via the brand `<a>`.
- A hamburger-drawer variant for content-page sections (table-of-contents, category filters) can reuse `.mobile` + `.mobile-scrim` + `focusTrap` — lift those into `src/lib/components/Drawer.svelte` when a second consumer appears.

---

## 2026-04-23 — Footer

**Files touched:**
- `src/lib/components/Footer.svelte` (new)
- `src/routes/+layout.svelte` — mount Footer once at root; add `.shell` flex container so footer sticks below `<main>` on short pages

**MCP sections pulled:** None new. Footer uses markup + scoped styles + Iconify only — no new Svelte primitives beyond what the Navbar already verified. `svelte-autofixer` run on the final component: zero issues.

**Key decisions:**
- **Mounted once at the root layout (`+layout.svelte`).** Matches the Navbar pattern: single source of truth, every route inherits. Wrapped the whole shell in a `flex-direction: column; min-block-size: 100dvh` container with `<main>` at `flex: 1` so the footer stays pinned to the bottom when page content is short (otherwise it floats in the middle on near-empty pages — classic "orphaned footer" bug).
- **Four-column link layout that scales mobile → desktop.** Base is single column (compact), `repeat(2, 1fr)` at 37.5rem, `repeat(4, 1fr)` at 75rem. Brand block sits above the columns on mobile and left of them on desktop via `grid-template-columns: 1.2fr 3fr` at 75rem. All `min-width` only, per the mobile-first directive.
- **Typed link structure.** `FooterLink`, `FooterColumn`, `SocialLink` with `readonly` fields. Icon type on `SocialLink` pulled via `typeof twitterLogo` — the shape of an `@iconify-icons/ph/*` module, no `any`.
- **Iconify X caveat.** `@iconify-icons/ph` in this project's version does not ship `x-logo`. Used `twitter-logo-bold` (the bird) as the closest semantic representation. The `aria-label` still says "Follow on X" so screen readers announce the current brand name. Upgrade to a newer Phosphor release to swap for a proper X glyph.
- **Risk disclosure block.** Trading-education sites legally need a risk disclaimer. Rendered inside a bordered `<aside>` with `aria-label="Risk disclaimer"`, styled distinct from the link columns so it reads as a legal notice, not marketing copy.
- **Alt-text discipline on the brand link.** The footer brand is `<a aria-label="Revolution Trading Pros — Home"><img alt="" />`. Empty `alt` because the anchor's `aria-label` already provides the accessible name; having both would double-announce.

**Gotchas logged:**
- `min-block-size: 100dvh` on the shell plus `flex: 1` on `<main>` is the cleanest "sticky footer" pattern — no absolute positioning, no `margin-top: auto` hacks, survives ancestor transforms.
- External social links need `target="_blank" rel="noopener noreferrer"` — `noopener` prevents the opened tab from hijacking the referrer window, `noreferrer` strips the Referer header for privacy.
- Phosphor's `x-*` icons are close-button glyphs, not the X brand mark. Choosing the right social icon takes a version check, not a guess.
- `max-inline-size: 42ch` on the mission paragraph keeps line length in the 45–75 character sweet spot for readability.

**Extension points:**
- Drop in a newsletter signup form as a fifth element in `.top` (or a dedicated strip above it) once marketing has a provider configured.
- Lift shared types (`FooterLink`, `FooterColumn`) to `src/lib/types/nav.ts` when a second component needs them.
- Swap `twitter-logo-bold` for a custom inline X-mark SVG when brand consistency with current Twitter/X identity becomes important.
- `columns` could be exported and shared with the Navbar for single-source-of-truth nav data; for now footer links include extras (Careers, Contact, Blog) that don't belong up top.

---
