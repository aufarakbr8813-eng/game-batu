<script lang="ts">
	import { goto } from '$app/navigation';

	function startPvP() {
		goto('/pvp');
	}

	function startVsCPU() {
		goto('/cpu');
	}
</script>

<svelte:head>
	<title>Rock Paper Scissors</title>
</svelte:head>

<div class="container">
	<h1>🪨📄✂️</h1>
	<h2>Rock Paper Scissors</h2>
	
	<div class="button-group">
		<button class="mode-button" on:click={startPvP}>
			👥 Player vs Player
		</button>
		<button class="mode-button" on:click={startVsCPU}>
			🤖 Player vs CPU
		</button>
	</div>
</div>

<style>
	:global(body) {
		margin: 0;
		padding: 0;
		font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		min-height: 100vh;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.container {
		text-align: center;
		background: white;
		padding: 3rem 2rem;
		border-radius: 20px;
		box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
		max-width: 500px;
		width: 90%;
	}

	h1 {
		font-size: 4rem;
		margin: 0;
		animation: bounce 2s ease-in-out infinite;
	}

	@keyframes bounce {
		0%, 100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-10px);
		}
	}

	h2 {
		color: #333;
		font-size: 2rem;
		margin: 0.5rem 0 2rem 0;
	}

	.button-group {
		display: flex;
		flex-direction: column;
		gap: 1rem;
	}

	.mode-button {
		padding: 1.5rem 2rem;
		font-size: 1.3rem;
		font-weight: bold;
		color: white;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border: none;
		border-radius: 12px;
		cursor: pointer;
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.mode-button:hover {
		transform: translateY(-3px);
		box-shadow: 0 6px 20px rgba(102, 126, 234, 0.4);
	}

	.mode-button:active {
		transform: translateY(0);
	}
</style>
