<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>水密隔艙互動模擬器 - 航海安全教材</title>
    <style>
        :root {
            --sea-color: #1e90ff;
            --hull-color: #8B4513;
            --wood-light: #D2B48C;
        }
        body { font-family: "Microsoft JhengHei", sans-serif; background: #f4f7f6; display: flex; flex-direction: column; align-items: center; padding: 20px; }
        .card { background: white; padding: 30px; border-radius: 20px; box-shadow: 0 10px 30px rgba(0,0,0,0.1); width: 100%; max-width: 700px; text-align: center; }
        
        /* 模擬顯示區 */
        #scene {
            width: 100%;
            height: 250px;
            background: linear-gradient(to bottom, #87CEEB 65%, var(--sea-color) 65%);
            border-radius: 15px;
            position: relative;
            overflow: hidden;
            margin: 20px 0;
            border: 3px solid #ddd;
        }

        .ship {
            position: absolute;
            left: 50%;
            top: 65%;
            width: 400px;
            height: 100px;
            background: var(--hull-color);
            border-radius: 0 0 80px 80px;
            transform: translate(-50%, -50%);
            display: flex;
            overflow: hidden;
            border: 4px solid #5D2E0A;
            transition: all 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .compartment {
            flex: 1;
            border-right: 2px solid #5D2E0A;
            position: relative;
            background: var(--wood-light);
        }

        .water-fill {
            position: absolute;
            bottom: 0;
            width: 100%;
            background: rgba(0, 105, 148, 0.85);
            height: 0%;
            transition: height 0.6s ease;
        }

        /* 控制面板 */
        .controls { background: #f9f9f9; padding: 20px; border-radius: 15px; border: 1px solid #eee; }
        .mode-selector { margin-bottom: 15px; font-size: 1.1em; }
        .slider-container { margin: 20px 0; }
        input[type=range] { width: 100%; height: 10px; cursor: pointer; }
        
        .status-badge {
            display: inline-block;
            padding: 8px 20px;
            border-radius: 50px;
            font-weight: bold;
            margin-top: 10px;
            transition: 0.3s;
        }
        .safe { background: #d4edda; color: #155724; }
        .warning { background: #fff3cd; color: #856404; }
        .danger { background: #f8d7da; color: #721c24; }
    </style>
</head>
<body>

    <div class="card">
        <h1>🚢 水密隔艙互動教材</h1>
        <p>透過滑桿模擬船體受損，對比有無隔艙的安全性差異。</p>

        <div id="scene">
            <div id="shipObj" class="ship">
                <div class="compartment"><div id="w1" class="water-fill"></div></div>
                <div class="compartment"><div id="w2" class="water-fill"></div></div>
                <div class="compartment"><div id="w3" class="water-fill"></div></div>
                <div class="compartment"><div id="w4" class="water-fill"></div></div>
                <div class="compartment"><div id="w5" class="water-fill"></div></div>
            </div>
        </div>

        <div class="controls">
            <div class="mode-selector">
                <strong>船體結構：</strong>
                <input type="radio" name="mode" value="yes" id="m1" checked onchange="update()"> <label for="m1">水密隔艙 (現代)</label>
                &nbsp;
                <input type="radio" name="mode" value="no" id="m2" onchange="update()"> <label for="m2">無隔艙 (傳統)</label>
            </div>

            <div class="slider-container">
                <label id="levelLabel"><b>受損程度：完好無損</b></label><br><br>
                <input type="range" id="damageSlider" min="0" max="5" value="0" oninput="update()">
            </div>

            <div id="statusLabel" class="status-badge safe">狀態：正常航行</div>
        </div>

        <div style="text-align: left; margin-top: 20px; color: #555; line-height: 1.6;">
            <strong>📘 教學重點：</strong>
            <ul>
                <li><b>水密隔艙：</b>即使局部受損（如 1-2 艙），剩餘浮力仍能支撐船隻。</li>
                <li><b>無隔艙設計：</b>一旦破洞，水會流向全船，導致迅速沉沒。</li>
            </ul>
        </div>
    </div>

    <script>
        function update() {
            const slider = document.getElementById('damageSlider');
            const damage = parseInt(slider.value);
            const isModern = document.getElementById('m1').checked;
            const ship = document.getElementById('shipObj');
            const status = document.getElementById('statusLabel');
            const label = document.getElementById('levelLabel');

            // 更新文字
            const levels = ["完好無損", "輕微滲水 (1 艙)", "中度受損 (2 艙)", "嚴重進水 (3 艙)", "極度危險 (4 艙)", "完全毀損 (5 艙)"];
            label.innerHTML = `<b>受損程度：${levels[damage]}</b>`;

            // 更新各艙進水狀況
            for (let i = 1; i <= 5; i++) {
                const w = document.getElementById('w' + i);
                if (isModern) {
                    w.style.height = (i <= damage) ? "100%" : "0%";
                } else {
                    w.style.height = (damage > 0) ? "100%" : "0%";
                }
            }

            // 更新船隻物理模擬
            let tilt = 0;
            let sink = 0;

            if (!isModern && damage > 0) {
                // 無隔艙模式：一格壞全船沈
                tilt = 0;
                sink = 120;
                status.innerText = "狀態：災難！全船進水沈沒";
                status.className = "status-badge danger";
            } else {
                // 有隔艙模式
                tilt = damage * 6; // 隨進水量傾斜
                sink = damage * 15; // 隨進水量下沉
                
                if (damage === 0) {
                    status.innerText = "狀態：正常航行";
                    status.className = "status-badge safe";
                } else if (damage <= 2) {
                    status.innerText = "狀態：局部受損，維持浮力";
                    status.className = "status-badge warning";
                } else {
                    status.innerText = "狀態：危險！請立即維修";
                    status.className = "status-badge danger";
                }
            }

            ship.style.transform = `translate(-50%, calc(-50% + ${sink}px)) rotate(${tilt}deg)`;
        }
    </script>
</body>
</html>
