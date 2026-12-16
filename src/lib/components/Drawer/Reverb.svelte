<script>
	let { zIndex = 0, volume = 0.5 } = $props();
	const clampedVolume = $derived(Math.min(1, Math.max(0, volume)));
</script>

<div
	aria-hidden="true"
	style={`z-index: ${zIndex}; --reverb-opacity-start: ${0.08 + clampedVolume * 0.72}; --reverb-scale-start: ${
		0.9 + clampedVolume * 0.08
	}; --reverb-scale-end: ${1.08 + clampedVolume * 0.32}; --reverb-rise: ${
		10 + clampedVolume * 16
	}px; --reverb-duration: ${1.9 - clampedVolume * 0.8}s; --reverb-stroke: ${
		1 + clampedVolume * 1.5
	}px;`}
	class="reverb-layer pointer-events-none absolute top-0 right-0 left-0 h-0"
>
	<span class="reverb-wave reverb-wave-1"></span>
	<span class="reverb-wave reverb-wave-2"></span>
	<span class="reverb-wave reverb-wave-3"></span>
</div>

<style>
	.reverb-wave {
		position: absolute;
		top: 0;
		left: 50%;
		width: 56%;
		height: 20px;
		border-radius: 999px 999px 0 0;
		border: var(--reverb-stroke) solid gray;
		border-bottom: 0;
		opacity: 0;
		transform: translate(-50%, 0) scale(var(--reverb-scale-start));
		animation: reverb-pulse var(--reverb-duration) ease-out infinite;
	}

	.reverb-wave-2 {
		animation-delay: 0.35s;
	}

	.reverb-wave-3 {
		animation-delay: 0.7s;
	}

	@keyframes reverb-pulse {
		0% {
			opacity: var(--reverb-opacity-start);
			transform: translate(-50%, 0) scale(var(--reverb-scale-start));
		}

		100% {
			opacity: 0;
			transform: translate(-50%, calc(-1 * var(--reverb-rise))) scale(var(--reverb-scale-end));
		}
	}
</style>
