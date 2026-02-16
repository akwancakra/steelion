<script lang="ts">
	import CircleMinusIcon from '@lucide/svelte/icons/circle-minus';
	import CirclePlusIcon from '@lucide/svelte/icons/circle-plus';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import {
		Accordion,
		AccordionContent,
		AccordionItem,
		AccordionTrigger
	} from '$lib/components/ui/accordion/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Card, CardContent } from '$lib/components/ui/card/index.js';

	let activeItem = $state<string | undefined>('item-2');
</script>

<section class="relative mx-4 my-8 overflow-hidden rounded-[3rem] bg-background-dark py-20">
	<div class="relative z-10 mx-auto max-w-7xl px-6">
		<div class="grid grid-cols-1 items-start gap-16 lg:grid-cols-2">
			<SectionReveal>
				<span class="mb-4 block text-sm font-bold tracking-wider text-primary uppercase">What We Execute</span>
				<h2 class="mb-12 text-4xl font-bold text-white md:text-5xl">
					Execution Models Built for Real Production Pressure
				</h2>
				<Accordion type="single" bind:value={activeItem}>
					<AccordionItem value="item-1" class="border-t border-gray-700 border-b-0 pt-6">
						<AccordionTrigger
							class="group mb-6 flex w-full cursor-pointer items-center justify-between py-0 text-left hover:no-underline [&>svg]:hidden"
						>
							<div class="flex items-center gap-6">
								<span class={`font-mono text-sm ${activeItem === 'item-1' ? 'text-primary' : 'text-gray-500'}`}
									>01</span
								>
								<h3
									class={`transition-colors ${activeItem === 'item-1' ? 'text-2xl font-semibold text-white' : 'text-xl text-gray-400 group-hover:text-white'}`}
								>
									Line Engineering
								</h3>
							</div>
							{#if activeItem === 'item-1'}
								<CircleMinusIcon class="size-5 text-primary" />
							{:else}
								<CirclePlusIcon class="size-5 text-gray-500 transition-colors group-hover:text-primary" />
							{/if}
						</AccordionTrigger>
						<AccordionContent class="pb-0">
							<div class="pl-12">
								<Card class="mb-6 border-gray-700 bg-card-dark py-0">
									<CardContent class="flex gap-4 p-6">
										<div class="h-24 w-24 flex-shrink-0 overflow-hidden rounded-lg bg-gray-600">
											<img
												alt="Custom manufacturing"
												class="h-full w-full object-cover opacity-80"
												src="/images/expertise-line-engineering.png"
											/>
										</div>
										<div class="flex-1">
											<h4 class="mb-2 font-bold text-white">Engineered for Repeatable Output</h4>
											<p class="mb-3 text-xs text-gray-400">
												We redesign process flow, takt balance, and station logic to stabilize volume.
											</p>
											<Button
												href="/"
												variant="link"
												class="h-auto p-0 text-xs font-bold text-primary hover:text-primary hover:no-underline"
											>
												View Method
											</Button>
										</div>
									</CardContent>
								</Card>
								<ul class="mb-6 space-y-2">
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Constraint Mapping
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Throughput Balancing
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Standard Work Design
									</li>
								</ul>
							</div>
						</AccordionContent>
					</AccordionItem>

					<AccordionItem value="item-2" class="border-t border-gray-700 border-b-0 pt-6">
						<AccordionTrigger
							class="group mb-6 flex w-full cursor-pointer items-center justify-between py-0 text-left hover:no-underline [&>svg]:hidden"
						>
							<div class="flex items-center gap-6">
								<span class={`font-mono text-sm ${activeItem === 'item-2' ? 'text-primary' : 'text-gray-500'}`}
									>02</span
								>
								<h3
									class={`transition-colors ${activeItem === 'item-2' ? 'text-2xl font-semibold text-white' : 'text-xl text-gray-400 group-hover:text-white'}`}
								>
									Automation Architecture
								</h3>
							</div>
							{#if activeItem === 'item-2'}
								<CircleMinusIcon class="size-5 text-primary" />
							{:else}
								<CirclePlusIcon class="size-5 text-gray-500 transition-colors group-hover:text-primary" />
							{/if}
						</AccordionTrigger>
						<AccordionContent class="pb-0">
							<div class="pl-12">
								<Card class="mb-6 border-gray-700 bg-card-dark py-0">
									<CardContent class="flex gap-4 p-6">
										<div class="h-24 w-24 flex-shrink-0 overflow-hidden rounded-lg bg-gray-600">
											<img
												alt="Automation"
												class="h-full w-full object-cover opacity-80"
												src="/images/expertise-automation-architecture.png"
											/>
										</div>
										<div class="flex-1">
											<h4 class="mb-2 font-bold text-white">Controls That Scale with Demand</h4>
											<p class="mb-3 text-xs text-gray-400">
												We connect PLC, MES, and data layers so teams can act on live production signals.
											</p>
											<Button
												href="/"
												variant="link"
												class="h-auto p-0 text-xs font-bold text-primary hover:text-primary hover:no-underline"
											>
												View Method
											</Button>
										</div>
									</CardContent>
								</Card>
								<ul class="mb-6 space-y-2">
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> PLC and SCADA Integration
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Machine Interlock Strategy
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Alerting and Telemetry Design
									</li>
								</ul>
							</div>
						</AccordionContent>
					</AccordionItem>

					<AccordionItem value="item-3" class="border-t border-gray-700 border-b-0 pt-6">
						<AccordionTrigger
							class="group mb-6 flex w-full cursor-pointer items-center justify-between py-0 text-left hover:no-underline [&>svg]:hidden"
						>
							<div class="flex items-center gap-6">
								<span class={`font-mono text-sm ${activeItem === 'item-3' ? 'text-primary' : 'text-gray-500'}`}
									>03</span
								>
								<h3
									class={`transition-colors ${activeItem === 'item-3' ? 'text-2xl font-semibold text-white' : 'text-xl text-gray-400 group-hover:text-white'}`}
								>
									Flow and Fulfillment
								</h3>
							</div>
							{#if activeItem === 'item-3'}
								<CircleMinusIcon class="size-5 text-primary" />
							{:else}
								<CirclePlusIcon class="size-5 text-gray-500 transition-colors group-hover:text-primary" />
							{/if}
						</AccordionTrigger>
						<AccordionContent class="pb-0">
							<div class="pl-12">
								<Card class="mb-6 border-gray-700 bg-card-dark py-0">
									<CardContent class="flex gap-4 p-6">
										<div class="h-24 w-24 flex-shrink-0 overflow-hidden rounded-lg bg-gray-600">
											<img
												alt="Supply chain logistics"
												class="h-full w-full object-cover opacity-80"
												src="/images/expertise-flow-fulfillment.png"
											/>
										</div>
										<div class="flex-1">
											<h4 class="mb-2 font-bold text-white">Movement Designed for Speed and Accuracy</h4>
											<p class="mb-3 text-xs text-gray-400">
												We optimize internal movement and outbound fulfillment for stable service levels.
											</p>
											<Button
												href="/"
												variant="link"
												class="h-auto p-0 text-xs font-bold text-primary hover:text-primary hover:no-underline"
											>
												View Method
											</Button>
										</div>
									</CardContent>
								</Card>
								<ul class="mb-6 space-y-2">
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Slotting and Replenishment Logic
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Internal Transfer Optimization
									</li>
									<li class="flex items-center gap-2 text-sm text-gray-400">
										<span class="h-1.5 w-1.5 rounded-full bg-primary"></span> Dispatch Performance Tracking
									</li>
								</ul>
							</div>
						</AccordionContent>
					</AccordionItem>
				</Accordion>
			</SectionReveal>
			<SectionReveal delay={120} class="relative hidden h-[600px] overflow-hidden rounded-2xl lg:block">
				<img
					alt="Industrial warehouse"
					class="h-full w-full object-cover"
					src="https://lh3.googleusercontent.com/aida-public/AB6AXuDK3WXCNNX1raBF5EGGRqau4p1rTWj-7TrJfrvlb_-APAYvJrkJGCp9cfYOYaT1d0LpK0pua_RyNI6ocWDOiuAnrPnL8tkhHKIjUF76d693cQBQZDfgAhECZCrQjDp0DPb8Jroqw1tWJ4z09VrmzafAY95_oK7ZIZnH9D6YDDI6IrU9TD188_0_xOEpOijI_HmQ-Dvx7B2pn7z3-WSMkMBW4qno7OlZZAoc7nGF7ncdA5XY45w_oQF-3uH4xslzCZiit_PhVBMHo0T1"
				/>
				<div
					class="absolute right-8 bottom-8 max-w-xs rounded-xl border border-white/20 bg-white/10 p-4 backdrop-blur-md"
				>
					<div class="mb-2 flex items-center gap-3">
						<span class="h-3 w-3 animate-pulse rounded-full bg-green-500"></span>
						<span class="text-sm font-bold text-white">Live Performance Feed</span>
					</div>
					<div class="h-1 w-full overflow-hidden rounded-full bg-gray-700">
						<div class="h-full w-3/4 bg-primary"></div>
					</div>
				</div>
			</SectionReveal>
		</div>
	</div>
</section>
