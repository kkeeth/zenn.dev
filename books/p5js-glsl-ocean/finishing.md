---
title: "ステップ10: 仕上げ ─ 夕焼けとマウス操作"
free: true
---

海は完成しました！最後に，**作品** として仕上げていきます．

* マウスドラッグで見回せるようにする
* 夕焼けバージョンを作る
* 色の仕上げ（トーンマッピング・ビネット）
* 重いときの対処と，作品のシェア

![夕焼けの海](/images/books/p5js-glsl-ocean/11_sunset.png)

# 10.1 マウスで見回す

これまでカメラは常に正面を向いていました．マウスでドラッグして，好きな方向を見られるようにしましょう．

## JavaScript 側

カメラの向きを「左右の角度（yaw）」と「上下の角度（pitch）」で持っておき，ドラッグした量だけ変えます．

```js
let look = { yaw: 0.0, pitch: -0.08 };

function mouseDragged() {
  look.yaw += movedX * 0.005;
  look.pitch = constrain(look.pitch - movedY * 0.005, -0.6, 0.4);
}
```

* `movedX` / `movedY`：前のフレームからマウスが動いた量（p5.js の組み込み変数）
* `constrain`：上下の角度は，真下や真上を向きすぎないように範囲を制限

そして `draw()` の中で，シェーダーに渡します．

```diff js
 function draw() {
   shader(myShader);
   myShader.setUniform('uResolution', [width, height]);
   myShader.setUniform('uTime', millis() / 1000);
+  myShader.setUniform('uLook', [look.yaw, look.pitch]);
   plane(width, height);
 }
```

## シェーダー側

受け取った角度から，カメラが見る方向を作ります．ステップ9の完成コードからの差分です．

```diff glsl
 uniform vec2 uResolution;
 uniform float uTime;
+uniform vec2 uLook;   // x: 左右の向き, y: 上下の向き（ラジアン）
```

```diff glsl
   // カメラ
   vec3 ro = vec3(0.0, 3.0, uTime * 1.5);           // カメラの位置
-  vec3 target = ro + vec3(0.0, -0.12, 1.0);        // 見ている点
+  float yaw = uLook.x;
+  float pitch = uLook.y;
+  vec3 lookDir = vec3(sin(yaw) * cos(pitch), sin(pitch), cos(yaw) * cos(pitch));
+  vec3 target = ro + lookDir;
```

ここは **角度 → 向き（矢印）** の変換です．

* `yaw = 0, pitch = 0` → `(0, 0, 1)`：まっすぐ前
* `yaw` を増やす → `sin(yaw)` が増えて右を向く
* `pitch` を増やす → `sin(pitch)` が増えて上を向く

`sin` と `cos` は波を作るだけでなく，**角度から向きを作る** のにも使えるんです．円周上の点が `(cos, sin)` で表せる，という高校数学の話がここで役に立ちます．

# 10.2 夕焼けにする

色を変えるだけで，雰囲気はがらっと変わります．青空版から変えたのは次の部分だけです．

## 太陽を低くする

```diff glsl
-#define SUN_DIR normalize(vec3(0.0, 0.18, 1.0))
+#define SUN_DIR normalize(vec3(0.0, 0.06, 1.0))
```

`0.18` → `0.06` で，太陽が地平線の近くまで下がります．

## 空の色

```diff glsl
 vec3 skyColor(vec3 rd) {
   float y = max(rd.y, 0.0);
-  vec3 col = mix(vec3(0.80, 0.86, 0.92), vec3(0.18, 0.40, 0.75), pow(y, 0.6));
+  vec3 horizon = vec3(1.00, 0.55, 0.30);   // 夕焼けの地平線
+  vec3 zenith = vec3(0.10, 0.12, 0.35);    // 夕焼けの天頂
+  vec3 col = mix(horizon, zenith, pow(y, 0.5));
   float sun = max(dot(rd, SUN_DIR), 0.0);
-  col += vec3(1.0, 0.85, 0.6) * pow(sun, 2000.0) * 3.0; // 太陽の本体
-  col += vec3(1.0, 0.7, 0.4) * pow(sun, 64.0) * 0.3;    // 太陽のまわりの光
+  col += vec3(1.0, 0.75, 0.45) * pow(sun, 2000.0) * 3.0;
+  col += vec3(1.0, 0.45, 0.15) * pow(sun, 16.0) * 0.5;
   return col;
 }
```

