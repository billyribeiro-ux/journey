<script lang="ts">
	import Icon from '@iconify/svelte';
	import twitterLogo from '@iconify-icons/ph/twitter-logo-bold';
	import youtubeLogo from '@iconify-icons/ph/youtube-logo-bold';
	import instagramLogo from '@iconify-icons/ph/instagram-logo-bold';
	import discordLogo from '@iconify-icons/ph/discord-logo-bold';

	type FooterLink = { readonly label: string; readonly href: string };
	type FooterColumn = { readonly heading: string; readonly links: readonly FooterLink[] };
	type SocialLink = {
		readonly label: string;
		readonly href: string;
		readonly icon: typeof twitterLogo;
	};

	const columns: readonly FooterColumn[] = [
		{
			heading: 'Trading',
			links: [
				{ label: 'Live Trading Room', href: '/live-trading-room' },
				{ label: 'Alert Services', href: '/alert-services' },
				{ label: 'Mentorship', href: '/mentorship' }
			]
		},
		{
			heading: 'Store',
			links: [
				{ label: 'Courses', href: '/store/courses' },
				{ label: 'Indicators', href: '/store/indicators' },
				{ label: 'Scanners', href: '/store/scanners' }
			]
		},
		{
			heading: 'Resources',
			links: [
				{ label: 'Options Calculator', href: '/resources/options-calculator' },
				{ label: 'ETF Stocks List', href: '/resources/etf-stocks' },
				{ label: 'Stock Indexes List', href: '/resources/stock-indexes' },
				{ label: 'Blog', href: '/blogs' }
			]
		},
		{
			heading: 'Company',
			links: [
				{ label: 'Our Mission', href: '/our-mission' },
				{ label: 'About', href: '/about' },
				{ label: 'Careers', href: '/careers' },
				{ label: 'Contact', href: '/contact' }
			]
		}
	];

	const legalLinks: readonly FooterLink[] = [
		{ label: 'Terms of Service', href: '/legal/terms' },
		{ label: 'Privacy Policy', href: '/legal/privacy' },
		{ label: 'Risk Disclaimer', href: '/legal/disclaimer' },
		{ label: 'Cookie Preferences', href: '/legal/cookies' }
	];

	const socials: readonly SocialLink[] = [
		{ label: 'Follow on X', href: 'https://x.com', icon: twitterLogo },
		{ label: 'Subscribe on YouTube', href: 'https://youtube.com', icon: youtubeLogo },
		{ label: 'Follow on Instagram', href: 'https://instagram.com', icon: instagramLogo },
		{ label: 'Join on Discord', href: 'https://discord.com', icon: discordLogo }
	];

	const year = new Date().getFullYear();
</script>

