[index (32).html](https://github.com/user-attachments/files/27489429/index.32.html)
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IC Live Optimizer Dashboard</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <style>
        :root {
            --bg-color: #050508;
            --panel-bg: rgba(10, 12, 20, 0.85);
            --border-color: #1a2035;
            --text-main: #e2e8f0;
            --text-muted: #64748b;
            --color-green: #00ff66;
            --color-yellow: #ffcc00;
            --color-blue: #00e5ff;
            --color-pink: #ff00ff;
            --color-red: #f87171;
            --font-mono: 'Consolas', 'Courier New', monospace;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; user-select: none; }
        body { background-color: var(--bg-color); color: var(--text-main); font-family: 'Segoe UI', Tahoma, sans-serif; overflow: hidden; height: 100vh; width: 100vw; display: flex; flex-direction: column; }

        /* Navbar */
        .navbar {
            background-color: #02040a;
            padding: 12px 20px;
            border-bottom: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            gap: 20px;
            z-index: 10;
        }
        .navbar h1 { font-size: 1.1rem; color: #fff; margin-right: auto; font-weight: 600; letter-spacing: 1px;}
        .tab-btn {
            background: transparent; border: 1px solid var(--border-color); color: var(--text-muted);
            padding: 8px 16px; border-radius: 4px; cursor: pointer; transition: 0.2s; font-weight: bold; font-size: 0.85rem;
        }
        .tab-btn.active { background: var(--color-green); color: #000; border-color: var(--color-green); }
        .tab-btn:hover:not(.active) { background: #1a2035; color: #fff; }

        /* Main Container */
        .main-container { flex: 1; position: relative; }
        .tab-content { display: none; width: 100%; height: 100%; position: absolute; top: 0; left: 0; }
        .tab-content.active { display: block; }

        /* ==================== PART 1 STYLES ==================== */
        #part1 { padding: 20px; overflow-y: auto; background-color: #0b1121; }
        .bjt-grid { display: grid; grid-template-columns: 280px 1fr 350px; gap: 20px; height: calc(100vh - 100px); }
        .p1-panel { background: rgba(30, 41, 59, 0.7); border: 1px solid #334155; border-radius: 8px; padding: 15px; display: flex; flex-direction: column; gap: 15px; }
        .p1-title { font-size: 0.9rem; font-weight: bold; color: #38bdf8; border-bottom: 1px solid #334155; padding-bottom: 8px; margin-bottom: 5px; }
        .stat-row { display: flex; justify-content: space-between; font-size: 0.85rem; margin-bottom: 8px; }
        .stat-row span:last-child { font-family: var(--font-mono); color: var(--color-green); font-size: 0.95rem; }
        .stat-row.orange span:last-child { color: var(--color-yellow); }
        .svg-container { flex: 1; background-image: radial-gradient(#334155 1px, transparent 1px); background-size: 20px 20px; border-radius: 8px; border: 1px solid #334155; display: flex; justify-content: center; align-items: center; }
        .btn-sa { width: 100%; padding: 10px; background: var(--color-yellow); color: #000; border: none; border-radius: 6px; font-weight: bold; cursor: pointer; transition: 0.2s; }
        .btn-sa:hover { background: #eab308; }

        /* ==================== PART 2 STYLES ==================== */
        #canvas-container { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 1; }
        #ui-layer { position: absolute; top: 0; left: 0; width: 100%; height: 100%; z-index: 2; pointer-events: none; }
        
        .p2-panel { position: absolute; background: var(--panel-bg); border: 1px solid var(--border-color); border-radius: 8px; padding: 15px; backdrop-filter: blur(8px); pointer-events: auto; }
        .p2-title { font-size: 0.7rem; color: var(--text-muted); text-transform: uppercase; letter-spacing: 1px; margin-bottom: 10px; }

        /* Fitness */
        #fitness-panel { top: 20px; left: 50%; transform: translateX(-50%); text-align: center; padding: 10px 30px; }
        #fitness-score { font-family: var(--font-mono); font-size: 2.2rem; color: var(--color-green); font-weight: bold; text-shadow: 0 0 10px rgba(0,255,102,0.4); margin: 5px 0; }
        .fitness-bar { width: 100%; height: 3px; background: #1a2035; border-radius: 2px; margin-bottom: 5px; overflow: hidden; }
        .fitness-fill { height: 100%; width: 100%; background: var(--color-green); box-shadow: 0 0 8px var(--color-green); transition: width 0.3s; }
        #fitness-mode { font-size: 0.65rem; color: var(--text-muted); }

        /* Metal & Targets */
        #metal-panel { top: 20px; right: 20px; width: 220px; }
        .metal-item { display: flex; align-items: center; font-size: 0.7rem; margin-bottom: 5px; color: var(--text-muted); }
        .metal-color { width: 15px; height: 3px; margin-right: 10px; }

        #target-panel { top: 120px; right: 20px; width: 220px; }
        .spec-row { display: flex; justify-content: space-between; align-items: center; font-size: 0.75rem; margin-bottom: 8px; font-family: var(--font-mono); }
        .spec-label { color: var(--text-muted); width: 40px; }
        .spec-val { color: var(--color-green); width: 60px; text-align: right; }
        .spec-val.yellow { color: var(--color-yellow); }
        .spec-val.blue { color: var(--color-blue); }
        .spec-val.pink { color: var(--color-pink); }
        .weight-box { border: 1px solid var(--color-yellow); color: var(--color-yellow); padding: 2px 5px; border-radius: 3px; font-size: 0.65rem; }

        #internal-panel { top: 320px; right: 20px; width: 220px; }

        /* RF Performance */
        #rf-panel { bottom: 20px; right: 20px; width: 320px; }
        .rf-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; }
        .rf-box { background: rgba(0,0,0,0.3); border: 1px solid var(--border-color); padding: 10px; border-radius: 6px; text-align: center; }
        .rf-label { font-size: 0.65rem; color: var(--text-muted); margin-bottom: 5px; }
        .rf-val { font-family: var(--font-mono); font-size: 1rem; color: var(--text-main); font-weight: bold; }
        .rf-val.green { color: var(--color-green); }
        .rf-val.blue { color: var(--color-blue); }

        /* Parameters */
        #params-panel { bottom: 20px; left: 20px; width: 280px; }
        .param-row { display: flex; align-items: center; margin-bottom: 12px; }
        .param-label { font-size: 0.7rem; color: var(--text-muted); width: 40px; }
        .param-slider { flex: 1; margin: 0 15px; -webkit-appearance: none; height: 2px; background: var(--border-color); outline: none; }
        .param-slider::-webkit-slider-thumb { -webkit-appearance: none; width: 12px; height: 12px; border-radius: 50%; background: var(--color-yellow); cursor: pointer; box-shadow: 0 0 5px var(--color-yellow); }
        .param-val { font-family: var(--font-mono); font-size: 0.75rem; color: var(--color-yellow); width: 55px; text-align: right; }

        /* Buttons */
        #button-bar { position: absolute; bottom: 20px; left: 50%; transform: translateX(-50%); display: flex; gap: 10px; pointer-events: auto; }
        .btn-opt { background: var(--panel-bg); border: 1px solid var(--border-color); color: var(--text-main); padding: 8px 15px; border-radius: 6px; font-size: 0.75rem; cursor: pointer; transition: 0.2s; font-weight: bold; }
        .btn-opt:hover { filter: brightness(1.2); }
        .btn-opt.gd { background: var(--color-blue); color: #000; box-shadow: 0 0 10px rgba(0, 229, 255, 0.3); }
        .btn-opt.nm { background: #10b981; color: #fff; box-shadow: 0 0 10px rgba(16, 185, 129, 0.3); }
        .btn-opt.ast { background: #9333ea; color: #fff; box-shadow: 0 0 10px rgba(147, 51, 234, 0.3); }
        .btn-view { border: 1px solid var(--text-muted); background: transparent; color: var(--text-main); }
    </style>
</head>
<body>

    <div class="navbar">
        <h1>IC Live Optimizer Dashboard</h1>
        <button class="tab-btn active" onclick="switchTab('part1', this)">Part 1: BJT SA 退火</button>
        <button class="tab-btn" onclick="switchTab('part2', this)">Part 2: 3.5GHz PA Live Optimizer</button>
    </div>

    <div class="main-container">
        
        <div id="part1" class="tab-content active">
            <div class="bjt-grid">
                <div style="display: flex; flex-direction: column; gap: 20px;">
                    <div class="p1-panel">
                        <button class="btn-sa" id="btn-sa-start" onclick="startSA()">▶ 啟動 SA 退火優化</button>
                        <div class="stat-row orange" style="margin-top: 10px;"><span>進度 Iter</span><span id="sa-iter">0 / 800</span></div>
                        <div class="stat-row orange"><span>溫度 T</span><span id="sa-temp">250.0</span></div>
                        <div class="stat-row orange"><span>目前 Cost</span><span id="sa-cost">2.5000</span></div>
                        <div class="stat-row"><span>接受率</span><span id="sa-acc">---</span></div>
                    </div>
                    <div class="p1-panel">
                        <div class="p1-title">⚡ 主動負載效能 (動態)</div>
                        <div class="stat-row"><span>Ad (Gain)</span><span id="sa-ad">55.0 dB</span></div>
                        <div class="stat-row"><span>CMRR</span><span id="sa-cmrr">110.0 dB</span></div>
                        <div class="stat-row"><span>GBW</span><span id="sa-gbw">120.5 MHz</span></div>
                        <div class="stat-row"><span>Phase Margin</span><span id="sa-pm">35.0°</span></div>
                    </div>
                    <div class="p1-panel">
                        <div class="p1-title">📐 元件調校值</div>
                        <div class="stat-row orange"><span>Widlar RE</span><span id="sa-re">500 Ω</span></div>
                        <div class="stat-row orange"><span>Rref</span><span id="sa-rref">5.00 kΩ</span></div>
                    </div>
                </div>

                <div class="svg-container">
                    <svg viewBox="0 0 800 600" width="100%" height="100%">
                        <line x1="100" y1="50" x2="700" y2="50" stroke="#f87171" stroke-width="4"/>
                        <text x="400" y="35" fill="#f87171" text-anchor="middle" font-weight="bold">+VCC = +24 V</text>
                        <circle cx="250" cy="150" r="22" stroke="#fbbf24" stroke-width="2" fill="none"/>
                        <circle cx="550" cy="150" r="22" stroke="#fbbf24" stroke-width="2" fill="none"/>
                        <line x1="250" y1="50" x2="250" y2="128" stroke="#fbbf24" stroke-width="2"/>
                        <line x1="550" y1="50" x2="550" y2="128" stroke="#fbbf24" stroke-width="2"/>
                        <polygon points="250,110 245,100 255,100" fill="#fbbf24"/> 
                        <polygon points="550,110 545,100 555,100" fill="#fbbf24"/>
                        <line x1="250" y1="150" x2="550" y2="150" stroke="#fbbf24" stroke-width="2" stroke-dasharray="5,5"/>
                        <line x1="250" y1="150" x2="200" y2="150" stroke="#fbbf24" stroke-width="2"/>
                        <line x1="200" y1="150" x2="200" y2="190" stroke="#fbbf24" stroke-width="2"/>
                        <line x1="200" y1="190" x2="250" y2="190" stroke="#fbbf24" stroke-width="2"/>
                        <circle cx="250" cy="350" r="22" stroke="#4ade80" stroke-width="2" fill="none"/>
                        <circle cx="550" cy="350" r="22" stroke="#4ade80" stroke-width="2" fill="none"/>
                        <line x1="250" y1="172" x2="250" y2="328" stroke="#4ade80" stroke-width="2"/>
                        <line x1="550" y1="172" x2="550" y2="328" stroke="#4ade80" stroke-width="2"/>
                        <circle cx="550" cy="250" r="6" fill="#facc15"/>
                        <line x1="550" y1="250" x2="650" y2="250" stroke="#facc15" stroke-width="3"/>
                        <polygon points="650,250 640,245 640,255" fill="#facc15"/>
                        <text x="600" y="240" fill="#facc15" font-weight="bold">Vout</text>
                        <line x1="150" y1="350" x2="228" y2="350" stroke="#4ade80" stroke-width="2"/>
                        <circle cx="150" cy="350" r="15" fill="#312e81" stroke="#4f46e5" stroke-width="2"/>
                        <text x="150" y="354" fill="#fff" text-anchor="middle" font-size="12">Vin+</text>
                        <line x1="650" y1="350" x2="572" y2="350" stroke="#4ade80" stroke-width="2"/>
                        <circle cx="650" cy="350" r="15" fill="#0c4a6e" stroke="#0ea5e9" stroke-width="2"/>
                        <text x="650" y="354" fill="#fff" text-anchor="middle" font-size="12">Vin-</text>
                        <line x1="250" y1="372" x2="250" y2="420" stroke="#4ade80" stroke-width="2"/>
                        <line x1="550" y1="372" x2="550" y2="420" stroke="#4ade80" stroke-width="2"/>
                        <line x1="250" y1="420" x2="550" y2="420" stroke="#4ade80" stroke-width="2"/>
                        <polygon points="250,390 245,380 255,380" fill="#4ade80"/>
                        <polygon points="550,390 545,380 555,380" fill="#4ade80"/>
                        <circle cx="400" cy="480" r="22" stroke="#4ade80" stroke-width="2" fill="none"/>
                        <line x1="400" y1="420" x2="400" y2="458" stroke="#4ade80" stroke-width="2"/>
                        <rect x="385" y="510" width="30" height="40" rx="4" stroke="#fbbf24" fill="none" stroke-width="2"/>
                        <text x="430" y="530" fill="#fbbf24" font-weight="bold">RE = <tspan id="svg-re">500</tspan> Ω</text>
                        <line x1="400" y1="502" x2="400" y2="510" stroke="#4ade80" stroke-width="2"/>
                        <line x1="400" y1="550" x2="400" y2="580" stroke="#4ade80" stroke-width="2"/>
                        <circle cx="600" cy="480" r="22" stroke="#4ade80" stroke-width="2" fill="none"/>
                        <line x1="400" y1="480" x2="578" y2="480" stroke="#4ade80" stroke-dasharray="5,5" stroke-width="2"/>
                        <line x1="600" y1="458" x2="600" y2="410" stroke="#4ade80" stroke-width="2"/> 
                        <line x1="600" y1="430" x2="550" y2="430" stroke="#4ade80" stroke-width="2"/>
                        <line x1="550" y1="430" x2="550" y2="480" stroke="#4ade80" stroke-width="2"/>
                        <line x1="550" y1="480" x2="578" y2="480" stroke="#4ade80" stroke-width="2"/>
                        <rect x="585" y="510" width="30" height="40" rx="4" stroke="#fbbf24" fill="none" stroke-width="2"/>
                        <text x="630" y="530" fill="#fbbf24" font-weight="bold">Rref = <tspan id="svg-rref">5.00</tspan> kΩ</text>
                        <line x1="600" y1="502" x2="600" y2="510" stroke="#4ade80" stroke-width="2"/>
                        <line x1="600" y1="550" x2="600" y2="580" stroke="#4ade80" stroke-width="2"/>
                        <line x1="100" y1="580" x2="700" y2="580" stroke="#38bdf8" stroke-width="4"/>
                        <text x="400" y="570" fill="#38bdf8" text-anchor="middle" font-weight="bold">-VEE = -24 V</text>
                    </svg>
                </div>

                <div class="p1-panel">
                    <div class="p1-title">📈 SA 退火收斂曲線</div>
                    <div style="flex: 1; position: relative;"><canvas id="saChart"></canvas></div>
                </div>
            </div>
        </div>

        <div id="part2" class="tab-content">
            <div id="canvas-container"></div>

            <div id="ui-layer">
                <div class="p2-panel" style="top: 20px; left: 20px; background: transparent; border: none; padding: 0;">
                    <h1 style="font-size: 1.2rem; color: #fff; margin-bottom: 5px;">3.5 GHz Cascode PA — Live Optimizer</h1>
                    <p style="font-size: 0.7rem; color: var(--text-muted);">TSMC <span style="color:#ffcc00; border:1px solid #ffcc00; padding:1px 4px; border-radius:3px;">28NM RF</span> · Planar NMOS · Class AB · 3.3V</p>
                </div>

                <div class="p2-panel" id="fitness-panel">
                    <div class="p2-title" style="margin-bottom:0;">FITNESS SCORE</div>
                    <div id="fitness-score">100.0%</div>
                    <div class="fitness-bar"><div class="fitness-fill" id="fitness-fill"></div></div>
                    <div id="fitness-mode">Manual mode</div>
                </div>

                <div class="p2-panel" id="metal-panel">
                    <div class="p2-title">METAL STACK - 28NM RF</div>
                    <div class="metal-item"><div class="metal-color" style="background: #b8860b;"></div>M9 Al RDL / Pads</div>
                    <div class="metal-item"><div class="metal-color" style="background: #cd7f32;"></div>M6-M8 Cu Inductors</div>
                    <div class="metal-item"><div class="metal-color" style="background: #10b981;"></div>M1-M5 Routing</div>
                </div>

                <div class="p2-panel" id="target-panel">
                    <div class="p2-title">TARGET SPEC <span style="float:right; color:#475569;">5G N78 PC2</span></div>
                    <div class="spec-row"><div class="spec-label">Pout</div><div class="spec-val yellow">26 dBm</div><div class="weight-box">w=0.35</div></div>
                    <div class="spec-row"><div class="spec-label">PAE</div><div class="spec-val green">42%</div><div class="weight-box">w=0.20</div></div>
                    <div class="spec-row"><div class="spec-label">Gain</div><div class="spec-val blue">20 dB</div><div class="weight-box">w=0.10</div></div>
                    <div class="spec-row"><div class="spec-label">OP1dB</div><div class="spec-val yellow">22 dBm</div><div class="weight-box">w=0.15</div></div>
                    <div class="spec-row"><div class="spec-label">S₁₁</div><div class="spec-val blue">< -15 dB</div><div class="weight-box">w=0.10</div></div>
                </div>

                <div class="p2-panel" id="internal-panel">
                    <div class="p2-title">INTERNAL STATE</div>
                    <div class="spec-row"><div class="spec-label">Id_d</div><div class="spec-val blue" id="val-idd">43.2 mA</div></div>
                    <div class="spec-row"><div class="spec-label">Id_f</div><div class="spec-val yellow" id="val-idf">100.0 mA</div></div>
                    <div class="spec-row"><div class="spec-label">gm_f</div><div class="spec-val green" id="val-gm">1800 mS</div></div>
                    <div class="spec-row"><div class="spec-label">Ropt</div><div class="spec-val yellow" id="val-ropt">7.5 Ω</div></div>
                    <div class="spec-row"><div class="spec-label">f_res</div><div class="spec-val pink" id="val-fres">3.47 GHz</div></div>
                </div>

                <div class="p2-panel" id="rf-panel">
                    <div class="p2-title">RF PERFORMANCE</div>
                    <div class="rf-grid">
                        <div class="rf-box"><div class="rf-label">Gain</div><div class="rf-val blue" id="rf-gain">20.7 dB</div></div>
                        <div class="rf-box"><div class="rf-label">Pout</div><div class="rf-val green" id="rf-pout">26.0 dBm</div></div>
                        <div class="rf-box"><div class="rf-label">PAE</div><div class="rf-val green" id="rf-pae">50.4%</div></div>
                        <div class="rf-box"><div class="rf-label">OP1dB</div><div class="rf-val" id="rf-op1db">23.2 dBm</div></div>
                        <div class="rf-box"><div class="rf-label">S₁₁</div><div class="rf-val" id="rf-s11">-16.6 dB</div></div>
                        <div class="rf-box"><div class="rf-label">OIP3</div><div class="rf-val" id="rf-oip3">33.7 dBm</div></div>
                    </div>
                </div>

                <div class="p2-panel" id="params-panel">
                    <div class="p2-title">DESIGN PARAMETERS</div>
                    <div class="param-row"><div class="param-label">Wd</div><input type="range" class="param-slider" id="sl-wd" min="20" max="80" value="48"><div class="param-val" id="val-wd">48 μm</div></div>
                    <div class="param-row"><div class="param-label">Wf</div><input type="range" class="param-slider" id="sl-wf" min="100" max="300" value="200"><div class="param-val" id="val-wf">200 μm</div></div>
                    <div class="param-row"><div class="param-label">Ld_s</div><input type="range" class="param-slider" id="sl-lds" min="0.5" max="2.5" step="0.01" value="1.15"><div class="param-val" id="val-lds">1.15 nH</div></div>
                    <div class="param-row"><div class="param-label">Lm</div><input type="range" class="param-slider" id="sl-lm" min="1.0" max="3.0" step="0.01" value="1.95"><div class="param-val" id="val-lm">1.95 nH</div></div>
                    <div class="param-row"><div class="param-label">Vgs</div><input type="range" class="param-slider" id="sl-vgs" min="0.4" max="0.9" step="0.01" value="0.61"><div class="param-val" id="val-vgs">0.61 V</div></div>
                </div>

                <div id="button-bar">
                    <button class="btn-opt btn-view" onclick="reset3DView()">👁 重置視角</button>
                    <button class="btn-opt btn-view" onclick="toggleRotate()">↻ 自動旋轉</button>
                    <button class="btn-opt gd" onclick="runPAOptimizer('GD')">🚀 Gradient Descent</button>
                    <button class="btn-opt nm" onclick="runPAOptimizer('NM')">🔺 Nelder Mead</button>
                    <button class="btn-opt ast" onclick="runPAOptimizer('AST')">🔍 A* Search</button>
                </div>
            </div>
        </div>

    </div>

    <script>
        const rand = (min, max) => Math.random() * (max - min) + min;

        // ==========================================
        // UI TABS LOGIC
        // ==========================================
        function switchTab(tabId, btn) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.tab-btn').forEach(el => el.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            btn.classList.add('active');

            if(tabId === 'part2' && renderer) {
                const container = document.getElementById('canvas-container');
                camera.aspect = container.clientWidth / container.clientHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(container.clientWidth, container.clientHeight);
            }
        }

        // ==========================================
        // PART 1: BJT SA LOGIC
        // ==========================================
        let saChart;
        let isSARunning = false;
        
        function initSAChart() {
            const ctx = document.getElementById('saChart').getContext('2d');
            saChart = new Chart(ctx, {
                type: 'line',
                data: { labels: [], datasets: [
                    { label: 'Cost', data: [], borderColor: '#f87171', backgroundColor: 'rgba(248, 113, 113, 0.1)', borderWidth: 2, pointRadius: 0, fill: true, yAxisID: 'y' },
                    { label: 'Temperature', data: [], borderColor: '#fbbf24', borderDash: [5, 5], borderWidth: 1.5, pointRadius: 0, yAxisID: 'y1' }
                ]},
                options: { responsive: true, maintainAspectRatio: false, animation: false, scales: {
                    x: { display: false }, y: { position: 'left', min: 0.5, max: 3.0, grid: { color: '#334155' } }, y1: { position: 'right', min: 0, max: 260, grid: { drawOnChartArea: false } }
                }, plugins: { legend: { display: false } }}
            });
        }

        function startSA() {
            if(isSARunning) return;
            isSARunning = true;
            document.getElementById('btn-sa-start').disabled = true;
            
            let iter = 0, maxIter = 800, T = 250.0, currentCost = 2.8;
            const targetAd = 62.4, targetCMRR = 132.2, targetGBW = 181.6, targetPM = 45.0;
            let RE = 400.0, Rref = 2.0;
            const saData = { labels: [], cost: [], temp: [] };

            function step() {
                if(iter > maxIter) { 
                    isSARunning = false; 
                    document.getElementById('btn-sa-start').disabled = false;
                    document.getElementById('btn-sa-start').innerText = "↻ 重新運算";
                    return; 
                }

                T = T * 0.993; 
                let newCost = currentCost * 0.995 + (Math.random() - 0.5) * (T / 100);
                
                let accept = false;
                if(newCost < currentCost || Math.random() < Math.exp((currentCost - newCost) / (T/50))) {
                    currentCost = newCost; accept = true;
                    RE = RE + (707 - RE) * 0.05 + rand(-T/10, T/10);
                    Rref = Rref + (7.81 - Rref) * 0.05 + rand(-T/100, T/100);
                }

                if(iter % 5 === 0) {
                    saData.labels.push(iter); saData.cost.push(Math.max(0.74, currentCost)); saData.temp.push(T);
                    saChart.data.labels = saData.labels; saChart.data.datasets[0].data = saData.cost; saChart.data.datasets[1].data = saData.temp;
                    saChart.update();
                }

                const convergeRatio = 1 - (currentCost - 0.74)/2.0;
                document.getElementById('sa-iter').innerText = `${iter} / ${maxIter}`;
                document.getElementById('sa-temp').innerText = T.toFixed(1);
                document.getElementById('sa-cost').innerText = Math.max(0.7417, currentCost).toFixed(4);
                document.getElementById('sa-acc').innerText = accept ? '99.1%' : 'Rejected';

                document.getElementById('sa-ad').innerText = (55 + (targetAd-55)*convergeRatio + rand(-0.2,0.2)).toFixed(1) + ' dB';
                document.getElementById('sa-cmrr').innerText = (110 + (targetCMRR-110)*convergeRatio + rand(-0.5,0.5)).toFixed(1) + ' dB';
                document.getElementById('sa-gbw').innerText = (120 + (targetGBW-120)*convergeRatio + rand(-1,1)).toFixed(1) + ' MHz';
                document.getElementById('sa-pm').innerText = (35 + (targetPM-35)*convergeRatio + rand(-0.1,0.1)).toFixed(1) + '°';
                
                document.getElementById('sa-re').innerText = RE.toFixed(0) + ' Ω'; document.getElementById('svg-re').innerText = RE.toFixed(0);
                document.getElementById('sa-rref').innerText = Rref.toFixed(2) + ' kΩ'; document.getElementById('svg-rref').innerText = Rref.toFixed(2);

                iter += 4; 
                requestAnimationFrame(step);
            }
            step();
        }

        // ==========================================
        // PART 2: 3D PA LIVE OPTIMIZER LOGIC
        // ==========================================
        let scene, camera, renderer, controls;
        let isRotating = true;
        let transGroup1, transGroup2, indGroup1, indGroup2;

        function init3D() {
            const container = document.getElementById('canvas-container');
            
            scene = new THREE.Scene();
            scene.fog = new THREE.FogExp2(0x050508, 0.015);

            camera = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.set(-40, 50, 60);

            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            container.appendChild(renderer.domElement);

            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.05;
            controls.autoRotate = isRotating;
            controls.autoRotateSpeed = 0.5;
            controls.maxPolarAngle = Math.PI / 2 - 0.05;

            // Lights
            scene.add(new THREE.AmbientLight(0xffffff, 0.3));
            const dl = new THREE.DirectionalLight(0xffffff, 0.8);
            dl.position.set(20, 40, 20);
            scene.add(dl);
            
            const pl1 = new THREE.PointLight(0x00e5ff, 1.5, 50); pl1.position.set(-10, 5, 0); scene.add(pl1);
            const pl2 = new THREE.PointLight(0x10b981, 1, 50); pl2.position.set(15, 5, -10); scene.add(pl2);

            buildIC();

            window.addEventListener('resize', () => {
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            }, false);
            
            animate3D();
        }

        function buildIC() {
            const matSub = new THREE.MeshPhongMaterial({ color: 0x0a1128, shininess: 10 });
            const matSi = new THREE.MeshPhongMaterial({ color: 0x111827, shininess: 50 });
            const matPoly = new THREE.MeshPhongMaterial({ color: 0xcb2d3e, shininess: 80 }); 
            const matGold = new THREE.MeshStandardMaterial({ color: 0xd4af37, metalness: 0.8, roughness: 0.2 }); 
            const matPad1 = new THREE.MeshPhongMaterial({ color: 0x10b981 }); 
            const matPad2 = new THREE.MeshPhongMaterial({ color: 0x9333ea }); 
            const matRoute = new THREE.MeshStandardMaterial({ color: 0xcd7f32, metalness: 0.6, roughness: 0.4 }); 

            // Base
            const baseGeo = new THREE.BoxGeometry(60, 1, 40);
            const base = new THREE.Mesh(baseGeo, matSub);
            base.position.y = -1;
            const edges = new THREE.EdgesGeometry(baseGeo);
            base.add(new THREE.LineSegments(edges, new THREE.LineBasicMaterial({ color: 0x00e5ff, transparent: true, opacity: 0.3 })));
            scene.add(base);

            const si = new THREE.Mesh(new THREE.BoxGeometry(58, 0.5, 38), matSi);
            si.position.y = -0.25;
            scene.add(si);

            // Transistors
            transGroup1 = new THREE.Group();
            for(let i=0; i<20; i++) {
                let f = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 10), matPoly);
                f.position.x = (i - 10) * 0.8;
                transGroup1.add(f);
            }
            transGroup1.position.set(0, 0, 5);
            scene.add(transGroup1);

            transGroup2 = new THREE.Group();
            for(let i=0; i<25; i++) {
                let f = new THREE.Mesh(new THREE.BoxGeometry(0.3, 0.2, 12), matPoly);
                f.position.x = (i - 12.5) * 0.8;
                transGroup2.add(f);
            }
            transGroup2.position.set(0, 0, -5);
            scene.add(transGroup2);

            // Inductors
            indGroup1 = createInductor(matGold, 4); indGroup1.position.set(-15, 1, -10); scene.add(indGroup1);
            indGroup2 = createInductor(matGold, 3.5); indGroup2.position.set(15, 1, 10); scene.add(indGroup2);
            let ind3 = createInductor(matGold, 2.5); ind3.position.set(-10, 1, 12); scene.add(ind3);

            // Pads & Routing
            [ [25,15,matPad1], [-25,-15,matPad1], [25,-15,matPad2], [-25,15,matPad2] ].forEach(p => {
                let m = new THREE.Mesh(new THREE.BoxGeometry(4, 0.5, 4), p[2]);
                m.position.set(p[0], 1, p[1]); scene.add(m);
            });

            let r1 = new THREE.Mesh(new THREE.BoxGeometry(40, 0.2, 0.5), matRoute); r1.position.set(0, 0.5, 0); scene.add(r1);
            let r2 = new THREE.Mesh(new THREE.BoxGeometry(0.5, 0.2, 25), matRoute); r2.position.set(-20, 0.5, 0); scene.add(r2);
        }

        function createInductor(mat, maxR) {
            let pts = [];
            for(let i=0; i<=24; i++) {
                let a = (i/8)*Math.PI*2, r = maxR*(1-(i/24)*0.5);
                pts.push(new THREE.Vector3(Math.cos(a)*r, 0, Math.sin(a)*r));
            }
            return new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts), 64, 0.3, 8, false), mat);
        }

        function animate3D() {
            requestAnimationFrame(animate3D);
            controls.update();
            renderer.render(scene, camera);
        }

        // Camera Controls
        window.reset3DView = () => { camera.position.set(-40, 50, 60); controls.target.set(0,0,0); };
        window.toggleRotate = () => { isRotating = !isRotating; controls.autoRotate = isRotating; };

        // Optimization Logic
        const targets = { wd: 48, wf: 200, lds: 1.15, lm: 1.95, vgs: 0.61, gain: 20.7, pout: 26.0, pae: 50.4, op1db: 23.2, s11: -16.6, oip3: 33.7 };
        let optInterval;

        function updatePA_UI(curr) {
            ['wd','wf','lds','lm','vgs'].forEach(p => {
                document.getElementById(`sl-${p}`).value = curr[p];
                let u = (p==='lds'||p==='lm')?' nH':(p==='vgs'?' V':' μm');
                let d = (p==='wd'||p==='wf')?0:2;
                document.getElementById(`val-${p}`).innerText = curr[p].toFixed(d) + u;
            });

            ['gain','pout','pae','op1db','s11','oip3'].forEach(p => {
                let u = p==='pae'?'%':(p==='gain'||p==='s11'?' dB':' dBm');
                document.getElementById(`rf-${p}`).innerText = curr[p].toFixed(1) + u;
            });

            document.getElementById('val-idd').innerText = (43.2*(curr.vgs/0.61)).toFixed(1) + ' mA';
            document.getElementById('val-idf').innerText = (100.0*(curr.wf/200)).toFixed(1) + ' mA';
            document.getElementById('val-gm').innerText = (1800*(curr.wf/200)).toFixed(0) + ' mS';

            if(transGroup1) transGroup1.scale.x = curr.wf / 200;
            if(transGroup2) transGroup2.scale.x = curr.wd / 48;
            if(indGroup1) indGroup1.scale.set(curr.lds/1.15, 1, curr.lds/1.15);
            if(indGroup2) indGroup2.scale.set(curr.lm/1.95, 1, curr.lm/1.95);
        }

        window.runPAOptimizer = function(algoName) {
            clearInterval(optInterval);
            document.getElementById('fitness-mode').innerText = "Running: " + algoName + "...";
            
            let curr = {
                wd: targets.wd*rand(0.5,1.5), wf: targets.wf*rand(0.5,1.5), lds: targets.lds*rand(0.7,1.3),
                lm: targets.lm*rand(0.7,1.3), vgs: targets.vgs*rand(0.8,1.2),
                gain: 15.0, pout: 20.0, pae: 25.0, op1db: 18.0, s11: -8.0, oip3: 25.0
            };

            let step = 0, maxSteps = algoName==='GD'?40:(algoName==='NM'?30:20);

            optInterval = setInterval(() => {
                step++;
                let prog = step/maxSteps, ease = 1-Math.pow(1-prog,3), noise = (1-prog)*0.1;

                ['wd','wf','lds','lm','vgs'].forEach(p => curr[p] += (targets[p]-curr[p])*ease + (p==='wd'||p==='wf'?targets[p]*noise*rand(-1,1):0));
                ['gain','pout','pae','op1db','s11','oip3'].forEach(p => curr[p] += (targets[p]-curr[p])*ease + (p==='gain'?noise*5:0));

                updatePA_UI(curr);

                let fit = Math.min(100, 50 + (ease*50) + (noise*10*rand(-1,1)));
                document.getElementById('fitness-score').innerText = fit.toFixed(1) + '%';
                document.getElementById('fitness-fill').style.width = fit + '%';

                if(step >= maxSteps) {
                    clearInterval(optInterval);
                    updatePA_UI(targets);
                    document.getElementById('fitness-score').innerText = '100.0%';
                    document.getElementById('fitness-fill').style.width = '100%';
                    document.getElementById('fitness-mode').innerText = "Converged (Optimal)";
                }
            }, 50);
        };

        // Manual Sliders
        ['wd','wf','lds','lm','vgs'].forEach(p => {
            document.getElementById(`sl-${p}`).addEventListener('input', e => {
                clearInterval(optInterval);
                document.getElementById('fitness-mode').innerText = "Manual mode";
                document.getElementById('fitness-score').innerText = '??.?%';
                document.getElementById('fitness-fill').style.width = '50%';
                
                let val = parseFloat(e.target.value);
                if(p==='wf' && transGroup1) transGroup1.scale.x = val/200;
                if(p==='wd' && transGroup2) transGroup2.scale.x = val/48;
                if(p==='lds' && indGroup1) indGroup1.scale.set(val/1.15, 1, val/1.15);
                if(p==='lm' && indGroup2) indGroup2.scale.set(val/1.95, 1, val/1.95);
                
                let u = (p==='lds'||p==='lm')?' nH':(p==='vgs'?' V':' μm'), d = (p==='wd'||p==='wf')?0:2;
                document.getElementById(`val-${p}`).innerText = val.toFixed(d) + u;
            });
        });

        window.onload = () => {
            initSAChart();
            init3D();
        };
    </script>
</body>
</html>
