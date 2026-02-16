<script lang="ts">
	import AnimatedCounter from '$lib/components/AnimatedCounter.svelte';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Separator } from '$lib/components/ui/separator/index.js';

	const stats = [
		{
			value: 148,
			decimals: 0,
			suffix: '',
			description: 'Programs delivered across process manufacturing and distribution operations.'
		},
		{
			value: 34,
			decimals: 0,
			suffix: '',
			description: 'Active facilities currently supported through continuous improvement retainers.'
		},
		{
			value: 98.7,
			decimals: 1,
			suffix: '%',
			description: 'Average post-deployment equipment availability across monitored production lines.'
		},
		{
			value: 42,
			decimals: 0,
			suffix: '%',
			description: 'Median throughput gain measured within the first year of implementation.'
		}
	];
</script>

<section class="mx-auto max-w-7xl px-6 py-16">
	<div class="grid grid-cols-2 gap-8 md:grid-cols-4">
		{#each stats as stat, index}
			<div class="flex items-stretch">
				{#if index > 0}
					<Separator orientation="vertical" class="mr-8 hidden bg-gray-200 md:block" />
				{/if}
				<SectionReveal delay={index * 80} class="px-4 text-center">
					<div class="mb-2 text-4xl font-extrabold text-gray-900">
						<AnimatedCounter target={stat.value} decimals={stat.decimals} suffix={stat.suffix} />
					</div>
					<p class="text-xs text-gray-500">
						{stat.description}
					</p>
				</SectionReveal>
			</div>
		{/each}
	</div>
</section>
