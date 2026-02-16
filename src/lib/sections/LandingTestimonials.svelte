<script lang="ts">
	import ArrowLeftIcon from '@lucide/svelte/icons/arrow-left';
	import ArrowRightIcon from '@lucide/svelte/icons/arrow-right';
	import StarIcon from '@lucide/svelte/icons/star';
	import { onMount } from 'svelte';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Carousel, CarouselContent, CarouselItem } from '$lib/components/ui/carousel/index.js';
	import type { CarouselAPI } from '$lib/components/ui/carousel/context.js';
	import { Card, CardContent } from '$lib/components/ui/card/index.js';

	type Testimonial = {
		quote: string;
		name: string;
		role: string;
		avatar: string;
		rating: number;
	};

	const testimonials: Testimonial[] = [
		{
			quote:
				'The rollout was disciplined from week one. We hit throughput targets without destabilizing day-to-day production.',
			name: 'Daniel Harper',
			role: 'Plant Director, North Forge',
			avatar: 'https://i.pravatar.cc/150?img=12',
			rating: 5
		},
		{
			quote:
				'Their engineers translated strategy into practical execution. Our teams adopted the new workflow faster than expected.',
			name: 'Maya Cortez',
			role: 'Operations Lead, Arcwell Components',
			avatar: 'https://i.pravatar.cc/150?img=32',
			rating: 5
		},
		{
			quote:
				'Visibility improved immediately. Supervisors now make line decisions with live data instead of waiting for end-of-shift reports.',
			name: 'Noah Bennett',
			role: 'Manufacturing Manager, Helix Metals',
			avatar: 'https://i.pravatar.cc/150?img=47',
			rating: 5
		},
		{
			quote:
				'What stood out was consistency. Every site launch followed the same high standard, and results were measurable in weeks.',
			name: 'Priya Sethi',
			role: 'VP Operations, Meridian Fabrication',
			avatar: 'https://i.pravatar.cc/150?img=68',
			rating: 5
		}
	];

	const featuredFaces = testimonials.slice(0, 3);
	const AUTOPLAY_INTERVAL_MS = 5000;
	let carouselApi = $state<CarouselAPI | undefined>(undefined);
	let currentIndex = $state(0);
	let canScrollPrev = $state(false);
	let canScrollNext = $state(true);

	const goToNext = () => {
		carouselApi?.scrollNext();
	};

	const goToPrev = () => {
		carouselApi?.scrollPrev();
	};

	const syncCarouselState = () => {
		if (!carouselApi) {
			return;
		}

		currentIndex = carouselApi.selectedScrollSnap();
		canScrollPrev = carouselApi.canScrollPrev();
		canScrollNext = carouselApi.canScrollNext();
	};

	$effect(() => {
		if (!carouselApi) {
			return;
		}

		const api = carouselApi;
		syncCarouselState();
		api.on('select', syncCarouselState);
		api.on('reInit', syncCarouselState);

		return () => {
			api.off('select', syncCarouselState);
			api.off('reInit', syncCarouselState);
		};
	});

	onMount(() => {
		const interval = window.setInterval(() => {
			carouselApi?.scrollNext();
		}, AUTOPLAY_INTERVAL_MS);

		return () => {
			window.clearInterval(interval);
		};
	});
</script>

<section class="mx-auto max-w-7xl border-t border-gray-200 px-6 py-20">
	<SectionReveal class="mb-12 flex flex-col items-start justify-between md:flex-row md:items-center">
		<h2 class="max-w-md text-3xl font-bold text-gray-900">Trusted by Teams Running Critical Operations</h2>
		<div class="mt-4 flex items-center space-x-2 md:mt-0">
			<Button
				variant="outline"
				size="icon"
				aria-label="Previous testimonial"
				class="h-10 w-10 rounded-full border border-gray-300 text-gray-600 transition-colors hover:bg-gray-100"
				type="button"
				onclick={goToPrev}
				disabled={!canScrollPrev}
			>
				<ArrowLeftIcon class="size-4" />
			</Button>
			<Button
				size="icon"
				aria-label="Next testimonial"
				class="h-10 w-10 rounded-full bg-primary text-white shadow-lg shadow-primary/30 transition-colors hover:bg-primary/90"
				type="button"
				onclick={goToNext}
				disabled={!canScrollNext}
			>
				<ArrowRightIcon class="size-4" />
			</Button>
		</div>
	</SectionReveal>
	<div class="grid grid-cols-1 gap-12 md:grid-cols-2">
		<SectionReveal class="flex items-center">
			<div class="flex -space-x-4">
				{#each featuredFaces as face, index (face.name)}
					<img
						alt={`Client ${index + 1}`}
						class="h-16 w-16 rounded-full border-4 border-white object-cover"
						src={face.avatar}
					/>
				{/each}
				<div
					class="flex h-16 w-16 items-center justify-center rounded-full border-4 border-white bg-gray-200 text-sm font-bold text-gray-600"
				>
					+{testimonials.length}
				</div>
			</div>
		</SectionReveal>
		<SectionReveal delay={120} class="relative">
			<div class="absolute -top-6 -left-6 z-0 text-6xl font-serif text-gray-200">"</div>
			<Carousel
				setApi={(api) => {
					carouselApi = api;
				}}
				opts={{ align: 'start' }}
				class="relative z-10"
			>
				<CarouselContent class="py-3">
					{#each testimonials as testimonial, index (testimonial.name)}
						<CarouselItem class="pe-4">
							<Card
								class={`rounded-2xl border border-gray-100 bg-white py-0 shadow-xl transition-opacity duration-300 ${
									index === currentIndex ? 'opacity-100' : 'opacity-70'
								}`}
							>
								<CardContent class="p-8">
									<div class="mb-4 flex text-sm text-yellow-400">
										{#each { length: testimonial.rating } as _, starIndex (starIndex)}
											<StarIcon class="size-4 fill-current" />
										{/each}
									</div>
									<p class="mb-6 text-lg italic text-gray-700">
										"{testimonial.quote}"
									</p>
									<div class="flex items-center gap-4">
										<img
											alt={testimonial.name}
											class="h-12 w-12 rounded-full object-cover"
											src={testimonial.avatar}
										/>
										<div>
											<h4 class="text-sm font-bold text-gray-900">
												{testimonial.name}
											</h4>
											<p class="text-xs text-gray-500">{testimonial.role}</p>
										</div>
									</div>
								</CardContent>
							</Card>
						</CarouselItem>
					{/each}
				</CarouselContent>
			</Carousel>
		</SectionReveal>
	</div>
</section>


