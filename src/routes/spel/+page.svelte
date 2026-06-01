<script>
	import { onMount } from 'svelte';

	let left = 0;
	let top = 0;

	let left2 = 1470;
	let top2 = 800;

	let containerWidth = 1920;
	let containerHeight = 860;

	const INITIAL_TIME = 25;
	let gameOver = false;
	let timeLeft = INITIAL_TIME;
	let timer;

	let dashReady = true;
	let dashCooldown = 0;
	const DASH_COOLDOWN_MS = 2500;
	const DASH_DIST = 120;

	const PLAYER_SIZE = 50;
	const PLATFORM_THICKNESS = 10;
	const GAP_SIZE = 150;
	const HORIZONTAL_PLATFORM_LENGTH = 225;
	const VERTICAL_PLATFORM_HEIGHT = 600;
	const BOTTOM_MARGIN = 115;

	function rectsOverlap(a, b) {
		return a.x < b.x + b.width && a.x + a.width > b.x && a.y < b.y + b.height && a.y + a.height > b.y;
	}

	function getPlatformRects() {
		const centerX = containerWidth / 2;
		const centerY = containerHeight / 2;
		const verticalPlatformX = centerX - PLATFORM_THICKNESS / 2;
		const verticalPlatformTop = containerHeight - BOTTOM_MARGIN - VERTICAL_PLATFORM_HEIGHT;
		const verticalGapTop = centerY - GAP_SIZE / 2;
		const verticalGapBottom = centerY + GAP_SIZE / 2;
		const horizontalPlatformY = centerY - PLATFORM_THICKNESS / 2;

		return [
			{
				x: verticalPlatformX,
				y: verticalPlatformTop,
				width: PLATFORM_THICKNESS,
				height: verticalGapTop - verticalPlatformTop,
			},
			{
				x: verticalPlatformX,
				y: verticalGapBottom,
				width: PLATFORM_THICKNESS,
				height: containerHeight - BOTTOM_MARGIN - verticalGapBottom,
			},
			{
				x: centerX - 300,
				y: horizontalPlatformY,
				width: HORIZONTAL_PLATFORM_LENGTH,
				height: PLATFORM_THICKNESS,
			},
			{
				x: centerX + 75,
				y: horizontalPlatformY,
				width: HORIZONTAL_PLATFORM_LENGTH,
				height: PLATFORM_THICKNESS,
			},
		];
	}

	function isBlocked(x, y) {
		if (x < 0) return true;
		if (x + PLAYER_SIZE > containerWidth) return true;
		if (y < 0) return true;
		if (y + PLAYER_SIZE > containerHeight) return true;

		const playerRect = { x, y, width: PLAYER_SIZE, height: PLAYER_SIZE };
		return getPlatformRects().some((platform) => rectsOverlap(playerRect, platform));
	}

	function checkCollision() {
		return !(
			left + 50 <= left2 ||
			left >= left2 + 50 ||
			top + 50 <= top2 ||
			top >= top2 + 50
		);
	}

	function startTimer() {
		clearInterval(timer);
		timer = setInterval(() => {
			if (gameOver) return;
			timeLeft -= 1;
			if (timeLeft <= 0) {
				gameOver = true;
				clearInterval(timer);
			}
		}, 1000);
	}

	function restart() {
		left = 0;
		top = 0;
		left2 = 1470;
		top2 = 800;
		timeLeft = INITIAL_TIME;
		gameOver = false;
		dashReady = true;
		dashCooldown = 0;
		startTimer();
	}

	const heldKeys = new Set();

	function normalizeKey(key) {
		return key === ' ' ? ' ' : key.toLowerCase();
	}

	function getP1Direction() {
		let dx = 0, dy = 0;
		if (heldKeys.has('w')) dy = -1;
		if (heldKeys.has('s')) dy = 1;
		if (heldKeys.has('a')) dx = -1;
		if (heldKeys.has('d')) dx = 1;
		return { dx, dy };
	}

	const handleKeydown = (event) => {
		const key = normalizeKey(event.key);
		if (key === ' ') event.preventDefault();
		heldKeys.add(key);

		if (key === ' ' && !gameOver && dashReady) {
			const { dx, dy } = getP1Direction();
			if (dx === 0 && dy === 0) return;

			dashReady = false;
			dashCooldown = DASH_COOLDOWN_MS;

			left = Math.max(0, Math.min(left + dx * DASH_DIST, containerWidth - 50));
			top = Math.max(0, Math.min(top + dy * DASH_DIST, containerHeight - 50));

			const interval = setInterval(() => {
				dashCooldown -= 50;
				if (dashCooldown <= 0) {
					dashCooldown = 0;
					dashReady = true;
					clearInterval(interval);
				}
			}, 50);
		}
	};

	const handleKeyup = (event) => {
		heldKeys.delete(normalizeKey(event.key));
	};

	function gameLoop() {
		if (!gameOver) {
			const speed1 = 5;
			const speed2 = 6;

			// Player 1
			if (heldKeys.has('w')) {
				if (!isBlocked(left, top - speed1)) top -= speed1;
			}
			if (heldKeys.has('s')) {
				if (!isBlocked(left, top + speed1)) top += speed1;
			}
			if (heldKeys.has('a')) {
				if (!isBlocked(left - speed1, top)) left -= speed1;
			}
			if (heldKeys.has('d')) {
				if (!isBlocked(left + speed1, top)) left += speed1;
			}

			// Player 2
			if (heldKeys.has('i')) {
				if (!isBlocked(left2, top2 - speed2)) top2 -= speed2;
			}
			if (heldKeys.has('k')) {
				if (!isBlocked(left2, top2 + speed2)) top2 += speed2;
			}
			if (heldKeys.has('j')) {
				if (!isBlocked(left2 - speed2, top2)) left2 -= speed2;
			}
			if (heldKeys.has('l')) {
				if (!isBlocked(left2 + speed2, top2)) left2 += speed2;
			}

			if (checkCollision()) {
				gameOver = true;
			}
		}

		requestAnimationFrame(gameLoop);
	}

	onMount(() => {
		window.addEventListener('keydown', handleKeydown);
		window.addEventListener('keyup', handleKeyup);
		startTimer();
		gameLoop();

		return () => {
			window.removeEventListener('keydown', handleKeydown);
			window.removeEventListener('keyup', handleKeyup);
			clearInterval(timer);
		};
	});

	$: dashBarWidth = dashReady ? 100 : Math.round((1 - dashCooldown / DASH_COOLDOWN_MS) * 100);
