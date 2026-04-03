--- snake_game.html (原始)


+++ snake_game.html (修改后)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Snake Game</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            font-family: 'Arial', sans-serif;
        }

        .game-container {
            text-align: center;
        }

        h1 {
            color: #fff;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        #gameCanvas {
            border: 4px solid #4ecca3;
            border-radius: 10px;
            box-shadow: 0 0 20px rgba(78, 204, 163, 0.5);
            background-color: #0f0f23;
        }

        .score-board {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
            color: #fff;
            font-size: 18px;
        }

        .score-item {
            background: rgba(255, 255, 255, 0.1);
            padding: 10px 20px;
            border-radius: 8px;
            border: 2px solid #4ecca3;
        }

        .controls {
            margin-top: 20px;
            color: #aaa;
            font-size: 14px;
        }

        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: rgba(0, 0, 0, 0.9);
            padding: 40px;
            border-radius: 15px;
            border: 3px solid #4ecca3;
            display: none;
            z-index: 100;
        }

        .game-over h2 {
            color: #ff6b6b;
            margin-bottom: 20px;
        }

        .game-over p {
            color: #fff;
            margin-bottom: 20px;
        }

        .restart-btn {
            background: #4ecca3;
            color: #1a1a2e;
            border: none;
            padding: 12px 30px;
            font-size: 16px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s;
        }

        .restart-btn:hover {
            background: #45b393;
            transform: scale(1.05);
        }
    </style>
