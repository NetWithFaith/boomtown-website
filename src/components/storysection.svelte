
<script>
	import Photo from './photo.svelte';
</script>

<section
	aria-labelledby="story-heading"
	class="on-dark relative overflow-hidden bg-olive py-24 text-ivory sm:py-28 lg:py-36"
>
	<div class="mx-auto grid max-w-7xl items-center gap-14 px-6 sm:px-10 lg:grid-cols-2 lg:gap-24 lg:px-16">

		<!-- Chocolate milkshake photograph -->
		
<figure class="relative">
	<div class="mx-auto aspect-[1/3] w-full max-w-[320px] overflow-hidden bg-olive">
		<Photo
			src="/images/boomtown-chocolate-milkshake.jpg"
			alt="A chocolate milkshake topped with whipped cream, chocolate sauce and an Oreo cookie."
			fit="contain"
		/>
	</div>

	<figcaption class="mt-5 flex items-center gap-3 text-xs uppercase tracking-[0.2em] text-ivory/55">
		<span class="h-px w-9 bg-gold"></span>
		A little sweetness goes a long way.
	</figcaption>
</figure>

		<!-- Editorial story -->
		<div class="max-w-xl">
			<p class="mb-6 flex items-center gap-3 text-xs font-semibold uppercase tracking-[0.25em] text-[#D6B77A]">
				<span class="h-px w-9 bg-[#D6B77A]"></span>
				A sweeter kind of moment
			</p>

			<h2
				id="story-heading"
				class="font-serif text-4xl leading-[1.15] font-semibold tracking-tight sm:text-5xl lg:text-6xl"
			>
				Save room for
				<span class="block font-normal italic text-[#D6B77A]">something sweet.</span>
			</h2>

			<p class="mt-7 max-w-md text-base leading-relaxed text-ivory/75 sm:text-lg">
				Some cravings deserve a moment of their own.
			</p>

			<div class="my-9 space-y-5 border-l border-gold/60 pl-6 font-serif text-xl leading-relaxed text-ivory/90 sm:text-2xl">
				<p>Rich chocolate in every sip.</p>
				<p>A swirl of cream and a little crunch.</p>
				<p>The kind of treat you wish would last longer.</p>
			</div>

			<p class="max-w-md font-serif text-xl italic leading-relaxed text-[#D6B77A] sm:text-2xl">
				Because every good moment deserves a sweet ending.
			</p>
		</div>
	</div>
</section>
