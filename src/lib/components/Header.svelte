<script lang="ts">
	let mobileMenuOpen = $state(false);
</script>

<header class="bg-stone-50">
	<nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-4 lg:px-8">
		<a href="/" aria-label="Homepage" class="flex items-center gap-2.5">
			<img src="/images/logo.png" alt="" class="size-7 rounded-lg" />
			<span class="text-base font-semibold text-stone-900 sm:text-sm">Strive Planner</span>
		</a>

		<div class="flex items-center gap-6 max-lg:hidden">
			<a href="/features" class="text-sm font-normal text-stone-500 hover:text-stone-900"
				>Features</a
			>
			<a href="/for-whom" class="text-sm font-normal text-stone-500 hover:text-stone-900"
				>For Whom</a
			>
			<a href="/about" class="text-sm font-normal text-stone-500 hover:text-stone-900">About</a>
			<a href="/testimonials" class="text-sm font-normal text-stone-500 hover:text-stone-900"
				>Testimonials</a
			>
			<a href="/faq" class="text-sm font-normal text-stone-500 hover:text-stone-900">FAQ</a>
		</div>

		<div class="max-lg:hidden">
			<a
				href="https://apps.apple.com/app/apple-store/id6472100413?pt=127673313&ct=pmgforrms&mt=8"
				class="relative rounded-xl bg-amber-700 px-3 py-2 text-sm font-medium text-white hover:bg-amber-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-amber-700"
			>
				Download App
				<span
					class="pointer-fine:hidden absolute left-1/2 top-1/2 size-[max(100%,3rem)] -translate-1/2"
					aria-hidden="true"
				></span>
			</a>
		</div>

		<button
			type="button"
			class="relative lg:hidden"
			aria-label="Open menu"
			onclick={() => (mobileMenuOpen = !mobileMenuOpen)}
		>
			<svg class="size-6 fill-stone-900" viewBox="0 0 24 24">
				<path
					fill-rule="evenodd"
					d="M3 6.75A.75.75 0 0 1 3.75 6h16.5a.75.75 0 0 1 0 1.5H3.75A.75.75 0 0 1 3 6.75ZM3 12a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75A.75.75 0 0 1 3 12Zm0 5.25a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1-.75-.75Z"
					clip-rule="evenodd"
				/>
			</svg>
			<span
				class="pointer-fine:hidden absolute left-1/2 top-1/2 size-[max(100%,3rem)] -translate-1/2"
				aria-hidden="true"
			></span>
		</button>
	</nav>

	{#if mobileMenuOpen}
		<div class="lg:hidden">
			<div class="border-t border-stone-950/5 px-6 py-4">
				<div class="flex flex-col gap-4">
					<a
						href="/features"
						class="text-base font-normal text-stone-600 hover:text-stone-900"
						onclick={() => (mobileMenuOpen = false)}>Features</a
					>
					<a
						href="/for-whom"
						class="text-base font-normal text-stone-600 hover:text-stone-900"
						onclick={() => (mobileMenuOpen = false)}>For Whom</a
					>
					<a
						href="/about"
						class="text-base font-normal text-stone-600 hover:text-stone-900"
						onclick={() => (mobileMenuOpen = false)}>About</a
					>
					<a
						href="/testimonials"
						class="text-base font-normal text-stone-600 hover:text-stone-900"
						onclick={() => (mobileMenuOpen = false)}>Testimonials</a
					>
					<a
						href="/faq"
						class="text-base font-normal text-stone-600 hover:text-stone-900"
						onclick={() => (mobileMenuOpen = false)}>FAQ</a
					>
					<a
						href="https://apps.apple.com/app/apple-store/id6472100413?pt=127673313&ct=pmgforrms&mt=8"
						class="mt-2 rounded-xl bg-amber-700 px-3 py-2.5 text-center text-base font-medium text-white hover:bg-amber-800"
						onclick={() => (mobileMenuOpen = false)}
					>
						Download App
					</a>
				</div>
			</div>
		</div>
	{/if}
</header>
