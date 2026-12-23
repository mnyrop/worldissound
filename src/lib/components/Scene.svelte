<script>
	import { onMount } from 'svelte';
	import { base } from '$app/paths';
	import DrawerGrid from '$lib/components/DrawerGrid.svelte';
	import CatalogCardOverlay from '$lib/components/CatalogCardOverlay.svelte';
	import ShareMixOverlay from '$lib/components/ShareMixOverlay.svelte';
	import HelpOverlay from '$lib/components/HelpOverlay.svelte';
	import AboutOverlay from '$lib/components/AboutOverlay.svelte';
	import { items } from '$lib/data/items';
	import { getCoverStage } from '$lib/utils/coverStage';

	const defaultVolume = 0.5;
	const mixSchemaVersion = 1;
	const mixQueryParam = 'mix';
	const sharedMixQueryParam = 'sharedMix';
	const urlSyncDebounceMs = 300;
	const shareToastDurationMs = 1800;

	let viewportEl = $state();
	let viewportWidth = $state(0);
	let viewportHeight = $state(0);
	let imageNaturalWidth = $state(1);
	let imageNaturalHeight = $state(1);
	let activeItem = $state(null);
	let openedBySrc = $state({});
	let playingBySrc = $state({});
	let audioMetricsBySrc = $state({});
	let hasMounted = $state(false);
	let hasHydratedMix = $state(false);
	let isHydratingMix = $state(false);
	let loadedFromSharedMix = $state(false);
	let showPlayMixOverlay = $state(false);
	let showShareMixOverlay = $state(false);
	let showHelpOverlay = $state(false);
	let showAboutOverlay = $state(false);
	let shareUrl = $state('');
	let shareTrackCount = $state(0);
	let sharePlayingTrackCount = $state(0);
	let shareStatus = $state('idle');
	const audioIdBySrc = Object.fromEntries(
		items.map((item, index) => [item.audio, `audio-${index}`])
	);
	const itemIndexByAudio = Object.fromEntries(items.map((item, index) => [item.audio, index]));
	let playbackResumeQueueBySrc = {};
	let urlSyncTimeoutId = 0;
	let shareStatusTimeoutId = 0;

	const stage = $derived(
		getCoverStage({
			viewportWidth,
			viewportHeight,
			imageNaturalWidth,
			imageNaturalHeight
		})
	);

	function clamp(value, min, max) {
		if (!Number.isFinite(value)) return min;
		return Math.min(max, Math.max(min, value));
	}

	function roundTo(value, step) {
		if (!Number.isFinite(value)) return 0;
		return Math.round(value / step) * step;
	}

	function toBase64Url(value) {
		return btoa(value).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/g, '');
	}

	function fromBase64Url(value) {
		const normalized = value.replace(/-/g, '+').replace(/_/g, '/');
		const padLength = (4 - (normalized.length % 4)) % 4;
		return atob(normalized + '='.repeat(padLength));
	}

	function createMixState() {
		const tracks = [];

		for (const item of items) {
			const index = itemIndexByAudio[item.audio];
			const metrics = audioMetricsBySrc[item.audio] ?? {};
			const isPlaying = Boolean(playingBySrc[item.audio]);
			const currentTime = clamp(roundTo(metrics.currentTime ?? 0, 0.1), 0, 86_400);
			const volume = clamp(roundTo(metrics.volume ?? defaultVolume, 0.01), 0, 1);
			const isDefaultTrackState =
				!isPlaying && currentTime <= 0.05 && Math.abs(volume - defaultVolume) < 0.005;

			if (index === undefined || isDefaultTrackState) continue;

			tracks.push([index, isPlaying ? 1 : 0, currentTime, volume]);
		}

		return { v: mixSchemaVersion, tracks };
	}

	function createReadableMixSchema(mixState) {
		return {
			schemaVersion: mixState.v,
			param: sharedMixQueryParam,
			description:
				'tracks = [trackIndex, isPlaying(0|1), currentTimeSeconds, volume0to1], non-default tracks only',
			tracks: mixState.tracks.map(
				([trackIndex, isPlayingFlag, currentTimeSeconds, volume0to1]) => ({
					trackIndex,
					label: items[trackIndex]?.label ?? 'Unknown track',
					isPlaying: Boolean(isPlayingFlag),
					currentTimeSeconds,
					volume0to1
				})
			)
		};
	}

	function encodeMixState(mixState) {
		return toBase64Url(JSON.stringify(mixState));
	}

	function decodeMixState(value) {
		try {
			const parsed = JSON.parse(fromBase64Url(value));

			if (parsed?.v !== mixSchemaVersion || !Array.isArray(parsed.tracks)) {
				return null;
			}

			const tracks = parsed.tracks
				.map((entry) => {
					if (!Array.isArray(entry) || entry.length < 4) return null;
					const [index, isPlayingFlag, currentTime, volume] = entry;
					const safeIndex = Number.isInteger(index) ? index : -1;
					const item = items[safeIndex];
					if (!item?.audio) return null;

					return {
						audio: item.audio,
						isPlaying: Boolean(isPlayingFlag),
						currentTime: clamp(Number(currentTime), 0, 86_400),
						volume: clamp(Number(volume), 0, 1)
					};
				})
				.filter(Boolean);

			return { tracks };
		} catch (error) {
			console.error('Failed to decode mix state from URL.', { error });
			return null;
		}
	}

	function getMixStateUrl(queryParamName = mixQueryParam) {
		const url = new URL(window.location.href);
		const mixState = createMixState();

		if (mixState.tracks.length === 0) {
			url.searchParams.delete(queryParamName);
		} else {
			url.searchParams.set(queryParamName, encodeMixState(mixState));
		}

		if (queryParamName === mixQueryParam) {
			url.searchParams.delete(sharedMixQueryParam);
		}

		if (queryParamName === sharedMixQueryParam) {
			url.searchParams.delete(mixQueryParam);
		}

		return url;
	}

	function syncMixStateToUrl() {
		if (typeof window === 'undefined') return;
		const url = getMixStateUrl();
		if (url.toString() === window.location.href) return;
		window.history.replaceState(null, '', url);
	}

	function scheduleMixStateUrlSync() {
		if (typeof window === 'undefined') return;
		clearTimeout(urlSyncTimeoutId);
		urlSyncTimeoutId = window.setTimeout(() => {
			syncMixStateToUrl();
		}, urlSyncDebounceMs);
	}

	function measureViewport() {
		if (!viewportEl) return;
		const rect = viewportEl.getBoundingClientRect();
		viewportWidth = rect.width;
		viewportHeight = rect.height;
	}

	function handleImageLoad(event) {
		imageNaturalWidth = event.currentTarget.naturalWidth || 1;
		imageNaturalHeight = event.currentTarget.naturalHeight || 1;
	}

	function handleItemSelect(item) {
		openedBySrc = {
			...openedBySrc,
			[item.audio]: true
		};
		activeItem = item;
	}

	function closeOverlay() {
		activeItem = null;
	}

	function setPlayingState(src, isPlaying) {
		playingBySrc = {
			...playingBySrc,
			[src]: isPlaying
		};
	}

	function setAudioMetrics(src, nextMetrics) {
		audioMetricsBySrc = {
			...audioMetricsBySrc,
			[src]: {
				currentTime: 0,
				duration: 0,
				volume: defaultVolume,
				playbackRate: 1,
				...(audioMetricsBySrc[src] ?? {}),
				...nextMetrics
			}
		};
	}

	function getAudioElement(item) {
		if (!item?.audio) return null;
		const audioId = audioIdBySrc[item.audio];
		const maybeAudioEl = audioId ? document.getElementById(audioId) : null;
		return maybeAudioEl instanceof HTMLAudioElement ? maybeAudioEl : null;
	}

	function toggleItemPlayback(item) {
		const audioEl = getAudioElement(item);

		if (!audioEl) {
			console.error('Audio element not found for selected item.', { item });
			return;
		}

		if (audioEl.paused) {
			audioEl.play().catch((error) => {
				console.error('Failed to start audio playback.', { item, error });
				setPlayingState(item.audio, false);
			});
			return;
		}

		audioEl.pause();
	}

	function seekActiveItemAudio(seconds) {
		if (!activeItem) return;
		const audioEl = getAudioElement(activeItem);
		if (!audioEl) return;
		if (!Number.isFinite(audioEl.duration) || audioEl.duration <= 0) return;

		audioEl.currentTime = Math.min(Math.max(seconds, 0), audioEl.duration);
	}

	function setActiveItemVolume(volume) {
		setItemVolume(activeItem, volume);
	}

	function setItemVolume(item, volume) {
		if (!item) return;
		const audioEl = getAudioElement(item);
		if (!audioEl) return;

		audioEl.volume = Math.min(1, Math.max(0, volume));

		if (!playingBySrc[item.audio] && audioEl.paused) {
			audioEl.play().catch((error) => {
				console.error('Failed to start audio playback after volume change.', { item, error });
				setPlayingState(item.audio, false);
			});
		}
	}

	function setActiveItemPlaybackRate(rate) {
		if (!activeItem) return;
		const audioEl = getAudioElement(activeItem);
		if (!audioEl) return;

		audioEl.playbackRate = Math.min(2, Math.max(0.5, rate));
	}

	async function tryResumeQueuedPlayback() {
		const queuedEntries = Object.entries(playbackResumeQueueBySrc).filter(
			([, shouldResume]) => shouldResume
		);
		if (queuedEntries.length === 0) return;

		for (const [audioSrc] of queuedEntries) {
			const item = items.find((candidate) => candidate.audio === audioSrc);
			if (!item) continue;

			const audioEl = getAudioElement(item);
			if (!audioEl) continue;

			try {
				await audioEl.play();
				playbackResumeQueueBySrc = {
					...playbackResumeQueueBySrc,
					[audioSrc]: false
				};
			} catch (error) {
				console.error('Failed to resume queued mix playback.', { item, error });
			}
		}
	}

	function hydrateMixStateFromUrl() {
		if (typeof window === 'undefined') return;

		const searchParams = new URL(window.location.href).searchParams;
		const sharedMixParamValue = searchParams.get(sharedMixQueryParam);
		const mixParamValue = sharedMixParamValue ?? searchParams.get(mixQueryParam);
		loadedFromSharedMix = Boolean(sharedMixParamValue);
		if (!mixParamValue) return;

		const decodedMix = decodeMixState(mixParamValue);
		if (!decodedMix) return;

		isHydratingMix = true;
		try {
			for (const track of decodedMix.tracks) {
				const item = items[itemIndexByAudio[track.audio]];
				if (!item) continue;
				const audioEl = getAudioElement(item);
				if (!audioEl) continue;

				audioEl.volume = track.volume;
				if (Number.isFinite(audioEl.duration) && audioEl.duration > 0) {
					audioEl.currentTime = Math.min(track.currentTime, audioEl.duration);
				} else {
					audioEl.currentTime = track.currentTime;
				}

				setAudioMetrics(item.audio, {
					currentTime: audioEl.currentTime || 0,
					duration: Number.isFinite(audioEl.duration) ? audioEl.duration : 0,
					volume: audioEl.volume
				});

				if (track.isPlaying) {
					if (loadedFromSharedMix) {
						playbackResumeQueueBySrc = {
							...playbackResumeQueueBySrc,
							[item.audio]: true
						};
						setPlayingState(item.audio, false);
						showPlayMixOverlay = true;
						continue;
					}

					audioEl.play().catch((error) => {
						console.error('Browser blocked autoplay when hydrating mix state.', { item, error });
						playbackResumeQueueBySrc = {
							...playbackResumeQueueBySrc,
							[item.audio]: true
						};
						setPlayingState(item.audio, false);
					});
				}
			}
		} finally {
			isHydratingMix = false;
		}
	}

	function handleShareMix() {
		if (typeof window === 'undefined') return;
		const mixState = createMixState();
		console.log('Shared mix schema:', createReadableMixSchema(mixState));
		shareUrl = getMixStateUrl(sharedMixQueryParam).toString();
		shareTrackCount = mixState.tracks.length;
		sharePlayingTrackCount = mixState.tracks.filter((track) => track[1] === 1).length;
		shareStatus = 'idle';
		showShareMixOverlay = true;
	}

	async function handleCopyShareMixUrl() {
		if (!shareUrl) return;

		try {
			await navigator.clipboard.writeText(shareUrl);
			shareStatus = 'copied';
		} catch {
			const fallbackInput = document.createElement('textarea');
			fallbackInput.value = shareUrl;
			fallbackInput.setAttribute('readonly', 'true');
			fallbackInput.style.position = 'absolute';
			fallbackInput.style.left = '-9999px';
			document.body.appendChild(fallbackInput);
			fallbackInput.select();
			document.execCommand('copy');
			document.body.removeChild(fallbackInput);
			shareStatus = 'copied';
		}

		clearTimeout(shareStatusTimeoutId);
		shareStatusTimeoutId = window.setTimeout(() => {
			shareStatus = 'idle';
		}, shareToastDurationMs);
	}

	function closeShareMixOverlay() {
		showShareMixOverlay = false;
	}

	function openHelpOverlay() {
		showHelpOverlay = true;
	}

	function closeHelpOverlay() {
		showHelpOverlay = false;
	}

	function openAboutOverlay() {
		showAboutOverlay = true;
	}

	function closeAboutOverlay() {
		showAboutOverlay = false;
	}

	function resetScene() {
		if (typeof window === 'undefined') return;

		clearTimeout(urlSyncTimeoutId);
		clearTimeout(shareStatusTimeoutId);

		for (const item of items) {
			const audioEl = getAudioElement(item);

			if (audioEl) {
				audioEl.pause();
				audioEl.currentTime = 0;
				audioEl.volume = defaultVolume;
				audioEl.playbackRate = 1;
			}

			setAudioMetrics(item.audio, {
				currentTime: 0,
				duration: Number.isFinite(audioEl?.duration) ? audioEl.duration : 0,
				volume: defaultVolume,
				playbackRate: 1
			});
		}

		activeItem = null;
		openedBySrc = {};
		playingBySrc = {};
		playbackResumeQueueBySrc = {};
		loadedFromSharedMix = false;

		showPlayMixOverlay = false;
		showShareMixOverlay = false;
		showHelpOverlay = false;
		showAboutOverlay = false;

		shareUrl = '';
		shareTrackCount = 0;
		sharePlayingTrackCount = 0;
		shareStatus = 'idle';

		const cleanUrl = new URL(window.location.href);
		cleanUrl.search = '';
		window.history.replaceState(null, '', `${cleanUrl.pathname}${cleanUrl.hash}`);
	}

	async function handlePlayMixOverlay() {
		showPlayMixOverlay = false;
		await tryResumeQueuedPlayback();
	}

	const isActiveItemPlaying = $derived(Boolean(activeItem && playingBySrc[activeItem.audio]));
	const activeAudioMetrics = $derived(
		activeItem
			? (audioMetricsBySrc[activeItem.audio] ?? {
					currentTime: 0,
					duration: 0,
					volume: defaultVolume,
					playbackRate: 1
				})
			: { currentTime: 0, duration: 0, volume: defaultVolume, playbackRate: 1 }
	);

	$effect(() => {
		hasMounted;
		hasHydratedMix;
		isHydratingMix;
		showPlayMixOverlay;
		if (!hasMounted || !hasHydratedMix || isHydratingMix || showPlayMixOverlay) return;

		for (const item of items) {
			const src = item.audio;
			playingBySrc[src];
			const metrics = audioMetricsBySrc[src];
			metrics?.currentTime;
			metrics?.volume;
		}

		scheduleMixStateUrlSync();
	});

	onMount(() => {
		measureViewport();

		const observer = new ResizeObserver(() => {
			measureViewport();
		});

		if (viewportEl) {
			observer.observe(viewportEl);
		}

		hydrateMixStateFromUrl();
		hasHydratedMix = true;
		hasMounted = true;

		const playbackResumeHandler = () => {
			if (loadedFromSharedMix) return;
			tryResumeQueuedPlayback();
		};

		window.addEventListener('pointerdown', playbackResumeHandler);
		window.addEventListener('keydown', playbackResumeHandler);

		return () => {
			observer.disconnect();
			window.removeEventListener('pointerdown', playbackResumeHandler);
			window.removeEventListener('keydown', playbackResumeHandler);
			clearTimeout(urlSyncTimeoutId);
			clearTimeout(shareStatusTimeoutId);
		};
	});
