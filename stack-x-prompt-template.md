Build [WHAT YOU WANT] in [FILE PATH].

BEFORE WRITING ANY CODE:
Use the Svelte MCP remote tool to pull the current official Svelte 5 / SvelteKit 2 documentation for every feature you will use in this build (runes, snippets, events, scoped styles, load functions, form actions, hooks, attachments, etc. — whatever applies). Cite which MCP doc sections you referenced.

REQUIREMENTS:
- Svelte 5 runes only ($state, $derived, $effect, $props). No export let, no $:, no slots — use snippets.
- TypeScript strict. Typed props, typed functions, typed returns. No any.
- PE7 CSS: scoped <style> block, OKLCH colors via CSS custom properties, logical properties (inline-size, padding-inline, margin-block), clamp() for fluid type/spacing, native CSS nesting, mobile-first min-width media queries in rem only.
- Iconify with Phosphor or Carbon icon sets if icons are needed. No Lucide.
- WCAG 2.2 AA accessibility: keyboard navigation, visible focus, proper ARIA, focus trap where applicable, prefers-reduced-motion respected.
- Handle empty, loading, error, and success states explicitly where relevant.
- Production-grade. No placeholders, no TODOs, no commented-out code.
- Must pass svelte-check and tsc --strict with zero warnings.

SPECIFIC DETAILS FOR THIS BUILD:
[DROP YOUR SPECIFIC REQUIREMENTS HERE — breakpoints, features, behavior, data shape, whatever is unique to this component/feature]

AFTER WRITING THE CODE, EXPLAIN:
1. File path and purpose.
2. Line-by-line breakdown: what each block does, which Svelte 5 primitive is in play, why it's written this way.
3. Gotchas: anti-patterns avoided, Svelte 4 habits that would have been wrong here, edge cases handled, performance notes.
4. How to extend: one short paragraph on how to vary this for practice reps.
