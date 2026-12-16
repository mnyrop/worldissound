<script>
	import DrawerFront from '$lib/components/Drawer/Front.svelte';
	import DrawerCard from '$lib/components/Drawer/Card.svelte';
	import DrawerReverb from '$lib/components/Drawer/Reverb.svelte';

	let {
		item,
		isPlaying = false,
		isOpen = false,
		labelWord = '',
		cardTitle = '',
		rowZBase = 0,
		onSelect = () => {},
		onTogglePlayback = () => {}
	} = $props();
</script>

<div class="group relative w-full" style="aspect-ratio: 1482 / 902;">
	{#if isPlaying}
		<DrawerReverb zIndex={rowZBase + 2} />
	{/if}

	<div
		aria-hidden="true"
		class="pointer-events-none absolute top-0 right-0 bottom-2.5 left-0 rounded-md bg-gray-500"
	></div>

	<DrawerCard {item} {cardTitle} {isPlaying} {isOpen} zIndex={rowZBase + 1} {onSelect} />

	<DrawerFront {item} {isOpen} {isPlaying} {labelWord} zIndex={rowZBase + 3} {onTogglePlayback} />
</div>