太陽のまわりのにじみを広く（`64.0` → `16.0`）・強く・赤くしています．夕日は大気をたくさん通ってくるので，にじみが大きく赤くなるんです．

## 水の色と泡

`shadeOcean` の中を次のように変えます．

```diff glsl
-  vec3 deep = vec3(0.01, 0.06, 0.12);
-  vec3 shallow = vec3(0.05, 0.30, 0.32);
+  vec3 deep = vec3(0.02, 0.03, 0.08);
+  vec3 shallow = vec3(0.10, 0.20, 0.25);
```

```diff glsl
   float foam = smoothstep(0.55, 0.8, hNorm);
-  col = mix(col, vec3(0.9, 0.95, 1.0), foam * 0.5);
+  col = mix(col, vec3(0.75, 0.55, 0.45), foam * 0.4);
```

夕方は光が少ないので，水の色を暗めにします．泡も真っ白だと浮いてしまうので，夕日に染まったオレンジがかった色にしています．

:::message
**空の色を変えると，海の色も自動で変わる** ことに気づきましたか？反射（`reflect` → `skyColor`）と霧（`skyColor`）で空の色を使っているからです．ちゃんと物理的なしくみで描くと，こういう「つじつま」が勝手に合うのが気持ちいいところです．
:::

# 10.3 色の仕上げ

## トーンマッピング

太陽やハイライトは，光を足し算しているので，色の値が 1.0 を大きく超えることがあります．画面は 1.0 以上を表示できないので，そのままだと **真っ白に飛んで** しまいます．

`main()` の最後，`gl_FragColor` の直前に足します．

```diff glsl
     col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
   }
 
+  // 仕上げ1：トーンマッピング（明るすぎる部分をなめらかに抑える）
+  col = 1.0 - exp(-col * 1.4);
+
   gl_FragColor = vec4(col, 1.0);
```

`1.0 - exp(-x)` は，

* x が小さいときは，ほぼ x に比例して増える
* x が大きくなると，1.0 に **なめらかに近づく**（超えない）

というカーブです．明るすぎる部分を，飛ばさずになめらかに抑えてくれます．これを **トーンマッピング** と呼びます．`1.4` は露出（カメラの明るさ）のようなもので，大きくすると全体が明るくなります．

## ビネット

トーンマッピングの後ろに続けて足します．

```diff glsl
   // 仕上げ1：トーンマッピング（明るすぎる部分をなめらかに抑える）
   col = 1.0 - exp(-col * 1.4);
 
+  // 仕上げ2：ビネット（画面の四隅を少し暗く）
+  vec2 q = gl_FragCoord.xy / uResolution;
+  col *= 0.6 + 0.4 * pow(16.0 * q.x * q.y * (1.0 - q.x) * (1.0 - q.y), 0.15);
+
   gl_FragColor = vec4(col, 1.0);
```

画面の四隅を少し暗くする，写真でよく使われる効果です．`q.x * (1.0 - q.x)` は「画面の端で 0，真ん中で最大」になる値なので，それを縦横で掛け合わせると「中央が明るく，四隅が暗い」マスクになります．視線が自然に中央に集まり，ぐっと「作品」っぽくなります．

# 10.4 シェーダーをファイルに分ける

ここまでは，シェーダーを `sketch.js` の中に文字列として書いてきました．手軽ですが，コードが長くなってくると不便な点もあります．

* 文字列の中なので，エディタが GLSL として色分けしてくれない
* エラーの行番号が「`frag` 文字列の中での行番号」になり，探しにくい（1.4 参照）
* JavaScript と GLSL が1つのファイルに混ざって読みにくい

