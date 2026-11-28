---
title: "ステップ6: 2D の海を完成させる"
free: true
---

ここまでの道具を全部使って，**夕日に照らされた海のイラスト** を完成させます🌅 前半戦の総まとめです．

![2D の海の完成形](/images/books/p5js-glsl-ocean/07_ocean2d.png)

# 6.1 設計図

この絵は，奥から手前へ，次の順番に **絵の具を重ね塗り** するように描いていきます．

1. 空（グラデーション）
2. 太陽（円 + まわりのにじみ）
3. 雲（fBm）
4. 海を4層（奥の層 → 手前の層の順に上書き）

シェーダーは「1ピクセルの色を決める関数」なので，変数 `col` に色を入れておき，**上に重ねたいものを `mix` で上書きしていく** のが基本スタイルです．

前の章の 5.5 のコード（ノイズを混ぜた波）をスタートにします．`hash`・`noise`・`fbm`・`waveHeight` の4つの関数はそのまま使い，`main()` を作り替えていきます．

# 6.2 空と太陽

まず空を夕焼けの色に置き換えます．あとで使う縦横比 `aspect` と，`uTime` を短く書くための `t` もここで用意しておきます．

```diff glsl
 void main() {
-  vec2 uv = gl_FragCoord.xy / uResolution.y;
+  float aspect = uResolution.x / uResolution.y;
+  vec2 uv = gl_FragCoord.xy / uResolution.y; // x: 0〜aspect, y: 0〜1
+  float t = uTime;
 
-  vec3 col = mix(vec3(0.85, 0.92, 1.0), vec3(0.10, 0.35, 0.75), uv.y);
+  // ---- 空 ----
+  vec3 skyTop = vec3(0.18, 0.32, 0.62);
+  vec3 skyBottom = vec3(1.00, 0.72, 0.50);
+  vec3 col = mix(skyBottom, skyTop, smoothstep(0.45, 1.0, uv.y));
 
   float h = 0.5 + waveHeight(uv.x, uTime);
```

ステップ2の空のグラデーションと同じですが，`uv.y` をそのまま使わずに `smoothstep(0.45, 1.0, uv.y)` を通しています．こうすると，水平線（y = 0.45 あたり）から上でだけ色が変わり，**地平線近くのオレンジ色が広く残る** ので，夕焼けらしくなります．

続けて，空の後ろに太陽を追加します．

```diff glsl
   vec3 col = mix(skyBottom, skyTop, smoothstep(0.45, 1.0, uv.y));
 
+  // ---- 太陽 ----
+  vec2 sunPos = vec2(aspect * 0.5, 0.62);
+  float d = length(uv - sunPos);
+  col = mix(col, vec3(1.0, 0.92, 0.75), smoothstep(0.065, 0.055, d));
+  col += vec3(1.0, 0.55, 0.25) * 0.35 * exp(-d * 5.0);
+
   float h = 0.5 + waveHeight(uv.x, uTime);
```

太陽本体はステップ2と同じ円です．新しいのは2行目の **にじみ（グロー）** です．

`exp(-d * 5.0)` は，距離 `d` が 0 のとき 1 で，離れるにつれて **だんだん 0 に近づく** 値です（ステップ3の表を見返してみてください）．これを色に **足し算** すると，太陽のまわりがぼんやり明るく光ります．

:::message
**光は足し算** と覚えておくと便利です．`mix` は「塗り替える」，`+=` は「光を足す」イメージです．
:::

# 6.3 雲

太陽の後ろに，雲を追加します．

```diff glsl
   col += vec3(1.0, 0.55, 0.25) * 0.35 * exp(-d * 5.0);
 
+  // ---- 雲 ----
+  float cloud = fbm(vec2(uv.x * 3.0 + t * 0.03, uv.y * 8.0));
+  cloud = smoothstep(0.55, 0.8, cloud) * smoothstep(0.55, 0.75, uv.y);
+  col = mix(col, vec3(1.0, 0.85, 0.8), cloud * 0.6);
+
   float h = 0.5 + waveHeight(uv.x, uTime);
```

* `vec2(uv.x * 3.0, uv.y * 8.0)`：縦方向を細かくすることで，**横に長くたなびく雲** になる
* `smoothstep(0.55, 0.8, cloud)`：fBm の値が 0.55 以下のところは 0 にして，**雲のない青空の部分** を作る
* `* smoothstep(0.55, 0.75, uv.y)`：空の上のほうにだけ雲を出す（2つのマスクの掛け算 = 「両方を満たすところだけ」）

マスク同士を **掛け算すると「かつ（AND）」** になる，というのも便利なテクニックです．

# 6.4 海を4層重ねる

ここがこの章の主役です．遠くの海と近くの海を別々の層として描き，**奥から順に上書き** します．

ステップ4から使ってきた1枚だけの海を消して，4層の海を描くループに置き換えます．

