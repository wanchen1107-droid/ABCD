# ABCD
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <title>專業版：進階像素恐龍跑酷</title>
    <style>
        body {
            margin: 0;
            background: #f7f7f7;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            font-family: 'Courier New', Courier, monospace;
            overflow: hidden;
        }
        #game-container {
            position: relative;
            width: 600px;
            height: 150px;
            background: #fff;
            border-bottom: 2px solid #535353;
            overflow: hidden;
        }
        #dino {
            position: absolute;
            bottom: 0;
            left: 50px;
            width: 44px;
            height: 47px;
            /* 預設圖片 */
            background-image: url('dino.png'); 
            background-size: contain;
            background-repeat: no-repeat;
            transition: filter 0.3s ease;
        }
        #score {
            position: absolute;
            right: 10px;
            top: 10px;
            font-size: 20px;
            color: #535353;
        }
        .cactus {
            position: absolute;
            bottom: 0;
            width: 20px;
            height: 40px;
            background-color: #535353;
        }
        /* 特效樣式 */
        .golden-dino {
            filter: brightness(1.2) sepia(1) saturate(10) hue-rotate(10deg) drop-shadow(0 0 5px gold);
        }
        .fire-dino {
            filter: drop-shadow(0 0 10px #FF4500) saturate(5) hue-rotate(-20deg) contrast(1.5);
            animation: flicker 0.1s infinite;
        }
        @keyframes flicker {
            0% { opacity: 0.9; }
            50% { opacity: 1; }
            100% { opacity: 0.9; }
        }
    </style>
</head>
<body>

<div id="game-container">
    <div id="score">Score: 0</div>
    <div id="dino"></div>
</div>

<script>
    const dino = document.getElementById('dino');
    const container = document.getElementById('game-container');
    const scoreElement = document.getElementById('score');

    // 遊戲參數
    let score = 0;
    let isJumping = false;
    let gravity = 0.9;
    let position = 0;
    let gameActive = true;
    let currentSpeed = 10; // 初始速度

    // --- 功能 1：跳躍邏輯 ---
    function control(e) {
        if (e.code === 'Space') {
            if (!isJumping) jump();
        }
    }
    document.addEventListener('keydown', control);

    function jump() {
        isJumping = true;
        let count = 0;
        let timerId = setInterval(function () {
            // 下落
            if (count === 15) {
                clearInterval(timerId);
                let downTimerId = setInterval(function () {
                    if (count === 0) {
                        clearInterval(downTimerId);
                        isJumping = false;
                    }
                    position -= 5;
                    count--;
                    position = position * gravity;
                    dino.style.bottom = position + 'px';
                }, 20);
            }
            // 上跳
            position += 30;
            count++;
            position = position * gravity;
            dino.style.bottom = position + 'px';
        }, 20);
    }

    // --- 功能 2：生成障礙物與隨機速度控制 ---
    function generateCactus() {
        if (!gameActive) return;

        let cactusPosition = 600;
        const cactus = document.createElement('div');
        cactus.classList.add('cactus');
        container.appendChild(cactus);
        cactus.style.left = cactusPosition + 'px';

        // 隨機速度邏輯：每當新障礙物出現時，隨機設定移動速度 (5 到 15 之間)
        currentSpeed = Math.random() * 10 + 5;
        console.log(`[Engine] 當前移動速度: ${currentSpeed.toFixed(2)}`);

        let timerId = setInterval(function () {
            // 碰撞檢測
            if (cactusPosition > 50 && cactusPosition < 90 && position < 40) {
                clearInterval(timerId);
                gameActive = false;
                alert('Game Over! 分數: ' + Math.floor(score));
                location.reload();
            }

            cactusPosition -= currentSpeed;
            cactus.style.left = cactusPosition + 'px';

            if (cactusPosition < -20) {
                clearInterval(timerId);
                container.removeChild(cactus);
                if (gameActive) generateCactus();
            }
        }, 20);
    }

    // --- 功能 3：分數更新與形態轉換整合 ---
    function updateScore() {
        if (!gameActive) return;
        score += 0.2;
        const displayScore = Math.floor(score);
        scoreElement.innerText = `Score: ${displayScore}`;

        // 500 分變成金色
        if (displayScore >= 500 && displayScore < 1000) {
            dino.className = 'golden-dino';
        } 
        // 1000 分變成火焰
        else if (displayScore >= 1000) {
            dino.className = 'fire-dino';
        } else {
            dino.className = '';
        }

        requestAnimationFrame(updateScore);
    }

    // 啟動遊戲
    generateCactus();
    updateScore();

</script>
</body>
</html>