実際の作品づくりでは，**頂点シェーダーとフラグメントシェーダーをそれぞれ別のファイルにして読み込む** のが一般的です．最後にこの形に整理しましょう．

## ファイルを作る

p5.js Web Editor の左側の「Sketch Files」の横にある「＋」から「Create file」を選び，次の2つのファイルを作ります．

* `ocean.vert`：頂点シェーダー．`` const vert = `...`; `` のバッククォートの間をそのまま移します
* `ocean.frag`：フラグメントシェーダー．`` const frag = `...`; `` のバッククォートの間をそのまま移します

移したら，`sketch.js` からは `vert` と `frag` の2つの定数を削除します．ファイルに移すので，バッククォートはもう要りません．

## `loadShader` で読み込む

`sketch.js` では，`createShader` の代わりに `loadShader` でファイルから読み込みます．

```diff js:sketch.js
 let myShader;
 let look = { yaw: 0.0, pitch: -0.08 };
 
+function preload() {
+  myShader = loadShader('ocean.vert', 'ocean.frag');
+}
+
 function setup() {
   createCanvas(windowWidth, windowHeight, WEBGL);
   pixelDensity(1);
   noStroke();
-  myShader = createShader(vert, frag);
 }
```

* `preload()`：`setup()` より前に呼ばれる，ファイルの読み込み専用の関数です．ここで読み込んでおくと，`setup()` が始まるときには読み込みが終わっています
* `loadShader(頂点シェーダーのファイル, フラグメントシェーダーのファイル)`：2つのファイルを読み込んでシェーダーを作ります．`createShader` のファイル版です

`draw()` から下は何も変わりません．

:::message
`preload()` は p5.js 1.x の書き方です．p5.js 2.x では `preload()` がなくなり，`async function setup()` の中で `myShader = await loadShader(...)` と書きます．この本は 1.11 系で動作確認しています．
:::

:::message alert
自分のパソコンで HTML ファイルを直接ブラウザで開く（`file://` で開く）と，セキュリティの制限でシェーダーファイルが読み込めません．p5.js Web Editor ならそのまま動きます．手元で動かすときは，VS Code の Live Server などでローカルサーバーを立てて開いてください．
:::

# 10.5 完成版の全コード

最後に，3つのファイルの全体です．これをそれぞれのファイルにまるごとコピーすれば動きます．

```js:sketch.js
let myShader;
let look = { yaw: 0.0, pitch: -0.08 };

function preload() {
  myShader = loadShader('ocean.vert', 'ocean.frag');
}

function setup() {
  createCanvas(windowWidth, windowHeight, WEBGL);
  pixelDensity(1);
  noStroke();
}

function draw() {
  shader(myShader);
  myShader.setUniform('uResolution', [width, height]);
  myShader.setUniform('uTime', millis() / 1000);
  myShader.setUniform('uLook', [look.yaw, look.pitch]);
  plane(width, height);
}

function mouseDragged() {
  look.yaw += movedX * 0.005;
  look.pitch = constrain(look.pitch - movedY * 0.005, -0.6, 0.4);
}

function keyPressed() {
  // s キーで 5 秒間の GIF を保存
  if (key === 's') {
    saveGif('ocean', 5);
  }
}

function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}
```

```glsl:ocean.vert
attribute vec3 aPosition;
uniform mat4 uProjectionMatrix;
uniform mat4 uModelViewMatrix;

void main() {
  gl_Position = uProjectionMatrix * uModelViewMatrix * vec4(aPosition, 1.0);
}
```

