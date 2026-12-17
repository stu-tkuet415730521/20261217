---
title: 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

---


# 程式設計與實習（一）：小鎮電玩店（三小時實作）　作業筆記

:::info
🌐 **作品網站（可直接執行）**：https://stu-tkuet415730521.github.io/20261217/
📦 **程式碼壓縮檔下載**：https://stu-tkuet415730521.github.io/20261217/%E7%B9%B3%E4%BA%A4/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217/%E5%B0%8F%E9%8E%AE%E9%9B%BB%E7%8E%A9%E5%BA%97_20261217_%E7%A8%8B%E5%BC%8F%E7%A2%BC.zip
💻 **GitHub 原始碼**：https://github.com/stu-tkuet415730521/20261217
📝 **HackMD 筆記**：https://hackmd.io/@wangcheng/Bke_jCZWbmx
:::


## 詢問AI_1

> 需求卡｜結果：成功｜2026/12/17 14:31:49

:::success
```tex!
【角色】你是熟悉 three.js 和網頁遊戲的程式老師，請用大一同學聽得懂的話說明你做了什麼
【本專案需求書】
1. 用 three.js 做一塊 3D 小鎮街區：有道路、至少 3 棟房子和一些樹，其中一棟是「電玩店」，招牌要看得出是電玩店。
2. 主角可以在小鎮裡走動，走路時手腳會擺動，相機跟在主角後面；主角不能穿過房子，也不能走出小鎮。
3. 主角靠近電玩店門口時，畫面提示可以開門；開門時門要真的轉開，主角再走進去。
4. 進到店裡後，畫面換成 game 資料夾的 p5.js 電動玩具遊戲（角色闖關測驗）。
5. 在遊戲裡答完三位關主的題目、走到遊戲最右邊的「出口」，就回到 three.js 小鎮。
6. 回到小鎮時，主角從電玩店的門跑出來，畫面上顯示闖關完成和得分。
7. 手機上也能玩：要有方向按鈕和開門按鈕。
8. 每段程式都有中文註解，最後放上 GitHub Pages。
【目標】依照本專案需求書，做出一個 3D 小鎮網頁：主角可以走進電玩店玩 p5.js 遊戲，闖關完成後從店裡跑出來
【使用對象】大一同學與老師，用電腦（鍵盤）和手機（觸控）試玩
【內容】40×40 草地、十字道路、4 棟顏色不同的房子（方塊加四角錐屋頂）、8 棵樹；電玩店是深紫色大房子，屋頂招牌用 CanvasTexture 寫「GAME 電玩店」（霓虹粉紅字）；主角用方塊身體、球形頭、圓柱手腳組成，戴紅色帽子；遊戲在 game/index.html
【版面】網頁全螢幕；相機在主角後上方跟隨；提示文字在畫面下方中央；遊戲用全螢幕 iframe 蓋在 3D 畫面上；過關橫幅在畫面上方中央；手機時左下角放 ↑↓←→ 按鈕、右下角放圓形「E」按鈕，提示文字改放畫面上方
【互動】方向鍵或 WASD 走路和轉彎，碰到房子停住；走到電玩店門口 2 公尺內顯示「按 E 開門」；
按 E：門繞著門邊轉開 → 主角自動走進門裡、畫面變黑 → 顯示 game/index.html（載入後讓遊戲取得鍵盤焦點）；
遊戲走到出口時會送出 postMessage 訊息 { type: "game-cleared", score }：收到後關掉遊戲，主角從門裡往外跑、跳一下舉起雙手，上方跳出「闖關完成！得分 n / 3」，然後門關上、可以繼續走
【限制】three.js 用 lib/three.module.js（在 index.html 用 importmap 設定 "three"），不要用 CDN，也不要載入外部模型、圖片或字型；3D 物件全部用 three.js 內建幾何組合；game 資料夾不要修改；請給我完整的檔案內容並註明檔名，每一段程式都加中文註解
【驗收條件】
1. 當我開啟網頁，應該看到小鎮、電玩店招牌和主角
2. 當我按住 ↑，應該看到主角往前走、手腳擺動，撞到房子會停住
3. 當我走到電玩店門口按 E，應該看到門轉開、主角走進去，接著出現 p5.js 遊戲
4. 當我在遊戲裡答完題、走到出口，應該看到回到小鎮、主角從門裡跑出來，上方顯示得分
5. 當我用 F12 切換成手機模式，應該看到方向按鈕和 E 按鈕可以用

【回覆方式】
請提供修改後「完整」的檔案內容（不要只給片段），並註明檔名；最後用繁體中文三行以內說明你改了什麼。
```
:::

