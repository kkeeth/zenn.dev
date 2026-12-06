---
title: "ステップ17: 作品に仕上げる ─ 操作と軽量化"
---

いよいよ第3部の最後です．雲海を **作品** として仕上げていきます．

* 時刻を動かす **ゲージ**
* 空の **配色テーマ** の切り替え
* ドラッグで太陽・月の **方角をずらす**
* **カメラの揺れ** で飛行感を出す
* **小さく描いて引き伸ばす** 軽量化と，画面いっぱいの表示

![完成した雲海](/images/books/p5js-glsl-ocean/00_goal_clouds.jpg)

# 17.1 小さく描いて，引き伸ばす

雲のシェーダーはとても重いので，ここまでは `createCanvas(960, 540, WEBGL)` と小さめの画面で作ってきました．でも作品としては，画面いっぱいに大きく表示したいですよね．

そこで，**シェーダーは小さな画面に描いて，それを大きく引き伸ばして表示する** という方法をとります．雲はもともとふんわりした絵なので，解像度を半分にしても，ほとんど見分けがつきません．それなのに，計算するピクセル数は **4分の1** になります．

p5.js では，`createGraphics` で「見えない別の画面（バッファ）」を作れます．

```js
let gfx;              // シェーダーを描く，小さめの画面
let cloudShader;
let resIndex = 0;
let RES_SCALES = [0.5, 0.75, 1.0]; // q で巡回する内部解像度

function buildBuffer() {
  if (gfx) gfx.remove();
  const s = RES_SCALES[resIndex];
  gfx = createGraphics(max(2, floor(width * s)), max(2, floor(height * s)), WEBGL);
  gfx.pixelDensity(1);
  gfx.noStroke();
  cloudShader = gfx.createShader(vert, frag);
}
```

* `createGraphics(幅, 高さ, WEBGL)`：シェーダーを使えるバッファを作ります．大きさは，表示する画面の `RES_SCALES[resIndex]` 倍（最初は 0.5 倍）
* シェーダーは，そのバッファ用に `gfx.createShader` で作ります．シェーダーは作った画面に結びつくので，バッファで使うならバッファで作る必要があります
* 画面の大きさが変わったときや，画質を切り替えたときは，バッファを作り直します．古いバッファは `gfx.remove()` で片付けます

メインの画面（`createCanvas`）は，もう WEBGL にする必要はありません．`draw()` では，バッファにシェーダーを描いてから，それを `image()` で画面いっぱいに引き伸ばします．

```js
  gfx.shader(cloudShader);
  cloudShader.setUniform('uResolution', [gfx.width, gfx.height]);
  // …（ほかの uniform）…
  gfx.plane(gfx.width, gfx.height);

  // 小さく描いた絵を，なめらかに引き伸ばして表示する
  drawingContext.imageSmoothingEnabled = true;
  drawingContext.imageSmoothingQuality = 'high';
  image(gfx, 0, 0, width, height);
```

`uResolution` には，表示する画面ではなく **バッファの大きさ** を渡すことに注意してください（シェーダーの `gl_FragCoord` はバッファのピクセルで数えるからです）．

`q` キーで `RES_SCALES` の 0.5 → 0.75 → 1.0 倍を切り替えられるようにしておけば，速いパソコンでは高画質で，遅いパソコンでは軽く見られます．

## 16:9 で画面に収める

```js
function canvasSize() {
  // 雲海は横長が映えるので 16:9 で画面に収める
  let w = windowWidth - 40;
  let h = windowHeight - 40;
  if (w / h > 16 / 9) w = (h * 16) / 9;
  else h = (w * 9) / 16;
  return [floor(w), floor(h)];
}
```

ウィンドウより少し小さい範囲に，16:9 の画面をぴったり収めます．ウィンドウが横に長すぎたら幅を，縦に長すぎたら高さを縮めます．

# 17.2 カメラの揺れ

まっすぐ進むだけのカメラは，少し機械的です．ほんの少しだけ揺らして，**飛行機に乗っている感じ** を出しましょう．

```glsl
  // カメラ：雲海の上をゆっくり進み，わずかに揺れる
  float tt = uTime;
  vec3 ro = vec3(sin(tt * 0.05) * 3.0, 7.2 + sin(tt * 0.13) * 0.25, tt * uSpeed);
  float yaw   = sin(tt * 0.031) * 0.06;           // 左右の首振り
  float pitch = -0.11 + sin(tt * 0.07) * 0.012;   // 少し下を見る
  float roll  = sin(tt * 0.043) * 0.012;          // 機体の傾き
  vec3 forward = normalize(vec3(sin(yaw) * cos(pitch), sin(pitch), cos(yaw) * cos(pitch)));
  vec3 right = normalize(cross(vec3(sin(roll), cos(roll), 0.0), forward));
  vec3 up = cross(forward, right);
  vec3 rd = normalize(uv.x * right + uv.y * up + 1.0 * forward);
```

* 位置 `ro`：左右に `sin` でゆっくり蛇行し，高さもわずかに上下します．`uSpeed` は前に進む速さで，JavaScript から渡します
* 向き：第2部のステップ10と同じ「角度 → 向き」の式で，`yaw`（左右）と `pitch`（上下）から `forward` を作ります．どちらも `sin` でごくわずかに揺らしています
* `roll`（傾き）：`right` を作るときの「上」を `vec3(0, 1, 0)` から少し傾けると，画面全体が少し傾きます．飛行機が旋回するときの傾きです

揺れの `sin` の速さ（`0.05`, `0.13`, `0.031`…）は，わざと **バラバラの半端な数** にしています．速さが揃っていると，揺れがすぐに同じパターンの繰り返しになって，機械的に見えてしまうからです．

雲の量 `COVERAGE` も，JavaScript から uniform で渡すように変えています．

```glsl
uniform float uCoverage;    // 雲の量
uniform float uSpeed;       // 雲の上を進む速さ
```

```diff glsl
-#define COVERAGE 0.66     // 雲の量．下げると粒がまばらになり，海が見えやすくなる
+#define COVERAGE uCoverage
```

# 17.3 配色テーマ

前の章の `SKY` を，**配色テーマ** の配列にします．

```js
const THEMES = [
  {
    name: '澄明',
    tint: [1.0, 1.0, 1.0],
    night:    { z: [0.003, 0.007, 0.022], h: [0.012, 0.020, 0.045] },
    // …（twilight, golden, day, dusk）…
  },
  {
    name: '茜',
    tint: [1.0, 0.86, 0.72],
    // …
  },
  // …（薄紅，蒼）…
];
```

