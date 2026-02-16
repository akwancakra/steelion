<script lang="ts">
	import ArrowUpRightIcon from '@lucide/svelte/icons/arrow-up-right';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Badge } from '$lib/components/ui/badge/index.js';
	import { Card, CardContent } from '$lib/components/ui/card/index.js';

	const features = [
		{
			title: 'Discovery and Audit',
			description: 'We map process bottlenecks, constraints, and opportunities before any redesign starts.',
			badge: 'Operational clarity',
			image: '/images/feature-discovery-audit.png'
		},
		{
			title: 'Design and Validation',
			description: 'New workflows are stress-tested with simulation and pilot runs to reduce rollout risk.',
			badge: 'Risk controlled',
			image: '/images/feature-design-validation.png'
		},
		{
			title: 'Launch and Optimization',
			description: 'We commission the system, train operators, and tune performance for sustained output.',
			badge: 'Measurable impact',
			image: '/images/feature-launch-optimization.png'
		}
	];
</script>

<section class="mx-auto max-w-7xl px-6 py-12">
	<SectionReveal class="mb-12 text-center">
		<h2 class="mb-4 text-3xl font-bold text-gray-900 md:text-4xl">
			From First Audit to Full Throughput
		</h2>
		<p class="mx-auto max-w-2xl text-gray-500">
			One integrated team handles assessment, design, delivery, and performance tuning.
		</p>
	</SectionReveal>
	<div class="grid h-auto grid-cols-1 gap-6 md:h-[500px] md:grid-cols-3">
		{#each features as feature, index}
			<SectionReveal delay={80 + index * 80}>
				<Card class="group relative h-[400px] cursor-pointer overflow-hidden rounded-2xl border-0 py-0 shadow-none md:h-full">
					<CardContent class="h-full p-0">
						<img
							alt={feature.title}
							class="h-full w-full object-cover transition-transform duration-700 group-hover:scale-110"
							src={feature.image}
						/>
						<div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent"></div>
						<div class="absolute top-4 left-4">
							<Badge
								variant="outline"
								class="rounded-full border-white/10 bg-white/20 px-3 py-1 text-xs text-white backdrop-blur-md"
							>
								{feature.badge}
							</Badge>
						</div>
						<div class="absolute bottom-0 left-0 w-full p-6 transition-transform duration-300 group-hover:-translate-y-2">
							<h3 class="mb-2 text-xl font-bold text-white">{feature.title}</h3>
							<p class="line-clamp-2 text-sm text-gray-300">
								{feature.description}
							</p>
							<div
								class="mt-4 inline-flex translate-y-2 items-center gap-2 text-sm font-semibold text-white opacity-0 transition-all duration-300 group-hover:translate-y-0 group-hover:opacity-100"
							>
								<span>Explore phase</span>
								<ArrowUpRightIcon class="size-4" />
							</div>
						</div>
					</CardContent>
				</Card>
			</SectionReveal>
		{/each}
	</div>
</section>
