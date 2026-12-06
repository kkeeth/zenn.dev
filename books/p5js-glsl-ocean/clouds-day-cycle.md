---
title: "ステップ16: 一日を巡らせる ─ 朝焼けから月夜まで"
---

前の章で，朝焼けの雲海が完成しました．この章では **時刻** を動かせるようにして，雲海の一日を巡らせます．

![朝・昼・夕・夜の雲海](/images/books/p5js-glsl-ocean/17_cloud_day.jpg)

左上から，朝焼け（6:30），昼（12:00），夕暮れ（18:10），月夜（23:00）です．**シェーダーの雲の計算は1行も変えずに**，光の向きと色，空の色を変えるだけで，これだけ表情が変わります．

# 16.1 時刻から決まるものは JavaScript で計算する

時刻によって変わるのは，次のようなものです．

* 太陽の位置と，光の色・明るさ
* 月の位置と見え方
* 空の色（天頂と地平線）
* 星の見え方
* 露出（夜は明るめに）

これらは **画面のどのピクセルでも同じ値** です．シェーダーの中で計算すると，同じ計算を何十万ピクセル分も繰り返すことになってしまいます．そこで，**JavaScript 側で1フレームに1回だけ計算して，uniform でシェーダーに渡す** ことにします．

# 16.2 シェーダー側：定数を uniform に

これまで `#define` や `const` で決めていた太陽や空の色を，uniform に置き換えます．

```diff glsl
-#define SUN_DIR normalize(vec3(-0.35, 0.12, 1.0))
-const vec3 SUN_COL = vec3(2.9, 1.9, 1.1);      // 太陽の光の色（明るさ込み）
-const vec3 ZENITH  = vec3(0.09, 0.19, 0.46);   // 天頂の色
-const vec3 HORIZON = vec3(0.98, 0.64, 0.42);   // 地平線の色
-#define WARM 0.9                                // 太陽側の地平線の暖かさ
-#define EXPOSURE 0.68                           // 露出
+// 時刻から決まる光と空の色は，JavaScript 側で計算して受け取る
+uniform vec3  uLightDir;    // 雲を照らす光の向き（昼は太陽，夜は月）
+uniform vec3  uLightCol;    // その光の色
+uniform vec3  uSunDir;      // 太陽の向き（円盤と地平線の暖かさ用）
+uniform vec3  uSunDiscCol;  // 太陽の円盤の色
+uniform vec3  uMoonDir;     // 月の向き
+uniform float uMoonVis;     // 月の見え方（0〜1）
+uniform vec3  uZenith;      // 天頂の色
+uniform vec3  uHorizon;     // 地平線の色
+uniform float uWarm;        // 太陽側の地平線の暖かさ
+uniform float uStars;       // 星の見え方（0〜1）
+uniform float uExposure;    // 露出
+
+// これまでの名前のまま使えるように
+#define SUN_DIR  uLightDir
+#define SUN_COL  uLightCol
+#define ZENITH   uZenith
+#define HORIZON  uHorizon
+#define WARM     uWarm
+#define EXPOSURE uExposure
```

後半の `#define` がちょっとした工夫です．`#define SUN_DIR uLightDir` と書くと，コードの中の `SUN_DIR` が全部 `uLightDir` に置き換わります．これで，これまで書いてきた雲や海のコードを **1行も書き換えずに** uniform を使えます．

## 「光」と「太陽」を分ける

ひとつ注意があります．夜は **月が雲を照らす** ので，「雲を照らす光」（`uLightDir`）は，昼は太陽，夜は月になります．一方，太陽の円盤や，太陽側の地平線の暖かさは，夜でも **本物の太陽の向き** で計算しないとおかしくなります．

そこで，この2か所だけは `uSunDir` を使うように書き換えます．

