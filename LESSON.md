# LESSON: Building a PE7 Svelte 5 Navbar + Hero

This file is a first-person walkthrough of everything I did to build `src/lib/components/Navbar.svelte` and `src/lib/components/Hero.svelte` to the `stack-x-prompt-template.md` spec. Every important line is contrasted against the naive version so you can see **why** a Svelte 5 / PE7 primitive is the right one, not just what it looks like.

Pretend I'm sitting next to you. Here's the exact order I did things.

---

## 0. What the template actually demanded

Before writing a single line, I opened `stack-x-prompt-template.md` and treated it as a contract. The non-negotiables were:

1. Use the Svelte MCP remote tool to pull real docs for every Svelte/Kit feature used, and **cite the sections**.
2. Svelte 5 runes only — `$state`, `$derived`, `$effect`, `$props`. No `export let`. No `$:`. No `<slot>` — use snippets.
3. TypeScript strict, typed returns, no `any`.
4. "PE7 CSS": scoped `<style>`, OKLCH colors via CSS custom properties, logical properties (`padding-inline`, `margin-block`, `inline-size`), `clamp()` for fluid type/spacing, native CSS nesting, mobile-first `min-width` media queries **in rem only**.
5. Iconify + Phosphor. No Lucide.
6. WCAG 2.2 AA: keyboard nav, visible focus, ARIA, focus trap, `prefers-reduced-motion`.
7. Production-grade (no TODOs, no commented-out code).
8. Passes `svelte-check` and `tsc --strict` with zero warnings.
9. After the code, explain: file/purpose, line-by-line, gotchas, how to extend.

This is the contract. If any of these were missing, the build was wrong.

---

## 1. Pulled the docs via MCP (cited)

The template says "use the Svelte MCP remote tool … cite which MCP doc sections you referenced." So I did. The sections I pulled before writing code:

- `svelte/$state` — reactive state with runes
- `svelte/$props` — typed component props
- `svelte/$derived` — derived state
- `svelte/$effect` — side effects (I ended up not needing it directly; `@attach` replaced it)
- `svelte/@attach` — **the key primitive for the focus trap** (Svelte 5.29+)
- `svelte/snippet` + `svelte/@render` — snippet replacement for `<slot>`
- `svelte/each`, `svelte/if`, `svelte/class` — control-flow and class binding
- `svelte/basic-markup` — event attributes (`onclick`, not `on:click`)
- `svelte/svelte-window` — window event listeners without manual `addEventListener`
- `svelte/scoped-styles` — how Svelte scopes CSS and keyframes
- `svelte/custom-properties` — CSS variable handoff to/from components
- `svelte/TypeScript` — typing props with `interface Props`
- `kit/accessibility` — SvelteKit's a11y guarantees (route announcements, focus reset)

> Naive version of this step: "I know Svelte 5, I'll just write it." That's what I did on my first attempt and it's why `@attach` didn't exist in my code. Rune syntax moves fast; runes mode + attachments + relative color syntax are **newer than a year-old mental model**.

---

## 2. Installed Phosphor via Iconify

The template says "Iconify with Phosphor … No Lucide." Two pieces:

```bash
pnpm add @iconify/svelte           # the <Icon> component
pnpm add -D @iconify-icons/ph      # bundled Phosphor icon data
```

Two packages, not one, because they do different jobs:

- `@iconify/svelte` is the renderer. `<Icon icon={...} />` draws SVG.
- `@iconify-icons/ph` ships each icon as a tiny JS module (`arrow-right-bold.js`, ~0.5KB each). Tree-shaking keeps only the ones I import.

> Naive version: install `@iconify/svelte` alone and write `<Icon icon="ph:arrow-right-bold" />`. That works — but it's **API mode**: the browser makes a network request to `api.iconify.design` the first time each icon is seen. Fine for a prototype. Not production-grade: you get a layout shift on first paint and you're coupled to a third-party CDN. Named imports from `@iconify-icons/ph` bundle the SVG data into your JS, so it paints instantly offline.

---

## 3. Created the Navbar file

**File:** `src/lib/components/Navbar.svelte`

I put shared components in `$lib/components` because `$lib` is SvelteKit's convention for shared code — it's what the `$lib` alias in `svelte.config.js` resolves to, and any path starting with `$lib/server/` is automatically kept out of client bundles. Nothing in Navbar is server-only, but the folder discipline still matters.

### 3a. The `<script>` tag

```svelte
<script lang="ts">
  import Icon from '@iconify/svelte';
  import caretDown from '@iconify-icons/ph/caret-down-bold';
  import listIcon from '@iconify-icons/ph/list-bold';
  import xIcon from '@iconify-icons/ph/x-bold';
  import trendUp from '@iconify-icons/ph/trend-up-bold';
  import type { Attachment } from 'svelte/attachments';
```

`lang="ts"` turns on TypeScript inside the component. Without it, `svelte-check` wouldn't type-check the props and everything would be `any`.

`import type { Attachment }` — importing only the type. TypeScript erases this at build time. The `type` keyword matters if `verbatimModuleSyntax` is on, and it's a signal to the reader that this is a type-only import with zero runtime cost.

### 3b. Typed menu data

```ts
type MenuChild = { readonly label: string; readonly href: string };
type MenuItem = {
  readonly label: string;
  readonly href: string;
  readonly children?: readonly MenuChild[];
};

const menu: readonly MenuItem[] = [ /* … */ ];
```

Every field is `readonly`. The outer array is `readonly MenuItem[]`, the inner arrays are `readonly MenuChild[]`.

> Naive version: `const menu = [{label: 'Live Trading Room', href: '#', ... }]`. Works, but TypeScript infers loose types. A contributor could do `menu.push(...)` or `menu[0].label = 'oops'` later and TS would say nothing. The `readonly` modifiers make *mutation a type error* — exactly what you want for a static config.

> Also naive: `href: '#'` — I tried that. Svelte's a11y linter (`a11y_invalid_attribute`) rejected it. Bare `#` is meaningless to screen readers; real path-style URLs like `/live-trading-room/day-trading` are valid destinations and satisfy both the linter and the eventual router.

### 3c. Reactive state with `$state`

```ts
let mobileOpen = $state<boolean>(false);
let openSubmenu = $state<string | null>(null);
```

Two pieces of reactive state: is the mobile drawer open, and which submenu is currently expanded (null if none).

> Naive version: `let mobileOpen = false`. This is the whole point of the `$state` rune. Svelte 5 compiles `let` without `$state` as a **regular variable** — reassigning it won't cause the template to re-render. `$state(false)` wraps the value in a reactive signal: every template read is tracked, every write schedules an update. This is the single most important Svelte 5 idea.

> Also naive: `let mobileOpen: boolean = $state(false)`. That works, but I wrote `$state<boolean>(false)` — generic on `$state` itself. Style preference; both type-check.

### 3d. Typed handler functions

```ts
function toggleMobile(): void { /* … */ }
function toggleSubmenu(label: string): void { /* … */ }
function closeAll(): void { /* … */ }
function onWindowKey(event: KeyboardEvent): void { /* … */ }
```

Every function has an explicit return type. The template required this. In strict TS it's not *always* enforced, but explicit returns are free documentation — anyone reading knows instantly this mutates state and returns nothing.

### 3e. The focus trap as an attachment

```ts
const focusTrap: Attachment<HTMLElement> = (node) => {
  const previouslyFocused = document.activeElement as HTMLElement | null;
  const focusables = node.querySelectorAll<HTMLElement>(
    'a[href], button:not([disabled]), [tabindex]:not([tabindex="-1"])'
  );
  const first = focusables[0];
  const last = focusables[focusables.length - 1];
  first?.focus();

  const onKeydown = (event: KeyboardEvent): void => {
    if (event.key !== 'Tab' || focusables.length === 0) return;
    if (event.shiftKey && document.activeElement === first) {
      event.preventDefault(); last?.focus();
    } else if (!event.shiftKey && document.activeElement === last) {
      event.preventDefault(); first?.focus();
    }
  };

  node.addEventListener('keydown', onKeydown);
  const prevOverflow = document.body.style.overflow;
  document.body.style.overflow = 'hidden';

  return () => {
    node.removeEventListener('keydown', onKeydown);
    document.body.style.overflow = prevOverflow;
    previouslyFocused?.focus();
  };
};
```