```glsl:ocean.frag
precision highp float;

uniform vec2 uResolution;
uniform float uTime;
uniform vec2 uLook;   // x: 左右の向き, y: 上下の向き（ラジアン）

const int OCTAVES = 6;
const float MAX_H = 1.6;     // 波の最大の高さ（下の振幅の合計より少し大きく）
const int STEPS = 80;

#define SUN_DIR normalize(vec3(0.0, 0.06, 1.0))

mat2 rot(float a) {
  float c = cos(a);
  float s = sin(a);
  return mat2(c, s, -s, c);
}

float hash(vec2 p) {
  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}

float noise(vec2 p) {
  vec2 i = floor(p);
  vec2 f = fract(p);
  vec2 u = f * f * (3.0 - 2.0 * f);
  float a = hash(i);
  float b = hash(i + vec2(1.0, 0.0));
  float c = hash(i + vec2(0.0, 1.0));
  float d = hash(i + vec2(1.0, 1.0));
  return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}

// 1本の波：0〜1 の値を返す．sharp を大きくすると波頭がとがる
float wave(vec2 p, vec2 dir, float freq, float phase, float sharp) {
  float x = dot(p, dir) * freq + phase;
  x += 1.5 * noise(p * freq * 0.7);   // ノイズで波の列を少し乱す
  float w = 0.5 + 0.5 * sin(x);
  return pow(w, sharp);
}

float oceanHeight(vec2 p) {
  float h = 0.0;
  float amp = 0.8;
  float freq = 0.25;
  float speed = 0.9;
  vec2 dir = normalize(vec2(0.3, 1.0));
  for (int i = 0; i < OCTAVES; i++) {
    h += amp * wave(p, dir, freq, uTime * speed, 3.0);
    dir = rot(1.1) * dir;
    amp *= 0.5;
    freq *= 1.9;
    speed *= 1.38;
  }
  return h;
}

vec3 skyColor(vec3 rd) {
  float y = max(rd.y, 0.0);
  vec3 horizon = vec3(1.00, 0.55, 0.30);   // 夕焼けの地平線
  vec3 zenith = vec3(0.10, 0.12, 0.35);    // 夕焼けの天頂
  vec3 col = mix(horizon, zenith, pow(y, 0.5));
  float sun = max(dot(rd, SUN_DIR), 0.0);
  col += vec3(1.0, 0.75, 0.45) * pow(sun, 2000.0) * 3.0;
  col += vec3(1.0, 0.45, 0.15) * pow(sun, 16.0) * 0.5;
  return col;
}

float traceOcean(vec3 ro, vec3 rd) {
  if (rd.y >= 0.0) return -1.0;
  float tNear = (ro.y - MAX_H) / -rd.y;
  float tFar = min(ro.y / -rd.y, 600.0);
  float dt = (tFar - tNear) / float(STEPS);
  float tPrev = tNear;
  vec3 p0 = ro + rd * tNear;
  float dPrev = p0.y - oceanHeight(p0.xz);
  for (int i = 1; i <= STEPS; i++) {
    float t = tNear + dt * float(i);
    vec3 p = ro + rd * t;
    float d = p.y - oceanHeight(p.xz);
    if (d < 0.0) {
      return mix(tPrev, t, dPrev / (dPrev - d));
    }
    tPrev = t;
    dPrev = d;
  }
  return tFar;
}

vec3 oceanNormal(vec2 p, float eps) {
  float h = oceanHeight(p);
  float hx = oceanHeight(p + vec2(eps, 0.0));
  float hz = oceanHeight(p + vec2(0.0, eps));
  return normalize(vec3(h - hx, eps, h - hz));
}

vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
  float fresnel = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
  vec3 refl = skyColor(reflect(rd, n));

  vec3 deep = vec3(0.02, 0.03, 0.08);
  vec3 shallow = vec3(0.10, 0.20, 0.25);
  float hNorm = clamp(p.y / MAX_H, 0.0, 1.0);
  vec3 water = mix(deep, shallow, hNorm * hNorm);
  water += shallow * 0.3 * max(dot(n, SUN_DIR), 0.0);

  vec3 col = mix(water, refl, fresnel);

  float spec = pow(max(dot(reflect(rd, n), SUN_DIR), 0.0), 300.0);
  col += vec3(1.0, 0.9, 0.7) * spec * 3.0;

  float foam = smoothstep(0.55, 0.8, hNorm);
  col = mix(col, vec3(0.75, 0.55, 0.45), foam * 0.4);
  return col;
}

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * uResolution) / uResolution.y;

  // カメラ
  vec3 ro = vec3(0.0, 3.0, uTime * 1.5);           // カメラの位置
  float yaw = uLook.x;
  float pitch = uLook.y;
  vec3 lookDir = vec3(sin(yaw) * cos(pitch), sin(pitch), cos(yaw) * cos(pitch));
  vec3 target = ro + lookDir;
  vec3 forward = normalize(target - ro);
  vec3 right = normalize(cross(vec3(0.0, 1.0, 0.0), forward));
  vec3 up = cross(forward, right);
  vec3 rd = normalize(uv.x * right + uv.y * up + 1.6 * forward);

  vec3 col = skyColor(rd);
  float t = traceOcean(ro, rd);
  if (t > 0.0) {
    vec3 p = ro + rd * t;
    vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
    col = shadeOcean(p, n, rd);
    float fog = 1.0 - exp(-t * 0.008);
    col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
  }

  // 仕上げ1：トーンマッピング（明るすぎる部分をなめらかに抑える）
  col = 1.0 - exp(-col * 1.4);

  // 仕上げ2：ビネット（画面の四隅を少し暗く）
  vec2 q = gl_FragCoord.xy / uResolution;
  col *= 0.6 + 0.4 * pow(16.0 * q.x * q.y * (1.0 - q.x) * (1.0 - q.y), 0.15);

  gl_FragColor = vec4(col, 1.0);
}
```