```diff glsl
-  float sideK = pow(max(dot(normalize(vec3(rd.x, 0.0, rd.z)), normalize(vec3(SUN_DIR.x, 0.0, SUN_DIR.z))), 0.0), 3.0);
+  float sideK = pow(max(dot(normalize(vec3(rd.x, 0.0, rd.z)), normalize(vec3(uSunDir.x, 0.0, uSunDir.z))), 0.0), 3.0);
```

```diff glsl
 vec3 sunDisc(vec3 rd) {
-  float sd = dot(rd, SUN_DIR);
-  return SUN_COL * smoothstep(0.99955, 0.99975, sd) * 14.0;
+  float sd = dot(rd, uSunDir);
+  return uSunDiscCol * smoothstep(0.99955, 0.99975, sd) * 14.0;
 }
```

# 16.3 JavaScript 側：太陽と月の通り道

ここからは JavaScript です．時刻 `h`（0〜24 の数）から，太陽の向きを計算します．

```js
const dirFrom = (az, el) => [cos(el) * sin(az), sin(el), cos(el) * cos(az)];
```

`dirFrom` は「方角（`az`）」と「高さの角度（`el`）」から，向きのベクトルを作る関数です．第2部のステップ10で，マウスの角度からカメラの向きを作ったのと同じ式です．

```js
  // 太陽：6 時に昇り 18 時に沈む．朝は左手前，夕方は右手前に
  const sunEl = 1.2 * sin(((h - 6) / 12) * PI);
  const sunAz = ((h - 12) / 6) * 0.55;
```

* `sin(((h - 6) / 12) * PI)`：6時に 0，12時に 1，18時に 0，夜はマイナスになる波．これで太陽の高さを作ります．`1.2` を掛けているので，昼の太陽はかなり高く（画面の外まで）昇ります
* 方角は時刻に比例して動かします．12時に正面（0），朝はマイナス（左），夕方はプラス（右）

月は，画面に収まるように **低い弧** を描かせます．

```js
  // 月：18 時に左から昇り 6 時に右へ沈む．画面に収まる低い弧を描く
  const hn = h < 12 ? h + 24 : h;
  const moonEl = 0.32 * sin(((hn - 18) / 12) * PI);
  const moonAz = ((hn - 24) / 6) * 0.6;
```

`hn` は，「0時〜12時」を「24時〜36時」として扱うための工夫です．こうすると，18時から翌朝6時までが 18〜30 のひと続きの数になって，太陽と同じ式で計算できます．

# 16.4 光の色と明るさ

```js
  const dayK = sstep(0.02, 0.75, sunEl);          // 昼らしさ
  const nightK = 1 - sstep(-0.3, 0.0, sunEl);     // 夜らしさ

  // 太陽の色：低いほど大気を長く通って赤くなる
  const low = [1.0, 0.55, 0.26];
  const high = [1.0, 0.94, 0.86];
  let sunCol = mixArr(low, high, sstep(0.0, 0.55, sunEl));
  const sunI = sstep(-0.12, 0.04, sunEl) * (3.0 + 0.6 * dayK);
  sunCol = sunCol.map((v) => v * sunI);
```

`sstep` と `mixArr` は，GLSL の `smoothstep` と `mix` を JavaScript で書いた小さな道具です（完成コードの「小さな道具」のところにあります）．

* 太陽が低いときはオレンジ（`low`），高いときは白っぽい色（`high`）．朝日や夕日が赤いのは，低い太陽の光が **大気の中を長く通ってくる** あいだに，青い光が散らばって失われるからです
* 明るさ `sunI` は，太陽が地平線の少し下（`-0.12`）から少し上（`0.04`）にかけて 0 → 3 に増えます．太陽が沈んでも，すぐには真っ暗にならないようにしています

月の光は，青白く，ずっと弱くします．

```js
  const moonI = sstep(-0.02, 0.12, moonEl) * nightK * 0.55;
  const moonCol = [0.62, 0.70, 0.90].map((v) => v * moonI);

  // 明るい方の光で雲を照らす
  const useSun = sunI * 0.25 >= moonI;
```

