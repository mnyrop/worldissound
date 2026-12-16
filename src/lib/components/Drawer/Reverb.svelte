<script>
	let { zIndex = 0 } = $props();
</script>

<div
	aria-hidden="true"
	style={`z-index: ${zIndex};`}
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
		border: 2px solid gray;
		border-bottom: 0;
		opacity: 0;
		transform: translate(-50%, 0) scale(0.96);
		animation: reverb-pulse 1.5s ease-out infinite;
	}

	.reverb-wave-2 {
		animation-delay: 0.35s;
	}

	.reverb-wave-3 {
		animation-delay: 0.7s;
	}

	@keyframes reverb-pulse {
		0% {
			opacity: 0.55;
			transform: translate(-50%, 0) scale(0.96);
		}

		100% {
			opacity: 0;
			transform: translate(-50%, -18px) scale(1.28);
		}
	}
</style>
