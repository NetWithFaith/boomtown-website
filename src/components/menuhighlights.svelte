
<script>
	let activeMenu = $state('Food');
	let activeCategory = $state('All');
	let search = $state('');

	const foodItems = [
		{ name: 'Omelette', price: 21000, category: 'Breakfast' },
		{ name: 'All Out English Breakfast', price: 25000, category: 'Breakfast' },
		{ name: 'Sausage Breakfast Scrambled Eggs', price: 15000, category: 'Breakfast' },
		{ name: 'Halloumi Wrap', price: 12000, category: 'Breakfast' },
		{ name: 'Labneh Wrap', price: 9500, category: 'Breakfast' },
		{ name: 'Fried Plantain and Yam with Egg Sauce', price: 12000, category: 'Breakfast' },
		{ name: 'Zaatar Mankouche', price: 9500, category: 'Breakfast' },
		{ name: 'Cheese Mankouche', price: 11000, category: 'Breakfast' },
		{ name: 'Four Cheese Mankouche', price: 14000, category: 'Breakfast' },
		{ name: 'Zaatar and Cheese Mankouche', price: 12000, category: 'Breakfast' },
		{ name: 'Egg and Beef Mankouche', price: 14000, category: 'Breakfast' },
		{ name: 'Cheese and Turkey Mankouche', price: 14000, category: 'Breakfast' },
		{ name: 'Cheese and Sujuk Mankouche', price: 14000, category: 'Breakfast' },
		{ name: 'Pancake Platter', price: 23000, category: 'Breakfast' },
		{ name: 'Chocolate Pancake', price: 15000, category: 'Breakfast' },

		{ name: 'Tabalyit Chicken Taouk Sandwich', price: 13000, category: 'Sandwiches' },
		{ name: 'Tabalyit Crispy Chicken Wrap', price: 15000, category: 'Sandwiches' },
		{ name: 'Beef Shawarma Sandwich', price: 8000, category: 'Sandwiches' },
		{ name: 'Chicken Shawarma Sandwich', price: 6500, category: 'Sandwiches' },
		{ name: 'Tabalyit Mexican Sandwich', price: 14000, category: 'Sandwiches' },
		{ name: 'Tabalyit Fransisco Sandwich', price: 14000, category: 'Sandwiches' },
		{ name: 'Tabalyit Quesadilla Sandwich', price: 14000, category: 'Sandwiches' },
		{ name: 'Tabalyit Philadelphia Sandwich', price: 14000, category: 'Sandwiches' },
		{ name: 'Tabalyit Fish Sandwich', price: 16000, category: 'Sandwiches' },
		{ name: 'Tabalyit Chicken Sandwich', price: 13000, category: 'Sandwiches' },
		{ name: 'Tabalyit Roasted Beef Sandwich', price: 15000, category: 'Sandwiches' },
		{ name: 'Tabalyit Sujouq Sandwich', price: 14000, category: 'Sandwiches' },
		{ name: 'Tabalyit Chicken Sap Sandwich', price: 14000, category: 'Sandwiches' },

		{ name: 'Mushroom Burger', price: 16000, category: 'Burgers' },
		{ name: 'Chicken Schnitzel Burger', price: 14000, category: 'Burgers' },
		{ name: 'BoomTown Burger', price: 18000, category: 'Burgers' },
		{ name: 'Zinger Burger', price: 17000, category: 'Burgers' },
		{ name: 'Cheese Burger', price: 15500, category: 'Burgers' },
		{ name: 'Classic Chicken Burger', price: 14000, category: 'Burgers' },
		{ name: 'Tornado Chilli Beef Burger', price: 16000, category: 'Burgers' },
		{ name: 'Mozzarella Burger', price: 18000, category: 'Burgers' },
		{ name: 'Mexican Burger', price: 15000, category: 'Burgers' },
		{ name: 'Wahala Burger', price: 22000, category: 'Burgers' },

		{ name: 'Capricciosa Pizza', price: 19000, category: 'Pizza' },
		{ name: 'Margarita Pizza', price: 15000, category: 'Pizza' },
		{ name: 'Hawaiian Pizza', price: 19000, category: 'Pizza' },
		{ name: 'Vegetarian Pizza', price: 18500, category: 'Pizza' },
		{ name: 'Pepperoni Pizza', price: 19000, category: 'Pizza' },
		{ name: 'BoomTown Special Pizza', price: 24000, category: 'Pizza' },
		{ name: 'BBQ Chicken Pizza', price: 19000, category: 'Pizza' },
		{ name: 'Seafood Pizza', price: 29000, category: 'Pizza' },
		{ name: 'Suya Pizza', price: 19000, category: 'Pizza' },

		{ name: 'Singapore Noodles with Fish Sauce', price: 29000, category: 'Main Course' },
		{ name: 'Singapore Noodles with Prawns', price: 35000, category: 'Main Course' },
		{ name: 'Crispy Chicken', price: 21000, category: 'Main Course' },
		{ name: 'Tenderloin Steak', price: 35000, category: 'Main Course' },
		{ name: 'Fish and Chips', price: 29000, category: 'Main Course' },
		{ name: 'Chicken Escalope', price: 21000, category: 'Main Course' },
		{ name: 'Chicken Parmigiana', price: 21000, category: 'Main Course' },
		{ name: 'Mediterranean Chicken', price: 22000, category: 'Main Course' },
		{ name: 'Okra Sauce', price: 29500, category: 'Main Course' },
		{ name: 'White Forest Rice', price: 33000, category: 'Main Course' },
		{ name: 'Seafood Paella Rice', price: 37000, category: 'Main Course' },
		{ name: 'Yam Porridge', price: 16500, category: 'Main Course' },
		{ name: 'Plantain Porridge', price: 13800, category: 'Main Course' },
		{ name: 'Chicken Stroganoff', price: 22000, category: 'Main Course' },
		{ name: 'Beef Stroganoff', price: 25000, category: 'Main Course' },
		{ name: 'Curry Prawns', price: 35000, category: 'Main Course' },
		{ name: 'Chicken Curry', price: 22000, category: 'Main Course' },
		{ name: 'Chicken Shawarma Platter', price: 18000, category: 'Main Course' },
		{ name: 'Beef Shawarma Platter', price: 21000, category: 'Main Course' },

		{ name: 'White Rice', price: 7500, category: 'Rice' },
		{ name: 'Special Fried Rice', price: 13000, category: 'Rice' },
		{ name: 'Special Jollof Rice', price: 11000, category: 'Rice' },
		{ name: 'Special Coconut Rice', price: 12000, category: 'Rice' },
		{ name: 'Special Chinese Rice', price: 12000, category: 'Rice' },
		{ name: 'Special Smoked Rice', price: 13000, category: 'Rice' },
		{ name: 'Native Rice', price: 15000, category: 'Rice' },

		{ name: 'Peppered Chicken', price: 15000, category: 'Protein' },
		{ name: 'Peppered Turkey', price: 17000, category: 'Protein' },
		{ name: 'Peppered Beef', price: 15000, category: 'Protein' },
		{ name: 'Peppered Croaker', price: 19000, category: 'Protein' },
		{ name: 'Peppered Catfish', price: 17000, category: 'Protein' },
		{ name: 'Peppered Cow Tail', price: 17000, category: 'Protein' },
		{ name: 'Peppered Cow Leg', price: 15000, category: 'Protein' },
		{ name: 'Peppered Goat Meat', price: 15000, category: 'Protein' },
		{ name: 'Peppered Snail', price: 14000, category: 'Protein' },
		{ name: 'Peppered Red Snapper', price: 24000, category: 'Protein' },
		{ name: 'Peppered Prawns', price: 32000, category: 'Protein' },

		{ name: 'BBQ Cat Fish', price: 23000, category: 'Grills' },
		{ name: 'BBQ Croaker Fish', price: 24500, category: 'Grills' },
		{ name: 'Mixed Grill', price: 30000, category: 'Grills' },
		{ name: 'BBQ Full Chicken', price: 28000, category: 'Grills' },
		{ name: 'BBQ Half Chicken', price: 18000, category: 'Grills' },
		{ name: 'Grilled Prawns (4 PCS)', price: 35000, category: 'Grills' },
		{ name: 'Mashed Potato', price: 35000, category: 'Grills' },

		{ name: 'Edikang Ikong Soup', price: 16000, category: 'Soups' },
		{ name: 'Seafood Okro', price: 28000, category: 'Soups' },
		{ name: 'Fisherman Soup', price: 32000, category: 'Soups' },
		{ name: 'Native Soup', price: 28000, category: 'Soups' },
		{ name: 'Banga Soup', price: 16000, category: 'Soups' },
		{ name: 'Vegetable Soup', price: 16000, category: 'Soups' },
		{ name: 'Ogbono Soup', price: 16000, category: 'Soups' },
		{ name: 'White Soup', price: 16000, category: 'Soups' },
		{ name: 'Oha Soup', price: 28000, category: 'Soups' },

		{ name: 'Spaghetti Bolognese', price: 17000, category: 'Pasta' },
		{ name: 'Lasagne Bolognese', price: 20000, category: 'Pasta' },
		{ name: 'Spaghetti Alla Groove', price: 16000, category: 'Pasta' },
		{ name: 'Seafood Pasta', price: 32000, category: 'Pasta' },
		{ name: 'Chicken Alfredo', price: 16500, category: 'Pasta' },
		{ name: 'Penne Arabiata', price: 14000, category: 'Pasta' },
		{ name: 'Fettuccine Carbonara', price: 19000, category: 'Pasta' },

		{ name: 'Cheese Cake', price: 16000, category: 'Desserts' },
		{ name: 'Slice Cake', price: 6000, category: 'Desserts' },
		{ name: 'Crepe The Classic', price: 9500, category: 'Desserts' },
		{ name: 'Strawberry Crepe', price: 11500, category: 'Desserts' },
		{ name: 'Chocolate Pancake', price: 15000, category: 'Desserts' },

		{ name: 'Oriental Shrimp Avocado Salad', price: 17000, category: 'Salads' },
		{ name: 'Fattoush', price: 9000, category: 'Salads' },
		{ name: 'Greek Salad', price: 10500, category: 'Salads' },
		{ name: 'Caesar Salad', price: 10500, category: 'Salads' },
		{ name: 'Chicken Avocado Salad', price: 13000, category: 'Salads' },
		{ name: 'Mexican Salad', price: 13000, category: 'Salads' },
		{ name: 'Chef Salad', price: 15000, category: 'Salads' },
		{ name: 'Tabouli Salad', price: 11000, category: 'Salads' },
		{ name: 'Tuna Salad', price: 12000, category: 'Salads' },

		{ name: 'BoomTown Special Platter', price: 70000, category: 'Platters' },
		{ name: 'Seafood Platter', price: 85000, category: 'Platters' },
		{ name: 'Platter', price: 60000, category: 'Platters' },
		{ name: 'Suya Platter', price: 45000, category: 'Platters' }
	];

	const drinksItems = [
		{ name: 'Lebanese Coffee', price: 6000, category: 'Hot Drinks' },
		{ name: 'Single Espresso', price: 3000, category: 'Hot Drinks' },
		{ name: 'Double Espresso', price: 4500, category: 'Hot Drinks' },
		{ name: 'Caffe Latte', price: 6000, category: 'Hot Drinks' },
		{ name: 'Caramel Latte', price: 6000, category: 'Hot Drinks' },
		{ name: 'Chai Latte', price: 6000, category: 'Hot Drinks' },
		{ name: 'Iced Coffee', price: 6000, category: 'Hot Drinks' },
		{ name: 'Iced Tea', price: 6000, category: 'Hot Drinks' },
		{ name: 'Caffe Mocha', price: 6000, category: 'Hot Drinks' },
		{ name: 'Frappuccino', price: 6000, category: 'Hot Drinks' },
		{ name: 'Cappuccino', price: 6000, category: 'Hot Drinks' },
		{ name: 'Hot Chocolate', price: 6000, category: 'Hot Drinks' },
		{ name: 'Americano', price: 5000, category: 'Hot Drinks' },
		{ name: 'Tea Selection', price: 4500, category: 'Hot Drinks' },
		{ name: 'Arabian Tea', price: 10000, category: 'Hot Drinks' },
		{ name: 'Fresh Ginger Tea with Herbs', price: 10000, category: 'Hot Drinks' },

		{ name: 'Soft Drinks', price: 2000, category: 'Cold Drinks' },
		{ name: 'Water Bottle', price: 1500, category: 'Cold Drinks' },
		{ name: 'Milk Shake', price: 8000, category: 'Cold Drinks' },
		{ name: 'Oreo Milk Shake', price: 10500, category: 'Cold Drinks' },
		{ name: 'Fresh Juice', price: 8500, category: 'Cold Drinks' },
		{ name: 'Chapman', price: 4500, category: 'Cold Drinks' },
		{ name: 'Power Horse', price: 4500, category: 'Cold Drinks' },
		{ name: 'Red Bull', price: 5500, category: 'Cold Drinks' },
		{ name: 'Black Bullet', price: 6500, category: 'Cold Drinks' },
		{ name: 'Blue Bullet', price: 5500, category: 'Cold Drinks' },
		{ name: 'Monster', price: 5500, category: 'Cold Drinks' },
		{ name: 'Odogwu Bitter', price: 4000, category: 'Cold Drinks' },
		{ name: 'Malta Guinness', price: 4500, category: 'Cold Drinks' },
		{ name: 'Fayrouz', price: 4500, category: 'Cold Drinks' },
		{ name: 'Pack of Juice', price: 10000, category: 'Cold Drinks' },
		{ name: 'Cranberry Juice', price: 19500, category: 'Cold Drinks' },

		{ name: 'Virgin Pina Colada', price: 9000, category: 'Mocktails' },
		{ name: 'Virgin Jamaica', price: 9000, category: 'Mocktails' },
		{ name: 'Sweet Sunrise', price: 9000, category: 'Mocktails' },
		{ name: 'BoomTown Special', price: 10500, category: 'Mocktails' },
		{ name: 'Virgin Mojito', price: 9500, category: 'Mocktails' },
		{ name: 'Citrus Banana', price: 9500, category: 'Mocktails' },
		{ name: 'Chocolate Banana', price: 9500, category: 'Mocktails' },

		{ name: 'Pina Colada', price: 11000, category: 'Cocktails' },
		{ name: 'Margarita', price: 11000, category: 'Cocktails' },
		{ name: 'Long Island', price: 12500, category: 'Cocktails' },
		{ name: 'Motherfucker', price: 12500, category: 'Cocktails' },
		{ name: 'Whiskey Sour', price: 11000, category: 'Cocktails' },
		{ name: 'Sex on the Beach', price: 11000, category: 'Cocktails' },
		{ name: 'Gin Basil', price: 11000, category: 'Cocktails' },
		{ name: 'African Zombie', price: 12500, category: 'Cocktails' },
		{ name: 'Tropical Punch', price: 11000, category: 'Cocktails' },
		{ name: 'Mojito', price: 11000, category: 'Cocktails' },
		{ name: 'Moscow Mule', price: 11000, category: 'Cocktails' },
		{ name: 'Tequila Sunrise', price: 11000, category: 'Cocktails' },
		{ name: 'Dry Martini', price: 11000, category: 'Cocktails' },
		{ name: 'Tokyo Ice Tea', price: 12500, category: 'Cocktails' },
		{ name: 'Daiquiri', price: 12500, category: 'Cocktails' },

		{ name: 'Two Apples', price: 8000, category: 'Shisha' },
		{ name: 'Mint & Lemon', price: 8000, category: 'Shisha' },
		{ name: 'Grapes & Mint', price: 8000, category: 'Shisha' }
	];

	const items = $derived(activeMenu === 'Food' ? foodItems : drinksItems);
	const categories = $derived(['All', ...new Set(items.map((item) => item.category))]);

	const visibleItems = $derived(
		items.filter((item) => {
			const matchesCategory = activeCategory === 'All' || item.category === activeCategory;
			const matchesSearch = item.name.toLowerCase().includes(search.trim().toLowerCase());
			return matchesCategory && matchesSearch;
		})
	);

	function changeMenu(menu) {
		activeMenu = menu;
		activeCategory = 'All';
		search = '';
	}

	function formatPrice(price) {
		return `₦${price.toLocaleString('en-NG')}`;
	}