雲を照らす光は1つだけなので，太陽と月のうち **明るいほう** を選びます．`sunI * 0.25` と，太陽を少し不利にして比べているのは，夕暮れの終わりに月へ早めに切り替えるためです．

# 16.5 空の色のタイムライン

空の色は，時刻ごとに **いくつかの場面の色を決めておき，その間をなめらかにつなぐ** 方法で作ります．アニメーションの「キーフレーム」と同じ考え方です．

```js
// 5 つの場面ごとに，天頂の色 z と地平線の色 h を決めておく（リニア値）
const SKY = {
  night:    { z: [0.003, 0.007, 0.022], h: [0.012, 0.020, 0.045] },
  twilight: { z: [0.030, 0.060, 0.180], h: [0.450, 0.320, 0.360] },
  golden:   { z: [0.090, 0.190, 0.460], h: [0.980, 0.640, 0.420] },
  day:      { z: [0.110, 0.280, 0.700], h: [0.660, 0.800, 0.960] },
  dusk:     { z: [0.050, 0.060, 0.220], h: [0.800, 0.300, 0.220] },
};

// 一日のどの時刻に，どの場面の色になるか
const TIMELINE = [
  [0.0, 'night'], [4.6, 'night'], [5.4, 'twilight'], [6.3, 'golden'],
  [8.3, 'day'], [16.2, 'day'], [17.7, 'golden'], [18.4, 'dusk'],
  [19.3, 'twilight'], [20.4, 'night'], [24.0, 'night'],
];
```

* `SKY`：夜・薄明・日の出（日の入り）・昼・黄昏の5つの場面の色．`golden` の色は，前の章までの `ZENITH` と `HORIZON` と同じです
* `TIMELINE`：「何時に，どの場面か」の表．たとえば 5.4時に薄明，6.3時に日の出の色になります

```js
function skyColors(h) {
  for (let i = 0; i < TIMELINE.length - 1; i++) {
    const [h0, k0] = TIMELINE[i];
    const [h1, k1] = TIMELINE[i + 1];
    if (h >= h0 && h <= h1) {
      const t = ease((h - h0) / (h1 - h0));
      return {
        z: mixArr(SKY[k0].z, SKY[k1].z, t),
        h: mixArr(SKY[k0].h, SKY[k1].h, t),
      };
    }
  }
  return { z: SKY.night.z, h: SKY.night.h };
}
```

今の時刻 `h` が，表のどの2行の間にあるかを探して，その2つの場面の色を混ぜます．`ease` で混ぜ方をなめらかにしているので，場面の切り替わりがカクッとしません．

色を数式で作ろうとすると難しいですが，**「この時刻はこの色」と表に書いておけば，あとは混ぜるだけ**．色の調整も，表の数字を変えるだけでできます．

# 16.6 露出 ─ 夜は目が慣れる

```js
    exposure: 0.68 + (2.1 - 0.68) * nightK,
```

夜は光が昼の何十分の一にもなるので，そのままでは真っ暗です．そこで，夜になるほど露出を上げています．カメラが暗い場所で自動的に明るく撮ろうとするのや，人の目が暗さに慣れていくのと同じです．

`lightingAt(h)` は，ここまでの値をまとめて返す関数です．全体は完成コードで見てください．

# 16.7 星

夜空には星をちりばめます．

```glsl
// 星と，うっすらとした天の川
vec3 stars(vec3 rd) {
  if (uStars <= 0.0 || rd.y <= 0.0) return vec3(0.0);
  vec3 p = rd * 130.0;
  vec3 id = floor(p);
  vec3 f = fract(p) - 0.5;
  float h = hash13(id);
  vec3 col = vec3(0.0);
  if (h > 0.991) {                                  // 100 マスに 1 つくらいだけ星を置く
```

星の置き方は，前の章の「マス目に粒を置く」のと同じ考え方です．

* `rd * 130.0`：レイの向きを 130 倍して，**空間をサイコロ状のマス目に区切ります**．向きが同じなら同じマスに入るので，星は空に固定されます
* `hash13(id)`：マスごとのでたらめな数．これが 0.991 より大きいマス（約 1%）にだけ星を置きます

