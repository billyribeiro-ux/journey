<script lang="ts">
	import Icon from '@iconify/svelte';
	import caretDown from '@iconify-icons/ph/caret-down-bold';
	import listIcon from '@iconify-icons/ph/list-bold';
	import xIcon from '@iconify-icons/ph/x-bold';
	import type { Attachment } from 'svelte/attachments';

	type MenuChild = { readonly label: string; readonly href: string };
	type MenuItem = {
		readonly label: string;
		readonly href: string;
		readonly children?: readonly MenuChild[];
	};

	const menu: readonly MenuItem[] = [
		{
			label: 'Live Trading Room',
			href: '/live-trading-room',
			children: [
				{ label: 'Day Trading Room', href: '/live-trading-room/day-trading' },
				{ label: 'Swing Trading Room', href: '/live-trading-room/swing-trading' },
				{ label: 'Small Accounts Room', href: '/live-trading-room/small-accounts' }
			]
		},
		{
			label: 'Alert Services',
			href: '/alert-services',
			children: [
				{ label: 'SPX Profit Pulse', href: '/alert-services/spx-profit-pulse' },
				{ label: 'Explosive Swings', href: '/alert-services/explosive-swings' }
			]
		},
		{ label: 'Mentorship', href: '/mentorship' },
		{
			label: 'Store',
			href: '/store',
			children: [
				{ label: 'Courses', href: '/store/courses' },
				{ label: 'Indicators', href: '/store/indicators' },
				{ label: 'Scanners', href: '/store/scanners' }
			]
		},
		{ label: 'Our Mission', href: '/our-mission' },
		{ label: 'About', href: '/about' },
		{ label: 'Blogs', href: '/blogs' },
		{
			label: 'Resources',
			href: '/resources',
			children: [
				{ label: 'Options Calculator', href: '/resources/options-calculator' },
				{ label: 'ETF Stocks List', href: '/resources/etf-stocks' },
				{ label: 'Stock Indexes List', href: '/resources/stock-indexes' }
			]
		}
	];

	let mobileOpen = $state<boolean>(false);
	let openSubmenu = $state<string | null>(null);

	function toggleMobile(): void {
		mobileOpen = !mobileOpen;
		if (!mobileOpen) openSubmenu = null;
	}

	function toggleSubmenu(label: string): void {
		openSubmenu = openSubmenu === label ? null : label;
	}

	function closeAll(): void {
		mobileOpen = false;
		openSubmenu = null;
	}

	function onWindowKey(event: KeyboardEvent): void {
		if (event.key === 'Escape' && mobileOpen) closeAll();
	}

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
				event.preventDefault();
				last?.focus();
			} else if (!event.shiftKey && document.activeElement === last) {
				event.preventDefault();
				first?.focus();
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
</script>

<svelte:window onkeydown={onWindowKey} />

<header class="navbar">
	<div class="bar">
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

		<nav class="desktop" aria-label="Primary">
			<ul>
				{#each menu as item (item.label)}
					<li class="nav-item">
						<a href={item.href} aria-haspopup={item.children ? 'true' : undefined}>
							<span>{item.label}</span>
							{#if item.children}
								<Icon icon={caretDown} width="12" height="12" />
							{/if}
						</a>
						{#if item.children}
							<ul class="submenu">
								{#each item.children as child (child.label)}
									<li><a href={child.href}>{child.label}</a></li>
								{/each}
							</ul>
						{/if}
					</li>
				{/each}
			</ul>
		</nav>

		<a href="/login" class="desktop-login">Login</a>

		<button
			type="button"
			class="hamburger"
			aria-label={mobileOpen ? 'Close menu' : 'Open menu'}
			aria-expanded={mobileOpen}
			aria-controls="mobile-menu"
			onclick={toggleMobile}
		>
			<Icon icon={mobileOpen ? xIcon : listIcon} width="22" height="22" />
		</button>
	</div>

	{#if mobileOpen}
		<button
			type="button"
			class="mobile-scrim"
			aria-label="Close menu"
			onclick={closeAll}
			tabindex="-1"
		></button>
		<nav
			id="mobile-menu"
			class="mobile"
			aria-label="Primary mobile"
			{@attach focusTrap}
		>
			<ul>
				{#each menu as item (item.label)}
					<li>
						{#if item.children}
							<button
								type="button"
								class="mobile-link"
								aria-expanded={openSubmenu === item.label}
								onclick={() => toggleSubmenu(item.label)}
							>
								<span>{item.label}</span>
								<span class="chev" class:open={openSubmenu === item.label} aria-hidden="true">
									<Icon icon={caretDown} width="14" height="14" />
								</span>
							</button>
							{#if openSubmenu === item.label}
								<ul class="mobile-submenu">
									{#each item.children as child (child.label)}
										<li><a href={child.href} onclick={closeAll}>{child.label}</a></li>
									{/each}
								</ul>
							{/if}
						{:else}
							<a href={item.href} class="mobile-link" onclick={closeAll}>{item.label}</a>
						{/if}
					</li>
				{/each}
				<li><a href="/login" class="mobile-login" onclick={closeAll}>Login</a></li>
			</ul>
		</nav>
	{/if}
</header>

<style>
	.navbar {
		position: sticky;
		inset-block-start: 0;
		z-index: var(--z-sticky);

		/* Computed runtime nav height — drives drawer offset below. */
		--nav-block-size: calc(
			clamp(0.625rem, 1.2vw, 0.875rem) * 2 + clamp(2rem, 3.5vw, 2.75rem)
		);

		/* Section-scoped mood colors (CLAUDE.md §88 — free for components). */
		--surface-bg: oklch(0.17 0.015 260);
		--surface-elev: oklch(0.22 0.02 260);
		--surface-translucent: oklch(0.2 0.025 260 / 0.78);
		--border: oklch(0.35 0.015 260 / 0.35);
		--border-hi: oklch(from var(--fg) l c h / 0.12);
		--accent: oklch(0.78 0.18 148);
		--accent-strong: oklch(0.68 0.2 148);
		--accent-ink: oklch(0.2 0.06 148);
		--fg: oklch(0.98 0 0);
		--fg-muted: oklch(0.78 0.005 260);
		--focus-ring: oklch(0.88 0.15 148);

		background: var(--surface-bg);
		color: var(--fg);
		border-block-end: 1px solid var(--border);

		& a:focus-visible,
		& button:focus-visible {
			outline: 2px solid var(--focus-ring);
			outline-offset: 2px;
			border-radius: var(--radius-sm);
		}
	}

	.bar {
		display: flex;
		align-items: center;
		gap: clamp(var(--space-sm), 1.5vw, var(--space-lg));
		max-inline-size: 90rem;
		margin-inline: auto;
		padding-block: clamp(0.625rem, 1.2vw, 0.875rem);
		padding-inline: clamp(var(--space-lg), 4vw, var(--space-3xl));
	}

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

	.desktop {
		display: none;
		flex: 1;
		justify-content: center;

		& ul {
			display: flex;
			gap: var(--space-3xs);
			list-style: none;
			margin: 0;
			padding: 0;
		}
	}

	.nav-item {
		position: relative;

		& > a {
			display: inline-flex;
			align-items: center;
			gap: var(--space-2xs);
			padding-block: var(--space-sm);
			padding-inline: var(--space-md);
			color: inherit;
			text-decoration: none;
			font-size: var(--text-sm);
			font-weight: var(--weight-medium);
			border-radius: var(--radius-md);
			white-space: nowrap;
			transition: background var(--duration-fast) var(--ease-out);
		}

		&:hover > a,
		&:focus-within > a {
			background: oklch(from var(--fg) l c h / 0.08);
		}
	}

	.submenu {
		position: absolute;
		inset-block-start: calc(100% + var(--space-xs));
		inset-inline-start: 0;
		min-inline-size: 15rem;
		background: var(--surface-elev);
		border: 1px solid var(--border);
		border-radius: var(--radius-lg);
		padding: var(--space-xs);
		list-style: none;
		margin: 0;
		box-shadow: var(--shadow-lg);
		visibility: hidden;
		opacity: 0;
		transform: translateY(-0.25rem);
		transition:
			opacity var(--duration-fast) var(--ease-out),
			transform var(--duration-fast) var(--ease-out),
			visibility var(--duration-fast);

		& a {
			display: block;
			padding-block: var(--space-sm);
			padding-inline: var(--space-md);
			color: inherit;
			text-decoration: none;
			border-radius: var(--radius-sm);
			font-size: var(--text-sm);

			&:hover,
			&:focus-visible {
				background: oklch(from var(--accent) l c h / 0.15);
				color: var(--accent);
			}
		}
	}

	.nav-item:hover > .submenu,
	.nav-item:focus-within > .submenu {
		visibility: visible;
		opacity: 1;
		transform: translateY(0);
	}

	.desktop-login {
		display: none;
		background: var(--accent);
		color: var(--accent-ink);
		padding-block: var(--space-sm);
		padding-inline: var(--space-xl);
		border-radius: var(--radius-md);
		font-weight: var(--weight-semibold);
		text-decoration: none;
		transition:
			background var(--duration-fast) var(--ease-out),
			transform var(--duration-fast) var(--ease-out);

		&:hover {
			background: var(--accent-strong);
			transform: translateY(-1px);
		}
	}

	.hamburger {
		margin-inline-start: auto;
		display: inline-grid;
		place-items: center;
		inline-size: 2.5rem;
		block-size: 2.5rem;
		background: transparent;
		border: 1px solid var(--border);
		border-radius: var(--radius-md);
		color: inherit;
		cursor: pointer;
		transition: background var(--duration-fast) var(--ease-out);

		&:hover {
			background: oklch(from var(--fg) l c h / 0.06);
		}
	}

	.mobile-scrim {
		position: fixed;
		inset: 0;
		margin: 0;
		padding: 0;
		border: 0;
		background: oklch(0 0 0 / 0.45);
		backdrop-filter: blur(0.25rem);
		-webkit-backdrop-filter: blur(0.25rem);
		cursor: pointer;
		z-index: var(--z-backdrop);
		animation: scrim-in var(--duration-base) var(--ease-out);
	}

	.mobile {
		position: fixed;
		inset-block-start: calc(var(--nav-block-size) + var(--space-2xs));
		inset-inline-end: var(--space-md);
		inline-size: min(22rem, calc(100dvw - var(--space-md) * 2));
		max-block-size: calc(100dvh - var(--nav-block-size) - var(--space-xl));
		overflow-y: auto;
		padding: var(--space-xs);
		background: var(--surface-translucent);
		backdrop-filter: blur(1.5rem) saturate(150%);
		-webkit-backdrop-filter: blur(1.5rem) saturate(150%);
		border: 1px solid var(--border-hi);
		border-radius: var(--radius-xl);
		box-shadow: var(--shadow-xl);
		z-index: var(--z-drawer);
		animation: drawer-in var(--duration-base) var(--ease-out);

		& > ul {
			list-style: none;
			margin: 0;
			padding: 0;
		}

		& > ul > li + li {
			margin-block-start: var(--space-3xs);
		}
	}

	.mobile-link {
		display: flex;
		justify-content: space-between;
		align-items: center;
		inline-size: 100%;
		padding-block: var(--space-md);
		padding-inline: var(--space-md);
		background: transparent;
		border: 0;
		color: inherit;
		text-align: start;
		font-size: var(--text-base);
		font-family: inherit;
		text-decoration: none;
		cursor: pointer;
		border-radius: var(--radius-md);

		&:hover,
		&:focus-visible {
			background: oklch(from var(--fg) l c h / 0.08);
		}

		& .chev {
			display: inline-flex;
			transition: transform var(--duration-base) var(--ease-out);

			&.open {
				transform: rotate(180deg);
			}
		}
	}

	.mobile-submenu {
		list-style: none;
		margin: 0;
		padding-block-end: var(--space-2xs);
		padding-inline-start: var(--space-md);

		& a {
			display: block;
			padding-block: var(--space-sm);
			padding-inline: var(--space-md);
			color: var(--fg-muted);
			text-decoration: none;
			border-inline-start: 2px solid var(--border);
			font-size: var(--text-sm);

			&:hover,
			&:focus-visible {
				color: var(--fg);
				border-inline-start-color: var(--accent);
			}
		}
	}

	.mobile-login {
		display: block;
		margin-block-start: var(--space-sm);
		padding-block: var(--space-md);
		padding-inline: var(--space-md);
		background: var(--accent);
		color: var(--accent-ink);
		text-align: center;
		border-radius: var(--radius-md);
		text-decoration: none;
		font-weight: var(--weight-bold);
	}

	@keyframes drawer-in {
		from {
			opacity: 0;
			transform: translateY(-0.5rem) scale(0.98);
		}
		to {
			opacity: 1;
			transform: none;
		}
	}

	@keyframes scrim-in {
		from {
			opacity: 0;
		}
		to {
			opacity: 1;
		}
	}

	@media (min-width: 75rem) {
		.desktop { display: flex; }
		.desktop-login { display: inline-flex; }
		.hamburger { display: none; }
	}

	@media (min-width: 100rem) {
		.nav-item > a {
			padding-inline: var(--space-md);
			font-size: var(--text-base);
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.submenu,
		.mobile-link .chev,
		.desktop-login,
		.hamburger,
		.nav-item > a,
		.mobile,
		.mobile-scrim {
			transition: none;
			animation: none;
		}
		.desktop-login:hover {
			transform: none;
		}
	}
</style>
