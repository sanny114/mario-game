# ファミコン風マリオゲーム 機能拡張 実装計画

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 既存の1画面マリオ風ゲームに、敵2種・3ワールド構成（表/地下/雲）・コイン・隠しブロックと蔦・ゲームオーバー・タッチコントローラーを追加する。

**Architecture:** ワールド切替方式。全ワールドを `createWorlds()` が返すデータオブジェクトとして定義し、`switchWorld()` が0.4秒フェードで切替える。ゲーム全体は `gameState`（playing/pipe/transition/gameover）で制御。入力はキーボード・タッチとも `keys{}` フラグに合流させる。

**Tech Stack:** 素のHTML/JavaScript/Canvas 2D（外部ライブラリなし）。検証はローカルHTTPサーバー + Playwright MCPブラウザ。

**Spec:** `mario-game/docs/superpowers/specs/2026-07-02-mario-game-expansion-design.md`

## Global Constraints

- 単一HTMLファイル `mario-game/mario-game.html` + 画像 `sprite-sheet-transparent.png` で完結（外部JS/CSSファイル禁止）
- ワールド座標は 256×240、`RENDER_SCALE = 3` で 768×720 キャンバスに描画（既存踏襲）
- プレイヤー当たり判定は常に 32×32（big時も変えない。描画のみ38pxに拡大）
- 敵・コイン・蔦・雲の絵はコード内 fillRect ドット絵（スプライトシートに敵絵がないため）
- コードコメントは書かない（ユーザーのCLAUDE.md方針）
- コミットメッセージ末尾に `Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>` を付ける
- 検証サーバー: `cd mario-game && python -m http.server 8740`、URL: `http://localhost:8740/mario-game.html`
- Playwright MCPツール（browser_navigate / browser_evaluate / browser_take_screenshot / browser_resize）で検証する。利用できない場合は中断して報告する

## 共通インターフェース（全タスク前提）

Task 1 で導入し、以降の全タスクが依存するグローバル:

```
gameState: 'playing'|'pipe'|'transition'|'gameover'
coinCount: number
playerPower: 'small'|'big'
invincibleTimer: number（秒。>0で点滅無敵）
worlds: createWorlds()の戻り値
currentWorldId: 'overworld'|'underground'|'sky'
world: worlds[currentWorldId]（参照キャッシュ）
enemies: Array（ワールド入場時にspawnEnemies()で再生成）
coinPops: Array<{x,y,t}>（ブロックから飛び出すコイン演出）
resetGame(): void（全初期化）
switchWorld(destId, destSpawn): void（フェード遷移）
damagePlayer(): void（big→small+無敵1.5s / small→gameover）
spawnEnemies(): void（world.enemySpawnsからenemies再生成）
getSolids(): Array<{x,y,w,h}>（足場一覧 = solids + pipes + 出現済みblocks）
```

ワールド定義の形:

```
{
  bg: '#5c94fc',
  floor: 'ground'|'brick'|'none',
  groundTop: 208,
  solids: [{x,y,w,h}],
  pipes: [{x,y,w,h,dest,destSpawn:{x,y}}],
  blocks: [{x,y,w:16,h:16,content:'coin'|'mushroom'|'vine',revealed:true|false,used:false,bumpTimer:0}],
  coins: [{x,y,taken:false}],
  enemySpawns: [{type:'walker',x,y,minX,maxX}|{type:'spiker',x,homeY}],
  vine: {x:160,baseY:140,growing:false,progress:0}|null,
  spawn: {x,y}
}
```

---

### Task 1: ワールドデータ構造への基盤リファクタリング

**Files:**
- Modify: `mario-game/mario-game.html`（JS部全体の構造変更）

**Interfaces:**
- Consumes: 既存の `player`, `keys`, `update(dt)`, `render()`, `landOnPlatforms()`, `hitBlocksFromBelow()`, `updateMushrooms()`, `drawGround()`, `drawPipe()`, `drawBlock()`, `drawMushroom()`
- Produces: 「共通インターフェース」節の全グローバル（ただし `worlds` は overworld のみ、`switchWorld` はフェード枠のみで遷移先なし）、HUD描画、GAME OVER画面とEnter再開

- [ ] **Step 1: gitリポジトリを初期化する**

```bash
cd mario-game
git init
git add mario-game.html sprite-sheet-transparent.png sprite-sheet-chromakey.png docs/
git commit -m "chore: 既存のマリオ風ゲームとスプライト素材・設計書を初期コミット

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

Expected: `Initialized empty Git repository`、コミット成功。

- [ ] **Step 2: ワールド定義とグローバル状態を導入する**

`mario-game.html` の `const GROUND_TOP = 208;` から `const mushrooms = [];` までのブロック（groundPlat/pipePlat/blocks/platforms/mushrooms定義）を以下に置き換える:

```js
const GROUND_TOP = 208;

function createWorlds() {
  return {
    overworld: {
      bg: '#5c94fc',
      floor: 'ground',
      groundTop: 208,
      solids: [{ x: 0, y: 208, w: 256, h: 32 }],
      pipes: [{ x: 200, y: 160, w: 32, h: 48, dest: 'underground', destSpawn: { x: 16, y: 0 } }],
      blocks: [
        { x: 80, y: 140, w: 16, h: 16, content: 'mushroom', revealed: true, used: false, bumpTimer: 0 },
        { x: 96, y: 140, w: 16, h: 16, content: 'mushroom', revealed: true, used: false, bumpTimer: 0 },
        { x: 112, y: 140, w: 16, h: 16, content: 'mushroom', revealed: true, used: false, bumpTimer: 0 }
      ],
      coins: [],
      enemySpawns: [],
      vine: { x: 160, baseY: 140, growing: false, progress: 0 },
      spawn: { x: 40, y: 176 }
    }
  };
}