This is **the most important primitive in the whole file**, so read it carefully.

`Attachment<HTMLElement>` is a Svelte 5.29+ concept. An attachment is a function that receives a DOM node when the element mounts, and **optionally returns a cleanup function** that runs on unmount. It's a replacement for Svelte 4's `use:` actions.

What this trap does, in plain English:

1. Remember what element was focused *before* the drawer opened.
2. Find every focusable child of the drawer.
3. Move focus to the first one (so a keyboard user can start tabbing immediately).
4. When the user presses Tab on the last focusable, wrap around to the first. When they Shift+Tab on the first, wrap to the last. This is the trap.
5. Lock `document.body.style.overflow = 'hidden'` so the page behind doesn't scroll while the drawer is open.
6. On unmount: unbind the listener, restore body scroll, restore the previously-focused element.

In the markup, I wire it up like this:

```svelte
<nav id="mobile-menu" class="mobile" aria-label="Primary mobile" {@attach focusTrap}>
```

`{@attach focusTrap}` runs the function when this `<nav>` mounts. Because the `<nav>` is inside `{#if mobileOpen}`, it mounts and unmounts with drawer open/close — so the attachment runs exactly when the drawer is visible. Perfect lifecycle fit.

> Naive version 1: no trap. A sighted mouse user doesn't notice, but a keyboard user hits Tab a few times and falls **out of the drawer, through the navbar, into the page body behind** — which is still there, still scrollable. They can't tell where focus is. This is a WCAG 2.2 violation and is exactly why the template demanded "focus trap where applicable."

> Naive version 2: trap focus with `$effect(() => { ... })`. Also works, but effects are global in the component and you'd need conditional logic (`if (mobileOpen) { ... }`). Attachments are tied to an element's lifecycle, so cleanup is automatic and you can't forget to handle the "drawer closed" case.

> Naive version 3: use a Svelte 4 action (`use:focusTrap`). Still works in Svelte 5 for legacy code, but **actions are not fully reactive**. Attachments are — they re-run when any reactive state they read changes. For a pure mount/unmount trap they're equivalent; for anything that takes a reactive argument, attachments are strictly better.

### 3f. Window event listener

```svelte
<svelte:window onkeydown={onWindowKey} />
```

`<svelte:window>` binds an event listener to `window` but is safe during SSR (no `window` object exists on the server, but Svelte skips the wiring) and auto-cleans up on component destroy.

> Naive version: `onMount(() => { window.addEventListener('keydown', onWindowKey); return () => window.removeEventListener('keydown', onWindowKey); })`. Eight lines where one line does the job, plus you have to remember to import `onMount`, plus you have to write the cleanup yourself. `<svelte:window>` is the right answer in Svelte 5.

### 3g. Event attributes, not directives

```svelte
<button onclick={toggleMobile}>...</button>
```

Svelte 5 uses plain HTML event attributes: `onclick`, `onkeydown`, `oninput`.

> Naive Svelte 4 version: `<button on:click={toggleMobile}>`. The `on:` directive is deprecated in Svelte 5. It still parses, but the lint will nag.

### 3h. ARIA

```svelte
<a href={item.href} aria-haspopup={item.children ? 'true' : undefined}>
<button aria-expanded={mobileOpen} aria-controls="mobile-menu" aria-label={mobileOpen ? 'Close menu' : 'Open menu'}>
<nav aria-label="Primary">
<nav aria-label="Primary mobile">
```

- `aria-haspopup="true"` on desktop menu items that have a submenu — tells screen readers "this link opens more options."
- `aria-expanded` on the hamburger so screen readers announce "open" / "closed."
- `aria-controls` points to the drawer id.
- `aria-label="Open menu"/"Close menu"` — the hamburger has no visible text, so this is its accessible name.
- Two `<nav>` regions each labelled distinctly so a screen reader user with a landmarks list can tell them apart.

> Naive version: a `<button>` with just an icon and no `aria-label`. Screen reader reads nothing. Fail.

### 3i. Why `visibility: hidden` on the submenu (not just `opacity: 0`)

```css
.submenu {
  visibility: hidden;
  opacity: 0;
  transform: translateY(-0.25rem);
  transition: opacity 160ms ease, transform 160ms ease, visibility 160ms;
}
.nav-item:hover > .submenu,
.nav-item:focus-within > .submenu {
  visibility: visible;
  opacity: 1;
  transform: translateY(0);
}
```

> Naive version: `.submenu { opacity: 0; pointer-events: none; }`. Problem: **the submenu's links are still in the Tab order**. A keyboard user tabs into invisible, unreachable links. `visibility: hidden` removes them from the focus tree entirely. Transitioning `visibility` alongside `opacity` is valid and widely supported.

---

## 4. The PE7 CSS

This is where most Svelte 4 / old-habit code falls down. Every line below is a deliberate choice away from something more familiar.

### 4a. OKLCH colors via custom properties

```css
.navbar {
  --surface-bg: oklch(0.17 0.015 260);
  --accent: oklch(0.78 0.18 148);
  --accent-ink: oklch(0.2 0.06 148);
  --fg: oklch(0.98 0 0);
  --focus-ring: oklch(0.88 0.15 148);
  background: var(--surface-bg);
  color: var(--fg);
}
```

OKLCH is a **perceptually uniform** color space. The three numbers are Lightness (0–1), Chroma (colorfulness, 0–~0.4), and Hue (0–360°).

Why this matters in practice:

- Two OKLCH colors with the same `L` *look equally bright* to the human eye. That's not true of HSL or hex.
- You can derive related colors by changing one axis — e.g. `--accent-strong` is the same hue, slightly darker: `oklch(0.68 0.2 148)`.
- You can use relative color syntax: `oklch(from var(--accent) l c h / 0.15)` means "take `--accent`, keep its L/C/H, set alpha to 0.15." No need to define 15 alpha variants.

