<script lang="ts">
	import ArrowUpRightIcon from '@lucide/svelte/icons/arrow-up-right';
	import GithubIcon from '@lucide/svelte/icons/github';
	import LinkedinIcon from '@lucide/svelte/icons/linkedin';
	import MailIcon from '@lucide/svelte/icons/mail';
	import SectionReveal from '$lib/components/SectionReveal.svelte';
	import { Button } from '$lib/components/ui/button/index.js';

	const currentYear = new Date().getFullYear();
</script>

<footer class="mt-20 overflow-hidden rounded-t-[3rem] bg-background-dark px-6 pt-20 pb-10 text-white">
	<div class="mx-auto max-w-7xl">
		<div class="mb-20 grid grid-cols-1 gap-16 lg:grid-cols-2">
			<SectionReveal>
				<h2 class="mb-8 text-5xl leading-tight font-bold">Plan the Next Upgrade with Our Team</h2>
				<Button
					href="/"
					class="inline-flex items-center gap-2 rounded-full bg-white px-8 py-3 font-bold text-black transition-colors hover:bg-gray-200"
				>
					Schedule Discovery <ArrowUpRightIcon class="size-4" />
				</Button>
			</SectionReveal>
			<SectionReveal delay={120} class="grid grid-cols-2 gap-8 md:grid-cols-3">
				<div>
					<h4 class="mb-4 text-sm font-bold tracking-wider text-gray-400 uppercase">Company</h4>
					<ul class="space-y-3 text-sm text-gray-300">
						<li><a class="transition-colors hover:text-primary" href="/">Who We Are</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">How We Work</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">Case Results</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">Careers</a></li>
					</ul>
				</div>
				<div>
					<h4 class="mb-4 text-sm font-bold tracking-wider text-gray-400 uppercase">Navigation</h4>
					<ul class="space-y-3 text-sm text-gray-300">
						<li><a class="transition-colors hover:text-primary" href="/">Home</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">Services</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">About</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">Projects</a></li>
						<li><a class="transition-colors hover:text-primary" href="/">Blog</a></li>
					</ul>
				</div>
				<div>
					<h4 class="mb-4 text-sm font-bold tracking-wider text-gray-400 uppercase">Follow</h4>
					<div class="flex gap-4">
						<Button
							href="https://github.com/akwancakra"
							variant="outline"
							size="icon"
							aria-label="GitHub"
							class="h-10 w-10 rounded-full border-gray-600 bg-transparent text-white transition-all hover:border-primary hover:bg-primary"
						>
							<GithubIcon class="size-4" />
						</Button>
						<Button
							href="https://www.linkedin.com/in/akwan-cakra-tajimalela"
							variant="outline"
							size="icon"
							aria-label="LinkedIn"
							class="h-10 w-10 rounded-full border-gray-600 bg-transparent text-white transition-all hover:border-primary hover:bg-primary"
						>
							<LinkedinIcon class="size-4" />
						</Button>
						<Button
							href="mailto:wanprojects20@gmail.com"
							variant="outline"
							size="icon"
							aria-label="Email"
							class="h-10 w-10 rounded-full border-gray-600 bg-transparent text-white transition-all hover:border-primary hover:bg-primary"
						>
							<MailIcon class="size-4" />
						</Button>
					</div>
				</div>
			</SectionReveal>
		</div>
		<SectionReveal
			delay={180}
			class="relative flex h-32 w-full items-end justify-between overflow-hidden border-t border-gray-800 pt-8 md:h-48"
		>
			<span class="text-[12vw] leading-none font-extrabold tracking-tighter whitespace-nowrap opacity-100">
				Steelion
			</span>
			<div class="mb-4 flex items-center gap-6 text-xs whitespace-nowrap text-gray-500 md:mb-8">
				<span>© {currentYear} Steelion. All rights reserved.</span>
			</div>
		</SectionReveal>
	</div>
</footer>


