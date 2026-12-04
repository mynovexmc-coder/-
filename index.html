# リアルな3D焚き火シミュレーター

<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Real 3D Bonfire - リアルな焚き火</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      min-height: 100vh;
      background: #030202;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif;
      color: #f8fafc;
      overflow: hidden;
    }

    /* 3D焚き火キャンバス */
    #bonfireCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      display: block;
      z-index: 0;
      cursor: grab;
    }

    #bonfireCanvas:active {
      cursor: grabbing;
    }

    /* 上部タイトル＆ヒント */
    .header-overlay {
      position: fixed;
      top: 28px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 2;
      text-align: center;
      pointer-events: none;
      transition: opacity 0.6s ease;
    }

    .header-title {
      font-size: 1.35rem;
      font-weight: 700;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: rgba(254, 215, 170, 0.88);
      text-shadow: 0 4px 20px rgba(0, 0, 0, 0.95);
      margin-bottom: 4px;
    }

    .header-sub {
      font-size: 0.72rem;
      letter-spacing: 0.1em;
      color: rgba(168, 162, 158, 0.75);
      text-shadow: 0 2px 8px rgba(0, 0, 0, 0.9);
    }

    /* 下部コントロールバー（ガラス質感） */
    .dock-wrapper {
      position: fixed;
      bottom: 28px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 2;
      width: calc(100% - 32px);
      max-width: 520px;
      transition: opacity 0.5s ease, transform 0.5s ease;
    }

    .dock-wrapper.ui-hidden {
      opacity: 0;
      pointer-events: none;
      transform: translateX(-50%) translateY(20px);
    }

    .control-dock {
      background: rgba(16, 9, 6, 0.62);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(251, 146, 60, 0.22);
      border-radius: 28px;
      padding: 16px 22px;
      box-shadow:
        0 25px 50px -12px rgba(0, 0, 0, 0.92),
        inset 0 1px 1px rgba(255, 220, 180, 0.15);
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .action-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }

    .btn-action {
      flex: 1;
      height: 46px;
      border-radius: 16px;
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.1);
      color: #e7e5e4;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.04em;
      cursor: pointer;
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 7px;
      transition: all 0.2s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .btn-action:hover {
      background: rgba(251, 146, 60, 0.18);
      border-color: rgba(251, 146, 60, 0.45);
      color: #ffffff;
      transform: translateY(-2px);
    }

    .btn-action:active {
      transform: scale(0.95);
    }

    .btn-action.primary {
      background: linear-gradient(135deg, #ea580c, #dc2626);
      border: none;
      color: #ffffff;
      box-shadow: 0 8px 20px rgba(234, 88, 12, 0.4);
    }

    .btn-action.primary:hover {
      box-shadow: 0 10px 26px rgba(234, 88, 12, 0.6);
    }

    .btn-action.active {
      background: rgba(251, 146, 60, 0.22);
      border-color: rgba(251, 146, 60, 0.55);
      color: #fed7aa;
    }

    /* スライダー行（火力＆環境音） */
    .sliders-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 16px;
      padding-top: 2px;
    }

    .slider-box {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .slider-header {
      display: flex;
      justify-content: space-between;
      font-size: 0.72rem;
      color: #a8a29e;
      letter-spacing: 0.04em;
    }

    input[type="range"] {
      -webkit-appearance: none;
      width: 100%;
      height: 5px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      outline: none;
      cursor: pointer;
    }

    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 14px;
      height: 14px;
      border-radius: 50%;
      background: #fed7aa;
      box-shadow: 0 0 10px rgba(249, 115, 22, 0.9);
      cursor: pointer;
      transition: transform 0.15s ease;
    }

    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.25);
    }

    /* UI表示切り替え用の小さなボタン（右上に常駐） */
    .btn-eye {
      position: fixed;
      top: 24px;
      right: 24px;
      z-index: 3;
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background: rgba(18, 10, 8, 0.5);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      color: #d6d3d1;
      cursor: pointer;
      display: flex;
      justify-content: center;
      align-items: center;
      transition: all 0.2s ease;
    }

    .btn-eye:hover {
      background: rgba(251, 146, 60, 0.2);
      color: #ffffff;
    }

    @media (max-width: 480px) {
      .sliders-row {
        grid-template-columns: 1fr;
        gap: 10px;
      }
      .btn-action {
        font-size: 0.76rem;
        padding: 0 8px;
      }
    }
  </style>
