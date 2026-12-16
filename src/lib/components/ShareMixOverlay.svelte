<script>
	let {
		shareUrl = '',
		totalTracks = 0,
		playingTracks = 0,
		onClose = () => {},
		onCopy = () => {},
		copyStatus = 'idle'
	} = $props();
</script>

<div
	class="overlay-backdrop fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-6"
	role="dialog"
	aria-modal="true"
	aria-label="Share mix"
	tabindex="-1"
	onclick={(event) => {
		if (event.target === event.currentTarget) {
			onClose();
		}
	}}
	onkeydown={(event) => {
		if (event.key === 'Escape') {
			onClose();
		}
	}}
>
	<div
		class="overlay-sheet relative w-full max-w-3xl overflow-hidden rounded-md bg-[#f3e6cf] shadow-2xl"
		style="aspect-ratio: 362 / 218;"
	>
		<div
			aria-hidden="true"
			class="pointer-events-none absolute inset-0 bg-[linear-gradient(90deg,transparent_0,transparent_11%,rgba(239,68,68,0.35)_11%,rgba(239,68,68,0.35)_11.7%,transparent_11.7%),repeating-linear-gradient(180deg,transparent_0,transparent_27px,rgba(59,130,246,0.25)_28px)]"
		></div>
		<button
			type="button"
			class="absolute top-3 right-3 z-20 cursor-pointer rounded px-2 py-0.5 text-lg leading-none text-stone-700 transition-colors hover:text-stone-950"
			aria-label="Close share overlay"
			onclick={onClose}
		>
			×
		</button>
		<div
			class="relative z-10 ml-[12%] flex h-full w-[84%] flex-col justify-between px-[4%] pt-[7%] pb-[6%]"
		>
			<div class="space-y-2">
				<h2 class="max-w-[80%] font-mono text-lg font-bold tracking-wide text-stone-900">
					Share your sounds!
				</h2>
				<p class="text-xs text-stone-800">
					Your world includes <strong>{playingTracks}</strong> sounds currently playing.
				</p>
				<p class="text-xs text-stone-800">
					Copy and share the link below to let anyone load your world and your sounds directly from the URL.
				</p>
			</div>

			<div class="space-y-3 rounded p-3 backdrop-blur-[1px]">
				<p class="text-[11px] leading-relaxed break-all text-stone-900">{shareUrl}</p>
				<div class="flex items-center justify-between gap-2">
					<button
						type="button"
						class="cursor-pointer rounded bg-stone-900 px-3 py-1.5 text-xs font-medium text-white transition-colors hover:bg-stone-700"
						aria-label="Copy share URL"
						onclick={onCopy}
					>
						{copyStatus === 'copied' ? 'Copied!' : 'Copy to clipboard'}
					</button>
					<span class="text-[11px] text-stone-700">Anyone with this link can load this mix. No login or tracking required!</span>
				</div>
			</div>
		</div>
	</div>
</div>

<style>
	.overlay-backdrop {
		animation: overlay-fade-in 300ms ease-out both;
	}

	.overlay-sheet {
		animation: overlay-sheet-rise 420ms ease-in-out both;
		transform-origin: bottom center;
	}

	@keyframes overlay-fade-in {
		from {
			background-color: rgb(0 0 0 / 0%);
		}

		to {
			background-color: rgb(0 0 0 / 40%);
		}
	}

	@keyframes overlay-sheet-rise {
		from {
			opacity: 0;
			transform: translateY(80px);
		}

		to {
			opacity: 1;
			transform: translateY(0);
		}
	}
</style>