それぞれのテーマは，5つの場面の空の色に加えて，**太陽の光の色味** `tint` を持っています．

```js
  sunCol = sunCol.map((v, i) => v * theme.tint[i] * sunI);
```

太陽の光にテーマの色味を掛けるので，空の色だけでなく，**雲の色も** テーマに合わせて変わります．「茜」なら雲まで赤みを帯び，「蒼」なら青みがかった涼しげな雲になります．ここでも，光をきちんと計算しているおかげで，色の「つじつま」が勝手に合います．

# 17.4 マウス操作

マウスには2つの操作を割り当てます．

* **クリック**：配色テーマを切り替える
* **横にドラッグ**：太陽・月の方角をずらす

同じマウスボタンで2つの操作をするので，「クリック」と「ドラッグ」を見分ける必要があります．

```js
  cnv.mousePressed(() => {
    dragFrom = { x: mouseX, y: mouseY, az: azOffset, moved: false };
  });
```

```js
function mouseDragged() {
  if (!dragFrom) return;
  if (abs(mouseX - dragFrom.x) + abs(mouseY - dragFrom.y) > 4) dragFrom.moved = true;
  azOffset = dragFrom.az + ((mouseX - dragFrom.x) / width) * 1.5;
}

function mouseReleased() {
  // 動かさずに離したら「クリック」として配色を切り替える
  if (dragFrom && !dragFrom.moved) nextTheme();
  dragFrom = null;
}
```

* 押したときに，その位置と今の方角を覚えておく
* 4ピクセル以上動いたら「ドラッグした」ことにする
* 離したときに，ドラッグしていなかったら「クリック」として扱う

`cnv.mousePressed` を使っているのは，**キャンバスの上で押したときだけ** 反応させるためです．ふつうの `mousePressed()` だと，下に置くゲージを操作したときにも反応してしまいます．

方角のずれ `azOffset` は，`lightingAt` で太陽と月の方角に足します．

```js
  const sunAz = ((h - 12) / 6) * 0.55 + azOffset;
  // …
  const moonAz = ((hn - 24) / 6) * 0.6 + azOffset;
```

# 17.5 時刻のゲージ

最後に，画面の下に **時刻のゲージ** を置きます．これは p5.js ではなく，ふつうの HTML の部品（`<input type="range">` など）で作ります．

```js
function buildUI() {
  const bar = document.createElement('div');
  bar.className = 'ui';
  bar.innerHTML = `
    <button class="play" title="時間を流す (t)">▶</button>
    <input class="gauge" type="range" min="0" max="24" step="0.01" />
    <span class="clock"></span>
    <span class="phase"></span>
    <button class="theme" title="空の配色 (p / クリック)"></button>
  `;
  document.body.appendChild(bar);
  // …
}
```

再生ボタン，ゲージ（0〜24時），時計，場面の名前，配色テーマのボタンを並べています．見た目は `style.css` で整えます（完成コードを見てください）．

ゲージで工夫しているのは，次の3つです．

* **ゲージのトラックが空の色**：CSS のグラデーションで，ゲージの背景を「夜 → 朝焼け → 昼 → 夕焼け → 夜」の色にしています．どのあたりが何時の空なのか，見ただけでわかります
* **しばらく触らないと消える**：作品を見ているときにゲージが邪魔にならないように，3秒操作がないと透明になります（`.ui.idle` クラス）．マウスを動かすとまた現れます
* **再生中はゲージが動く**：時間が流れているときは，ゲージのつまみも一緒に動きます．ただし，ゲージをドラッグしている最中は動かしません（`document.activeElement !== ui.gauge`）

```js
function updateUI() {
  // しばらく触らないとゲージは消える（作品を邪魔しない）
  if (millis() - lastActive > 3000 && !ui.bar.matches(':hover')) ui.bar.classList.add('idle');
  const hh = floor(hour) % 24;
  const mm = floor((hour % 1) * 60);
  ui.clock.textContent = `${nf(hh, 2)}:${nf(mm, 2)}`;
  ui.phase.textContent = phaseName(hour);
  ui.theme.textContent = THEMES[themeIndex].name;
  ui.play.textContent = playing ? '❚❚' : '▶';
  if (document.activeElement !== ui.gauge) ui.gauge.value = hour;
}
```

`hour` は 6.5 のような小数なので，整数部分を「時」，小数部分 × 60 を「分」にして，`nf(数, 2)` で2桁にそろえて表示しています．

# 17.6 完成コード

最後に，2つのファイルの全体です．p5.js Web Editor の新しいスケッチには，最初から `style.css` が用意されている（`index.html` で読み込まれている）ので，`sketch.js` と `style.css` の中身をそれぞれまるごと置き換えてください．

操作は次の通りです．

| 操作 | 内容 |
| --- | --- |
| ゲージ | 時刻を変える（▶ で時間が流れる） |
| クリック | 空の配色を切り替える |
| 横ドラッグ | 太陽・月の方角をずらす |
| `t` | 時間の再生 / 停止 |
| `p` | 配色の切り替え |
| `q` | 画質の切り替え（重いときは低画質に） |
| `s` | GIF 保存（5 秒） |
| `c` | 画像保存 |

```js:sketch.js
const vert = `
attribute vec3 aPosition;
uniform mat4 uProjectionMatrix;
uniform mat4 uModelViewMatrix;

void main() {
  gl_Position = uProjectionMatrix * uModelViewMatrix * vec4(aPosition, 1.0);
}
`;

const frag = `
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

#define CLOUD_BOT 0.0      // 雲の層の底の高さ
#define CLOUD_TOP 4.0      // 雲の層のてっぺんの高さ
#define OCEAN_Y -14.0      // 海面の高さ（雲のずっと下）
#define MAX_DIST 170.0     // これより遠くは描かない
#define EXTINCTION 3.2     // 雲の「光のさえぎりやすさ」

// 時刻から決まる光と空の色は，JavaScript 側で計算して受け取る
uniform vec3  uLightDir;    // 雲を照らす光の向き（昼は太陽，夜は月）
uniform vec3  uLightCol;    // その光の色
uniform vec3  uSunDir;      // 太陽の向き（円盤と地平線の暖かさ用）
uniform vec3  uSunDiscCol;  // 太陽の円盤の色
uniform vec3  uMoonDir;     // 月の向き
uniform float uMoonVis;     // 月の見え方（0〜1）
uniform vec3  uZenith;      // 天頂の色
uniform vec3  uHorizon;     // 地平線の色
uniform float uWarm;        // 太陽側の地平線の暖かさ
uniform float uStars;       // 星の見え方（0〜1）
uniform float uExposure;    // 露出
uniform float uCoverage;    // 雲の量
uniform float uSpeed;       // 雲の上を進む速さ

