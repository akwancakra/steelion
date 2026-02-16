<script lang="ts">
	import { onMount } from 'svelte';

	let {
		target = 0,
		duration = 1200,
		decimals = 0,
		prefix = '',
		suffix = ''
	} = $props();

	let element = $state<HTMLElement | null>(null);
	let current = $state(0);
	let started = false;

	const formatValue = (value: number) => {
		return value.toLocaleString('en-US', {
			minimumFractionDigits: decimals,
			maximumFractionDigits: decimals
		});
	};

	const animate = () => {
		if (started) return;
		started = true;

		if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
			current = target;
			return;
		}

		const start = performance.now();

		const step = (now: number) => {
			const progress = Math.min((now - start) / duration, 1);
			const eased = 1 - Math.pow(1 - progress, 3);
			current = target * eased;

			if (progress < 1) {
				requestAnimationFrame(step);
			} else {
				current = target;
			}
		};

		requestAnimationFrame(step);
	};

	onMount(() => {
		const observer = new IntersectionObserver(
			(entries) => {
				if (entries.some((entry) => entry.isIntersecting)) {
					animate();
					observer.disconnect();
				}
			},
			{ threshold: 0.35 }
		);

		if (element) observer.observe(element);

		return () => observer.disconnect();
	});
</script>

<span bind:this={element}>{prefix}{formatValue(current)}{suffix}</span>
