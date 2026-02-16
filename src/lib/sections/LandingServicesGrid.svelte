<script lang="ts">
	import BadgeCheckIcon from '@lucide/svelte/icons/badge-check';
	import FileTextIcon from '@lucide/svelte/icons/file-text';
	import GaugeIcon from '@lucide/svelte/icons/gauge';
	import GemIcon from '@lucide/svelte/icons/gem';
	import HandshakeIcon from '@lucide/svelte/icons/handshake';
	import ZapIcon from '@lucide/svelte/icons/zap';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { MagicCard } from '$lib/components/ui/magic-card/index.js';

	const serviceIcons = {
		bolt: ZapIcon,
		diamond: GemIcon,
		request_quote: FileTextIcon,
		speed: GaugeIcon,
		verified: BadgeCheckIcon,
		handshake: HandshakeIcon
	} as const;

	type Service = {
		icon: keyof typeof serviceIcons;
		title: string;
		description: string;
		featured: boolean;
	};

	const services: Service[] = [
		{
			icon: 'bolt',
			title: 'Program Governance',
			description: 'Clear decision cadence, milestones, and risk control from kickoff to handover.',
			featured: false
		},
		{
			icon: 'diamond',
			title: 'Systems Engineering',
			description: 'Production lines are designed around reliability, maintainability, and output goals.',
			featured: true
		},
		{
			icon: 'request_quote',
			title: 'Business Case Modeling',
			description: 'We quantify ROI, payback windows, and capacity scenarios before major investment.',
			featured: false
		},
		{
			icon: 'speed',
			title: 'Execution Velocity',
			description: 'Phased deployment plans keep operations moving while upgrades are delivered.',
			featured: false
		},
		{
			icon: 'verified',
			title: 'Quality Assurance',
			description: 'Commissioning checklists and acceptance tests ensure predictable go-live results.',
			featured: false
		},
		{
			icon: 'handshake',
			title: 'Lifecycle Support',
			description: 'Post-launch optimization and advisory support keep performance trending upward.',
			featured: false
		}
	];
</script>

<section class="mx-4 my-8 rounded-[3rem] bg-surface-light py-20">
	<div class="mx-auto max-w-7xl px-6">
		<SectionReveal class="mb-16 text-center">
			<h2 class="text-3xl font-bold text-gray-900">
				Capabilities for Complex Operations
			</h2>
			<p class="mt-2 text-gray-500">
				We combine industrial engineering, automation, and delivery discipline in one execution model.
			</p>
		</SectionReveal>
		<div class="grid grid-cols-1 gap-6 md:grid-cols-3">
			{#each services as service, index}
				<SectionReveal delay={80 + index * 70}>
					<MagicCard
						gradientColor="#466b84"
						gradientOpacity={0.3}
						class="group rounded-2xl border-0 bg-white py-0 text-center transition-all duration-300 hover:-translate-y-1 hover:shadow-xl"
					>
						<div class="p-8">
							<div
								class="mx-auto mb-6 flex h-12 w-12 items-center justify-center rounded-full bg-primary/10 text-primary transition-transform duration-300 group-hover:scale-110"
							>
								<svelte:component this={serviceIcons[service.icon]} class="size-5" />
							</div>
							<h3 class="mb-2 text-lg font-bold text-gray-900">
								{service.title}
							</h3>
							<p class="text-xs leading-relaxed text-gray-500">
								{service.description}
							</p>
						</div>
					</MagicCard>
				</SectionReveal>
			{/each}
		</div>
	</div>
</section>
