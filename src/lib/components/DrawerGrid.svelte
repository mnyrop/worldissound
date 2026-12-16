<script>
	import { onMount } from 'svelte';
	import DrawerRow from '$lib/components/DrawerRow.svelte';

	let {
		items = [],
		onSelect = () => {},
		onTogglePlayback = () => {},
		onVolumeChange = () => {},
		openedBySrc = {},
		playingBySrc = {},
		audioMetricsBySrc = {},
		activeAudio = null
	} = $props();

	const drawerAspectRatio = 1482 / 902;
	const rowTopClearancePx = 14;
	const rowBottomClearancePx = 14;
	const rowStepDebounceMs = 180;

	let containerEl = $state();
	let columns = $state(2);
	let rowsPerView = $state(3);
	let viewportHeight = $state(0);
	let rowGapPx = $state(20);
	let rowStart = $state(0);
	let layoutRafId = 0;
	let lastStepAt = 0;

	const rows = $derived(chunkItems(items, columns));
	const maxRowStart = $derived(Math.max(0, rows.length - rowsPerView));
	const visibleRows = $derived(rows.slice(rowStart, rowStart + rowsPerView));

	function chunkItems(sourceItems, chunkSize) {
		const chunks = [];
		for (let index = 0; index < sourceItems.length; index += chunkSize) {
			chunks.push(sourceItems.slice(index, index + chunkSize));
		}
		return chunks;
	}

	function abbreviateTitle(label, maxLength = 14) {
		if (!label) return '';
		const normalized = label.trim();
		if (normalized.length <= maxLength) return normalized;
		return `${normalized.slice(0, Math.max(1, maxLength - 1)).trimEnd()}…`;
	}

	function numberToWord(value) {
		const ones = [
			'zero',
			'one',
			'two',
			'three',
			'four',
			'five',
			'six',
			'seven',
			'eight',
			'nine',
			'ten',
			'eleven',
			'twelve',
			'thirteen',
			'fourteen',
			'fifteen',
			'sixteen',
			'seventeen',
			'eighteen',
			'nineteen'
		];
		const tens = [
			'',
			'',
			'twenty',
			'thirty',
			'forty',
			'fifty',
			'sixty',
			'seventy',
			'eighty',
			'ninety'
		];
		const safeValue = Number.isFinite(value) ? Math.floor(value) : 0;

		if (safeValue < 20) return ones[safeValue] ?? String(safeValue);
		if (safeValue < 100) {
			const tenValue = Math.floor(safeValue / 10);
			const remainder = safeValue % 10;
			return remainder === 0 ? tens[tenValue] : `${tens[tenValue]}-${ones[remainder]}`;
		}

		return String(safeValue);
	}

	function clampRowStart(nextStart) {
		return Math.max(0, Math.min(nextStart, maxRowStart));
	}

	function stepRows(step) {
		if (step === 0) return;
		rowStart = clampRowStart(rowStart + step);
	}

	function handleWheel(event) {
		event.preventDefault();

		if (Math.abs(event.deltaY) < 4) return;

		const now = performance.now();
		if (now - lastStepAt < rowStepDebounceMs) return;
		lastStepAt = now;

		stepRows(event.deltaY > 0 ? 1 : -1);
	}

	function handleKeydown(event) {
		if (event.key === 'ArrowDown' || event.key === 'PageDown') {
			event.preventDefault();
			stepRows(1);
			return;
		}

		if (event.key === 'ArrowUp' || event.key === 'PageUp') {
			event.preventDefault();
			stepRows(-1);
			return;
		}

		if (event.key === 'Home') {
			event.preventDefault();
			rowStart = 0;
			return;
		}

		if (event.key === 'End') {
			event.preventDefault();
			rowStart = maxRowStart;
		}
	}

	function updateLayoutMetrics() {
		if (!containerEl) return;

		columns = window.innerWidth >= 640 ? 3 : 2;
		const targetRows = window.innerWidth >= 640 ? 4 : 3;
		rowGapPx = window.innerWidth >= 768 ? 28 : 20;

		const cardWidth = (containerEl.clientWidth - rowGapPx * (columns - 1)) / columns;
		const cardHeight = cardWidth / drawerAspectRatio;
		const availableHeight = Math.max(
			0,
			containerEl.clientHeight - rowTopClearancePx - rowBottomClearancePx
		);
		const fitRows = Math.max(
			1,
			Math.min(targetRows, Math.floor((availableHeight + rowGapPx) / (cardHeight + rowGapPx)))
		);

		rowsPerView = fitRows;
		viewportHeight =
			rowTopClearancePx + cardHeight * fitRows + rowGapPx * (fitRows - 1) + rowBottomClearancePx;
	}

	function scheduleLayoutMetricsUpdate() {
		cancelAnimationFrame(layoutRafId);
		layoutRafId = requestAnimationFrame(() => {
			updateLayoutMetrics();
			layoutRafId = requestAnimationFrame(() => {
				updateLayoutMetrics();
			});
		});
	}

	$effect(() => {
		items.length;
		scheduleLayoutMetricsUpdate();
	});

	$effect(() => {
		maxRowStart;
		rowStart = clampRowStart(rowStart);
	});

	onMount(() => {
		scheduleLayoutMetricsUpdate();

		const observer = new ResizeObserver(() => {
			scheduleLayoutMetricsUpdate();
		});

		if (containerEl) {
			observer.observe(containerEl);
		}

		window.addEventListener('resize', scheduleLayoutMetricsUpdate);
		window.addEventListener('keydown', handleKeydown);

		return () => {
			observer.disconnect();
			window.removeEventListener('resize', scheduleLayoutMetricsUpdate);
			window.removeEventListener('keydown', handleKeydown);
			cancelAnimationFrame(layoutRafId);
		};
	});
</script>

<div style="position: absolute; inset: 0;">
	<!-- Container for the grid -->
	<div
		bind:this={containerEl}
		class="pointer-events-auto absolute top-[38%] left-[39%] box-border w-[22%] rounded-md outline-none sm:left-[36%] sm:w-[28%] md:left-[34%] md:w-[32%]"
		style="bottom: 6%;"
		onwheel={handleWheel}
	>
		<!-- Grid wrapper -->
		<div
			class="box-border flex flex-col gap-7 overflow-visible md:gap-9"
			style={`height: ${viewportHeight}px; max-height: 100%; padding-top: ${rowTopClearancePx}px; padding-bottom: ${rowBottomClearancePx}px;`}
		>
			{#each visibleRows as row, rowIndex (`row-${rowStart + rowIndex}`)}
				<DrawerRow
					{row}
					{rowIndex}
					{rowStart}
					{columns}
					{openedBySrc}
					{playingBySrc}
					{audioMetricsBySrc}
					{activeAudio}
					{onSelect}
					{onTogglePlayback}
					{onVolumeChange}
					{abbreviateTitle}
					{numberToWord}
				/>
			{/each}
		</div>
	</div>
</div>