# 10.6 重いときは

3D の海は，1ピクセルあたり `oceanHeight` を 80 回以上呼び出していて，かなり重い処理です．古いパソコンやスマホでカクカクする場合は，次を試してください．

| 方法 | やり方 | 効果 |
| --- | --- | --- |
| 画面を小さくする | `createCanvas(800, 450, WEBGL)` | ピクセル数が減るので一番効く |
| 探索の回数を減らす | `STEPS` を 80 → 40 | 遠くの波が少し荒くなる |
| 波の数を減らす | `OCTAVES` を 6 → 4 | 細かいさざ波がなくなる |

シェーダーの重さは **「ピクセル数 × 1ピクセルあたりの計算量」** で決まります．フルHD（約200万ピクセル）で毎秒60回なら，1秒に1億回以上 `main()` が呼ばれているわけです．GPU ってすごいですね．

# 10.7 作品をシェアする

* **p5.js Web Editor**：ログインして保存すると，「Share」から URL で共有できます
* **OpenProcessing**：p5.js の作品投稿サイト．他の人の作品のコードも読めるので，勉強にもなります
* **GIF で保存**：上のコードでは `s` キーで 5 秒間の GIF を保存できます（数十秒かかるので，待っていてください）

SNS に投稿するときは，ハッシュタグ `#p5js` や `#GLSL` をつけると，世界中のクリエイティブコーダーに見てもらえるかもしれません🌏

# まとめ

* `sin` と `cos` で角度から向きが作れる → マウスで見回せる
* 空の色を変えると，反射と霧を通して海の色も自動で変わる
* トーンマッピングで光の飛びを抑え，ビネットで作品らしく
* 重いときはピクセル数・探索回数・波の数を減らす
* シェーダーは別ファイルに分けて，`loadShader` で読み込む

これで，この本で作る海は完成です．本当におつかれさまでした！🎉

次の番外編では，崩れる波頭と舞い上がる **波飛沫** を加えて，さらにリアルな海にします．そしてその次の第3部では，海の上空へ飛び出して **雲海** を描きます．雲は海のような「面」ではなく，光が中まで入り込んで散らばる「体積」です．ここまでに覚えたレイ・ノイズ・光の道具を総動員して，朝焼けから月夜まで移ろう雲海を作っていきます☁️
