<script>
	import { base } from '$app/paths';

	let {
		item,
		isOpen = false,
		isPlaying = false,
		labelWord = '',
		volume = 0.5,
		zIndex = 0,
		onTogglePlayback = () => {},
		onVolumeChange = () => {}
	} = $props();
</script>

<div
	style={`z-index: ${zIndex}; height: 100%; width: 100%; background-image: url('${base}/drawer.png'); background-size: cover; background-position: center;`}
	class={`relative cursor-pointer rounded-md transition-[background-color,transform] duration-600 ease-in-out peer-hover:translate-y-2.5 peer-focus-visible:translate-y-2.5 hover:translate-y-2.5 ${
		isOpen ? 'translate-y-2.5' : ''
	} ${isPlaying ? 'bg-orange-100' : 'bg-orange-50'}`}
>
	<button
		type="button"
		class="absolute inset-0 z-[9998] cursor-pointer rounded-md"
		aria-label={isPlaying ? `Pause ${item.label}` : `Play ${item.label}`}
		onclick={() => {
			onTogglePlayback(item);
		}}
	></button>

	<span
		aria-hidden="true"
		style="position: absolute; top: 16px; left: 50%; transform: translateX(-50%); z-index: 9999;"
		class="roundedpx-2 pointer-events-none py-1 text-center font-mono text-xs leading-none font-extralight tracking-wide whitespace-nowrap text-black"
	>
		{labelWord}
	</span>

	<div class="absolute right-0 bottom-2.5 left-0 z-[10000] flex justify-center px-2">
		<input
			type="range"
			class="volume-slider h-1.5 w-[70%] cursor-pointer"
			min="0"
			max="1"
			step="0.01"
			value={volume}
			aria-label={`Volume for ${item.label}`}
			onpointerdown={(event) => {
				event.stopPropagation();
			}}
			onclick={(event) => {
				event.stopPropagation();
			}}
			oninput={(event) => {
				onVolumeChange(item, Number(event.currentTarget.value));
			}}
		/>
	</div>
</div>

<style>
	.volume-slider {
		appearance: none;
		-webkit-appearance: none;
		background: transparent;
	}

	.volume-slider::-webkit-slider-runnable-track {
		-webkit-appearance: none;
		height: 6px;
		background: transparent;
		border: 1px solid gray;
		border-radius: 999px;
	}

	.volume-slider::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: 14px;
		height: 14px;
		margin-top: -5px;
		background: transparent;
		border: 2px solid gray;
		border-radius: 999px;
		appearance: none;
	}

	.volume-slider::-moz-range-track {
		height: 6px;
		background: transparent;
		border: 1px solid gray;
		border-radius: 999px;
	}

	.volume-slider::-moz-range-progress {
		height: 6px;
		background: transparent;
		border: 0;
	}

	.volume-slider::-moz-range-thumb {
		width: 14px;
		height: 14px;
		background: transparent;
		border: 2px solid gray;
		border-radius: 999px;
	}
</style>
