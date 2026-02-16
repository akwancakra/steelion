<script lang="ts">
	import GlobeIcon from '@lucide/svelte/icons/globe';
	import ShieldCheckIcon from '@lucide/svelte/icons/shield-check';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Button } from '$lib/components/ui/button/index.js';
	import { Card, CardContent } from '$lib/components/ui/card/index.js';
</script>

<section class="mx-auto max-w-7xl px-6 py-20">
	<div class="grid grid-cols-1 items-center gap-16 lg:grid-cols-2">
		<SectionReveal>
			<div class="mb-6 flex h-10 w-10 items-center justify-center rounded-full bg-surface-light">
				<GlobeIcon class="size-5 text-gray-400" />
			</div>
			<h2 class="mb-6 text-4xl font-bold text-gray-900">
				Multi-Site Delivery.<br />Single Execution Standard.
			</h2>
			<p class="mb-8 leading-relaxed text-gray-500">
				Regional teams execute with one operating playbook, so every facility gets the same quality,
				reporting rhythm, and performance discipline.
			</p>
			<div class="mb-10 grid grid-cols-2 gap-6">
				<Card class="rounded-xl border-0 bg-surface-light py-0 shadow-none">
					<CardContent class="p-6">
						<GlobeIcon class="mb-3 size-6 text-primary" />
						<h4 class="mb-1 text-lg font-bold text-gray-900">Regional Delivery Pods</h4>
						<p class="text-xs text-gray-500">Execution teams active across 5 operating regions.</p>
					</CardContent>
				</Card>
				<Card class="rounded-xl border-0 bg-surface-light py-0 shadow-none">
					<CardContent class="p-6">
						<ShieldCheckIcon class="mb-3 size-6 text-blue-500" />
						<h4 class="mb-1 text-lg font-bold text-gray-900">Unified Quality Gate</h4>
						<p class="text-xs text-gray-500">Consistent approval criteria for every rollout milestone.</p>
					</CardContent>
				</Card>
			</div>
			<div class="flex gap-4">
				<Button
					class="rounded-full bg-primary px-8 py-3 font-semibold text-white shadow-lg shadow-primary/30 transition-colors hover:bg-primary/90"
					type="button"
				>
					Explore Coverage
				</Button>
				<Button
					variant="outline"
					class="rounded-full border border-gray-300 px-8 py-3 font-semibold text-gray-900 transition-colors hover:bg-gray-100"
					type="button"
				>
					View Delivery Model
				</Button>
			</div>
		</SectionReveal>
		<SectionReveal delay={120} class="relative">
			<div class="h-[500px] w-full overflow-hidden rounded-2xl bg-gray-200">
				<img
					alt="Global logistics dashboard"
					class="h-full w-full object-cover grayscale opacity-80 mix-blend-multiply"
					src="https://lh3.googleusercontent.com/aida-public/AB6AXuAWZWOmHcLoeYhNRJ4lv9bF4WwPhsGLREfZQumYrJvQBHDfMgLFNLZLy2YUMu2qFPAS8_P5A1PJKyaObGq-bdgsk_guARMukRLw2aIBJv58GVo5ncSUmOHP8FKaYMbUsIbANc3ME6c1VZJDBeLRIJMdwMNLFDSX_FR0KeqQHaIdFg-Tbc0W7Na4LyEwcgEDC6REMMuapQtLmCWoltrA0Bt5FqFD5JKbxi1CBPRml8BfxDXkLgTTtrL3LsavkCxEeWIpqYZNfXB8nlMu"
				/>
			</div>
			<div class="absolute -bottom-6 left-6 right-6 flex gap-4 overflow-x-auto pb-6 md:pb-0">
				<Card
					class="min-w-[150px] flex-1 rounded-xl border border-gray-100 bg-white py-0 shadow-xl"
				>
					<CardContent class="p-4">
						<div class="mb-2 h-2 w-8 rounded-full bg-blue-500"></div>
						<div class="text-2xl font-bold text-gray-900">64</div>
						<div class="text-xs text-gray-500">Active Programs</div>
					</CardContent>
				</Card>
				<Card
					class="min-w-[150px] flex-1 rounded-xl border border-gray-100 bg-white py-0 shadow-xl"
				>
					<CardContent class="p-4">
						<div class="mb-2 h-2 w-8 rounded-full bg-green-500"></div>
						<div class="text-2xl font-bold text-gray-900">97%</div>
						<div class="text-xs text-gray-500">Milestone Adherence</div>
					</CardContent>
				</Card>
				<Card
					class="min-w-[150px] flex-1 rounded-xl border border-gray-100 bg-white py-0 shadow-xl"
				>
					<CardContent class="p-4">
						<div class="mb-2 h-2 w-8 rounded-full bg-primary"></div>
						<div class="text-2xl font-bold text-gray-900">12h</div>
						<div class="text-xs text-gray-500">Issue Response SLA</div>
					</CardContent>
				</Card>
			</div>
		</SectionReveal>
	</div>
</section>

