---
title: "ステップ4: 時間で動かす ─ 横から見た波"
free: true
---

いよいよ海を動かします！この章では，**海を真横から見た断面** を描きます．水槽を横から眺めているイメージです🐟

# 4.1 考え方：水面の高さを決めて，その下を塗る

横から見た海は，次の2ステップで描けます．

1. 画面の横位置 `x` ごとに，**水面の高さ `h`** を決める
2. ピクセルが水面より下（`y < h`）なら海の色，上なら空の色

水面の高さが一定なら，ステップ2の「下 40% が海」と同じです．ここで，**高さ `h` を `sin` で波打たせ，さらに時間で動かせば** 波のアニメーションになります．

# 4.2 1本の波

まずは `sin` 1本でやってみましょう．前の章のグラフとは別の新しいシェーダーなので，`frag` の中身をまるごと次のコードに置き換えてください．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution.y;

  vec3 col = mix(vec3(0.85, 0.92, 1.0), vec3(0.10, 0.35, 0.75), uv.y);

  float h = 0.5 + 0.05 * sin(uv.x * 3.0 + uTime);
  if (uv.y < h) {
    col = vec3(0.0, 0.3, 0.5);
  }

  gl_FragColor = vec4(col, 1.0);
}
```

水面がゆらゆら動きましたか？

## `/ uResolution.y` について

今回は uv を **縦の長さ（`uResolution.y`）だけで割って** います．こうすると

* y は 0〜1
* x は 0〜（縦横比）．横長の画面なら 0〜1.7 くらい

になり，x と y の「1」が同じ長さになります．ステップ2で太陽を描いたときの縦横比の補正を，最初からやっているわけです．波の形が画面サイズで歪まないので，以降はこちらを使います．

## 高さの式

```glsl
float h = 0.5 + 0.05 * sin(uv.x * 3.0 + uTime);
```

ステップ3で見た `A * sin(x * k + uTime)` そのものです．

* `0.5`：水面の平均の高さ（画面の真ん中）
* `0.05`：波の高さ（振幅）
* `3.0`：波の細かさ
* `+ uTime`：時間で流れる

# 4.3 波を重ねる

1本の `sin` だと，きれいすぎて「海」というより「理科の教科書の波」ですね．本物の海の波は，**大きいうねり・中くらいの波・細かいさざ波が重なり合って** できています．

そこで，`sin` を何本か **足し算** する関数 `waveHeight` を `main()` の上に追加し，高さの計算をこの関数に置き換えます．

```diff glsl
 uniform float uTime;
 