let gameState = 'playing';
let coinCount = 0;
let playerPower = 'small';
let invincibleTimer = 0;
let worlds = createWorlds();
let currentWorldId = 'overworld';
let world = worlds.overworld;
let enemies = [];
let coinPops = [];
let mushrooms = [];
let transition = null;
let pipeAnim = null;

function getSolids() {
  return [...world.solids, ...world.pipes, ...world.blocks.filter((b) => b.revealed)];
}

function spawnEnemies() {
  enemies = [];
}

function switchWorld(destId, destSpawn) {
  gameState = 'transition';
  transition = {
    t: 0,
    dur: 0.4,
    midFired: false,
    onMid: () => {
      currentWorldId = destId;
      world = worlds[destId];
      player.x = destSpawn.x;
      player.y = destSpawn.y;
      player.vx = 0;
      player.vy = 0;
      player.onGround = false;
      player.climbing = false;
      mushrooms = [];
      coinPops = [];
      spawnEnemies();
    }
  };
}

function resetGame() {
  worlds = createWorlds();
  currentWorldId = 'overworld';
  world = worlds.overworld;
  coinCount = 0;
  playerPower = 'small';
  invincibleTimer = 0;
  mushrooms = [];
  coinPops = [];
  transition = null;
  pipeAnim = null;
  player.x = world.spawn.x;
  player.y = world.spawn.y;
  player.vx = 0;
  player.vy = 0;
  player.onGround = true;
  player.facing = 1;
  player.crouching = false;
  player.climbing = false;
  spawnEnemies();
  gameState = 'playing';
}

function damagePlayer() {
  if (invincibleTimer > 0 || powerupTimer > 0) return;
  if (playerPower === 'big') {
    playerPower = 'small';
    invincibleTimer = 1.5;
  } else {
    gameState = 'gameover';
  }
}
```

- [ ] **Step 3: 既存関数をワールド参照に書き換える**

以下の既存関数を修正する:

`landOnPlatforms` 内の `for (const plat of platforms)` → `for (const plat of getSolids())`。

`hitBlocksFromBelow` 内の `for (const block of blocks)` → `for (const block of world.blocks)`。同関数の `spawnMushroom(block);` 行を次に置き換え:

```js
      if (block.content === 'mushroom') {
        spawnMushroom(block);
      } else if (block.content === 'coin') {
        coinCount++;
        coinPops.push({ x: block.x + 3, y: block.y - 10, t: 0 });
      } else if (block.content === 'vine') {
        world.vine.growing = true;
      }
```

`updateMushrooms` 内の `for (const plat of [pipePlat, ...blocks])` → `for (const plat of [...world.pipes, ...world.blocks.filter((b) => b.revealed)])`。

`update(dt)` 冒頭の `for (const block of blocks)` → `for (const block of world.blocks)`。

`drawGround()` 内の `GROUND_TOP` 参照2箇所 → `world.groundTop`。

- [ ] **Step 4: update をステートマシン化する**

`update(dt)` の先頭（最初の `for (const block of world.blocks)` ループの前）に挿入:

```js
  if (gameState === 'transition') {
    transition.t += dt;
    if (!transition.midFired && transition.t >= transition.dur / 2) {
      transition.midFired = true;
      transition.onMid();
    }
    if (transition.t >= transition.dur) {
      transition = null;
      gameState = 'playing';
    }
    return;
  }
  if (gameState === 'gameover') return;
  if (invincibleTimer > 0) invincibleTimer = Math.max(0, invincibleTimer - dt);
  for (const p of coinPops) {
    p.t += dt;
    p.y -= 40 * dt;
  }
  coinPops = coinPops.filter((p) => p.t < 0.5);
```

`window.addEventListener('keydown', ...)` 内の末尾（`keys[e.key] = true;` の前）に挿入:

```js
  if (e.key === 'Enter' && gameState === 'gameover') resetGame();
```

- [ ] **Step 5: render をワールド対応 + HUD + オーバーレイ化する**

`render()` を以下に置き換える:

```js
function drawCoin(x, y) {
  ctx.fillStyle = '#f8b800';
  ctx.fillRect(x + 3, y + 1, 6, 10);
  ctx.fillRect(x + 2, y + 2, 8, 8);
  ctx.fillStyle = '#fce8a0';
  ctx.fillRect(x + 4, y + 3, 2, 6);
}

function drawHUD() {
  ctx.font = 'bold 8px monospace';
  ctx.textAlign = 'left';
  ctx.fillStyle = '#000000';
  ctx.fillText('COIN x' + coinCount, 9, 13);
  ctx.fillStyle = '#ffffff';
  ctx.fillText('COIN x' + coinCount, 8, 12);
}

