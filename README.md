```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Hercules: 12 Labors (3D Mythic Boss Rush)</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <style>
    * { box-sizing: border-box; user-select: none; }
    body {
      margin: 0;
      background: #06050a;
      color: #f7eed7;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      overflow: hidden;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    #game-container {
      position: relative;
      width: 100vw;
      height: 100vh;
      max-width: 1280px;
      max-height: 720px;
      aspect-ratio: 16 / 9;
      background: #000;
      border: 3px solid #d4a64a;
      box-shadow: 0 0 45px rgba(212, 166, 74, 0.3);
      overflow: hidden;
    }
    canvas { display: block; width: 100%; height: 100%; }

    /* HUD */
    #hud {
      position: absolute;
      inset: 0;
      pointer-events: none;
      padding: 14px 18px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      z-index: 5;
    }
    .hud-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
    }
    .player-panel {
      background: rgba(10, 9, 18, 0.85);
      border: 2px solid #d4a64a;
      border-radius: 10px;
      padding: 10px 14px;
      min-width: 345px;
      box-shadow: 0 4px 14px rgba(0,0,0,0.7);
    }
    .lives-row {
      font-size: 15px;
      letter-spacing: 2px;
      color: #ff5468;
      margin-bottom: 4px;
      font-weight: 800;
    }
    .hp-header {
      display: flex;
      justify-content: space-between;
      font-weight: 800;
      font-size: 14px;
      margin-bottom: 5px;
      color: #ffd86b;
    }
    .bar-bg {
      width: 100%;
      height: 18px;
      background: #2b1316;
      border: 2px solid #fff3cf;
      border-radius: 6px;
      overflow: hidden;
    }
    .hp-fill {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #27c94a, #69f06e);
      transition: width 0.12s ease-out, background 0.2s;
    }
    .hp-fill.mid { background: linear-gradient(90deg, #e69d17, #ffd24d); }
    .hp-fill.low { background: linear-gradient(90deg, #c92222, #ff5252); }

    .super-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 7px;
      font-size: 12px;
      font-weight: 700;
    }
    .super-bg {
      flex: 1;
      height: 10px;
      background: #1b172e;
      border: 1px solid #8093ff;
      border-radius: 5px;
      overflow: hidden;
    }
    .super-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #3c8eff, #ff54d7, #ffe054);
      transition: width 0.1s;
    }
    .stats-mini {
      display: flex;
      flex-direction: column;
      gap: 2px;
      margin-top: 6px;
      font-size: 12px;
      color: #e6dcc3;
    }
    .stats-mini span strong { color: #ffd35c; }

    .labor-badge {
      background: rgba(10, 9, 18, 0.85);
      border: 2px solid #d4a64a;
      border-radius: 10px;
      padding: 8px 16px;
      text-align: right;
      box-shadow: 0 4px 14px rgba(0,0,0,0.7);
    }
    .labor-badge .num { font-size: 12px; color: #ffae42; font-weight: 800; letter-spacing: 1.5px; }
    .labor-badge .title { font-size: 18px; font-weight: 900; color: #fff; }
    .labor-badge .coins { font-size: 14px; color: #ffd35c; font-weight: 800; margin-top: 2px; }

    /* BOSS PANEL */
    .boss-panel {
      align-self: center;
      width: min(820px, 94%);
      background: rgba(10, 9, 18, 0.87);
      border: 2px solid #ff6347;
      border-radius: 10px;
      padding: 8px 14px;
      box-shadow: 0 4px 18px rgba(0,0,0,0.75);
    }
    .boss-top-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      font-weight: 800;
      color: #ffae6e;
      margin-bottom: 6px;
    }
    .boss-ability-tag {
      background: #4f1a1a;
      color: #ffd35c;
      border: 1px solid #ff7954;
      padding: 2px 8px;
      border-radius: 4px;
      font-size: 11px;
      text-transform: uppercase;
    }
    #boss-bars-container {
      display: flex;
      gap: 10px;
      width: 100%;
    }
    .single-boss-bar { flex: 1; }
    .single-boss-label {
      display: flex;
      justify-content: space-between;
      font-size: 11px;
      font-weight: 800;
      color: #ffe3b8;
      margin-bottom: 2px;
    }
    .boss-bar-bg {
      width: 100%;
      height: 14px;
      background: #240c10;
      border: 1.5px solid #ffd35c;
      border-radius: 5px;
      overflow: hidden;
      position: relative;
    }
    .boss-hp-fill {
      height: 100%;
      width: 100%;
      background: linear-gradient(90deg, #b81d1d, #ff5e2b);
      transition: width 0.08s linear;
    }
    .phase-notch {
      position: absolute;
      left: 50%;
      top: 0; bottom: 0;
      width: 2px;
      background: #fff3cf;
      opacity: 0.65;
    }

    /* BANNER POPUPS */
    #center-banner {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      pointer-events: none;
      z-index: 7;
      text-align: center;
      padding: 20px;
    }
    .banner-text {
      font-size: clamp(28px, 5vw, 56px);
      font-weight: 900;
      color: #ffd859;
      text-shadow: 0 4px 0 #7a1c12, 0 0 28px rgba(255, 190, 50, 0.9);
      letter-spacing: 2px;
      animation: popIn 0.25s ease-out;
    }
    .banner-sub {
      font-size: 19px;
      font-weight: 800;
      color: #fff;
      text-shadow: 0 2px 6px #000;
      margin-top: 6px;
    }
    @keyframes popIn {
      from { transform: scale(1.45); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }

    /* OVERLAYS */
    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(9, 7, 16, 0.92);
      backdrop-filter: blur(4px);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      text-align: center;
      z-index: 20;
    }
    .hidden { display: none !important; }
    h1 {
      font-size: clamp(26px, 4.2vw, 46px);
      margin: 0 0 8px;
      color: #ffd35c;
      text-shadow: 0 4px 0 #782311;
      letter-spacing: 2px;
    }
    h2 { margin: 0 0 12px; color: #ff9c42; font-size: clamp(18px, 2.5vw, 26px); }
    p { max-width: 720px; line-height: 1.5; color: #e6dcc3; margin: 6px 0; font-size: 14px; }

    .btn {
      background: linear-gradient(180deg, #ffca57, #c97718);
      color: #1c1005;
      border: 2px solid #fff2bd;
      padding: 11px 24px;
      font-size: 15px;
      font-weight: 900;
      border-radius: 7px;
      cursor: pointer;
      margin: 8px;
      text-transform: uppercase;
      box-shadow: 0 4px 0 #663608;
      transition: transform 0.08s;
    }
    .btn:hover:not(:disabled) { transform: translateY(-2px); filter: brightness(1.08); }
    .btn:active:not(:disabled) { transform: translateY(2px); box-shadow: 0 1px 0 #663608; }
    .btn:disabled { opacity: 0.4; cursor: not-allowed; filter: grayscale(0.7); }
    .btn-sec {
      background: linear-gradient(180deg, #4b556e, #2b3245);
      color: #f7eed7;
      border-color: #9aa7c7;
      box-shadow: 0 4px 0 #151824;
    }

    .controls-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(240px, 1fr));
      gap: 8px 20px;
      background: rgba(255,255,255,0.05);
      border: 1px solid #574870;
      border-radius: 8px;
      padding: 12px 18px;
      margin: 12px 0;
      text-align: left;
      font-size: 13px;
    }
    kbd {
      background: #262038;
      border: 1px solid #8a77b0;
      border-bottom-width: 3px;
      padding: 2px 6px;
      border-radius: 4px;
      color: #ffd35c;
      font-weight: bold;
    }

    .forge-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
      width: 100%;
      max-width: 840px;
      margin: 10px 0;
      text-align: left;
    }
    .card {
      background: #171324;
      border: 2px solid #967336;
      border-radius: 8px;
      padding: 14px;
    }
    .card h3 {
      margin: 0 0 8px;
      color: #ffd35c;
      font-size: 15px;
      border-bottom: 1px solid #3c3252;
      padding-bottom: 5px;
    }
    .badge {
      display: inline-block;
      background: #2b6138;
      color: #b7ffca;
      padding: 2px 7px;
      border-radius: 4px;
      font-size: 11px;
      font-weight: 800;
    }
    .shop-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 7px 0;
      padding: 7px 9px;
      background: #231d36;
      border-radius: 6px;
      font-size: 12px;
    }
    .shop-item button { padding: 6px 11px; font-size: 12px; margin: 0 0 0 8px; }

    #mute-btn {
      position: absolute;
      bottom: 14px;
      right: 16px;
      pointer-events: auto;
      z-index: 15;
      padding: 6px 12px;
      font-size: 12px;
      margin: 0;
    }
    #skip-coins-btn {
      position: absolute;
      bottom: 92px;
      left: 50%;
      transform: translateX(-50%);
      pointer-events: auto;
      z-index: 15;
    }
  </style>
</head>
<body>

<div id="game-container">
  <!-- HUD -->
  <div id="hud" class="hidden">
    <div class="hud-top">
      <div class="player-panel">
        <div class="lives-row" id="hud-lives">LIVES: ❤❤❤❤❤ (5/5)</div>
        <div class="hp-header">
          <span>HERCULES HP</span>
          <span id="hud-hp-text">100 / 100</span>
        </div>
        <div class="bar-bg">
          <div class="hp-fill" id="hud-hp-fill"></div>
        </div>
        <div class="super-row">
          <span id="super-label" style="color:#8cd3ff;">SUPER</span>
          <div class="super-bg"><div class="super-fill" id="hud-super-fill"></div></div>
          <span id="hud-super-pct">0%</span>
        </div>
        <div class="stats-mini">
          <span>Armor: <strong id="hud-armor">0% (Simple Tunic)</strong></span>
          <span>Melee: <strong id="hud-melee">Olive Club (14)</strong> &nbsp;|&nbsp; Throw: <strong id="hud-throw">Granite Boulder (10)</strong></span>
        </div>
      </div>

      <div class="labor-badge">
        <div class="num" id="hud-labor-num">LABOR 1 OF 12</div>
        <div class="title" id="hud-labor-title">THE NEMEAN LION</div>
        <div class="coins">COINS: <span id="hud-coins">0</span></div>
      </div>
    </div>

    <div class="boss-panel" id="boss-panel">
      <div class="boss-top-meta">
        <span id="hud-objective">DEFEAT THE BOSS</span>
        <span class="boss-ability-tag" id="hud-boss-ability">SPECIAL: GOLDEN ROAR WAVE</span>
      </div>
      <div id="boss-bars-container"></div>
    </div>
  </div>

  <div id="center-banner" class="hidden">
    <div class="banner-text" id="banner-main">A BRAWL IS SURELY BREWING!</div>
    <div class="banner-sub" id="banner-sub">WALLOP!</div>
  </div>

  <button class="btn hidden" id="skip-coins-btn">Collect Remaining &amp; Continue →</button>
  <button class="btn btn-sec" id="mute-btn">Sound: ON (M)</button>

  <!-- TITLE SCREEN -->
  <div id="title-screen" class="overlay">
    <h1>HERCULES: THE 12 LABORS</h1>
    <h2>Vast 3D Mythic Boss &amp; Mini-Boss Odyssey</h2>
    <p>
      You have <strong>5 Lives</strong> and <strong>100 Starting HP</strong> across huge 3D arenas!
      Hurl <strong>Heavy Objects</strong>, <strong>Dash</strong> through danger, <strong>Parry Pink Orbs</strong> in mid-air,
      and unleash <strong>Titan Meteor Supers</strong> to conquer all 12 Labors and claim each prize in full 3D!
    </p>
    <div class="controls-grid">
      <div><kbd>A</kbd><kbd>D</kbd> / <kbd>←</kbd><kbd>→</kbd> Move &amp; Aim</div>
      <div><kbd>W</kbd> / <kbd>↑</kbd> Hold for High Arc Throw</div>
      <div><kbd>Space</kbd> Jump / Mid-Air <strong>Parry Pink</strong></div>
      <div><kbd>S</kbd>+<kbd>Space</kbd> Drop Down Platform</div>
      <div><kbd>X</kbd> / <kbd>K</kbd> <strong>Throw Heavy Object</strong></div>
      <div><kbd>Z</kbd> / <kbd>J</kbd> Heavy Melee Cleave</div>
      <div><kbd>Shift</kbd> / <kbd>C</kbd> Invulnerable Dash</div>
      <div><kbd>E</kbd> / <kbd>Q</kbd> Titan Meteor Super</div>
    </div>
    <button class="btn" id="start-btn">Begin Labor I (5 Lives)</button>
  </div>

  <!-- FORGE SCREEN -->
  <div id="forge-screen" class="overlay hidden">
    <h2 id="forge-title">LABOR COMPLETE! HEPHAESTUS'S FORGE</h2>
    <div style="font-size: 14px; color: #ffd35c; margin-bottom: 6px;">
      Lives: <span id="forge-lives"></span>/5 &nbsp;|&nbsp;
      HP: <span id="forge-hp"></span> &nbsp;|&nbsp;
      Coins: <span id="forge-coins"></span> &nbsp;|&nbsp;
      Armor: <span id="forge-armor"></span>% &nbsp;|&nbsp;
      Melee / Throw: <span id="forge-dmg"></span>
    </div>
    <div class="forge-grid">
      <div class="card">
        <h3>SPOILS FORGED IN BATTLE</h3>
        <div id="reward-armor" style="margin-bottom:10px; font-size:13px;"></div>
        <div id="reward-weapon" style="margin-bottom:10px; font-size:13px;"></div>
        <div id="next-labor-preview" style="font-size:12px; color:#c4b8d9; border-top:1px solid #3c3252; padding-top:8px;"></div>
      </div>
      <div class="card">
        <h3>HEPHAESTUS'S COIN SHOP</h3>
        <div class="shop-item">
          <div><strong>Ambrosia Nectar</strong><br><small>Restore +60 HP</small></div>
          <button class="btn" id="buy-heal">12 Coins</button>
        </div>
        <div class="shop-item">
          <div><strong>Titan Heart</strong><br><small>+25 Max HP &amp; +25 HP</small></div>
          <button class="btn" id="buy-maxhp">35 Coins</button>
        </div>
        <div class="shop-item">
          <div><strong>Ares Whetstone</strong><br><small>+4 Heavy Throw &amp; +6 Melee Dmg</small></div>
          <button class="btn" id="buy-dmg">30 Coins</button>
        </div>
        <div class="shop-item">
          <div><strong>Hermes Sandals</strong><br><small>+10% Move Speed &amp; Faster Dash</small></div>
          <button class="btn" id="buy-speed">25 Coins</button>
        </div>
      </div>
    </div>
    <button class="btn" id="next-labor-btn">March to Next Labor →</button>
  </div>

  <!-- GAME OVER -->
  <div id="gameover-screen" class="overlay hidden">
    <h1 id="gameover-title" style="color:#ff5b5b;">HERCULES FELL!</h1>
    <p id="gameover-text"></p>
    <p id="gameover-sub" style="color:#ffd35c;"></p>
    <div>
      <button class="btn" id="retry-btn">Retry Labor (Full HP)</button>
      <button class="btn btn-sec" id="restart-all-btn">Restart From Labor I (5 Lives)</button>
    </div>
  </div>

  <!-- VICTORY -->
  <div id="victory-screen" class="overlay hidden">
    <h1>OLYMPIAN VICTORY!</h1>
    <h2>All 12 Labors Conquered!</h2>
    <p id="victory-stats"></p>
    <p>You have ascended to Mount Olympus as the greatest hero of myth!</p>
    <button class="btn" id="play-again-btn">Play Again</button>
  </div>
</div>

<script>
(() => {
  if (typeof THREE === 'undefined') {
    document.getElementById('title-screen').innerHTML =
      '<h1>3D Engine Unavailable</h1><p>Three.js could not load from CDN. Please check your internet connection and reload.</p>';
    return;
  }

  // =========================================================
  // WEB AUDIO SYNTHESIZER
  // =========================================================
  let audioCtx = null;
  let muted = false;
  function ensureAudio() {
    if (!audioCtx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (AC) audioCtx = new AC();
    }
    if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
  }
  function tone(freq, dur, type = 'square', vol = 0.06, slide = null) {
    if (muted || !audioCtx) return;
    const now = audioCtx.currentTime;
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = type;
    o.frequency.setValueAtTime(freq, now);
    if (slide) o.frequency.exponentialRampToValueAtTime(Math.max(25, slide), now + dur);
    g.gain.setValueAtTime(vol, now);
    g.gain.exponentialRampToValueAtTime(0.001, now + dur);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(now); o.stop(now + dur);
  }
  const sfx = {
    jump: () => tone(280, 0.12, 'triangle', 0.07, 560),
    dash: () => tone(400, 0.11, 'sine', 0.07, 150),
    throwHeavy: () => tone(190, 0.14, 'triangle', 0.09, 95),
    melee: () => tone(200, 0.1, 'sawtooth', 0.07, 80),
    parry: () => { tone(880, 0.08, 'triangle', 0.09); setTimeout(() => tone(1320, 0.16, 'triangle', 0.09), 50); },
    super: () => { tone(160, 0.45, 'sawtooth', 0.09, 640); setTimeout(() => tone(320, 0.45, 'square', 0.07, 90), 80); },
    special: () => tone(310, 0.25, 'sawtooth', 0.06, 120),
    hitBoss: () => tone(135, 0.09, 'sawtooth', 0.06, 65),
    hurt: () => tone(160, 0.25, 'sawtooth', 0.1, 55),
    coin: () => { tone(987, 0.06, 'square', 0.06); setTimeout(() => tone(1318, 0.13, 'square', 0.06), 55); },
    knockout: () => [380, 300, 220, 140].forEach((f, i) => setTimeout(() => tone(f, 0.15, 'sawtooth', 0.09, 55), i * 85)),
    fanfare: () => [523, 659, 784, 1046].forEach((f, i) => setTimeout(() => tone(f, 0.18, 'triangle', 0.08), i * 110))
  };

  document.getElementById('mute-btn').addEventListener('click', () => {
    muted = !muted;
    document.getElementById('mute-btn').textContent = `Sound: ${muted ? 'OFF' : 'ON'} (M)`;
  });

  // =========================================================
  // PROCEDURAL DIFFUSE & BUMP TEXTURE GENERATOR
  // =========================================================
  const texCache = {};
  function getProceduralTextures(key, baseHex, speckHex, streaks = false) {
    if (texCache[key]) return texCache[key];
    const c = document.createElement('canvas');
    c.width = 128; c.height = 128;
    const g = c.getContext('2d');

    const b = document.createElement('canvas');
    b.width = 128; b.height = 128;
    const bg = b.getContext('2d');

    g.fillStyle = baseHex;
    g.fillRect(0, 0, 128, 128);
    bg.fillStyle = '#808080';
    bg.fillRect(0, 0, 128, 128);

    for (let i = 0; i < 650; i++) {
      const x = Math.random() * 128;
      const y = Math.random() * 128;
      const w = streaks ? 8 + Math.random() * 24 : 2 + Math.random() * 5;
      const h = streaks ? 1 + Math.random() * 3 : 2 + Math.random() * 5;

      g.fillStyle = speckHex;
      g.globalAlpha = 0.08 + Math.random() * 0.16;
      g.fillRect(x, y, w, h);

      bg.fillStyle = Math.random() > 0.5 ? '#ffffff' : '#222222';
      bg.globalAlpha = 0.15 + Math.random() * 0.2;
      bg.fillRect(x, y, w, h);
    }
    const map = new THREE.CanvasTexture(c);
    map.wrapS = map.wrapT = THREE.RepeatWrapping;
    const bumpMap = new THREE.CanvasTexture(b);
    bumpMap.wrapS = bumpMap.wrapT = THREE.RepeatWrapping;

    texCache[key] = { map, bumpMap };
    return texCache[key];
  }

  function makeMat(color, metal = 0.2, rough = 0.65, emissive = 0x000000, emInt = 0, texPair = null, bumpScale = 0.08) {
    const cfg = { color, metalness: metal, roughness: rough, emissive, emissiveIntensity: emInt };
    if (texPair) {
      cfg.map = texPair.map;
      cfg.bumpMap = texPair.bumpMap;
      cfg.bumpScale = bumpScale;
    }
    return new THREE.MeshStandardMaterial(cfg);
  }

  // =========================================================
  // 12 LABORS DATA (Smoothly Balanced: Fair Early -> Hard Late)
  // =========================================================
  const LABORS = [
    {
      num: 1, title: "The Nemean Lion", mode: "boss", objective: "SLAY THE NEMEAN LION",
      arenaTheme: "cavern", sky: 0x3b65a8, fog: 0x628bc7, floor: 0x73573b, pillar: 0xd9cbb8,
      platforms: [
        { x: -16, y: 2.8, w: 5.0, h: 0.45 }, { x: -6.5, y: 4.5, w: 4.8, h: 0.45 },
        { x: 6.5, y: 4.5, w: 4.8, h: 0.45 }, { x: 16, y: 2.8, w: 5.0, h: 0.45 }
      ],
      specialName: "GOLDEN ROAR WAVE & POUNCE", coinDrop: 26,
      enemies: [{ name: "NEMEAN LION", hp: 200, speed: 5.8, dmg: 12, cooldown: 1.55, w: 2.8, h: 2.2, color: 0xd69624, accent: 0x63310a, ai: "lion", x: 14, y: 0 }],
      armor: { name: "Nemean Lion Pelt", pct: 14, desc: "+14% Armor (3D Lion Pelt Cape)" },
      weapon: { name: "Heavy Olive Club", melee: 18, throwDmg: 13, throwKind: "Granite Boulder", desc: "18 Melee | Granite Boulders (13)" }
    },
    {
      num: 2, title: "The Lernaean Hydra", mode: "boss", objective: "DEFEAT THE LERNAEAN HYDRA",
      arenaTheme: "swamp", sky: 0x173329, fog: 0x2a5443, floor: 0x2a3825, pillar: 0x4c6649,
      platforms: [
        { x: -17, y: 2.7, w: 4.5, h: 0.42 }, { x: -8.5, y: 4.4, w: 4.4, h: 0.42 },
        { x: 0, y: 2.8, w: 5.2, h: 0.42 }, { x: 8.5, y: 4.4, w: 4.4, h: 0.42 }, { x: 17, y: 2.7, w: 4.5, h: 0.42 }
      ],
      specialName: "TRIPLE ACID LOB & VENOM POOLS", coinDrop: 32,
      enemies: [{ name: "LERNAEAN HYDRA", hp: 280, speed: 5.5, dmg: 15, cooldown: 1.45, w: 3.1, h: 3.3, color: 0x2d8746, accent: 0x9ce332, ai: "hydra", x: 15, y: 0 }],
      armor: { name: "Hydra-Scale Greaves", pct: 20, desc: "+20% Armor (3D Bronze Greaves)" },
      weapon: { name: "Venom-Tipped Spear", melee: 23, throwDmg: 17, throwKind: "Marble Column", desc: "23 Melee | Marble Columns (17)" }
    },
    {
      num: 3, title: "Ceryneian Hind", mode: "miniboss", objective: "DEFEAT GUARDIANS TO CAPTURE THE SACRED HIND",
      claimTitle: "SACRED HIND CAPTURED!", claimSub: "Hercules frees and tames the Golden-Horned Hind!",
      arenaTheme: "grove", propType: "hind_shrine", sky: 0x14334a, fog: 0x2f6982, floor: 0x2f4727, pillar: 0xc2b280,
      platforms: [
        { x: -16, y: 3.2, w: 4.4, h: 0.42 }, { x: -7.5, y: 4.9, w: 4.4, h: 0.42 },
        { x: 0, y: 2.5, w: 5.6, h: 0.42 }, { x: 7.5, y: 4.9, w: 4.4, h: 0.42 }, { x: 16, y: 3.2, w: 4.4, h: 0.42 }
      ],
      specialName: "BLINK DASH & STARBURST", coinDrop: 38,
      enemies: [
        { name: "GROVE SENTINEL I", hp: 170, speed: 6.6, dmg: 16, cooldown: 1.4, w: 2.0, h: 2.7, color: 0x8f6b3e, accent: 0xfff099, ai: "hind", x: 6, y: 0 },
        { name: "GROVE SENTINEL II", hp: 170, speed: 7.0, dmg: 16, cooldown: 1.45, w: 2.0, h: 2.7, color: 0xc29338, accent: 0xfff099, ai: "hind", x: 16, y: 0 }
      ],
      armor: { name: "Golden Antler Helm", pct: 26, speed: 0.08, desc: "+26% Armor, +8% Speed (3D Crested Helm)" },
      weapon: { name: "Arcadian War-Staff", melee: 28, throwDmg: 21, throwKind: "Marble Column", desc: "28 Melee | Marble Columns (21)" }
    },
    {
      num: 4, title: "Erymanthian Boar", mode: "boss", objective: "SUBDUE THE ERYMANTHIAN BOAR",
      arenaTheme: "snow", sky: 0x3b5375, fog: 0x9db8db, floor: 0xd3e1f0, pillar: 0x677a94,
      platforms: [
        { x: -15, y: 3.2, w: 4.8, h: 0.45 }, { x: -5, y: 4.8, w: 4.6, h: 0.45 },
        { x: 5, y: 4.8, w: 4.6, h: 0.45 }, { x: 15, y: 3.2, w: 4.8, h: 0.45 }
      ],
      specialName: "AVALANCHE TUSK CHARGE", coinDrop: 44,
      enemies: [{ name: "ERYMANTHIAN BOAR", hp: 410, speed: 6.8, dmg: 19, cooldown: 1.32, w: 3.2, h: 2.5, color: 0x573a2d, accent: 0xf5ebd6, ai: "boar", x: 15, y: 0 }],
      armor: { name: "Boar-Tusk Pauldrons", pct: 32, desc: "+32% Armor (3D Shoulder Plates)" },
      weapon: { name: "Spiked Iron Mace", melee: 34, throwDmg: 26, throwKind: "Bronze Anvil", desc: "34 Melee | Bronze Anvils (26)" }
    },
    {
      num: 5, title: "Augean Stables", mode: "miniboss", objective: "SLAY MUCK SPAWN TO UNLEASH THE RIVER FLOODGATES",
      claimTitle: "STABLES CLEANSED!", claimSub: "Hercules shatters the floodgates and rivers wash the stables clean!",
      arenaTheme: "stables", propType: "floodgates", sky: 0x453e1f, fog: 0x736937, floor: 0x4f4024, pillar: 0x806a40,
      platforms: [
        { x: -16.5, y: 2.9, w: 4.2, h: 0.42 }, { x: -8, y: 4.6, w: 4.2, h: 0.42 },
        { x: 0, y: 3.0, w: 5.0, h: 0.42 }, { x: 8, y: 4.6, w: 4.2, h: 0.42 }, { x: 16.5, y: 2.9, w: 4.2, h: 0.42 }
      ],
      specialName: "SLUDGE FLOOR GEYSERS", coinDrop: 52,
      enemies: [
        { name: "FILTH SPAWN I", hp: 175, speed: 5.6, dmg: 19, cooldown: 1.35, w: 2.2, h: 2.6, color: 0x5c5228, accent: 0xb3ab39, ai: "sludge", x: 2, y: 0 },
        { name: "FILTH SPAWN II", hp: 175, speed: 5.8, dmg: 19, cooldown: 1.4, w: 2.2, h: 2.6, color: 0x4d4520, accent: 0xa1ba2d, ai: "sludge", x: 11, y: 0 },
        { name: "MUCK WARDEN", hp: 210, speed: 5.4, dmg: 22, cooldown: 1.25, w: 2.7, h: 3.1, color: 0x6b5c29, accent: 0xc9c038, ai: "sludge", x: 18, y: 0 }
      ],
      armor: { name: "River-Blessed Cuirass", pct: 38, desc: "+38% Armor (3D Armored Chestplate)" },
      weapon: { name: "Tidal Trident", melee: 41, throwDmg: 32, throwKind: "Bronze Anvil", desc: "41 Melee | Bronze Anvils (32)" }
    },
    {
      num: 6, title: "Stymphalian Birds", mode: "miniboss", objective: "CLEAR THE IRON-BEAK FLOCK & SOUND THE KROTALA",
      claimTitle: "SKY CLEARED!", claimSub: "Hercules sounds Athena's Bronze Krotala, banishing the flock!",
      arenaTheme: "lake", propType: "krotala", sky: 0x23264a, fog: 0x4f558a, floor: 0x323847, pillar: 0x6d7594,
      platforms: [
        { x: -17, y: 2.6, w: 4.0, h: 0.4 }, { x: -9.5, y: 4.8, w: 4.0, h: 0.4 },
        { x: 0, y: 3.4, w: 4.4, h: 0.4 }, { x: 9.5, y: 4.8, w: 4.0, h: 0.4 }, { x: 17, y: 2.6, w: 4.0, h: 0.4 }
      ],
      specialName: "STEEL FEATHER RAIN", coinDrop: 60,
      enemies: [
        { name: "BRONZE RAPTOR I", hp: 195, speed: 7.0, dmg: 22, cooldown: 1.25, w: 2.3, h: 2.0, color: 0x79889e, accent: 0xe3ecf7, ai: "bird", x: 2, y: 4.6 },
        { name: "BRONZE RAPTOR II", hp: 195, speed: 7.2, dmg: 22, cooldown: 1.3, w: 2.3, h: 2.0, color: 0x606e85, accent: 0xd4e2f5, ai: "bird", x: 11, y: 5.5 },
        { name: "FLOCK MATRIARCH", hp: 245, speed: 7.5, dmg: 24, cooldown: 1.15, w: 2.8, h: 2.4, color: 0x8d9cb3, accent: 0xffd35c, ai: "bird", x: 18, y: 4.2 }
      ],
      armor: { name: "Bronze-Feather Cloak", pct: 44, desc: "+44% Armor (3D Silver Wing Cloak)" },
      weapon: { name: "Athena's War-Hammer", melee: 49, throwDmg: 39, throwKind: "Iron Chariot Wheel", desc: "49 Melee | Chariot Wheels (39)" }
    },
    {
      num: 7, title: "The Cretan Bull", mode: "boss", objective: "DEFEAT THE CRETAN FLAME BULL",
      arenaTheme: "labyrinth", sky: 0x591e12, fog: 0xa64123, floor: 0x4a2419, pillar: 0x9c3d22,
      platforms: [
        { x: -16, y: 3.1, w: 4.5, h: 0.45 }, { x: -6, y: 5.0, w: 4.5, h: 0.45 },
        { x: 6, y: 5.0, w: 4.5, h: 0.45 }, { x: 16, y: 3.1, w: 4.5, h: 0.45 }
      ],
      specialName: "INFERNO BREATH & MAGMA", coinDrop: 68,
      enemies: [{ name: "CRETAN FLAME BULL", hp: 680, speed: 8.0, dmg: 26, cooldown: 1.12, w: 3.4, h: 2.7, color: 0x8a1e14, accent: 0xff9429, ai: "bull", x: 15, y: 0 }],
      armor: { name: "Cretan Horned Plate", pct: 50, desc: "+50% Armor (3D Crimson Plate)" },
      weapon: { name: "Flame-Forged Halberd", melee: 58, throwDmg: 47, throwKind: "Iron Chariot Wheel", desc: "58 Melee | Chariot Wheels (47)" }
    },
    {
      num: 8, title: "Mares of Diomedes", mode: "miniboss", objective: "DEFEAT DIOMEDES & HIS MARES TO CLAIM THE CHARIOT",
      claimTitle: "WAR CHARIOT CLAIMED!", claimSub: "Hercules tames the savage Mares and takes the Thracian Chariot!",
      arenaTheme: "courtyard", propType: "chariot", sky: 0x331626, fog: 0x6e2d43, floor: 0x36202a, pillar: 0x703b4c,
      platforms: [
        { x: -15.5, y: 3.5, w: 4.8, h: 0.45 }, { x: 0, y: 4.6, w: 5.0, h: 0.45 }, { x: 15.5, y: 3.5, w: 4.8, h: 0.45 }
      ],
      specialName: "PHANTOM CHARIOT STAMPEDE", coinDrop: 78,
      enemies: [
        { name: "KING DIOMEDES", hp: 280, speed: 7.8, dmg: 29, cooldown: 1.15, w: 1.7, h: 2.7, color: 0x912438, accent: 0xffd35c, ai: "hippolyta", x: 6, y: 0 },
        { name: "SAVAGE MARE I", hp: 250, speed: 8.4, dmg: 29, cooldown: 1.1, w: 2.7, h: 2.5, color: 0x26151e, accent: 0xff3b3b, ai: "mare", x: 13, y: 0 },
        { name: "SAVAGE MARE II", hp: 250, speed: 8.6, dmg: 29, cooldown: 1.15, w: 2.7, h: 2.5, color: 0x361b29, accent: 0xff5e3b, ai: "mare", x: 19, y: 0 }
      ],
      armor: { name: "Charioteer's Gold Plate", pct: 56, speed: 0.08, desc: "+56% Armor, +8% Speed" },
      weapon: { name: "Sun-Bronzed Greatsword", melee: 68, throwDmg: 56, throwKind: "Solar Pillar", desc: "68 Melee | Solar Pillars (56)" }
    },
    {
      num: 9, title: "Belt of Hippolyta", mode: "boss", objective: "DUEL QUEEN HIPPOLYTA TO CLAIM THE GIRDLE OF ARES",
      claimTitle: "GIRDLE OF ARES CLAIMED!", claimSub: "Queen Hippolyta yields the radiant Belt of Ares to Hercules!",
      arenaTheme: "citadel", propType: "belt", sky: 0x292b57, fog: 0x7d486a, floor: 0x594859, pillar: 0xe6d8c3,
      platforms: [
        { x: -16, y: 2.9, w: 4.6, h: 0.42 }, { x: -7, y: 4.8, w: 4.6, h: 0.42 },
        { x: 7, y: 4.8, w: 4.6, h: 0.42 }, { x: 16, y: 2.9, w: 4.6, h: 0.42 }
      ],
      specialName: "BOOMERANG CHAKRAM & LEAP", coinDrop: 90,
      enemies: [{ name: "QUEEN HIPPOLYTA", hp: 940, speed: 9.0, dmg: 34, cooldown: 0.96, w: 1.8, h: 2.9, color: 0xc43154, accent: 0xffd35c, ai: "hippolyta", x: 15, y: 0 }],
      armor: { name: "Girdle of Ares", pct: 62, maxHp: 25, desc: "+62% Armor, +25 Max HP (Glowing Belt)" },
      weapon: { name: "Amazonian War-Axe", melee: 80, throwDmg: 66, throwKind: "Solar Pillar", desc: "80 Melee | Solar Pillars (66)" }
    },
    {
      num: 10, title: "Cattle of Geryon", mode: "miniboss", objective: "DEFEAT GERYON'S GUARD TO RESCUE THE SACRED RED HERD",
      claimTitle: "SACRED RED HERD RESCUED!", claimSub: "Hercules opens the Erytheian corral and leads the Cattle free!",
      arenaTheme: "canyon", propType: "cattle", sky: 0x4a1612, fog: 0x993221, floor: 0x4f231d, pillar: 0x8c3a27,
      platforms: [
        { x: -16, y: 3.3, w: 4.6, h: 0.45 }, { x: -6, y: 5.2, w: 4.2, h: 0.45 },
        { x: 6, y: 5.2, w: 4.2, h: 0.45 }, { x: 16, y: 3.3, w: 4.6, h: 0.45 }
      ],
      specialName: "TRI-SHIELD VOLLEY & QUAKE", coinDrop: 105,
      enemies: [
        { name: "ORTHRUS (2-HEAD HOUND)", hp: 340, speed: 7.8, dmg: 36, cooldown: 1.0, w: 2.7, h: 2.3, color: 0x3b1b1b, accent: 0xff592b, ai: "lion", x: 5, y: 0 },
        { name: "EURYTION HERDSMAN", hp: 320, speed: 7.4, dmg: 36, cooldown: 1.05, w: 2.0, h: 2.9, color: 0x6e3a20, accent: 0xffb340, ai: "boar", x: 12, y: 0 },
        { name: "GERYON THE 3-BODIED", hp: 520, speed: 7.0, dmg: 40, cooldown: 0.9, w: 3.5, h: 3.7, color: 0x751f1f, accent: 0xffb340, ai: "geryon", x: 19, y: 0 }
      ],
      armor: { name: "Titan Aegis Armor", pct: 68, desc: "+68% Armor (3D Gold Aegis)" },
      weapon: { name: "Zeus Lightning Javelin", melee: 94, throwDmg: 78, throwKind: "Titan Meteor", desc: "94 Melee | Titan Meteors (78)" }
    },
    {
      num: 11, title: "Apples of Hesperides", mode: "boss", objective: "SLAY LADON TO PLUCK THE GOLDEN APPLES",
      claimTitle: "GOLDEN APPLES CLAIMED!", claimSub: "Hercules plucks the immortal Golden Apples from the Sacred Tree!",
      arenaTheme: "garden", propType: "apple_tree", sky: 0x321852, fog: 0xba6936, floor: 0x3a2a47, pillar: 0xd49b35,
      platforms: [
        { x: -17, y: 3.6, w: 4.4, h: 0.4 }, { x: -8.5, y: 5.6, w: 4.4, h: 0.4 },
        { x: 0, y: 2.6, w: 5.2, h: 0.4 }, { x: 8.5, y: 5.6, w: 4.4, h: 0.4 }, { x: 17, y: 3.6, w: 4.4, h: 0.4 }
      ],
      specialName: "GOLDEN DRAGONFIRE SWEEP", coinDrop: 125,
      enemies: [{ name: "LADON THE DRAGON", hp: 1350, speed: 8.5, dmg: 46, cooldown: 0.82, w: 3.9, h: 3.3, color: 0xc9941e, accent: 0xfff08f, ai: "dragon", x: 14, y: 4.8 }],
      armor: { name: "Hesperidean Gold Armor", pct: 74, desc: "+74% Armor (Radiant Gold Armor)" },
      weapon: { name: "Star-Metal Blade", melee: 112, throwDmg: 94, throwKind: "Titan Meteor", desc: "112 Melee | Titan Meteors (94)" }
    },
    {
      num: 12, title: "Cerberus of Hades", mode: "boss", objective: "CONQUER CERBERUS AT THE UNDERWORLD THRONE",
      arenaTheme: "underworld", sky: 0x100512, fog: 0x420b18, floor: 0x1f111c, pillar: 0x571724,
      platforms: [
        { x: -17, y: 2.8, w: 4.4, h: 0.4 }, { x: -8, y: 4.9, w: 4.4, h: 0.4 },
        { x: 0, y: 6.2, w: 4.8, h: 0.4 }, { x: 8, y: 4.9, w: 4.4, h: 0.4 }, { x: 17, y: 2.8, w: 4.4, h: 0.4 }
      ],
      specialName: "HELLFIRE PILLARS & SOUL BARRAGE", coinDrop: 180,
      enemies: [{ name: "CERBERUS, HOUND OF HADES", hp: 1750, speed: 9.4, dmg: 54, cooldown: 0.72, w: 4.1, h: 3.5, color: 0x241321, accent: 0xff2b2b, ai: "cerberus", x: 15, y: 0 }],
      armor: { name: "Mantle of Olympus", pct: 82, desc: "Godhood Achieved!" },
      weapon: { name: "Godslayer Blade", melee: 135, throwDmg: 115, throwKind: "Olympian Star", desc: "Ultimate Victory!" }
    }
  ];

  // =========================================================
  // THREE.JS SCENE SETUP
  // =========================================================
  const container = document.getElementById('game-container');
  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.shadowMap.enabled = true;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;
  renderer.toneMapping = THREE.ACESFilmicToneMapping;
  renderer.toneMappingExposure = 1.08;
  container.appendChild(renderer.domElement);

  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(45, 16 / 9, 0.5, 180);
  camera.position.set(0, 6.8, 22.8);
  camera.lookAt(0, 3.8, 0);

  function handleResize() {
    const w = container.clientWidth;
    const h = container.clientHeight;
    renderer.setSize(w, h, false);
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
  }
  window.addEventListener('resize', handleResize);
  handleResize();

  scene.add(new THREE.AmbientLight(0xffffff, 0.55));

  const sunLight = new THREE.DirectionalLight(0xfff4db, 1.25);
  sunLight.position.set(10, 28, 18);
  sunLight.castShadow = true;
  sunLight.shadow.mapSize.width = 2048;
  sunLight.shadow.mapSize.height = 2048;
  sunLight.shadow.camera.near = 2;
  sunLight.shadow.camera.far = 70;
  sunLight.shadow.camera.left = -28;
  sunLight.shadow.camera.right = 28;
  sunLight.shadow.camera.top = 18;
  sunLight.shadow.camera.bottom = -8;
  scene.add(sunLight);

  const rimLight = new THREE.PointLight(0xff8844, 0.9, 55);
  rimLight.position.set(0, 8, -9);
  scene.add(rimLight);

  const envGroup = new THREE.Group();
  scene.add(envGroup);
  const dynamicGroup = new THREE.Group();
  scene.add(dynamicGroup);

  const ARENA_HALF_W = 24.0;
  let currentPlatforms = [];
  let objectivePropGroup = null;
  let objectiveParts = {};
  let ambientWeather = [];

  // =========================================================
  // REALISTIC SCULPTED 3D CHARACTER & ENEMY BUILDERS
  // =========================================================
  let playerMesh = null;
  let playerParts = {};

  function buildPlayer3D() {
    if (playerMesh) scene.remove(playerMesh);
    const g = new THREE.Group();
    const t = player.armorTier;

    const skinTex = getProceduralTextures('skin', '#e3ac7f', '#bd8258', false);
    const skinMat = makeMat(0xffffff, 0.05, 0.62, 0, 0, skinTex, 0.03);
    const hairMat = makeMat(0x361b08, 0.05, 0.85);

    let torsoColor = '#cfa072';
    let metal = 0.1;
    if (t >= 10) { torsoColor = '#ffd347'; metal = 0.85; }
    else if (t >= 7) { torsoColor = '#9c281e'; metal = 0.65; }
    else if (t >= 4) { torsoColor = '#7d90ad'; metal = 0.65; }
    else if (t >= 1) { torsoColor = '#8f5226'; metal = 0.25; }

    const armorTex = getProceduralTextures('armor_' + t, torsoColor, '#ffffff', true);
    const armorMat = makeMat(0xffffff, metal, 0.36, 0, 0, armorTex, 0.05);
    const greaveMat = t >= 2 ? makeMat(0xc49535, 0.78, 0.28) : skinMat;
    const leatherMat = makeMat(0x523117, 0.1, 0.72);

    function makeLeg(xOff) {
      const lg = new THREE.Group();
      lg.position.set(xOff, 0.94, 0);
      const thigh = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.14, 0.48, 12), skinMat);
      thigh.position.y = -0.22;
      const knee = new THREE.Mesh(new THREE.SphereGeometry(0.13, 10, 10), greaveMat);
      knee.position.y = -0.46;
      const shin = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.1, 0.44, 12), greaveMat);
      shin.position.y = -0.68;
      const boot = new THREE.Mesh(new THREE.BoxGeometry(0.24, 0.15, 0.38), leatherMat);
      boot.position.set(0, -0.88, 0.06);
      thigh.castShadow = shin.castShadow = boot.castShadow = true;
      lg.add(thigh, knee, shin, boot);
      return lg;
    }
    const leftLeg = makeLeg(-0.22);
    const rightLeg = makeLeg(0.22);
    g.add(leftLeg, rightLeg);

    const waist = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.36, 0.38, 14), armorMat);
    waist.position.y = 1.06;
    const chest = new THREE.Mesh(new THREE.CylinderGeometry(0.47, 0.33, 0.62, 14), armorMat);
    chest.position.y = 1.5;
    const pecL = new THREE.Mesh(new THREE.SphereGeometry(0.23, 12, 10), armorMat);
    pecL.position.set(-0.18, 1.56, 0.2);
    const pecR = pecL.clone(); pecR.position.x = 0.18;
    chest.castShadow = waist.castShadow = true;
    g.add(waist, chest, pecL, pecR);

    for (let si = -2; si <= 2; si++) {
      const strip = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.34, 0.06), leatherMat);
      strip.position.set(si * 0.14, 0.82, 0.31);
      strip.rotation.x = -0.15;
      g.add(strip);
    }

    if (t >= 9) {
      const belt = new THREE.Mesh(new THREE.TorusGeometry(0.36, 0.07, 8, 16), makeMat(0xff3333, 0.5, 0.3, 0xff2222, 0.5));
      belt.rotation.x = Math.PI / 2;
      belt.position.y = 0.98;
      g.add(belt);
    }

    if (t >= 4) {
      const pMat = makeMat(t >= 10 ? 0xffe066 : 0xb5c2d6, 0.82, 0.28);
      const pL = new THREE.Mesh(new THREE.SphereGeometry(0.28, 12, 10, 0, Math.PI * 2, 0, Math.PI * 0.6), pMat);
      pL.position.set(-0.52, 1.74, 0);
      pL.rotation.z = 0.42;
      const pR = pL.clone(); pR.position.x = 0.52; pR.rotation.z = -0.42;
      g.add(pL, pR);
    }

    let capeMesh = null;
    if (t >= 1) {
      const capeColor = t >= 10 ? 0xffcf40 : t >= 6 ? 0x7e94b8 : 0xc47e27;
      capeMesh = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.58, 1.32, 12, 1, true, 0, Math.PI), makeMat(capeColor, 0.1, 0.8));
      capeMesh.material.side = THREE.DoubleSide;
      capeMesh.position.set(0, 1.15, -0.2);
      capeMesh.rotation.x = 0.2;
      capeMesh.rotation.y = Math.PI / 2;
      capeMesh.castShadow = true;
      g.add(capeMesh);
    }

    const neck = new THREE.Mesh(new THREE.CylinderGeometry(0.15, 0.19, 0.22, 10), skinMat);
    neck.position.y = 1.86;
    const head = new THREE.Mesh(new THREE.SphereGeometry(0.27, 14, 12), skinMat);
    head.position.y = 2.1;
    const nose = new THREE.Mesh(new THREE.ConeGeometry(0.05, 0.14, 6), skinMat);
    nose.rotation.x = Math.PI / 2;
    nose.position.set(0, 2.08, 0.27);
    const eyeW = makeMat(0xffffff, 0, 0.3);
    const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.045, 6, 6), eyeW);
    eyeL.position.set(-0.09, 2.14, 0.24);
    const eyeR = eyeL.clone(); eyeR.position.x = 0.09;
    const beard = new THREE.Mesh(new THREE.SphereGeometry(0.24, 10, 10, 0, Math.PI * 2, Math.PI * 0.45, Math.PI * 0.55), hairMat);
    beard.position.set(0, 2.02, 0.05);
    head.castShadow = true;
    g.add(neck, head, nose, eyeL, eyeR, beard);

    if (t >= 3) {
      const helmMat = makeMat(t >= 10 ? 0xffd747 : 0xd4a135, 0.85, 0.28);
      const dome = new THREE.Mesh(new THREE.SphereGeometry(0.29, 12, 10, 0, Math.PI * 2, 0, Math.PI * 0.55), helmMat);
      dome.position.y = 2.12;
      const crest = new THREE.Mesh(new THREE.TorusGeometry(0.25, 0.06, 6, 12, Math.PI), makeMat(t >= 7 ? 0xff3b3b : 0xffffff, 0.2, 0.5));
      crest.rotation.y = Math.PI / 2;
      crest.position.y = 2.28;
      g.add(dome, crest);
    } else {
      const hair = new THREE.Mesh(new THREE.SphereGeometry(0.28, 12, 10, 0, Math.PI * 2, 0, Math.PI * 0.52), hairMat);
      hair.position.set(0, 2.12, -0.02);
      g.add(hair);
    }

    const armPivot = new THREE.Group();
    armPivot.position.set(0.54, 1.68, 0);
    const deltoid = new THREE.Mesh(new THREE.SphereGeometry(0.16, 10, 10), skinMat);
    const bicep = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.12, 0.36, 10), skinMat);
    bicep.position.y = -0.18;
    const forearm = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.09, 0.34, 10), skinMat);
    forearm.position.set(0, -0.44, 0.1);
    forearm.rotation.x = -0.45;
    armPivot.add(deltoid, bicep, forearm);

    const wt = player.weaponTier;
    const wepMat = makeMat(
      wt >= 10 ? 0x80f7ff : wt >= 7 ? 0xff802b : wt >= 4 ? 0xb5c4d9 : 0x73461f,
      wt >= 3 ? 0.82 : 0.15, 0.3,
      wt >= 10 ? 0x44d9ff : 0x000000, wt >= 10 ? 0.5 : 0
    );
    const wepShaft = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.05, 1.4, 8), leatherMat);
    wepShaft.position.set(0, -0.5, 0.45);
    wepShaft.rotation.x = Math.PI / 2.2;
    const wepHead = new THREE.Mesh(
      wt >= 7 ? new THREE.BoxGeometry(0.34, 0.55, 0.14) : new THREE.DodecahedronGeometry(0.22, 0),
      wepMat
    );
    wepHead.position.set(0, -0.24, 0.94);
    wepHead.castShadow = true;
    armPivot.add(wepShaft, wepHead);
    g.add(armPivot);

    const leftArm = new THREE.Group();
    leftArm.position.set(-0.54, 1.68, 0);
    leftArm.add(deltoid.clone(), bicep.clone(), forearm.clone());
    g.add(leftArm);

    playerParts = { leftLeg, rightLeg, armPivot, leftArm, capeMesh };
    playerMesh = g;
    scene.add(playerMesh);
  }

  function createHeavyThrownMesh(tier) {
    if (tier <= 1) {
      const rockTex = getProceduralTextures('rock', '#8a8275', '#4f4a42', false);
      return new THREE.Mesh(new THREE.DodecahedronGeometry(0.46, 0), makeMat(0xffffff, 0.1, 0.88, 0, 0, rockTex, 0.12));
    } else if (tier <= 3) {
      const marTex = getProceduralTextures('marble', '#e8e0d2', '#b0a695', true);
      const m = new THREE.Mesh(new THREE.CylinderGeometry(0.28, 0.28, 0.98, 12), makeMat(0xffffff, 0.15, 0.45, 0, 0, marTex, 0.08));
      m.rotation.z = Math.PI / 2;
      return m;
    } else if (tier <= 5) {
      return new THREE.Mesh(new THREE.BoxGeometry(0.75, 0.48, 0.52), makeMat(0xc48b3b, 0.82, 0.28));
    } else if (tier <= 7) {
      return new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.14, 10, 16), makeMat(0x707b8c, 0.85, 0.3, 0xff5e1a, 0.25));
    } else if (tier <= 9) {
      return new THREE.Mesh(new THREE.CylinderGeometry(0.3, 0.3, 1.05, 8), makeMat(0xffc940, 0.75, 0.25, 0xff8800, 0.55));
    } else {
      return new THREE.Mesh(new THREE.DodecahedronGeometry(0.52, 0), makeMat(0x7cf5ff, 0.85, 0.2, 0x3dc8ff, 0.8));
    }
  }

  function buildEnemy3D(cfg) {
    const g = new THREE.Group();
    const furTex = getProceduralTextures('enemy_' + cfg.ai + cfg.color, '#' + cfg.color.toString(16).padStart(6, '0'), '#1a1410', true);
    const bodyMat = makeMat(0xffffff, 0.2, 0.65, 0, 0, furTex, 0.12);
    const accMat = makeMat(cfg.accent, 0.55, 0.35, cfg.ai === 'bull' || cfg.ai === 'cerberus' ? cfg.accent : 0x000000, 0.35);
    const eyeMat = makeMat(0xffffff, 0.1, 0.2, 0xff3b3b, 0.95);
    const fangMat = makeMat(0xfff7e6, 0.1, 0.3);
    const subParts = [];
    const legParts = [];

    const w = cfg.w, h = cfg.h;

    if (cfg.ai === 'lion' || cfg.ai === 'boar' || cfg.ai === 'bull' || cfg.ai === 'mare' || cfg.ai === 'hind' || cfg.ai === 'cerberus') {
      const ribcage = new THREE.Mesh(new THREE.SphereGeometry(w * 0.38, 16, 14), bodyMat);
      ribcage.scale.set(0.9, 0.85, 1.28);
      ribcage.position.set(0, h * 0.54, w * 0.12);
      const haunch = new THREE.Mesh(new THREE.SphereGeometry(w * 0.32, 14, 12), bodyMat);
      haunch.position.set(0, h * 0.49, -w * 0.25);
      ribcage.castShadow = haunch.castShadow = true;
      g.add(ribcage, haunch);

      [[-0.45, 0.28], [0.45, 0.28], [-0.42, -0.3], [0.42, -0.3]].forEach(([lx, lz]) => {
        const legPivot = new THREE.Group();
        legPivot.position.set(lx * w * 0.55, h * 0.45, lz * w);
        const upper = new THREE.Mesh(new THREE.CylinderGeometry(w * 0.09, w * 0.07, h * 0.26, 10), bodyMat);
        upper.position.y = -h * 0.12;
        const lower = new THREE.Mesh(new THREE.CylinderGeometry(w * 0.065, w * 0.045, h * 0.24, 10), accMat);
        lower.position.y = -h * 0.34;
        upper.castShadow = lower.castShadow = true;
        legPivot.add(upper, lower);
        g.add(legPivot);
        legParts.push(legPivot);
      });

      const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.06, 0.03, w * 0.55, 6), accMat);
      tail.position.set(0, h * 0.56, -w * 0.55);
      tail.rotation.x = -0.9;
      g.add(tail);
      subParts.push(tail);

      const headsCount = cfg.ai === 'cerberus' ? 3 : 1;
      for (let hi = 0; hi < headsCount; hi++) {
        const hx = headsCount === 3 ? (hi - 1) * 0.76 : 0;
        const neck = new THREE.Mesh(new THREE.CylinderGeometry(w * 0.14, w * 0.21, h * 0.36, 10), bodyMat);
        neck.position.set(hx, h * 0.72, w * 0.38);
        neck.rotation.x = 0.5;
        const skull = new THREE.Mesh(new THREE.SphereGeometry(w * 0.21, 12, 12), bodyMat);
        skull.position.set(hx, h * 0.87, w * 0.52);
        const snout = new THREE.Mesh(new THREE.CylinderGeometry(w * 0.09, w * 0.14, w * 0.28, 8), accMat);
        snout.rotation.x = Math.PI / 2;
        snout.position.set(hx, h * 0.82, w * 0.67);

        const fL = new THREE.Mesh(new THREE.ConeGeometry(0.04, 0.14, 5), fangMat);
        fL.rotation.x = Math.PI;
        fL.position.set(hx - 0.12, h * 0.76, w * 0.76);
        const fR = fL.clone(); fR.position.x = hx + 0.12;

        const eL = new THREE.Mesh(new THREE.SphereGeometry(0.08, 6, 6), eyeMat);
        eL.position.set(hx - w * 0.1, h * 0.91, w * 0.64);
        const eR = eL.clone(); eR.position.x = hx + w * 0.1;
        g.add(neck, skull, snout, fL, fR, eL, eR);

        if (cfg.ai === 'lion') {
          const mane = new THREE.Mesh(new THREE.TorusGeometry(w * 0.25, w * 0.11, 10, 16), accMat);
          mane.position.set(hx, h * 0.83, w * 0.45);
          g.add(mane);
        } else if (cfg.ai === 'bull' || cfg.ai === 'boar' || cfg.ai === 'hind') {
          const hornL = new THREE.Mesh(new THREE.ConeGeometry(0.11, 0.8, 8), accMat);
          hornL.position.set(hx - 0.36, h * 0.99, w * 0.52);
          hornL.rotation.z = 0.55; hornL.rotation.x = 0.3;
          const hornR = hornL.clone(); hornR.position.x = hx + 0.36; hornR.rotation.z = -0.55;
          g.add(hornL, hornR);
        }
      }
    } else if (cfg.ai === 'hydra') {
      const coil = new THREE.Mesh(new THREE.TorusGeometry(w * 0.35, w * 0.17, 12, 20), bodyMat);
      coil.rotation.x = Math.PI / 2;
      coil.position.y = h * 0.18;
      g.add(coil);

      for (let i = -1; i <= 1; i++) {
        const ng = new THREE.Group();
        ng.position.set(i * 0.72, h * 0.25, 0);
        const seg1 = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.32, h * 0.46, 12), bodyMat);
        seg1.position.y = h * 0.22;
        const seg2 = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.24, h * 0.42, 12), bodyMat);
        seg2.position.set(0, h * 0.55, 0.25);
        seg2.rotation.x = 0.45;
        const head = new THREE.Mesh(new THREE.ConeGeometry(0.36, 0.88, 8), accMat);
        head.rotation.x = Math.PI / 2;
        head.position.set(0, h * 0.72, 0.65);
        const e1 = new THREE.Mesh(new THREE.SphereGeometry(0.09, 6, 6), eyeMat);
        e1.position.set(-0.15, h * 0.76, 0.82);
        const e2 = e1.clone(); e2.position.x = 0.15;
        ng.add(seg1, seg2, head, e1, e2);
        g.add(ng);
        subParts.push(ng);
      }
    } else if (cfg.ai === 'bird' || cfg.ai === 'dragon') {
      const body = new THREE.Mesh(new THREE.SphereGeometry(w * 0.35, 16, 14), bodyMat);
      body.scale.set(0.8, 0.8, 1.48);
      body.position.y = h * 0.45;
      body.castShadow = true;
      const head = new THREE.Mesh(new THREE.SphereGeometry(w * 0.19, 12, 12), bodyMat);
      head.position.set(0, h * 0.68, w * 0.46);
      const beak = new THREE.Mesh(new THREE.ConeGeometry(w * 0.12, w * 0.45, 8), accMat);
      beak.rotation.x = Math.PI / 2;
      beak.position.set(0, h * 0.66, w * 0.74);
      const eL = new THREE.Mesh(new THREE.SphereGeometry(0.1, 6, 6), eyeMat);
      eL.position.set(-0.2, h * 0.72, w * 0.56);
      const eR = eL.clone(); eR.position.x = 0.2;
      g.add(body, head, beak, eL, eR);

      [-1, 1].forEach(side => {
        const wg = new THREE.Group();
        wg.position.set(side * w * 0.28, h * 0.55, 0);
        const wing = new THREE.Mesh(new THREE.BoxGeometry(w * 0.65, 0.12, w * 0.48), accMat);
        wing.position.x = side * w * 0.32;
        wg.add(wing);
        g.add(wg);
        subParts.push(wg);
      });
    } else {
      [-1, 1].forEach(side => {
        const lg = new THREE.Group();
        lg.position.set(side * w * 0.22, h * 0.42, 0);
        const leg = new THREE.Mesh(new THREE.CylinderGeometry(0.18, 0.12, h * 0.42, 10), bodyMat);
        leg.position.y = -h * 0.21;
        leg.castShadow = true;
        lg.add(leg);
        g.add(lg);
        legParts.push(lg);
      });
      const torso = new THREE.Mesh(new THREE.CylinderGeometry(w * 0.38, w * 0.24, h * 0.44, 14), bodyMat);
      torso.position.y = h * 0.6;
      torso.castShadow = true;
      g.add(torso);

      const heads = cfg.ai === 'geryon' ? 3 : 1;
      for (let hi = 0; hi < heads; hi++) {
        const hx = heads === 3 ? (hi - 1) * 0.82 : 0;
        const hd = new THREE.Mesh(new THREE.SphereGeometry(w * 0.17, 12, 12), accMat);
        hd.position.set(hx, h * 0.9, 0);
        const e1 = new THREE.Mesh(new THREE.SphereGeometry(0.07, 6, 6), eyeMat);
        e1.position.set(hx - 0.12, h * 0.92, w * 0.14);
        const e2 = e1.clone(); e2.position.x = hx + 0.12;
        g.add(hd, e1, e2);
      }

      const armL = new THREE.Mesh(new THREE.CylinderGeometry(0.14, 0.1, h * 0.36, 8), accMat);
      armL.position.set(-w * 0.45, h * 0.56, 0.1);
      const armR = armL.clone(); armR.position.x = w * 0.45;
      g.add(armL, armR);
    }

    scene.add(g);
    return { mesh: g, subParts, legParts };
  }

  // =========================================================
  // 12 DISTINCT WIDE 3D ARENAS + OBJECTIVE PROPS BUILDER
  // =========================================================
  function buildArena3D(L) {
    while (envGroup.children.length > 0) envGroup.remove(envGroup.children[0]);
    objectivePropGroup = null;
    objectiveParts = {};
    ambientWeather = [];

    scene.background = new THREE.Color(L.sky);
    scene.fog = new THREE.Fog(L.fog, 28, 80);

    const floorTex = getProceduralTextures('fl_' + L.arenaTheme, '#' + L.floor.toString(16).padStart(6, '0'), '#1a1510', false);
    floorTex.map.repeat.set(6, 2); floorTex.bumpMap.repeat.set(6, 2);
    const platTex = getProceduralTextures('pl_' + L.arenaTheme, '#' + L.pillar.toString(16).padStart(6, '0'), '#383028', true);

    const floor = new THREE.Mesh(new THREE.BoxGeometry(58, 2, 12), makeMat(0xffffff, 0.12, 0.86, 0, 0, floorTex, 0.15));
    floor.position.set(0, -1, 0);
    floor.receiveShadow = true;
    envGroup.add(floor);

    const trim = new THREE.Mesh(new THREE.BoxGeometry(58, 0.18, 12.1), makeMat(L.pillar, 0.35, 0.5));
    trim.position.set(0, -0.05, 0);
    trim.receiveShadow = true;
    envGroup.add(trim);

    currentPlatforms = L.platforms;
    const platMat = makeMat(0xffffff, 0.2, 0.55, 0, 0, platTex, 0.1);
    for (const p of currentPlatforms) {
      const pm = new THREE.Mesh(new THREE.BoxGeometry(p.w, p.h, 2.5), platMat);
      pm.position.set(p.x, p.y - p.h / 2, 0);
      pm.castShadow = true;
      pm.receiveShadow = true;
      envGroup.add(pm);
    }

    const decMat = makeMat(0xffffff, 0.15, 0.72, 0, 0, platTex, 0.1);
    if (L.arenaTheme === 'cavern' || L.arenaTheme === 'canyon' || L.arenaTheme === 'snow') {
      for (let i = -6; i <= 6; i++) {
        const sp = new THREE.Mesh(new THREE.ConeGeometry(1.6 + (Math.abs(i) % 2) * 0.8, 9 + Math.abs(i) * 1.1, 6), decMat);
        sp.position.set(i * 4.4, 4.2, -7.2 - (Math.abs(i) % 3));
        envGroup.add(sp);
      }
      if (L.arenaTheme === 'snow') {
        const snowMat = makeMat(0xffffff, 0, 0.9, 0xffffff, 0.3);
        for (let i = 0; i < 65; i++) {
          const fl = new THREE.Mesh(new THREE.SphereGeometry(0.11, 4, 4), snowMat);
          fl.position.set((Math.random() - 0.5) * 52, Math.random() * 12, (Math.random() - 0.5) * 9);
          envGroup.add(fl);
          ambientWeather.push({ mesh: fl, vy: -2.0 - Math.random(), resetY: 12 });
        }
      }
    } else if (L.arenaTheme === 'swamp' || L.arenaTheme === 'grove' || L.arenaTheme === 'lake') {
      const trunkMat = makeMat(0x472f1c, 0.05, 0.9);
      const leafMat = makeMat(L.arenaTheme === 'grove' ? 0x225c30 : 0x3b4d2b, 0.05, 0.8);
      for (let i = -6; i <= 6; i++) {
        if (i === 0) continue;
        const tr = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.48, 7.5, 8), trunkMat);
        tr.position.set(i * 4.2, 3.7, -6.8);
        const top = new THREE.Mesh(new THREE.ConeGeometry(2.1, 4.8, 7), leafMat);
        top.position.set(i * 4.2, 7.6, -6.8);
        envGroup.add(tr, top);
      }
      if (L.arenaTheme === 'swamp' || L.arenaTheme === 'lake') {
        const water = new THREE.Mesh(
          new THREE.PlaneGeometry(110, 35),
          makeMat(L.arenaTheme === 'swamp' ? 0x386629 : 0x294b78, 0.4, 0.2, L.arenaTheme === 'swamp' ? 0x4b8f29 : 0x102040, 0.4)
        );
        water.rotation.x = -Math.PI / 2;
        water.position.set(0, -1.6, -7);
        envGroup.add(water);
      }
    } else if (L.arenaTheme === 'underworld') {
      const lava = new THREE.Mesh(new THREE.PlaneGeometry(120, 40), makeMat(0xff2b00, 0, 1, 0xff3b00, 1.3));
      lava.rotation.x = -Math.PI / 2;
      lava.position.set(0, -2.3, -8);
      envGroup.add(lava);
      for (let i = -6; i <= 6; i++) {
        const ob = new THREE.Mesh(new THREE.ConeGeometry(1.2, 11, 4), makeMat(0x1f1421, 0.3, 0.5));
        ob.position.set(i * 4.4, 5.0, -7.0);
        envGroup.add(ob);
      }
    } else {
      for (let i = -6; i <= 6; i++) {
        if (i === 0 && L.propType) continue;
        const col = new THREE.Mesh(new THREE.CylinderGeometry(0.42, 0.5, 10.5, 12), decMat);
        col.position.set(i * 4.4, 5.2, -6.6);
        const cap = new THREE.Mesh(new THREE.BoxGeometry(1.4, 0.45, 1.4), decMat);
        cap.position.set(i * 4.4, 10.6, -6.6);
        envGroup.add(col, cap);
      }
    }

    if (L.propType) {
      const og = new THREE.Group();
      og.position.set(0, 0, -2.6);
      if (L.propType === 'hind_shrine') {
        const cage = new THREE.Mesh(new THREE.CylinderGeometry(1.3, 1.3, 2.7, 10, 1, true), makeMat(0xffd859, 0.8, 0.2, 0xffaa00, 0.5));
        cage.material.wireframe = true;
        cage.position.y = 1.35;
        const hind = new THREE.Group();
        const body = new THREE.Mesh(new THREE.SphereGeometry(0.65, 12, 10), makeMat(0xffdf6b, 0.65, 0.3, 0xffd000, 0.4));
        body.scale.set(0.8, 0.8, 1.4);
        const antlers = new THREE.Mesh(new THREE.ConeGeometry(0.25, 0.9, 6), makeMat(0xffffff, 0.8, 0.2));
        antlers.position.set(0, 0.7, 0.3);
        hind.add(body, antlers);
        hind.position.y = 0.8;
        og.add(cage, hind);
        objectiveParts = { cage, hind };
      } else if (L.propType === 'floodgates') {
        const gateL = new THREE.Mesh(new THREE.BoxGeometry(2.3, 4.0, 0.5), makeMat(0x6e4f28, 0.3, 0.7));
        gateL.position.set(-1.18, 2.0, 0);
        const gateR = gateL.clone();
        gateR.position.x = 1.18;
        const river = new THREE.Mesh(new THREE.BoxGeometry(4.4, 3.6, 0.4), makeMat(0x2fa8ff, 0.2, 0.2, 0x1a85ff, 0.8));
        river.position.set(0, 1.8, -0.5);
        og.add(gateL, gateR, river);
        objectiveParts = { gateL, gateR, river };
      } else if (L.propType === 'krotala') {
        const ped = new THREE.Mesh(new THREE.CylinderGeometry(0.6, 0.8, 1.4, 10), decMat);
        ped.position.y = 0.7;
        const krot = new THREE.Mesh(new THREE.TorusGeometry(0.55, 0.14, 8, 16), makeMat(0xffd35c, 0.85, 0.2, 0xffaa00, 0.7));
        krot.position.y = 2.0;
        og.add(ped, krot);
        objectiveParts = { krot };
      } else if (L.propType === 'chariot') {
        const body = new THREE.Mesh(new THREE.BoxGeometry(2.5, 1.2, 1.5), makeMat(0xd49b35, 0.8, 0.3));
        body.position.y = 1.0;
        const w1 = new THREE.Mesh(new THREE.TorusGeometry(0.65, 0.14, 8, 14), makeMat(0x8c5920, 0.7, 0.4));
        w1.position.set(-0.9, 0.7, 0.75);
        const w2 = w1.clone(); w2.position.x = 0.9;
        og.add(body, w1, w2);
        objectiveParts = { chariot: og };
      } else if (L.propType === 'belt') {
        const belt = new THREE.Mesh(new THREE.TorusGeometry(0.75, 0.18, 10, 20), makeMat(0xffd747, 0.85, 0.2, 0xff5429, 0.8));
        belt.position.y = 2.6;
        og.add(belt);
        objectiveParts = { belt };
      } else if (L.propType === 'cattle') {
        const fence = new THREE.Mesh(new THREE.BoxGeometry(5.6, 1.2, 0.2), makeMat(0x5c381c, 0.1, 0.85));
        fence.position.set(0, 0.6, 0.9);
        const cows = [];
        for (let ci = -1; ci <= 1; ci++) {
          const cow = new THREE.Mesh(new THREE.BoxGeometry(1.3, 0.9, 0.7), makeMat(0x9e2f24, 0.1, 0.8));
          cow.position.set(ci * 1.8, 0.65, 0);
          og.add(cow);
          cows.push(cow);
        }
        og.add(fence);
        objectiveParts = { fence, cows };
      } else if (L.propType === 'apple_tree') {
        const trunk = new THREE.Mesh(new THREE.CylinderGeometry(0.45, 0.75, 5.5, 10), makeMat(0x52341b, 0.1, 0.85));
        trunk.position.y = 2.75;
        const canopy = new THREE.Mesh(new THREE.SphereGeometry(2.7, 12, 10), makeMat(0x2c6b31, 0.1, 0.7));
        canopy.position.y = 6.2;
        og.add(trunk, canopy);
        const apples = [];
        for (let ai = 0; ai < 5; ai++) {
          const ap = new THREE.Mesh(new THREE.SphereGeometry(0.32, 10, 10), makeMat(0xffd738, 0.85, 0.2, 0xffaa00, 0.8));
          ap.position.set((ai - 2) * 0.9, 5.2 + (ai % 2) * 1.0, 1.5);
          og.add(ap);
          apples.push(ap);
        }
        objectiveParts = { apples };
      }
      envGroup.add(og);
      objectivePropGroup = og;
    }
  }

  // =========================================================
  // GAME STATE & ENTITIES
  // =========================================================
  let gameState = 'TITLE';
  let currentLaborIdx = 0;
  let stateTimer = 0;
  let shakeTimer = 0;
  let totalCoins = 0;
  let startTimeMs = 0;

  const keys = {};
  const justPressed = {};

  const player = {
    x: -16, y: 0, w: 1.0, h: 2.15,
    vx: 0, vy: 0, facing: 1,
    onGround: true,
    lives: 5, maxLives: 5,
    hp: 100, maxHp: 100,
    coins: 0,
    armorPct: 0, armorTier: 0, armorName: "Simple Tunic",
    weaponTier: 0, weaponName: "Olive Club", throwKind: "Granite Boulder",
    meleeDmg: 14, throwDmg: 10, bonusMelee: 0, bonusThrow: 0,
    speedMult: 1, dashCooldownMult: 1,
    superMeter: 0,
    invulnTimer: 0,
    dashTimer: 0, dashCooldown: 0,
    throwCooldown: 0, meleeTimer: 0, meleeCooldown: 0,
    dropThroughTimer: 0,
    parryBuffer: 0,
    animTime: 0
  };

  let enemies = [];
  let playerThrows = [];
  let bossAttacks = [];
  let floorHazards = [];
  let coins3D = [];
  let particles3D = [];

  window.addEventListener('keydown', (e) => {
    if (['Space', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(e.code)) e.preventDefault();
    if (!keys[e.code]) justPressed[e.code] = true;
    keys[e.code] = true;
    if (e.code === 'KeyM') document.getElementById('mute-btn').click();
    if (gameState === 'TITLE' && (e.code === 'Enter' || e.code === 'Space')) startNewGame();
  });
  window.addEventListener('keyup', (e) => { keys[e.code] = false; });

  const hud = document.getElementById('hud');
  const centerBanner = document.getElementById('center-banner');
  const bannerMain = document.getElementById('banner-main');
  const bannerSub = document.getElementById('banner-sub');
  const skipCoinsBtn = document.getElementById('skip-coins-btn');

  function hideOverlays() {
    document.getElementById('title-screen').classList.add('hidden');
    document.getElementById('forge-screen').classList.add('hidden');
    document.getElementById('gameover-screen').classList.add('hidden');
    document.getElementById('victory-screen').classList.add('hidden');
    skipCoinsBtn.classList.add('hidden');
  }

  function showBanner(main, sub = '', dur = 1.6) {
    bannerMain.textContent = main;
    bannerSub.textContent = sub;
    centerBanner.classList.remove('hidden');
    if (dur > 0) setTimeout(() => { if (bannerMain.textContent === main) centerBanner.classList.add('hidden'); }, dur * 1000);
  }

  function clearAllDynamic() {
    while (dynamicGroup.children.length > 0) dynamicGroup.remove(dynamicGroup.children[0]);
    for (const en of enemies) if (en.mesh) scene.remove(en.mesh);
    enemies = [];
    playerThrows = [];
    bossAttacks = [];
    floorHazards = [];
    coins3D = [];
    particles3D = [];
  }

  function startNewGame() {
    ensureAudio();
    currentLaborIdx = 0;
    totalCoins = 0;
    startTimeMs = performance.now();
    Object.assign(player, {
      lives: 5, maxLives: 5,
      hp: 100, maxHp: 100, coins: 0,
      armorPct: 0, armorTier: 0, armorName: "Simple Tunic",
      weaponTier: 0, weaponName: "Olive Club", throwKind: "Granite Boulder",
      meleeDmg: 14, throwDmg: 10, bonusMelee: 0, bonusThrow: 0,
      speedMult: 1, dashCooldownMult: 1, superMeter: 0
    });
    startLabor(0);
  }

  function startLabor(idx) {
    hideOverlays();
    clearAllDynamic();
    const L = LABORS[idx];

    buildArena3D(L);
    buildPlayer3D();

    Object.assign(player, {
      x: -17, y: 0, vx: 0, vy: 0, facing: 1, onGround: true,
      invulnTimer: 0, dashTimer: 0, dashCooldown: 0,
      throwCooldown: 0, meleeTimer: 0, meleeCooldown: 0, dropThroughTimer: 0
    });

    enemies = L.enemies.map((cfg, i) => {
      const built = buildEnemy3D(cfg);
      return {
        ...cfg,
        maxHp: cfg.hp,
        vx: 0, vy: 0, facing: -1,
        state: 'idle',
        timer: 0.7 + i * 0.4,
        phase2: false, hurtFlash: 0, onGround: cfg.ai !== 'bird' && cfg.ai !== 'dragon',
        mesh: built.mesh,
        subParts: built.subParts,
        legParts: built.legParts
      };
    });

    buildBossBarsDOM();
    hud.classList.remove('hidden');
    updateHUD();

    gameState = 'INTRO';
    stateTimer = 1.5;
    const modeTag = L.mode === 'miniboss' ? 'MINI-BOSS OBJECTIVE' : 'BOSS FIGHT';
    showBanner(`LABOR ${L.num}: ${L.title.toUpperCase()}`, `${modeTag} — ${L.objective}`, 1.45);
  }

  function buildBossBarsDOM() {
    const L = LABORS[currentLaborIdx];
    document.getElementById('hud-objective').textContent = L.objective;
    document.getElementById('hud-boss-ability').textContent = `SPECIAL: ${L.specialName}`;
    const box = document.getElementById('boss-bars-container');
    box.innerHTML = '';
    enemies.forEach((en, i) => {
      const div = document.createElement('div');
      div.className = 'single-boss-bar';
      div.innerHTML = `
        <div class="single-boss-label">
          <span id="en-name-${i}">${en.name}</span>
          <span id="en-hp-${i}">${en.hp}/${en.maxHp}</span>
        </div>
        <div class="boss-bar-bg">
          <div class="boss-hp-fill" id="en-fill-${i}"></div>
          <div class="phase-notch"></div>
        </div>`;
      box.appendChild(div);
    });
  }

  function updateHUD() {
    const L = LABORS[currentLaborIdx];
    const hearts = '❤'.repeat(player.lives) + '🖤'.repeat(Math.max(0, player.maxLives - player.lives));
    document.getElementById('hud-lives').textContent = `LIVES: ${hearts} (${player.lives}/${player.maxLives})`;

    const hpPct = Math.max(0, (player.hp / player.maxHp) * 100);
    const hpFill = document.getElementById('hud-hp-fill');
    hpFill.style.width = hpPct + '%';
    hpFill.className = 'hp-fill' + (hpPct <= 30 ? ' low' : hpPct <= 60 ? ' mid' : '');
    document.getElementById('hud-hp-text').textContent = `${Math.ceil(player.hp)} / ${player.maxHp}`;

    document.getElementById('hud-super-fill').style.width = `${Math.min(100, player.superMeter)}%`;
    document.getElementById('hud-super-pct').textContent = `${Math.floor(player.superMeter)}%`;
    document.getElementById('super-label').textContent = player.superMeter >= 100 ? '[E] METEOR READY!' : 'SUPER';
    document.getElementById('super-label').style.color = player.superMeter >= 100 ? '#ffd859' : '#8cd3ff';

    document.getElementById('hud-armor').textContent = `${player.armorPct}% (${player.armorName})`;
    document.getElementById('hud-melee').textContent = `${player.weaponName} (${player.meleeDmg + player.bonusMelee})`;
    document.getElementById('hud-throw').textContent = `${player.throwKind} (${player.throwDmg + player.bonusThrow})`;

    document.getElementById('hud-labor-num').textContent = `LABOR ${L.num} OF 12`;
    document.getElementById('hud-labor-title').textContent = L.title.toUpperCase();
    document.getElementById('hud-coins').textContent = player.coins;

    enemies.forEach((en, i) => {
      const fill = document.getElementById(`en-fill-${i}`);
      const lbl = document.getElementById(`en-hp-${i}`);
      const nm = document.getElementById(`en-name-${i}`);
      if (fill && lbl && nm) {
        fill.style.width = Math.max(0, (en.hp / en.maxHp) * 100) + '%';
        lbl.textContent = en.hp <= 0 ? 'SLAIN' : `${Math.ceil(en.hp)}/${en.maxHp}`;
        nm.textContent = en.name + (en.phase2 && en.hp > 0 ? ' [RAGE]' : '');
      }
    });
  }

  document.getElementById('start-btn').addEventListener('click', startNewGame);
  document.getElementById('play-again-btn').addEventListener('click', startNewGame);
  document.getElementById('restart-all-btn').addEventListener('click', startNewGame);
  document.getElementById('retry-btn').addEventListener('click', () => {
    ensureAudio();
    if (player.lives <= 0) return;
    player.hp = player.maxHp;
    startLabor(currentLaborIdx);
  });
  document.getElementById('next-labor-btn').addEventListener('click', () => {
    ensureAudio();
    currentLaborIdx++;
    startLabor(currentLaborIdx);
  });
  skipCoinsBtn.addEventListener('click', () => startClaimOrForge());

  document.getElementById('buy-heal').addEventListener('click', () => {
    if (player.coins >= 12 && player.hp < player.maxHp) {
      player.coins -= 12; player.hp = Math.min(player.maxHp, player.hp + 60);
      sfx.parry(); refreshForgeUI();
    }
  });
  document.getElementById('buy-maxhp').addEventListener('click', () => {
    if (player.coins >= 35) {
      player.coins -= 35; player.maxHp += 25; player.hp = Math.min(player.maxHp, player.hp + 25);
      sfx.parry(); refreshForgeUI();
    }
  });
  document.getElementById('buy-dmg').addEventListener('click', () => {
    if (player.coins >= 30) {
      player.coins -= 30; player.bonusThrow += 4; player.bonusMelee += 6;
      sfx.coin(); refreshForgeUI();
    }
  });
  document.getElementById('buy-speed').addEventListener('click', () => {
    if (player.coins >= 25) {
      player.coins -= 25; player.speedMult += 0.1; player.dashCooldownMult *= 0.85;
      sfx.coin(); refreshForgeUI();
    }
  });

  // =========================================================
  // COMBAT HELPERS & PARTICLES
  // =========================================================
  function spawnBurst3D(x, y, color, count = 12, speed = 7) {
    const geo = new THREE.BoxGeometry(0.24, 0.24, 0.24);
    const mat = makeMat(color, 0.1, 0.4, color, 0.4);
    for (let i = 0; i < count; i++) {
      const m = new THREE.Mesh(geo, mat);
      m.position.set(x, y, (Math.random() - 0.5) * 0.8);
      dynamicGroup.add(m);
      const ang = Math.random() * Math.PI * 2;
      const spd = (0.3 + Math.random() * 0.7) * speed;
      particles3D.push({
        mesh: m, vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd + 2.5,
        vz: (Math.random() - 0.5) * 4, life: 0.45 + Math.random() * 0.3
      });
    }
  }

  function aabbOverlap(ax, ay, aw, ah, bx, by, bw, bh) {
    return Math.abs(ax - bx) < (aw + bw) * 0.5 && ay < by + bh && ay + ah > by;
  }

  function damagePlayer(rawDmg, dir) {
    if (player.invulnTimer > 0 || player.dashTimer > 0 || gameState !== 'PLAY') return;
    const dmg = Math.max(2, Math.round(rawDmg * (1 - player.armorPct / 100)));
    player.hp = Math.max(0, player.hp - dmg);
    player.invulnTimer = 1.35; // Longer breathing room after getting hit
    player.vx = dir * 6.0;
    player.vy = 6.5;
    shakeTimer = 0.2;
    sfx.hurt();
    spawnBurst3D(player.x, player.y + 1.0, 0xff3b3b, 14, 7);
    updateHUD();

    if (player.hp <= 0) {
      player.lives = Math.max(0, player.lives - 1);
      updateHUD();
      gameState = 'GAMEOVER';
      const retryBtn = document.getElementById('retry-btn');
      if (player.lives > 0) {
        document.getElementById('gameover-title').textContent = 'HERCULES FELL!';
        document.getElementById('gameover-text').textContent =
          `Defeated in Labor ${LABORS[currentLaborIdx].num}: ${LABORS[currentLaborIdx].title}.`;
        document.getElementById('gameover-sub').textContent =
          `Lives Remaining: ${player.lives} / 5 — You keep your Armor, Weapons, and Coins.`;
        retryBtn.classList.remove('hidden');
      } else {
        document.getElementById('gameover-title').textContent = 'ALL 5 LIVES LOST!';
        document.getElementById('gameover-text').textContent =
          `You fell in Labor ${LABORS[currentLaborIdx].num} with 0 lives remaining.`;
        document.getElementById('gameover-sub').textContent =
          `Your odyssey must begin anew from Labor I!`;
        retryBtn.classList.add('hidden');
      }
      document.getElementById('gameover-screen').classList.remove('hidden');
    }
  }

  function spawnCoinsBurst(x, y, totalValue) {
    const numCoins = Math.min(18, Math.max(6, Math.round(totalValue / 3)));
    const val = Math.max(1, Math.round(totalValue / numCoins));
    const cGeo = new THREE.CylinderGeometry(0.32, 0.32, 0.1, 14);
    const cMat = makeMat(0xffd738, 0.85, 0.2, 0xffaa00, 0.35);

    for (let i = 0; i < numCoins; i++) {
      const cm = new THREE.Mesh(cGeo, cMat);
      cm.rotation.x = Math.PI / 2;
      cm.position.set(x, y, 0);
      cm.castShadow = true;
      dynamicGroup.add(cm);
      coins3D.push({
        mesh: cm, x, y,
        vx: (Math.random() - 0.5) * 14,
        vy: 6 + Math.random() * 7,
        value: val
      });
    }
  }

  function damageEnemy(en, dmg, chargeSuper = true) {
    if (!en || en.hp <= 0 || gameState !== 'PLAY') return;
    en.hp = Math.max(0, en.hp - dmg);
    en.hurtFlash = 0.11;
    if (chargeSuper) player.superMeter = Math.min(100, player.superMeter + dmg * 0.85);
    sfx.hitBoss();

    if (!en.phase2 && en.hp <= en.maxHp * 0.5 && en.hp > 0) {
      en.phase2 = true;
      shakeTimer = 0.24;
      spawnBurst3D(en.x, en.y + en.h * 0.5, 0xff3333, 20, 10);
    }

    if (en.hp <= 0) {
      if (en.mesh) { scene.remove(en.mesh); en.mesh = null; }
      spawnBurst3D(en.x, en.y + en.h * 0.5, en.color, 28, 10);
      const L = LABORS[currentLaborIdx];
      spawnCoinsBurst(en.x, en.y + 1.0, Math.round(L.coinDrop / L.enemies.length));
      sfx.knockout();

      if (enemies.every(e => e.hp <= 0)) {
        triggerLaborVictory();
      }
    }
    updateHUD();
  }

  function triggerLaborVictory() {
    gameState = 'KNOCKOUT';
    stateTimer = 3.5;
    shakeTimer = 0.45;

    for (const s of bossAttacks) dynamicGroup.remove(s.mesh);
    bossAttacks = [];
    for (const h of floorHazards) dynamicGroup.remove(h.mesh);
    floorHazards = [];

    showBanner("KNOCKOUT!", "GRAB THE DROPPED COINS!", 2.0);
    skipCoinsBtn.classList.remove('hidden');
  }

  function startClaimOrForge() {
    for (const c of coins3D) {
      player.coins += c.value;
      totalCoins += c.value;
      dynamicGroup.remove(c.mesh);
    }
    coins3D = [];
    skipCoinsBtn.classList.add('hidden');
    centerBanner.classList.add('hidden');

    const L = LABORS[currentLaborIdx];
    if (L.claimTitle && objectivePropGroup) {
      gameState = 'CLAIMING';
      stateTimer = 2.8;
      player.vy = 0;
      player.vx = 0;
      sfx.fanfare();
      showBanner(L.claimTitle, L.claimSub, 2.7);
      spawnBurst3D(0, 2.5, 0xffe459, 32, 10);
    } else {
      openForgeOrVictory();
    }
  }

  function openForgeOrVictory() {
    centerBanner.classList.add('hidden');
    const L = LABORS[currentLaborIdx];
    player.armorTier = currentLaborIdx + 1;
    player.weaponTier = currentLaborIdx + 1;
    player.armorName = L.armor.name;
    player.armorPct = L.armor.pct;
    if (L.armor.speed) player.speedMult += L.armor.speed;
    if (L.armor.maxHp) {
      player.maxHp += L.armor.maxHp;
      player.hp = Math.min(player.maxHp, player.hp + L.armor.maxHp);
    }
    player.weaponName = L.weapon.name;
    player.meleeDmg = L.weapon.melee;
    player.throwDmg = L.weapon.throwDmg;
    player.throwKind = L.weapon.throwKind;
    player.hp = Math.min(player.maxHp, player.hp + 35); // Generous post-fight recovery
    sfx.fanfare();

    if (currentLaborIdx >= LABORS.length - 1) {
      gameState = 'VICTORY';
      hud.classList.add('hidden');
      const secs = Math.round((performance.now() - startTimeMs) / 1000);
      document.getElementById('victory-stats').textContent =
        `Lives Remaining: ${player.lives}/5 | Final HP: ${Math.ceil(player.hp)}/${player.maxHp} | Armor: ${player.armorPct}% | Total Coins: ${totalCoins} | Time: ${Math.floor(secs / 60)}m ${secs % 60}s`;
      document.getElementById('victory-screen').classList.remove('hidden');
      return;
    }

    gameState = 'FORGE';
    document.getElementById('forge-title').textContent = `LABOR ${L.num} CLEARED — HEPHAESTUS'S FORGE`;
    document.getElementById('reward-armor').innerHTML = `<span class="badge">ARMOR</span> <strong>${L.armor.name}</strong><br><small>${L.armor.desc}</small>`;
    document.getElementById('reward-weapon').innerHTML = `<span class="badge">WEAPON</span> <strong>${L.weapon.name}</strong><br><small>${L.weapon.desc}</small>`;
    const next = LABORS[currentLaborIdx + 1];
    document.getElementById('next-labor-preview').innerHTML =
      `<strong>Next Labor (${next.num}/12):</strong> ${next.title} (${next.mode === 'miniboss' ? 'Mini-Boss Objective' : 'Solo Boss'})<br><small>${next.objective} — Special: ${next.specialName}</small>`;

    refreshForgeUI();
    document.getElementById('forge-screen').classList.remove('hidden');
  }

  function refreshForgeUI() {
    document.getElementById('forge-lives').textContent = player.lives;
    document.getElementById('forge-hp').textContent = `${Math.ceil(player.hp)}/${player.maxHp}`;
    document.getElementById('forge-coins').textContent = player.coins;
    document.getElementById('forge-armor').textContent = player.armorPct;
    document.getElementById('forge-dmg').textContent = `${player.meleeDmg + player.bonusMelee} / ${player.throwDmg + player.bonusThrow}`;

    document.getElementById('buy-heal').disabled = player.coins < 12 || player.hp >= player.maxHp;
    document.getElementById('buy-maxhp').disabled = player.coins < 35;
    document.getElementById('buy-dmg').disabled = player.coins < 30;
    document.getElementById('buy-speed').disabled = player.coins < 25;
  }

  // =========================================================
  // UPDATE LOOP
  // =========================================================
  function update(dt) {
    if (shakeTimer > 0) shakeTimer = Math.max(0, shakeTimer - dt);

    for (const w of ambientWeather) {
      w.mesh.position.y += w.vy * dt;
      if (w.mesh.position.y < 0) w.mesh.position.y = w.resetY;
    }

    if (gameState === 'INTRO') {
      stateTimer -= dt;
      if (stateTimer <= 0) gameState = 'PLAY';
      sync3DMeshes(dt);
      clearJustPressed();
      return;
    }

    if (gameState === 'CLAIMING') {
      stateTimer -= dt;
      const progress = Math.min(1, 1 - stateTimer / 2.8);
      const L = LABORS[currentLaborIdx];

      if (Math.abs(player.x) > 0.35) {
        const dir = Math.sign(-player.x);
        player.facing = dir;
        player.x += dir * 12.5 * dt;
        player.y = Math.max(0, player.y - 12 * dt);
        player.animTime += dt * 15;
        playerParts.armPivot.rotation.x = 0;
        playerParts.leftArm.rotation.x = 0;
      } else {
        player.x = 0;
        player.y = 0;
        playerParts.armPivot.rotation.x = -2.85;
        playerParts.leftArm.rotation.x = -2.85;
      }

      if (L.propType === 'hind_shrine' && objectiveParts.cage) {
        objectiveParts.cage.position.y = 1.35 + progress * 5.0;
        objectiveParts.hind.position.z = progress * 2.5;
        objectiveParts.hind.position.y = 0.8 + Math.abs(Math.sin(progress * Math.PI * 3)) * 1.1;
      } else if (L.propType === 'floodgates' && objectiveParts.gateL) {
        objectiveParts.gateL.rotation.y = -progress * 1.3;
        objectiveParts.gateR.rotation.y = progress * 1.3;
        objectiveParts.river.scale.z = 1 + progress * 12;
        objectiveParts.river.position.z = -0.5 + progress * 4.0;
      } else if (L.propType === 'krotala' && objectiveParts.krot) {
        objectiveParts.krot.position.y = 2.0 + Math.sin(progress * 10) * 0.5;
        objectiveParts.krot.rotation.y += dt * 12;
        objectiveParts.krot.scale.setScalar(1 + Math.sin(progress * 12) * 0.25);
      } else if (L.propType === 'chariot' && objectiveParts.chariot) {
        objectiveParts.chariot.position.z = -2.6 + progress * 2.4;
      } else if (L.propType === 'belt' && objectiveParts.belt) {
        objectiveParts.belt.position.y = 2.6 - progress * 1.2;
        objectiveParts.belt.position.z = progress * 2.4;
        objectiveParts.belt.rotation.y += dt * 6;
      } else if (L.propType === 'cattle' && objectiveParts.fence) {
        objectiveParts.fence.position.y = -progress * 2.2;
        objectiveParts.cows.forEach((cow, idx) => {
          cow.position.z = progress * 2.5;
          cow.position.y = 0.65 + Math.abs(Math.sin(progress * 12 + idx)) * 0.25;
        });
      } else if (L.propType === 'apple_tree' && objectiveParts.apples) {
        objectiveParts.apples.forEach((ap, idx) => {
          ap.position.y = (5.2 + (idx % 2)) * (1 - progress) + 2.2 * progress;
          ap.position.x = ((idx - 2) * 0.9) * (1 - progress);
          ap.position.z = 1.5 + progress * 1.1;
        });
      }

      if (stateTimer <= 0) openForgeOrVictory();
      sync3DMeshes(dt);
      clearJustPressed();
      return;
    }

    if (gameState !== 'PLAY' && gameState !== 'KNOCKOUT') {
      clearJustPressed();
      return;
    }

    if (player.invulnTimer > 0) player.invulnTimer = Math.max(0, player.invulnTimer - dt);
    if (player.dashTimer > 0) player.dashTimer = Math.max(0, player.dashTimer - dt);
    if (player.dashCooldown > 0) player.dashCooldown = Math.max(0, player.dashCooldown - dt);
    if (player.throwCooldown > 0) player.throwCooldown = Math.max(0, player.throwCooldown - dt);
    if (player.meleeTimer > 0) player.meleeTimer = Math.max(0, player.meleeTimer - dt);
    if (player.meleeCooldown > 0) player.meleeCooldown = Math.max(0, player.meleeCooldown - dt);
    if (player.dropThroughTimer > 0) player.dropThroughTimer = Math.max(0, player.dropThroughTimer - dt);
    if (player.parryBuffer > 0) player.parryBuffer = Math.max(0, player.parryBuffer - dt);

    let dir = 0;
    if (keys['ArrowLeft'] || keys['KeyA']) dir -= 1;
    if (keys['ArrowRight'] || keys['KeyD']) dir += 1;
    const aimUp = keys['ArrowUp'] || keys['KeyW'];
    const crouch = keys['ArrowDown'] || keys['KeyS'];

    if (dir !== 0 && player.dashTimer <= 0) {
      player.facing = dir;
      player.vx = dir * 9.5 * player.speedMult;
      player.animTime += dt * 14;
    } else if (player.dashTimer <= 0) {
      player.vx *= Math.pow(0.001, dt);
      if (Math.abs(player.vx) < 0.2) player.vx = 0;
    }

    if ((justPressed['ShiftLeft'] || justPressed['ShiftRight'] || justPressed['KeyC'] || justPressed['KeyL']) && player.dashCooldown <= 0) {
      player.dashTimer = 0.22;
      player.dashCooldown = 0.45 * player.dashCooldownMult;
      player.vx = player.facing * 22.0;
      player.vy = 0;
      sfx.dash();
      spawnBurst3D(player.x, player.y + 1.0, 0x70e5ff, 8, 5);
    }

    if (justPressed['Space']) {
      if (crouch && player.onGround && player.y > 0.2) {
        player.dropThroughTimer = 0.22;
        player.onGround = false;
      } else if (player.onGround) {
        player.vy = 15.6;
        player.onGround = false;
        sfx.jump();
      } else {
        player.parryBuffer = 0.24; // Forgiving mid-air parry window
      }
    }

    // HEAVY OBJECT THROW (X / K)
    if ((keys['KeyX'] || keys['KeyK']) && player.throwCooldown <= 0 && gameState === 'PLAY') {
      player.throwCooldown = 0.31;
      player.meleeTimer = 0.15;
      sfx.throwHeavy();

      const tm = createHeavyThrownMesh(player.weaponTier);
      tm.position.set(player.x + player.facing * 0.65, player.y + 1.55, 0);
      tm.castShadow = true;
      dynamicGroup.add(tm);

      const svx = aimUp ? player.facing * 14.0 : player.facing * 18.0;
      const svy = aimUp ? 12.4 : 4.6;

      playerThrows.push({
        mesh: tm, x: tm.position.x, y: tm.position.y,
        vx: svx, vy: svy, grav: -17.5,
        dmg: player.throwDmg + player.bonusThrow,
        life: 2.6
      });
    }

    // HEAVY MELEE CLEAVE (Z / J)
    if ((justPressed['KeyZ'] || justPressed['KeyJ']) && player.meleeCooldown <= 0 && gameState === 'PLAY') {
      player.meleeTimer = 0.18;
      player.meleeCooldown = 0.28;
      sfx.melee();
      const hitX = player.x + player.facing * 1.45;
      spawnBurst3D(hitX, player.y + 1.2, 0xffd859, 6, 4);
      for (const en of enemies) {
        if (en.hp > 0 && aabbOverlap(hitX, player.y, 2.7, 2.4, en.x, en.y, en.w, en.h)) {
          damageEnemy(en, player.meleeDmg + player.bonusMelee, true);
        }
      }
    }

    // OLYMPIAN METEOR SUPER (E / Q at 100%)
    if ((justPressed['KeyE'] || justPressed['KeyQ']) && player.superMeter >= 100 && gameState === 'PLAY') {
      player.superMeter = 0;
      player.invulnTimer = 0.7;
      shakeTimer = 0.4;
      sfx.super();
      const meteor = new THREE.Mesh(
        new THREE.DodecahedronGeometry(1.15, 0),
        makeMat(0xffe647, 0.6, 0.2, 0xff9900, 1.2)
      );
      meteor.position.set(player.x + player.facing * 1.2, player.y + 1.6, 0);
      dynamicGroup.add(meteor);
      playerThrows.push({
        mesh: meteor, x: meteor.position.x, y: meteor.position.y,
        vx: player.facing * 20, vy: 2, grav: -3.5,
        dmg: (player.throwDmg + player.bonusThrow) * 4.5,
        pierce: true, isSuper: true,
        life: 2.2
      });
      updateHUD();
    }

    const prevY = player.y;
    if (player.dashTimer <= 0) player.vy -= 34 * dt;
    player.x += player.vx * dt;
    player.y += player.vy * dt;
    player.x = Math.max(-ARENA_HALF_W, Math.min(ARENA_HALF_W, player.x));

    player.onGround = false;
    if (player.y <= 0) {
      player.y = 0; player.vy = 0; player.onGround = true;
    } else if (player.vy <= 0 && player.dropThroughTimer <= 0) {
      for (const p of currentPlatforms) {
        if (Math.abs(player.x - p.x) <= p.w * 0.5 + 0.3 && prevY >= p.y - 0.15 && player.y <= p.y) {
          player.y = p.y; player.vy = 0; player.onGround = true;
          break;
        }
      }
    }

    for (let i = playerThrows.length - 1; i >= 0; i--) {
      const th = playerThrows[i];
      th.vy += th.grav * dt;
      th.x += th.vx * dt;
      th.y += th.vy * dt;
      th.life -= dt;
      th.mesh.position.set(th.x, th.y, 0);
      th.mesh.rotation.z -= (th.vx >= 0 ? 1 : -1) * dt * 11;
      th.mesh.rotation.x += dt * 4;

      let rem = th.life <= 0 || Math.abs(th.x) > ARENA_HALF_W + 3 || th.y < 0.15;
      if (th.y < 0.25 && !th.isSuper) spawnBurst3D(th.x, 0.35, 0xb5a78f, 6, 4);

      for (const en of enemies) {
        if (en.hp > 0 && aabbOverlap(th.x, th.y - 0.35, th.isSuper ? 2.1 : 1.0, 1.0, en.x, en.y, en.w, en.h)) {
          damageEnemy(en, th.dmg, !th.isSuper);
          shakeTimer = Math.max(shakeTimer, th.isSuper ? 0.35 : 0.08);
          spawnBurst3D(th.x, th.y, th.isSuper ? 0xffe047 : 0xd4c3a1, th.isSuper ? 22 : 9, 6);
          if (!th.pierce) { rem = true; break; }
          else th.dmg = Math.round(th.dmg * 0.55);
        }
      }

      if (rem) {
        dynamicGroup.remove(th.mesh);
        playerThrows.splice(i, 1);
      }
    }

    if (gameState === 'PLAY') {
      for (const en of enemies) {
        if (en.hp > 0) updateEnemyAI(en, dt);
      }
    }

    for (let i = bossAttacks.length - 1; i >= 0; i--) {
      const ba = bossAttacks[i];
      if (ba.boomerang) {
        const ref = enemies.find(e => e.hp > 0);
        ba.vx += (ref ? Math.sign(ref.x - ba.x) : -Math.sign(ba.vx)) * 20 * dt;
      }
      ba.x += ba.vx * dt;
      ba.vy += (ba.grav || 0) * dt;
      ba.y += ba.vy * dt;
      ba.life -= dt;
      ba.mesh.position.set(ba.x, ba.y, 0);
      ba.mesh.rotation.z += dt * (ba.spin || 6);

      if (ba.bounce && ba.y <= 0.35) {
        ba.y = 0.35; ba.vy = Math.abs(ba.vy) * 0.82;
      }
      if (ba.spawnPoolOnGround && ba.y <= 0.25) {
        spawnFloorHazard(ba.x, 'pool', 0x7be62e, 2.2, Math.round(ba.dmg * 0.65), 0);
        dynamicGroup.remove(ba.mesh);
        bossAttacks.splice(i, 1);
        continue;
      }

      if (ba.pink && !player.onGround && player.parryBuffer > 0 &&
          aabbOverlap(player.x, player.y, player.w + 1.2, player.h + 1.0, ba.x, ba.y - 0.4, 1.1, 1.1)) {
        player.vy = 14.5;
        player.parryBuffer = 0;
        player.invulnTimer = 0.45;
        player.superMeter = Math.min(100, player.superMeter + 40);
        sfx.parry();
        spawnBurst3D(ba.x, ba.y, 0xff4fd8, 16, 8);
        updateHUD();
        dynamicGroup.remove(ba.mesh);
        bossAttacks.splice(i, 1);
        continue;
      }

      if (aabbOverlap(player.x, player.y, player.w * 0.8, player.h * 0.86, ba.x, ba.y - (ba.h || 0.6) * 0.5, ba.w || 0.62, ba.h || 0.62)) {
        damagePlayer(ba.dmg, ba.vx >= 0 ? 1 : -1);
        dynamicGroup.remove(ba.mesh);
        bossAttacks.splice(i, 1);
        continue;
      }

      if (ba.life <= 0 || Math.abs(ba.x) > ARENA_HALF_W + 4 || ba.y < -1.5) {
        dynamicGroup.remove(ba.mesh);
        bossAttacks.splice(i, 1);
      }
    }

    for (let i = floorHazards.length - 1; i >= 0; i--) {
      const fh = floorHazards[i];
      fh.timer -= dt;
      if (fh.kind === 'geyser') {
        if (fh.warn > 0) {
          fh.warn -= dt;
          fh.mesh.scale.set(1, 0.15 + Math.sin(performance.now() * 0.025) * 0.08, 1);
          if (fh.warn <= 0) {
            fh.mesh.scale.set(1, 4.8, 1);
            fh.mesh.position.y = 2.4;
            spawnBurst3D(fh.x, 0.5, fh.color, 10, 6);
          }
        } else if (aabbOverlap(player.x, player.y, player.w * 0.8, player.h * 0.8, fh.x, 0, 1.15, 4.5)) {
          damagePlayer(fh.dmg, player.x < fh.x ? -1 : 1);
        }
      } else if (fh.kind === 'pool') {
        if (aabbOverlap(player.x, player.y, player.w * 0.8, player.h * 0.8, fh.x, 0, 1.5, 0.45)) {
          damagePlayer(fh.dmg, player.x < fh.x ? -1 : 1);
        }
      }
      if (fh.timer <= 0) {
        dynamicGroup.remove(fh.mesh);
        floorHazards.splice(i, 1);
      }
    }

    for (let i = coins3D.length - 1; i >= 0; i--) {
      const c = coins3D[i];
      c.vy -= 26 * dt;
      c.x += c.vx * dt;
      c.y += c.vy * dt;
      if (c.x < -ARENA_HALF_W + 0.5) { c.x = -ARENA_HALF_W + 0.5; c.vx = Math.abs(c.vx); }
      if (c.x > ARENA_HALF_W - 0.5) { c.x = ARENA_HALF_W - 0.5; c.vx = -Math.abs(c.vx); }
      if (c.y <= 0.35) {
        c.y = 0.35;
        c.vy = Math.abs(c.vy) > 2 ? Math.abs(c.vy) * 0.45 : 0;
        c.vx *= 0.88;
      }
      c.mesh.position.set(c.x, c.y, 0);
      c.mesh.rotation.z += dt * 5;

      if (aabbOverlap(player.x, player.y, player.w + 0.6, player.h + 0.4, c.x, c.y - 0.3, 0.8, 0.8)) {
        player.coins += c.value;
        totalCoins += c.value;
        sfx.coin();
        updateHUD();
        dynamicGroup.remove(c.mesh);
        coins3D.splice(i, 1);
      }
    }

    for (let i = particles3D.length - 1; i >= 0; i--) {
      const pt = particles3D[i];
      pt.vy -= 18 * dt;
      pt.mesh.position.x += pt.vx * dt;
      pt.mesh.position.y += pt.vy * dt;
      pt.mesh.position.z += pt.vz * dt;
      pt.life -= dt;
      const sc = Math.max(0.01, pt.life * 1.8);
      pt.mesh.scale.set(sc, sc, sc);
      if (pt.life <= 0) {
        dynamicGroup.remove(pt.mesh);
        particles3D.splice(i, 1);
      }
    }

    if (gameState === 'KNOCKOUT') {
      stateTimer -= dt;
      if (stateTimer <= 0 || coins3D.length === 0) startClaimOrForge();
    }

    sync3DMeshes(dt);
    clearJustPressed();
  }

  // =========================================================
  // BOSS & MINI-BOSS AI
  // =========================================================
  function updateEnemyAI(en, dt) {
    const rage = en.phase2 ? 1.25 : 1.0;
    const dx = player.x - en.x;
    en.facing = dx >= 0 ? 1 : -1;
    if (en.hurtFlash > 0) en.hurtFlash -= dt;
    en.timer -= dt * rage;

    const isFlyer = en.ai === 'bird' || en.ai === 'dragon';

    if (isFlyer) {
      const targetY = en.state === 'swoop' ? 0.6 : 4.5 + Math.sin(performance.now() * 0.004 + en.x) * 1.1;
      en.y += (targetY - en.y) * Math.min(1, dt * 4.5);

      if (en.state === 'idle') {
        en.vx = en.facing * en.speed * 0.72 * rage;
        if (en.timer <= 0) {
          if (Math.random() < 0.62) {
            en.state = 'special'; en.timer = 0.6;
            triggerEnemySpecial(en);
          } else {
            en.state = 'swoop'; en.vx = en.facing * en.speed * 1.3 * rage; en.timer = 1.0;
          }
        }
      } else {
        if (en.state === 'special') en.vx *= 0.92;
        if (en.timer <= 0) { en.state = 'idle'; en.timer = en.cooldown; }
      }
      en.x += en.vx * dt;
    } else {
      en.vy -= 30 * dt;
      if (en.state === 'idle') {
        const chaseMult = Math.abs(dx) > 10 ? 0.85 : 0.52;
        en.vx = en.facing * en.speed * chaseMult * rage;
        if (en.timer <= 0) {
          const r = Math.random();
          if (r < 0.42) {
            en.state = 'windup'; en.timer = 0.55; en.vx = 0;
          } else if (r < 0.8) {
            en.state = 'special'; en.timer = 0.65; en.vx = 0;
            triggerEnemySpecial(en);
          } else {
            en.state = 'leap';
            en.vy = en.ai === 'hind' || en.ai === 'hippolyta' ? 14.0 : 11.0;
            en.vx = en.facing * en.speed * 1.2 * rage;
            en.timer = 0.85;
          }
        }
      } else if (en.state === 'windup') {
        en.vx = 0;
        if (en.timer <= 0) {
          if (en.ai === 'hind') {
            triggerEnemySpecial(en);
            en.state = 'idle'; en.timer = en.cooldown;
          } else {
            en.state = 'charge';
            en.vx = en.facing * en.speed * 1.85 * rage;
            en.timer = 0.7;
            if (en.ai === 'boar' || en.phase2) triggerEnemySpecial(en);
          }
        }
      } else if (en.state === 'charge') {
        if (en.timer <= 0) { en.state = 'idle'; en.timer = en.cooldown; }
      } else if (en.state === 'leap' || en.state === 'special') {
        if (en.timer <= 0 && en.onGround) { en.state = 'idle'; en.timer = en.cooldown; }
      }
      en.x += en.vx * dt;
      en.y += en.vy * dt;
      en.onGround = false;
      if (en.y <= 0) { en.y = 0; en.vy = 0; en.onGround = true; }
    }

    const limit = ARENA_HALF_W - en.w * 0.45;
    if (en.x < -limit) { en.x = -limit; en.vx = Math.abs(en.vx); }
    if (en.x > limit) { en.x = limit; en.vx = -Math.abs(en.vx); }

    if (aabbOverlap(player.x, player.y, player.w * 0.82, player.h * 0.85, en.x, en.y, en.w * 0.82, en.h * 0.88)) {
      damagePlayer(en.dmg, player.x < en.x ? -1 : 1);
    }
  }

  function spawnBossProjectile(x, y, vx, vy, color, dmg, opts = {}) {
    const isPink = !!opts.pink;
    const col = isPink ? 0xff4fd8 : color;
    const geo = opts.geo || (isPink ? new THREE.OctahedronGeometry(0.42, 0) : new THREE.SphereGeometry(0.34, 8, 8));
    const sm = new THREE.Mesh(geo, makeMat(col, 0.25, 0.25, col, isPink ? 1.1 : 0.6));
    sm.position.set(x, y, 0);
    dynamicGroup.add(sm);
    bossAttacks.push({
      mesh: sm, x, y, vx, vy,
      grav: opts.grav || 0, bounce: !!opts.bounce,
      boomerang: !!opts.boomerang, spawnPoolOnGround: !!opts.pool,
      pink: isPink, w: opts.w || 0.65, h: opts.h || 0.65,
      spin: opts.spin || 6, dmg, life: opts.life || 4.2
    });
  }

  function spawnFloorHazard(x, kind, color, dur, dmg, warnDur = 0.72) {
    const geo = kind === 'geyser' ? new THREE.CylinderGeometry(0.6, 0.75, 1.0, 10) : new THREE.CylinderGeometry(0.9, 1.0, 0.2, 12);
    const mesh = new THREE.Mesh(geo, makeMat(color, 0.1, 0.3, color, 0.8));
    mesh.position.set(x, 0.1, 0);
    if (kind === 'geyser') mesh.scale.set(1, 0.15, 1);
    dynamicGroup.add(mesh);
    floorHazards.push({ mesh, x, kind, color, timer: dur + warnDur, warn: warnDur, dmg });
  }

  function triggerEnemySpecial(en) {
    sfx.special();
    const bx = en.x;
    const by = en.y + en.h * 0.55;
    const countBoost = en.phase2 ? 1 : 0;

    switch (en.ai) {
      case 'lion':
        spawnBossProjectile(bx, 0.85, en.facing * 7.2, 0, 0xffd040, en.dmg, { geo: new THREE.TorusGeometry(0.48, 0.13, 6, 12), w: 0.9, h: 0.9 });
        spawnBossProjectile(bx, 2.7, en.facing * 6.2, 0.7, 0xff4fd8, en.dmg, { pink: true });
        break;
      case 'hydra':
        for (let i = 0; i < 2 + countBoost; i++) {
          spawnBossProjectile(bx, by, en.facing * (4.8 + i * 2.2), 6.4 + i * 1.1, en.accent, en.dmg, { grav: -13, pool: i === 0, pink: i === 1 + countBoost });
        }
        break;
      case 'hind':
        spawnBurst3D(bx, by, 0xfff5ad, 12, 6);
        en.x = player.x > 0 ? Math.max(-20, player.x - 13) : Math.min(20, player.x + 13);
        en.facing = player.x > en.x ? 1 : -1;
        spawnBurst3D(en.x, by, 0xfff5ad, 12, 6);
        for (let i = 0; i < 3 + countBoost; i++) {
          const ang = (i / (3 + countBoost)) * Math.PI * 2;
          spawnBossProjectile(en.x, 2.2, Math.cos(ang) * 5.6, Math.sin(ang) * 4.5, en.accent, en.dmg, { pink: i === 0, life: 3.0 });
        }
        break;
      case 'boar':
        for (let i = 0; i < 3 + countBoost; i++) {
          const rx = player.x + (i - 1) * 4.5;
          spawnBossProjectile(rx, 11.0 + i * 1.2, 0, -4.8, 0xdbeeff, en.dmg, { grav: -8.5, geo: new THREE.DodecahedronGeometry(0.46, 0), w: 0.85, h: 0.85, pink: i === 1 });
        }
        break;
      case 'sludge':
        spawnFloorHazard(player.x, 'geyser', 0xa8bd35, 0.7, en.dmg, 0.78);
        spawnBossProjectile(bx, by, en.facing * 6.5, 4.5, 0xff4fd8, en.dmg, { grav: -11, pink: true });
        break;
      case 'bird':
        for (let i = 0; i < 2 + countBoost; i++) {
          const fx = player.x + (i - 0.5) * 3.8;
          spawnBossProjectile(fx, 10.2, 0, -7.6, 0xdbe6f5, en.dmg, { geo: new THREE.ConeGeometry(0.24, 0.95, 5), pink: i === 1, life: 3.0 });
        }
        break;
      case 'bull':
        for (let i = 0; i < 3 + countBoost; i++) {
          spawnBossProjectile(bx, by, en.facing * (6.5 + i * 1.9), 3.6 + i * 1.3, 0xff6e1a, en.dmg, { grav: -15, bounce: true, pink: i === 2, life: 3.8 });
        }
        break;
      case 'mare': {
        const lanes = en.phase2 ? [1.0, 3.4] : [1.0];
        lanes.forEach((ly, idx) => {
          const fromLeft = (idx % 2 === 0);
          spawnBossProjectile(fromLeft ? -23 : 23, ly, (fromLeft ? 1 : -1) * 10.5, 0, 0xff3b3b, en.dmg, {
            geo: new THREE.BoxGeometry(1.5, 0.85, 0.75), w: 1.4, h: 0.8, spin: 0, pink: idx === 1
          });
        });
        break;
      }
      case 'hippolyta':
        for (let i = 0; i < 1 + (en.phase2 ? 1 : 0); i++) {
          spawnBossProjectile(bx, 1.4 + i * 2.1, en.facing * 13.5, 0, 0xffd35c, en.dmg, {
            geo: new THREE.TorusGeometry(0.48, 0.13, 6, 12), boomerang: true, spin: 14, w: 0.85, h: 0.85, life: 3.8
          });
        }
        spawnBossProjectile(bx, 3.2, en.facing * 7.2, 1.8, 0xff4fd8, en.dmg, { pink: true });
        break;
      case 'geryon':
        [1.0, 2.9, 4.9].forEach((py, idx) => spawnBossProjectile(bx, py, en.facing * 9.8, 0, 0xffb340, en.dmg, { pink: idx === 1 }));
        [-1, 1].forEach(d => spawnBossProjectile(bx, 0.5, d * 10.5, 0, 0xff592b, en.dmg, { geo: new THREE.ConeGeometry(0.46, 0.92, 6), spin: 0 }));
        break;
      case 'dragon':
        for (let i = 0; i < 4 + countBoost; i++) {
          spawnBossProjectile(bx, by, (i - 1.5) * 4.0 + en.facing * 2.5, -6.5, 0xffe066, en.dmg, { grav: -4, pink: i === 1, life: 3.3 });
        }
        break;
      case 'cerberus':
        spawnFloorHazard(player.x, 'geyser', 0xff2b1a, 0.85, en.dmg, 0.7);
        if (en.phase2) spawnFloorHazard(player.x + (player.x > 0 ? -4.2 : 4.2), 'geyser', 0xff2b1a, 0.85, en.dmg, 0.7);
        for (let i = -1; i <= 1; i++) {
          spawnBossProjectile(bx, by, en.facing * 10.2, i * 2.4, 0xff3b3b, en.dmg, { pink: i === 0, life: 3.6 });
        }
        break;
    }
  }

  function sync3DMeshes(dt) {
    if (playerMesh) {
      playerMesh.position.set(player.x, player.y, 0);
      playerMesh.rotation.y = gameState === 'CLAIMING' && Math.abs(player.x) < 0.4 ? 0 : (player.facing > 0 ? Math.PI / 2 : -Math.PI / 2);
      playerMesh.visible = !(player.invulnTimer > 0 && Math.floor(performance.now() / 60) % 2 === 0);

      const swing = (player.onGround || gameState === 'CLAIMING') && (Math.abs(player.vx) > 0.5 || (gameState === 'CLAIMING' && Math.abs(player.x) > 0.35)) ? Math.sin(player.animTime) * 0.65 : 0;
      playerParts.leftLeg.rotation.x = swing;
      playerParts.rightLeg.rotation.x = -swing;
      if (gameState !== 'CLAIMING') {
        playerParts.armPivot.rotation.x = player.meleeTimer > 0 ? -1.8 : 0;
        playerParts.leftArm.rotation.x = 0;
      }
      if (playerParts.capeMesh) {
        playerParts.capeMesh.rotation.x = 0.2 + Math.min(0.45, Math.abs(player.vx) * 0.03) + Math.sin(performance.now() * 0.01) * 0.06;
      }
    }

    const t = performance.now() * 0.008;
    for (const en of enemies) {
      if (en.hp > 0 && en.mesh) {
        en.mesh.position.set(en.x, en.y, 0);
        en.mesh.rotation.y = en.facing > 0 ? Math.PI / 2 : -Math.PI / 2;
        const scalePulse = en.hurtFlash > 0 ? 1.07 : en.state === 'windup' ? 1.12 : 1.0;
        en.mesh.scale.set(scalePulse, scalePulse, scalePulse);

        en.subParts.forEach((p, idx) => {
          if (en.ai === 'bird' || en.ai === 'dragon') {
            p.rotation.z = (idx === 0 ? 1 : -1) * Math.sin(t * 1.4) * 0.48;
          } else {
            p.rotation.x = Math.sin(t + idx) * 0.22;
          }
        });
        if (en.legParts) {
          const stride = Math.abs(en.vx) > 0.5 ? Math.sin(t * 1.8) * 0.55 : 0;
          en.legParts.forEach((lp, idx) => { lp.rotation.x = (idx % 2 === 0 ? 1 : -1) * stride; });
        }
      }
    }

    let targetCamX = Math.max(-13.5, Math.min(13.5, player.x * 0.68));
    let targetCamZ = 22.8;
    let targetCamY = 6.8;
    if (gameState === 'CLAIMING') {
      targetCamX = 0;
      targetCamZ = 15.5;
      targetCamY = 4.6;
    }

    camera.position.x += (targetCamX - camera.position.x) * Math.min(1, dt * 5);
    camera.position.z += (targetCamZ - camera.position.z) * Math.min(1, dt * 4);
    const sx = shakeTimer > 0 ? (Math.random() - 0.5) * 0.45 : 0;
    const sy = shakeTimer > 0 ? (Math.random() - 0.5) * 0.45 : 0;
    camera.position.y += (targetCamY - camera.position.y) * Math.min(1, dt * 4);
    camera.position.y += sy;
    camera.position.x += sx;
    camera.lookAt(camera.position.x, gameState === 'CLAIMING' ? 2.4 : 3.8, 0);
  }

  function clearJustPressed() {
    for (const k in justPressed) delete justPressed[k];
  }

  let lastTime = performance.now();
  function animate(now) {
    const dt = Math.min(0.04, (now - lastTime) / 1000);
    lastTime = now;

    update(dt);
    renderer.render(scene, camera);
    requestAnimationFrame(animate);
  }

  buildArena3D(LABORS[0]);
  requestAnimationFrame(animate);
})();
</script>
</body>
</html>
```