</script>

<section id="menu" aria-labelledby="menu-heading" class="bg-ivory py-20 sm:py-24 lg:py-32">
	<div class="mx-auto max-w-7xl px-5 sm:px-8 lg:px-16">
		<div class="mb-12 text-center">
			<p class="mb-5 text-xs font-semibold uppercase tracking-[0.25em] text-terracotta">
				Freshly prepared, thoughtfully served
			</p>
			<h2 id="menu-heading" class="font-serif text-4xl font-semibold tracking-tight text-brown sm:text-5xl lg:text-6xl">
				Explore our <span class="font-normal italic text-terracotta">menu.</span>
			</h2>
			<p class="mx-auto mt-5 max-w-xl text-sm leading-relaxed text-charcoal/65 sm:text-base">
				From satisfying meals to refreshing drinks, find something you'll love at BoomTown.
			</p>
		</div>

		<div class="mx-auto max-w-3xl">
			<div class="mb-8 flex justify-center gap-3">
				<button
					type="button"
					onclick={() => changeMenu('Food')}
					aria-pressed={activeMenu === 'Food'}
					class:!bg-terracotta={activeMenu === 'Food'}
					class:!text-ivory={activeMenu === 'Food'}
					class="min-h-12 rounded-full border border-brown/20 px-9 text-sm font-semibold text-brown transition hover:bg-cream"
				>
					Food menu
				</button>
				<button
					type="button"
					onclick={() => changeMenu('Drinks')}
					aria-pressed={activeMenu === 'Drinks'}
					class:!bg-terracotta={activeMenu === 'Drinks'}
					class:!text-ivory={activeMenu === 'Drinks'}
					class="min-h-12 rounded-full border border-brown/20 px-9 text-sm font-semibold text-brown transition hover:bg-cream"
				>
					Drinks menu
				</button>
			</div>

			<div class="mb-6">
				<label for="menu-search" class="sr-only">Search the menu</label>
				<div class="flex items-center gap-3 rounded-full border border-brown/15 bg-white px-5 py-3 focus-within:border-terracotta">
					<svg aria-hidden="true" viewBox="0 0 24 24" class="h-5 w-5 shrink-0 text-brown/50" fill="none" stroke="currentColor" stroke-width="1.8">
						<circle cx="11" cy="11" r="7" />
						<path d="m16 16 4 4" />
					</svg>
					<input
						id="menu-search"
						bind:value={search}
						type="search"
						placeholder="Search for a meal or drink..."
						class="w-full bg-transparent text-sm text-charcoal outline-none placeholder:text-charcoal/40"
					/>
				</div>
			</div>

			<div class="mb-8 flex gap-2 overflow-x-auto pb-3">
				{#each categories as category (category)}
					<button
						type="button"
						onclick={() => (activeCategory = category)}
						aria-pressed={activeCategory === category}
						class:bg-brown={activeCategory === category}
						class:text-ivory={activeCategory === category}
						class="shrink-0 rounded-full border border-brown/15 px-5 py-2 text-xs font-medium text-brown transition hover:bg-cream"
					>
						{category}
					</button>
				{/each}
			</div>

			<div class="mb-5 flex items-center justify-between border-b border-brown/15 pb-4">
				<h3 class="font-serif text-2xl font-semibold text-brown">
					{activeMenu === 'Food' ? 'Food selection' : 'Drinks selection'}
				</h3>
				<span class="text-xs text-charcoal/50">{visibleItems.length} items</span>
			</div>

			{#if visibleItems.length > 0}
				<div class="grid gap-x-10 sm:grid-cols-2">
					{#each visibleItems as item}
						<article class="flex min-w-0 items-start justify-between gap-3 border-b border-brown/10 py-5">
							<div class="min-w-0">
								<p class="font-medium leading-snug text-brown">{item.name}</p>
								<p class="mt-1 text-[11px] uppercase tracking-[0.14em] text-brown/45">{item.category}</p>
							</div>
							<p class="shrink-0 text-sm font-semibold tabular-nums text-terracotta">
								{formatPrice(item.price)}
							</p>
						</article>
					{/each}
				</div>
			{:else}
				<div class="py-16 text-center">
					<p class="font-serif text-xl text-brown">No matching items found.</p>
					<p class="mt-2 text-sm text-charcoal/60">Try another search or select a different category.</p>
					<button type="button" onclick={() => { search = ''; activeCategory = 'All'; }} class="mt-5 text-sm font-semibold text-terracotta underline underline-offset-4">
						Clear filters
					</button>
				</div>
			{/if}
		</div>

		<p class="mt-12 text-center text-xs leading-relaxed text-charcoal/50">
			Prices are shown in Nigerian Naira (₦). Please contact BoomTown to confirm current prices and availability.
		</p>
	</div>
</section>