```glsl
    vec3 off = (vec3(hash13(id + 1.7), hash13(id + 3.1), hash13(id + 7.3)) - 0.5) * 0.5;
    float dd = length(f - off);
    float b = (h - 0.991) / 0.009;                  // 明るさの個性
    float tw = 0.65 + 0.35 * sin(uTime * (1.5 + h * 4.0) + h * 300.0);   // またたき
    vec3 tint = mix(vec3(0.7, 0.8, 1.0), vec3(1.0, 0.85, 0.7), hash13(id + 9.9));
    col = tint * exp(-dd * dd * 22.0) * (0.15 + b * b * 1.4) * tw;
  }
```

* `off`：星の位置をマスの中でずらして，マス目に並んで見えないようにする
* `exp(-dd * dd * 22.0)`：中心ほど明るい，ぼんやりした光の点
* `b`：`h` が 0.991〜1.0 のどこにあるかで，星ごとの明るさを変える．`b * b` と2乗しているので，**明るい星は少なく，暗い星は多く** なります（本物の星空もそうです）
* `tw`：星ごとに速さの違う `sin` で，またたかせる
* `tint`：青白い星から，オレンジっぽい星まで

最後に，うっすらとした天の川を足します．

```glsl
  float band = exp(-pow(dot(rd, normalize(vec3(0.55, 0.35, -0.75))) * 3.2, 2.0));
  col += vec3(0.05, 0.06, 0.09) * band * smoothstep(0.35, 0.75, fbm2(rd.xz / (rd.y + 0.3) * 3.0, 4));
  return col * uStars * smoothstep(0.0, 0.25, rd.y);
}
```

`dot(rd, ある向き)` が 0 に近いところ，つまり **その向きに垂直な大きな円** に沿って帯を作り，ノイズでまだらにしています．

# 16.8 月

```glsl
// 月：うっすら模様のある円盤と，まわりの光の輪
vec3 moon(vec3 rd, vec3 c) {
  if (uMoonVis <= 0.0) return c;
  float md = dot(rd, uMoonDir);
  c += vec3(0.55, 0.65, 0.9) * (0.10 * pow(max(md, 0.0), 900.0) + 0.02 * pow(max(md, 0.0), 40.0)) * uMoonVis;
```

まず，太陽と同じように `dot` + `pow` で，月のまわりの **光の輪** を作ります．

```glsl
  float R = 0.024;                                  // 月の見かけの半径（ラジアン）
  if (md > cos(R * 1.1)) {
    vec3 mr = normalize(cross(vec3(0.0, 1.0, 0.0), uMoonDir));
    vec3 mu = cross(uMoonDir, mr);
    vec2 lp = vec2(dot(rd, mr), dot(rd, mu)) / sin(R);   // 月の円盤の上の 2D 座標
```

月の表面に模様を描くには，**月の円盤の上の 2D 座標** が必要です．

* `mr`, `mu`：月の方向に垂直な「右」と「上」の向き．ステップ7でカメラの `right` と `up` を `cross` で作ったのと同じやり方です
* `lp`：レイの向きを「右」と「上」に分解した量．月の中心で `(0, 0)`，月の縁で長さ 1 になるように，月の半径 `sin(R)` で割っています

これで，月の円盤の上でステップ2のような 2D の絵が描けます．

```glsl
    float r2 = dot(lp, lp);
    float a = 1.0 - smoothstep(0.86, 1.0, sqrt(r2));
    float maria = fbm2(lp * 1.7 + vec2(3.1, 1.3), 4);   // 月の「海」の暗い模様
    float limb = sqrt(max(1.0 - r2, 0.0));               // 縁ほど少し暗く
    vec3 ms = vec3(0.96, 0.94, 0.88) * (0.62 + 0.38 * smoothstep(0.38, 0.62, maria)) * (0.7 + 0.3 * limb);
    c = mix(c, ms * 1.6, a * uMoonVis);
  }
  return c;
}
```

