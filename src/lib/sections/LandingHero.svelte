<script lang="ts">
	import ArrowUpRightIcon from '@lucide/svelte/icons/arrow-up-right';
	import CirclePlayIcon from '@lucide/svelte/icons/circle-play';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Badge } from '$lib/components/ui/badge/index.js';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Input } from '$lib/components/ui/input/index.js';
</script>

<header
	class="relative mx-auto flex h-[90vh] min-h-[700px] w-full max-w-[98%] items-center overflow-hidden rounded-b-[3rem]"
>
	<div class="absolute inset-0 z-0">
		<img
			alt="Industrial worker inspecting machinery"
			class="h-full w-full object-cover"
			src="https://lh3.googleusercontent.com/aida-public/AB6AXuBB_0i2Of7MdWRj-VNBQPe_23WuNiGbFRf0ezeJzyJFUJcx_n4ZLw0RLLnaunA51aCyDxCRTtHm31dwEdz2wWlkfZwH0zZmvqAB-3mPqMNMZB_vyfypgdf1VotGFvfE0AvXHYNVfDAV-eYiLCf5VuuPdz_hR9L_Do0cC7u-fcphpaIs2qgMXKOJHzo0eU8sGU9O1xreXLNT1UQ3xIKOpguVOSw42dRsEjtgXLTt-O4JBUmOKPe1y_Fa7InQSX3jFMYJhvcyhfOSNzst"
		/>
		<div class="absolute inset-0 bg-gradient-to-r from-black/80 via-black/50 to-transparent"></div>
	</div>
	<div
		class="relative z-10 mx-auto grid w-full max-w-7xl grid-cols-1 items-end gap-12 px-6 pb-20 lg:grid-cols-2"
	>
		<SectionReveal class="max-w-2xl">
			<Badge
				variant="outline"
				class="mb-6 inline-flex items-center gap-2 rounded-full border-white/30 bg-white/20 px-4 py-1.5 text-white backdrop-blur-sm"
			>
				<span class="text-xs font-semibold text-white">Engineering Slots Open - Q2</span>
				<a class="text-xs text-white underline" href="/">View timeline →</a>
			</Badge>
			<h1 class="mb-6 text-5xl leading-tight font-bold text-white md:text-7xl">
				Industrial <br />
				Performance
			</h1>
			<p class="mb-8 max-w-lg text-lg text-gray-300">
				From line redesign to automation rollout, we build production systems that cut delays,
				stabilize output, and scale with confidence.
			</p>
			<div class="flex w-full max-w-md items-center rounded-full bg-white p-1 pl-6 shadow-lg">
				<Input
					class="flex-grow border-0 bg-transparent text-sm font-semibold text-gray-800 shadow-none outline-none ring-0 placeholder-gray-500 focus:border-0 focus:shadow-none focus:outline-none focus:ring-0 focus-visible:border-0 focus-visible:shadow-none focus-visible:outline-none focus-visible:ring-0"
					placeholder="BOOK A STRATEGY CALL"
					type="text"
				/>
				<Button
					aria-label="Submit quote request"
					size="icon"
					class="rounded-full bg-primary p-3 text-white transition-colors hover:bg-primary/90"
					type="button"
				>
					<ArrowUpRightIcon class="size-5" />
				</Button>
			</div>
		</SectionReveal>
		<SectionReveal delay={120} class="relative hidden h-full flex-col items-end justify-end lg:flex">
			<div
				class="flex max-w-xs items-center gap-4 rounded-2xl border border-white/20 bg-white/10 p-2 backdrop-blur-md"
			>
				<div class="relative h-16 w-16 flex-shrink-0 overflow-hidden rounded-xl">
					<img
						alt="Factory machinery"
						class="h-full w-full object-cover"
						src="https://lh3.googleusercontent.com/aida-public/AB6AXuCWoNdL19e0pgbW6MgwOA00ncm-tCxExF1PgPKx2jaEZduPFkboiAUd3ftD9WaBHrifuF-eWPmIN0IgqOeiQ29ZbU01tX8L9k2BVhqHDImfGM1cNrpyOAkFmsMuzur3b4UZ_SdKbL6RHa3TBVeAPG0Dq5hfjg2KyzT6NZDNcaqmrBIWJLUQNoVNHb8v9fT8U66yk6OpryA07DVLz2EA9K1AzryRKgqCUGgBfQ6kXc2Vnd8mnBgmb9wtC-_kd6f-D1aT5XfEIR7oFGjl"
					/>
					<div class="absolute inset-0 flex items-center justify-center bg-black/30">
						<CirclePlayIcon class="size-4 text-white" />
					</div>
				</div>
				<div>
					<span class="block text-lg font-bold text-white"
						>/01<span class="text-sm font-normal text-white/60">06</span></span
					>
					<p class="mt-1 text-xs text-gray-300">
						See how a retrofit program reduced unplanned downtime by 31%.
					</p>
				</div>
			</div>
		</SectionReveal>
	</div>
</header>

