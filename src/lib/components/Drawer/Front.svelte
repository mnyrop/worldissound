<script>
	import { base } from '$app/paths';

	let {
		item,
		isOpen = false,
		isPlaying = false,
		labelWord = '',
		zIndex = 0,
		onTogglePlayback = () => {}
	} = $props();
</script>

<button
	type="button"
	style={`z-index: ${zIndex}; height: 100%; width: 100%; background-image: url('${base}/drawer.png'); background-size: cover; background-position: center;`}
	class={`relative cursor-pointer rounded-md transition-[background-color,transform] duration-600 ease-in-out hover:translate-y-2.5 ${
		isOpen ? 'translate-y-2.5' : ''
	} ${isPlaying ? 'bg-orange-100' : 'bg-orange-50'}`}
	aria-label={item.label}
	onclick={() => {
		onTogglePlayback(item);
	}}
>
	<span
		aria-hidden="true"
		style="position: absolute; top: 16px; left: 50%; transform: translateX(-50%); z-index: 9999;"
		class="roundedpx-2 pointer-events-none py-1 text-center font-mono text-xs leading-none font-extralight tracking-wide whitespace-nowrap text-black"
	>
		{labelWord}
	</span>
</button>
