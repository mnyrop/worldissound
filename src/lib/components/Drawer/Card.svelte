<script>
	let {
		item,
		cardTitle = '',
		isPlaying = false,
		isOpen = false,
		zIndex = 0,
		onSelect = () => {}
	} = $props();
</script>

<button
	type="button"
	style={`z-index: ${zIndex};`}
	class={`card-layer peer absolute -top-1 right-0 left-0 mx-auto aspect-362/218 w-[90%] cursor-pointer rounded-sm transition-transform duration-600 ease-in-out ${
		!isPlaying
			? 'group-hover:-translate-y-5.5 hover:-translate-y-5.5 focus-visible:-translate-y-5.5'
			: ''
	} ${isOpen && !isPlaying ? '-translate-y-4.5' : ''} ${isPlaying ? 'card-playing' : ''}`}
	aria-label={`Open details for ${item.label}`}
	onclick={() => {
		onSelect(item);
	}}
>
	<div class="relative h-full w-full overflow-hidden rounded-sm bg-[#f3e6cf]">
		<div
			class="absolute inset-0 bg-[linear-gradient(90deg,transparent_0,transparent_11%,rgba(239,68,68,0.35)_11%,rgba(239,68,68,0.35)_11.7%,transparent_11.7%),repeating-linear-gradient(180deg,transparent_0,transparent_27px,rgba(59,130,246,0.25)_28px)]"
		></div>
		<div class="relative ml-[12%] flex h-full w-[84%] px-[4%] pt-[7%]">
			<span
				class="block max-w-[80%] truncate font-mono text-[10px] font-bold tracking-wide text-stone-900"
			>
				{cardTitle}
			</span>
		</div>
	</div>
</button>

<style>
	.card-layer {
		transform-origin: left bottom;
	}

	.card-playing {
		transform: translateY(-1.2rem) rotate(4deg);
	}

	.card-layer:hover.card-playing,
	.card-layer:focus-visible.card-playing {
		transform: translateY(-1.375rem) rotate(0deg);
	}
</style>