// これまでの名前のまま使えるように
#define SUN_DIR  uLightDir
#define SUN_COL  uLightCol
#define ZENITH   uZenith
#define HORIZON  uHorizon
#define WARM     uWarm
#define EXPOSURE uExposure

vec3 sky(vec3 rd) {
  float h = max(rd.y, 0.0);
  float sd = max(dot(rd, SUN_DIR), 0.0);
  vec3 c = mix(HORIZON, ZENITH, 1.0 - exp(-h * 6.5));
  // 太陽側の地平線は，より明るく暖かく
  float sideK = pow(max(dot(normalize(vec3(rd.x, 0.0, rd.z)), normalize(vec3(uSunDir.x, 0.0, uSunDir.z))), 0.0), 3.0);
  c = mix(c, c * vec3(1.3, 1.05, 0.85), sideK * (1.0 - h) * WARM);
  c += SUN_COL * (0.025 * pow(sd, 4.0) + 0.14 * pow(sd, 40.0) + 0.6 * pow(sd, 600.0));
  return c;
}

// ---- ノイズ ----------------------------------------------------
float hash13(vec3 p3) {
  p3 = fract(p3 * 0.1031);
  p3 += dot(p3, p3.zyx + 31.32);
  return fract((p3.x + p3.y) * p3.z);
}

float noise3(vec3 x) {
  vec3 i = floor(x);
  vec3 f = fract(x);
  f = f * f * (3.0 - 2.0 * f);
  return mix(
    mix(mix(hash13(i + vec3(0,0,0)), hash13(i + vec3(1,0,0)), f.x),
        mix(hash13(i + vec3(0,1,0)), hash13(i + vec3(1,1,0)), f.x), f.y),
    mix(mix(hash13(i + vec3(0,0,1)), hash13(i + vec3(1,0,1)), f.x),
        mix(hash13(i + vec3(0,1,1)), hash13(i + vec3(1,1,1)), f.x), f.y), f.z);
}

const mat3 ROT = mat3( 0.00,  0.80,  0.60,
                      -0.80,  0.36, -0.48,
                      -0.60, -0.48,  0.64);

float fbm3(vec3 p, int oct) {
  float s = 0.0, a = 0.5, w = 0.0;
  for (int i = 0; i < 5; i++) {
    if (i >= oct) break;
    s += a * noise3(p);
    w += a;
    p = ROT * p * 2.03;
    a *= 0.5;
  }
  return s / w;
}

// ---- 2D のノイズ（群れの場に使う） -----------------------------
float hash12(vec2 p) {
  vec3 p3 = fract(vec3(p.xyx) * 0.1031);
  p3 += dot(p3, p3.yzx + 33.33);
  return fract((p3.x + p3.y) * p3.z);
}

float noise2(vec2 x) {
  vec2 i = floor(x);
  vec2 f = fract(x);
  f = f * f * (3.0 - 2.0 * f);
  return mix(mix(hash12(i), hash12(i + vec2(1,0)), f.x),
             mix(hash12(i + vec2(0,1)), hash12(i + vec2(1,1)), f.x), f.y);
}

const mat2 ROT2 = mat2(0.80, 0.60, -0.60, 0.80);

float fbm2(vec2 p, int oct) {
  float s = 0.0, a = 0.5, w = 0.0;
  for (int i = 0; i < 5; i++) {
    if (i >= oct) break;
    s += a * noise2(p);
    w += a;
    p = ROT2 * p * 2.07;
    a *= 0.5;
  }
  return s / w;
}

// 4 つの乱数をまとめて返すハッシュ
vec4 hash42(vec2 p) {
  vec4 p4 = fract(vec4(p.xyxy) * vec4(0.1031, 0.1030, 0.0973, 0.1099));
  p4 += dot(p4, p4.wzxy + 33.33);
  return fract((p4.xxyz + p4.yzzw) * p4.zywx);
}

// ---- 雲のかたち ------------------------------------------------
#define COVERAGE uCoverage

// 群れの濃さ（0 = 粒がまばら / 1 = 粒が密集して大きな塊になる）
float coverage(vec2 xz, int oct) {
  float c = fbm2(xz * 0.03 + vec2(13.1, 7.7), oct);
  return clamp((c - 0.5) * 2.6 + (COVERAGE - 0.5) * 1.6 + 0.5, 0.0, 1.0);
}

// なめらかな min：2つの形をくっつける
float smin(float a, float b, float k) {
  float h = max(k - abs(a - b), 0.0) / k;
  return min(a, b) - h * h * k * 0.25;
}

// 一階層ぶんの粒．戻り値は雲の表面までのおおよその距離
float puffLayer(vec3 p, float cell, float seed, float prob,
                vec2 rxR, vec2 ryR, vec2 cyR, float k) {
  vec2 id = floor(p.xz / cell);
  float d = 1e3;
  for (int j = -1; j <= 1; j++) {
    for (int i = -1; i <= 1; i++) {
      vec2 cid = id + vec2(float(i), float(j));
      vec4 h = hash42(cid + seed);
      // 群れが薄い場所では，粒は消えるのではなく小さくなっていく
      float s = smoothstep(h.w - 0.12, h.w + 0.12, prob);
      if (s <= 0.0) continue;
      vec2 cxz = (cid + 0.2 + 0.6 * h.xy) * cell;
      float h2 = fract(h.z * 7.13 + h.x * 3.1);
      float h3 = fract(h.y * 5.31 + h.w * 2.7);
      float sz = 0.35 + 0.65 * s;
      float rx = mix(rxR.x, rxR.y, h.z) * cell * sz;
      float ry = mix(ryR.x, ryR.y, h2) * sz;
      float cy = mix(cyR.x, cyR.y, h3 * h3);
      vec3 q = p - vec3(cxz.x, cy, cxz.y);
      // 底は平たく，上はふくらむ
      float ryy = q.y > 0.0 ? ry : ry * 0.45;
      q /= vec3(rx, ryy, rx);
      float e = (length(q) - 1.0) * min(rx, ryy);
      d = smin(d, e, k);
    }
  }
  return d;
}

