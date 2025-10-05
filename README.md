<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>2 Player Ping Pong</title>
    <style>
        body { background: #222; color: #fff; margin: 0; overflow: hidden; }
        canvas { display: block; margin: 0 auto; background: #111; }
        #controls {
            text-align: center;
            margin: 10px 0;
            font-family: Arial, sans-serif;
        }
        button {
            margin: 0 10px;
            padding: 8px 16px;
            font-size: 16px;
            border: none;
            border-radius: 4px;
            background: #444;
            color: #fff;
            cursor: pointer;
        }
        button:hover { background: #666; }
    </style>
</head>
<body>
    <div id="controls">
        <button id="restartBtn">Restart</button>
        <button id="pauseBtn">Pause</button>
    </div>
    <canvas id="game" width="800" height="500"></canvas>
    <script>
        const canvas = document.getElementById('game');
        const ctx = canvas.getContext('2d');

        // Game constants
        const PADDLE_WIDTH = 12, PADDLE_HEIGHT = 80, PADDLE_SPEED = 6;
        const BALL_SIZE = 14, BALL_START_SPEED = 3, BALL_SPEED_INC = 0.25, BALL_MAX_SPEED = 12;
        const WIN_SCORE = 10;

        // Game state
        let leftPaddle = { x: 30, y: canvas.height/2 - PADDLE_HEIGHT/2, dy: 0 };
        let rightPaddle = { x: canvas.width-30-PADDLE_WIDTH, y: canvas.height/2 - PADDLE_HEIGHT/2, dy: 0 };
        let ball = { x: canvas.width/2, y: canvas.height/2, dx: BALL_START_SPEED, dy: BALL_START_SPEED, speed: BALL_START_SPEED };
        let leftScore = 0, rightScore = 0;
        let paused = false, running = true;

        function resetBall(direction = 1) {
            ball.x = canvas.width/2;
            ball.y = canvas.height/2;
            ball.speed = BALL_START_SPEED;
            // Randomize angle a bit
            let angle = (Math.random() * 0.6 - 0.3) + (direction > 0 ? 0 : Math.PI);
            ball.dx = Math.cos(angle) * ball.speed * direction;
            ball.dy = Math.sin(angle) * ball.speed;
        }

        function drawRect(x, y, w, h, color="#fff") {
            ctx.fillStyle = color;
            ctx.fillRect(x, y, w, h);
        }

        function draw() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);

            // Middle line
            ctx.setLineDash([8, 8]);
            ctx.strokeStyle = "#888";
            ctx.beginPath();
            ctx.moveTo(canvas.width/2, 0);
            ctx.lineTo(canvas.width/2, canvas.height);
            ctx.stroke();
            ctx.setLineDash([]);

            // Paddles
            drawRect(leftPaddle.x, leftPaddle.y, PADDLE_WIDTH, PADDLE_HEIGHT);
            drawRect(rightPaddle.x, rightPaddle.y, PADDLE_WIDTH, PADDLE_HEIGHT);

            // Ball
            drawRect(ball.x, ball.y, BALL_SIZE, BALL_SIZE);

            // Scores
            ctx.font = "40px Arial";
            ctx.textAlign = "center";
            ctx.fillStyle = "#fff";
            ctx.fillText(leftScore, canvas.width/2 - 60, 50);
            ctx.fillText(rightScore, canvas.width/2 + 60, 50);

            // Pause message
            if (paused) {
                ctx.font = "bold 48px Arial";
                ctx.fillStyle = "#ff0";
                ctx.fillText("Paused", canvas.width/2, canvas.height/2);
            }
            // Win message
            if (!running) {
                ctx.font = "bold 40px Arial";
                ctx.fillStyle = "#0f0";
                let winner = leftScore >= WIN_SCORE ? "Left Player Wins!" : "Right Player Wins!";
                ctx.fillText(winner, canvas.width/2, canvas.height/2);
            }
        }

        function update() {
            if (paused || !running) return;

            // Move paddles
            leftPaddle.y += leftPaddle.dy;
            rightPaddle.y += rightPaddle.dy;

            // Clamp paddles
            leftPaddle.y = Math.max(0, Math.min(canvas.height - PADDLE_HEIGHT, leftPaddle.y));
            rightPaddle.y = Math.max(0, Math.min(canvas.height - PADDLE_HEIGHT, rightPaddle.y));

            // Move ball
            ball.x += ball.dx;
            ball.y += ball.dy;

            // Ball collision with top/bottom
            if (ball.y <= 0 || ball.y + BALL_SIZE >= canvas.height) {
                ball.dy = -ball.dy;
                ball.y = Math.max(0, Math.min(canvas.height - BALL_SIZE, ball.y));
            }

            // Ball collision with paddles
            // Left paddle
            if (
                ball.x <= leftPaddle.x + PADDLE_WIDTH &&
                ball.x >= leftPaddle.x &&
                ball.y + BALL_SIZE >= leftPaddle.y &&
                ball.y <= leftPaddle.y + PADDLE_HEIGHT
            ) {
                ball.x = leftPaddle.x + PADDLE_WIDTH;
                ball.dx = Math.abs(ball.dx);
                // Add speed
                if (ball.speed < BALL_MAX_SPEED) ball.speed += BALL_SPEED_INC;
                let angle = ((ball.y + BALL_SIZE/2) - (leftPaddle.y + PADDLE_HEIGHT/2)) / (PADDLE_HEIGHT/2) * 0.5;
                let speed = ball.speed;
                ball.dx = speed * Math.cos(angle);
                ball.dy = speed * Math.sin(angle);
            }
            // Right paddle
            if (
                ball.x + BALL_SIZE >= rightPaddle.x &&
                ball.x + BALL_SIZE <= rightPaddle.x + PADDLE_WIDTH &&
                ball.y + BALL_SIZE >= rightPaddle.y &&
                ball.y <= rightPaddle.y + PADDLE_HEIGHT
            ) {
                ball.x = rightPaddle.x - BALL_SIZE;
                ball.dx = -Math.abs(ball.dx);
                // Add speed
                if (ball.speed < BALL_MAX_SPEED) ball.speed += BALL_SPEED_INC;
                let angle = ((ball.y + BALL_SIZE/2) - (rightPaddle.y + PADDLE_HEIGHT/2)) / (PADDLE_HEIGHT/2) * 0.5;
                let speed = ball.speed;
                ball.dx = -speed * Math.cos(angle);
                ball.dy = speed * Math.sin(angle);
            }

            // Score
            if (ball.x < 0) {
                rightScore++;
                if (rightScore >= WIN_SCORE) {
                    running = false;
                } else {
                    resetBall(1);
                }
            }
            if (ball.x > canvas.width) {
                leftScore++;
                if (leftScore >= WIN_SCORE) {
                    running = false;
                } else {
                    resetBall(-1);
                }
            }
        }

        function gameLoop() {
            update();
            draw();
            requestAnimationFrame(gameLoop);
        }

        // Controls
        document.addEventListener('keydown', e => {
            if (!running) return;
            switch (e.key.toLowerCase()) {
                // Left paddle: W/S
                case 'w': leftPaddle.dy = -PADDLE_SPEED; break;
                case 's': leftPaddle.dy = PADDLE_SPEED; break;
                // Right paddle: O/L
                case 'o': rightPaddle.dy = -PADDLE_SPEED; break;
                case 'l': rightPaddle.dy = PADDLE_SPEED; break;
                // Pause: Space
                case ' ': paused = !paused; break;
            }
        });
        document.addEventListener('keyup', e => {
            switch (e.key.toLowerCase()) {
                case 'w':
                case 's': leftPaddle.dy = 0; break;
                case 'o':
                case 'l': rightPaddle.dy = 0; break;
            }
        });

        // Buttons
        document.getElementById('restartBtn').onclick = () => {
            leftScore = 0; rightScore = 0;
            leftPaddle.y = canvas.height/2 - PADDLE_HEIGHT/2;
            rightPaddle.y = canvas.height/2 - PADDLE_HEIGHT/2;
            running = true;
            paused = false;
            resetBall(Math.random() < 0.5 ? 1 : -1);
        };
        document.getElementById('pauseBtn').onclick = () => {
            if (running) paused = !paused;
        };

        // Start game
        resetBall(Math.random() < 0.5 ? 1 : -1);
        gameLoop();
    </script>
</body>

</html>