<footer class="footer">
	<div class="container">
		<div class="top">
			<div class="brand">
				<a href="/" class="brand-link" aria-label="Revolution Trading Pros — Home">
					<img
						src="/revolution-trading-pros-logo.png"
						alt=""
						width="3163"
						height="835"
						loading="lazy"
						decoding="async"
					/>
				</a>
				<p class="mission">
					Professional trading education, live rooms, and actionable alerts for traders
					serious about compounding their edge.
				</p>
				<ul class="socials" aria-label="Social media">
					{#each socials as social (social.label)}
						<li>
							<a
								href={social.href}
								aria-label={social.label}
								target="_blank"
								rel="noopener noreferrer"
							>
								<Icon icon={social.icon} width="18" height="18" />
							</a>
						</li>
					{/each}
				</ul>
			</div>

			<nav class="columns" aria-label="Footer">
				{#each columns as column (column.heading)}
					<section class="column">
						<h2>{column.heading}</h2>
						<ul>
							{#each column.links as link (link.label)}
								<li><a href={link.href}>{link.label}</a></li>
							{/each}
						</ul>
					</section>
				{/each}
			</nav>
		</div>

		<aside class="disclaimer" aria-label="Risk disclaimer">
			<strong>Risk disclosure.</strong>
			Trading stocks, options, futures, and other financial instruments carries substantial
			risk of loss and is not suitable for every investor. Educational content on this site
			is for informational purposes only and is not investment advice. Past performance does
			not guarantee future results. Revolution Trading Pros is not a registered investment
			advisor.
		</aside>

		<div class="bottom">
			<small class="copy">© {year} Revolution Trading Pros. All rights reserved.</small>
			<ul class="legal" aria-label="Legal">
				{#each legalLinks as link (link.label)}
					<li><a href={link.href}>{link.label}</a></li>
				{/each}
			</ul>
		</div>
	</div>
</footer>

<style>
	.footer {
		/* Section-scoped mood (CLAUDE.md §88 — free for components). */
		--footer-bg: oklch(0.14 0.015 260);
		--footer-fg: oklch(0.88 0.005 260);
		--footer-muted: oklch(0.68 0.01 260);
		--footer-heading: oklch(0.98 0 0);
		--footer-border: oklch(0.3 0.02 260 / 0.3);
		--footer-accent: oklch(0.78 0.18 148);

		background: var(--footer-bg);
		color: var(--footer-fg);
		border-block-start: 1px solid var(--footer-border);
		padding-block: var(--space-3xl) var(--space-xl);
		font-size: var(--text-sm);
		line-height: var(--leading-relaxed);

		& a:focus-visible {
			outline: 2px solid var(--footer-accent);
			outline-offset: 3px;
			border-radius: var(--radius-xs);
		}
	}

	.container {
		max-inline-size: 90rem;
		margin-inline: auto;
		padding-inline: clamp(var(--space-lg), 4vw, var(--space-3xl));
	}

	/* ───── Top section (mobile-first: single column) ───── */
	.top {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-2xl);
	}

	.brand {
		display: flex;
		flex-direction: column;
		gap: var(--space-lg);
	}

	.brand-link {
		display: inline-block;

		& img {
			block-size: clamp(2.25rem, 4vw, 2.75rem);
			inline-size: auto;
			display: block;
		}
	}

	.mission {
		margin: 0;
		max-inline-size: 42ch;
		color: var(--footer-muted);
	}

	.socials {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		gap: var(--space-xs);

		& a {
			display: inline-grid;
			place-items: center;
			inline-size: 2.25rem;
			block-size: 2.25rem;
			border-radius: var(--radius-md);
			border: 1px solid var(--footer-border);
			color: var(--footer-fg);
			text-decoration: none;
			transition:
				background var(--duration-fast) var(--ease-out),
				color var(--duration-fast) var(--ease-out),
				border-color var(--duration-fast) var(--ease-out),
				transform var(--duration-fast) var(--ease-out);

			&:hover {
				background: oklch(from var(--footer-accent) l c h / 0.12);
				border-color: oklch(from var(--footer-accent) l c h / 0.4);
				color: var(--footer-accent);
				transform: translateY(-1px);
			}
		}
	}

	/* ───── Link columns (mobile-first: single column, then 2, then 4) ───── */
	.columns {
		display: grid;
		grid-template-columns: 1fr;
		gap: var(--space-xl);
	}

	.column {
		display: flex;
		flex-direction: column;
		gap: var(--space-md);

		& h2 {
			margin: 0;
			font-size: var(--text-xs);
			font-weight: var(--weight-semibold);
			letter-spacing: var(--tracking-uppercase);
			text-transform: uppercase;
			color: var(--footer-heading);
		}

		& ul {
			list-style: none;
			margin: 0;
			padding: 0;
			display: flex;
			flex-direction: column;
			gap: var(--space-sm);
		}

		& a {
			color: var(--footer-muted);
			text-decoration: none;
			transition: color var(--duration-fast) var(--ease-out);

			&:hover {
				color: var(--footer-heading);
			}
		}
	}

	/* ───── Disclaimer ───── */
	.disclaimer {
		margin-block-start: var(--space-3xl);
		padding-block: var(--space-lg);
		padding-inline: var(--space-lg);
		border-radius: var(--radius-lg);
		border: 1px solid var(--footer-border);
		background: oklch(0.17 0.015 260 / 0.5);
		color: var(--footer-muted);
		font-size: var(--text-xs);
		line-height: var(--leading-relaxed);

		& strong {
			color: var(--footer-heading);
			font-weight: var(--weight-semibold);
			margin-inline-end: var(--space-2xs);
		}
	}

	/* ───── Bottom bar ───── */
	.bottom {
		margin-block-start: var(--space-xl);
		padding-block-start: var(--space-lg);
		border-block-start: 1px solid var(--footer-border);
		display: flex;
		flex-direction: column;
		gap: var(--space-md);
		align-items: flex-start;
	}

	.copy {
		color: var(--footer-muted);
		font-size: var(--text-xs);
	}

	.legal {
		list-style: none;
		margin: 0;
		padding: 0;
		display: flex;
		flex-wrap: wrap;
		gap: var(--space-xs) var(--space-lg);
		font-size: var(--text-xs);

		& a {
			color: var(--footer-muted);
			text-decoration: none;
			transition: color var(--duration-fast) var(--ease-out);

			&:hover {
				color: var(--footer-heading);
			}
		}
	}

	/* ───── Responsive scale-up (min-width only, CLAUDE.md tiers) ───── */
	@media (min-width: 37.5rem) {
		.columns {
			grid-template-columns: repeat(2, 1fr);
			gap: var(--space-2xl) var(--space-xl);
		}
	}

	@media (min-width: 75rem) {
		.top {
			grid-template-columns: 1.2fr 3fr;
			gap: var(--space-4xl);
			align-items: start;
		}

		.columns {
			grid-template-columns: repeat(4, 1fr);
		}

		.bottom {
			flex-direction: row;
			justify-content: space-between;
			align-items: center;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.socials a,
		.columns a,
		.legal a {
			transition: none;
		}

		.socials a:hover {
			transform: none;
		}
	}
</style>