// 粒の集まり全体の距離場．lod = true で小さな粒まで含める
float cloudSDF(vec3 p, float cov, bool lod) {
  float pBig = smoothstep(0.45, 0.9, cov) * 0.85;   // 大きな塊は密な場所にだけ
  float pMid = 0.18 + 0.75 * cov;
  float pSml = 0.32 + 0.6 * cov;                     // 小さな粒はどこにでも少し
  float d = puffLayer(p, 11.0, 1.7, pBig, vec2(0.40, 0.65), vec2(1.6, 2.7), vec2(0.6, 1.0), 2.4);
  d = smin(d, puffLayer(p, 4.6, 7.3, pMid, vec2(0.36, 0.60), vec2(0.9, 1.6), vec2(0.4, 1.3), 1.2), 1.2);
  if (lod) {
    d = smin(d, puffLayer(p, 2.3, 3.9, pSml, vec2(0.30, 0.52), vec2(0.45, 0.85), vec2(0.35, 1.9), 0.5), 0.5);
  }
  return d;
}

#define NOISE_AMP 0.55

// 距離場から濃さへ．表面をノイズでうねらせ，縁を丸いこぶ状に削る
float densityFromSDF(vec3 p, float sdf, bool detail) {
  float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);
  if (y01 < 0.0 || y01 > 1.0) return 0.0;
  vec3 drift = vec3(uTime * 0.02, -uTime * 0.03, 0.0);
  float n = fbm3(p * 0.34 + drift, detail ? 3 : 2);
  float d = -sdf + (n - 0.5) * 2.0 * NOISE_AMP;
  if (d <= 0.0) return 0.0;
  if (detail) {
    float dn = fbm3(p * 0.95 + vec3(0.0, uTime * 0.05, uTime * 0.03), 2);
    float bl = 1.0 - abs(dn * 2.0 - 1.0);
    d -= (1.0 - bl) * 0.38 * (1.0 - smoothstep(0.0, 0.55, d));
    if (d <= 0.0) return 0.0;
  }
  d *= smoothstep(0.0, 0.08, y01);
  return clamp(d * 1.7, 0.0, 1.0);
}

// ---- 光 --------------------------------------------------------
// ヘニエイ・グリーンスタインの位相関数：光がどの向きに散らばりやすいか
float hg(float c, float g) {
  float g2 = g * g;
  return (1.0 - g2) / (4.0 * 3.14159 * pow(1.0 + g2 - 2.0 * g * c, 1.5));
}

// p から太陽に向かって，雲がどれだけ詰まっているか（光学的厚み）
float lightMarch(vec3 p, float cov) {
  float od = 0.0;
  float stepL = 0.14;
  for (int i = 0; i < 6; i++) {
    p += SUN_DIR * stepL;
    if (p.y > CLOUD_TOP) break;
    float s = cloudSDF(p, cov, false);
    if (s < NOISE_AMP) od += densityFromSDF(p, s, false) * stepL;
    stepL *= 1.55;                // だんだん大またに
  }
  return od;
}

// 高いところに薄くかかる巻雲
vec3 cirrus(vec3 rd, vec3 c) {
  if (rd.y <= 0.0) return c;
  vec2 uv = rd.xz / (rd.y + 0.08) * 1.6 + vec2(uTime * 0.01, uTime * 0.004);
  vec2 st = vec2(uv.x * 0.35, uv.y * 1.6);           // 横に引き伸ばして筋状に
  float n = fbm2(st + fbm2(uv * 0.7, 3) * 1.5, 5);
  float m = smoothstep(0.55, 0.8, n) * smoothstep(0.0, 0.12, rd.y);
  float sd = max(dot(rd, SUN_DIR), 0.0);
  vec3 cc = HORIZON * 0.9 + SUN_COL * (0.15 + 0.5 * pow(sd, 8.0));
  return mix(c, cc, m * 0.25);
}

// 太陽の円盤
vec3 sunDisc(vec3 rd) {
  float sd = dot(rd, uSunDir);
  return uSunDiscCol * smoothstep(0.99955, 0.99975, sd) * 14.0;
}

// 月：うっすら模様のある円盤と，まわりの光の輪
vec3 moon(vec3 rd, vec3 c) {
  if (uMoonVis <= 0.0) return c;
  float md = dot(rd, uMoonDir);
  c += vec3(0.55, 0.65, 0.9) * (0.10 * pow(max(md, 0.0), 900.0) + 0.02 * pow(max(md, 0.0), 40.0)) * uMoonVis;
  float R = 0.024;                                  // 月の見かけの半径（ラジアン）
  if (md > cos(R * 1.1)) {
    vec3 mr = normalize(cross(vec3(0.0, 1.0, 0.0), uMoonDir));
    vec3 mu = cross(uMoonDir, mr);
    vec2 lp = vec2(dot(rd, mr), dot(rd, mu)) / sin(R);   // 月の円盤の上の 2D 座標
    float r2 = dot(lp, lp);
    float a = 1.0 - smoothstep(0.86, 1.0, sqrt(r2));
    float maria = fbm2(lp * 1.7 + vec2(3.1, 1.3), 4);   // 月の「海」の暗い模様
    float limb = sqrt(max(1.0 - r2, 0.0));               // 縁ほど少し暗く
    vec3 ms = vec3(0.96, 0.94, 0.88) * (0.62 + 0.38 * smoothstep(0.38, 0.62, maria)) * (0.7 + 0.3 * limb);
    c = mix(c, ms * 1.6, a * uMoonVis);
  }
  return c;
}

// 星と，うっすらとした天の川
vec3 stars(vec3 rd) {
  if (uStars <= 0.0 || rd.y <= 0.0) return vec3(0.0);
  vec3 p = rd * 130.0;
  vec3 id = floor(p);
  vec3 f = fract(p) - 0.5;
  float h = hash13(id);
  vec3 col = vec3(0.0);
  if (h > 0.991) {                                  // 100 マスに 1 つくらいだけ星を置く
    vec3 off = (vec3(hash13(id + 1.7), hash13(id + 3.1), hash13(id + 7.3)) - 0.5) * 0.5;
    float dd = length(f - off);
    float b = (h - 0.991) / 0.009;                  // 明るさの個性
    float tw = 0.65 + 0.35 * sin(uTime * (1.5 + h * 4.0) + h * 300.0);   // またたき
    vec3 tint = mix(vec3(0.7, 0.8, 1.0), vec3(1.0, 0.85, 0.7), hash13(id + 9.9));
    col = tint * exp(-dd * dd * 22.0) * (0.15 + b * b * 1.4) * tw;
  }
  float band = exp(-pow(dot(rd, normalize(vec3(0.55, 0.35, -0.75))) * 3.2, 2.0));
  col += vec3(0.05, 0.06, 0.09) * band * smoothstep(0.35, 0.75, fbm2(rd.xz / (rd.y + 0.3) * 3.0, 4));
  return col * uStars * smoothstep(0.0, 0.25, rd.y);
}