</head>
<body>

  <canvas id="bonfireCanvas"></canvas>

  <div class="header-overlay" id="headerOverlay">
    <div class="header-title">Bonfire</div>
    <div class="header-sub">ドラッグで視点回転 ・ クリックで薪をくべる</div>
  </div>

  <!-- 画面をスッキリさせるUI非表示トグル -->
  <button class="btn-eye" id="toggleUiBtn" title="UIの表示/非表示">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 4.5C7 4.5 2.73 7.61 1 12c1.73 4.39 6 7.5 11 7.5s9.27-3.11 11-7.5c-1.73-4.39-6-7.5-11-7.5zM12 17c-2.76 0-5-2.24-5-5s2.24-5 5-5 5 2.24 5 5-2.24 5-5 5zm0-8c-1.66 0-3 1.34-3 3s1.34 3 3 3 3-1.34 3-3-1.34-3-3-3z"/>
    </svg>
  </button>

  <div class="dock-wrapper" id="dockWrapper">
    <div class="control-dock">
      <div class="action-row">
        <button class="btn-action primary" id="addLogBtn">
          <span>🪵</span> 薪をくべる
        </button>
        <button class="btn-action" id="soundBtn">
          <span id="soundIcon">🔇</span> <span id="soundText">焚き火音 ON</span>
        </button>
        <button class="btn-action" id="pokeFireBtn">
          <span>🥢</span> 火をいじる
        </button>
      </div>

      <div class="sliders-row">
        <div class="slider-box">
          <div class="slider-header">
            <span>🔥 火力</span>
            <span id="fireLevelLabel">65%</span>
          </div>
          <input type="range" id="fireSlider" min="0.2" max="1.5" step="0.01" value="0.65">
        </div>

        <div class="slider-box">
          <div class="slider-header">
            <span>🔊 パチパチ音量</span>
            <span id="volLabel">40%</span>
          </div>
          <input type="range" id="volSlider" min="0" max="1" step="0.01" value="0.40">
        </div>
      </div>
    </div>
  </div>

  <script>
    // ==========================================
    // 1. Web Audio API によるリアル焚き火環境音合成
    // ==========================================
    let audioCtx = null;
    let masterGain = null;
    let isSoundOn = false;
    let crackleTimer = null;

    function initBonfireAudio() {
      if (audioCtx) return;
      const AudioContext = window.AudioContext || window.webkitAudioContext;
      audioCtx = new AudioContext();

      masterGain = audioCtx.createGain();
      masterGain.gain.value = parseFloat(document.getElementById('volSlider').value);
      masterGain.connect(audioCtx.destination);

      // 1) 炎の低い「ゴーッ」という燃焼音（ブラウンノイズ＋ローパスフィルタ）
      const bufferSize = audioCtx.sampleRate * 3;
      const noiseBuffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
      const output = noiseBuffer.getChannelData(0);
      let lastOut = 0.0;
      for (let i = 0; i < bufferSize; i++) {
        const white = Math.random() * 2 - 1;
        output[i] = (lastOut + (0.02 * white)) / 1.02;
        lastOut = output[i];
        output[i] *= 3.5;
      }

      const roarSource = audioCtx.createBufferSource();
      roarSource.buffer = noiseBuffer;
      roarSource.loop = true;

      const roarFilter = audioCtx.createBiquadFilter();
      roarFilter.type = 'lowpass';
      roarFilter.frequency.value = 165;

      const roarGain = audioCtx.createGain();
      roarGain.gain.value = 0.42;

      roarSource.connect(roarFilter);
      roarFilter.connect(roarGain);
      roarGain.connect(masterGain);
      roarSource.start();

      // 2) 木の繊維が爆ぜる「パチッ・バチバチ」音
      function scheduleCrackle() {
        if (!isSoundOn) return;
        const firePower = parseFloat(document.getElementById('fireSlider').value);
        const nextDelay = (80 + Math.random() * 520) / Math.max(0.4, firePower);

        crackleTimer = setTimeout(() => {
          if (isSoundOn) {
            triggerPopSound(firePower);
            if (Math.random() < 0.38) {
              setTimeout(() => isSoundOn && triggerPopSound(firePower * 0.85), 40 + Math.random() * 75);
            }
          }
          scheduleCrackle();
        }, nextDelay);
      }
      scheduleCrackle();
    }

    function triggerPopSound(intensity = 1.0) {
      if (!audioCtx || audioCtx.state !== 'running') return;
      const now = audioCtx.currentTime;
      const duration = 0.014 + Math.random() * 0.036;

      const popBuf = audioCtx.createBuffer(1, Math.floor(audioCtx.sampleRate * duration), audioCtx.sampleRate);
      const data = popBuf.getChannelData(0);
      for (let i = 0; i < data.length; i++) {
        const env = Math.pow(1 - i / data.length, 2.6);
        data[i] = (Math.random() * 2 - 1) * env;
      }

      const src = audioCtx.createBufferSource();
      src.buffer = popBuf;

      const filter = audioCtx.createBiquadFilter();
      filter.type = 'bandpass';
      filter.frequency.value = 850 + Math.random() * 2800;
      filter.Q.value = 1.6 + Math.random() * 3.2;

      const gain = audioCtx.createGain();
      gain.gain.setValueAtTime((0.28 + Math.random() * 0.55) * Math.min(1.4, intensity), now);
      gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

      src.connect(filter);
      filter.connect(gain);
      gain.connect(masterGain);
      src.start(now);
    }

    // ==========================================
    // 2. プロシージャル木目・樹皮・炭テクスチャ生成（リアルな木の質感）
    // ==========================================
    let barkTextures, woodEndTextures, groundTextures;

    function createRealisticWoodTextures() {
      // 1. 樹皮の凹凸・亀裂・炭化テクスチャ（512x512）
      const barkCanvas = document.createElement('canvas');
      barkCanvas.width = 512;
      barkCanvas.height = 512;
      const bCtx = barkCanvas.getContext('2d');

      const bumpCanvas = document.createElement('canvas');
      bumpCanvas.width = 512;
      bumpCanvas.height = 512;
      const bmpCtx = bumpCanvas.getContext('2d');

      const emissiveCanvas = document.createElement('canvas');
      emissiveCanvas.width = 512;
      emissiveCanvas.height = 512;
      const emCtx = emissiveCanvas.getContext('2d');

      // ベースの濃い茶褐色樹皮
      bCtx.fillStyle = '#261710';
      bCtx.fillRect(0, 0, 512, 512);
      bmpCtx.fillStyle = '#777777';
      bmpCtx.fillRect(0, 0, 512, 512);
      emCtx.fillStyle = '#000000';
      emCtx.fillRect(0, 0, 512, 512);

      // 縦に走る無数の樹皮の筋と深い割れ目を描画
      for (let i = 0; i < 420; i++) {
        const x = Math.random() * 512;
        const y = Math.random() * 512;
        const w = 1.5 + Math.random() * 5;
        const h = 40 + Math.random() * 180;
        const isDeepCrack = Math.random() > 0.45;

        // カラーマップ（焦げ茶〜黒炭〜灰色の苔/灰）
        if (isDeepCrack) {
          bCtx.fillStyle = `rgba(10, 6, 4, ${0.5 + Math.random() * 0.45})`;
          bmpCtx.fillStyle = `rgba(15, 15, 15, 0.75)`;
        } else {
          const tone = 35 + Math.floor(Math.random() * 35);
          bCtx.fillStyle = `rgba(${tone + 20}, ${tone + 5}, ${tone - 5}, 0.45)`;
          bmpCtx.fillStyle = `rgba(220, 220, 220, 0.5)`;
        }
        bCtx.fillRect(x, y, w, h);
        bmpCtx.fillRect(x, y, w, h);

        // 樹皮の深い割れ目の奥に赤く光る熾火（おきび）の亀裂を仕込む
        if (isDeepCrack && Math.random() > 0.35) {
          const grad = emCtx.createLinearGradient(0, 0, 0, 512);
          grad.addColorStop(0.0, 'rgba(0,0,0,0)');
          grad.addColorStop(0.28, 'rgba(255, 65, 5, 0.85)');
          grad.addColorStop(0.5, 'rgba(255, 130, 15, 1.0)');
          grad.addColorStop(0.72, 'rgba(255, 65, 5, 0.85)');
          grad.addColorStop(1.0, 'rgba(0,0,0,0)');
          emCtx.fillStyle = grad;
          emCtx.fillRect(x + 0.5, y, Math.max(1, w * 0.55), h * 0.8);
        }
      }

      // 木の中央付近に炭化（黒焦げ）グラデーションを追加
      const charGrad = bCtx.createLinearGradient(0, 0, 0, 512);
      charGrad.addColorStop(0.0, 'rgba(55, 36, 24, 0.25)');
      charGrad.addColorStop(0.3, 'rgba(8, 5, 4, 0.82)');
      charGrad.addColorStop(0.5, 'rgba(4, 2, 2, 0.92)');
      charGrad.addColorStop(0.7, 'rgba(8, 5, 4, 0.82)');
      charGrad.addColorStop(1.0, 'rgba(55, 36, 24, 0.25)');
      bCtx.fillStyle = charGrad;
      bCtx.fillRect(0, 0, 512, 512);

      // 2. 切り口・割断面の年輪テクスチャ（256x256）
      const endCanvas = document.createElement('canvas');
      endCanvas.width = 256;
      endCanvas.height = 256;
      const eCtx = endCanvas.getContext('2d');

      eCtx.fillStyle = '#8c5a32';
      eCtx.fillRect(0, 0, 256, 256);

      const cx = 128, cy = 128;
      // 同心円状の年輪と放射状の乾燥ひび割れ
      for (let r = 120; r > 4; r -= 5) {
        eCtx.beginPath();
        for (let a = 0; a <= Math.PI * 2 + 0.1; a += 0.15) {
          const wobble = Math.sin(a * 5 + r * 0.1) * 2.5 + Math.cos(a * 3) * 2.0;
          const px = cx + Math.cos(a) * (r + wobble);
          const py = cy + Math.sin(a) * (r + wobble);
          if (a === 0) eCtx.moveTo(px, py);
          else eCtx.lineTo(px, py);
        }
        eCtx.strokeStyle = (r % 10 === 0) ? 'rgba(48, 26, 12, 0.65)' : 'rgba(168, 114, 68, 0.35)';
        eCtx.lineWidth = 2.2;
        eCtx.stroke();
      }

      // 乾燥による放射状の亀裂
      for (let c = 0; c < 7; c++) {
        const angle = (c / 7) * Math.PI * 2 + 0.3;
        eCtx.beginPath();
        eCtx.moveTo(cx, cy);
        eCtx.lineTo(cx + Math.cos(angle) * 124, cy + Math.sin(angle) * 124);
        eCtx.strokeStyle = 'rgba(20, 10, 5, 0.75)';
        eCtx.lineWidth = 2.5;
        eCtx.stroke();
      }

      // 外周の樹皮の縁取り
      eCtx.beginPath();
      eCtx.arc(cx, cy, 122, 0, Math.PI * 2);
      eCtx.strokeStyle = '#1f120b';
      eCtx.lineWidth = 10;
      eCtx.stroke();

      // 3. 大地の土・落ち葉・灰テクスチャ（512x512）
      const gCanvas = document.createElement('canvas');
      gCanvas.width = 512;
      gCanvas.height = 512;
      const gCtx = gCanvas.getContext('2d');
      gCtx.fillStyle = '#17120e';
      gCtx.fillRect(0, 0, 512, 512);

      for (let i = 0; i < 6000; i++) {
        const gx = Math.random() * 512;
        const gy = Math.random() * 512;
        const size = 1 + Math.random() * 3.5;
        const r = Math.random();
        if (r < 0.5) gCtx.fillStyle = 'rgba(38, 28, 20, 0.5)';
        else if (r < 0.85) gCtx.fillStyle = 'rgba(12, 9, 7, 0.6)';
        else gCtx.fillStyle = 'rgba(72, 65, 60, 0.35)'; // 小石や灰の粒
        gCtx.fillRect(gx, gy, size, size);
      }

      const barkMap = new THREE.CanvasTexture(barkCanvas);
      const bumpMap = new THREE.CanvasTexture(bumpCanvas);
      const emissiveMap = new THREE.CanvasTexture(emissiveCanvas);
      const endMap = new THREE.CanvasTexture(endCanvas);
      const groundMap = new THREE.CanvasTexture(gCanvas);
      groundMap.wrapS = THREE.RepeatWrapping;
      groundMap.wrapT = THREE.RepeatWrapping;
      groundMap.repeat.set(8, 8);

      return { barkMap, bumpMap, emissiveMap, endMap, groundMap };
    }

    // 節・曲がり・割断面・熾火の亀裂を持つリアルな薪メッシュ生成
    function createRealisticLogMesh(length = 1.75, radius = 0.125, isSplitWood = true) {
      const group = new THREE.Group();

      // 薪の胴体（頂点をわずかに歪ませて自然な木の曲がり・節を再現）
      const radialSegs = isSplitWood ? 7 : 14;
      const heightSegs = 10;
      const geo = new THREE.CylinderGeometry(radius * 0.92, radius * 1.05, length, radialSegs, heightSegs, false);

      const pos = geo.attributes.position;
      const seed = Math.random() * 100;
      for (let i = 0; i < pos.count; i++) {
        let vx = pos.getX(i);
        let vy = pos.getY(i);
        let vz = pos.getZ(i);

        // 割薪らしい角張りと木の自然な曲がり
        const angle = Math.atan2(vz, vx);
        const knot = Math.sin(vy * 4.5 + seed) * 0.014 + Math.cos(angle * 3 + seed) * 0.012;
        const bendX = Math.sin((vy / length) * Math.PI) * 0.035 * Math.cos(seed);

        vx += Math.cos(angle) * knot + bendX;
        vz += Math.sin(angle) * knot;
        pos.setXYZ(i, vx, vy, vz);
      }
      geo.computeVertexNormals();

      // 側面（樹皮＋炭化＋赤く光る熾火の裂け目）
      const barkMat = new THREE.MeshStandardMaterial({
        map: barkTextures.barkMap,
        bumpMap: barkTextures.bumpMap,
        bumpScale: 0.035,
        emissive: new THREE.Color(0xff4500),
        emissiveMap: barkTextures.emissiveMap,
        emissiveIntensity: 0.85,
        roughness: 0.92,
        metalness: 0.04
      });

      // 上下の切り口（年輪断面）
      const endMat = new THREE.MeshStandardMaterial({
        map: woodEndTextures,
        bumpMap: woodEndTextures,
        bumpScale: 0.015,
        roughness: 0.88,
        metalness: 0.02
      });

      const mesh = new THREE.Mesh(geo, [barkMat, endMat, endMat]);
      mesh.castShadow = true;
      mesh.receiveShadow = true;
      mesh.userData.barkMaterial = barkMat;
      group.add(mesh);

      return group;
    }

    // ==========================================
    // 3. Three.js 3D焚き火シーン＆シェーダー構築
    // ==========================================
    let scene, camera, renderer;
    let flamePlanes = [], flameMaterials = [];
    let smokeParticles, smokeVelocities = [];
    let fireLight, fillLight, coalBed;
    let emberParticles, emberVelocities = [];
    let logsGroup, fallingLogs = [];
    let fireIntensity = 0.65;
    let targetFireIntensity = 0.65;

    // カメラ視点ドラッグ制御
    let isDragging = false;
    let prevMouse = { x: 0, y: 0 };
    let camAngle = { theta: 0.35, phi: 1.15, radius: 5.0 };

    function initBonfire3D() {
      const canvas = document.getElementById('bonfireCanvas');
      renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.shadowMap.enabled = true;
      renderer.shadowMap.type = THREE.PCFSoftShadowMap;
      renderer.toneMapping = THREE.ACESFilmicToneMapping;
      renderer.toneMappingExposure = 1.1;

      scene = new THREE.Scene();
      scene.fog = new THREE.FogExp2(0x050404, 0.075);

      camera = new THREE.PerspectiveCamera(44, window.innerWidth / window.innerHeight, 0.1, 60);

      // プロシージャル木目テクスチャを生成
      const textures = createRealisticWoodTextures();
      barkTextures = textures;
      woodEndTextures = textures.endMap;

      // --- 照明（焚き火の揺らめく暖色ライト＋微かな夜空の月明かり） ---
      const moonAmbient = new THREE.HemisphereLight(0x1e293b, 0x1a0d08, 0.45);
      scene.add(moonAmbient);

      fireLight = new THREE.PointLight(0xff6b1a, 3.4, 18);
      fireLight.position.set(0, 1.05, 0);
      fireLight.castShadow = true;
      fireLight.shadow.mapSize.width = 1024;
      fireLight.shadow.mapSize.height = 1024;
      fireLight.shadow.bias = -0.002;
      scene.add(fireLight);

      fillLight = new THREE.PointLight(0xd9381e, 1.6, 9);
      fillLight.position.set(0, 0.35, 0);
      scene.add(fillLight);

      // --- 夜の大地（土・灰・小石の質感を持つ地面） ---
      const groundGeo = new THREE.CircleGeometry(28, 48);
      const groundMat = new THREE.MeshStandardMaterial({
        map: textures.groundMap,
        bumpMap: textures.groundMap,
        bumpScale: 0.04,
        roughness: 0.95,
        metalness: 0.02
      });
      const ground = new THREE.Mesh(groundGeo, groundMat);
      ground.rotation.x = -Math.PI / 2;
      ground.receiveShadow = true;
      scene.add(ground);

      // --- 焚き火を囲むゴツゴツした川原石サークル ---
      const stoneCount = 15;
      const stoneMat = new THREE.MeshStandardMaterial({
        color: 0x332e2b,
        bumpMap: textures.groundMap,
        bumpScale: 0.03,
        roughness: 0.9,
        metalness: 0.08
      });

      for (let i = 0; i < stoneCount; i++) {
        const angle = (i / stoneCount) * Math.PI * 2 + (Math.random() * 0.12);
        const dist = 1.48 + (Math.sin(i * 3.7) * 0.09);
        const stoneGeo = new THREE.DodecahedronGeometry(0.24 + (i % 3) * 0.03, 1);
        const stone = new THREE.Mesh(stoneGeo, stoneMat);
        stone.position.set(Math.cos(angle) * dist, 0.11, Math.sin(angle) * dist);
        stone.scale.set(1.15, 0.72, 0.95);
        stone.rotation.set(Math.random() * 0.5, Math.random() * Math.PI, Math.random() * 0.5);
        stone.castShadow = true;
        stone.receiveShadow = true;
        scene.add(stone);
      }

      // --- 中心の炭・灰・熾火（おきび）の炉床 ---
      const coalGeo = new THREE.CylinderGeometry(1.15, 1.32, 0.1, 32);
      const coalMat = new THREE.MeshStandardMaterial({
        color: 0x140c0a,
        map: textures.barkMap,
        bumpMap: textures.bumpMap,
        bumpScale: 0.06,
        emissive: 0xd93008,
        emissiveMap: textures.emissiveMap,
        emissiveIntensity: 1.15,
        roughness: 0.95
      });
      coalBed = new THREE.Mesh(coalGeo, coalMat);
      coalBed.position.y = 0.04;
      coalBed.receiveShadow = true;
      scene.add(coalBed);

      // 炉床に転がる小さな炭塊
      for (let c = 0; c < 18; c++) {
        const a = Math.random() * Math.PI * 2;
        const r = Math.random() * 0.95;
        const chunk = new THREE.Mesh(
          new THREE.DodecahedronGeometry(0.06 + Math.random() * 0.06, 0),
          coalMat
        );
        chunk.position.set(Math.cos(a) * r, 0.09, Math.sin(a) * r);
        chunk.rotation.set(Math.random() * 3, Math.random() * 3, Math.random() * 3);
        scene.add(chunk);
      }

      // --- リアルな木の質感を持つ薪の組木（ティピー型＋井桁型ミックス） ---
      logsGroup = new THREE.Group();
      scene.add(logsGroup);

      const initialLogs = [
        { pos: [0.14, 0.28, 0.18], rot: [0.48, 0.25, 0.62], len: 1.85, rad: 0.13, split: true },
        { pos: [-0.18, 0.30, -0.12], rot: [-0.52, 1.45, -0.58], len: 1.9, rad: 0.135, split: true },
        { pos: [0.15, 0.35, -0.20], rot: [0.56, 2.55, 0.52], len: 1.8, rad: 0.12, split: true },
        { pos: [-0.20, 0.24, 0.22], rot: [-0.42, -0.82, -0.68], len: 1.75, rad: 0.125, split: false },
        { pos: [0.02, 0.42, 0.04], rot: [0.64, 0.95, 0.18], len: 1.7, rad: 0.115, split: true },
        { pos: [-0.08, 0.16, 0.32], rot: [1.45, 0.4, 0.1], len: 1.55, rad: 0.105, split: false }
      ];

      initialLogs.forEach(cfg => {
        const log = createRealisticLogMesh(cfg.len, cfg.rad, cfg.split);
        log.position.set(...cfg.pos);
        log.rotation.set(...cfg.rot);
        logsGroup.add(log);
      });

      // --- 3D立体炎シェーダー（揺らめく本物の炎の舌と熱気） ---
      const flameVertexShader = `
        varying vec2 vUv;
        void main() {
          vUv = uv;
          gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
        }
      `;

      const flameFragmentShader = `
        uniform float uTime;
        uniform float uIntensity;
        uniform float uSeed;
        varying vec2 vUv;

        float hash(vec2 p) {
          p = fract(p * vec2(127.1, 311.7));
          p += dot(p, p + 34.23);
          return fract(p.x * p.y);
        }

        float noise(vec2 p) {
          vec2 i = floor(p);
          vec2 f = fract(p);
          f = f * f * (3.0 - 2.0 * f);
          return mix(
            mix(hash(i), hash(i + vec2(1.0, 0.0)), f.x),
            mix(hash(i + vec2(0.0, 1.0)), hash(i + vec2(1.0, 1.0)), f.x),
            f.y
          );
        }

        float fbm(vec2 p) {
          float v = 0.0;
          float a = 0.55;
          for (int i = 0; i < 4; i++) {
            v += a * noise(p);
            p = p * 2.18 + vec2(0.0, -uTime * 2.25);
            a *= 0.5;
          }
          return v;
        }

        void main() {
          vec2 uv = vUv;
          // 炎の舌が空気の対流でうねる動き
          float sway = sin(uv.y * 6.5 - uTime * 4.8 + uSeed) * 0.14 * uv.y
                     + cos(uv.y * 11.0 - uTime * 7.2) * 0.04 * uv.y;
          vec2 p = vec2((uv.x - 0.5 + sway) * 3.3, uv.y * 3.1 - uTime * 1.75 + uSeed);

          float n = fbm(p);

          // 自然な炎のしずく型シルエット
          float widthMask = 1.0 - pow(abs(uv.x - 0.5) * 2.35, 1.55);
          float heightMask = smoothstep(0.0, 0.14, uv.y) * smoothstep(1.0, 0.14, uv.y);
          float shape = widthMask * heightMask;

          float flame = (n * 1.48 + shape * 0.82) * shape * (0.75 + uIntensity * 0.55);
          flame -= uv.y * 0.43;

          if (flame < 0.08) discard;

          // 本物の焚き火の色温度グラデーション（深紅 → 橙 → 黄金 → 白熱芯）
          vec3 outerRed = vec3(0.82, 0.11, 0.01);
          vec3 midOrange = vec3(1.00, 0.44, 0.04);
          vec3 hotYellow = vec3(1.00, 0.84, 0.28);
          vec3 whiteCore = vec3(1.00, 0.98, 0.85);

          vec3 color = mix(outerRed, midOrange, smoothstep(0.10, 0.38, flame));
          color = mix(color, hotYellow, smoothstep(0.38, 0.68, flame));
          color = mix(color, whiteCore, smoothstep(0.68, 0.95, flame));

          float alpha = smoothstep(0.08, 0.32, flame) * 0.92;
          gl_FragColor = vec4(color, alpha);
        }
      `;

      const planeGeo = new THREE.PlaneGeometry(2.15, 2.75);
      for (let i = 0; i < 4; i++) {
        const mat = new THREE.ShaderMaterial({
          uniforms: {
            uTime: { value: 0 },
            uIntensity: { value: fireIntensity },
            uSeed: { value: i * 1.7 }
          },
          vertexShader: flameVertexShader,
          fragmentShader: flameFragmentShader,
          transparent: true,
          depthWrite: false,
          side: THREE.DoubleSide,
          blending: THREE.AdditiveBlending
        });

        const mesh = new THREE.Mesh(planeGeo, mat);
        mesh.position.y = 1.25;
        mesh.rotation.y = (i / 4) * Math.PI;
        scene.add(mesh);
        flamePlanes.push(mesh);
        flameMaterials.push(mat);
      }

      // --- 夜空へ舞い上がる火の粉（パーティクル） ---
      const emberCount = 90;
      const emberGeo = new THREE.BufferGeometry();
      const emberPositions = new Float32Array(emberCount * 3);

      for (let i = 0; i < emberCount; i++) {
        resetEmber(emberPositions, i, true);
      }

      emberGeo.setAttribute('position', new THREE.BufferAttribute(emberPositions, 3));
      const emberMat = new THREE.PointsMaterial({
        color: 0xff9e2c,
        size: 0.052,
        transparent: true,
        opacity: 0.9,
        blending: THREE.AdditiveBlending,
        depthWrite: false
      });

      emberParticles = new THREE.Points(emberGeo, emberMat);
      scene.add(emberParticles);

      // --- 炎の上から立ち昇る淡い白煙パーティクル ---
      const smokeCount = 32;
      const smokeGeo = new THREE.BufferGeometry();
      const smokePositions = new Float32Array(smokeCount * 3);
      const smokeCanvas = document.createElement('canvas');
      smokeCanvas.width = 64;
      smokeCanvas.height = 64;
      const sCtx = smokeCanvas.getContext('2d');
      const sGrad = sCtx.createRadialGradient(32, 32, 2, 32, 32, 30);
      sGrad.addColorStop(0, 'rgba(180, 175, 170, 0.25)');
      sGrad.addColorStop(1, 'rgba(180, 175, 170, 0)');
      sCtx.fillStyle = sGrad;
      sCtx.fillRect(0, 0, 64, 64);

      for (let i = 0; i < smokeCount; i++) {
        resetSmoke(smokePositions, i, true);
      }
      smokeGeo.setAttribute('position', new THREE.BufferAttribute(smokePositions, 3));

      const smokeMat = new THREE.PointsMaterial({
        map: new THREE.CanvasTexture(smokeCanvas),
        size: 1.35,
        transparent: true,
        opacity: 0.28,
        depthWrite: false
      });
      smokeParticles = new THREE.Points(smokeGeo, smokeMat);
      scene.add(smokeParticles);
    }

    function resetEmber(positions, idx, randomY = false) {
      const angle = Math.random() * Math.PI * 2;
      const radius = Math.random() * 0.65;
      positions[idx * 3] = Math.cos(angle) * radius;
      positions[idx * 3 + 1] = randomY ? Math.random() * 4.5 : 0.25 + Math.random() * 0.4;
      positions[idx * 3 + 2] = Math.sin(angle) * radius;

      emberVelocities[idx] = {
        vy: 0.012 + Math.random() * 0.025,
        swaySpeed: 1.5 + Math.random() * 2.5,
        swayOffset: Math.random() * Math.PI * 2
      };
    }

    function resetSmoke(positions, idx, randomY = false) {
      const angle = Math.random() * Math.PI * 2;
      const radius = Math.random() * 0.4;
      positions[idx * 3] = Math.cos(angle) * radius;
      positions[idx * 3 + 1] = randomY ? 1.2 + Math.random() * 4.0 : 1.1 + Math.random() * 0.4;
      positions[idx * 3 + 2] = Math.sin(angle) * radius;

      smokeVelocities[idx] = {
        vy: 0.01 + Math.random() * 0.012,
        driftX: (Math.random() - 0.5) * 0.006,
        driftZ: (Math.random() - 0.5) * 0.006
      };
    }

    // ==========================================
    // 4. マウス＆タッチ操作（視点回転＆薪くべ）
    // ==========================================
    const canvasEl = document.getElementById('bonfireCanvas');
    let pointerDownPos = { x: 0, y: 0 };

    function handleStart(x, y) {
      isDragging = true;
      prevMouse = { x, y };
      pointerDownPos = { x, y };
    }

    function handleMove(x, y) {
      if (!isDragging) return;
      const dx = x - prevMouse.x;
      const dy = y - prevMouse.y;
      camAngle.theta -= dx * 0.007;
      camAngle.phi = Math.max(0.55, Math.min(1.42, camAngle.phi - dy * 0.006));
      prevMouse = { x, y };
    }

    function handleEnd(x, y) {
      isDragging = false;
      const dist = Math.hypot(x - pointerDownPos.x, y - pointerDownPos.y);
      if (dist < 6) {
        throwNewLog();
      }
    }

    canvasEl.addEventListener('mousedown', (e) => handleStart(e.clientX, e.clientY));
    window.addEventListener('mousemove', (e) => handleMove(e.clientX, e.clientY));
    window.addEventListener('mouseup', (e) => {
      if (isDragging) handleEnd(e.clientX, e.clientY);
    });

    canvasEl.addEventListener('touchstart', (e) => {
      if (e.touches.length > 0) handleStart(e.touches[0].clientX, e.touches[0].clientY);
    }, { passive: true });
    window.addEventListener('touchmove', (e) => {
      if (e.touches.length > 0) handleMove(e.touches[0].clientX, e.touches[0].clientY);
    }, { passive: true });
    window.addEventListener('touchend', (e) => {
      if (isDragging && e.changedTouches.length > 0) {
        handleEnd(e.changedTouches[0].clientX, e.changedTouches[0].clientY);
      }
    });

    window.addEventListener('resize', () => {
      if (!renderer || !camera) return;
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });

    // リアルな割薪を上から焚き火に投入するアクション
    function throwNewLog() {
      const log = createRealisticLogMesh(1.6 + Math.random() * 0.3, 0.11 + Math.random() * 0.025, Math.random() > 0.3);
      const angle = Math.random() * Math.PI * 2;
      log.position.set(Math.cos(angle) * 0.35, 3.2, Math.sin(angle) * 0.35);
      log.rotation.set(0.45 + Math.random() * 0.4, angle, 0.55);
      logsGroup.add(log);

      fallingLogs.push({
        mesh: log,
        vy: 0,
        targetY: 0.28 + Math.random() * 0.16
      });

      if (logsGroup.children.length > 10) {
        logsGroup.remove(logsGroup.children[0]);
      }

      targetFireIntensity = Math.min(1.5, targetFireIntensity + 0.25);
      const fireSlider = document.getElementById('fireSlider');
      fireSlider.value = targetFireIntensity;
      document.getElementById('fireLevelLabel').textContent = `${Math.round(((targetFireIntensity - 0.2) / 1.3) * 100)}%`;

      if (isSoundOn) {
        triggerPopSound(1.4);
        setTimeout(() => triggerPopSound(1.1), 90);
      }
    }

    // 火かき棒で薪をいじるアクション（火の粉が舞い、熾火が赤く輝く）
    function pokeBonfire() {
      // 既存の薪をわずかに揺らす
      logsGroup.children.forEach((log, idx) => {
        log.rotation.z += (idx % 2 === 0 ? 1 : -1) * 0.06;
        log.position.y += 0.03;
        fallingLogs.push({
          mesh: log,
          vy: 0,
          targetY: Math.max(0.22, log.position.y - 0.03)
        });
      });

      // 火の粉を一気に舞い上がらせる
      const posAttr = emberParticles.geometry.attributes.position;
      const positions = posAttr.array;
      for (let i = 0; i < emberVelocities.length; i++) {
        emberVelocities[i].vy = 0.035 + Math.random() * 0.045;
        if (positions[i * 3 + 1] > 2.2) {
          resetEmber(positions, i, false);
        }
      }
      posAttr.needsUpdate = true;

      targetFireIntensity = Math.min(1.5, targetFireIntensity + 0.18);
      const fireSlider = document.getElementById('fireSlider');
      fireSlider.value = targetFireIntensity;
      document.getElementById('fireLevelLabel').textContent = `${Math.round(((targetFireIntensity - 0.2) / 1.3) * 100)}%`;

      if (isSoundOn) {
        triggerPopSound(1.5);
        setTimeout(() => triggerPopSound(1.3), 60);
        setTimeout(() => triggerPopSound(1.0), 140);
      }
    }

    // ==========================================
    // 5. メインアニメーションループ
    // ==========================================
    const clock = new THREE.Clock();

    function animate() {
      requestAnimationFrame(animate);
      const t = clock.getElapsedTime();

      fireIntensity += (targetFireIntensity - fireIntensity) * 0.05;

      // 炎シェーダーの更新
      for (let i = 0; i < flameMaterials.length; i++) {
        flameMaterials[i].uniforms.uTime.value = t;
        flameMaterials[i].uniforms.uIntensity.value = fireIntensity;
        flamePlanes[i].scale.set(
          0.85 + fireIntensity * 0.35,
          0.75 + fireIntensity * 0.55,
          1
        );
        flamePlanes[i].position.y = (0.75 + fireIntensity * 0.55) * 1.15;
      }

      // 薪の割れ目の熾火（おきび）が呼吸するように赤く脈動
      const emberPulse = 0.65 + Math.sin(t * 2.5) * 0.25 + fireIntensity * 0.45;
      logsGroup.children.forEach(group => {
        const mesh = group.children[0];
        if (mesh && mesh.userData.barkMaterial) {
          mesh.userData.barkMaterial.emissiveIntensity = emberPulse;
        }
      });
      if (coalBed) {
        coalBed.material.emissiveIntensity = 0.8 + Math.sin(t * 3.1) * 0.25 + fireIntensity * 0.4;
      }

      // 焚き火の点光源の自然なゆらめき
      const flicker = Math.sin(t * 14) * 0.18 + Math.cos(t * 23) * 0.12 + Math.sin(t * 7) * 0.15;
      fireLight.intensity = (2.5 + fireIntensity * 1.8) + flicker;
      fireLight.position.x = Math.sin(t * 8) * 0.08;
      fireLight.position.z = Math.cos(t * 9) * 0.08;

      // 投入された薪の落下アニメーション
      for (let i = fallingLogs.length - 1; i >= 0; i--) {
        const item = fallingLogs[i];
        item.vy += 0.015;
        item.mesh.position.y -= item.vy;
        item.mesh.rotation.x += 0.018;
        if (item.mesh.position.y <= item.targetY) {
          item.mesh.position.y = item.targetY;
          fallingLogs.splice(i, 1);
        }
      }

      // 火の粉パーティクルの上昇＆ゆらぎ更新
      const posAttr = emberParticles.geometry.attributes.position;
      const positions = posAttr.array;
      for (let i = 0; i < emberVelocities.length; i++) {
        const v = emberVelocities[i];
        positions[i * 3 + 1] += v.vy * (0.6 + fireIntensity * 0.8);
        positions[i * 3] += Math.sin(t * v.swaySpeed + v.swayOffset) * 0.008;
        positions[i * 3 + 2] += Math.cos(t * v.swaySpeed + v.swayOffset) * 0.008;

        if (positions[i * 3 + 1] > 3.8 + fireIntensity * 1.4) {
          resetEmber(positions, i, false);
        }
      }
      posAttr.needsUpdate = true;

      // 煙パーティクルの上昇更新
      const smokeAttr = smokeParticles.geometry.attributes.position;
      const smokePos = smokeAttr.array;
      for (let i = 0; i < smokeVelocities.length; i++) {
        const sv = smokeVelocities[i];
        smokePos[i * 3 + 1] += sv.vy * (0.7 + fireIntensity * 0.4);
        smokePos[i * 3] += sv.driftX + Math.sin(t * 1.2 + i) * 0.003;
        smokePos[i * 3 + 2] += sv.driftZ + Math.cos(t * 1.1 + i) * 0.003;

        if (smokePos[i * 3 + 1] > 5.2) {
          resetSmoke(smokePos, i, false);
        }
      }
      smokeAttr.needsUpdate = true;

      // カメラ位置の計算
      if (!isDragging) {
        camAngle.theta += 0.001;
      }
      camera.position.x = camAngle.radius * Math.sin(camAngle.phi) * Math.sin(camAngle.theta);
      camera.position.y = camAngle.radius * Math.cos(camAngle.phi);
      camera.position.z = camAngle.radius * Math.sin(camAngle.phi) * Math.cos(camAngle.theta);
      camera.lookAt(0, 0.8, 0);

      renderer.render(scene, camera);
    }

    window.onload = function () {
      initBonfire3D();
      animate();
    };

    // ==========================================
    // 6. UIボタン＆スライダー制御
    // ==========================================
    document.getElementById('addLogBtn').addEventListener('click', throwNewLog);
    document.getElementById('pokeFireBtn').addEventListener('click', pokeBonfire);

    const soundBtn = document.getElementById('soundBtn');
    const soundIcon = document.getElementById('soundIcon');
    const soundText = document.getElementById('soundText');

    soundBtn.addEventListener('click', () => {
      initBonfireAudio();
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
      isSoundOn = !isSoundOn;
      if (isSoundOn) {
        masterGain.gain.setTargetAtTime(parseFloat(document.getElementById('volSlider').value), audioCtx.currentTime, 0.1);
        soundIcon.textContent = '🔥';
        soundText.textContent = '焚き火音 再生中';
        soundBtn.classList.add('active');
        triggerPopSound(1.0);
        clearTimeout(crackleTimer);
        (function restartCrackle() {
          if (!isSoundOn) return;
          const firePower = parseFloat(document.getElementById('fireSlider').value);
          crackleTimer = setTimeout(() => {
            if (isSoundOn) triggerPopSound(firePower);
            restartCrackle();
          }, (90 + Math.random() * 520) / Math.max(0.4, firePower));
        })();
      } else {
        masterGain.gain.setTargetAtTime(0, audioCtx.currentTime, 0.15);
        soundIcon.textContent = '🔇';
        soundText.textContent = '焚き火音 ON';
        soundBtn.classList.remove('active');
        clearTimeout(crackleTimer);
      }
    });

    const fireSlider = document.getElementById('fireSlider');
    const fireLevelLabel = document.getElementById('fireLevelLabel');
    fireSlider.addEventListener('input', () => {
      targetFireIntensity = parseFloat(fireSlider.value);
      const pct = Math.round(((targetFireIntensity - 0.2) / 1.3) * 100);
      fireLevelLabel.textContent = `${pct}%`;
    });

    const volSlider = document.getElementById('volSlider');
    const volLabel = document.getElementById('volLabel');
    volSlider.addEventListener('input', () => {
      const vol = parseFloat(volSlider.value);
      volLabel.textContent = `${Math.round(vol * 100)}%`;
      if (masterGain && isSoundOn) {
        masterGain.gain.setTargetAtTime(vol, audioCtx.currentTime, 0.05);
      }
    });

    const toggleUiBtn = document.getElementById('toggleUiBtn');
    const dockWrapper = document.getElementById('dockWrapper');
    const headerOverlay = document.getElementById('headerOverlay');
    let isUiVisible = true;

    toggleUiBtn.addEventListener('click', () => {
      isUiVisible = !isUiVisible;
      dockWrapper.classList.toggle('ui-hidden', !isUiVisible);
      headerOverlay.style.opacity = isUiVisible ? '1' : '0';
    });
  </script>
</body>
</html>