+float waveHeight(float x, float t) {
+  float h = 0.0;
+  h += 0.050 * sin(x * 3.0 + t * 1.0);   // 大きなうねり
+  h += 0.025 * sin(x * 7.0 - t * 1.6);   // 中くらいの波（逆向き）
+  h += 0.012 * sin(x * 13.0 + t * 2.3);  // さざ波
+  return h;
+}
+
 void main() {
   vec2 uv = gl_FragCoord.xy / uResolution.y;
 
   vec3 col = mix(vec3(0.85, 0.92, 1.0), vec3(0.10, 0.35, 0.75), uv.y);
 
-  float h = 0.5 + 0.05 * sin(uv.x * 3.0 + uTime);
+  float h = 0.5 + waveHeight(uv.x, uTime);
   if (uv.y < h) {
```

ポイントは：

* **細かい波ほど低く**（振幅を半分ずつ）
* **細かい波ほど時間の係数（`t` に掛ける数）を大きく**．せわしなく上下するようになります
* 向き（`+` と `-`）や細かさ（3, 7, 13）をバラバラにする

細かさをきれいな倍数（2, 4, 8…）にすると，波がそろって規則的に見えてしまうので，3, 7, 13 のように **割り切れない数** を選ぶのがコツです．

:::message
「いろいろな波を足し算すると，複雑な形が作れる」という考え方は，実はとても奥が深く，フーリエ変換という数学につながっています．でも今は「足すとそれっぽくなる」で十分です😊
:::

# 4.4 水の色を深さで変える

海は，深いところほど暗く見えます．「水面からどれくらい下にいるか」を計算して，色を変えましょう．

```glsl
float depth = h - uv.y;   // 水面からの深さ（水中ならプラス）
vec3 water = mix(vec3(0.1, 0.45, 0.65), vec3(0.0, 0.08, 0.2), clamp(depth * 2.0, 0.0, 1.0));
```

* 水面のすぐ下（`depth` ≒ 0）：明るい青緑
* 深いところ：暗い紺色

`clamp(depth * 2.0, 0.0, 1.0)` は，`mix` に渡す値が 0〜1 からはみ出さないようにするためのものです．

## `if` をやめてなめらかに

さっきは `if (uv.y < h)` で塗り分けましたが，よく見ると水面のふちがギザギザしています．ステップ2と同じく `smoothstep` でマスクを作り，`mix` で塗り分けましょう．

```glsl
float mask = smoothstep(0.0, 0.003, depth);
col = mix(col, water, mask);
```

`depth` が 0（水面ちょうど）から 0.003 の間でなめらかに切り替わるので，ふちがきれいになります．

ここまでをまとめて，`if` の部分を次のように置き換えます．

```diff glsl
   float h = 0.5 + waveHeight(uv.x, uTime);
-  if (uv.y < h) {
-    col = vec3(0.0, 0.3, 0.5);
-  }
+  float depth = h - uv.y;   // 水面からの深さ（水中ならプラス）
+
+  vec3 water = mix(vec3(0.1, 0.45, 0.65), vec3(0.0, 0.08, 0.2), clamp(depth * 2.0, 0.0, 1.0));
+  float mask = smoothstep(0.0, 0.003, depth);
+  col = mix(col, water, mask);
 
   gl_FragColor = vec4(col, 1.0);
 }
```

# 4.5 完成コード

ここまでの変更をすべて反映した `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

float waveHeight(float x, float t) {
  float h = 0.0;
  h += 0.050 * sin(x * 3.0 + t * 1.0);   // 大きなうねり
  h += 0.025 * sin(x * 7.0 - t * 1.6);   // 中くらいの波（逆向き）
  h += 0.012 * sin(x * 13.0 + t * 2.3);  // さざ波
  return h;
}

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution.y;

  vec3 col = mix(vec3(0.85, 0.92, 1.0), vec3(0.10, 0.35, 0.75), uv.y);

  float h = 0.5 + waveHeight(uv.x, uTime);
  float depth = h - uv.y;   // 水面からの深さ（水中ならプラス）

  vec3 water = mix(vec3(0.1, 0.45, 0.65), vec3(0.0, 0.08, 0.2), clamp(depth * 2.0, 0.0, 1.0));
  float mask = smoothstep(0.0, 0.003, depth);
  col = mix(col, water, mask);

  gl_FragColor = vec4(col, 1.0);
}
```

![横から見た波](/images/books/p5js-glsl-ocean/05_waves.png)

GLSL でも JavaScript と同じように **関数を自分で作れます**．`float waveHeight(float x, float t)` は「小数 `x` と `t` を受け取って，小数を返す関数」です．戻り値の型を先頭に書くのが JavaScript との違いです．

# やってみよう

* `waveHeight` に4本目の波を足してみる
* 振幅を全部2倍にして「嵐の海」にしてみる
* `uTime` を `uTime * 0.3` にして「凪（なぎ）の海」にしてみる

# まとめ

* 横から見た海 = 「水面の高さを決めて，その下を塗る」
* 波は `sin` の足し算．細かい波ほど低く・せわしなく・割り切れない細かさで
* 「水面からの深さ」で色を変えると，海らしくなる

だいぶ海っぽくなってきましたが，まだ少し「規則正しすぎる」感じがしますね．次の章では，自然なランダムさを加える **ノイズ** を学びます．
