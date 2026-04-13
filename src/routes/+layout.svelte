<svelte:head>
	<title>Prueba Lectiva</title>
	<meta
		name="description"
		content="Base SvelteKit con arquitectura feature-first/domain-first para integrar Rick and Morty."
	/>
</svelte:head>

<div class="app-shell">
	<slot />
</div>

<style>
	:global(html) {
		color-scheme: dark;
	}

	:global(body) {
		margin: 0;
		font-family:
			Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
		background:
			radial-gradient(circle at 20% 0%, rgba(21, 101, 192, 0.34), transparent 32rem),
			radial-gradient(circle at 80% 12%, rgba(0, 188, 212, 0.18), transparent 26rem),
			linear-gradient(180deg, #02050c 0%, #071528 48%, #000000 100%);
		color: #edf7ff;
		min-height: 100vh;
	}

	.app-shell {
		min-height: 100vh;
	}
</style>
