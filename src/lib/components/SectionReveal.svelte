<script lang="ts">
	import { onMount } from 'svelte';
	import { cn } from '$lib/utils.js';

	let {
		delay = 0,
		duration = 520,
		yOffset = 18,
		class: className = '',
		children
	} = $props();

	let element = $state<HTMLElement | null>(null);
	let revealed = $state(false);

	onMount(() => {
		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
			revealed = true;
			return;
		}

		const observer = new IntersectionObserver(
			(entries) => {
				if (entries.some((entry) => entry.isIntersecting)) {
					revealed = true;
					observer.disconnect();
				}
			},
			{ threshold: 0.2, rootMargin: '0px 0px -10% 0px' }
		);

		if (element) {
			observer.observe(element);
		}

		return () => {
			observer.disconnect();
		};
	});
</script>

<div
	bind:this={element}
	class={cn('reveal-base', revealed && 'reveal-in', className)}
	style={`--reveal-delay:${delay}ms; --reveal-duration:${duration}ms; --reveal-y:${yOffset}px;`}
>
	{@render children?.()}
</div>