## 詢問後_程式碼_1
::::spoiler 按下顯示_程式碼_1
:::info
**index.html**
```html=
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>3D 小鎮電玩店</title>
  <!-- 載入版面樣式表 -->
  <link rel="stylesheet" href="style.css" />
  <!-- 使用 importmap 指定 "three" 對應本地的 lib/three.module.js，不依賴 CDN -->
  <script type="importmap">
    {
      "imports": {
        "three": "./lib/three.module.js"
      }
    }
  </script>
</head>
<body>
  <!-- 過關橫幅：回到小鎮後在畫面上方中央顯示得分 -->
  <div id="clear-banner" class="hidden">闖關完成！得分 0 / 3</div>

  <!-- 互動提示文字：電腦版在下方中央，手機版改到上方中央 -->
  <div id="prompt-text" class="hidden">按 E 開門</div>

  <!-- 黑色轉場遮罩：進店與出店時平滑淡入淡出 -->
  <div id="fade-overlay"></div>

  <!-- 手機觸控操作區：方向鍵在左下角，圓形 E 按鈕在右下角 -->
  <div id="touch-controls">
    <div id="dpad">
      <button class="dpad-btn up" data-key="ArrowUp" aria-label="往前">↑</button>
      <button class="dpad-btn left" data-key="ArrowLeft" aria-label="左轉">←</button>
      <button class="dpad-btn down" data-key="ArrowDown" aria-label="往後">↓</button>
      <button class="dpad-btn right" data-key="ArrowRight" aria-label="右轉">→</button>
    </div>
    <button id="action-btn" aria-label="開門">E</button>
  </div>

  <!-- 全視窗遊戲容器：按 E 進入時展開至 100vw × 100dvh 並載入 game/index.html -->
  <div id="game-overlay" class="hidden" aria-modal="true" role="dialog">
    <!-- 離開遊戲按鈕：就算未過關也能隨時離開並走出電玩店 -->
    <button id="exit-game-btn" type="button" aria-label="離開遊戲">← 離開電玩店</button>
    <iframe id="game-iframe" src="" title="電玩店闖關遊戲" allow="autoplay; fullscreen"></iframe>
  </div>

  <!-- 主程式（使用 ES Module 載入） -->
  <script type="module" src="main.js"></script>
</body>
</html>
```
:::
:::info
**main.js**
```javascript=
import * as THREE from 'three';

// ==========================================
// 1. 基本場景、相機與渲染器設定
// ==========================================
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87ceeb); // 天空藍背景
scene.fog = new THREE.Fog(0x87ceeb, 35, 95); // 遠景淡藍霧氣，增加立體感

const camera = new THREE.PerspectiveCamera(
  60,
  window.innerWidth / window.innerHeight,
  0.1,
  200
);

const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
renderer.shadowMap.enabled = true; // 開啟陰影
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);

// 畫面元件參考
const promptText = document.getElementById('prompt-text');
const clearBanner = document.getElementById('clear-banner');
const fadeOverlay = document.getElementById('fade-overlay');
const gameOverlay = document.getElementById('game-overlay');
const gameIframe = document.getElementById('game-iframe');
const exitGameBtn = document.getElementById('exit-game-btn');
const actionBtn = document.getElementById('action-btn');

// ==========================================
// 2. 燈光設定
// ==========================================
// 半球光：天空偏白藍、地面偏草綠，讓陰影處不會全黑
const hemiLight = new THREE.HemisphereLight(0xffffff, 0x558844, 0.75);
scene.add(hemiLight);

// 太陽光：主光源並開啟陰影投射
const sunLight = new THREE.DirectionalLight(0xffffff, 0.9);
sunLight.position.set(18, 28, 16);
sunLight.castShadow = true;
sunLight.shadow.mapSize.set(2048, 2048);
sunLight.shadow.camera.near = 5;
sunLight.shadow.camera.far = 80;
const d = 25;
sunLight.shadow.camera.left = -d;
sunLight.shadow.camera.right = d;
sunLight.shadow.camera.top = d;
sunLight.shadow.camera.bottom = -d;
scene.add(sunLight);

// ==========================================
// 3. 地面（40×40 草地）與十字道路
// ==========================================
const TOWN_HALF_SIZE = 19.2; // 主角可走範圍邊界（略小於 20，避免腳踩到邊緣外）

const grassGeo = new THREE.PlaneGeometry(40, 40);
const grassMat = new THREE.MeshStandardMaterial({ color: 0x5da84e, roughness: 0.9 });
const grass = new THREE.Mesh(grassGeo, grassMat);
grass.rotation.x = -Math.PI / 2;
grass.receiveShadow = true;
scene.add(grass);

// 十字道路材質
const roadMat = new THREE.MeshStandardMaterial({ color: 0x4b5563, roughness: 0.85 });

// 南北向道路
const roadNS = new THREE.Mesh(new THREE.PlaneGeometry(4.5, 40), roadMat);
roadNS.rotation.x = -Math.PI / 2;
roadNS.position.y = 0.02;
roadNS.receiveShadow = true;
scene.add(roadNS);

// 東西向道路
const roadEW = new THREE.Mesh(new THREE.PlaneGeometry(40, 4.5), roadMat);
roadEW.rotation.x = -Math.PI / 2;
roadEW.position.y = 0.02;
roadEW.receiveShadow = true;
scene.add(roadEW);

// 道路中央白色虛線裝飾
const lineMat = new THREE.MeshBasicMaterial({ color: 0xf8fafc });
for (let i = -16; i <= 16; i += 4) {
  if (Math.abs(i) < 3) continue; // 十字路口中央不畫線
  const dashNS = new THREE.Mesh(new THREE.PlaneGeometry(0.18, 1.8), lineMat);
  dashNS.rotation.x = -Math.PI / 2;
  dashNS.position.set(0, 0.03, i);
  scene.add(dashNS);

  const dashEW = new THREE.Mesh(new THREE.PlaneGeometry(1.8, 0.18), lineMat);
  dashEW.rotation.x = -Math.PI / 2;
  dashEW.position.set(i, 0.03, 0);
  scene.add(dashEW);
}

// 儲存所有不可穿過的碰撞盒（房子與電玩店）
const colliders = [];

// 輔助函式：建立房子碰撞盒
function addCollider(x, z, width, depth) {
  colliders.push({
    minX: x - width / 2,
    maxX: x + width / 2,
    minZ: z - depth / 2,
    maxZ: z + depth / 2
  });
}

// ==========================================
// 4. 建立 4 棟一般房子（方塊 + 四角錐屋頂）
// ==========================================
function createHouse(x, z, wallColor, roofColor, rotY = 0) {
  const house = new THREE.Group();
  house.position.set(x, 0, z);
  house.rotation.y = rotY;

  const w = 4.6, h = 3.2, depth = 4.2;

  // 房子主體
  const body = new THREE.Mesh(
    new THREE.BoxGeometry(w, h, depth),
    new THREE.MeshStandardMaterial({ color: wallColor, roughness: 0.75 })
  );
  body.position.y = h / 2;
  body.castShadow = true;
  body.receiveShadow = true;
  house.add(body);

  // 四角錐屋頂（ConeGeometry 的徑向分段設為 4 就是四角錐）
  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(3.8, 2.2, 4),
    new THREE.MeshStandardMaterial({ color: roofColor, roughness: 0.7 })
  );
  roof.position.y = h + 1.1;
  roof.rotation.y = Math.PI / 4; // 轉 45 度對齊牆面
  roof.castShadow = true;
  house.add(roof);

  // 小門裝飾
  const door = new THREE.Mesh(
    new THREE.BoxGeometry(1.1, 1.8, 0.1),
    new THREE.MeshStandardMaterial({ color: 0x6b3e26 })
  );
  door.position.set(0, 0.9, depth / 2 + 0.05);
  house.add(door);

  // 窗戶裝飾
  const winMat = new THREE.MeshStandardMaterial({ color: 0xbae6fd, roughness: 0.2 });
  const win = new THREE.Mesh(new THREE.BoxGeometry(0.9, 0.9, 0.1), winMat);
  win.position.set(-1.3, 1.8, depth / 2 + 0.05);
  house.add(win);

  scene.add(house);
  addCollider(x, z, w, depth);
}

// 擺放 4 棟顏色不同的房子在小鎮三個角落
createHouse(-11, -10, 0xfef3c7, 0xd97706, 0);          // 鵝黃牆＋橘屋頂（左上）
createHouse(-11, 10,  0xdbeafe, 0x2563eb, Math.PI);    // 淺藍牆＋藍屋頂（左下）
createHouse(11,  10,  0xfce7f3, 0xdb2777, Math.PI);    // 粉紅牆＋桃屋頂（右下）
createHouse(-11, 3.8, 0xdcfce7, 0x16a34a, Math.PI / 2);// 淺綠牆＋綠屋頂（中左）

// ==========================================
// 5. 建立「電玩店」（深紫色大房子 + 霓虹招牌 + 可開關的門）
// ==========================================
const ARCADE_POS = new THREE.Vector3(10.5, 0, -9.5);
const ARCADE_W = 6.8;
const ARCADE_H = 4.8;
const ARCADE_D = 5.6;

const arcade = new THREE.Group();
arcade.position.copy(ARCADE_POS);
scene.add(arcade);

// 電玩店主體（深紫色）
const arcadeBody = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W, ARCADE_H, ARCADE_D),
  new THREE.MeshStandardMaterial({ color: 0x3b1764, roughness: 0.5 })
);
arcadeBody.position.y = ARCADE_H / 2;
arcadeBody.castShadow = true;
arcadeBody.receiveShadow = true;
arcade.add(arcadeBody);

// 屋頂裝飾邊框（霓虹粉紅）
const trim = new THREE.Mesh(
  new THREE.BoxGeometry(ARCADE_W + 0.3, 0.35, ARCADE_D + 0.3),
  new THREE.MeshStandardMaterial({
    color: 0xff2e93,
    emissive: 0xff2e93,
    emissiveIntensity: 0.45
  })
);
trim.position.y = ARCADE_H + 0.175;
arcade.add(trim);

// 使用 CanvasTexture 製作屋頂招牌「GAME 電玩店」（霓虹粉紅字）
function createArcadeSignTexture() {
  const canvas = document.createElement('canvas');
  canvas.width = 512;
  canvas.height = 160;
  const ctx = canvas.getContext('2d');

  // 深色招牌底板
  ctx.fillStyle = '#140826';
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // 外框霓虹線
  ctx.strokeStyle = '#ff2e93';
  ctx.lineWidth = 10;
  ctx.strokeRect(10, 10, canvas.width - 20, canvas.height - 20);

  // 霓虹粉紅文字
  ctx.font = 'bold 64px sans-serif';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.shadowColor = '#ff2e93';
  ctx.shadowBlur = 22;
  ctx.fillStyle = '#ff77cc';
  ctx.fillText('GAME 電玩店', canvas.width / 2, canvas.height / 2 + 2);

  return new THREE.CanvasTexture(canvas);
}

const signTex = createArcadeSignTexture();
const signBoard = new THREE.Mesh(
  new THREE.BoxGeometry(5.6, 1.8, 0.3),
  [
    new THREE.MeshStandardMaterial({ color: 0x220c3d }),
    new THREE.MeshStandardMaterial({ color: 0x220c3d }),
    new THREE.MeshStandardMaterial({ color: 0x220c3d }),
    new THREE.MeshStandardMaterial({ color: 0x220c3d }),
    new THREE.MeshBasicMaterial({ map: signTex }), // 正面招牌
    new THREE.MeshBasicMaterial({ map: signTex })  // 背面招牌
  ]
);
signBoard.position.set(0, ARCADE_H + 1.25, ARCADE_D / 2 - 0.3);
arcade.add(signBoard);

// 門洞黑底（門打開後看起來是深色店內入口）
const DOOR_W = 1.6;
const DOOR_H = 2.6;
const doorInside = new THREE.Mesh(
  new THREE.PlaneGeometry(DOOR_W, DOOR_H),
  new THREE.MeshBasicMaterial({ color: 0x05020a })
);
doorInside.position.set(0, DOOR_H / 2, ARCADE_D / 2 + 0.02);
arcade.add(doorInside);

// 門框
const doorFrameMat = new THREE.MeshStandardMaterial({ color: 0xffd166, roughness: 0.4 });
const frameTop = new THREE.Mesh(new THREE.BoxGeometry(DOOR_W + 0.3, 0.2, 0.25), doorFrameMat);
frameTop.position.set(0, DOOR_H + 0.1, ARCADE_D / 2 + 0.08);
arcade.add(frameTop);

// 門的旋轉軸心（樞紐放在門的左邊，這樣轉動時門會繞著門邊真實打開）
const doorPivot = new THREE.Group();
doorPivot.position.set(-DOOR_W / 2, 0, ARCADE_D / 2 + 0.06);
arcade.add(doorPivot);

// 實際的門板（往右偏移門寬的一半，讓左邊貼齊樞紐）
const doorMesh = new THREE.Mesh(
  new THREE.BoxGeometry(DOOR_W, DOOR_H, 0.14),
  new THREE.MeshStandardMaterial({ color: 0x7e22ce, roughness: 0.4, metalness: 0.2 })
);
doorMesh.position.set(DOOR_W / 2, DOOR_H / 2, 0);
doorMesh.castShadow = true;
doorPivot.add(doorMesh);

// 門把
const knob = new THREE.Mesh(
  new THREE.SphereGeometry(0.1, 12, 12),
  new THREE.MeshStandardMaterial({ color: 0xffde59, metalness: 0.6, roughness: 0.3 })
);
knob.position.set(DOOR_W - 0.28, 1.2, 0.12);
doorMesh.add(knob);

// 電玩店門口前的發光感應地墊
const mat = new THREE.Mesh(
  new THREE.PlaneGeometry(2.2, 1.2),
  new THREE.MeshBasicMaterial({ color: 0xff2e93, transparent: true, opacity: 0.45 })
);
mat.rotation.x = -Math.PI / 2;
mat.position.set(0, 0.04, ARCADE_D / 2 + 0.8);
arcade.add(mat);

// 加入電玩店碰撞盒
addCollider(ARCADE_POS.x, ARCADE_POS.z, ARCADE_W, ARCADE_D);

// 計算電玩店門口的「世界座標」（用來判斷主角是否走到 2 公尺內，以及進出店動畫）
const DOOR_FRONT_WORLD = new THREE.Vector3(
  ARCADE_POS.x,
  0,
  ARCADE_POS.z + ARCADE_D / 2 + 1.0
);
const DOOR_INSIDE_WORLD = new THREE.Vector3(
  ARCADE_POS.x,
  0,
  ARCADE_POS.z + ARCADE_D / 2 - 0.8
);

// ==========================================
// 6. 建立 8 棵樹
// ==========================================
function createTree(x, z) {
  const tree = new THREE.Group();
  tree.position.set(x, 0, z);

  // 樹幹
  const trunk = new THREE.Mesh(
    new THREE.CylinderGeometry(0.28, 0.38, 1.6, 8),
    new THREE.MeshStandardMaterial({ color: 0x7c4a2d, roughness: 0.9 })
  );
  trunk.position.y = 0.8;
  trunk.castShadow = true;
  tree.add(trunk);

  // 樹冠（圓錐）
  const foliage = new THREE.Mesh(
    new THREE.ConeGeometry(1.4, 2.8, 8),
    new THREE.MeshStandardMaterial({ color: 0x228b22, roughness: 0.8 })
  );
  foliage.position.y = 2.8;
  foliage.castShadow = true;
  tree.add(foliage);

  scene.add(tree);
}

const treePositions = [
  [-4.5, -5.5], [-4.5, -14.5], [-16, -4],
  [-4.5, 6],    [-16, 15.5],
  [4.5, 6],     [16, 4.5],     [16.5, -15]
];
treePositions.forEach(([tx, tz]) => createTree(tx, tz));

// ==========================================
// 7. 建立主角（方塊身體、球形頭、圓柱手腳、紅色帽子）
// ==========================================
const hero = new THREE.Group();
hero.position.set(0, 0, 8); // 出生在南方道路上
hero.rotation.y = Math.PI;  // 面向北方（小鎮中央）
scene.add(hero);

const skinMat = new THREE.MeshStandardMaterial({ color: 0xffd2b3 });
const shirtMat = new THREE.MeshStandardMaterial({ color: 0x2563eb });
const pantsMat = new THREE.MeshStandardMaterial({ color: 0x1e293b });
const hatMat = new THREE.MeshStandardMaterial({ color: 0xef4444 });

// 身體（方塊）
const torso = new THREE.Mesh(new THREE.BoxGeometry(0.66, 0.8, 0.4), shirtMat);
torso.position.y = 1.1;
torso.castShadow = true;
hero.add(torso);

// 頭部（球體）
const head = new THREE.Mesh(new THREE.SphereGeometry(0.34, 16, 16), skinMat);
head.position.y = 1.82;
head.castShadow = true;
hero.add(head);

// 紅色帽子（圓頂＋帽簷）
const capCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.35, 0.24, 16), hatMat);
capCrown.position.y = 2.08;
hero.add(capCrown);

const capBrim = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.06, 0.32), hatMat);
capBrim.position.set(0, 1.98, 0.26);
hero.add(capBrim);

// 眼睛（讓正面方向清楚辨識）
const eyeMat = new THREE.MeshBasicMaterial({ color: 0x111111 });
const leftEye = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
leftEye.position.set(-0.12, 1.85, 0.3);
hero.add(leftEye);
const rightEye = new THREE.Mesh(new THREE.SphereGeometry(0.05, 8, 8), eyeMat);
rightEye.position.set(0.12, 1.85, 0.3);
hero.add(rightEye);

// 手臂（圓柱）— 用 Group 當肩膀樞紐方便擺動
function createArm(sideX) {
  const pivot = new THREE.Group();
  pivot.position.set(sideX, 1.42, 0);
  const mesh = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 0.68, 10), shirtMat);
  mesh.position.y = -0.32;
  mesh.castShadow = true;
  pivot.add(mesh);
  hero.add(pivot);
  return pivot;
}
const leftArm = createArm(-0.46);
const rightArm = createArm(0.46);

// 雙腿（圓柱）— 用 Group 當髖部樞紐方便擺動
function createLeg(sideX) {
  const pivot = new THREE.Group();
  pivot.position.set(sideX, 0.72, 0);
  const mesh = new THREE.Mesh(new THREE.CylinderGeometry(0.12, 0.11, 0.72, 10), pantsMat);
  mesh.position.y = -0.36;
  mesh.castShadow = true;
  pivot.add(mesh);
  hero.add(pivot);
  return pivot;
}
const leftLeg = createLeg(-0.18);
const rightLeg = createLeg(0.18);

// ==========================================
// 8. 新增移動的小動物（小貓、小兔、小狗在小鎮巡邏）
// ==========================================
const animals = [];

// 建立四腳小動物（bodyColor: 毛色, earType: 'pointy'|'long'|'floppy'）
function createAnimal(bodyColor, earType, waypoints, speed, hopHeight = 0) {
  const group = new THREE.Group();
  const bodyMat = new THREE.MeshStandardMaterial({ color: bodyColor, roughness: 0.75 });
  const darkMat = new THREE.MeshBasicMaterial({ color: 0x1e293b });

  // 身體
  const body = new THREE.Mesh(new THREE.BoxGeometry(0.55, 0.36, 0.8), bodyMat);
  body.position.y = 0.38;
  body.castShadow = true;
  group.add(body);

  // 頭部
  const head = new THREE.Mesh(new THREE.SphereGeometry(0.24, 12, 12), bodyMat);
  head.position.set(0, 0.62, 0.42);
  head.castShadow = true;
  group.add(head);

  // 眼睛
  const eyeL = new THREE.Mesh(new THREE.SphereGeometry(0.04, 8, 8), darkMat);
  eyeL.position.set(-0.09, 0.67, 0.61);
  const eyeR = new THREE.Mesh(new THREE.SphereGeometry(0.04, 8, 8), darkMat);
  eyeR.position.set(0.09, 0.67, 0.61);
  group.add(eyeL, eyeR);

  // 鼻子
  const nose = new THREE.Mesh(
    new THREE.SphereGeometry(0.045, 8, 8),
    new THREE.MeshBasicMaterial({ color: 0xff7799 })
  );
  nose.position.set(0, 0.6, 0.65);
  group.add(nose);

  // 耳朵造型
  if (earType === 'pointy') {
    // 小貓尖耳
    const earGeo = new THREE.ConeGeometry(0.08, 0.2, 4);
    const earL = new THREE.Mesh(earGeo, bodyMat);
    earL.position.set(-0.14, 0.84, 0.4);
    const earR = new THREE.Mesh(earGeo, bodyMat);
    earR.position.set(0.14, 0.84, 0.4);
    group.add(earL, earR);
  } else if (earType === 'long') {
    // 小兔長耳
    const earGeo = new THREE.BoxGeometry(0.09, 0.42, 0.08);
    const earL = new THREE.Mesh(earGeo, bodyMat);
    earL.position.set(-0.1, 0.96, 0.36);
    earL.rotation.z = 0.12;
    const earR = new THREE.Mesh(earGeo, bodyMat);
    earR.position.set(0.1, 0.96, 0.36);
    earR.rotation.z = -0.12;
    group.add(earL, earR);
  } else {
    // 小狗垂耳
    const earGeo = new THREE.BoxGeometry(0.1, 0.24, 0.16);
    const earL = new THREE.Mesh(earGeo, new THREE.MeshStandardMaterial({ color: 0x7c4a2d }));
    earL.position.set(-0.24, 0.56, 0.38);
    const earR = new THREE.Mesh(earGeo, new THREE.MeshStandardMaterial({ color: 0x7c4a2d }));
    earR.position.set(0.24, 0.56, 0.38);
    group.add(earL, earR);
  }

  // 尾巴
  const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.04, 0.06, 0.35, 8), bodyMat);
  tail.position.set(0, 0.52, -0.45);
  tail.rotation.x = -0.6;
  group.add(tail);

  // 四條短腿
  const legs = [];
  const legGeo = new THREE.CylinderGeometry(0.065, 0.055, 0.28, 8);
  const legCoords = [
    [-0.17, 0.14, 0.24],
    [0.17, 0.14, 0.24],
    [-0.17, 0.14, -0.24],
    [0.17, 0.14, -0.24]
  ];
  legCoords.forEach(([lx, ly, lz]) => {
    const leg = new THREE.Mesh(legGeo, bodyMat);
    leg.position.set(lx, ly, lz);
    leg.castShadow = true;
    group.add(leg);
    legs.push(leg);
  });

  group.position.copy(waypoints[0]);
  scene.add(group);

  animals.push({
    group,
    legs,
    tail,
    waypoints,
    targetIndex: 1,
    speed,
    hopHeight,
    phase: Math.random() * Math.PI * 2
  });
}

// 1. 橘色小貓：在中央道路與電玩店前散步
createAnimal(
  0xf59e0b,
  'pointy',
  [
    new THREE.Vector3(-2, 0, -2),
    new THREE.Vector3(6, 0, -2),
    new THREE.Vector3(6, 0, 2),
    new THREE.Vector3(-2, 0, 2)
  ],
  2.2,
  0.06
);

// 2. 白色小兔：在左上草地旁蹦蹦跳跳
createAnimal(
  0xf8fafc,
  'long',
  [
    new THREE.Vector3(-6, 0, -4),
    new THREE.Vector3(-6, 0, -14),
    new THREE.Vector3(-1.5, 0, -14),
    new THREE.Vector3(-1.5, 0, -4)
  ],
  2.5,
  0.38
);

// 3. 棕色小狗：在右下街區繞圈跑
createAnimal(
  0xb45309,
  'floppy',
  [
    new THREE.Vector3(3.5, 0, 4.5),
    new THREE.Vector3(14, 0, 4.5),
    new THREE.Vector3(14, 0, 14.5),
    new THREE.Vector3(3.5, 0, 14.5)
  ],
  2.8,
  0.12
);

// 更新所有小動物移動與肢體擺動
function updateAnimals(dt) {
  for (const a of animals) {
    const target = a.waypoints[a.targetIndex];
    const toTarget = new THREE.Vector3().subVectors(target, a.group.position);
    toTarget.y = 0;
    const dist = toTarget.length();

    if (dist < 0.25) {
      a.targetIndex = (a.targetIndex + 1) % a.waypoints.length;
    } else {
      toTarget.normalize();
      a.group.position.x += toTarget.x * a.speed * dt;
      a.group.position.z += toTarget.z * a.speed * dt;
      // 平滑面向前進方向
      const desiredAngle = Math.atan2(toTarget.x, toTarget.z);
      a.group.rotation.y = desiredAngle;
    }

    // 走路擺腿、搖尾巴與跳躍動畫
    a.phase += dt * (a.speed * 4.5);
    const swing = Math.sin(a.phase) * 0.45;
    a.legs[0].rotation.x = swing;
    a.legs[1].rotation.x = -swing;
    a.legs[2].rotation.x = -swing;
    a.legs[3].rotation.x = swing;
    a.tail.rotation.z = Math.sin(a.phase * 1.8) * 0.4;
    a.group.position.y = Math.abs(Math.sin(a.phase)) * a.hopHeight;
  }
}

// ==========================================
// 9. 鍵盤與手機觸控輸入管理
// ==========================================
const keys = {
  ArrowUp: false,
  ArrowDown: false,
  ArrowLeft: false,
  ArrowRight: false,
  KeyW: false,
  KeyS: false,
  KeyA: false,
  KeyD: false
};

// 狀態機：'explore' 自由探索 | 'entering' 進店動畫 | 'in-game' 玩遊戲中 | 'exiting' 出店動畫
let state = 'explore';
let walkCycle = 0;
let doorTargetAngle = 0;
let animTimer = 0;
let exitCelebrated = false; // 判斷離開時是否有過關（過關會跳躍舉手慶祝）

function tryOpenDoor() {
  if (state !== 'explore') return;
  const dist = hero.position.distanceTo(DOOR_FRONT_WORLD);
  if (dist <= 2.2) {
    startEnteringArcade();
  }
}

window.addEventListener('keydown', (e) => {
  if (e.code in keys) {
    keys[e.code] = true;
  }
  if (e.code === 'KeyE') {
    tryOpenDoor();
  }
  // 在遊戲中按 Escape 也可以離開小遊戲走出店門
  if (e.code === 'Escape' && state === 'in-game') {
    startExitingArcade(null, false);
  }
});

window.addEventListener('keyup', (e) => {
  if (e.code in keys) {
    keys[e.code] = false;
  }
});

// 手機觸控按鈕綁定
document.querySelectorAll('.dpad-btn').forEach((btn) => {
  const keyCode = btn.dataset.key;
  const press = (e) => {
    e.preventDefault();
    keys[keyCode] = true;
    btn.classList.add('active');
  };
  const release = (e) => {
    e.preventDefault();
    keys[keyCode] = false;
    btn.classList.remove('active');
  };
  btn.addEventListener('touchstart', press, { passive: false });
  btn.addEventListener('touchend', release, { passive: false });
  btn.addEventListener('touchcancel', release, { passive: false });
  btn.addEventListener('mousedown', press);
  btn.addEventListener('mouseup', release);
  btn.addEventListener('mouseleave', release);
});

actionBtn.addEventListener('touchstart', (e) => {
  e.preventDefault();
  tryOpenDoor();
}, { passive: false });
actionBtn.addEventListener('click', tryOpenDoor);

// 點擊「← 離開電玩店」按鈕時直接關閉遊戲並走出店門
exitGameBtn.addEventListener('click', () => {
  if (state === 'in-game') {
    startExitingArcade(null, false);
  }
});

// ==========================================
// 10. 碰撞檢查：不能穿過房子、也不能走出小鎮
// ==========================================
const HERO_RADIUS = 0.55;

function canMoveTo(x, z) {
  // 邊界檢查（40×40 草地）
  if (Math.abs(x) > TOWN_HALF_SIZE || Math.abs(z) > TOWN_HALF_SIZE) {
    return false;
  }
  // 房子碰撞檢查
  for (const box of colliders) {
    if (
      x + HERO_RADIUS > box.minX &&
      x - HERO_RADIUS < box.maxX &&
      z + HERO_RADIUS > box.minZ &&
      z - HERO_RADIUS < box.maxZ
    ) {
      return false;
    }
  }
  return true;
}

// ==========================================
// 11. 進店、展開全視窗 p5.js 遊戲與出店流程
// ==========================================
function expandGameToFullViewport() {
  // 確保遊戲容器與 iframe 精準貼合目前完整視窗大小（包含行動裝置可視高度）
  const vw = window.innerWidth;
  const vh = window.visualViewport ? window.visualViewport.height : window.innerHeight;
  gameOverlay.style.width = `${vw}px`;
  gameOverlay.style.height = `${vh}px`;
  gameIframe.style.width = '100%';
  gameIframe.style.height = '100%';
}

function startEnteringArcade() {
  state = 'entering';
  promptText.classList.add('hidden');
  clearBanner.classList.add('hidden');
  doorTargetAngle = -Math.PI * 0.65; // 門往外轉開
  animTimer = 0;

  // 清空按鍵狀態，避免進遊戲前卡鍵
  for (const k in keys) keys[k] = false;
}

function showGameIframe() {
  state = 'in-game';
  expandGameToFullViewport();
  gameOverlay.classList.remove('hidden');
  gameIframe.src = 'game/index.html';

  // 載入後再次確保全視窗尺寸並把鍵盤焦點交給遊戲，讓玩家可以直接操作
  gameIframe.onload = () => {
    expandGameToFullViewport();
    gameIframe.focus();
    if (gameIframe.contentWindow) {
      gameIframe.contentWindow.focus();
      gameIframe.contentWindow.dispatchEvent(new Event('resize'));
    }
  };
}

// 監聽來自 p5.js 遊戲的訊息：{ type: "game-cleared", score } 或離開訊息
window.addEventListener('message', (event) => {
  const data = event.data;
  if (!data || !data.type) return;

  if (data.type === 'game-cleared') {
    const score = typeof data.score === 'number' ? data.score : 0;
    startExitingArcade(score, true);
  } else if (data.type === 'game-exit') {
    startExitingArcade(null, false);
  }
});

// 離開遊戲並走出電玩店（cleared 為 true 時會顯示得分橫幅並跳躍慶祝）
function startExitingArcade(score, cleared) {
  // 關閉並重置遊戲 iframe
  gameOverlay.classList.add('hidden');
  gameIframe.src = '';

  exitCelebrated = Boolean(cleared);

  if (exitCelebrated) {
    clearBanner.textContent = `闖關完成！得分 ${score} / 3`;
    clearBanner.classList.remove('hidden');
  } else {
    clearBanner.classList.add('hidden');
  }

  // 把主角放到門內準備走/跑出來
  hero.position.set(DOOR_INSIDE_WORLD.x, 0, DOOR_INSIDE_WORLD.z);
  hero.rotation.y = 0; // 面向南方（門外）
  doorPivot.rotation.y = -Math.PI * 0.65; // 確保門是開著的
  doorTargetAngle = -Math.PI * 0.65;

  // 淡出黑幕
  fadeOverlay.classList.remove('active');

  state = 'exiting';
  animTimer = 0;
}

// ==========================================
// 12. 主迴圈（每幀更新角色、小動物、門、動畫與相機）
// ==========================================
const clock = new THREE.Clock();
const camTargetPos = new THREE.Vector3();
const lookAtPos = new THREE.Vector3();

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.05);

  // 更新移動中的小動物
  updateAnimals(dt);

  // 平滑更新門的開關角度
  doorPivot.rotation.y += (doorTargetAngle - doorPivot.rotation.y) * Math.min(1, dt * 6);

  if (state === 'explore') {
    // 取得輸入
    const forward = keys.ArrowUp || keys.KeyW;
    const backward = keys.ArrowDown || keys.KeyS;
    const turnLeft = keys.ArrowLeft || keys.KeyA;
    const turnRight = keys.ArrowRight || keys.KeyD;

    const turnSpeed = 2.6;
    const moveSpeed = 6.2;

    if (turnLeft) hero.rotation.y += turnSpeed * dt;
    if (turnRight) hero.rotation.y -= turnSpeed * dt;

    let moving = false;
    if (forward || backward) {
      const dir = forward ? 1 : -1;
      const dx = Math.sin(hero.rotation.y) * moveSpeed * dir * dt;
      const dz = Math.cos(hero.rotation.y) * moveSpeed * dir * dt;

      const nextX = hero.position.x + dx;
      const nextZ = hero.position.z + dz;

      // 分軸判斷碰撞，讓主角擦到牆壁時可以順滑停住
      if (canMoveTo(nextX, hero.position.z)) {
        hero.position.x = nextX;
        moving = true;
      }
      if (canMoveTo(hero.position.x, nextZ)) {
        hero.position.z = nextZ;
        moving = true;
      }
    }

    // 走路手腳擺動動畫
    if (moving) {
      walkCycle += dt * 11;
      const swing = Math.sin(walkCycle) * 0.6;
      leftArm.rotation.x = swing;
      rightArm.rotation.x = -swing;
      leftLeg.rotation.x = -swing;
      rightLeg.rotation.x = swing;
    } else {
      leftArm.rotation.x *= 0.85;
      rightArm.rotation.x *= 0.85;
      leftLeg.rotation.x *= 0.85;
      rightLeg.rotation.x *= 0.85;
    }
    hero.position.y = 0;

    // 靠近電玩店門口 2 公尺內顯示「按 E 開門」
    const distToDoor = hero.position.distanceTo(DOOR_FRONT_WORLD);
    if (distToDoor <= 2.2) {
      promptText.classList.remove('hidden');
    } else {
      promptText.classList.add('hidden');
    }
  } else if (state === 'entering') {
    animTimer += dt;

    // 第 0~0.5 秒：等門打開並轉身面對門
    if (animTimer < 0.5) {
      hero.rotation.y = Math.PI;
    } else if (animTimer < 1.35) {
      // 第 0.5~1.35 秒：主角走進門裡
      hero.position.lerp(DOOR_INSIDE_WORLD, dt * 3.5);
      walkCycle += dt * 12;
      const swing = Math.sin(walkCycle) * 0.6;
      leftArm.rotation.x = swing;
      rightArm.rotation.x = -swing;
      leftLeg.rotation.x = -swing;
      rightLeg.rotation.x = swing;
    }

    // 第 1.0 秒開始畫面淡黑
    if (animTimer >= 1.0 && !fadeOverlay.classList.contains('active')) {
      fadeOverlay.classList.add('active');
    }

    // 第 1.55 秒展開全視窗並顯示 game/index.html
    if (animTimer >= 1.55) {
      showGameIframe();
    }
  } else if (state === 'exiting') {
    animTimer += dt;

    if (animTimer < 0.9) {
      // 主角從門裡往外走/跑
      hero.position.lerp(DOOR_FRONT_WORLD, dt * 4);
      walkCycle += dt * 14;
      const swing = Math.sin(walkCycle) * 0.7;
      leftArm.rotation.x = swing;
      rightArm.rotation.x = -swing;
      leftLeg.rotation.x = -swing;
      rightLeg.rotation.x = swing;
    } else if (exitCelebrated && animTimer < 1.6) {
      // 有過關才跳一下並高舉雙手慶祝
      const jumpT = (animTimer - 0.9) / 0.7;
      hero.position.y = Math.sin(jumpT * Math.PI) * 1.25;
      leftArm.rotation.x = -Math.PI * 0.85;
      rightArm.rotation.x = -Math.PI * 0.85;
      leftLeg.rotation.x = 0;
      rightLeg.rotation.x = 0;
    } else {
      // 結束出門動作：關門並恢復自由探索
      hero.position.y = 0;
      leftArm.rotation.x = 0;
      rightArm.rotation.x = 0;
      leftLeg.rotation.x = 0;
      rightLeg.rotation.x = 0;
      doorTargetAngle = 0;
      state = 'explore';
    }
  }

  // 第三人稱相機平滑跟隨在主角後上方
  const camOffsetBack = 7.5;
  const camOffsetUp = 4.6;
  camTargetPos.set(
    hero.position.x - Math.sin(hero.rotation.y) * camOffsetBack,
    hero.position.y + camOffsetUp,
    hero.position.z - Math.cos(hero.rotation.y) * camOffsetBack
  );
  camera.position.lerp(camTargetPos, Math.min(1, dt * 6));

  lookAtPos.set(hero.position.x, hero.position.y + 1.4, hero.position.z);
  camera.lookAt(lookAtPos);

  renderer.render(scene, camera);
}

animate();

// 視窗大小改變時自動調整畫面比例與全視窗遊戲容器
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  if (!gameOverlay.classList.contains('hidden')) {
    expandGameToFullViewport();
  }
});
```
:::
:::info
**style.css**
```css=
/* 全螢幕重置：去掉邊距並防止手機雙擊縮放與捲動 */
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-user-select: none;
  user-select: none;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background-color: #87ceeb;
  font-family: system-ui, -apple-system, "Microsoft JhengHei", "PingFang TC", sans-serif;
  touch-action: none;
}

/* 隱藏元件共用樣式 */
.hidden {
  display: none !important;
}

/* 讓 Three.js 產生的畫布鋪滿整個視窗 */
canvas {
  display: block;
  width: 100%;
  height: 100%;
}

/* 過關橫幅：固定在畫面上方中央 */
#clear-banner {
  position: fixed;
  top: 24px;
  left: 50%;
  transform: translateX(-50%);
  padding: 14px 28px;
  background: linear-gradient(135deg, #ff2e93, #7c3aed);
  color: #ffffff;
  font-size: 22px;
  font-weight: bold;
  letter-spacing: 1px;
  border-radius: 999px;
  border: 2px solid #ffe4f2;
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.35);
  z-index: 20;
  pointer-events: none;
  white-space: nowrap;
}

/* 提示文字：電腦版在畫面下方中央 */
#prompt-text {
  position: fixed;
  bottom: 36px;
  left: 50%;
  transform: translateX(-50%);
  padding: 12px 24px;
  background: rgba(20, 20, 35, 0.85);
  color: #ffde59;
  font-size: 18px;
  font-weight: bold;
  border-radius: 12px;
  border: 2px solid #ff66c4;
  box-shadow: 0 4px 14px rgba(0, 0, 0, 0.4);
  z-index: 15;
  pointer-events: none;
  white-space: nowrap;
}

/* 黑色轉場遮罩 */
#fade-overlay {
  position: fixed;
  inset: 0;
  width: 100vw;
  height: 100dvh;
  background-color: #000000;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.45s ease;
  z-index: 30;
}

#fade-overlay.active {
  opacity: 1;
}

/* 全視窗 p5.js 遊戲覆蓋層：展開至整個瀏覽器可視視窗（含手機動態網址列高度） */
#game-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100dvh;
  min-width: 100vw;
  min-height: 100dvh;
  margin: 0;
  padding: 0;
  background-color: #000000;
  overflow: hidden;
  z-index: 40;
}

/* 離開電玩店按鈕：浮在遊戲左上角 */
#exit-game-btn {
  position: fixed;
  top: 14px;
  left: 14px;
  z-index: 50;
  padding: 10px 18px;
  border-radius: 999px;
  border: 2px solid #ffe4f2;
  background: rgba(20, 10, 38, 0.85);
  color: #ffffff;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.35);
}

#exit-game-btn:hover {
  background: rgba(255, 46, 147, 0.9);
}

#exit-game-btn:active {
  transform: scale(0.95);
}

/* 確保 iframe 完全撐滿全視窗容器且無捲動條 */
#game-iframe {
  position: relative;
  width: 100%;
  height: 100%;
  min-width: 100%;
  min-height: 100%;
  border: none;
  display: block;
  overflow: hidden;
}

/* 手機觸控按鈕容器：預設在桌機隱藏 */
#touch-controls {
  display: none;
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 18;
}

/* 左下角十字方向鍵 */
#dpad {
  position: fixed;
  left: 20px;
  bottom: 24px;
  width: 156px;
  height: 156px;
  pointer-events: auto;
}

.dpad-btn {
  position: absolute;
  width: 50px;
  height: 50px;
  border-radius: 12px;
  border: 2px solid rgba(255, 255, 255, 0.7);
  background: rgba(25, 25, 45, 0.65);
  color: #ffffff;
  font-size: 22px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.dpad-btn:active,
.dpad-btn.active {
  background: rgba(255, 102, 196, 0.85);
}

.dpad-btn.up    { top: 0; left: 53px; }
.dpad-btn.down  { bottom: 0; left: 53px; }
.dpad-btn.left  { top: 53px; left: 0; }
.dpad-btn.right { top: 53px; right: 0; }

/* 右下角圓形 E 按鈕 */
#action-btn {
  position: fixed;
  right: 26px;
  bottom: 42px;
  width: 76px;
  height: 76px;
  border-radius: 50%;
  border: 3px solid #ffe4f2;
  background: rgba(255, 46, 147, 0.8);
  color: #ffffff;
  font-size: 28px;
  font-weight: bold;
  pointer-events: auto;
  cursor: pointer;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.35);
}

#action-btn:active {
  transform: scale(0.94);
  background: rgba(255, 46, 147, 1);
}

/* 手機模式或窄螢幕（例如 F12 切換手機）時：
   1. 顯示觸控按鈕
   2. 提示文字改放在畫面上方，避免被按鈕擋住 */
@media (max-width: 768px), (hover: none) and (pointer: coarse) {
  #touch-controls {
    display: block;
  }

  #prompt-text {
    top: 20px;
    bottom: auto;
    font-size: 16px;
    padding: 10px 20px;
  }

  #clear-banner {
    top: 72px;
    font-size: 18px;
    padding: 10px 22px;
  }

  #exit-game-btn {
    top: 10px;
    left: 10px;
    font-size: 14px;
    padding: 8px 14px;
  }
}
```
:::
::::

![貼圖_1]()

---


## 作業檢核清單

> 完成 7 / 8 項（打包時間：2026/12/17 15:26:24）

- [x] 有詢問 AI 的筆記紀錄（1 段）
- [x] 驗收條件全部通過（5 / 5）
- [ ] 筆記有網頁截圖（0 張）
- [x] 反思三題都寫了（3 / 3）
- [x] GitHub Pages 網址打得開，電腦和手機都能玩　*自行勾選*
- [x] 程式每一段都有中文註解　*自行勾選*
- [x] 筆記裡有每一次詢問 AI 的提示和截圖　*自行勾選*
- [x] 繳交資料夾已上傳到學校作業區　*自行勾選*