* `a`：円盤の形（縁を少しぼかした円）
* `maria`：ノイズで描いた，月の **「海」**（表面の暗い模様）
* `limb`：月を球だと思ったときの「表面の傾き」．中心で 1，縁で 0 になるので，縁ほど少し暗くして丸みを出します

星と月は，空の部分で次のように足します．

```diff glsl
   } else {
+    col += stars(rd);
     col = cirrus(rd, col);
+    col = moon(rd, col);
     col += sunDisc(rd);
```

星は巻雲の **前** に足すので，巻雲の後ろに隠れます．月は巻雲の **後** なので，巻雲の手前に見えます（本当は月も巻雲より遠いのですが，月がよく見えるほうがきれいなので，こうしています）．

# 16.9 完成コード

今回は JavaScript 側も大きく変わったので，`sketch.js` の全体です．

* `t` キー：時間の再生 / 停止
* `←` `→` キー：時刻を 30 分ずつ動かす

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
#define COVERAGE 0.66     // 雲の量．下げると粒がまばらになり，海が見えやすくなる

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

  // カメラ：雲の層（高さ 0〜4）より上の，高さ 7.2 を飛ぶ
  vec3 ro = vec3(0.0, 7.2, uTime * 0.9);
  vec3 target = ro + vec3(0.0, -0.11, 1.0);
  vec3 forward = normalize(target - ro);
  vec3 right = normalize(cross(vec3(0.0, 1.0, 0.0), forward));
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
let START_HOUR  = 6.5;   // 起動時の時刻（0〜24）
let DAY_SECONDS = 120;   // 一日が何秒で巡るか

// ---- 空の色 -----------------------------------------------------
// 5 つの場面ごとに，天頂の色 z と地平線の色 h を決めておく（リニア値）
const SKY = {
  night:    { z: [0.003, 0.007, 0.022], h: [0.012, 0.020, 0.045] },
  twilight: { z: [0.030, 0.060, 0.180], h: [0.450, 0.320, 0.360] },
  golden:   { z: [0.090, 0.190, 0.460], h: [0.980, 0.640, 0.420] },
  day:      { z: [0.110, 0.280, 0.700], h: [0.660, 0.800, 0.960] },
  dusk:     { z: [0.050, 0.060, 0.220], h: [0.800, 0.300, 0.220] },
};

// 一日のどの時刻に，どの場面の色になるか
const TIMELINE = [
  [0.0, 'night'], [4.6, 'night'], [5.4, 'twilight'], [6.3, 'golden'],
  [8.3, 'day'], [16.2, 'day'], [17.7, 'golden'], [18.4, 'dusk'],
  [19.3, 'twilight'], [20.4, 'night'], [24.0, 'night'],
];

let myShader;
let hour = START_HOUR;
let playing = true;

// ---- 小さな道具 -------------------------------------------------
const mixArr = (a, b, t) => a.map((v, i) => v + (b[i] - v) * t);
const ease = (t) => t * t * (3 - 2 * t);
const sstep = (a, b, x) => ease(constrain((x - a) / (b - a), 0, 1));
const dirFrom = (az, el) => [cos(el) * sin(az), sin(el), cos(el) * cos(az)];

// ---- 時刻 → 空の色 ---------------------------------------------
function skyColors(h) {
  for (let i = 0; i < TIMELINE.length - 1; i++) {
    const [h0, k0] = TIMELINE[i];
    const [h1, k1] = TIMELINE[i + 1];
    if (h >= h0 && h <= h1) {
      const t = ease((h - h0) / (h1 - h0));
      return {
        z: mixArr(SKY[k0].z, SKY[k1].z, t),
        h: mixArr(SKY[k0].h, SKY[k1].h, t),
      };
    }
  }
  return { z: SKY.night.z, h: SKY.night.h };
}

