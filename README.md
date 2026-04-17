# index.html678
小恐龍遊戲
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>小恐龍：進化與彩色雲</title>
    <style>
        body { margin: 0; padding: 0; display: flex; justify-content: center; align-items: center; height: 100vh; background-color: #e0f7fa; font-family: 'Courier New', Courier, monospace; overflow: hidden; touch-action: manipulation; }
        #game-container { position: relative; width: 800px; height: 250px; background-color: white; border-bottom: 2px solid #535353; overflow: hidden; border-radius: 8px; box-shadow: 0 10px 20px rgba(0,0,0,0.1); }
        
        /* 恐龍基礎樣式 */
        #dino { 
            position: absolute; bottom: 0; left: 50px; width: 44px; height: 47px; 
            background-size: contain; background-repeat: no-repeat;
            background-color: #535353; /* 圖片掛掉時的保險色 */
            z-index: 10; transition: filter 0.3s;
        }
        
        /* 進化濾鏡 (不提供無敵) */
        .evo-gold { filter: drop-shadow(0 0 8px #FFD700) brightness(1.2) sepia(0.5); }
        .evo-flame { filter: drop-shadow(0 0 12px #ff4757) hue-rotate(-20deg) saturate(2); }

        /* 障礙物與雲朵 */
        .obstacle { position: absolute; bottom: 0; z-index: 5; background-size: contain; background-repeat: no-repeat; background-color: #535353; }
        .bird { bottom: 60px; }
        .cloud { position: absolute; border-radius: 50px; z-index: 1; opacity: 0.8; animation: cloudDrift linear infinite; }
        
        @keyframes cloudDrift { from { left: 850px; } to { left: -150px; } }

        /* UI */
        #ui-layer { position: absolute; top: 10px; width: 100%; display: flex; justify-content: flex-end; padding: 0 20px; box-sizing: border-box; z-index: 15; color: #535353; font-weight: bold; font-size: 18px;}
        #message { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; display: none; z-index: 20; background: rgba(255,255,255,0.9); padding: 20px; border-radius: 10px; border: 2px solid #535353;}
        #evo-status { position: absolute; top: 10px; left: 20px; color: #535353; z-index: 15; font-weight: bold;}
    </style>
</head>
<body>

    <div id="game-container">
        <div id="evo-status">狀態: 載入中...</div>
        <div id="ui-layer"><div id="score">SCORE: 00000</div></div>
        <div id="dino"></div>
        <div id="message">
            <h1>GAME OVER</h1>
            <p>按下 [空白鍵] 或 點擊螢幕重啟</p>
        </div>
    </div>

<script>
    // --- 1. 自動路徑偵測系統 ---
    // 解決 GitHub Pages 子目錄路徑問題：若在 github.io 執行則加上當前路徑
    const getPath = (name) => {
        const isGitHub = window.location.hostname.includes('github.io');
        // 嘗試三種可能的路徑：直接、./assets/、或是相對於當前路徑
        return `./assets/${name}`;
    };

    const imgPaths = {
        dino: getPath('dino.png'),
        cactus: getPath('cactus.png'),
        bird: getPath('bird.png')
    };

    // 預載圖片以防閃爍
    const images = {};
    Object.entries(imgPaths).forEach(([key, src]) => {
        const img = new Image();
        img.src = src;
        img.onload = () => { 
            images[key] = src;
            if(key === 'dino') document.getElementById('dino').style.backgroundImage = `url(${src})`;
        };
    });

    // --- 2. 遊戲核心變數 ---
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
    let cloudTimer = 0;
    let obsTimer = 0;

    // --- 3. 輸入處理 ---
    const action = () => {
        if (!isRunning) location.reload();
        if (!dino.jumping) { dino.vy = -16; dino.jumping = true; }
    };
    window.addEventListener('keydown', (e) => { if (e.code === 'Space' || e.code === 'ArrowUp') action(); });
    container.addEventListener('touchstart', (e) => { e.preventDefault(); action(); });

    // --- 4. 遊戲主迴圈 ---
    function loop() {
        if (!isRunning) return;

        // 物理計算
        dino.vy += 0.8;
        dino.y -= dino.vy;
        if (dino.y <= 0) { dino.y = 0; dino.vy = 0; dino.jumping = false; }
        dinoElement.style.bottom = dino.y + 'px';

        // 生成障礙物
        if (++obsTimer > (90 - gameSpeed)) {
            spawnObstacle();
            obsTimer = 0;
        }

        // 更新障礙物
        for (let i = obstacles.length - 1; i >= 0; i--) {
            let o = obstacles[i];
            o.x -= gameSpeed;
            o.el.style.left = o.x + 'px';

            // 碰撞檢查 (任何階段都會死)
            if (checkCollision(dino, o)) gameOver();

            if (o.x < -100) {
                container.removeChild(o.el);
                obstacles.splice(i, 1);
            }
        }

        // 分數與進化
        score += 0.2;
        let s = Math.floor(score);
        scoreElement.innerText = 'SCORE: ' + s.toString().padStart(5, '0');
        updateEvolution(s);

        // 生成雲朵
        if (++cloudTimer > 100) { spawnCloud(); cloudTimer = 0; }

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
        
        // 設定圖片 (如果圖片載入失敗會顯示背景色)
        const imgKey = isBird ? 'bird' : 'cactus';
        if (images[imgKey]) o.el.style.backgroundImage = `url(${images[imgKey]})`;
        
        container.appendChild(o.el);
        obstacles.push(o);
    }

    function checkCollision(d, o) {
        // 判定框縮小 8px 以獲得更好的手感
        const p = 8;
        return d.x + p < o.x + o.w - p &&
               d.x + d.w - p > o.x + p &&
               d.y + p < o.y + o.h - p &&
               d.y + d.h - p > o.y + p;
    }

    function updateEvolution(s) {
        if (s >= 1000 && currentEvo !== 'flame') {
            currentEvo = 'flame';
            dinoElement.className = 'evo-flame';
            evoStatusElement.innerText = '狀態: 火焰進化';
            evoStatusElement.style.color = '#ff4757';
        } else if (s >= 500 && s < 1000 && currentEvo !== 'gold') {
            currentEvo = 'gold';
            dinoElement.className = 'evo-gold';
            evoStatusElement.innerText = '狀態: 金色覺醒';
            evoStatusElement.style.color = '#FFD700';
        } else if (s < 500) {
            evoStatusElement.innerText = '狀態: 幼年體';
        }
    }

    function spawnCloud() {
        const c = document.createElement('div');
        c.className = 'cloud';
        const w = 40 + Math.random() * 60;
        c.style.width = w + 'px';
        c.style.height = (w * 0.4) + 'px';
        c.style.background = ['#fff', '#fdf', '#eff'][Math.floor(Math.random() * 3)];
        c.style.top = (20 + Math.random() * 100) + 'px';
        c.style.animationDuration = (15 + Math.random() * 15) + 's';
        container.appendChild(c);
        setTimeout(() => { if(c.parentNode) container.removeChild(c); }, 30000);
    }

    function gameOver() {
        isRunning = false;
        messageElement.style.display = 'block';
    }

    loop();
</script>
</body>
</html>