</script>

<main>
	<div class="game-area" bind:clientWidth={containerWidth} bind:clientHeight={containerHeight}>
		<platform class="y-top"></platform>
		<platform class="y-bottom"></platform>
		<platform class="x-left"></platform>
		<platform class="x-right"></platform>

		<div class="timer">{timeLeft}s</div>

		<div class="dash-hud">
			DASH [SPACE]
			<div class="dash-bar-bg">
				<div class="dash-bar" style="width: {dashBarWidth}%;"></div>
			</div>
		</div>

		{#if gameOver}
			<div class="overlay">
				<p>{timeLeft <= 0 ? 'Player 1 Wins!' : 'Player 2 Wins!'}</p>
				<button class="restart" on:click={restart}>Restart</button>
			</div>
		{/if}

		<div class="player1" style="left: {left}px; top: {top}px;"></div>
		<div class="player2" style="left: {left2}px; top: {top2}px;"></div>
	</div>
</main>

<style>
	.game-area {
		background-color: rgb(128, 128, 128);
		width: 100%;
		height: 860px;
		position: relative;
	}

	.timer {
		position: absolute;
		top: 20px;
		left: 50%;
		transform: translateX(-50%);
		font-size: 2rem;
		font-weight: bold;
		color: white;
		z-index: 5;
	}

	.dash-hud {
		position: absolute;
		bottom: 14px;
		left: 14px;
		color: white;
		font-size: 0.85rem;
		font-weight: bold;
		z-index: 5;
	}

	.dash-bar-bg {
		width: 90px;
		height: 8px;
		background: rgba(255, 255, 255, 0.3);
		border-radius: 4px;
		margin-top: 5px;
		overflow: hidden;
	}

	.dash-bar {
		height: 100%;
		background: #ff4444;
		border-radius: 4px;
		transition: width 0.05s linear;
	}

	.overlay {
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		background: rgba(0, 0, 0, 0.75);
		color: white;
		text-align: center;
		padding: 2rem 3rem;
		border-radius: 12px;
		z-index: 10;
	}

	.overlay p {
		font-size: 2rem;
		font-weight: bold;
		margin-bottom: 1rem;
	}

	.restart {
		font-size: 1.2rem;
		padding: 0.75rem 2rem;
		background: white;
		color: black;
		border: none;
		border-radius: 8px;
		cursor: pointer;
	}

	.restart:hover {
		background: rgb(220, 220, 220);
	}

	platform {
		background-color: black;
		position: absolute;
	}

	platform.y-top {
		width: 10px;
		left: 50%;
		transform: translateX(-50%);
		top: calc(860px - 115px - 600px);
		height: calc(50% - 75px - (860px - 115px - 600px));
	}

	platform.y-bottom {
		width: 10px;
		left: 50%;
		transform: translateX(-50%);
		top: calc(50% + 75px);
		bottom: 115px;
	}

	platform.x-left {
		width: 225px;
		height: 10px;
		left: calc(50% - 300px);
		top: 50%;
		transform: translateY(-50%);
	}

	platform.x-right {
		width: 225px;
		height: 10px;
		left: calc(50% + 75px);
		top: 50%;
		transform: translateY(-50%);
	}

	.player1 {
		background-color: red;
		width: 50px;
		height: 50px;
		position: absolute;
		z-index: 1;
	}

	.player2 {
		background-color: blue;
		width: 50px;
		height: 50px;
		position: absolute;
		z-index: 1;
	}
</style>