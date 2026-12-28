<script lang="ts">
	import AdSlotPlaceholder from '#lib/components/AdSlotPlaceholder.svelte';

	const GITHUB_REPO_URL = 'https://github.com/konarie1990/character-dice-roller';
	const FULLSCREEN_APP_URL = '/epic-dice-roller-app';

	interface DiceDistributionRow {
		total: number;
		ways: number;
		percent: string;
		label?: string;
	}

	const TWO_D6_DISTRIBUTION: DiceDistributionRow[] = [
		{ total: 2, ways: 1, percent: '2.8%', label: 'Snake Eyes' },
		{ total: 3, ways: 2, percent: '5.6%' },
		{ total: 4, ways: 3, percent: '8.3%' },
		{ total: 5, ways: 4, percent: '11.1%' },
		{ total: 6, ways: 5, percent: '13.9%' },
		{ total: 7, ways: 6, percent: '16.7%', label: 'Peak (Most Common)' },
		{ total: 8, ways: 5, percent: '13.9%' },
		{ total: 9, ways: 4, percent: '11.1%' },
		{ total: 10, ways: 3, percent: '8.3%' },
		{ total: 11, ways: 2, percent: '5.6%' },
		{ total: 12, ways: 1, percent: '2.8%', label: 'Boxcars' }
	];

	const ARTICLE_LINKS = [
		{ id: 'how-it-was-made', label: '01. How Beastforge Dice Was Made' },
		{ id: 'history-of-dice', label: '02. 5,000-Year History of Dice' },
		{ id: 'math-facts-about-dice', label: '03. The Math Behind 2D6' },
		{ id: 'physics-vs-rng', label: '04. 3D Physics vs. Pure RNG' }
	];
</script>

<svelte:head>
	<title>Epic Dice Roller: Beastforge 3D Arena | Ron Hajewski</title>
	<meta
		name="description"
		content="Interactive 3D physics dice roller featuring animated beast warrior throws, synthesized anime hero soundtracks, plus deep-dive articles on dice engineering, history, and 2D6 math."
	/>
</svelte:head>

