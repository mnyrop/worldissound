<script>
	let { onClose = () => {} } = $props();
</script>

<div
	class="overlay-backdrop fixed inset-0 z-50 flex items-center justify-center bg-black/40 p-6"
	role="dialog"
	aria-modal="true"
	aria-label="How to use this site"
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
			aria-label="Close help overlay"
			onclick={onClose}
		>
			×
		</button>
		<div
			class="relative z-10 ml-[12%] flex h-full w-[84%] flex-col justify-between px-[4%] pt-[7%] pb-[6%]"
		>
			<div class="space-y-2">
				<h2 class="max-w-[80%] font-mono text-lg font-bold tracking-wide text-stone-900">
					How to play
				</h2>
				<ul class="list-disc space-y-1 pl-4 text-xs text-stone-800">
					<li>Lorem ipsum dolor sit amet...</li>
				</ul>
			</div>
			<p class="text-[11px] text-stone-700">
				Tip: close this note with Escape, by clicking outside, or the × button.
			</p>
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
