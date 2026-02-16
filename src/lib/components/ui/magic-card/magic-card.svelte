<script lang="ts">
	import type { HTMLAttributes } from "svelte/elements";
	import { cn, type WithElementRef } from "$lib/utils.js";

	type Props = WithElementRef<HTMLAttributes<HTMLDivElement>> & {
		gradientSize?: number;
		gradientColor?: string;
		gradientOpacity?: number;
	};

	let {
		ref = $bindable(null),
		class: className,
		children,
		gradientSize = 200,
		gradientColor = "#466b84",
		gradientOpacity = 0.25,
		onmousemove,
		...restProps
	}: Props = $props();

	let mouseX = $state(0);
	let mouseY = $state(0);

	function handleMouseMove(event: MouseEvent) {
		const rect = (event.currentTarget as HTMLDivElement).getBoundingClientRect();
		mouseX = event.clientX - rect.left;
		mouseY = event.clientY - rect.top;
		onmousemove?.(
			event as MouseEvent & {
				currentTarget: EventTarget & HTMLDivElement;
			}
		);
	}
</script>

<div
	bind:this={ref}
	onmousemove={handleMouseMove}
	class={cn(
		"group relative flex size-full overflow-hidden rounded-xl border bg-neutral-100 text-black dark:bg-neutral-900 dark:text-white",
		className
	)}
	style={`--mouse-x:${mouseX}px; --mouse-y:${mouseY}px; --gradient-size:${gradientSize}px; --gradient-color:${gradientColor}; --gradient-opacity:${gradientOpacity};`}
	{...restProps}
>
	<div class="relative z-10 w-full">
		{@render children?.()}
	</div>
	<div
		class="magic-card-overlay pointer-events-none absolute -inset-px rounded-xl transition-opacity duration-300"
	></div>
</div>

<style>
	.magic-card-overlay {
		opacity: 0;
		background: radial-gradient(
			var(--gradient-size) circle at var(--mouse-x) var(--mouse-y),
			var(--gradient-color),
			transparent 100%
		);
	}

	.group:hover .magic-card-overlay {
		opacity: var(--gradient-opacity);
	}
</style>