<main class="min-h-screen w-full bg-[#1a1b26] px-4 py-10 text-[#c0caf5] md:py-16">
	<div class="mx-auto flex w-full max-w-5xl flex-col gap-8">
		<!-- 1. Page Title -->
		<section class="nes-container is-dark with-title bg-[#1a1b26] p-6 text-[#c0caf5] md:p-8">
			<p class="title bg-[#1a1b26] text-[#7aa2f7]">PROJECT CASE STUDY</p>
			<div class="flex flex-wrap items-center justify-between gap-3">
				<h1 class="text-lg leading-relaxed text-[#7aa2f7] md:text-2xl">
					Epic Dice Roller: Beastforge 3D Arena
				</h1>
				<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2.5 py-1 text-[10px] text-[#e0af68]">
					INTERACTIVE 3D APP
				</span>
			</div>
			<p class="mt-3 text-xs leading-relaxed text-[#c0caf5]">
				An anime-inspired heroic 2D6 dice arena combining animated beast warrior throw cutscenes,
				bespoke Web Audio synthesizer themes, and a real-time Three.js + Cannon-es 3D physics stage.
			</p>
		</section>

		<!-- 2. Interactive Hero App (character-dice-roller) -->
		<section aria-label="Interactive 3D Dice Roller Hero" class="project-stack flex flex-col gap-6">
			<div class="flex w-full flex-col overflow-hidden border-4 border-[#c0caf5] bg-[#090B11] shadow-2xl">
				<div class="flex flex-wrap items-center justify-between gap-2 border-b-4 border-[#16161e] bg-[#0f172a] px-4 py-3">
					<div class="flex items-center gap-2">
						<span aria-hidden="true" class="inline-block h-3 w-3 rounded-full bg-[#f7768e]"></span>
						<span aria-hidden="true" class="inline-block h-3 w-3 rounded-full bg-[#e0af68]"></span>
						<span aria-hidden="true" class="inline-block h-3 w-3 rounded-full bg-[#9ece6a]"></span>
						<span class="ml-2 font-mono text-[11px] text-[#7aa2f7]">beastforge-dice-arena.app</span>
					</div>
					<a
						href={FULLSCREEN_APP_URL}
						target="_blank"
						rel="noopener noreferrer"
						class="font-mono text-[11px] text-[#7dcfff] hover:underline"
					>
						Open Fullscreen &UpperRightArrow;
					</a>
				</div>
				<iframe
					src={FULLSCREEN_APP_URL}
					title="Beastforge Dice — Heroic 3D Dice Arena"
					allow="autoplay; fullscreen"
					class="h-[620px] w-full border-0 bg-[#090B11] sm:h-[680px] md:h-[740px]"
				></iframe>
			</div>

			<!-- 3. Project Architecture Overview & Action Bar -->
			<div class="nes-container is-dark flex flex-col justify-between gap-6 bg-[#1a1b26] p-6 text-[#c0caf5]">
				<div class="flex flex-col gap-4 text-xs leading-loose text-[#c0caf5]">
					<p>
						<span class="nes-text is-warning">Beastforge Dice</span> turns a simple tabletop utility
						into a visceral 3D interactive showcase. Choose from five elemental beast warriors—Tiger,
						Goose, Fox, Bear, or Elephant—trigger an animated throw cutscene, and watch real-time
						<span class="nes-text is-primary">Three.js + Cannon-es</span> 2D6 dice collide inside an
						octagonal stone battle arena.
					</p>

					<p>
						Engineered using <span class="nes-text is-primary">AI-accelerated rapid prototyping</span>,
						the app blends frame-accurate video-to-WebGL match-cuts, instanced arena geometry, and a
						zero-asset <span class="nes-text is-success">Web Audio API soundtrack synthesizer</span>.
						It demonstrates how modern web graphics and AI workflows act as a
						<span class="nes-text is-success">business and creative accelerator</span>—turning high-engagement
						utility pages into memorable, monetizable web destinations.
					</p>
				</div>

				<!-- 4. Action Bar -->
				<div class="mt-2 flex flex-row flex-wrap items-center gap-4 border-t-4 border-[#16161e] pt-4">
					<a
						href={FULLSCREEN_APP_URL}
						target="_blank"
						rel="noopener noreferrer"
						class="nes-btn is-primary tokyo-action-btn text-xs"
					>
						Open Fullscreen Arena &UpperRightArrow;
					</a>
					<a
						href={GITHUB_REPO_URL}
						target="_blank"
						rel="noopener noreferrer"
						class="nes-btn tokyo-secondary-btn text-xs"
					>
						View GitHub Repo
					</a>
					<a href="/projects" class="nes-btn tokyo-secondary-btn text-xs">
						&larr; Back to Projects
					</a>
				</div>
			</div>
		</section>

		<!-- Monetization Slot 1: Top Leaderboard AdSense Placeholder -->
		<AdSlotPlaceholder
			slotId="1001"
			format="leaderboard"
			label="Google AdSense Leaderboard Placeholder — Above Articles"
		/>

		<!-- 5. Editorial & Blog Articles Section -->
		<section aria-labelledby="articles-heading" class="flex flex-col gap-8">
			<div class="nes-container is-dark with-title bg-[#1a1b26] p-6 text-[#c0caf5] md:p-8">
				<p class="title bg-[#1a1b26] text-[#bb9af7]">FIELD NOTES &amp; BLOG</p>
				<h2 id="articles-heading" class="text-base leading-relaxed text-[#7aa2f7] md:text-xl">
					Dice Engineering, History &amp; Probability Math
				</h2>
				<p class="mt-2 text-xs leading-relaxed text-[#c0caf5]/90">
					Explore how the 3D dice arena was engineered, the 5,000-year history of rolling fate, and
					the probability curves powering every 2D6 throw.
				</p>

				<nav aria-label="Article quick links" class="mt-5 flex flex-wrap gap-3">
					{#each ARTICLE_LINKS as item (item.id)}
						<a
							href={`#${item.id}`}
							class="border-2 border-[#414868] bg-[#16161e] px-3 py-2 text-[10px] text-[#7dcfff] no-underline transition-colors hover:border-[#bb9af7] hover:text-[#bb9af7]"
						>
							{item.label}
						</a>
					{/each}
				</nav>
			</div>

			<!-- Article 1: How the App Was Made -->
			<article
				id="how-it-was-made"
				class="blog-article nes-container is-dark bg-[#16161e] p-6 text-[#c0caf5] md:p-8"
			>
				<header class="mb-5 border-b-4 border-[#24283b] pb-4">
					<div class="mb-3 flex flex-wrap items-center gap-2">
						<span class="border-2 border-[#7aa2f7] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#7aa2f7]">
							DEV LOG / ARCHITECTURE
						</span>
						<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#e0af68]">
							PLACEHOLDER ARTICLE
						</span>
						<span class="text-[10px] text-[#c0caf5]/60">5 MIN READ</span>
					</div>
					<h3 class="text-sm leading-relaxed text-[#e0af68] md:text-base">
						How Beastforge Dice Was Made: 3D Physics, Anime Cutscenes &amp; Zero-Latency Match-Cuts
					</h3>
				</header>

				<div class="flex flex-col gap-4 text-xs leading-loose text-[#c0caf5]">
					<p>
						Most browser dice rollers settle for a flat number swap or a CSS spin. For
						<span class="nes-text is-primary">Beastforge Dice</span>, the goal was to build an
						arcade-grade tabletop moment directly inside the browser without sacrificing responsiveness
						on mobile or desktop GPUs.
					</p>

					<p>
						The secret behind the seamless transition from each beast warrior's throw animation into
						the live 3D arena is a <span class="nes-text is-warning">340ms background pre-launch</span>.
						A <code>requestAnimationFrame</code> monitor tracks each MP4 cutscene down to the exact
						climax frame (<code>cutAtSec</code>). One third of a second before the visual cut, the
						Cannon-es physics world launches the 2D6 behind the video layer so the WebGL pipeline is
						already warm and the dice slam into the octagonal stone floor on Frame 1.
					</p>

					<p>
						To keep frame rates locked at 60fps, the 32 static pieces of the octagonal arena (walls,
						emissive trim bars, stone pillars, and corner crystals) are consolidated into just four
						<code>THREE.InstancedMesh</code> draw calls—cutting arena draw overhead by
						<span class="nes-text is-success">87%</span>. Meanwhile, all five character soundtracks
						(from Tiger's 142 BPM synth-rock shred to Bear's 114 BPM war-drum anthem) are synthesized
						live with the native <span class="nes-text is-primary">Web Audio API</span>, requiring
						zero audio file downloads.
					</p>

					<details class="mt-2 border-2 border-[#414868] bg-[#1a1b26] p-4">
						<summary class="cursor-pointer text-[11px] text-[#7dcfff]">
							Expand Placeholder Technical Notes &amp; Planned Deep-Dive Sections
						</summary>
						<ul class="mt-3 list-disc space-y-2 pl-5 text-[11px] leading-relaxed text-[#c0caf5]/85">
							<li>
								<strong>Canvas-Generated Die Faces:</strong> Procedural 2D canvas textures with
								specular pip glints and hero-themed accent colors cached per character.
							</li>
							<li>
								<strong>Quaternion Face Reading:</strong> Dot-product comparison against world-up
								vectors once linear and angular velocities settle below threshold.
							</li>
							<li>
								<strong>Software WebGL Guard:</strong> Automatic fallback detection for headless or
								software renderers (disabling expensive shadow maps while keeping smooth gameplay).
							</li>
						</ul>
					</details>
				</div>
			</article>

			<!-- Article 2: History of Dice -->
			<article
				id="history-of-dice"
				class="blog-article nes-container is-dark bg-[#16161e] p-6 text-[#c0caf5] md:p-8"
			>
				<header class="mb-5 border-b-4 border-[#24283b] pb-4">
					<div class="mb-3 flex flex-wrap items-center gap-2">
						<span class="border-2 border-[#bb9af7] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#bb9af7]">
							DICE HISTORY
						</span>
						<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#e0af68]">
							PLACEHOLDER ARTICLE
						</span>
						<span class="text-[10px] text-[#c0caf5]/60">4 MIN READ</span>
					</div>
					<h3 class="text-sm leading-relaxed text-[#e0af68] md:text-base">
						5,000 Years of Rolling Fate: From Mesopotamian Knucklebones to Polyhedral Arenas
					</h3>
				</header>

				<div class="flex flex-col gap-4 text-xs leading-loose text-[#c0caf5]">
					<p>
						Long before casinos, tabletop RPGs, or 3D physics engines, humans cast
						<span class="nes-text is-primary">astragali</span>—the four-sided ankle bones of sheep
						and goats—both for divination and for games of chance. Because knucklebones were not
						perfectly symmetrical, early players intuitively tracked weighted probabilities thousands
						of years before formal statistics existed.
					</p>

					<p>
						Archaeologists unearthed some of the oldest known six-sided dice alongside a backgammon-like
						board at <span class="nes-text is-success">Shahr-e Sukhteh (the Burnt City)</span> in
						southeastern Iran, dating to roughly 2800–2500 BCE, as well as tetrahedral pyramid dice
						from the <span class="nes-text is-warning">Royal Game of Ur</span> in ancient Mesopotamia.
						By the Roman Empire, cubical <em>tesserae</em> were so ubiquitous that Julius Caesar
						immortalized them while crossing the Rubicon: <em>"Alea iacta est"</em>—the die is cast.
					</p>

					<p>
						Fast-forward to the 1970s: tabletop wargaming and fantasy role-playing popularized the
						Platonic solids (d4, d6, d8, d12, d20) alongside the d10, turning dice from pure gambling
						tools into storytelling engines. Today, digital 3D rollers carry that 5,000-year ritual
						onto every screen in our pockets.
					</p>
				</div>
			</article>

			<!-- Monetization Slot 2: Mid-Article In-Feed Google AdSense Placeholder -->
			<AdSlotPlaceholder
				slotId="1002"
				format="rectangle"
				label="Google AdSense In-Article Placeholder — Mid-Feed Monetization"
			/>

			<!-- Article 3: Math Facts About Dice -->
			<article
				id="math-facts-about-dice"
				class="blog-article nes-container is-dark bg-[#16161e] p-6 text-[#c0caf5] md:p-8"
			>
				<header class="mb-5 border-b-4 border-[#24283b] pb-4">
					<div class="mb-3 flex flex-wrap items-center gap-2">
						<span class="border-2 border-[#9ece6a] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#9ece6a]">
							PROBABILITY &amp; MATH
						</span>
						<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#e0af68]">
							PLACEHOLDER ARTICLE
						</span>
						<span class="text-[10px] text-[#c0caf5]/60">6 MIN READ</span>
					</div>
					<h3 class="text-sm leading-relaxed text-[#e0af68] md:text-base">
						The Math Behind 2D6: Bell Curves, Expected Value &amp; Why 7 Rules the Table
					</h3>
				</header>

				<div class="flex flex-col gap-4 text-xs leading-loose text-[#c0caf5]">
					<p>
						Roll a single six-sided die (1D6) and every face from 1 to 6 has a flat
						<span class="nes-text is-primary">16.67%</span> chance. Add a second die (2D6) and the
						flat line transforms into a sharp triangular bell curve across
						<span class="nes-text is-warning">36 equally likely ordered outcomes</span>.
					</p>

					<ul class="list-disc space-y-2 pl-5">
						<li>
							<strong class="text-[#9ece6a]">Why 7 Wins:</strong> Six different pairs sum to 7
							(1+6, 2+5, 3+4, 4+3, 5+2, 6+1), giving it a <code>6/36 = 16.67%</code> probability and
							making 7 the exact expected value (<code>3.5 + 3.5</code>).
						</li>
						<li>
							<strong class="text-[#f7768e]">Snake Eyes &amp; Boxcars:</strong> Rolling a 2 (1+1) or
							a 12 (6+6) each happens only <code>1/36 = 2.78%</code> of the time—six times rarer than
							a 7.
						</li>
						<li>
							<strong class="text-[#7dcfff]">Doubles Odds:</strong> Any matching pair (1-1 through
							6-6) occurs in exactly <code>6/36 = 16.67%</code> of throws (1 in 6 rolls).
						</li>
						<li>
							<strong class="text-[#bb9af7]">The Rule of Seven:</strong> On standard Western dice,
							opposite faces always add up to 7 (1 opposite 6, 2 opposite 5, 3 opposite 4) to help
							balance carved-pip mass across axes.
						</li>
					</ul>

					<!-- Native CSS/HTML 2D6 Probability Distribution Chart -->
					<figure class="mt-2 border-4 border-[#24283b] bg-[#1a1b26] p-4 md:p-5">
						<figcaption class="mb-4 text-[11px] text-[#7aa2f7]">
							2D6 Probability Distribution (Out of 36 Possible Combinations)
						</figcaption>
						<div class="flex flex-col gap-2">
							{#each TWO_D6_DISTRIBUTION as row (row.total)}
								<div class="grid grid-cols-[2.25rem_1fr_4.5rem] items-center gap-3 text-[10px]">
									<span class="text-right text-[#e0af68]">{row.total}</span>
									<div class="h-4 w-full bg-[#16161e] p-0.5">
										<div
											class="h-full transition-all"
											style={`width: ${(row.ways / 6) * 100}%; background-color: ${
												row.total === 7
													? '#9ece6a'
													: row.total === 2 || row.total === 12
														? '#f7768e'
														: '#7aa2f7'
											};`}
										></div>
									</div>
									<span class="text-[#c0caf5]/85">{row.ways}/36 ({row.percent})</span>
								</div>
							{/each}
						</div>
					</figure>
				</div>
			</article>

			<!-- Article 4: Physics Simulation vs Pure RNG -->
			<article
				id="physics-vs-rng"
				class="blog-article nes-container is-dark bg-[#16161e] p-6 text-[#c0caf5] md:p-8"
			>
				<header class="mb-5 border-b-4 border-[#24283b] pb-4">
					<div class="mb-3 flex flex-wrap items-center gap-2">
						<span class="border-2 border-[#7dcfff] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#7dcfff]">
							GAME ENGINEERING
						</span>
						<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#e0af68]">
							PLACEHOLDER ARTICLE
						</span>
						<span class="text-[10px] text-[#c0caf5]/60">4 MIN READ</span>
					</div>
					<h3 class="text-sm leading-relaxed text-[#e0af68] md:text-base">
						Newtonian Physics vs. Math.random(): Why 3D Rigid-Body Dice Feel Fairer
					</h3>
				</header>

				<div class="flex flex-col gap-4 text-xs leading-loose text-[#c0caf5]">
					<p>
						Ask any tabletop gamer about an instant digital dice roller and you will hear the same
						suspicion: <em>"This RNG feels streaky."</em> Humans are wired to expect physical causality—seeing
						a die tumble, strike an arena wall, clip its twin mid-air, and settle naturally builds
						psychological trust in the outcome.
					</p>

					<p>
						In <span class="nes-text is-primary">Beastforge Dice</span>, no face value is pre-selected.
						Instead, each throw seeds randomized starting Euler rotations, launch velocities, and high-energy
						angular torques into a <span class="nes-text is-success">Cannon-es rigid-body simulation</span>
						running at a fixed 60Hz timestep. Once friction and wall bounces bleed off kinetic energy,
						the arena reads whichever face normal aligns closest to world-up—delivering genuine
						chaotic physics rather than a rigged animation.
					</p>
				</div>
			</article>
		</section>

		<!-- Monetization Slot 3: Bottom Multiplex Google AdSense Placeholder -->
		<AdSlotPlaceholder
			slotId="1003"
			format="multiplex"
			label="Google AdSense Footer / Multiplex Placeholder — Below Articles"
		/>
	</div>
</main>

<style>
	:global(.nes-container.is-dark),
	:global(.nes-container.is-dark::after),
	:global(.nes-container.is-dark.with-title > .title) {
		background-color: #1a1b26;
		color: #c0caf5;
	}

	.project-stack {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	/* Defer off-screen rendering for below-the-fold blog articles while preserving scroll stability */
	.blog-article {
		content-visibility: auto;
		contain-intrinsic-block-size: auto 24rem;
	}

	:global(.nes-btn.is-primary.tokyo-action-btn) {
		background-color: #7aa2f7;
		color: #16161e;
	}

	:global(.nes-btn.is-primary.tokyo-action-btn:hover) {
		background-color: #bb9af7;
		color: #16161e;
	}

	:global(.nes-btn.is-primary.tokyo-action-btn::after) {
		box-shadow: inset -4px -4px #4d6db5;
	}

	:global(.nes-btn.tokyo-secondary-btn) {
		background-color: #24283b;
		color: #c0caf5;
	}

	:global(.nes-btn.tokyo-secondary-btn:hover) {
		background-color: #414868;
		color: #ffffff;
	}

	:global(.nes-btn.tokyo-secondary-btn::after) {
		box-shadow: inset -4px -4px #1a1b26;
	}
</style>
