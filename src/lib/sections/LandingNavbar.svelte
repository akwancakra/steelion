<script lang="ts">
	import FactoryIcon from '@lucide/svelte/icons/factory';
	import MenuIcon from '@lucide/svelte/icons/menu';
	import SearchIcon from '@lucide/svelte/icons/search';
	import XIcon from '@lucide/svelte/icons/x';
	import { browser } from '$app/environment';
	import { onDestroy, onMount, tick } from 'svelte';
	import { Button } from '$lib/components/ui/button/index.js';
	import {
		NavigationMenuItem,
		NavigationMenuLink,
		NavigationMenuList,
		NavigationMenuRoot
	} from '$lib/components/ui/navigation-menu/index.js';

	const navItems = [
		{ label: 'Capabilities', href: '/' },
		{ label: 'Industries', href: '/' },
		{ label: 'Insights', href: '/' },
		{ label: 'Contact', href: '/' }
	];

	const SCROLL_THRESHOLD = 16;
	const SCROLL_DELTA = 4;

	let isScrolled = $state(false);
	let isNavbarVisible = $state(true);
	let isMobileMenuOpen = $state(false);
	let isSearchActive = $state(false);
	let searchQuery = $state('');
	let lastScrollY = 0;
	let searchInputEl = $state<HTMLInputElement | null>(null);

	const closeMobileMenu = () => {
		isMobileMenuOpen = false;
	};

	const deactivateSearch = () => {
		isSearchActive = false;
		searchQuery = '';
	};

	const activateSearch = async () => {
		isSearchActive = true;
		await tick();
		searchInputEl?.focus();
	};

	const handleScroll = () => {
		const currentScrollY = window.scrollY;
		const delta = currentScrollY - lastScrollY;

		isScrolled = currentScrollY > SCROLL_THRESHOLD;

		if (currentScrollY <= SCROLL_THRESHOLD) {
			isNavbarVisible = true;
			lastScrollY = currentScrollY;
			return;
		}

		if (Math.abs(delta) < SCROLL_DELTA) {
			return;
		}

		isNavbarVisible = delta < 0;
		lastScrollY = currentScrollY;
	};

	const handleResize = () => {
		if (window.innerWidth >= 1024) {
			closeMobileMenu();
			return;
		}

		deactivateSearch();
	};

	const handleKeydown = (event: KeyboardEvent) => {
		if (event.key === 'Escape') {
			closeMobileMenu();
			deactivateSearch();
			searchInputEl?.blur();
		}
	};

	onMount(() => {
		if (!browser) {
			return;
		}

		lastScrollY = window.scrollY;
		handleScroll();
		window.addEventListener('scroll', handleScroll, { passive: true });
		window.addEventListener('resize', handleResize);
		window.addEventListener('keydown', handleKeydown);
	});

	onDestroy(() => {
		if (!browser) {
			return;
		}

		window.removeEventListener('scroll', handleScroll);
		window.removeEventListener('resize', handleResize);
		window.removeEventListener('keydown', handleKeydown);
	});
</script>

<nav
	class={`fixed inset-x-0 top-0 z-50 px-4 py-4 transition-all duration-300 sm:px-6 ${isNavbarVisible ? 'translate-y-0' : '-translate-y-full'}`}
>
	<div
		class={`mx-auto max-w-7xl rounded-2xl border transition-all duration-300 ${
			isScrolled || isMobileMenuOpen
				? 'border-white/15 bg-slate-900/35 shadow-lg backdrop-blur-md'
				: 'border-transparent bg-transparent shadow-none backdrop-blur-none'
		}`}
	>
		<div class="flex items-center justify-between px-4 py-3 sm:px-6">
			<div class="flex items-center gap-2">
				<FactoryIcon class="size-5 text-white" />
				<span class="text-xl font-bold tracking-wide text-white">Steelion</span>
			</div>
			<NavigationMenuRoot
				viewport={false}
				class="hidden rounded-full border border-white/20 bg-white/10 px-6 py-2.5 backdrop-blur-md lg:flex"
			>
				<NavigationMenuList class="gap-8">
					{#each navItems as item}
						<NavigationMenuItem>
							<NavigationMenuLink
								href={item.href}
								class="rounded-none bg-transparent p-0 text-sm text-white hover:bg-transparent hover:text-primary focus:bg-transparent focus:text-primary data-[active=true]:bg-transparent"
							>
								{item.label}
							</NavigationMenuLink>
						</NavigationMenuItem>
					{/each}
				</NavigationMenuList>
			</NavigationMenuRoot>
			<div class="flex items-center gap-3 sm:gap-4">
				<div
					class={`hidden items-center overflow-hidden rounded-full border border-white/20 bg-white/10 py-2 backdrop-blur-md transition-all duration-300 lg:flex ${
						isSearchActive ? 'w-52 px-3' : 'w-28 px-4'
					}`}
					role="button"
					tabindex="0"
					aria-label="Activate search"
					onclick={() => {
						void activateSearch();
					}}
					onkeydown={(event) => {
						if (event.key === 'Enter' || event.key === ' ') {
							event.preventDefault();
							void activateSearch();
						}
					}}
				>
					<SearchIcon class="size-4 text-white" />
					{#if isSearchActive}
						<input
							bind:this={searchInputEl}
							bind:value={searchQuery}
							placeholder="Search"
							class="ml-2 w-full bg-transparent text-sm text-white outline-none placeholder:text-white/65"
							onblur={deactivateSearch}
							onkeydown={(event) => {
								if (event.key === 'Escape') {
									deactivateSearch();
								}
							}}
						/>
					{:else}
						<span class="ml-2 text-sm text-white">Search</span>
					{/if}
				</div>
				<Button
					variant="ghost"
					size="icon"
					aria-label={isMobileMenuOpen ? 'Close navigation menu' : 'Open navigation menu'}
					class="inline-flex rounded-full border border-white/20 bg-white/10 p-2 text-white backdrop-blur-md hover:bg-white/15 lg:hidden"
					type="button"
					onclick={() => {
						isMobileMenuOpen = !isMobileMenuOpen;
					}}
				>
					{#if isMobileMenuOpen}
						<XIcon class="size-5 text-white" />
					{:else}
						<MenuIcon class="size-5 text-white" />
					{/if}
				</Button>
			</div>
		</div>
		{#if isMobileMenuOpen}
			<div class="border-t border-white/15 px-4 py-3 sm:px-6 lg:hidden">
				<NavigationMenuRoot viewport={false} class="w-full max-w-none items-start justify-start">
					<NavigationMenuList class="w-full flex-col items-start gap-2">
						{#each navItems as item}
							<NavigationMenuItem class="w-full">
								<NavigationMenuLink
									href={item.href}
									class="w-full rounded-md px-3 py-2 text-base text-white hover:bg-white/10 hover:text-primary focus:bg-white/10 focus:text-primary"
									onclick={closeMobileMenu}
								>
									{item.label}
								</NavigationMenuLink>
							</NavigationMenuItem>
						{/each}
					</NavigationMenuList>
				</NavigationMenuRoot>
			</div>
		{/if}
	</div>
</nav>

