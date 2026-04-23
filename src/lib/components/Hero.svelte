<script lang="ts">
	import Icon from '@iconify/svelte';
	import arrowRight from '@iconify-icons/ph/arrow-right-bold';
	import chartLine from '@iconify-icons/ph/chart-line-up-bold';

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

<section class="hero" aria-label="Introduction">
	<article class="half half-left">
		<span class="eyebrow">{left.eyebrow}</span>
		<h1>{left.title}</h1>
		<p>{left.body}</p>
		<a class="btn btn-primary" href={left.href}>
			<span>{left.cta}</span>
			<Icon icon={arrowRight} width="16" height="16" />
		</a>
	</article>

	<article class="half half-right">
		<span class="eyebrow">{right.eyebrow}</span>
		<h2>{right.title}</h2>
		<p>{right.body}</p>
		<a class="btn btn-secondary" href={right.href}>
			<span>{right.cta}</span>
			<Icon icon={chartLine} width="16" height="16" />
		</a>
	</article>
</section>

<style>
	.hero {
		--fg: oklch(0.98 0 0);
		--fg-muted: oklch(0.82 0.005 260);
		--surface-1: oklch(0.17 0.015 260);
		--surface-2: oklch(0.22 0.03 260);
		--surface-green-1: oklch(0.28 0.06 148);
		--surface-green-2: oklch(0.36 0.1 148);
		--accent: oklch(0.78 0.18 148);
		--accent-strong: oklch(0.68 0.2 148);
		--accent-ink: oklch(0.2 0.06 148);
		--focus-ring: oklch(0.88 0.15 148);

		display: grid;
		grid-template-columns: 1fr;
		min-block-size: calc(100dvh - 4rem);

		& .btn:focus-visible {
			outline: 2px solid var(--focus-ring);
			outline-offset: 3px;
		}
	}

	.half {
		display: flex;
		flex-direction: column;
		justify-content: center;
		gap: clamp(0.875rem, 2vw, 1.25rem);
		padding-block: clamp(3rem, 7vw, 7rem);
		padding-inline: clamp(1.25rem, 5vw, 8rem);
		color: var(--fg);
	}

	.half-left {
		background:
			radial-gradient(circle at 20% 10%, oklch(from var(--accent) l c h / 0.18), transparent 55%),
			linear-gradient(135deg, var(--surface-1) 0%, var(--surface-2) 100%);
	}

	.half-right {
		background:
			radial-gradient(circle at 80% 90%, oklch(from var(--accent) l c h / 0.28), transparent 55%),
			linear-gradient(135deg, var(--surface-green-1) 0%, var(--surface-green-2) 100%);
	}

	.eyebrow {
		text-transform: uppercase;
		letter-spacing: 0.14em;
		font-size: clamp(0.7rem, 0.8vw, 0.78rem);
		color: var(--fg-muted);
		font-weight: 600;
	}

	h1,
	h2 {
		margin: 0;
		font-size: clamp(1.875rem, 4.5vw, 3.5rem);
		line-height: 1.1;
		font-weight: 800;
		letter-spacing: -0.02em;
	}

	p {
		margin: 0;
		max-inline-size: 52ch;
		color: var(--fg-muted);
		font-size: clamp(0.95rem, 1.1vw, 1.05rem);
		line-height: 1.6;
	}

	.btn {
		align-self: flex-start;
		display: inline-flex;
		align-items: center;
		gap: 0.5rem;
		padding-block: 0.85rem;
		padding-inline: 1.4rem;
		border-radius: 0.5rem;
		font-weight: 700;
		text-decoration: none;
		transition: transform 140ms ease, background 140ms ease, box-shadow 140ms ease;

		&:hover {
			transform: translateY(-1px);
		}
	}

	.btn-primary {
		background: var(--accent);
		color: var(--accent-ink);
		box-shadow: 0 0.5rem 1.375rem oklch(from var(--accent) l c h / 0.35);

		&:hover {
			background: var(--accent-strong);
		}
	}

	.btn-secondary {
		background: var(--fg);
		color: var(--surface-1);

		&:hover {
			background: oklch(0.9 0 0);
		}
	}

	@media (min-width: 64rem) {
		.hero {
			grid-template-columns: 1fr 1fr;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.btn,
		.btn:hover {
			transition: none;
			transform: none;
		}
	}
</style>