</head>
<body>
    <div class="game-container">
        <h1>🐍 Snake Game 🍎</h1>
        <canvas id="gameCanvas" width="600" height="600"></canvas>

        <div class="score-board">
            <div class="score-item">Score: <span id="score">0</span></div>
            <div class="score-item">High Score: <span id="highScore">0</span></div>
            <div class="score-item">Snake Size: <span id="snakeSize">3</span></div>
        </div>

        <div class="controls">
            Use Arrow Keys or WASD to control the snake<br>
            🍎 Red Apple = +10 points, +1 size<br>
            🍏 Green Apple = +20 points, +2 size<br>
            👑 Gold Apple = +50 points, +5 size (HUGE!)
        </div>

        <div class="game-over" id="gameOver">
            <h2>Game Over!</h2>
            <p>Your Score: <span id="finalScore">0</span></p>
            <button class="restart-btn" onclick="restartGame()">Play Again</button>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const gridSize = 20;
        const tileCount = canvas.width / gridSize;

        let snake = [];
        let direction = { x: 1, y: 0 };
        let nextDirection = { x: 1, y: 0 };
        let fruits = [];
        let goldApple = null;
        let score = 0;
        let highScore = localStorage.getItem('snakeHighScore') || 0;
        let gameSpeed = 150;
        let gameLoop;
        let goldAppleTimer = null;
        let goldAppleSpawnChance = 0.1;

        document.getElementById('highScore').textContent = highScore;

        function initGame() {
            snake = [
                { x: 5, y: 10 },
                { x: 4, y: 10 },
                { x: 3, y: 10 }
            ];
            direction = { x: 1, y: 0 };
            nextDirection = { x: 1, y: 0 };
            score = 0;
            fruits = [];
            goldApple = null;
            updateScore();
            spawnFruit();
            scheduleGoldApple();
        }

        function spawnFruit() {
            if (fruits.length < 3) {
                const fruit = {
                    x: Math.floor(Math.random() * tileCount),
                    y: Math.floor(Math.random() * tileCount),
                    type: Math.random() > 0.7 ? 'green' : 'red',
                    points: Math.random() > 0.7 ? 20 : 10,
                    growth: Math.random() > 0.7 ? 2 : 1
                };

                // Make sure fruit doesn't spawn on snake
                let valid = true;
                for (let segment of snake) {
                    if (segment.x === fruit.x && segment.y === fruit.y) {
                        valid = false;
                        break;
                    }
                }

                if (valid && !goldApple) {
                    fruits.push(fruit);
                } else if (valid) {
                    spawnFruit();
                }
            }
        }

        function spawnGoldApple() {
            if (!goldApple) {
                goldApple = {
                    x: Math.floor(Math.random() * tileCount),
                    y: Math.floor(Math.random() * tileCount),
                    points: 50,
                    growth: 5,
                    size: 3 // Much bigger than regular fruits
                };

                // Make sure it doesn't spawn on snake or other fruits
                let valid = true;
                for (let segment of snake) {
                    if (segment.x === goldApple.x && segment.y === goldApple.y) {
                        valid = false;
                        break;
                    }
                }

                for (let fruit of fruits) {
                    if (fruit.x === goldApple.x && fruit.y === goldApple.y) {
                        valid = false;
                        break;
                    }
                }

                if (!valid) {
                    spawnGoldApple();
                }
            }
        }

        function scheduleGoldApple() {
            if (goldAppleTimer) clearTimeout(goldAppleTimer);

            const delay = Math.random() * 10000 + 5000; // 5-15 seconds
            goldAppleTimer = setTimeout(() => {
                if (Math.random() < goldAppleSpawnChance) {
                    spawnGoldApple();
                }
                scheduleGoldApple();
            }, delay);
        }

        function updateScore() {
            document.getElementById('score').textContent = score;
            document.getElementById('snakeSize').textContent = snake.length;
        }

        function drawGame() {
            // Clear canvas
            ctx.fillStyle = '#0f0f23';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Draw grid
            ctx.strokeStyle = '#1a1a3e';
            ctx.lineWidth = 0.5;
            for (let i = 0; i <= tileCount; i++) {
                ctx.beginPath();
                ctx.moveTo(i * gridSize, 0);
                ctx.lineTo(i * gridSize, canvas.height);
                ctx.stroke();
                ctx.beginPath();
                ctx.moveTo(0, i * gridSize);
                ctx.lineTo(canvas.width, i * gridSize);
                ctx.stroke();
            }

            // Draw fruits
            for (let fruit of fruits) {
                if (fruit.type === 'red') {
                    // Red apple
                    ctx.fillStyle = '#ff4757';
                    ctx.beginPath();
                    ctx.arc(
                        fruit.x * gridSize + gridSize/2,
                        fruit.y * gridSize + gridSize/2,
                        gridSize/2 - 2,
                        0,
                        Math.PI * 2
                    );
                    ctx.fill();

                    // Apple stem
                    ctx.fillStyle = '#2ed573';
                    ctx.fillRect(
                        fruit.x * gridSize + gridSize/2 - 1,
                        fruit.y * gridSize + 2,
                        2,
                        4
                    );
                } else {
                    // Green apple
                    ctx.fillStyle = '#2ed573';
                    ctx.beginPath();
                    ctx.arc(
                        fruit.x * gridSize + gridSize/2,
                        fruit.y * gridSize + gridSize/2,
                        gridSize/2 - 2,
                        0,
                        Math.PI * 2
                    );
                    ctx.fill();

                    // Apple stem
                    ctx.fillStyle = '#ffa502';
                    ctx.fillRect(
                        fruit.x * gridSize + gridSize/2 - 1,
                        fruit.y * gridSize + 2,
                        2,
                        4
                    );
                }
            }

            // Draw gold apple (HUGE!)
            if (goldApple) {
                const centerX = goldApple.x * gridSize + gridSize/2;
                const centerY = goldApple.y * gridSize + gridSize/2;
                const radius = (gridSize * goldApple.size) / 2 - 2;

                // Glow effect
                const gradient = ctx.createRadialGradient(centerX, centerY, 0, centerX, centerY, radius);
                gradient.addColorStop(0, '#ffd700');
                gradient.addColorStop(0.5, '#ffa500');
                gradient.addColorStop(1, '#ff8c00');

                ctx.fillStyle = gradient;
                ctx.beginPath();
                ctx.arc(centerX, centerY, radius, 0, Math.PI * 2);
                ctx.fill();

                // Crown symbol
                ctx.fillStyle = '#fff';
                ctx.font = `${gridSize}px Arial`;
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText('👑', centerX, centerY);

                // Pulsing effect
                ctx.strokeStyle = '#ffd700';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(centerX, centerY, radius + 3 + Math.sin(Date.now() / 200) * 2, 0, Math.PI * 2);
                ctx.stroke();
            }

            // Draw snake
            for (let i = 0; i < snake.length; i++) {
                const segment = snake[i];

                if (i === 0) {
                    // Head
                    ctx.fillStyle = '#4ecca3';
                    ctx.fillRect(
                        segment.x * gridSize + 1,
                        segment.y * gridSize + 1,
                        gridSize - 2,
                        gridSize - 2
                    );

                    // Eyes
                    ctx.fillStyle = '#fff';
                    const eyeOffset = gridSize / 4;
                    const eyeSize = 4;

                    if (direction.x === 1) {
                        ctx.fillRect(segment.x * gridSize + gridSize - 6, segment.y * gridSize + 4, eyeSize, eyeSize);
                        ctx.fillRect(segment.x * gridSize + gridSize - 6, segment.y * gridSize + gridSize - 8, eyeSize, eyeSize);
                    } else if (direction.x === -1) {
                        ctx.fillRect(segment.x * gridSize + 2, segment.y * gridSize + 4, eyeSize, eyeSize);
                        ctx.fillRect(segment.x * gridSize + 2, segment.y * gridSize + gridSize - 8, eyeSize, eyeSize);
                    } else if (direction.y === -1) {
                        ctx.fillRect(segment.x * gridSize + 4, segment.y * gridSize + 2, eyeSize, eyeSize);
                        ctx.fillRect(segment.x * gridSize + gridSize - 8, segment.y * gridSize + 2, eyeSize, eyeSize);
                    } else {
                        ctx.fillRect(segment.x * gridSize + 4, segment.y * gridSize + gridSize - 6, eyeSize, eyeSize);
                        ctx.fillRect(segment.x * gridSize + gridSize - 8, segment.y * gridSize + gridSize - 6, eyeSize, eyeSize);
                    }
                } else {
                    // Body - gradient from head to tail
                    const intensity = 1 - (i / snake.length) * 0.5;
                    ctx.fillStyle = `rgba(78, 204, 163, ${intensity})`;
                    ctx.fillRect(
                        segment.x * gridSize + 2,
                        segment.y * gridSize + 2,
                        gridSize - 4,
                        gridSize - 4
                    );
                }
            }
        }

        function moveSnake() {
            direction = { ...nextDirection };

            const head = {
                x: snake[0].x + direction.x,
                y: snake[0].y + direction.y
            };

            // Check wall collision
            if (head.x < 0 || head.x >= tileCount || head.y < 0 || head.y >= tileCount) {
                gameOver();
                return;
            }

            // Check self collision
            for (let segment of snake) {
                if (head.x === segment.x && head.y === segment.y) {
                    gameOver();
                    return;
                }
            }

            snake.unshift(head);

            // Check fruit collision
            let ateFruit = false;
            for (let i = fruits.length - 1; i >= 0; i--) {
                if (head.x === fruits[i].x && head.y === fruits[i].y) {
                    score += fruits[i].points;
                    // Grow snake by adding segments
                    for (let j = 0; j < fruits[i].growth; j++) {
                        const tail = snake[snake.length - 1];
                        snake.push({ ...tail });
                    }
                    fruits.splice(i, 1);
                    ateFruit = true;
                    updateScore();
                    spawnFruit();
                    break;
                }
            }

            // Check gold apple collision
            if (goldApple && head.x === goldApple.x && head.y === goldApple.y) {
                score += goldApple.points;
                // Grow snake significantly
                for (let j = 0; j < goldApple.growth; j++) {
                    const tail = snake[snake.length - 1];
                    snake.push({ ...tail });
                }
                goldApple = null;
                ateFruit = true;
                updateScore();

                // Update high score
                if (score > highScore) {
                    highScore = score;
                    localStorage.setItem('snakeHighScore', highScore);
                    document.getElementById('highScore').textContent = highScore;
                }
            }

            if (!ateFruit) {
                snake.pop();
            }
        }

        function gameOver() {
            clearInterval(gameLoop);
            if (goldAppleTimer) clearTimeout(goldAppleTimer);
            document.getElementById('finalScore').textContent = score;
            document.getElementById('gameOver').style.display = 'block';
        }

        function restartGame() {
            document.getElementById('gameOver').style.display = 'none';
            initGame();
            gameLoop = setInterval(() => {
                moveSnake();
                drawGame();
            }, gameSpeed);
        }

        // Keyboard controls
        document.addEventListener('keydown', (e) => {
            switch(e.key) {
                case 'ArrowUp':
                case 'w':
                case 'W':
                    if (direction.y !== 1) {
                        nextDirection = { x: 0, y: -1 };
                    }
                    break;
                case 'ArrowDown':
                case 's':
                case 'S':
                    if (direction.y !== -1) {
                        nextDirection = { x: 0, y: 1 };
                    }
                    break;
                case 'ArrowLeft':
                case 'a':
                case 'A':
                    if (direction.x !== 1) {
                        nextDirection = { x: -1, y: 0 };
                    }
                    break;
                case 'ArrowRight':
                case 'd':
                case 'D':
                    if (direction.x !== -1) {
                        nextDirection = { x: 1, y: 0 };
                    }
                    break;
            }
        });

        // Start game
        initGame();
        drawGame();
        gameLoop = setInterval(() => {
            moveSnake();
            drawGame();
        }, gameSpeed);
    </script>
</body>
</html>
