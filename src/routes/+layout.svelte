<script lang="ts">
	import '../app.css';

	let { children } = $props();
</script>

<svelte:head>
	<title>Steelion | Powering Global Industry</title>
	<meta
		name="description"
		content="Steelion landing page for industrial manufacturing and automation services."
	/>
</svelte:head>

{@render children?.()}
