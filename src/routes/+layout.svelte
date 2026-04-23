<script lang="ts">
	import '$lib/styles/tokens.css';
	import Navbar from '$lib/components/Navbar.svelte';
	import Footer from '$lib/components/Footer.svelte';

	let { children } = $props();
</script>

<div class="shell">
	<Navbar />

	<main>
		{@render children()}
	</main>

	<Footer />
</div>

<style>
	:global(html, body) {
		margin: 0;
		padding: 0;
		background: oklch(0.14 0.015 260);
		color: oklch(0.92 0.005 260);
		font-family: var(--font-sans);
		-webkit-font-smoothing: antialiased;
	}
	:global(*) { box-sizing: border-box; }

	.shell {
		display: flex;
		flex-direction: column;
		min-block-size: 100dvh;
	}

	main {
		flex: 1;
	}
</style>