function render() {
  ctx.save();
  ctx.scale(RENDER_SCALE, RENDER_SCALE);

  ctx.fillStyle = world.bg;
  ctx.fillRect(0, 0, 256, 240);

  if (world.floor === 'ground') drawGround();
  for (const p of world.pipes) drawPipe(p);
  for (const block of world.blocks) {
    if (block.revealed) drawBlock(block);
  }
  for (const c of world.coins) {
    if (!c.taken) drawCoin(c.x, c.y);
  }
  for (const p of coinPops) drawCoin(p.x, p.y);
  for (const m of mushrooms) drawMushroom(m);

  const blink = invincibleTimer > 0 && Math.floor(invincibleTimer * 10) % 2 === 0;
  if (!blink) {
    let row;
    let frame;
    if (powerupTimer > 0) {
      row = ROW_POWERUP;
      frame = powerupFrame;
    } else if (player.crouching) {
      row = ROW_CROUCH;
      frame = Math.min(4, Math.floor(crouchAnimTimer / 0.05));
    } else if (!player.onGround) {
      row = mashTimer > 0 ? ROW_MASH : ROW_WALK;
      frame = 2;
    } else if (player.vx !== 0) {
      row = mashTimer > 0 ? ROW_MASH : (Math.abs(player.vx) > MOVE_SPEED ? ROW_RUN : ROW_WALK);
      frame = Math.floor(walkAnimTimer / 0.08) % 5;
    } else {
      row = mashTimer > 0 ? ROW_MASH : ROW_WALK;
      frame = 0;
    }
    const size = playerPower === 'big' ? 38 : 32;
    const dx = Math.round(player.x + (player.w - size) / 2);
    const dy = Math.round(player.y + player.h - size);
    drawCharacter(row, frame, dx, dy, size, size, player.facing);
  }

  drawHUD();

  if (transition) {
    const half = transition.dur / 2;
    const alpha = transition.t < half ? transition.t / half : 1 - (transition.t - half) / half;
    ctx.fillStyle = 'rgba(0,0,0,' + Math.min(1, Math.max(0, alpha)) + ')';
    ctx.fillRect(0, 0, 256, 240);
  }

  if (gameState === 'gameover') {
    ctx.fillStyle = 'rgba(0,0,0,0.6)';
    ctx.fillRect(0, 0, 256, 240);
    ctx.textAlign = 'center';
    ctx.fillStyle = '#ffffff';
    ctx.font = 'bold 16px monospace';
    ctx.fillText('GAME OVER', 128, 110);
    ctx.font = 'bold 8px monospace';
    ctx.fillText('PRESS ENTER or RESET', 128, 130);
  }

  ctx.restore();
}
```

既存の `render()` 定義と、その中で使っていた個別描画呼び出し部分は丸ごと置き換えられていることを確認する（重複定義を残さない）。

- [ ] **Step 6: 動作検証（既存機能のデグレなし）**

```bash
cd mario-game && python -m http.server 8740
```

Playwright: `browser_navigate` → `http://localhost:8740/mario-game.html`、次を `browser_evaluate`:

```js
() => {
  const r1 = { state: gameState, coins: coinCount, world: currentWorldId };
  player.x = 97; player.y = 176; player.vy = 0; player.onGround = true;
  keys['ArrowUp'] = true; update(0.0167); keys['ArrowUp'] = false;
  for (let i = 0; i < 40; i++) update(0.0167);
  const r2 = { blockUsed: world.blocks[1].used, mushroomCount: mushrooms.length };
  return { r1, r2 };
}
```

Expected: `r1 = {state:'playing', coins:0, world:'overworld'}`、`r2 = {blockUsed:true, mushroomCount:1}`。

さらに `browser_evaluate` で `() => { gameState='gameover'; render(); return 'ok'; }` → スクリーンショットで「GAME OVER / PRESS ENTER or RESET」表示を目視確認。`window.dispatchEvent(new KeyboardEvent('keydown',{key:'Enter'}))` 後に `gameState === 'playing'` かつ `coinCount === 0` を確認。

- [ ] **Step 7: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "refactor: ワールドデータ構造・ゲームステートマシン・HUD・ゲームオーバーを導入

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 2: ブロック内容の変更とフィールドコイン取得

**Files:**
- Modify: `mario-game/mario-game.html`

**Interfaces:**
- Consumes: Task 1 の `world.blocks[].content`, `coinCount`, `coinPops`, `drawCoin()`
- Produces: `checkCoinPickup()`（フィールドコイン取得）、?ブロック構成 = 左右コイン・中央キノコ

- [ ] **Step 1: ブロック内容を変更する**

`createWorlds()` の overworld の `blocks` 配列で、x=80 と x=112 のブロックの `content` を `'coin'` に変更する（x=96 は `'mushroom'` のまま）。

- [ ] **Step 2: フィールドコイン取得を実装する**

`checkMushroomPickup()` の直後に追加:

```js
function checkCoinPickup() {
  for (const c of world.coins) {
    if (c.taken) continue;
    const overlapsX = player.x + player.w > c.x && player.x < c.x + 12;
    const overlapsY = player.y + player.h > c.y && player.y < c.y + 12;
    if (overlapsX && overlapsY) {
      c.taken = true;
      coinCount++;
    }
  }
}
```

`update(dt)` 内の `checkMushroomPickup();` の直後に `checkCoinPickup();` を追加。

- [ ] **Step 3: 動作検証**

`browser_navigate` でリロード後、`browser_evaluate`:

```js
() => {
  player.x = 81; player.y = 176; player.vy = 0; player.onGround = true;
  keys['ArrowUp'] = true; update(0.0167); keys['ArrowUp'] = false;
  for (let i = 0; i < 40; i++) update(0.0167);
  const afterBlock = { coins: coinCount, mushrooms: mushrooms.length, pops: coinPops.length >= 0 };
  world.coins.push({ x: player.x, y: player.y, taken: false });
  update(0.0167);
  return { afterBlock, fieldCoinTaken: world.coins[world.coins.length - 1].taken, total: coinCount };
}
```

Expected: `afterBlock.coins = 1`（コインブロック）、`afterBlock.mushrooms = 0`、`fieldCoinTaken = true`、`total = 2`。

- [ ] **Step 4: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: コインブロックとフィールドコイン取得を追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 3: 歩く敵（踏み・被ダメージ・パワーアップ連動）

**Files:**
- Modify: `mario-game/mario-game.html`

**Interfaces:**
- Consumes: Task 1 の `enemies`, `spawnEnemies()`, `damagePlayer()`, `world.enemySpawns`, `playerPower`, `invincibleTimer`
- Produces: walker敵（`{type:'walker',x,y,w:16,h:16,vx,minX,maxX,state:'alive'|'squashed',squashTimer}`）、`updateEnemies(dt)`, `checkEnemyCollisions()`, `drawEnemy(e)`、キノコ取得で `playerPower='big'`

- [ ] **Step 1: 敵スポーン定義を追加する**

`createWorlds()` の overworld の `enemySpawns` を以下に変更:

```js
      enemySpawns: [
        { type: 'walker', x: 90, y: 192, minX: 84, maxX: 120 },
        { type: 'walker', x: 130, y: 192, minX: 125, maxX: 155 }
      ],
```

`spawnEnemies()` を以下に置き換え:

```js
function spawnEnemies() {
  enemies = world.enemySpawns.map((s) => {
    if (s.type === 'walker') {
      return { type: 'walker', x: s.x, y: s.y, w: 16, h: 16, vx: -30, minX: s.minX, maxX: s.maxX, state: 'alive', squashTimer: 0 };
    }
    return { type: 'spiker', x: s.x, y: s.homeY, w: 16, h: 16, homeY: s.homeY, state: 'hover', restTimer: 0 };
  });
}
```

- [ ] **Step 2: 敵の更新・当たり判定・描画を実装する**

`updateMushrooms` の直後に追加:

```js
function updateEnemies(dt) {
  for (const e of enemies) {
    if (e.type === 'walker') {
      if (e.state === 'squashed') {
        e.squashTimer -= dt;
        if (e.squashTimer <= 0) e.dead = true;
        continue;
      }
      e.x += e.vx * dt;
      if (e.x <= e.minX) { e.x = e.minX; e.vx = Math.abs(e.vx); }
      if (e.x + e.w >= e.maxX) { e.x = e.maxX - e.w; e.vx = -Math.abs(e.vx); }
    }
  }
  enemies = enemies.filter((e) => !e.dead);
}

function checkEnemyCollisions() {
  for (const e of enemies) {
    if (e.state === 'squashed') continue;
    const overlapsX = player.x + player.w > e.x && player.x < e.x + e.w;
    const overlapsY = player.y + player.h > e.y && player.y < e.y + e.h;
    if (!overlapsX || !overlapsY) continue;
    const stomp = e.type === 'walker' && player.vy > 0 && player.y + player.h < e.y + e.h / 3 + 6;
    if (stomp) {
      e.state = 'squashed';
      e.squashTimer = 0.3;
      player.vy = -200;
    } else {
      damagePlayer();
    }
  }
}

function drawEnemy(e) {
  const x = Math.round(e.x);
  const y = Math.round(e.y);
  if (e.type === 'walker') {
    if (e.state === 'squashed') {
      ctx.fillStyle = '#8c5a28';
      ctx.fillRect(x + 1, y + 10, 14, 6);
      return;
    }
    ctx.fillStyle = '#8c5a28';
    ctx.fillRect(x + 2, y + 2, 12, 9);
    ctx.fillRect(x + 1, y + 5, 14, 6);
    ctx.fillStyle = '#ffffff';
    ctx.fillRect(x + 4, y + 5, 3, 4);
    ctx.fillRect(x + 9, y + 5, 3, 4);
    ctx.fillStyle = '#000000';
    ctx.fillRect(x + 5, y + 6, 2, 3);
    ctx.fillRect(x + 9, y + 6, 2, 3);
    ctx.fillStyle = '#503018';
    ctx.fillRect(x + 2, y + 12, 5, 4);
    ctx.fillRect(x + 9, y + 12, 5, 4);
  } else {
    ctx.fillStyle = '#404048';
    ctx.fillRect(x + 3, y + 3, 10, 10);
    ctx.fillStyle = '#606068';
    ctx.fillRect(x + 4, y + 4, 4, 4);
    ctx.fillStyle = '#282830';
    ctx.fillRect(x + 7, y, 2, 3);
    ctx.fillRect(x + 7, y + 13, 2, 3);
    ctx.fillRect(x, y + 7, 3, 2);
    ctx.fillRect(x + 13, y + 7, 3, 2);
    ctx.fillRect(x + 2, y + 2, 2, 2);
    ctx.fillRect(x + 12, y + 2, 2, 2);
    ctx.fillRect(x + 2, y + 12, 2, 2);
    ctx.fillRect(x + 12, y + 12, 2, 2);
    ctx.fillStyle = '#f83800';
    ctx.fillRect(x + 5, y + 8, 2, 2);
    ctx.fillRect(x + 9, y + 8, 2, 2);
  }
}
```

`update(dt)` の `checkCoinPickup();` の直後に追加:

```js
  updateEnemies(dt);
  checkEnemyCollisions();
```

`render()` の `for (const m of mushrooms) drawMushroom(m);` の直後に追加:

```js
  for (const e of enemies) drawEnemy(e);
```

`resetGame()` 直前・起動フローで敵が出るよう、スクリプト末尾の `requestAnimationFrame(loop);` の直前に `spawnEnemies();` を追加（初回ロード用。resetGame内には既にある）。

- [ ] **Step 3: キノコ取得でbig化する**

`checkMushroomPickup()` 内の `powerupTimer = 0.8;` の直後に追加:

```js
      playerPower = 'big';
```

- [ ] **Step 4: 動作検証**

リロード後、`browser_evaluate`:

```js
() => {
  const e = enemies[0];
  player.x = e.x; player.y = e.y - 40; player.vy = 200; player.onGround = false;
  for (let i = 0; i < 10; i++) update(0.0167);
  const stomp = { state: e.state, bounce: player.vy < 0 };
  for (let i = 0; i < 30; i++) update(0.0167);
  const gone = enemies.length;
  playerPower = 'big';
  const e2 = enemies[0];
  player.x = e2.x; player.y = e2.y; player.vy = 0;
  update(0.0167);
  const dmg1 = { power: playerPower, inv: invincibleTimer > 0, state: gameState };
  invincibleTimer = 0;
  update(0.0167);
  const dmg2 = { state: gameState };
  return { stomp, gone, dmg1, dmg2 };
}
```

Expected: `stomp = {state:'squashed', bounce:true}`、`gone = 1`、`dmg1 = {power:'small', inv:true, state:'playing'}`、`dmg2 = {state:'gameover'}`。

スクリーンショットで歩く敵2体の見た目を目視確認。