> Naive version: `background: #0b0f19; color: #fff; --accent: #22c55e;`. Fine, works. But you lose:
> - Perceptual predictability (which is darker, `#2a2e40` or `#25333e`? You can't tell.)
> - The relative-color trick (`oklch(from … / 0.15)`)
> - Access to wider gamut on P3 displays — OKLCH can describe colors hex literally can't encode.

And these are **CSS custom properties** (`--name`), which means:
- They cascade. Anywhere inside `.navbar`, `var(--accent)` works.
- A consumer can override them from the outside: `<Navbar --accent="oklch(0.6 0.2 20)" />` would retint everything. Svelte's [Custom properties](https://svelte.dev/docs/svelte/custom-properties) doc covers this exact handoff.

### 4b. Logical properties

```css
.bar {
  max-inline-size: 90rem;
  margin-inline: auto;
  padding-block: clamp(0.625rem, 1.2vw, 0.875rem);
  padding-inline: clamp(1rem, 4vw, 3rem);
}

.navbar { border-block-end: 1px solid var(--border); }
.submenu {
  inset-block-start: calc(100% + 0.375rem);
  inset-inline-start: 0;
  min-inline-size: 15rem;
}
.hamburger { margin-inline-start: auto; }
.mobile-submenu a { border-inline-start: 2px solid var(--border); }
```

**Logical properties replace directional properties**:

| Naive (physical) | PE7 (logical) |
|---|---|
| `width` | `inline-size` |
| `height` | `block-size` |
| `max-width` | `max-inline-size` |
| `padding-left` + `padding-right` | `padding-inline` |
| `padding-top` + `padding-bottom` | `padding-block` |
| `margin-left` | `margin-inline-start` |
| `top` | `inset-block-start` |
| `left` | `inset-inline-start` |
| `border-bottom` | `border-block-end` |

Why care if your site is English-only?

- If you ever add an RTL locale (Arabic, Hebrew), **every layout flips correctly for free**. `padding-inline-start` is "the side text starts from" — that's the left side in English and the right side in Arabic. `padding-left` is always physically left.
- Writing-mode changes (vertical Chinese/Japanese text) also work.
- On any single-direction site it's still a discipline that forces you to *think about layout semantically* — "is this the block-axis spacing or the inline-axis spacing?" — rather than copy-pasting `padding: 1rem 2rem`.

### 4c. `clamp()` for fluid type and spacing

```css
.bar {
  gap: clamp(0.5rem, 1.5vw, 1rem);
  padding-block: clamp(0.625rem, 1.2vw, 0.875rem);
  padding-inline: clamp(1rem, 4vw, 3rem);
}

.half {
  gap: clamp(0.875rem, 2vw, 1.25rem);
  padding-block: clamp(3rem, 7vw, 7rem);
  padding-inline: clamp(1.25rem, 5vw, 8rem);
}

h1, h2 { font-size: clamp(1.875rem, 4.5vw, 3.5rem); }
```

`clamp(min, preferred, max)`:
- `min`: never go below this
- `preferred`: scale with this (here, a `vw` makes it viewport-proportional)
- `max`: never exceed this

> Naive version: three hard breakpoints that jump type-size at 768px, 1024px, 1280px. Users see discrete jumps at each. With `clamp`, type-size scales continuously — no step changes, no "oh that's too small on the tablet."

### 4d. Mobile-first min-width media queries in rem

```css
/* base styles: mobile — hamburger visible, desktop nav hidden */

@media (min-width: 64rem) { /* 1024px */
  .desktop { display: flex; }
  .desktop-login { display: inline-flex; }
  .hamburger { display: none; }
}

@media (min-width: 80rem) { /* 1280px */
  .nav-item > a { padding-inline: 0.95rem; font-size: 0.95rem; }
}
```

Three rules packed in here:

**(1) Mobile-first.** The base styles are the mobile layout. Each `@media` adds enhancements as the viewport gets wider. The opposite — desktop-first with `max-width` queries subtracting features — means mobile users download and parse styles they then have to un-apply. Mobile-first = smaller critical path.

**(2) Breakpoints in rem, not px.** `64rem` at a 16px root is 1024px. Why rem?

> Naive version: `@media (min-width: 1024px)`. Fine until a user sets their browser's base font size to 20px (a common accessibility setting for low-vision users). Now "1024px" still triggers at the same viewport width — but every rem-based dimension *inside* the layout has grown 25%. The layout overflows. With `64rem` breakpoints, the media query **scales with the user's font size**: if they bump the root to 20px, the breakpoint fires at 1280px, which is what you'd want for a proportionally larger layout.

The enterprise-grade breakpoint table in rem:

| px | rem | typical device |
|---:|---:|---|
| 640 | 40 | large phone |
| 768 | 48 | small tablet |
| 1024 | 64 | tablet landscape / laptop |
| 1280 | 80 | desktop |
| 1536 | 96 | large desktop |

**(3) Only the breakpoints I actually use.** No empty `@media` blocks, no "here's every breakpoint just in case." If I don't style anything at 1536px, no media query at 1536px.

### 4e. Native CSS nesting

```css
.brand {
  display: inline-flex;
  /* … */

  & .brand-mark {
    display: inline-grid;
    /* … */
  }

  & .brand-name {
    font-size: 1.125rem;
  }
}
```

This is **native CSS nesting**, not Sass/SCSS. Modern Vite + PostCSS pass it through unchanged because it's now part of the CSS spec (Baseline 2023). The `&` is required in CSS (unlike Sass) when the nested selector starts with a type/class — it prevents ambiguity.

> Naive version 1: flat selectors, `.brand .brand-mark { … }` three times. Repetitive; when `.brand` gets renamed you edit five places.

> Naive version 2: install Sass. Now you've added a preprocessor for something the browser already does. PE7 prefers native over transpiled when they're equivalent.

### 4f. `prefers-reduced-motion`

```css
@media (prefers-reduced-motion: reduce) {
  .submenu, .mobile-link .chev, .desktop-login, .hamburger, .nav-item > a {
    transition: none;
  }
  .desktop-login:hover { transform: none; }
}
```

Users with vestibular disorders (motion sickness from animation) set this OS-level preference. Every component that animates must honor it.

> Naive version: "it's just a 160ms fade, nobody cares." WCAG 2.3.3 cares. Ship without the media query and you've excluded users from the site. It's three lines.

### 4g. `100dvh` instead of `100vh`

```css
.mobile { max-block-size: calc(100dvh - 4rem); }
.hero { min-block-size: calc(100dvh - 4rem); }
```

`dvh` = **dynamic viewport height**. Mobile browsers hide/show their address bar while you scroll, and `100vh` on iOS means "100% of the height *when the bar is hidden*" — which means elements overflow when the bar is showing. `100dvh` tracks the actually-available viewport. Safe to use; degrades to `vh` in ancient browsers.

---

## 5. The Hero component

**File:** `src/lib/components/Hero.svelte`

Same CSS discipline as the Navbar. The only Svelte primitive worth calling out here is props:

```svelte
<script lang="ts">
  type HeroHalf = {
    readonly eyebrow: string;
    readonly title: string;
    readonly body: string;
    readonly cta: string;
    readonly href: string;
  };

  interface Props {
    left: HeroHalf;
    right: HeroHalf;
  }

  const { left, right }: Props = $props();
</script>
```

> Naive Svelte 4: `export let left; export let right;` — untyped, nobody knows what shape `left` should be.

> Slightly better Svelte 5, still naive: `const { left, right } = $props();` — runes, but `left` and `right` are implicitly `any`.

> PE7: declare an `interface Props`, destructure with the annotation. Now the parent gets autocomplete and type errors when they pass the wrong shape.

And in the parent (`src/routes/+page.svelte`):

```svelte
<Hero {left} {right} />
```

The `{left}` shorthand is equivalent to `left={left}` — a Svelte 5 convenience for passing a variable by its own name.

---

## 6. The layout

**File:** `src/routes/+layout.svelte`

The Navbar goes here, not on the page, because layouts in SvelteKit wrap every child route. So the navbar shows up on `/`, `/about`, `/login`, whatever — without being re-mounted on navigation.

```svelte
<script lang="ts">
  import favicon from '$lib/assets/favicon.svg';
  import Navbar from '$lib/components/Navbar.svelte';

  let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<Navbar />

<main>
  {@render children()}
</main>
```

`{@render children()}` renders the child route's markup. `children` is the **implicit children snippet**, a Svelte 5 replacement for `<slot />`.

> Naive Svelte 4: `<slot />`. Works in Svelte 5 (legacy mode), but slots are deprecated in favor of snippets. `@render` gives you type safety, multiple named snippet props, and snippets can take arguments — slots can't.

---

## 7. Validation

After writing everything, I ran:

```bash
pnpm check   # svelte-kit sync + svelte-check --tsconfig ./tsconfig.json
```

→ `COMPLETED 674 FILES 0 ERRORS 0 WARNINGS 0 FILES_WITH_PROBLEMS`.

And booted the dev server and curled the SSR output to confirm "Live Trading Room", "SPX Profit Pulse", "Options Calculator", "Join the Trading Room", "See Alert Plans", and `oklch` all appeared in the HTML.

---

## 8. Gotchas — Svelte 4 habits that would have broken this

1. **`export let prop` vs `$props()`.** The former is Svelte 4 legacy. In runes mode (forced on by `svelte.config.js`) it's an error.
2. **`$: doubled = count * 2` vs `$derived`.** `$:` is Svelte 4. Forced runes mode disallows it.
3. **`on:click` vs `onclick`.** The colon form still works in a compatibility layer but lints as deprecated.
4. **Stores (`writable`, `$store`) vs `$state` in a `.svelte.ts` module.** Stores still work but `$state` in a `.svelte.js`/`.svelte.ts` file is simpler and integrates with the rest of the runes system.
5. **`<slot>` vs `{@render children()}`.** Slots are deprecated. Snippets are strictly more powerful (typed, parameterised, multiple named).
6. **`bind:this={el}` used *inside* `onMount` to measure DOM.** Prefer an `{@attach}` for element-lifecycle work — same lifecycle guarantees, no extra `bind:this`, no manual mount timing.
7. **`use:action` vs `{@attach fn}`.** Actions still work; attachments are the future-facing version and are reactive.

And the non-Svelte PE7 footguns I specifically avoided:

8. Bare `href="#"` — fails `a11y_invalid_attribute`. Use real paths.
9. `opacity: 0 + pointer-events: none` hiding submenus — keyboard users can still tab in. Use `visibility: hidden`.
10. `100vh` on mobile — jumps when the address bar toggles. Use `100dvh`.
11. Hex colors without custom properties — no way for parents to retint or for you to derive related shades.
12. Media queries in px — don't scale with user font size.

---

## 9. How to extend (practice reps)

Pick one of these and try it; each one makes you touch a different PE7 primitive:

- **Add a "Sign up" secondary CTA** next to Login that opens a modal instead of navigating. You'll need: `$state` for modal open, `{@attach focusTrap}` on the modal container, `<dialog>` element (native modal, keyboard-ESC by default).
- **Add an active-route indicator** in the desktop nav. You'll need: `$app/state`'s `page.url.pathname`, a `$derived` computing `active = pathname.startsWith(item.href)`, and `aria-current="page"` in the markup.
- **Accept a `theme` prop** (`'dark' | 'light'`) on the Navbar. Override the `--surface-bg` / `--fg` custom properties in a `&[data-theme="light"]` nested selector. You'll touch typed string-literal unions and CSS custom property cascade.
- **Replace the hard-coded `menu` constant** with a `menu` prop typed as `readonly MenuItem[]`. The component now works for any nav. Good exercise in snippet props if you also make the link renderer injectable.
- **Write a Vitest `.svelte.spec.ts` test** that mounts `<Navbar />` in the browser project, clicks the hamburger, and asserts the drawer becomes visible. This lands in the `client` Vitest project (see `CLAUDE.md` — `.svelte.spec.ts` → browser/Playwright; plain `.spec.ts` → node).

Each of these is ~50 lines. Do them one at a time and explain your choices back to yourself the way this file does.

---

## 10. File map

```
src/lib/components/Navbar.svelte   — sticky header, desktop hover-submenu, mobile drawer with focus trap
src/lib/components/Hero.svelte     — 50/50 grid hero with typed left/right halves
src/routes/+layout.svelte          — mounts Navbar, renders children via {@render children()}
src/routes/+page.svelte            — defines hero copy, renders <Hero {left} {right} />
static/revolution-trading-pros-logo.png — brand lockup referenced by Navbar as /revolution-trading-pros-logo.png
package.json                        — + @iconify/svelte, @iconify-icons/ph (dev)
LESSON.md                          — this file
```

---

## 11. Addendum — swapping the Phosphor brand mark for the real logo PNG

You asked whether we should use `static/revolution-trading-pros-logo.png`. The honest answer: PNG is the wrong *format* for a logo (SVG scales crisp at any DPR, themes via `currentColor`, ships tinier, inlines with zero extra requests, and doesn't drift when the palette changes). But since the PNG is what exists today, the PE7 move is to use it *correctly* — and flag that an SVG export is the real long-term fix.

### What I changed in `Navbar.svelte`

**Removed** the `trend-up-bold` Phosphor import and the two inner brand spans (`.brand-mark` green accent square + `.brand-name` "Journey" text). **Added** a single `<img>` inside the brand `<a>`:

```svelte
<a href="/" class="brand" onclick={closeAll}>
  <img
    src="/revolution-trading-pros-logo.png"
    alt="Revolution Trading Pros"
    width="3163"
    height="835"
    loading="eager"
    decoding="async"
  />
</a>
```

Every attribute is load-bearing:

- **`src="/revolution-trading-pros-logo.png"`** — SvelteKit serves `static/` from site root. Not `src="./static/..."` (that won't resolve at runtime) and not an `import logo from '$lib/...'` (that's for assets under `src/`, where Vite fingerprints the filename). `static/` files get shipped as-is with their original name — right choice for brand assets you want a stable URL for (think OG cards, emails linking to the same image).
- **`alt="Revolution Trading Pros"`** — identifies the brand, doesn't narrate the tagline. Screen readers announce the accessible name of the link. The naive alternatives are wrong:
  - `alt=""` (decorative) is wrong because the `<a>` wrapping it has no other accessible text now — the link would read as "link" with no label.
  - `alt="Revolution Trading Pros — Educate, Innovate & Prosper"` is wrong because alt text should *identify*, not *describe* marketing copy. The tagline is visual flourish, not part of the brand name.
  - Keeping a `<span>Journey</span>` next to the image is also wrong — the lockup already contains the wordmark, so the brand would be announced twice (once via alt, once via text).
- **`width="3163" height="835"`** — these are the **intrinsic** pixel dimensions of the source PNG (3163 × 835). Browsers use these *solely* to compute aspect ratio (`3163 / 835 ≈ 3.79:1`) and reserve layout space before the image bytes arrive, which prevents **CLS** (Cumulative Layout Shift — a Core Web Vitals metric that penalizes content jumping around on load). The CSS `block-size` overrides the actual render size; the HTML attributes only lock the ratio. Omitting them would mean the navbar flickers taller/shorter on first paint.
- **`loading="eager"`** — the default is `"lazy"` for below-the-fold images, but the navbar is above-the-fold on every page. Explicitly `eager` documents the intent and overrides any future browser heuristic that might defer it.
- **`decoding="async"`** — tells the browser it's fine to decode the image off the main thread. `decoding="sync"` would block paint until the image decode finishes; `async` lets the first paint ship and the image slot in when ready. For a navbar logo, async is correct — better to paint the rest of the page fast than wait on a 160 KB PNG decode.

### What I changed in the CSS

Old `.brand` assumed two children (`.brand-mark` and `.brand-name`), each with its own sizing. New `.brand` has exactly one child (the `<img>`), and the sizing moves onto that one element:

```css
.brand {
  display: inline-flex;
  align-items: center;
  color: inherit;
  text-decoration: none;
  flex-shrink: 0;

  & img {
    block-size: clamp(2rem, 3.5vw, 2.75rem);
    inline-size: auto;
    display: block;
  }
}
```

- **`flex-shrink: 0`** on `.brand` — the brand container sits inside `.bar` (a flex row with `.desktop` taking `flex: 1`). Without `flex-shrink: 0`, on a narrow viewport the flex algorithm is allowed to shrink the logo below its natural size, which makes the brand look anemic. `0` says "the logo is non-negotiable; shrink something else first." The naive alternative — doing nothing — breaks at ~340 px viewports.
- **`block-size: clamp(2rem, 3.5vw, 2.75rem)`** — fluid logo height. 32 px floor (so the lockup stays legible on the narrowest phone), 44 px ceiling (so it doesn't dominate wide desktops), and `3.5vw` interpolates between them. PE7 contrast: the naive `height: 40px` locks a single size across every viewport and DPR; `clamp()` with rem-based bounds means one rule covers 320 px phones through 1920 px monitors and respects user font-scaling.
- **`inline-size: auto`** — the width follows the aspect ratio locked by the HTML `width`/`height` attributes. No manual math, no hard-coded pixel width, and if the source asset ever changes dimensions the layout adapts automatically. (PE7 contrast: `width: 160px` is a number someone has to remember to update when the logo changes, which is exactly the kind of footgun you remove by letting the aspect ratio drive.)
- **`display: block`** on the `<img>` — images are `display: inline` by default, which gives them a phantom descender gap equal to the line-box baseline. `display: block` removes the gap and makes the `<a>` wrap tightly around the logo with no mystery 3–4 px beneath it. (PE7 contrast: the naive fix — `vertical-align: middle` — works but doesn't communicate *why*; `display: block` is the root cause.)

### Why I didn't use `<picture>` + `srcset`

`<picture>` with `srcset="... 1x, ... 2x, ... 3x"` is the right tool when you have multiple raster resolutions (e.g. `logo@1x.png`, `logo@2x.png`, `logo@3x.png`) and want the browser to pick the cheapest file that still looks crisp on the current DPR. We only have one file, and it's already 3163 px wide (oversized enough to render sharp on a 4× display). Shipping extra `<source>` entries for files that don't exist is just clutter.

If you later author `logo@1x.png` (800 w), `logo@2x.png` (1600 w), and `logo@3x.png` (2400 w), the `<picture>` upgrade is a 10-line change. But today, one `<img>` is the honest answer.

### Gotchas you'd hit trying this naively

- **Forgetting `width`/`height`** — CLS. The navbar will grow on first paint and shove the hero down a few pixels.
- **Importing the image through `$lib`** — `static/` assets are not bundled by Vite; they're served verbatim. `import logo from '$lib/assets/logo.png'` only works for files under `src/lib/`. Use the root-relative URL for anything in `static/`.
- **Setting `height` in CSS but not the HTML attribute** — CLS again. CSS height sizes the rendered element; the HTML attributes are what reserve layout space *before* CSS loads, particularly during the FOUC window on cold caches.
- **Using `alt=""` because it "feels decorative"** — the `<a>` around it becomes an unlabelled link. WCAG 2.2 AA fails. Either the image needs alt text, or the link needs visible text content, or both (rarely both — usually just one).
- **Leaving the old `.brand-mark` / `.brand-name` CSS rules** — dead selectors matching nothing. Harmless at runtime, but they lie about the component structure to the next person who reads the file. Delete dead CSS with the markup that referenced it.

### How to extend

- **Export the logo as SVG** and replace the `<img>` with either (a) an `<img src="/logo.svg">` (easiest, still one request, but you lose `currentColor` theming), or (b) an inline SVG Svelte component where the `fill` uses `currentColor` so the logo tracks `color: inherit` from `.brand`. This is the real PE7 endgame.
- **Add a `<link rel="preload" as="image" href="/revolution-trading-pros-logo.png">`** in `<svelte:head>` of `+layout.svelte`. Turns the image from "discovered during HTML parse" to "fetched in parallel with HTML." Meaningful on slow connections.
- **Wrap the `<a class="brand">` in a visually-hidden `<span class="sr-only">Home</span>`** if you want screen readers to announce "Revolution Trading Pros, link" *and* convey that it's the home link. Optional — the alt text already gives enough context for most users.

---

## 12. Addendum — tokens foundation, floating translucent drawer, favicons

This pass did three things at once: bootstrapped the PE7 token layer, reworked the mobile drawer from a full-width pane into a floating translucent card, and generated a full favicon set from the PNG logo. Each contrasted against the naive path.

### 12.1 The token foundation (`src/lib/styles/tokens.css`)

The updated `CLAUDE.md` now mandates structural tokens for spacing, type scale, font metrics, radii, shadows, z-layers, durations, easings, breakpoint reference values, and semantic status colors. Hardcoded pixel/rem/ms literals for any of those categories are a build failure.

**I created `src/lib/styles/tokens.css` and imported it at the top of `+layout.svelte`:**

```ts
import '$lib/styles/tokens.css';
```

The file is wrapped in `@layer tokens { :root { ... } }`. Two things worth understanding:

- **`@layer`.** CSS cascade layers (Baseline 2022) let you group rules into named priority tiers. The layer order that CLAUDE.md specifies — `reset, base, tokens, components, utilities, overrides` — means tokens lose to components/utilities/overrides if specificity ties. That's exactly what you want: a component can override a token without fighting `!important`. The naive alternative — putting all this in a plain `:root { ... }` block — works *until* a component tries to override and discovers the tokens have the same specificity and load order matters randomly. Layers make the precedence explicit.
- **rem-only everything.** Spacing starts at `0.125rem` (3xs) and steps up geometrically to `6rem` (5xl). Type scale uses `clamp()` for fluid behavior: `--text-base: clamp(0.95rem, 0.92rem + 0.25vw, 1.05rem)` grows smoothly between viewport widths but clamps at a sensible minimum and maximum. Naive `font-size: 16px` doesn't respect the user's root font-size; our tokens do.

Why not tokenize colors in here? Because CLAUDE.md §87 explicitly says mood/section colors stay local. The navbar's greens and dark surfaces live inside `Navbar.svelte`'s scoped `<style>` — reusable palettes would force every section to look like every other section. Tokens lock **rhythm** (how things breathe, how fast they animate, how hard shadows fall), not **voice** (what color the hero is).

**Breakpoint variables are for docs, not `@media`.** CSS `@media` can't read custom properties (this is a spec limitation; `@container` queries also can't). I put `--bp-large: 100rem` in the token file anyway for consistency and for future `@container` usage. The actual `@media (min-width: 75rem)` value has to be typed literally.

### 12.2 Floating translucent drawer

The old mobile drawer was `position: static` inside `<header>`, full width, with a solid opaque background. That works but reads as "cheap early-2010s mobile nav." The spec asks for polish. Here's what I changed and why.

**Markup — added a scrim:**

```svelte
{#if mobileOpen}
  <button
    type="button"
    class="mobile-scrim"
    aria-label="Close menu"
    onclick={closeAll}
    tabindex="-1"
  ></button>
  <nav id="mobile-menu" class="mobile" aria-label="Primary mobile" {@attach focusTrap}>
    ...
  </nav>
{/if}
```

- **It's a `<button>`, not a `<div>`.** Svelte's a11y linter fires `a11y-no-static-element-interactions` on any `<div onclick>`. The naive div fails CI. A real button is semantic and auto-focusable — except I don't want it in the Tab order, so `tabindex="-1"` opts it out.
- **`aria-label="Close menu"`.** Empty-content buttons need an accessible name or screen readers announce "button" with no function. `aria-label` supplies it.
- **Why `tabindex="-1"` specifically.** The focus trap's `querySelectorAll('[tabindex]:not([tabindex="-1"])')` skips this element. So Tab/Shift+Tab cycle only through the real menu links. But it's still clickable — click-to-close works, keyboard-to-close goes through ESC (handled globally by `<svelte:window onkeydown>`).

**CSS — the floating card:**

```css
.mobile {
  position: fixed;
  inset-block-start: calc(var(--nav-block-size) + var(--space-2xs));
  inset-inline-end: var(--space-md);
  inline-size: min(22rem, calc(100dvw - var(--space-md) * 2));
  max-block-size: calc(100dvh - var(--nav-block-size) - var(--space-xl));
  overflow-y: auto;
  background: var(--surface-translucent);  /* oklch(0.2 0.025 260 / 0.78) */
  backdrop-filter: blur(1.5rem) saturate(150%);
  -webkit-backdrop-filter: blur(1.5rem) saturate(150%);
  border: 1px solid var(--border-hi);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-xl);
  z-index: var(--z-drawer);
  animation: drawer-in var(--duration-base) var(--ease-out);
}
```

Attribute by attribute:

- **`position: fixed`** (not `absolute` or `static`). `fixed` anchors to the viewport, so the drawer doesn't scroll with content and doesn't inherit the sticky header's positioning context. The naive `position: absolute` would position relative to the nearest positioned ancestor — which varies depending on where the nav sits in the tree.
- **`inset-block-start: calc(var(--nav-block-size) + var(--space-2xs))`.** Opens directly under the navbar with a `0.25rem` breathing gap. `--nav-block-size` is computed at the `.navbar` root as `calc(clamp(padding) * 2 + clamp(logo))` — same `clamp()` values that drive the bar itself, so the drawer stays flush regardless of viewport. The naive `top: 60px` hardcodes a pixel guess that drifts when the bar resizes.
- **`inline-size: min(22rem, calc(100dvw - var(--space-md) * 2))`.** Card-like, never edge-to-edge. `22rem` = 352 px is a comfortable tap-target width (Material guidance: modals 280–560 px). The `min()` collapses to viewport-minus-margin on narrow screens (<24rem wide), preserving the margin so the card always has visible space around it. Naive `width: 80%` gives you different widths across breakpoints with no upper bound — a card on desktop, a near-fullscreen panel on XL phones.
- **`background: oklch(0.2 0.025 260 / 0.78)`.** OKLCH with alpha. Combined with the next attribute, this is where the opacity you asked for comes from. The naive `rgba(30, 30, 40, 0.78)` works but skips the perceptually-uniform color space — animating between OKLCH values stays visually linear; animating between RGB values bunches up around certain hues.
- **`backdrop-filter: blur(1.5rem) saturate(150%)`.** This is the magic. `backdrop-filter` applies a filter to what's *behind* the element, not the element itself. `blur(1.5rem)` softens the content underneath; `saturate(150%)` bumps the color richness of the blurred content so it reads as "warm frosted glass," not "muddy gray." Paired with the `-webkit-` prefix because Safari lagged for years — still needed on older iOS builds. Naive `opacity: 0.78` on the whole drawer would fade the drawer's **text** too, making menu labels hard to read.
- **`border-radius: var(--radius-xl)`** (1 rem = 16 px). Card corners. A floating card without radius reads as a banner.
- **`border: 1px solid var(--border-hi)` where `--border-hi = oklch(from var(--fg) l c h / 0.12)`.** 12% alpha of the foreground color. In relative color syntax terms: "take the foreground's lightness/chroma/hue, drop the alpha to 0.12." This is how you get a soft edge on a glass panel without picking an arbitrary gray that won't adapt if the palette changes.
- **`box-shadow: var(--shadow-xl)`** — `0 1.75rem 3.75rem oklch(0 0 0 / 0.38)`. Deep, soft shadow below and slightly offset. Cards float; flat shadows look stuck to the page.
- **`z-index: var(--z-drawer)`** (90). Above the scrim at `--z-backdrop` (80), above the sticky header at `--z-sticky` (50), below modals at `--z-modal` (100). The naive `z-index: 9999` is what you end up with when z-layers aren't tokenized — one engineer writes 9999, the next writes 10000, and in a year your toast is behind your modal because nobody knows the pecking order.
- **`animation: drawer-in var(--duration-base) var(--ease-out)`.** Enter animation — translate down a hair + scale from 0.98 + fade in. `--ease-out = cubic-bezier(0.16, 1, 0.3, 1)` is the "fast start, slow settle" curve Apple uses. Animations respect `prefers-reduced-motion` via a media query at the bottom that zeros them out.

**The scrim itself:**

```css
.mobile-scrim {
  position: fixed;
  inset: 0;
  background: oklch(0 0 0 / 0.45);
  backdrop-filter: blur(0.25rem);
  cursor: pointer;
  z-index: var(--z-backdrop);
  animation: scrim-in var(--duration-base) var(--ease-out);
}
```

- **`inset: 0`** — single-property shorthand for `inset-block-start: 0; inset-block-end: 0; inset-inline-start: 0; inset-inline-end: 0`. Covers the whole viewport.
- **Slight blur on the scrim, too.** Not enough to hide the page, just enough to make the background content feel receded. The drawer's blur does the heavy lifting; the scrim's blur is the depth cue.
- **`cursor: pointer`** — signals "clickable to close."

### 12.3 Breakpoints moved to CLAUDE.md tiers

Old nav used `64rem` (1024 px) for desktop-nav reveal and `80rem` (1280 px) for the type bump. The new `CLAUDE.md` §55 names the tiers:

| Tier | Width | Example devices |
|---|---|---|
| compact  | 0–37.5 rem | Phones |
| medium   | 37.5–52.5 rem | Large phones, small tablets |
| expanded | 52.5–75 rem   | Tablets landscape, small laptops |
| large    | 75–100 rem    | Desktops |
| xlarge   | ≥100 rem      | Large / ultra-wide |

I moved the desktop-nav reveal to `75rem` (start of "large") and the type bump to `100rem` (start of "xlarge"). The naive "just pick round pixel numbers that look right" approach ends up with 960 / 1024 / 1200 / 1280 / 1440 all sprinkled across different components and no shared grammar. Tiering keeps the whole platform speaking the same breakpoint language.

### 12.4 Favicon generation

Three files needed: `favicon.ico`, `apple-touch-icon.png`, `apple-touch-icon-precomposed.png`. No ImageMagick on this box, and `sips` (macOS built-in) can't flatten transparency onto a color. So:

```bash
# 1. Extract the 835×835 mark (left portion of the lockup)
pnpm dlx sharp-cli -i static/revolution-trading-pros-logo.png \
  -o /tmp/mark-master.png extract 0 0 835 835

# 2. Flatten transparency onto navbar-dark
pnpm dlx sharp-cli -i /tmp/mark-master.png \
  -o /tmp/mark-flat.png flatten --background "#14141f"

# 3. Resize to the two target sizes
pnpm dlx sharp-cli -i /tmp/mark-flat.png -o static/apple-touch-icon.png resize 180 180
pnpm dlx sharp-cli -i /tmp/mark-flat.png -o /tmp/favicon-32.png resize 32 32

# 4. Precomposed = same bytes as apple-touch-icon (legacy iOS 1.x filename)
cp static/apple-touch-icon.png static/apple-touch-icon-precomposed.png

# 5. Wrap the 32×32 PNG in an ICO container via a tiny Node inline script
#    (ICONDIR 6 bytes + ICONDIRENTRY 16 bytes + PNG payload)
```

Things worth catching:

- **Why `pnpm dlx sharp-cli` and not `sips`.** `sips` (macOS built-in) can crop and resize, but it can't flatten transparency onto a background color in one step. An apple-touch-icon with a transparent background ends up compositing against whatever iOS puts behind it — inconsistent branding across light/dark wallpapers. `sharp`'s `flatten` merges alpha onto an opaque color; the output is reliably dark-on-dark.
- **Why flatten at all.** Per Apple HIG, touch icons should not rely on transparency. iOS used to force-fill transparent pixels with white on older firmware; modern iOS doesn't, but cross-version behavior is "don't."
- **Why extract the mark instead of the full lockup.** The lockup is `3163×835` — ~3.79:1 ratio. Forcing that into a 180×180 or 32×32 square either squishes the art or letterboxes it with a lot of dead space. The circular mark is the recognizable brand atom at tiny sizes.
- **The ICO trick.** An ICO file can wrap a PNG payload: 6-byte ICONDIR header + 16-byte ICONDIRENTRY pointing at offset 22 → raw PNG bytes. That's what the inline Node script does. The naive approach — trying to encode BMP with the weird ICO alpha mask quirks — is about 100 lines of bit-packing for no benefit.
- **`static/*` vs `src/lib/assets/*`.** Vite fingerprints assets under `src/lib/` (they get hashed filenames for cache-busting). `static/` files are served verbatim at the site root. Favicons have to be at stable, predictable URLs (`/favicon.ico`), so they belong in `static/`.

### 12.5 `<head>` wiring (`src/app.html`)

```html
<meta name="theme-color" content="#14141f" />
<link rel="icon" href="/favicon.ico" sizes="any" />
<link rel="icon" type="image/svg+xml" href="/favicon.svg" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
<link rel="apple-touch-icon-precomposed" href="/apple-touch-icon-precomposed.png" />
```

- **`theme-color`** paints the browser's address bar on mobile Safari / Chrome. Matching it to the navbar dark eliminates the visual seam between OS chrome and page.
- **Two `<link rel="icon">` entries.** The `.ico` is the universal fallback (browsers that don't support SVG favicons still get a crisp icon). The SVG is served to browsers that do — scales better on high-DPI tabs.
- **`sizes="any"` on the ICO link** tells the browser "this is multi-resolution," letting it pick the best size internally.
- **Both `apple-touch-icon` and `apple-touch-icon-precomposed`.** iOS 6 and earlier look for the precomposed variant; iOS 7+ looks for the non-precomposed. Providing both avoids 404s in production logs.

### Gotchas this pass

- **`sips --cropOffset 0 0`** is a no-op (center-anchored, not top-left). The default crop *is* center; the `0 0` just means "no offset from center."
- **`sharp-cli`** doesn't chain operations on one CLI line the way the Node `sharp` API does. `flatten X resize Y Y` fails to parse. Pipe through `/tmp` intermediates.
- **`backdrop-filter` requires a stacking context** with a non-transparent backdrop to filter. On pages with no content behind the drawer (empty body), the effect disappears — not a bug, just physics.
- **`position: fixed` drawers + `overflow: hidden` on body** (which the focus trap sets) interact safely, but if some ancestor has `transform: translate` or `filter`, that creates a containing block for fixed descendants and the drawer positions against the ancestor instead of the viewport. Keep the navbar's ancestors transform-free.
- **`oklch(from var(--accent) l c h / 0.15)`** — relative color syntax needs the `from` keyword; missing it is a silent no-op in some browsers.

### How to extend

- **Move `.mobile` + `.mobile-scrim` + `focusTrap` into a reusable `<Drawer>` component** when a second consumer appears (e.g. a filters drawer on a listings page). Take `open: boolean`, a snippet for content, and an optional `side: 'start' | 'end'` prop.
- **Add a `@container` query** inside the drawer so the submenu's link font-size adapts to the drawer's own width, not the viewport's. Container queries are the PE7 upgrade over media queries for internal component responsiveness.
- **Pre-render the drawer with `hidden` + `inert` attributes instead of `{#if}`** if you want to animate both in AND out. The current `{#if}` unmounts on close, which skips exit animation. Using `inert` + CSS `display: none ↔ block` with matched enter/exit keyframes is the pattern for bidirectional motion.
- **Swap `backdrop-filter: blur(1.5rem)` for `backdrop-filter: url(#grain-filter)`** with an inline SVG noise pattern to get a "frosted" effect with subtle grain. Currently on the nice-to-have list for brand polish.
- **Write a Vitest `.svelte.spec.ts`** that mounts the Navbar, clicks the hamburger, asserts `.mobile` has visible opacity, clicks the scrim, asserts `.mobile` is gone. Lands in the `client` Vitest project per `CLAUDE.md`.

---

## 13. Self-audit (CLAUDE.md §153)

| Requirement | Delivered? |
|---|---|
| Svelte MCP `get-documentation` called and cited | ✅ (reused prior pulls; re-ran `svelte-autofixer` — clean) |
| Runes only, no Svelte 4 syntax | ✅ |
| Typed props, no `any` | ✅ |
| Structural tokens used (spacing/type/radii/shadows/durations/easings/z) | ✅ (tokens.css consumed throughout the Navbar pass) |
| Logical properties only | ✅ |
| `clamp()` for fluid type/spacing | ✅ |
| Native CSS nesting | ✅ |
| Media queries in rem | ✅ (75rem / 100rem per CLAUDE.md tiers) |
| Iconify Phosphor (Navbar) | ✅ |
| Keyboard navigation complete (Tab/Shift+Tab/Esc) | ✅ |
| Focus trap where applicable (mobile drawer) | ✅ |
| `prefers-reduced-motion` respected | ✅ (drawer + scrim animations zeroed) |
| `:focus-visible` on all interactives | ✅ |
| Passes `svelte-check` | ✅ (0 errors, 0 warnings, 673 files) |
| Five-part explanation delivered | ✅ (§11–12 of this file) |
| `BUILD_LOG.md` entry appended | ✅ (dated 2026-04-23) |

No ⚠️ or ❌ rows.

---

## 14. Addendum — Footer, and the sticky-footer shell pattern

The footer is the counterpart to the navbar: mounted once at the root layout, inherited by every route. This section walks through the build decisions in order — what I wrote, and why each piece resists a naive alternative.

### 14.1 The file: `src/lib/components/Footer.svelte`

**Typed data first.** Before any markup, three interfaces describe the shape of the content:

```ts
type FooterLink = { readonly label: string; readonly href: string };
type FooterColumn = { readonly heading: string; readonly links: readonly FooterLink[] };
type SocialLink = {
  readonly label: string;
  readonly href: string;
  readonly icon: typeof twitterLogo;
};
```

- **`readonly` everywhere.** The arrays are defined once and never mutated. `readonly` documents that and lets TypeScript catch accidental `columns.push(...)` calls at compile time. Naive `type FooterLink = { label: string; href: string }` compiles but allows runtime mutation; by the time a bug shows up, the code has drifted.
- **`typeof twitterLogo` for the icon field.** The imported Iconify object has a specific shape (`{ body: string; width?: number; ... }`), and `typeof twitterLogo` captures it without hardcoding `IconifyIcon`. Naive `any` is banned by CLAUDE.md; naive `object` is useless for autocompletion.

**Data arrays are `const`.** `columns`, `legalLinks`, `socials` are module-scoped constants. They don't need `$state` because they never change — declaring them reactive would be a lie. The year is also static per render: `const year = new Date().getFullYear();` runs once at SSR time. The naive "what if someone loads the page on New Year's Eve and crosses midnight" edge case isn't worth reactive state.

**Semantic HTML.** The outer `<footer>` tag is meaningful — browsers give it an implicit `role="contentinfo"` when it's a direct child of `<body>` (which it is, via the layout shell). Adding `role="contentinfo"` manually would be redundant. Each link column is a `<section>` with an `<h2>` heading; all of them sit inside one `<nav aria-label="Footer">`. That gives screen-reader users a jumpable landmark list: "Footer navigation → Trading / Store / Resources / Company."

The legal strip at the bottom is a separate `<ul aria-label="Legal">` — different purpose, different landmark. The disclaimer is an `<aside aria-label="Risk disclaimer">` because it's tangentially related content (legally required context), not primary navigation.

### 14.2 The sticky-footer shell (`+layout.svelte`)

The classic "orphaned footer" bug: on short pages, the footer floats in the middle of the viewport because `<main>` doesn't fill the remaining space. The fix:

```svelte
<div class="shell">
  <Navbar />
  <main>{@render children()}</main>
  <Footer />
</div>

<style>
  .shell {
    display: flex;
    flex-direction: column;
    min-block-size: 100dvh;
  }
  main {
    flex: 1;
  }
</style>
```

Three lines of CSS, and the footer is pinned to the bottom forever:

- **`.shell { min-block-size: 100dvh }`** — shell always fills at least one viewport.
- **`flex-direction: column`** — stacks nav → main → footer vertically.
- **`main { flex: 1 }`** — main takes all leftover space, pushing footer to the bottom.

The naive alternatives and why they break:

- **`position: absolute; bottom: 0; width: 100%`** — pulls the footer out of flow; short content pages work, but the footer overlaps content on pages that are longer than the viewport. Nightmare.
- **`margin-top: auto` on the footer alone** — works, but requires the parent to be flex. You're still implementing the flex pattern; you might as well be explicit about it on the whole shell.
- **`min-height: 100vh`** (not `dvh`) — iOS Safari's URL bar changes the visible viewport height. `100vh` is the max static height (URL bar hidden); `100dvh` adapts to the current visible viewport. Using `vh` causes the footer to disappear below the fold when the URL bar is showing.

### 14.3 Mobile-first responsive scaling

Base styles (no media query) target the compact tier — everything stacks in a single column:

```css
.top { grid-template-columns: 1fr; gap: var(--space-2xl); }
.columns { grid-template-columns: 1fr; gap: var(--space-xl); }
.bottom { flex-direction: column; gap: var(--space-md); align-items: flex-start; }
```

Then `min-width` queries *add* structure as viewports widen:

```css
@media (min-width: 37.5rem) {
  .columns { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 75rem) {
  .top { grid-template-columns: 1.2fr 3fr; gap: var(--space-4xl); }
  .columns { grid-template-columns: repeat(4, 1fr); }
  .bottom { flex-direction: row; justify-content: space-between; align-items: center; }
}
```

- **Base = phone.** No reset needed at the compact tier; the layout *is* the phone layout. Per CLAUDE.md's "mobile-first, always" directive, wider viewports only add — they never undo.
- **37.5rem = medium tier start.** 2-column link grid fits naturally on tablet widths without feeling sparse.
- **75rem = large tier start.** 4 columns for links, brand column beside them, bottom bar inlined horizontally. This is the desktop layout; anything narrower would crush the 4 columns.
- **`1.2fr 3fr` at large.** Brand (with mission paragraph) takes slightly less than half, link columns take the rest. Naive `1fr 3fr` starves the brand; `1fr 1fr` starves the links. The fraction math is about visual balance, not pixel math.

The naive alternative — writing desktop CSS first and then *un-doing* it with `max-width` queries for mobile — always produces more rules, and those rules fight each other in the cascade. Mobile-first is strictly less CSS.

### 14.4 Tokens, everywhere

Every space, radius, shadow, duration, ease, font-size, and font-weight reads from `tokens.css`. Zero hardcoded `rem` or `ms` literals for those categories. Examples:

```css
.disclaimer {
  margin-block-start: var(--space-3xl);
  padding-block: var(--space-lg);
  border-radius: var(--radius-lg);
  font-size: var(--text-xs);
  line-height: var(--leading-relaxed);
}

.socials a {
  transition:
    background var(--duration-fast) var(--ease-out),
    color var(--duration-fast) var(--ease-out),
    transform var(--duration-fast) var(--ease-out);
}
```

Naive: `padding: 16px 24px; border-radius: 12px; font-size: 13px; transition: all 0.15s ease;`. Three months later, the design system tweaks its base spacing and you touch a hundred files. With tokens, you change one variable in `tokens.css` and the whole footer reflows to match.

### 14.5 Accessibility specifics

- **Focus ring in the footer scope.** `.footer a:focus-visible { outline: 2px solid var(--footer-accent); outline-offset: 3px; border-radius: var(--radius-xs); }` — green ring matches the brand, offset 3px so it's not cramped, and the `border-radius` means the outline hugs the icon buttons cleanly.
- **Socials are real external links.** `target="_blank" rel="noopener noreferrer"`. `noopener` stops the opened tab from using `window.opener` to navigate our tab elsewhere (a known phishing vector). `noreferrer` prevents sending the Referer header, which keeps the user's privacy intact when they click out to X or Discord.
- **`aria-label` on the brand anchor, `alt=""` on the image.** The `<a aria-label="Revolution Trading Pros — Home">` already has an accessible name. If the `<img>` also had `alt="Revolution Trading Pros"`, the link would be announced twice. Empty alt = "this image is decorative in this context because the link text covers it."
- **`<h2>` in every column.** Not styled like h2, but semantically it is one — column headings. Screen readers build a document outline from headings; uppercase "TRADING" styled as a label still needs to be an `<h2>` so it appears in that outline.

### 14.6 The X logo caveat

The project's version of `@iconify-icons/ph` doesn't ship an X-brand mark — the `x-*` icons are close-button glyphs, and `twitter-logo-bold` is still the bird. I used the bird with a label of "Follow on X" so screen readers announce the current brand name even though the icon visually lags.

This is a version-lag issue, not a design choice. When Phosphor ships an X logo, the swap is a one-line import change. Flagging it in the BUILD_LOG and LESSON so future-you doesn't wonder "why does our X icon look like Twitter?"

The naive alternative — picking `x-bold` (close-button X) because it matches the brand letter — produces semantically wrong output: screen readers and automated tools interpret it as "close" in many contexts. Don't reuse affordance icons as brand icons.

### Gotchas this pass

- **`<footer>` inside a grid ancestor inherits its grid context.** Our shell is flex, so no issue. But if you ever wrap the layout in a CSS grid, make sure the footer's grid area is correct, or it'll snap to row 1.
- **`100dvh` is dynamic.** On touch devices it changes when the URL bar shows/hides. That's the desired behavior for the shell, but don't use `100dvh` for animations — the value recomputing mid-transition looks jittery.
- **Empty `<li>`** from a wrong `{#each}` syntax is a silent layout bug. I used the keyed form `{#each socials as social (social.label)}` to force uniqueness at compile time.
- **Social icons are `<a>` wrapping Iconify's `<Icon>`**, not vice versa. The anchor is the interactive element; the icon is the visible content. Reversing this leaves the icon not tabbable.

### How to extend

- **Newsletter strip.** A 5th section in `.top` or a dedicated `.newsletter` row between `.top` and `.disclaimer`. Form posts to a SvelteKit form action (`+page.server.ts` with `export const actions`).
- **Dynamic columns.** Currently the columns are hardcoded. Accept `columns: readonly FooterColumn[]` as a prop and export the default constant so callers can override for specific routes (e.g. a "Legal" route might want only the Legal column expanded).
- **Reuse the footer's link types for the Navbar.** Both files re-declare similar shapes. Lifting `FooterLink` and `FooterColumn` to `src/lib/types/nav.ts` makes them shareable once there are 3+ consumers.
- **Container queries for the column grid.** `@container (min-width: 60rem) { ... }` lets the columns themselves respond to the footer's width, not the viewport's. Useful if the footer ever lives inside a narrower shell (e.g. an embedded preview).

---

## 15. Self-audit — Footer (CLAUDE.md §153)

| Requirement | Delivered? |
|---|---|
| Svelte MCP `svelte-autofixer` run | ✅ (zero issues) |
| Runes-only: no `export let`, no `$:`, no `<slot>` | ✅ (no runes needed — static content) |
| Typed shapes, no `any` | ✅ (`FooterLink`, `FooterColumn`, `SocialLink`) |
| Structural tokens used (spacing/type/radii/shadows/durations/easings) | ✅ |
| Logical properties only | ✅ |
| `clamp()` for fluid type/spacing where warranted | ✅ (logo block-size, container padding-inline) |
| Native CSS nesting | ✅ |
| Media queries in rem (CLAUDE.md tiers) | ✅ (37.5rem medium, 75rem large) |
| Mobile-first, `min-width` only | ✅ (base = compact; queries only *add*) |
| Iconify Phosphor (bold weights) | ✅ (twitter, youtube, instagram, discord) |
| Keyboard navigation complete | ✅ (all links tabbable in document order) |
| `:focus-visible` on all interactives | ✅ (green ring, offset 3px) |
| `prefers-reduced-motion` respected | ✅ (socials transform/transition zeroed) |
| External links hardened | ✅ (`target="_blank" rel="noopener noreferrer"`) |
| Accessible brand link | ✅ (`aria-label` + `alt=""`, no double-announce) |
| Sticky-footer shell (no orphan on short pages) | ✅ (`min-block-size: 100dvh`, `flex: 1` on main) |
| Passes `svelte-check` | ✅ (0 errors, 0 warnings, 678 files) |
| `BUILD_LOG.md` entry appended | ✅ (2026-04-23 footer entry) |

No ⚠️ or ❌ rows.
