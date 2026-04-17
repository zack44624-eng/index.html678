# index.html678
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>小恐龍：進化挑戰</title>
    <style>
        body { margin: 0; padding: 0; display: flex; justify-content: center; align-items: center; height: 100vh; background-color: #f0f0f0; font-family: 'Courier New', monospace; overflow: hidden; touch-action: manipulation; }
        #game-container { position: relative; width: 800px; height: 250px; background-color: white; border-bottom: 2px solid #535353; overflow: hidden; box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
        
        /* 恐龍 - 預設灰色方塊保險 */
        #dino { 
            position: absolute; bottom: 0; left: 50px; width: 44px; height: 47px; 
            background-size: contain; background-repeat: no-repeat;
            background-color: #535353; 
            z-index: 10; transition: filter 0.3s;
        }
        
        /* 進化濾鏡 (無無敵) */
        .evo-gold { filter: drop-shadow(0 0 8px #FFD700) sepia(0.5) brightness(1.2); }
        .evo-flame { filter: drop-shadow(0 0 12px #ff4757) hue-rotate(-20deg) saturate(2); }

        /* 障礙物 */
        .obstacle { position: absolute; bottom: 0; z-index: 5; background-size: contain; background-repeat: no-repeat; background-color: #535353; }
        .bird { bottom: 65px; }

        /* UI */
        #ui-layer { position: absolute; top: 10px; width: 100%; display: flex; justify-content: space-between; padding: 0 20px; box-sizing: border-box; z-index: 15; color: #535353; font-weight: bold; }
        #message { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; display: none; z-index: 20; background: rgba(255,255,255,0.95); padding: 20px; border: 2px solid #535353; border-radius: 8px; }
    </style>
</head>
<body>

    <div id="game-container">
        <div id="ui-layer">
            <div id="evo-status">狀態: 幼年體</div>
            <div id="score">SCORE: 00000</div>
        </div>
        <div id="dino"></div>
        <div id="message">
            <h1>GAME OVER</h1>
            <p>點擊或按下 [空白鍵] 重啟</p>
        </div>
    </div>

<script>
    // --- 1. 設定圖片路徑 (已修改為根目錄) ---
    const imgFiles = {
        dino: './dino.png',
        cactus: './cactus.png',
        bird: './bird.png'
    };

    const images = {};
    Object.entries(imgFiles).forEach(([key, src]) => {
        const img = new Image();
        img.src = src;
        img.onload = () => { 
            images[key] = src;
            if(key === 'dino') document.getElementById('dino').style.backgroundImage = `url(${src})`;
        };
        img.onerror = () => console.log(`${key} 圖片讀取失敗，使用色塊模式`);
    });

    // --- 2. 遊戲參數 ---
    const container = document.getElementById('game-container');
    const dinoElement = document.getElementById('dino');
    const scoreElement = document.getElementById('score');
    const evoStatusElement = document.getElementById('evo-status');
    const messageElement = document.getElementById('message');

    let isRunning = true;
    let score = 0;
    let gameSpeed = 6;
    let currentEvo = 'normal';
    let dino = { x: 50, y: 0, vy: 0, w: 40, h: 43, jumping: false };
    let obstacles = [];
    let obsTimer = 0;

    // --- 3. 控制邏輯 ---
    const action = () => {
        if (!isRunning) { location.reload(); return; }
        if (!dino.jumping) { dino.vy = -15; dino.jumping = true; }
    };
    window.addEventListener('keydown', (e) => { if (e.code === 'Space' || e.code === 'ArrowUp') action(); });
    container.addEventListener('touchstart', (e) => { e.preventDefault(); action(); });

    // --- 4. 主迴圈 ---
    function loop() {
        if (!isRunning) return;

        // 物理更新
        dino.vy += 0.8;
        dino.y -= dino.vy;
        if (dino.y <= 0) { dino.y = 0; dino.vy = 0; dino.jumping = false; }
        dinoElement.style.bottom = dino.y + 'px';

        // 分數與進化 (取消無敵)
        score += 0.15;
        let s = Math.floor(score);
        scoreElement.innerText = 'SCORE: ' + s.toString().padStart(5, '0');
        
        if (s >= 1000 && currentEvo !== 'flame') {
            currentEvo = 'flame';
            dinoElement.className = 'evo-flame';
            evoStatusElement.innerText = '狀態: 火焰型態 (無無敵)';
            evoStatusElement.style.color = '#ff4757';
        } else if (s >= 500 && s < 1000 && currentEvo !== 'gold') {
            currentEvo = 'gold';
            dinoElement.className = 'evo-gold';
            evoStatusElement.innerText = '狀態: 金色覺醒';
            evoStatusElement.style.color = '#FFD700';
        }

        // 障礙物生成與碰撞
        if (++obsTimer > (100 - gameSpeed)) {
            spawnObstacle();
            obsTimer = 0;
            if (gameSpeed < 15) gameSpeed += 0.05; // 難度緩慢上升
        }

        for (let i = obstacles.length - 1; i >= 0; i--) {
            let o = obstacles[i];
            o.x -= gameSpeed;
            o.el.style.left = o.x + 'px';

            // 碰撞檢查
            if (checkHit(dino, o)) gameOver();

            if (o.x < -100) {
                container.removeChild(o.el);
                obstacles.splice(i, 1);
            }
        }

        requestAnimationFrame(loop);
    }

    function spawnObstacle() {
        const isBird = Math.random() > 0.8;
        const o = {
            x: 800,
            y: isBird ? 75 : 0,
            w: isBird ? 45 : 30,
            h: isBird ? 35 : 50,
            el: document.createElement('div')
        };
        o.el.className = 'obstacle' + (isBird ? ' bird' : '');
        o.el.style.width = o.w + 'px';
        o.el.style.height = o.h + 'px';
        o.el.style.bottom = o.y + 'px';
        o.el.style.left = o.x + 'px';
        
        const imgKey = isBird ? 'bird' : 'cactus';
        if (images[imgKey]) o.el.style.backgroundImage = `url(${images[imgKey]})`;
        
        container.appendChild(o.el);
        obstacles.push(o);
    }

    function checkHit(d, o) {
        const p = 10; // 內縮判定範圍，手感更寬容
        return d.x + p < o.x + o.w - p &&
               d.x + d.w - p > o.x + p &&
               d.y + p < o.y + o.h - p &&
               d.y + d.h - p > o.y + p;
    }

    function gameOver() {
        isRunning = false;
        messageElement.style.display = 'block';
    }

    loop();
</script>
</body>
</html>
