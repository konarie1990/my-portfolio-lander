<script lang="ts">
	type AdFormat = 'leaderboard' | 'rectangle' | 'multiplex';

	let {
		slotId = '0000000000',
		format = 'leaderboard',
		label = 'Sponsored Display Slot'
	}: {
		slotId?: string;
		format?: AdFormat;
		label?: string;
	} = $props();

	const formatMeta: Record<AdFormat, { dims: string; minHeightClass: string; maxWidthClass: string }> = {
		leaderboard: {
			dims: '728 x 90 / 320 x 100 Responsive',
			minHeightClass: 'min-h-[100px] md:min-h-[110px]',
			maxWidthClass: 'max-w-full'
		},
		rectangle: {
			dims: '336 x 280 / Responsive In-Article',
			minHeightClass: 'min-h-[250px] md:min-h-[280px]',
			maxWidthClass: 'max-w-full'
		},
		multiplex: {
			dims: 'Responsive Multiplex / Display Unit',
			minHeightClass: 'min-h-[130px] md:min-h-[150px]',
			maxWidthClass: 'max-w-full'
		}
	};

	const meta = $derived(formatMeta[format]);
</script>

<!--
	Google AdSense Drop-In Placeholder
	Replace inner placeholder block with:
	<ins
		class="adsbygoogle"
		style="display:block"
		data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
		data-ad-slot="{slotId}"
		data-ad-format="auto"
		data-full-width-responsive="true"
	></ins>
-->
<aside
	aria-label={`Advertisement: ${label}`}
	data-ad-placeholder="true"
	data-ad-slot={slotId}
	data-ad-format={format}
	class={`ad-slot-shell mx-auto flex w-full flex-col items-center justify-center gap-2 border-4 border-dashed border-[#414868] bg-[#16161e] px-4 py-5 text-center ${meta.minHeightClass} ${meta.maxWidthClass}`}
>
	<div class="flex flex-wrap items-center justify-center gap-2">
		<span class="border-2 border-[#e0af68] bg-[#1a1b26] px-2 py-0.5 text-[10px] text-[#e0af68]">
			ADVERTISEMENT
		</span>
		<span class="text-[10px] text-[#7aa2f7]">
			GOOGLE ADSENSE SLOT #{slotId}
		</span>
	</div>

	<p class="m-0 text-[10px] leading-relaxed text-[#c0caf5]/80 md:text-xs">
		{label}
	</p>

	<p class="m-0 text-[9px] text-[#c0caf5]/50">
		Reserved Layout Space ({meta.dims}) &bull; Zero-CLS Container
	</p>
</aside>

<style>
	.ad-slot-shell {
		contain: layout style;
	}
</style>
