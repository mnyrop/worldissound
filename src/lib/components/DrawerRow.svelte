<script>
	import Drawer from '$lib/components/Drawer.svelte';

	let {
		row = [],
		rowIndex = 0,
		rowStart = 0,
		columns = 2,
		openedBySrc = {},
		playingBySrc = {},
		audioMetricsBySrc = {},
		activeAudio = null,
		onSelect = () => {},
		onTogglePlayback = () => {},
		onVolumeChange = () => {},
		abbreviateTitle = () => '',
		numberToWord = () => ''
	} = $props();

	const rowZBase = $derived((rowIndex + 1) * 10);
</script>

<div class="drawer-row relative block w-full">
	<div class="grid grid-cols-2 gap-4 sm:grid-cols-3 md:gap-6">
		{#each row as item, columnIndex}
			{@const isPlaying = Boolean(playingBySrc[item.audio])}
			{@const hasOpenedCatalogCard = Boolean(openedBySrc[item.audio])}
			{@const isOpen = activeAudio === item.audio || isPlaying}
			{@const volume = audioMetricsBySrc[item.audio]?.volume ?? 0.5}
			{@const drawerNumber = (rowStart + rowIndex) * columns + columnIndex + 1}
			{@const onewordLabel = item.oneword?.trim?.() ?? ''}
			{@const labelWord = onewordLabel || numberToWord(drawerNumber)}
			{@const cardTitle = hasOpenedCatalogCard ? abbreviateTitle(item.label) : '??????'}

			<Drawer
				{item}
				{isPlaying}
				{isOpen}
				{labelWord}
				{cardTitle}
				{volume}
				{rowZBase}
				{onSelect}
				{onTogglePlayback}
				{onVolumeChange}
			/>
		{/each}
	</div>
</div>