- [ ] **Step 5: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: 踏んで倒せる歩く敵とダメージ・パワーアップ連動を追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 4: トゲ敵（追尾落下型）

**Files:**
- Modify: `mario-game/mario-game.html`

**Interfaces:**
- Consumes: Task 3 の `enemies`, `updateEnemies()`, `checkEnemyCollisions()`, `drawEnemy()`（spiker描画は実装済み）
- Produces: spiker敵の状態機械（hover→dive→rest→rise）

- [ ] **Step 1: スポーン定義に追加する**

`createWorlds()` の overworld の `enemySpawns` に追加:

```js
        { type: 'spiker', x: 128, homeY: 24 }
```

- [ ] **Step 2: spikerの状態機械を実装する**

`updateEnemies(dt)` の walker 分岐の後に追加（`for` ループ内）:

```js
    if (e.type === 'spiker') {
      const px = player.x + player.w / 2;
      const ex = e.x + e.w / 2;
      if (e.state === 'hover') {
        const step = Math.min(40 * dt, Math.abs(px - ex));
        e.x += Math.sign(px - ex) * step;
        if (Math.abs(px - ex) < 6) e.state = 'dive';
      } else if (e.state === 'dive') {
        e.y += 260 * dt;
        if (e.y + e.h >= world.groundTop) {
          e.y = world.groundTop - e.h;
          e.state = 'rest';
          e.restTimer = 0.5;
        }
      } else if (e.state === 'rest') {
        e.restTimer -= dt;
        if (e.restTimer <= 0) e.state = 'rise';
      } else if (e.state === 'rise') {
        e.y -= 30 * dt;
        if (e.y <= e.homeY) {
          e.y = e.homeY;
          e.state = 'hover';
        }
      }
    }
```

- [ ] **Step 3: 動作検証**

リロード後、`browser_evaluate`:

```js
() => {
  const s = enemies.find((e) => e.type === 'spiker');
  player.x = 128; player.y = 176;
  while (s.state === 'hover') update(0.0167);
  player.x = 20;
  const log = [{ st: s.state, y: Math.round(s.y) }];
  for (let i = 0; i < 450; i++) {
    update(0.0167);
    if (i % 40 === 0) log.push({ st: s.state, y: Math.round(s.y) });
  }
  playerPower = 'big'; invincibleTimer = 0;
  s.state = 'dive'; s.y = player.y - 10; s.x = player.x;
  update(0.0167);
  return { cycle: log, hit: { power: playerPower, state: gameState } };
}
```

Expected: `cycle` に `dive`→`rest`→`rise`→`hover` が順に現れる（プレイヤーを x=20 に退避させているため被弾しない）。`hit = {power:'small', state:'playing'}`（踏む形でも被ダメージ）。

スクリーンショットでトゲ敵の見た目を目視確認。

- [ ] **Step 4: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: 頭上を追尾して落下するトゲ敵を追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 5: 土管と地下のコイン部屋

**Files:**
- Modify: `mario-game/mario-game.html`

**Interfaces:**
- Consumes: Task 1 の `switchWorld()`, `world.pipes[].dest/destSpawn`, `getSolids()`, `gameState='pipe'`, `pipeAnim`
- Produces: `worlds.underground`、`checkPipeEntry()`、土管沈み演出（クリップ描画）、レンガ床描画 `drawBrickFloor()`

- [ ] **Step 1: 地下ワールドを定義する**

`createWorlds()` の戻り値に追加:

```js
    underground: {
      bg: '#101820',
      floor: 'brick',
      groundTop: 208,
      solids: [{ x: 0, y: 208, w: 256, h: 32 }],
      pipes: [{ x: 208, y: 160, w: 32, h: 48, dest: 'overworld', destSpawn: { x: 208, y: 128 } }],
      blocks: [],
      coins: [
        { x: 64, y: 160, taken: false }, { x: 88, y: 160, taken: false }, { x: 112, y: 160, taken: false }, { x: 136, y: 160, taken: false }, { x: 160, y: 160, taken: false },
        { x: 64, y: 184, taken: false }, { x: 88, y: 184, taken: false }, { x: 112, y: 184, taken: false }, { x: 136, y: 184, taken: false }, { x: 160, y: 184, taken: false }
      ],
      enemySpawns: [],
      vine: null,
      spawn: { x: 16, y: 0 }
    }
```

- [ ] **Step 2: レンガ床描画を追加する**

`drawGround()` の直後に追加し、`render()` の床描画分岐に `else if (world.floor === 'brick') drawBrickFloor();` を追加:

```js
function drawBrickFloor() {
  for (let x = 0; x < 256; x += 16) {
    for (let y = world.groundTop; y < 240; y += 16) {
      ctx.fillStyle = '#2c4870';
      ctx.fillRect(x, y, 16, 16);
      ctx.fillStyle = '#182848';
      ctx.fillRect(x, y, 16, 2);
      ctx.fillRect(x + ((y / 16) % 2 === 0 ? 8 : 0), y, 2, 16);
    }
  }
}
```

- [ ] **Step 3: 土管入りとパイプ演出を実装する**

`checkCoinPickup()` の直後に追加:

```js
function checkPipeEntry() {
  if (!player.onGround) return false;
  for (const p of world.pipes) {
    const cx = player.x + player.w / 2;
    if (cx > p.x && cx < p.x + p.w && Math.abs(player.y + player.h - p.y) < 2) {
      gameState = 'pipe';
      pipeAnim = { t: 0, dur: 0.6, pipe: p };
      player.vx = 0;
      return true;
    }
  }
  return false;
}
```

`update(dt)` のステートマシン部（`if (gameState === 'gameover') return;` の直後）に追加:

