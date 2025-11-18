<script lang="ts">
	import { goto } from '$app/navigation';

	type Choice = 'rock' | 'paper' | 'scissors' | null;

	let player1Choice: Choice = null;
	let player2Choice: Choice = null;
	let result = '';
	let showPlayer2 = false;
	let scores = { player1: 0, player2: 0 };

	const choices = ['rock', 'paper', 'scissors'] as const;
	const emojis = {
		rock: '🪨',
		paper: '📄',
		scissors: '✂️'
	};

	function selectPlayer1(choice: Choice) {
		player1Choice = choice;
		showPlayer2 = true;
		result = '';
	}

	function selectPlayer2(choice: Choice) {
		player2Choice = choice;
		determineWinner();
	}

	function determineWinner() {
		if (!player1Choice || !player2Choice) return;

		if (player1Choice === player2Choice) {
			result = "It's a Tie! 🤝";
		} else if (
			(player1Choice === 'rock' && player2Choice === 'scissors') ||
			(player1Choice === 'scissors' && player2Choice === 'paper') ||
			(player1Choice === 'paper' && player2Choice === 'rock')
		) {
			result = 'Player 1 Wins! 🎉';
			scores.player1++;
		} else {
			result = 'Player 2 Wins! 🎉';
			scores.player2++;
		}
	}

	function playAgain() {
		player1Choice = null;
		player2Choice = null;
		showPlayer2 = false;
		result = '';
	}

	function reset() {
		playAgain();
		scores = { player1: 0, player2: 0 };
	}
</script>

<svelte:head>
	<title>PvP - Rock Paper Scissors</title>
</svelte:head>

<div class="container">
	<button class="back-button" on:click={() => goto('/')}>← Back</button>
	
	<h1>👥 Player vs Player</h1>
	
	<div class="scoreboard">
		<div class="score">
			<span>Player 1</span>
			<span class="score-value">{scores.player1}</span>
		</div>
		<div class="score">
			<span>Player 2</span>
			<span class="score-value">{scores.player2}</span>
		</div>
	</div>

	{#if !player1Choice}
		<div class="turn-indicator">
			<h2>Player 1's Turn</h2>
			<p>Choose your weapon!</p>
		</div>
		
		<div class="choices">
			{#each choices as choice}
				<button class="choice-button" on:click={() => selectPlayer1(choice)}>
					<span class="emoji">{emojis[choice]}</span>
					<span class="label">{choice}</span>
				</button>
			{/each}
		</div>
	{:else if showPlayer2 && !player2Choice}
		<div class="turn-indicator">
			<h2>Player 2's Turn</h2>
			<p>Choose your weapon!</p>
		</div>
		
		<div class="choices">
			{#each choices as choice}
				<button class="choice-button" on:click={() => selectPlayer2(choice)}>
					<span class="emoji">{emojis[choice]}</span>
					<span class="label">{choice}</span>
				</button>
			{/each}
		</div>
	{:else if result}
		<div class="result-screen">
			<div class="battle">
				<div class="player-choice">
					<div class="player-label">Player 1</div>
					<div class="choice-emoji">{emojis[player1Choice!]}</div>
					<div class="choice-name">{player1Choice}</div>
				</div>
				
				<div class="vs">VS</div>
				
				<div class="player-choice">
					<div class="player-label">Player 2</div>
					<div class="choice-emoji">{emojis[player2Choice!]}</div>
					<div class="choice-name">{player2Choice}</div>
				</div>
			</div>
			
			<h2 class="result">{result}</h2>
			
			<div class="action-buttons">
				<button class="action-button play-again" on:click={playAgain}>Play Again</button>
				<button class="action-button reset" on:click={reset}>Reset Scores</button>
			</div>
		</div>
	{/if}
</div>

<style>
	.container {
		text-align: center;
		background: white;
		padding: 2rem;
		border-radius: 20px;
		box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
		max-width: 600px;
		width: 90%;
		margin: 2rem auto;
		min-height: 500px;
		position: relative;
	}

	.back-button {
		position: absolute;
		top: 1rem;
		left: 1rem;
		padding: 0.5rem 1rem;
		background: #f0f0f0;
		border: none;
		border-radius: 8px;
		cursor: pointer;
		font-size: 1rem;
		transition: background 0.2s;
	}

	.back-button:hover {
		background: #e0e0e0;
	}

	h1 {
		color: #333;
		margin: 0.5rem 0 1.5rem 0;
		font-size: 2rem;
	}

	.scoreboard {
		display: flex;
		justify-content: space-around;
		margin-bottom: 2rem;
		padding: 1rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-radius: 12px;
		color: white;
	}

	.score {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.score-value {
		font-size: 2rem;
		font-weight: bold;
	}

	.turn-indicator {
		margin-bottom: 2rem;
	}

	.turn-indicator h2 {
		color: #667eea;
		margin: 0;
	}

	.turn-indicator p {
		color: #666;
		margin: 0.5rem 0 0 0;
	}

	.choices {
		display: flex;
		justify-content: center;
		gap: 1rem;
		flex-wrap: wrap;
	}

	.choice-button {
		display: flex;
		flex-direction: column;
		align-items: center;
		padding: 1.5rem;
		background: white;
		border: 3px solid #667eea;
		border-radius: 16px;
		cursor: pointer;
		transition: all 0.2s;
		min-width: 120px;
	}

	.choice-button:hover {
		transform: translateY(-5px);
		box-shadow: 0 8px 20px rgba(102, 126, 234, 0.3);
		background: #f8f9ff;
	}

	.emoji {
		font-size: 3rem;
		margin-bottom: 0.5rem;
	}

	.label {
		font-size: 1rem;
		font-weight: bold;
		color: #333;
		text-transform: capitalize;
	}

	.result-screen {
		animation: fadeIn 0.5s;
	}

	@keyframes fadeIn {
		from {
			opacity: 0;
			transform: scale(0.9);
		}
		to {
			opacity: 1;
			transform: scale(1);
		}
	}

	.battle {
		display: flex;
		justify-content: space-around;
		align-items: center;
		margin: 2rem 0;
	}

	.player-choice {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 0.5rem;
	}

	.player-label {
		font-weight: bold;
		color: #667eea;
	}

	.choice-emoji {
		font-size: 4rem;
	}

	.choice-name {
		text-transform: capitalize;
		color: #666;
	}

	.vs {
		font-size: 1.5rem;
		font-weight: bold;
		color: #999;
	}

	.result {
		font-size: 2rem;
		color: #667eea;
		margin: 1.5rem 0;
	}

	.action-buttons {
		display: flex;
		gap: 1rem;
		justify-content: center;
		flex-wrap: wrap;
	}

	.action-button {
		padding: 1rem 2rem;
		font-size: 1rem;
		font-weight: bold;
		border: none;
		border-radius: 10px;
		cursor: pointer;
		transition: all 0.2s;
	}

	.play-again {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
	}

	.play-again:hover {
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(102, 126, 234, 0.4);
	}

	.reset {
		background: #f0f0f0;
		color: #333;
	}

	.reset:hover {
		background: #e0e0e0;
	}
</style>