```diff glsl
   col = mix(col, vec3(1.0, 0.85, 0.8), cloud * 0.6);
 
-  float h = 0.5 + waveHeight(uv.x, uTime);
-  float depth = h - uv.y;   // 水面からの深さ（水中ならプラス）
-
-  vec3 water = mix(vec3(0.1, 0.45, 0.65), vec3(0.0, 0.08, 0.2), clamp(depth * 2.0, 0.0, 1.0));
-  float mask = smoothstep(0.0, 0.003, depth);
-  col = mix(col, water, mask);
+  // ---- 海（奥 → 手前の順に4層重ねる）----
+  for (int i = 0; i < 4; i++) {
+    float fi = float(i);
+    float layer = fi / 3.0;                 // 0（奥）〜 1（手前）
+
+    float base = 0.50 - layer * 0.30;       // 手前ほど水面が下
+    float scale = mix(0.3, 1.6, layer);     // 手前ほど波が大きい
+    float speed = mix(0.4, 1.2, layer);     // 手前ほど速い
+    float x = uv.x * mix(2.0, 0.8, layer) + fi * 17.0;
+
+    float h = base + waveHeight(x, t * speed) * scale;
+    float depth = h - uv.y;                 // 水面からどれだけ下か
+
+    // 色：奥は空を映して明るく，手前は深い青
+    vec3 water = mix(vec3(0.45, 0.50, 0.65), vec3(0.02, 0.12, 0.25), layer);
+    water *= 1.0 - clamp(depth * 1.5, 0.0, 0.6);
+
+    // 太陽の映り込み（太陽の真下だけキラキラ）
+    float glitter = exp(-abs(uv.x - sunPos.x) * 8.0);
+    float sparkle = smoothstep(0.75, 1.0, noise(vec2(uv.x * 80.0, uv.y * 200.0 + t * 3.0)));
+    water += vec3(1.0, 0.7, 0.4) * glitter * (0.25 + sparkle) * (1.0 - layer * 0.5) * 0.6;
+
+    // 波頭の泡
+    float foam = smoothstep(0.015 * scale, 0.0, depth);
+    water = mix(water, vec3(0.95, 0.95, 1.0), foam * 0.7);
+
+    // 水面の内側だけ塗る（境界はなめらかに）
+    float mask = smoothstep(0.0, 0.003, depth);
+    col = mix(col, water, mask);
+  }
 
   gl_FragColor = vec4(col, 1.0);
 }
```

ここからは，このループの中身を部分ごとに見ていきます．

`i` は整数なので，計算に使うために `float(i)` で小数に変換しています．`layer` は「奥の層が 0，手前の層が 1」になる値で，これを使って各層の性質を変えます．

## 遠近感のルール

```glsl
float base = 0.50 - layer * 0.30;       // 手前ほど水面が下
float scale = mix(0.3, 1.6, layer);     // 手前ほど波が大きい
float speed = mix(0.4, 1.2, layer);     // 手前ほど速い
float x = uv.x * mix(2.0, 0.8, layer) + fi * 17.0;
```

遠くのものは，**小さく・ゆっくり・上のほうに** 見えます．これは絵画の遠近法と同じです．

* `base`：奥の層ほど水面が上（地平線の近く）
* `scale`：奥の層ほど波が低い
* `speed`：奥の層ほどゆっくり動く
* `x`：奥の層ほど波が細かい（横にぎゅっと縮んで見える）．`+ fi * 17.0` は層ごとに波の形をずらして，同じ形が並ばないようにするため

## 水の色

```glsl
vec3 water = mix(vec3(0.45, 0.50, 0.65), vec3(0.02, 0.12, 0.25), layer);
water *= 1.0 - clamp(depth * 1.5, 0.0, 0.6);
```

* 奥の層は空の色が映って **明るく白っぽく**，手前は **深い青**
* 2行目は前の章と同じく「深いほど暗く」．色に 1 未満の数を掛けると暗くなります

遠くのものほど空の色に近づく（白っぽくかすむ）のは **空気遠近法** と呼ばれ，風景を描くときにとても効果的です．後半の 3D の海でも「霧」として使います．

## 太陽の映り込み

```glsl
float glitter = exp(-abs(uv.x - sunPos.x) * 8.0);
float sparkle = smoothstep(0.75, 1.0, noise(vec2(uv.x * 80.0, uv.y * 200.0 + t * 3.0)));
water += vec3(1.0, 0.7, 0.4) * glitter * (0.25 + sparkle) * (1.0 - layer * 0.5) * 0.6;
```

夕日の海でよく見る「太陽の真下に伸びる光の道」です．

* `glitter`：太陽の真下（x が同じ）ほど 1，左右に離れるほど 0 になる
* `sparkle`：**ものすごく細かいノイズ** の，値が大きいところだけを取り出したもの → 点々としたキラキラになる
* それらを掛け合わせて，光として **足し算**

## 波頭の泡と，層の塗り

```glsl
float foam = smoothstep(0.015 * scale, 0.0, depth);
water = mix(water, vec3(0.95, 0.95, 1.0), foam * 0.7);

float mask = smoothstep(0.0, 0.003, depth);
col = mix(col, water, mask);
```

