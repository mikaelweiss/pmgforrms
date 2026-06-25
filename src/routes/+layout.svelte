<script lang="ts">
	import '../app.css';
	import favicon from '$lib/assets/favicon.svg';
	import Header from '$lib/components/Header.svelte';
	import Footer from '$lib/components/Footer.svelte';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="apple-touch-icon" href="/images/apple-touch-icon.png" />
</svelte:head>

<div class="min-h-dvh bg-white antialiased">
	<div class="isolate">
		<Header />
		<main>
			{@render children?.()}
		</main>
		<Footer />
	</div>
</div>