// 地平線付近の霞の色（遠くの雲海が溶けていく色）
vec3 hazeColor(vec3 rd) {
  vec3 hd = normalize(vec3(rd.x, 0.015, rd.z));
  vec3 c = sky(hd);
  float sd = max(dot(hd, SUN_DIR), 0.0);
  // 遠くの雲の面が受ける光
  c = mix(c, c * 0.85 + SUN_COL * 0.12, 0.5) + SUN_COL * 0.10 * pow(sd, 6.0);
  return c;
}

// ---- 海 --------------------------------------------------------
vec3 ocean(vec3 ro, vec3 rd, float t) {
  vec3 p = ro + rd * t;

  // 波の法線（遠くから見るので，細かい起伏だけ）
  vec2 w = p.xz * 1.6;
  float e = 0.05;
  float h0 = fbm2(w + uTime * 0.25, 3);
  float hx = fbm2(w + vec2(e, 0.0) + uTime * 0.25, 3);
  float hz = fbm2(w + vec2(0.0, e) + uTime * 0.25, 3);
  vec3 n = normalize(vec3(-(hx - h0) / e * 0.06, 1.0, -(hz - h0) / e * 0.06));

  // 雲が落とす影：太陽の方向へさかのぼって，雲の層の群れの濃さを見る
  vec3 pc = p + SUN_DIR * ((CLOUD_BOT + 1.2 - p.y) / max(SUN_DIR.y, 0.05));
  float shadow = 1.0 - 0.9 * smoothstep(0.15, 0.65, coverage(pc.xz, 3));
  // 雲の真下は，空からの光もさえぎられて暗い
  float skyOcc = 1.0 - 0.75 * smoothstep(0.1, 0.7, coverage(p.xz, 2));

  vec3 r = reflect(rd, n);
  float fres = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
  vec3 water = vec3(0.003, 0.03, 0.075) * (0.3 + 0.7 * shadow) * SUN_COL * 0.5
             + vec3(0.005, 0.04, 0.10) * skyOcc;
  vec3 refl = sky(r) * skyOcc * 0.7;
  vec3 col = mix(water, refl, fres);
  float spec = pow(max(dot(r, SUN_DIR), 0.0), 180.0);
  col += SUN_COL * spec * 2.5 * shadow;

  // 雲の底から海面までの空気
  float depth = (CLOUD_BOT - OCEAN_Y) / max(-rd.y, 0.05);
  vec3 air = mix(ZENITH, HORIZON, 0.25) * 0.35 * (0.4 + 0.6 * skyOcc);
  col = mix(air, col, exp(-depth * 0.02));
  return col;
}