```js
  if (gameState === 'pipe') {
    pipeAnim.t += dt;
    player.y += (34 / pipeAnim.dur) * dt;
    if (pipeAnim.t >= pipeAnim.dur) {
      const p = pipeAnim.pipe;
      pipeAnim = null;
      switchWorld(p.dest, p.destSpawn);
    }
    return;
  }
```

`update(dt)` 内の `player.crouching = !!keys['ArrowDown'] && player.onGround;` の直前に追加:

```js
  if (keys['ArrowDown'] && checkPipeEntry()) return;
```

- [ ] **Step 4: パイプ演出中のクリップ描画**

`render()` のプレイヤー描画部で、`drawCharacter(...)` の呼び出しを次で包む:

```js
    if (gameState === 'pipe' && pipeAnim) {
      ctx.save();
      ctx.beginPath();
      ctx.rect(0, 0, 256, pipeAnim.pipe.y);
      ctx.clip();
      drawCharacter(row, frame, dx, dy, size, size, player.facing);
      ctx.restore();
    } else {
      drawCharacter(row, frame, dx, dy, size, size, player.facing);
    }
```

- [ ] **Step 5: 動作検証**

リロード後、`browser_evaluate`:

```js
() => new Promise((resolve) => {
  player.x = 208; player.y = 128; player.vy = 0; player.onGround = true;
  keys['ArrowDown'] = true;
  update(0.0167);
  keys['ArrowDown'] = false;
  const s1 = gameState;
  const iv = setInterval(() => {
    if (gameState === 'playing') {
      clearInterval(iv);
      const inUnder = { world: currentWorldId, coins: worlds.underground.coins.length };
      player.x = 208; player.y = 128; player.vy = 0; player.onGround = true;
      keys['ArrowDown'] = true;
      update(0.0167);
      keys['ArrowDown'] = false;
      const iv2 = setInterval(() => {
        if (gameState === 'playing') {
          clearInterval(iv2);
          resolve({ s1, inUnder, back: currentWorldId, pos: { x: Math.round(player.x), y: Math.round(player.y) } });
        }
      }, 100);
    }
  }, 100);
})
```

Expected: `s1 = 'pipe'`、`inUnder = {world:'underground', coins:10}`、`back = 'overworld'`、`pos ≒ {x:208, y:128}`。

地下でスクリーンショット（暗い背景・レンガ床・コイン10枚・出口土管を目視確認）。

- [ ] **Step 6: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: 土管入りと地下のコイン部屋を追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 6: 隠しブロック・蔦・雲の上

**Files:**
- Modify: `mario-game/mario-game.html`

**Interfaces:**
- Consumes: Task 1 の `world.vine`, `world.blocks`（content:'vine', revealed:false）, `switchWorld()`, Task 5 の遷移パターン
- Produces: `worlds.sky`、蔦成長 `updateVine(dt)`・描画 `drawVine()`・登りモード（`player.climbing`）、雲足場描画 `drawClouds()`、雲からの落下復帰、タッチ用仮想キー `ClimbUp` 対応の登り判定

- [ ] **Step 1: 隠しブロックと雲ワールドを定義する**

`createWorlds()` の overworld の `blocks` に追加:

```js
        { x: 160, y: 140, w: 16, h: 16, content: 'vine', revealed: false, used: false, bumpTimer: 0 }
```

戻り値に追加:

```js
    sky: {
      bg: '#a8d8f8',
      floor: 'none',
      groundTop: 240,
      solids: [
        { x: 0, y: 200, w: 96, h: 12 },
        { x: 120, y: 176, w: 72, h: 12 },
        { x: 48, y: 120, w: 88, h: 12 },
        { x: 168, y: 96, w: 64, h: 12 }
      ],
      pipes: [],
      blocks: [],
      coins: [
        { x: 16, y: 176, taken: false }, { x: 40, y: 176, taken: false }, { x: 64, y: 176, taken: false },
        { x: 128, y: 152, taken: false }, { x: 152, y: 152, taken: false }, { x: 176, y: 152, taken: false },
        { x: 56, y: 96, taken: false }, { x: 80, y: 96, taken: false }, { x: 104, y: 96, taken: false },
        { x: 176, y: 72, taken: false }, { x: 200, y: 72, taken: false },
        { x: 96, y: 48, taken: false }, { x: 120, y: 48, taken: false }, { x: 144, y: 48, taken: false }, { x: 168, y: 48, taken: false }
      ],
      enemySpawns: [],
      vine: null,
      spawn: { x: 8, y: 168 }
    }
```

- [ ] **Step 2: 隠しブロックの出現処理**

`hitBlocksFromBelow()` 内で、ヒット確定時（`block.used = true;` の直前）に追加:

```js
      block.revealed = true;
```

隠しブロック（revealed:false）は `getSolids()` に含まれないため上に乗れないが、`hitBlocksFromBelow` は `world.blocks` 全件を見るので下から叩ける（Task 1 実装済みの構造を確認すること）。

- [ ] **Step 3: 蔦の成長・描画・登りを実装する**

`checkPipeEntry()` の直後に追加:

```js
function vineTopY() {
  const v = world.vine;
  return v.baseY - v.baseY * v.progress;
}

function updateVine(dt) {
  const v = world.vine;
  if (!v || !v.growing) return;
  if (v.progress < 1) v.progress = Math.min(1, v.progress + dt / 2);
}

function drawVine() {
  const v = world.vine;
  if (!v || v.progress === 0) return;
  const top = vineTopY();
  ctx.fillStyle = '#00a800';
  ctx.fillRect(v.x + 5, top, 6, v.baseY - top);
  ctx.fillStyle = '#00d800';
  for (let y = v.baseY - 10; y > top + 4; y -= 14) {
    ctx.fillRect(v.x, y, 6, 4);
    ctx.fillRect(v.x + 10, y - 7, 6, 4);
  }
}
```

`update(dt)` の `if (keys['ArrowDown'] && checkPipeEntry()) return;` の直後に追加:

```js
  updateVine(dt);
  const v = world.vine;
  const cx = player.x + player.w / 2;
  const onVineColumn = v && v.progress >= 1 && cx >= v.x && cx <= v.x + 16;
  if (!player.climbing && onVineColumn && (keys['ArrowUp'] || keys['ClimbUp'])) {
    player.climbing = true;
    player.vy = 0;
  }
  if (player.climbing) {
    if (!onVineColumn) player.climbing = false;
    else {
      if (keys['ArrowUp'] || keys['ClimbUp']) player.y -= 60 * dt;
      if (keys['ArrowDown']) player.y += 60 * dt;
      if (keys['ArrowLeft'] || keys['ArrowRight']) player.climbing = false;
      if (player.y <= 0) {
        player.climbing = false;
        switchWorld('sky', worlds.sky.spawn);
        return;
      }
      if (player.y + player.h >= world.groundTop) {
        player.y = world.groundTop - player.h;
        player.climbing = false;
      }
      if (player.climbing) {
        walkAnimTimer = 0;
        return;
      }
    }
  }
```

注意: この挿入により、登りモード中は既存の移動・重力・ジャンプ処理へ到達しない（`return` する）。

- [ ] **Step 4: ジャンプ条件と蔦の優先順位**

既存のジャンプ判定 `if ((keys['ArrowUp'] || keys[' ']) && player.onGround)` を次に変更（蔦の上では↑が登り優先になるため、蔦カラム上では↑ジャンプを無効化）:

```js
  const upForJump = keys[' '] || (keys['ArrowUp'] && !onVineColumn);
  if (upForJump && player.onGround) {
```

- [ ] **Step 5: 雲の描画と落下復帰**

`render()` の床描画分岐の後に追加:

```js
  if (currentWorldId === 'sky') {
    for (const s of world.solids) {
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(s.x, s.y, s.w, s.h);
      ctx.fillStyle = '#e0e8f0';
      ctx.fillRect(s.x, s.y + s.h - 3, s.w, 3);
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(s.x + 4, s.y - 4, s.w - 8, 4);
    }
  }
  drawVine();
```

`update(dt)` の着地処理（`player.onGround = landing.onGround;`）の直後に追加:

```js
  if (currentWorldId === 'sky' && player.y > 260) {
    switchWorld('overworld', { x: 160, y: -40 });
    return;
  }
```

- [ ] **Step 6: 動作検証**

リロード後、`browser_evaluate`:

```js
() => new Promise((resolve) => {
  enemies = [];
  player.x = 152; player.y = 176; player.vy = 0; player.onGround = true;
  keys['ArrowUp'] = true; update(0.0167); keys['ArrowUp'] = false;
  for (let i = 0; i < 60; i++) update(0.0167);
  const hidden = world.blocks.find((b) => b.content === 'vine');
  const s1 = { revealed: hidden.revealed, growing: world.vine.growing };
  for (let i = 0; i < 130; i++) update(0.0167);
  const s2 = { progress: world.vine.progress };
  enemies = [];
  player.x = 152; player.y = 176; player.climbing = false;
  keys['ArrowUp'] = true;
  const iv = setInterval(() => {
    if (currentWorldId === 'sky' && gameState === 'playing') {
      clearInterval(iv);
      keys['ArrowUp'] = false;
      const s3 = { world: currentWorldId, coins: worlds.sky.coins.length };
      player.x = 110; player.y = 250; player.vy = 100;
      const iv2 = setInterval(() => {
        if (currentWorldId === 'overworld' && gameState === 'playing') {
          clearInterval(iv2);
          resolve({ s1, s2, s3, back: currentWorldId });
        }
      }, 100);
    }
  }, 100);
})
```

Expected: `s1 = {revealed:true, growing:true}`、`s2.progress = 1`、`s3 = {world:'sky', coins:15}`、`back = 'overworld'`。

雲の上でスクリーンショット（雲足場・コイン15枚を目視確認）。

- [ ] **Step 7: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: 隠しブロック・蔦・雲の上のコインエリアを追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 7: タッチコントローラーとスマホ対応

**Files:**
- Modify: `mario-game/mario-game.html`（head内meta/CSS、body内DOM、JSのイベント処理）

**Interfaces:**
- Consumes: `keys{}`、`resetGame()`、Task 6 の仮想キー `ClimbUp`（十字キー↑用。ジャンプに影響しない）
- Produces: ＋/A/B/RESETボタンDOM、Pointer Eventsによる `keys` 更新、レスポンシブCSS

- [ ] **Step 1: viewportメタとCSSを追加する**

`<meta charset="UTF-8">` の直後に追加:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
```

`<style>` 内の既存ルールを次で置き換え・追加する:

```css
  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    background: #000;
    font-family: monospace;
    color: #fff;
  }
  canvas {
    border: 4px solid #fff;
    width: min(100vw - 8px, 66vh);
    max-width: 768px;
    height: auto;
    box-sizing: border-box;
    touch-action: none;
  }
  #hint {
    margin: 8px 0;
    font-size: 12px;
    color: #fff;
    text-align: center;
    line-height: 1.6;
  }
  #controller {
    width: min(100vw, 768px);
    min-height: 30vh;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 16px;
    box-sizing: border-box;
    user-select: none;
    -webkit-user-select: none;
    touch-action: none;
  }
  #controller button {
    font-family: monospace;
    font-weight: bold;
    color: #fff;
    background: #333;
    border: 3px solid #666;
    border-radius: 8px;
    touch-action: none;
  }
  #controller button:active {
    background: #555;
  }
  #dpad {
    display: grid;
    grid-template-columns: 56px 56px 56px;
    grid-template-rows: 56px 56px 56px;
  }
  #dpad button {
    font-size: 20px;
    border-radius: 4px;
  }
  #dpad .up { grid-column: 2; grid-row: 1; }
  #dpad .left { grid-column: 1; grid-row: 2; }
  #dpad .right { grid-column: 3; grid-row: 2; }
  #dpad .down { grid-column: 2; grid-row: 3; }
  #dpad .center { grid-column: 2; grid-row: 2; background: #222; border-color: #444; pointer-events: none; }
  #btnReset {
    font-size: 12px;
    padding: 10px 14px;
  }
  #ab {
    display: flex;
    gap: 16px;
    align-items: flex-end;
  }
  #ab button {
    border-radius: 50%;
    font-size: 22px;
  }
  #btnB { width: 64px; height: 64px; }
  #btnA { width: 80px; height: 80px; }
  @media (max-width: 600px) {
    #hint { display: none; }
    canvas { width: calc(100vw - 8px); }
  }