* `foam`：水面のすぐ下（`depth` が小さい）ほど白くする → 波の輪郭が白く光る
* `mask`：水面より下だけを塗る（前の章と同じ）

ループで奥から順に `col` を上書きしていくので，手前の層が奥の層を隠し，**重なり合った波** になります．

# 6.5 完成コード

ここまでの変更をすべて反映した `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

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

float fbm(vec2 p) {
  float v = 0.0;
  float amp = 0.5;
  for (int i = 0; i < 5; i++) {
    v += amp * noise(p);
    p *= 2.0;
    amp *= 0.5;
  }
  return v;
}

float waveHeight(float x, float t) {
  float h = 0.0;
  h += 0.050 * sin(x * 3.0 + t * 1.0);   // 大きなうねり
  h += 0.025 * sin(x * 7.0 - t * 1.6);   // 中くらいの波（逆向き）
  h += 0.012 * sin(x * 13.0 + t * 2.3);  // さざ波
  h += 0.060 * (fbm(vec2(x * 1.5 + t * 0.2, t * 0.1)) - 0.5);
  return h;
}

void main() {
  float aspect = uResolution.x / uResolution.y;
  vec2 uv = gl_FragCoord.xy / uResolution.y; // x: 0〜aspect, y: 0〜1
  float t = uTime;

  // ---- 空 ----
  vec3 skyTop = vec3(0.18, 0.32, 0.62);
  vec3 skyBottom = vec3(1.00, 0.72, 0.50);
  vec3 col = mix(skyBottom, skyTop, smoothstep(0.45, 1.0, uv.y));

  // ---- 太陽 ----
  vec2 sunPos = vec2(aspect * 0.5, 0.62);
  float d = length(uv - sunPos);
  col = mix(col, vec3(1.0, 0.92, 0.75), smoothstep(0.065, 0.055, d));
  col += vec3(1.0, 0.55, 0.25) * 0.35 * exp(-d * 5.0);

  // ---- 雲 ----
  float cloud = fbm(vec2(uv.x * 3.0 + t * 0.03, uv.y * 8.0));
  cloud = smoothstep(0.55, 0.8, cloud) * smoothstep(0.55, 0.75, uv.y);
  col = mix(col, vec3(1.0, 0.85, 0.8), cloud * 0.6);

  // ---- 海（奥 → 手前の順に4層重ねる）----
  for (int i = 0; i < 4; i++) {
    float fi = float(i);
    float layer = fi / 3.0;                 // 0（奥）〜 1（手前）

    float base = 0.50 - layer * 0.30;       // 手前ほど水面が下
    float scale = mix(0.3, 1.6, layer);     // 手前ほど波が大きい
    float speed = mix(0.4, 1.2, layer);     // 手前ほど速い
    float x = uv.x * mix(2.0, 0.8, layer) + fi * 17.0;

    float h = base + waveHeight(x, t * speed) * scale;
    float depth = h - uv.y;                 // 水面からどれだけ下か

    // 色：奥は空を映して明るく，手前は深い青
    vec3 water = mix(vec3(0.45, 0.50, 0.65), vec3(0.02, 0.12, 0.25), layer);
    water *= 1.0 - clamp(depth * 1.5, 0.0, 0.6);

    // 太陽の映り込み（太陽の真下だけキラキラ）
    float glitter = exp(-abs(uv.x - sunPos.x) * 8.0);
    float sparkle = smoothstep(0.75, 1.0, noise(vec2(uv.x * 80.0, uv.y * 200.0 + t * 3.0)));
    water += vec3(1.0, 0.7, 0.4) * glitter * (0.25 + sparkle) * (1.0 - layer * 0.5) * 0.6;

    // 波頭の泡
    float foam = smoothstep(0.015 * scale, 0.0, depth);
    water = mix(water, vec3(0.95, 0.95, 1.0), foam * 0.7);

    // 水面の内側だけ塗る（境界はなめらかに）
    float mask = smoothstep(0.0, 0.003, depth);
    col = mix(col, water, mask);
  }

  gl_FragColor = vec4(col, 1.0);
}
```

# やってみよう

* 太陽の高さ `sunPos.y` を下げて，沈みかけの夕日にしてみる
* 空と海の色を変えて，「昼の海」「夜の海（太陽を月に）」を作ってみる
* 層の数を 4 から 6 に増やしてみる（`layer = fi / 5.0` も忘れずに）

# まとめ

* `col` に奥から順に重ね塗りしていく
* `mix` は「塗る」，`+=` は「光を足す」
* マスクの掛け算は「かつ」
* 遠くのもの = 小さく・ゆっくり・上に・空の色に近く

おつかれさまでした！これで 2D の海は完成です🎉

次の章からは，いよいよ **3D の海** に挑戦します．やることは大きく変わりますが，`mix`・`smoothstep`・`sin` の足し算・ノイズといった道具は，そのまま使えます．