// ---- 仕上げ ----------------------------------------------------
// ACES トーンマッピング（映画でよく使われるカーブの近似）
vec3 aces(vec3 x) {
  return clamp((x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14), 0.0, 1.0);
}

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * uResolution) / uResolution.y;

  // カメラ：雲海の上をゆっくり進み，わずかに揺れる
  float tt = uTime;
  vec3 ro = vec3(sin(tt * 0.05) * 3.0, 7.2 + sin(tt * 0.13) * 0.25, tt * uSpeed);
  float yaw   = sin(tt * 0.031) * 0.06;           // 左右の首振り
  float pitch = -0.11 + sin(tt * 0.07) * 0.012;   // 少し下を見る
  float roll  = sin(tt * 0.043) * 0.012;          // 機体の傾き
  vec3 forward = normalize(vec3(sin(yaw) * cos(pitch), sin(pitch), cos(yaw) * cos(pitch)));
  vec3 right = normalize(cross(vec3(sin(roll), cos(roll), 0.0), forward));
  vec3 up = cross(forward, right);
  vec3 rd = normalize(uv.x * right + uv.y * up + 1.0 * forward);

  vec3 col = sky(rd);

  if (rd.y < 0.0) {
    // 雲の層に入る距離と，出る距離
    float tEnter = (CLOUD_TOP - ro.y) / rd.y;
    float tExit  = min((CLOUD_BOT - ro.y) / rd.y, MAX_DIST);

    vec3 haze = hazeColor(rd);

    // 背景：雲の切れ間から見える海
    float tOcean = (OCEAN_Y - ro.y) / rd.y;
    vec3 bg = ocean(ro, rd, tOcean);
    vec3 acc = vec3(0.0);   // 雲から届いた光の合計
    float T = 1.0;          // 透けて見える割合（最初は 100%）

    if (tEnter < MAX_DIST) {
      float cosT = dot(rd, SUN_DIR);
      // 前に強く散らばる成分と，後ろに少し返る成分を混ぜる
      float ph0 = mix(hg(cosT, 0.65), hg(cosT, -0.2), 0.35);
      float ph1 = mix(hg(cosT, 0.65 * 0.6), hg(cosT, -0.2 * 0.6), 0.35);
      float ph2 = mix(hg(cosT, 0.65 * 0.36), hg(cosT, -0.2 * 0.36), 0.35);

      // 空からの光（上は空の青，下は暗い）
      vec3 ambTop = ZENITH * 0.95 + HORIZON * 0.08;
      vec3 ambBot = ZENITH * 0.18 + vec3(0.01, 0.02, 0.04);

      // バンディング対策：歩き始めをピクセルごとに少しずらす
      float dither = fract(52.9829189 * fract(dot(gl_FragCoord.xy, vec2(0.06711056, 0.00583715))) + uTime * 7.3);
      float t = tEnter + (0.035 + tEnter * 0.008) * dither;
      float tFirst = -1.0;                       // 最初に雲に入った距離
      for (int i = 0; i < 180; i++) {
        if (t > tExit || T < 0.015) break;
        vec3 p = ro + rd * t;
        float dt = 0.035 + t * 0.008;
        bool lod = t < 85.0;                      // 遠くの小さな粒は省略
        float cov = coverage(p.xz, 3);
        float sdf = cloudSDF(p, cov, lod);
        // 雲から遠いところは，距離場を使って一気に進む
        if (sdf > NOISE_AMP + 0.05) {
          t += max(dt, sdf - NOISE_AMP);
          continue;
        }
        float d = densityFromSDF(p, sdf, lod);
        if (d > 0.002) {
          if (tFirst < 0.0) tFirst = t;
          float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);
          float od = lightMarch(p, cov) * EXTINCTION;

          // 多重散乱の近似：減衰を弱め，位相をなだらかにした成分を足す
          float ms = exp(-od) * ph0
                   + 0.45 * exp(-od * 0.25)   * ph1
                   + 0.18 * exp(-od * 0.0625) * ph2;
          // パウダー効果：薄い縁の内側がほんのり暗くなる
          float powder = 1.0 - exp(-d * EXTINCTION * 2.2);
          vec3 lit = SUN_COL * ms * 5.5 * mix(0.5, 1.0, powder);
          vec3 amb = mix(ambBot, ambTop, smoothstep(0.0, 1.0, y01)) * (0.55 + 0.45 * powder);
          vec3 S = lit + amb;
          float Tr = exp(-d * EXTINCTION * dt);  // この一歩で透ける割合
          acc += T * S * (1.0 - Tr);
          T *= Tr;
        } else {
          dt *= 1.3;                              // 雲の外側はさらに大またに
        }
        t += dt;
      }

      // 空気遠近：遠くの雲ほど霞に溶ける
      float tf = tFirst < 0.0 ? tEnter : tFirst;
      float fog = exp(-pow(tf / (MAX_DIST * 0.5), 2.0));
      acc = mix(haze * (1.0 - T), acc, fog);
      bg  = mix(haze, bg, fog);
      // 描く範囲の外まで続く遠くは，雲海そのものが霞になる
      if (tExit >= MAX_DIST) {
        float farK = smoothstep(MAX_DIST * 0.55, MAX_DIST, tEnter);
        bg = mix(bg, haze, farK);
      }
    } else {
      bg = haze;
    }
    col = acc + T * bg;
  } else {
    col += stars(rd);
    col = cirrus(rd, col);
    col = moon(rd, col);
    col += sunDisc(rd);
    // 地平線のすぐ上にも，うっすら霞
    col = mix(col, hazeColor(rd), exp(-rd.y * 40.0) * 0.6);
  }

  // 太陽のにじみ（画面全体にかかる淡い光）
  float sd = max(dot(rd, SUN_DIR), 0.0);
  col += SUN_COL * 0.025 * pow(sd, 12.0);

  // 仕上げ：トーンマッピングとガンマ補正
  col = aces(col * EXPOSURE);
  col = pow(col, vec3(1.0 / 2.2));

  // ビネット
  vec2 q = gl_FragCoord.xy / uResolution;
  col *= 0.75 + 0.25 * pow(16.0 * q.x * q.y * (1.0 - q.x) * (1.0 - q.y), 0.2);
  // ごく弱い粒子感（グラデーションの縞を目立たなくする）
  col += (hash12(gl_FragCoord.xy + fract(uTime) * 100.0) - 0.5) / 255.0;

  gl_FragColor = vec4(col, 1.0);
}
`;

// ---- 調整つまみ -------------------------------------------------
let START_HOUR   = 6.5;   // 起動時の時刻（0〜24）
let DAY_SECONDS  = 120;   // ▶ 再生時，一日が何秒で巡るか
let COVERAGE     = 0.66;  // 雲の量．下げると粒がまばらになり，海が見えやすくなる
let FLIGHT_SPEED = 0.9;   // 雲の上を進む速さ
let RES_SCALES   = [0.5, 0.75, 1.0]; // q で巡回する内部解像度

// ---- 空の配色 ---------------------------------------------------
// 各テーマは 5 つの場面（夜 / 薄明 / 日の出・日の入り / 昼 / 黄昏）の
// 天頂色 z と地平線色 h を持つ（リニア値）．tint は太陽光の色味
const THEMES = [
  {
    name: '澄明',
    tint: [1.0, 1.0, 1.0],
    night:    { z: [0.003, 0.007, 0.022], h: [0.012, 0.020, 0.045] },
    twilight: { z: [0.030, 0.060, 0.180], h: [0.450, 0.320, 0.360] },
    golden:   { z: [0.090, 0.190, 0.460], h: [0.980, 0.640, 0.420] },
    day:      { z: [0.110, 0.280, 0.700], h: [0.660, 0.800, 0.960] },
    dusk:     { z: [0.050, 0.060, 0.220], h: [0.800, 0.300, 0.220] },
  },
  {
    name: '茜',
    tint: [1.0, 0.86, 0.72],
    night:    { z: [0.006, 0.005, 0.020], h: [0.030, 0.015, 0.030] },
    twilight: { z: [0.080, 0.050, 0.180], h: [0.850, 0.350, 0.220] },
    golden:   { z: [0.180, 0.140, 0.320], h: [1.000, 0.450, 0.150] },
    day:      { z: [0.140, 0.260, 0.550], h: [0.950, 0.800, 0.620] },
    dusk:     { z: [0.140, 0.040, 0.160], h: [0.950, 0.220, 0.100] },
  },
  {
    name: '薄紅',
    tint: [1.0, 0.9, 0.95],
    night:    { z: [0.012, 0.008, 0.035], h: [0.050, 0.030, 0.070] },
    twilight: { z: [0.120, 0.100, 0.300], h: [0.900, 0.550, 0.650] },
    golden:   { z: [0.250, 0.220, 0.500], h: [1.000, 0.700, 0.650] },
    day:      { z: [0.300, 0.420, 0.800], h: [0.920, 0.820, 0.900] },
    dusk:     { z: [0.220, 0.120, 0.380], h: [0.950, 0.500, 0.600] },
  },
  {
    name: '蒼',
    tint: [0.88, 0.98, 1.0],
    night:    { z: [0.000, 0.012, 0.022], h: [0.010, 0.040, 0.050] },
    twilight: { z: [0.020, 0.080, 0.160], h: [0.300, 0.500, 0.550] },
    golden:   { z: [0.050, 0.180, 0.350], h: [0.850, 0.750, 0.550] },
    day:      { z: [0.040, 0.300, 0.550], h: [0.600, 0.880, 0.920] },
    dusk:     { z: [0.030, 0.080, 0.200], h: [0.550, 0.400, 0.450] },
  },
];

// 一日のどの時刻に，どの場面の色になるか
const TIMELINE = [
  [0.0, 'night'], [4.6, 'night'], [5.4, 'twilight'], [6.3, 'golden'],
  [8.3, 'day'], [16.2, 'day'], [17.7, 'golden'], [18.4, 'dusk'],
  [19.3, 'twilight'], [20.4, 'night'], [24.0, 'night'],
];

let gfx;              // シェーダーを描く，小さめの画面
let cloudShader;
let resIndex = 0;
let hour = START_HOUR;
let themeIndex = 0;
let playing = false;
let azOffset = 0;     // 太陽・月の方角のずれ
let dragFrom = null;
let cnv;
let ui = {};

function canvasSize() {
  // 雲海は横長が映えるので 16:9 で画面に収める
  let w = windowWidth - 40;
  let h = windowHeight - 40;
  if (w / h > 16 / 9) w = (h * 16) / 9;
  else h = (w * 9) / 16;
  return [floor(w), floor(h)];
}

function buildBuffer() {
  if (gfx) gfx.remove();
  const s = RES_SCALES[resIndex];
  gfx = createGraphics(max(2, floor(width * s)), max(2, floor(height * s)), WEBGL);
  gfx.pixelDensity(1);
  gfx.noStroke();
  cloudShader = gfx.createShader(vert, frag);
}

// ---- 小さな道具 -------------------------------------------------
const mixArr = (a, b, t) => a.map((v, i) => v + (b[i] - v) * t);
const ease = (t) => t * t * (3 - 2 * t);
const sstep = (a, b, x) => ease(constrain((x - a) / (b - a), 0, 1));
const dirFrom = (az, el) => [cos(el) * sin(az), sin(el), cos(el) * cos(az)];

// ---- 時刻 → 光と空 ---------------------------------------------
function skyColors(h, theme) {
  for (let i = 0; i < TIMELINE.length - 1; i++) {
    const [h0, k0] = TIMELINE[i];
    const [h1, k1] = TIMELINE[i + 1];
    if (h >= h0 && h <= h1) {
      const t = ease((h - h0) / (h1 - h0));
      return {
        z: mixArr(theme[k0].z, theme[k1].z, t),
        h: mixArr(theme[k0].h, theme[k1].h, t),
      };
    }
  }
  return { z: theme.night.z, h: theme.night.h };
}

function lightingAt(h) {
  const theme = THEMES[themeIndex];

  // 太陽：6 時に昇り 18 時に沈む．朝は左手前，夕方は右手前に
  const sunEl = 1.2 * sin(((h - 6) / 12) * PI);
  const sunAz = ((h - 12) / 6) * 0.55 + azOffset;
  // 月：18 時に左から昇り 6 時に右へ沈む．画面に収まる低い弧を描く
  const hn = h < 12 ? h + 24 : h;
  const moonEl = 0.32 * sin(((hn - 18) / 12) * PI);
  const moonAz = ((hn - 24) / 6) * 0.6 + azOffset;

  const dayK = sstep(0.02, 0.75, sunEl);
  const nightK = 1 - sstep(-0.3, 0.0, sunEl);

  // 太陽の色：低いほど大気を長く通って赤くなる
  const low = [1.0, 0.55, 0.26];
  const high = [1.0, 0.94, 0.86];
  let sunCol = mixArr(low, high, sstep(0.0, 0.55, sunEl));
  const sunI = sstep(-0.12, 0.04, sunEl) * (3.0 + 0.6 * dayK);
  sunCol = sunCol.map((v, i) => v * theme.tint[i] * sunI);

  const moonI = sstep(-0.02, 0.12, moonEl) * nightK * 0.55;
  const moonCol = [0.62, 0.70, 0.90].map((v) => v * moonI);

  // 明るい方の光で雲を照らす
  const useSun = sunI * 0.25 >= moonI;
  const sky = skyColors(h, theme);

  return {
    lightDir: useSun ? dirFrom(sunAz, sunEl) : dirFrom(moonAz, moonEl),
    lightCol: useSun ? sunCol : moonCol,
    sunDir: dirFrom(sunAz, sunEl),
    sunDiscCol: sunCol.map((v) => v * sstep(-0.03, 0.01, sunEl)),
    moonDir: dirFrom(moonAz, moonEl),
    moonVis: sstep(-0.03, 0.02, moonEl) * (0.25 + 0.75 * nightK),
    zenith: sky.z,
    horizon: sky.h,
    warm: (1 - dayK * 0.6) * (1 - nightK),
    stars: sstep(-0.06, -0.3, sunEl),
    exposure: 0.68 + (2.1 - 0.68) * nightK,
  };
}

function phaseName(h) {
  if (h < 4.5 || h >= 20.5) return '夜';
  if (h < 5.6) return '薄明';
  if (h < 6.6) return '日の出';
  if (h < 10) return '朝';
  if (h < 15) return '昼';
  if (h < 17.4) return '午後';
  if (h < 18.4) return '夕焼け';
  return '黄昏';
}

// ---- UI ------------------------------------------------------
function buildUI() {
  const bar = document.createElement('div');
  bar.className = 'ui';
  bar.innerHTML = `
    <button class="play" title="時間を流す (t)">▶</button>
    <input class="gauge" type="range" min="0" max="24" step="0.01" />
    <span class="clock"></span>
    <span class="phase"></span>
    <button class="theme" title="空の配色 (p / クリック)"></button>
  `;
  document.body.appendChild(bar);
  ui.bar = bar;
  ui.play = bar.querySelector('.play');
  ui.gauge = bar.querySelector('.gauge');
  ui.clock = bar.querySelector('.clock');
  ui.phase = bar.querySelector('.phase');
  ui.theme = bar.querySelector('.theme');

  ui.gauge.value = hour;
  ui.gauge.addEventListener('input', () => (hour = parseFloat(ui.gauge.value)));
  ui.play.addEventListener('click', togglePlay);
  ui.theme.addEventListener('click', nextTheme);
  placeUI();
  ['mousemove', 'pointerdown', 'keydown', 'touchstart'].forEach((e) =>
    window.addEventListener(e, wakeUI)
  );
  wakeUI();
  updateUI();
}

function placeUI() {
  const r = cnv.elt.getBoundingClientRect();
  ui.bar.style.left = `${r.left + r.width / 2}px`;
  ui.bar.style.top = `${r.bottom - 16}px`;
}

let lastActive = 0;
function wakeUI() {
  lastActive = millis();
  ui.bar.classList.remove('idle');
}

function updateUI() {
  // しばらく触らないとゲージは消える（作品を邪魔しない）
  if (millis() - lastActive > 3000 && !ui.bar.matches(':hover')) ui.bar.classList.add('idle');
  const hh = floor(hour) % 24;
  const mm = floor((hour % 1) * 60);
  ui.clock.textContent = `${nf(hh, 2)}:${nf(mm, 2)}`;
  ui.phase.textContent = phaseName(hour);
  ui.theme.textContent = THEMES[themeIndex].name;
  ui.play.textContent = playing ? '❚❚' : '▶';
  if (document.activeElement !== ui.gauge) ui.gauge.value = hour;
}

function togglePlay() {
  playing = !playing;
  updateUI();
}

function nextTheme() {
  themeIndex = (themeIndex + 1) % THEMES.length;
  updateUI();
}

// ---- p5 ------------------------------------------------------
function setup() {
  const [w, h] = canvasSize();
  cnv = createCanvas(w, h);
  pixelDensity(1);
  buildBuffer();
  buildUI();

  cnv.mousePressed(() => {
    dragFrom = { x: mouseX, y: mouseY, az: azOffset, moved: false };
  });
}

function draw() {
  if (playing) {
    hour = (hour + (deltaTime / 1000) * (24 / DAY_SECONDS)) % 24;
  }
  updateUI();

  const L = lightingAt(hour);
  gfx.shader(cloudShader);
  cloudShader.setUniform('uResolution', [gfx.width, gfx.height]);
  cloudShader.setUniform('uTime', millis() / 1000);
  cloudShader.setUniform('uLightDir', L.lightDir);
  cloudShader.setUniform('uLightCol', L.lightCol);
  cloudShader.setUniform('uSunDir', L.sunDir);
  cloudShader.setUniform('uSunDiscCol', L.sunDiscCol);
  cloudShader.setUniform('uMoonDir', L.moonDir);
  cloudShader.setUniform('uMoonVis', L.moonVis);
  cloudShader.setUniform('uZenith', L.zenith);
  cloudShader.setUniform('uHorizon', L.horizon);
  cloudShader.setUniform('uWarm', L.warm);
  cloudShader.setUniform('uStars', L.stars);
  cloudShader.setUniform('uExposure', L.exposure);
  cloudShader.setUniform('uCoverage', COVERAGE);
  cloudShader.setUniform('uSpeed', FLIGHT_SPEED);
  gfx.plane(gfx.width, gfx.height);

  // 小さく描いた絵を，なめらかに引き伸ばして表示する
  drawingContext.imageSmoothingEnabled = true;
  drawingContext.imageSmoothingQuality = 'high';
  image(gfx, 0, 0, width, height);
}

function mouseDragged() {
  if (!dragFrom) return;
  if (abs(mouseX - dragFrom.x) + abs(mouseY - dragFrom.y) > 4) dragFrom.moved = true;
  azOffset = dragFrom.az + ((mouseX - dragFrom.x) / width) * 1.5;
}

function mouseReleased() {
  // 動かさずに離したら「クリック」として配色を切り替える
  if (dragFrom && !dragFrom.moved) nextTheme();
  dragFrom = null;
}

function windowResized() {
  const [w, h] = canvasSize();
  resizeCanvas(w, h);
  buildBuffer();
  placeUI();
}

function keyPressed() {
  if (key === 't') togglePlay();
  if (key === 'p') nextTheme();

  if (key === 'q') {
    resIndex = (resIndex + 1) % RES_SCALES.length;
    buildBuffer();
  }

  if (key === 's') {
    saveGif('sea-of-clouds', 5);
  }

  if (key === 'c') {
    saveCanvas('sea-of-clouds', 'jpg');
  }
}
```