```

- [ ] **Step 2: コントローラーDOMを追加する**

`<div id="hint">...</div>` の直後に追加:

```html
<div id="controller">
  <div id="dpad">
    <button class="up" data-vkey="ClimbUp">&#9650;</button>
    <button class="left" data-vkey="ArrowLeft">&#9664;</button>
    <div class="center"></div>
    <button class="right" data-vkey="ArrowRight">&#9654;</button>
    <button class="down" data-vkey="ArrowDown">&#9660;</button>
  </div>
  <button id="btnReset">RESET</button>
  <div id="ab">
    <button id="btnB" data-vkey="Shift">B</button>
    <button id="btnA" data-vkey=" ">A</button>
  </div>
</div>
```

`#hint` の中身を次に変更:

```html
  ← → : 移動　Shift+← → : 走る　↓ : しゃがむ/土管に入る　↑ : ジャンプ/蔦を登る　Space : ジャンプ　Enter : リスタート
```

- [ ] **Step 3: Pointer Eventsで keys に合流させる**

スクリプト末尾（`requestAnimationFrame(loop);` の前）に追加:

```js
for (const btn of document.querySelectorAll('#controller [data-vkey]')) {
  const key = btn.dataset.vkey;
  const press = (e) => {
    e.preventDefault();
    keys[key] = true;
  };
  const release = (e) => {
    e.preventDefault();
    keys[key] = false;
  };
  btn.addEventListener('pointerdown', press);
  btn.addEventListener('pointerup', release);
  btn.addEventListener('pointercancel', release);
  btn.addEventListener('pointerleave', release);
  btn.addEventListener('contextmenu', (e) => e.preventDefault());
}
document.getElementById('btnReset').addEventListener('pointerdown', (e) => {
  e.preventDefault();
  resetGame();
});
```

- [ ] **Step 4: 動作検証**

リロード後、`browser_evaluate`:

```js
() => {
  const fire = (id, type) => document.querySelector(id).dispatchEvent(new PointerEvent(type, { bubbles: true }));
  fire('.right', 'pointerdown');
  const r1 = keys['ArrowRight'] === true;
  fire('#btnA', 'pointerdown');
  const r2 = keys[' '] === true;
  fire('.right', 'pointerup');
  fire('#btnA', 'pointerup');
  const r3 = keys['ArrowRight'] === false && keys[' '] === false;
  coinCount = 5;
  fire('#btnReset', 'pointerdown');
  const r4 = coinCount === 0 && gameState === 'playing' && currentWorldId === 'overworld';
  fire('.up', 'pointerdown');
  const r5 = keys['ClimbUp'] === true && !keys['ArrowUp'];
  fire('.up', 'pointerup');
  return { r1, r2, r3, r4, r5 };
}
```

Expected: すべて `true`。

`browser_resize` で 375×667（スマホ縦）にし、スクリーンショットでゲーム画面上部＋コントローラー下部のレイアウト崩れがないこと、＋・A・B・RESETが全て見えることを目視確認。その後 1280×800 に戻してPC表示も確認。

- [ ] **Step 5: コミット**

```bash
cd mario-game
git add mario-game.html
git commit -m "feat: タッチコントローラーとスマホ対応レイアウトを追加

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

---

### Task 8: 統合テストと最終確認

**Files:**
- Modify: `mario-game/mario-game.html`（不具合修正が出た場合のみ）

**Interfaces:**
- Consumes: Task 1〜7 の全機能
- Produces: スペックのテスト計画 §1〜8 の合格確認

- [ ] **Step 1: スペックのテスト計画を順に実行する**

スペック（`docs/superpowers/specs/2026-07-02-mario-game-expansion-design.md`）の「テスト計画」§1〜8 を、Task 3〜7 の検証スニペットを再利用して通しで実行する。特に次の統合シナリオを実際のキーイベント（`window.dispatchEvent(new KeyboardEvent(...))`）ベースで行う:

1. 起動 → 右に歩いて敵を踏む → コインブロックを叩く → キノコブロックを叩いてbig化
2. 土管から地下へ → コイン10枚を全部取る（`coinCount` が期待値通り増える）→ 出口土管で表へ
3. 隠しブロックを叩く → 蔦成長 → 登って雲へ → コイン取得 → 落下して表へ
4. トゲ敵に当たってパワーダウン → もう一度当たってゲームオーバー → Enterで再開（コイン0・ブロック復活を確認）
5. RESETボタンで途中リセット

- [ ] **Step 2: 表・地下・雲の3ワールドのスクリーンショットを撮り目視確認する**

各ワールドで `browser_take_screenshot`。確認観点: 敵の見た目、コイン、蔦、雲足場、HUD、キャラクターの重なり順。

- [ ] **Step 3: 不具合があれば修正して再検証する**

修正した場合は該当タスクの検証スニペットを再実行して合格を確認する。

- [ ] **Step 4: 最終コミット**

```bash
cd mario-game
git add -A
git commit -m "test: 全機能の統合確認と微修正

Co-Authored-By: Claude Fable 5 <noreply@anthropic.com>"
```

（修正がなければ `git status` がクリーンであることを確認して終了）
