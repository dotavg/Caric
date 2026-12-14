<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>3D Гонка</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover, user-scalable=no">
<meta name="theme-color" content="#0b0f1a">
<style>
  :root{ --bg:#0b0f1a; --fg:#eef2ff; --accent:#4f8cff; --accent2:#ff5b5b; --gold:#ffd166; color-scheme: dark; }
  html,body{margin:0;padding:0;height:100%;background:var(--bg);overflow:hidden;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);}
  *{-webkit-tap-highlight-color:transparent;-webkit-user-select:none;user-select:none;box-sizing:border-box;}
  #c{position:fixed;inset:0;display:block;}
  #hud{position:fixed;top:calc(10px + env(safe-area-inset-top,0px));left:10px;color:var(--fg);font:14px/1.3 system-ui,sans-serif;background:rgba(0,0,0,.35);padding:8px 12px;border-radius:10px;z-index:5;pointer-events:none;}
  #hud div{margin-top:2px;}
  #msg{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);color:var(--fg);font:bold 22px system-ui,sans-serif;background:rgba(0,0,0,.5);padding:14px 20px;border-radius:14px;z-index:6;text-align:center;pointer-events:none;transition:opacity .3s;}
  .ctrl{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom,0px));z-index:5;}
  .btn{width:72px;height:72px;border-radius:50%;background:rgba(79,140,255,.25);border:2px solid rgba(255,255,255,.35);color:var(--fg);font:bold 28px system-ui,sans-serif;display:flex;align-items:center;justify-content:center;outline:none;touch-action:none;}
  .btn:active,.btn.active{background:rgba(79,140,255,.6);}
  #left{left:16px;display:flex;gap:10px;}
  #gas{right:16px;bottom:calc(110px + env(safe-area-inset-bottom,0px));position:fixed;width:86px;height:86px;border-radius:50%;background:rgba(80,220,120,.3);border:2px solid rgba(255,255,255,.35);color:var(--fg);font:bold 16px system-ui,sans-serif;display:flex;align-items:center;justify-content:center;z-index:5;touch-action:none;}
  #gas:active,#gas.active{background:rgba(80,220,120,.65);}
  #brake{left:16px;bottom:calc(110px + env(safe-area-inset-bottom,0px));position:fixed;width:72px;height:72px;border-radius:50%;background:rgba(255,91,91,.25);border:2px solid rgba(255,255,255,.35);color:var(--fg);font:bold 13px system-ui,sans-serif;display:flex;align-items:center;justify-content:center;z-index:5;touch-action:none;}
  #brake:active,#brake.active{background:rgba(255,91,91,.6);}
  .hiddenUntilStart{display:none !important;}
  #fpsCounter{position:fixed;top:calc(10px + env(safe-area-inset-top,0px));right:10px;color:#9f9;font:bold 12px monospace;background:rgba(0,0,0,.4);padding:4px 8px;border-radius:8px;z-index:7;pointer-events:none;}
  #map{position:fixed;top:calc(95px + env(safe-area-inset-top,0px));left:10px;z-index:5;background:rgba(0,0,0,.35);border-radius:10px;border:1px solid rgba(255,255,255,.3);}
  #viewBtn{position:fixed;top:calc(38px + env(safe-area-inset-top,0px));right:10px;z-index:8;background:rgba(0,0,0,.5);color:#fff;border:1px solid rgba(255,255,255,.35);border-radius:10px;padding:6px 10px;font:bold 12px system-ui,sans-serif;cursor:pointer;touch-action:manipulation;}
  #balance{position:fixed;top:calc(10px + env(safe-area-inset-top,0px));right:10px;z-index:9;background:rgba(0,0,0,.55);color:var(--gold);border:1px solid rgba(255,209,102,.4);border-radius:10px;padding:6px 12px;font:bold 14px system-ui,sans-serif;pointer-events:none;}
  #errbox{position:fixed;bottom:0;left:0;right:0;background:#900;color:#fff;font:12px monospace;padding:8px;z-index:999;display:none;max-height:30vh;overflow:auto;}

  .screen{position:fixed;inset:0;z-index:20;background:rgba(10,14,26,.96);color:var(--fg);display:none;flex-direction:column;align-items:center;font-family:system-ui,sans-serif;padding:24px 16px calc(40px + env(safe-area-inset-bottom,0px));overflow-y:auto;touch-action:pan-y;-webkit-overflow-scrolling:touch;}
  .screen.active{display:flex;}
  .screen h1{font-size:22px;margin:4px 0 16px;}
  .screen h2{font-size:14px;opacity:.75;margin:0 0 8px;font-weight:600;}
  .backBtn{margin-top:14px;padding:12px 30px;border-radius:12px;background:rgba(255,255,255,.12);font-size:15px;font-weight:bold;cursor:pointer;touch-action:manipulation;}
  .mainBtn{width:100%;max-width:340px;padding:20px;margin-bottom:14px;border-radius:16px;background:linear-gradient(135deg,#4f8cff,#3a6fd8);font-size:20px;font-weight:bold;cursor:pointer;box-shadow:0 6px 20px rgba(0,0,0,.5);text-align:center;color:#fff;touch-action:manipulation;}
  .mainBtn.alt{background:linear-gradient(135deg,#ff5b5b,#d83a3a);}
  .mainBtn.gold{background:linear-gradient(135deg,#ffd166,#d8a83a);color:#2a1f00;}
  .mainBtn.green{background:linear-gradient(135deg,#33cc66,#229944);}
  .mainBtn small{display:block;font-size:12px;opacity:.85;font-weight:normal;margin-top:4px;}
  .trackCard{width:100%;max-width:400px;padding:14px 16px;margin-bottom:10px;border-radius:14px;background:rgba(255,255,255,.07);border:2px solid transparent;cursor:pointer;touch-action:manipulation;}
  .trackCard .name{font-size:16px;font-weight:bold;}
  .trackCard .meta{font-size:12px;opacity:.8;margin-top:4px;display:flex;flex-wrap:wrap;gap:10px;}
  .trackCard .reward{color:var(--gold);font-weight:bold;}
  .carCard{width:100%;max-width:400px;padding:12px 14px;margin-bottom:10px;border-radius:14px;background:rgba(255,255,255,.07);border:2px solid transparent;cursor:pointer;display:flex;align-items:center;justify-content:space-between;gap:10px;touch-action:manipulation;}
  .carCard .info{flex:1;}
  .carCard .name{font-size:15px;font-weight:bold;}
  .carCard .stats{font-size:11px;opacity:.8;margin-top:3px;}
  .carCard .price{font-size:13px;font-weight:bold;color:var(--gold);white-space:nowrap;}
  .carCard .price.owned{color:#7fdc7f;}
  .carCard .price.une{color:#ff8888;}
  .carCard .price.locked{color:#aaa;}
  .optBtn{flex:1;min-width:70px;padding:10px 4px;border-radius:10px;background:rgba(255,255,255,.1);text-align:center;font-size:13px;font-weight:600;border:2px solid transparent;cursor:pointer;touch-action:manipulation;}
  .optBtn.sel{background:var(--accent);border-color:#fff;}
  .setCard{width:100%;max-width:400px;padding:14px 16px;margin-bottom:12px;border-radius:14px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.1);}
  .setCard .title{font-size:15px;font-weight:bold;margin-bottom:4px;}
  .setCard .desc{font-size:12px;opacity:.7;line-height:1.35;margin-bottom:10px;}
  .setRow{display:flex;gap:8px;flex-wrap:wrap;}
  .setBtn{flex:1;min-width:64px;padding:10px 4px;border-radius:10px;background:rgba(255,255,255,.1);text-align:center;font-size:12px;font-weight:600;border:2px solid transparent;cursor:pointer;touch-action:manipulation;}
  .setBtn.sel{background:var(--accent);border-color:#fff;}
  .setBtn small{display:block;font-size:9px;opacity:.75;font-weight:normal;}
  #promoInput{width:100%;max-width:300px;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,.25);background:rgba(255,255,255,.08);color:var(--fg);font-size:15px;text-align:center;outline:none;}
  #promoBtn{margin-top:8px;padding:12px 30px;border-radius:10px;background:var(--accent2);color:#fff;font-size:15px;font-weight:bold;cursor:pointer;text-align:center;touch-action:manipulation;}
  #end{display:none;position:fixed;inset:0;z-index:30;background:rgba(0,0,0,.85);color:var(--fg);align-items:center;justify-content:center;flex-direction:column;font-family:system-ui,sans-serif;padding:20px;}
  #end .place{font-size:42px;font-weight:bold;margin-bottom:6px;}
  #end .reward{font-size:20px;color:var(--gold);margin-bottom:4px;}
  #end .sub{font-size:14px;opacity:.75;margin-bottom:18px;}
  #btnRestart{padding:14px 32px;border-radius:12px;background:var(--accent);font-size:18px;font-weight:bold;cursor:pointer;touch-action:manipulation;}
  @media (orientation: landscape) and (max-height: 500px){
    .screen h1{font-size:18px;margin:2px 0 8px;}
    .mainBtn{padding:12px;font-size:16px;margin-bottom:8px;}
    .trackCard,.carCard{padding:8px 12px;margin-bottom:6px;}
    .setCard{padding:10px 12px;margin-bottom:8px;}
    #gas{width:72px;height:72px;right:12px;bottom:calc(50% - 36px + env(safe-area-inset-bottom,0px));}
    #brake{width:72px;height:72px;right:calc(72px + 24px);bottom:calc(50% - 36px + env(safe-area-inset-bottom,0px));}
    #left{left:12px;bottom:calc(50% - 36px + env(safe-area-inset-bottom,0px));}
    .btn{width:64px;height:64px;font-size:24px;}
  }
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="errbox"></div>
<div id="hud" class="hiddenUntilStart">
  <div>Круг: <span id="lap">1</span>/3</div>
  <div>Место: <span id="place">1</span>/<span id="total">7</span></div>
  <div>Скорость: <span id="spd">0</span> км/ч &nbsp; Время: <span id="timer">0.0</span>с</div>
</div>
<div id="msg" style="opacity:0;">GO!</div>
<canvas id="map" class="hiddenUntilStart" width="210" height="130"></canvas>
<div id="fpsCounter" class="hiddenUntilStart">FPS: 60</div>
<div id="viewBtn" class="hiddenUntilStart">👁 Вид: 3-е</div>
<div id="balance" class="hiddenUntilStart">💰 <span id="balanceVal">0</span> БК</div>
<div id="end">
  <div class="place" id="endPlace">1-е место</div>
  <div class="reward" id="endReward">+0 БК</div>
  <div class="sub" id="endSub"></div>
  <div id="btnRestart">В меню</div>
</div>
<div id="left" class="ctrl hiddenUntilStart"><div class="btn" id="btnL">◀</div><div class="btn" id="btnR">▶</div></div>
<div id="gas" class="hiddenUntilStart">ГАЗ</div>
<div id="brake" class="hiddenUntilStart">ТОРМОЗ</div>

<div id="screenMain" class="screen active">
  <h1>🏁 3D Гонка</h1>
  <div class="mainBtn" id="btnPlay">🎮 Играть<small>выбор трассы и старт</small></div>
  <div class="mainBtn green" id="btnShop">🛒 Магазин<small>машины и промокоды</small></div>
  <div class="mainBtn gold" id="btnGarage">🚗 Гараж<small>тюнинг, цвета, прокачка</small></div>
  <div class="mainBtn alt" id="btnSettings">⚙️ Настройки<small>графика, управление, камера</small></div>
  <div style="margin-top:12px;font-size:12px;opacity:.6;">💰 Баланс: <b style="color:var(--gold)" id="balanceVal2">0</b> БК · Ур. <b style="color:var(--accent)" id="levelVal">1</b> · XP <b id="xpVal">0</b>/<b id="xpNextVal">100</b></div>
</div>

<div id="screenPlay" class="screen">
  <h1>🗺 Выбор трассы</h1>
  <div id="trackList" style="width:100%;max-width:400px;"></div>
  <div class="backBtn" id="backPlay">← Назад</div>
</div>

<div id="screenShop" class="screen">
  <h1>🛒 Магазин</h1>
  <div style="font-size:12px;opacity:.7;margin-bottom:10px;">💰 Баланс: <b style="color:var(--gold)" id="balanceValShop">0</b> БК · Ур. <b style="color:var(--accent)" id="levelValShop">1</b></div>
  <h2>МАШИНЫ</h2>
  <div id="shopCarList" style="width:100%;max-width:400px;"></div>
  <h2 style="margin-top:14px;">ПРОМОКОД</h2>
  <div style="display:flex;flex-direction:column;align-items:center;width:100%;max-width:400px;">
    <input id="promoInput" type="text" placeholder="Введите промокод" autocomplete="off">
    <div id="promoBtn">Применить</div>
  </div>
  <div class="backBtn" id="backShop">← Назад</div>
</div>

<div id="screenGarage" class="screen">
  <h1>🚗 Гараж</h1>
  <div style="font-size:12px;opacity:.7;margin-bottom:10px;">💰 Баланс: <b style="color:var(--gold)" id="balanceVal3">0</b> БК</div>
  <h2>ВЫБОР МАШИНЫ</h2>
  <div id="garageCarList" style="width:100%;max-width:400px;"></div>
  <h2 style="margin-top:14px;">ЦВЕТА</h2>
  <div id="colorList" style="display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-bottom:14px;"></div>
  <h2>ТЮНИНГ</h2>
  <div id="upgradeList" style="width:100%;max-width:400px;"></div>
  <div class="backBtn" id="backGarage">← Назад</div>
</div>

<div id="screenSettings" class="screen">
  <h1>⚙️ Настройки</h1>
  <div id="gfxCards" style="width:100%;max-width:400px;display:flex;flex-direction:column;align-items:center;"></div>
  <h2 style="margin-top:14px;">УПРАВЛЕНИЕ</h2>
  <div class="setCard">
    <div class="title">Чувствительность руля</div>
    <div class="desc">Насколько резко машина поворачивает при нажатии.</div>
    <div class="setRow" id="rowSens"></div>
  </div>
  <h2>КАМЕРА</h2>
  <div class="setCard">
    <div class="title">Вид камеры</div>
    <div class="desc">Сзади — видно всю машину. Из кабины — ощущение скорости.</div>
    <div class="setRow" id="rowView"></div>
  </div>
  <div class="backBtn" id="backSettings">← Назад</div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
window.addEventListener('error', (e)=>{
  const box = document.getElementById('errbox');
  box.style.display = 'block';
  box.textContent += 'Ошибка: ' + e.message + '\n';
});

(function(){
  try {
    const save = {
      coins: 0, xp: 0, level: 1,
      records: {},
      unlockedCars: [0],
      unlockedColors: [0, 1],
      upgrades: {engine:0, trans:0, tires:0},
      selectedCar: 0, selectedColor: 0,
      gfx: {quality:'high', shadows:true, resolution:1.0},
      sens: 1.0, view: 'third',
      usedPromos: [],
      weather: 'sunny'
    };
    try { const raw = localStorage.getItem('racing_save_v10'); if(raw) Object.assign(save, JSON.parse(raw)); } catch(e){}
    function persist(){ try { localStorage.setItem('racing_save_v10', JSON.stringify(save)); } catch(e){} }

    const CAR_DATA = [
      { name:'Солярис',    price:0,   levelReq:1, accelMul:1.00, maxMul:1.00, turnMul:1.00, maxSpeedKmh:150, builder:0 },
      { name:'Жигули',     price:0,   levelReq:2, accelMul:0.90, maxMul:0.90, turnMul:1.05, maxSpeedKmh:145, builder:1 },
      { name:'Porsche 911',price:300, levelReq:4, accelMul:1.15, maxMul:1.12, turnMul:1.05, maxSpeedKmh:185, builder:2 },
      { name:'Ferrari',    price:600, levelReq:6, accelMul:1.25, maxMul:1.20, turnMul:1.15, maxSpeedKmh:200, builder:3 },
      { name:'Monster Truck', price:500, levelReq:8, accelMul:1.10, maxMul:0.95, turnMul:0.90, maxSpeedKmh:140, builder:4 },
      { name:'F1 Racer',   price:1000, levelReq:10, accelMul:1.40, maxMul:1.35, turnMul:1.30, maxSpeedKmh:210, builder:5 }
    ];
    const COLORS = [
      { hex:0x3366ff, price:0, name:'Синий' },
      { hex:0xff3344, price:0, name:'Красный' },
      { hex:0x33cc66, price:50, name:'Зелёный' },
      { hex:0xffcc00, price:50, name:'Жёлтый' },
      { hex:0xff8c00, price:100, name:'Оранжевый' },
      { hex:0x9b59b6, price:100, name:'Фиолетовый' },
      { hex:0x222222, price:150, name:'Чёрный' },
      { hex:0xffffff, price:150, name:'Белый' },
      { hex:0xff69b4, price:120, name:'Розовый' }
    ];
    const UPGRADE_COSTS = [100, 250];
    const UPGRADE_NAMES = { engine:'Двигатель', trans:'Трансмиссия', tires:'Шины' };
    const TRACKS = [
      { name:'Овал',         gen:'oval',    width:24, botMul:0.85, reward:30, xpReward:35 },
      { name:'Восьмёрка',    gen:'eight',   width:20, botMul:0.95, reward:45, xpReward:90 },
      { name:'Серпантин',    gen:'serp',    width:22, botMul:1.05, reward:60, xpReward:180 },
      { name:'Гигант',       gen:'giant',   width:26, botMul:1.15, reward:80, xpReward:270 },
      { name:'Крест',        gen:'cross',   width:22, botMul:1.25, reward:100, xpReward:360 },
      { name:'Длинная',      gen:'long',    width:26, botMul:1.35, reward:130, xpReward:450 }
    ];

    const N=96;
    function genOval(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; pts.push({x:Math.cos(t)*140,z:Math.sin(t)*80}); } return pts; }
    function genEight(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; const A=150; pts.push({x:Math.sin(t)*A,z:Math.sin(t)*Math.cos(t)*A}); } return pts; }
    function genSerpentine(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; const r=150+34*Math.sin(4*t); pts.push({x:Math.cos(t)*r,z:Math.sin(t)*r*0.62}); } return pts; }
    function genGiant(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; const r=180+18*Math.sin(3*t); pts.push({x:Math.cos(t)*r,z:Math.sin(t)*r*0.68}); } return pts; }
    function genCross(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; const r=130+40*Math.abs(Math.sin(2*t)); pts.push({x:Math.cos(t)*r,z:Math.sin(t)*r*0.78}); } return pts; }
    function genLong(){ const pts=[]; for(let i=0;i<N;i++){ const t=i/N*Math.PI*2; const r=230+50*Math.sin(2*t); pts.push({x:Math.cos(t)*r,z:Math.sin(t)*r*0.42}); } return pts; }
    const GEN_MAP = { oval:genOval, eight:genEight, serp:genSerpentine, giant:genGiant, cross:genCross, long:genLong };

    function normalAt(pts,i){
      const n=pts.length; const p0=pts[(i-1+n)%n], p1=pts[(i+1)%n];
      const dx=p1.x-p0.x, dz=p1.z-p0.z; const len=Math.hypot(dx,dz)||1;
      return {x:-dz/len,z:dx/len};
    }

    const gfx = save.gfx;
    const canvas=document.getElementById('c');
    const renderer=new THREE.WebGLRenderer({canvas, antialias:true, powerPreference:'high-performance'});
    renderer.shadowMap.enabled=true; renderer.shadowMap.type=THREE.PCFSoftShadowMap;
    renderer.outputEncoding = THREE.sRGBEncoding;
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.0;

    const scene=new THREE.Scene();
    scene.fog=new THREE.Fog(0x87b7e8, 250, 800);

    const camera=new THREE.PerspectiveCamera(60, innerWidth/innerHeight, 0.1, 1500);

    const sun=new THREE.DirectionalLight(0xffffff,1.15);
    sun.position.set(80,140,60); sun.castShadow=true;
    sun.shadow.mapSize.set(2048,2048);
    sun.shadow.camera.left=-200; sun.shadow.camera.right=200;
    sun.shadow.camera.top=200; sun.shadow.camera.bottom=-200;
    sun.shadow.camera.near=20; sun.shadow.camera.far=420;
    sun.shadow.bias=-0.0006; sun.shadow.normalBias=0.03;
    scene.add(sun);
    const ambient=new THREE.AmbientLight(0xffffff,0.65);
    scene.add(ambient);
    const hemi=new THREE.HemisphereLight(0xbfd9ff,0x3f9a4a,0.4);
    scene.add(hemi);

    // ============ КРАСИВОЕ НЕБО (шейдерная сфера) ============
    const skyGeo = new THREE.SphereGeometry(900, 32, 16);
    const skyUniforms = {
      topColor:    { value: new THREE.Color(0x3a7bd5) },
      bottomColor: { value: new THREE.Color(0xdbe9ff) },
      offset:      { value: 100 },
      exponent:    { value: 0.7 }
    };
    const skyMat = new THREE.ShaderMaterial({
      uniforms: skyUniforms,
      vertexShader: `
        varying vec3 vWorldPosition;
        void main(){
          vec4 worldPosition = modelMatrix * vec4(position, 1.0);
          vWorldPosition = worldPosition.xyz;
          gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
        }`,
      fragmentShader: `
        uniform vec3 topColor;
        uniform vec3 bottomColor;
        uniform float offset;
        uniform float exponent;
        varying vec3 vWorldPosition;
        void main(){
          float h = normalize(vWorldPosition + offset).y;
          gl_FragColor = vec4(mix(bottomColor, topColor, max(pow(max(h, 0.0), exponent), 0.0)), 1.0);
        }`,
      side: THREE.BackSide,
      depthWrite: false
    });
    const skyMesh = new THREE.Mesh(skyGeo, skyMat);
    skyMesh.renderOrder = -1;
    scene.add(skyMesh);

    // Солнце / луна — светящийся диск
    const sunDiscMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
    const sunDisc = new THREE.Mesh(new THREE.SphereGeometry(30, 16, 12), sunDiscMat);
    sunDisc.position.set(300, 400, 200);
    scene.add(sunDisc);

    const ground=new THREE.Mesh(new THREE.PlaneGeometry(1600,1600), new THREE.MeshStandardMaterial({color:0x3f9a4a}));
    ground.rotation.x=-Math.PI/2; ground.receiveShadow=true; scene.add(ground);

    const WEATHER_PRESETS = {
      sunny: {
        label:'☀️ Солнечно',
        skyTop:0x3a7bd5, skyBottom:0xdbe9ff,
        fogColor:0x87b7e8, fogNear:250, fogFar:800,
        sunColor:0xffffff, sunInt:1.15, sunPos:[300,400,200],
        ambColor:0xffffff, ambInt:0.65,
        hemiSky:0xbfd9ff, hemiGround:0x3f9a4a, hemiInt:0.4,
        sunDiscColor:0xffffff, sunDiscPos:[300,400,200]
      },
      cloudy: {
        label:'☁️ Облачно',
        skyTop:0x5a6b7d, skyBottom:0xb8c4d0,
        fogColor