```css:style.css
html,
body {
  margin: 0;
  padding: 0;
  background: #05070c;
}

body {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

canvas {
  display: block;
}

/* ---- 時刻ゲージ ---- */
.ui {
  position: absolute;
  transform: translate(-50%, -100%);
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 14px;
  border-radius: 999px;
  background: rgba(8, 12, 22, 0.42);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  color: rgba(255, 255, 255, 0.9);
  font: 13px/1 'Hiragino Sans', 'Noto Sans JP', system-ui, sans-serif;
  letter-spacing: 0.04em;
  user-select: none;
  white-space: nowrap;
  transition: opacity 0.6s;
}

.ui.idle {
  opacity: 0;
}

.ui button {
  border: 1px solid rgba(255, 255, 255, 0.3);
  background: rgba(255, 255, 255, 0.08);
  color: inherit;
  font: inherit;
  border-radius: 999px;
  padding: 5px 11px;
  cursor: pointer;
}

.ui button:hover {
  background: rgba(255, 255, 255, 0.18);
}

.ui .play {
  width: 34px;
  padding: 5px 0;
  font-size: 11px;
}

.ui .clock {
  font-variant-numeric: tabular-nums;
  min-width: 3.2em;
}

.ui .phase {
  min-width: 3.5em;
  opacity: 0.75;
}

/* 一日の空の色をそのままゲージのトラックに */
.gauge {
  -webkit-appearance: none;
  appearance: none;
  width: min(36vw, 340px);
  height: 6px;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  background: linear-gradient(
    to right,
    #0a0f2a 0%,
    #0a0f2a 18%,
    #6a4a78 22.5%,
    #f0915a 26%,
    #8fb8e8 34%,
    #5c9be0 50%,
    #8fb8e8 66%,
    #f07a3c 73.5%,
    #8a3048 76.5%,
    #2a2050 80.5%,
    #0a0f2a 85%,
    #0a0f2a 100%
  );
}

.gauge::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.7);
}

.gauge::-moz-range-thumb {
  width: 16px;
  height: 16px;
  border: none;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 8px rgba(255, 255, 255, 0.7);
}
```