</script>

<div bind:this={viewportEl} style="width: 100vw; height: 100vh; overflow: hidden;">
	<div style="position: relative; width: 100%; height: 100%; overflow: hidden;">
		{#if showPlayMixOverlay}
			<div class="absolute inset-0 z-50 flex items-center justify-center bg-black/45 p-6">
				<button
					type="button"
					class="rounded-md border border-stone-700/80 bg-stone-100 px-6 py-3 font-semibold text-stone-900 shadow-xl transition-colors hover:bg-white"
					aria-label="Play shared mix"
					onclick={handlePlayMixOverlay}
				>
					Play mix
				</button>
			</div>
		{/if}

		{#if showShareMixOverlay}
			<ShareMixOverlay
				{shareUrl}
				totalTracks={shareTrackCount}
				playingTracks={sharePlayingTrackCount}
				onClose={closeShareMixOverlay}
				onCopy={handleCopyShareMixUrl}
				copyStatus={shareStatus}
			/>
		{/if}

		{#if showHelpOverlay}
			<HelpOverlay onClose={closeHelpOverlay} />
		{/if}

		{#if showAboutOverlay}
			<AboutOverlay onClose={closeAboutOverlay} />
		{/if}
		<div class="absolute top-3 left-3 z-40">
			<h1 class="text-2xl font-semibold text-stone-700 drop-shadow-sm md:text-4xl lg:text-5xl">
				The World is Sound
			</h1>
		</div>

		<div class="pointer-events-none absolute top-3 right-3 z-40 flex flex-col gap-3">
			<button
				type="button"
				class="scene-control-button pointer-events-auto cursor-pointer text-2xl font-semibold text-stone-700 drop-shadow-sm md:text-4xl lg:text-5xl"
				aria-label="Open 'share your sounds!' panel"
				onclick={handleShareMix}
			>
				Share
				<!-- <svg
					xmlns="http://www.w3.org/2000/svg"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="h-6 w-6 md:h-8 md:w-8 lg:h-10 lg:w-10"
					aria-hidden="true"
				>
					<circle cx="18" cy="5" r="3" />
					<circle cx="6" cy="12" r="3" />
					<circle cx="18" cy="19" r="3" />
					<path d="m8.7 10.7 6.6-3.4M8.7 13.3l6.6 3.4" />
				</svg> -->
			</button>

			<button
				type="button"
				class="scene-control-button pointer-events-auto cursor-pointer text-2xl font-semibold text-stone-700 drop-shadow-sm md:text-4xl lg:text-5xl"
				aria-label="Open help instructions"
				onclick={openHelpOverlay}
			>
				Help
				<!-- <span
					class="flex h-6 w-6 items-center justify-center md:h-8 md:w-8 lg:h-10 lg:w-10"
					aria-hidden="true">?</span> -->
			</button>

			<button
				type="button"
				class="scene-control-button pointer-events-auto cursor-pointer text-2xl font-semibold text-stone-700 drop-shadow-sm md:text-4xl lg:text-5xl"
				aria-label="Open about overlay"
				onclick={openAboutOverlay}
			>
				About
			</button>

			<button
				type="button"
				class="scene-control-button pointer-events-auto cursor-pointer text-2xl font-semibold text-stone-700 drop-shadow-sm md:text-4xl lg:text-5xl"
				aria-label="Reset scene"
				onclick={resetScene}
			>
				Reset
				<!-- <svg
					xmlns="http://www.w3.org/2000/svg"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
					class="h-6 w-6 md:h-8 md:w-8 lg:h-10 lg:w-10"
					aria-hidden="true"
				>
					<path d="M3 12a9 9 0 1 0 2.6-6.4L3 8" />
					<path d="M3 3v5h5" />
				</svg> -->
			</button>
		</div>

		<div
			style={`position: absolute; left: ${stage.stageLeft}px; top: ${stage.stageTop}px; width: ${stage.stageWidth}px; height: ${stage.stageHeight}px;`}
		>
			<img
				src={`${base}/background.jpeg`}
				alt="Draft"
				draggable="false"
				onload={handleImageLoad}
				style="display: block; width: 100%; height: 100%; user-select: none;"
			/>

			<DrawerGrid
				{items}
				onSelect={handleItemSelect}
				onTogglePlayback={toggleItemPlayback}
				onVolumeChange={setItemVolume}
				{openedBySrc}
				{playingBySrc}
				{audioMetricsBySrc}
				activeAudio={activeItem?.audio ?? null}
			/>
		</div>

		{#if activeItem}
			<CatalogCardOverlay
				item={activeItem}
				onClose={closeOverlay}
				isPlaying={isActiveItemPlaying}
				onTogglePlayback={() => toggleItemPlayback(activeItem)}
				currentTime={activeAudioMetrics.currentTime}
				duration={activeAudioMetrics.duration}
				volume={activeAudioMetrics.volume}
				playbackRate={activeAudioMetrics.playbackRate}
				onSeek={seekActiveItemAudio}
				onVolumeChange={setActiveItemVolume}
				onPlaybackRateChange={setActiveItemPlaybackRate}
			/>
		{/if}

		{#each items as item (item.audio)}
			<audio
				id={audioIdBySrc[item.audio]}
				src={item.audio}
				loop
				onplay={() => {
					setPlayingState(item.audio, true);
				}}
				onpause={() => {
					setPlayingState(item.audio, false);
				}}
				onended={() => {
					setPlayingState(item.audio, false);
				}}
				onloadedmetadata={(event) => {
					const audioEl = event.currentTarget;
					const existingVolume = audioMetricsBySrc[item.audio]?.volume;
					const normalizedVolume = Number.isFinite(existingVolume)
						? Math.min(1, Math.max(0, existingVolume))
						: defaultVolume;
					audioEl.volume = normalizedVolume;
					setAudioMetrics(item.audio, {
						duration: Number.isFinite(audioEl.duration) ? audioEl.duration : 0,
						currentTime: audioEl.currentTime || 0,
						volume: audioEl.volume,
						playbackRate: audioEl.playbackRate
					});
				}}
				ontimeupdate={(event) => {
					const audioEl = event.currentTarget;
					setAudioMetrics(item.audio, {
						currentTime: audioEl.currentTime || 0,
						duration: Number.isFinite(audioEl.duration) ? audioEl.duration : 0
					});
				}}
				onvolumechange={(event) => {
					const audioEl = event.currentTarget;
					setAudioMetrics(item.audio, {
						volume: audioEl.volume
					});
				}}
				onratechange={(event) => {
					const audioEl = event.currentTarget;
					setAudioMetrics(item.audio, {
						playbackRate: audioEl.playbackRate
					});
				}}
			>
				<track kind="captions" />
			</audio>
		{/each}
	</div>
</div>

<style>
	.scene-control-button {
		transition: color 280ms ease-in-out 120ms;
	}

	.scene-control-button:hover {
		color: #9a3412;
	}
</style>
