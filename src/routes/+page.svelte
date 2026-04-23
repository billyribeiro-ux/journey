<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';

	const left = {
		eyebrow: 'Live trading rooms',
		title: 'Trade with pros — in real time.',
		body: 'Watch live setups, hear the thesis behind every entry, and see risk management unfold as the tape moves. Day, swing, and small-account rooms all included.',
		cta: 'Join the Trading Room',
		href: '/live-trading-room'
	};

	const right = {
		eyebrow: 'Alert services',
		title: 'Clear, actionable alerts when it matters.',
		body: 'SPX Profit Pulse and Explosive Swings deliver high-conviction signals with entries, stops, and targets — straight to your phone.',
		cta: 'See Alert Plans',
		href: '/alert-services'
	};
</script>

<svelte:head>
	<title>Journey — Live Trading, Alerts & Mentorship</title>
</svelte:head>

<Hero {left} {right} />