# 17.7 重いときは

| 方法 | やり方 | 効果 |
| --- | --- | --- |
| 画質を下げる | `RES_SCALES` を `[0.35, 0.5, 0.75]` に | 一番効く |
| 歩数を減らす | 雲のループの `180` を `120` に | 遠くの雲が少し欠ける |
| 小さな粒の範囲を狭める | `bool lod = t < 85.0;` の `85.0` を `50.0` に | 遠くの雲のこぶが減る |
| ライトマーチを減らす | `lightMarch` の `6` を `4` に | 影が少し甘くなる |

雲のシェーダーの重さは，**「ピクセル数 × 雲の中の歩数 × 1歩ごとのライトマーチの歩数 × 粒を調べる数（9マス × 3階層）」** の掛け算です．どれか1つを半分にするだけで，全体がかなり軽くなります．

# まとめ

* 重いシェーダーは小さなバッファに描いて，`image()` で引き伸ばす
* バラバラの速さの `sin` を重ねると，機械的でない自然な揺れになる
* 光にテーマの色味を掛けると，空と雲の色がまとめて変わる
* クリックとドラッグは「どれだけ動いたか」で見分ける
* 時刻のゲージは HTML の部品で作り，作品の邪魔をしないように自動で隠す

これで雲海の完成です．第2部の海から，ずいぶん遠くまで来ましたね．本当におつかれさまでした！🎉
