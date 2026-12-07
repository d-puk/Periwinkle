<script>
	const SESSION_KEY = "blr-map-cover-seen";

	// Skips the cover if it's seen before in the session
	let visible = sessionStorage.getItem(SESSION_KEY) !== "true";

	function handleStart() {
		sessionStorage.setItem(SESSION_KEY, "true");
		visible = false;
	}
</script>

{#if visible}
	<div class="cover">
		<h4 class="date">2019-2025 • A Bangalore Story</h4>
		<div class="title-block">
			<img src="./Periwinkle.PNG" alt="An illustration of a Wagon-R" />
			<h1>Periwinkle</h1>
		</div>
		<div class="start">
			<h4>Written, illustrated & developed by dpuk</h4>
			<button class="start-btn" on:click={handleStart}>Explore</button>
		</div>
	</div>
{/if}

<style>
	.cover {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		width: 100%;
		height: 100vh;
		gap: 4rem;
		position: fixed;
		inset: 0;
		z-index: 4;
		background: #ffffe3;
	}

	h4 {
		text-align: center;
	}

	.title-block {
		position: relative;
		container-type: inline-size: none;
		width: clamp(320px, 50%, 800px);
		flex-shrink: 0;
		margin: 0 auto;
	}

	.title-block img {
		display: block;
		width: 100%;
	}

	.title-block h1 {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%) rotate(-6deg);
		text-align: center;
		margin: 0;
		font-size: clamp(52px, 8cqi, 120px);
	}

	.start {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 1rem;
	}

	.start-btn {
		/* Style */
		color: #efeffb;
		border: 1px solid #54545e;
		background: #16161e;
		box-shadow: 0px 2px 0px 0px #54545e;
	}
	.start-btn:hover {
		border: 1px solid #54545e;
		background: #36363f;
		box-shadow: 0px 2px 0px 0px #54545e;
	}
	.start-btn:active {
		border: 1px solid #676771;
		background: #54545e;
		box-shadow: 0px 1px 0px 0px #676771;
	}
</style>
