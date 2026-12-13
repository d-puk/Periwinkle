<script>
	export let open = false;
	export let onClose = () => {};
</script>

<!-- Backdrop -->
{#if open}
	<div class="backdrop" on:click={onClose} aria-hidden="true"></div>
{/if}

<!-- Side Panel -->
<aside class="side-panel" class:open aria-hidden={!open}>
	<div class="panel-header">
		<h2>About Periwinkle</h2>
		<button class="close" on:click={onClose} aria-label="Close panel">
			✕
		</button>
	</div>
	<p>
		I tend to remember places by the song I was listening to as I traveled
		by them. This alchemy of place, music and memory would always happen
		behind the wheel, as I drove through Bangalore in my Wagon-R. This
		project began as a way to mark those places and songs. It was also a way
		to teach myself some basic coding.
		<br /><br />
		I’ve stopped driving regularly and the car has almost given out. I haven’t
		stopped anchoring my feelings to places though. This is Bangalore as I remember it – a living, musical journal of the mundane and the moving. 
	</p>
</aside>

<style>
	.backdrop {
		position: fixed;
		inset: 0;
		background: rgba(22, 22, 30, 0.25);
		z-index: 2;
	}

	.side-panel {
		position: fixed;
		top: 50%;
		left: 50%;
		padding: 1.5rem;
		width: min(400px, 40%);
		height: fit-content;
		z-index: 3;
		/* Layout */
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 1rem;
		/* Style */
		border-radius: 1.5rem;
		border: 1px solid #e2e2ca;
		background: #ffffe3;
		box-shadow: 0 1px 3px 0 rgba(16, 24, 40, 0.12);
		/* Transition */
		opacity: 0;
		visibility: hidden;
		pointer-events: none;
		transform: translate(-50%, -50%) scale(0.95);
		transition:
			opacity 0.3s ease,
			transform 0.3s ease,
			visibility 0.3s ease;
	}

	.side-panel.open {
		opacity: 1;
		visibility: visible;
		pointer-events: auto;
		transform: translate(-50%, -50%) scale(1);
	}

	.panel-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		align-self: stretch;
	}

	.close {
		/* Layout */
		display: flex;
		justify-content: center;
		align-items: center;
		/* Style */
		font-size: 1.5rem;
		border: none;
		aspect-ratio: 1/1;
		border-radius: 50%;
		background: none;
		box-shadow: none;
		/* Transition */
		cursor: pointer;
		transition: background 0.15s ease;
	}

	.close:hover {
		background: rgba(0, 0, 0, 0.125);
	}

	p {
		align-self: stretch;
	}

	@media (max-width: 767px) {
		.side-panel {
			width: 80%;
		}
	}
</style>