// ---- 時刻 → 光 -------------------------------------------------
function lightingAt(h) {
  // 太陽：6 時に昇り 18 時に沈む．朝は左手前，夕方は右手前に
  const sunEl = 1.2 * sin(((h - 6) / 12) * PI);
  const sunAz = ((h - 12) / 6) * 0.55;
  // 月：18 時に左から昇り 6 時に右へ沈む．画面に収まる低い弧を描く
  const hn = h < 12 ? h + 24 : h;
  const moonEl = 0.32 * sin(((hn - 18) / 12) * PI);
  const moonAz = ((hn - 24) / 6) * 0.6;

  const dayK = sstep(0.02, 0.75, sunEl);          // 昼らしさ
  const nightK = 1 - sstep(-0.3, 0.0, sunEl);     // 夜らしさ

  // 太陽の色：低いほど大気を長く通って赤くなる
  const low = [1.0, 0.55, 0.26];
  const high = [1.0, 0.94, 0.86];
  let sunCol = mixArr(low, high, sstep(0.0, 0.55, sunEl));
  const sunI = sstep(-0.12, 0.04, sunEl) * (3.0 + 0.6 * dayK);
  sunCol = sunCol.map((v) => v * sunI);

  const moonI = sstep(-0.02, 0.12, moonEl) * nightK * 0.55;
  const moonCol = [0.62, 0.70, 0.90].map((v) => v * moonI);

  // 明るい方の光で雲を照らす
  const useSun = sunI * 0.25 >= moonI;
  const sky = skyColors(h);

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

// ---- p5 ------------------------------------------------------
function setup() {
  createCanvas(960, 540, WEBGL);
  pixelDensity(1);
  noStroke();
  myShader = createShader(vert, frag);
}

function draw() {
  if (playing) {
    hour = (hour + (deltaTime / 1000) * (24 / DAY_SECONDS)) % 24;
  }

  const L = lightingAt(hour);
  shader(myShader);
  myShader.setUniform('uResolution', [width, height]);
  myShader.setUniform('uTime', millis() / 1000);
  myShader.setUniform('uLightDir', L.lightDir);
  myShader.setUniform('uLightCol', L.lightCol);
  myShader.setUniform('uSunDir', L.sunDir);
  myShader.setUniform('uSunDiscCol', L.sunDiscCol);
  myShader.setUniform('uMoonDir', L.moonDir);
  myShader.setUniform('uMoonVis', L.moonVis);
  myShader.setUniform('uZenith', L.zenith);
  myShader.setUniform('uHorizon', L.horizon);
  myShader.setUniform('uWarm', L.warm);
  myShader.setUniform('uStars', L.stars);
  myShader.setUniform('uExposure', L.exposure);
  plane(width, height);
}

function keyPressed() {
  if (key === 't') playing = !playing;          // 時間の再生 / 停止
  if (keyCode === RIGHT_ARROW) hour = (hour + 0.5) % 24;
  if (keyCode === LEFT_ARROW) hour = (hour + 23.5) % 24;
}
```

# やってみよう

* `DAY_SECONDS` を `30` にして，一日を 30 秒で巡らせる
* `START_HOUR` を `18.0` にして，夕暮れから始める
* `TIMELINE` の `[8.3, 'day']` を `[8.3, 'golden']` に変えると？（朝焼けが長く続きます）
* `SKY.dusk` の色を変えて，紫の夕暮れを作ってみる

# まとめ

* どのピクセルでも同じ値は，JavaScript で1回だけ計算して uniform で渡す
* `#define` で名前を置き換えると，既存のコードを書き換えずに済む
* 太陽の高さは `sin`，方角は時刻に比例．`hn` の工夫で月も同じ式で
* 空の色は「この時刻はこの色」の表を作り，間を混ぜる（キーフレーム）
* 星も「マス目に1つ」．月の模様は，月の円盤の上の 2D 座標で描く

次の章が第3部の最後です．時刻のゲージや配色の切り替えなどの **操作** をつけ，軽量化もして，作品として仕上げます．
