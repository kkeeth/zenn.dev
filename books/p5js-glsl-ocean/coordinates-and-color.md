---
title: "ステップ2: 座標と色 ─ 空と海と太陽を描く"
free: true
---

前の章では画面全体を1色で塗りました．でもそれだと全ピクセルが同じ色なので，絵になりません．この章では **「ピクセルの位置」によって色を変える** ことで，空と海と太陽の静止画を描きます☀️

# 2.1 自分がどこにいるかを知る：`gl_FragCoord`

フラグメントシェーダーの中では，**今計算しているピクセルの位置** を `gl_FragCoord` で知ることができます．`gl_FragColor` と同じく GLSL の組み込み変数なので，宣言しなくても使えます．型は `vec4` ですが，この本で使うのは画面上の位置を表す `.x` と `.y` だけです（`.z` と `.w` は 3D 描画で奥行きを扱うための値です）．

* `gl_FragCoord.x`：左端が 0，右端が画面の幅
* `gl_FragCoord.y`：**下端が 0**，上端が画面の高さ

:::message alert
p5.js の普段の座標は「左上が原点で，下に行くほど y が増える」ですが，`gl_FragCoord` は **左下が原点で，上に行くほど y が増えます**．数学のグラフと同じ向きですね．
:::

# 2.2 座標を 0〜1 にそろえる（uv 座標）

`gl_FragCoord` は画面サイズによって範囲が変わるので扱いにくいです．そこで，画面サイズ `uResolution` で割って **0〜1 の範囲** にそろえます．この 0〜1 にそろえた座標を，慣習的に **uv** と呼びます．

1.5 のシェーダーを次のように書き換えます．

```diff glsl
 precision highp float;
 
-uniform float uTime;
+uniform vec2 uResolution;
 
 void main() {
-  float b = 0.5 + 0.5 * sin(uTime);
-  gl_FragColor = vec4(0.0, 0.3, b, 1.0);
+  vec2 uv = gl_FragCoord.xy / uResolution;
+  gl_FragColor = vec4(uv.x, uv.y, 0.0, 1.0);
 }
```

`uniform vec2 uResolution;` は，1.3 の `draw()` で `setUniform('uResolution', [width, height])` として渡している **画面の幅と高さ（ピクセル数）** を受け取る宣言です．2つの数なので型は `vec2` で，`uResolution.x` が幅，`uResolution.y` が高さです．

![uv 座標を色にしたもの](/images/books/p5js-glsl-ocean/03_uv.png)

これはシェーダーの「Hello, World!」のようなものです．

* 左下 (0, 0) → 赤0・緑0 → 黒
* 右下 (1, 0) → 赤1・緑0 → 赤
* 左上 (0, 1) → 赤0・緑1 → 緑
* 右上 (1, 1) → 赤1・緑1 → 黄色

**座標をそのまま色として出す** と，「計算した値が画面のどこでどうなっているか」が目で見えます．これはシェーダーのデバッグで一番よく使うテクニックなので，覚えておいてください💡

`vec2 / vec2` は，x 同士・y 同士でそれぞれ割り算されます．ベクトルの計算は基本的に「成分ごと」に行われると覚えておけば OK です．

# 2.3 2色を混ぜる：`mix`

空のグラデーションを作ってみましょう．ここで登場するのが `mix` 関数です．

```glsl
mix(a, b, t)
```

* `t = 0.0` のとき `a`
* `t = 1.0` のとき `b`
* `t = 0.5` のとき `a` と `b` のちょうど真ん中

つまり「`a` から `b` へ，`t` の割合だけ近づける」関数です．`a` と `b` には数だけでなく色（`vec3`）も渡せます．

uv を色にしていた行を，空のグラデーションに置き換えます．

```diff glsl
 void main() {
   vec2 uv = gl_FragCoord.xy / uResolution;
-  gl_FragColor = vec4(uv.x, uv.y, 0.0, 1.0);
+
+  // 空のグラデーション
+  vec3 skyBottom = vec3(0.85, 0.92, 1.0); // 地平線付近：白っぽい水色
+  vec3 skyTop = vec3(0.10, 0.35, 0.75);   // 上空：濃い青
+  vec3 col = mix(skyBottom, skyTop, uv.y);
+
+  gl_FragColor = vec4(col, 1.0);
 }
```

`uv.y` は下で 0，上で 1 なので，下から上へ白っぽい水色 → 濃い青のグラデーションになります．

# 2.4 円を描く：`length` と `smoothstep`

次は太陽です．p5.js なら `circle()` 一発ですが，シェーダーでは **「このピクセルは円の中？外？」を自分で判定** します．

円の中にいるかどうかは，**円の中心からの距離** で決まります．距離を測るには，2つの点が必要です．

* `p`：**今計算しているピクセルの位置**
* `sunPos`：**太陽の中心の位置**

## 今のピクセルの位置 `p`

ピクセルの位置は uv で分かりますが，そのまま使うと困ったことが起きます．uv は横も縦も 0〜1 ですが，画面は横長です．そのまま距離を測ると，**横に引き伸ばされた楕円** になってしまいます．

そこで，x 座標に縦横比（aspect）を掛けて補正したものを `p` とします．

```glsl
float aspect = uResolution.x / uResolution.y;
vec2 p = vec2(uv.x * aspect, uv.y);
```

こうすると x と y の「1」が同じ長さになり，ちゃんとした円になります．x の範囲は 0〜aspect（横長の画面なら 1.7 くらい），y の範囲は 0〜1 です．

## 太陽の中心 `sunPos`

太陽の中心も，`p` と同じ座標で決めます．

```glsl
vec2 sunPos = vec2(0.5 * aspect, 0.7);
```

x の範囲は 0〜aspect なので，`0.5 * aspect` は横方向のちょうど真ん中です．y の `0.7` は下から 70% の高さです．

## 距離を測る：`length`

```glsl
float d = length(p - sunPos); // p と sunPos の距離
```

`length` はベクトルの長さを返す関数です．`p - sunPos` は「太陽の中心から今のピクセルへの矢印」なので，その長さはつまり **太陽の中心から今のピクセルまでの距離** です．

* `d < 半径` なら円の中
* `d > 半径` なら円の外

## ふちをなめらかに：`smoothstep`

ここで `if` を使ってもいいのですが，シェーダーでは `smoothstep` という関数を使うのが定番です．

```glsl
float sun = smoothstep(0.08, 0.077, d);
```

`smoothstep(a, b, x)` は，`x` が a から b に向かって進むにつれて 0 → 1 に **なめらかに** 変化する関数です（次の章でグラフにします）．ここでは「距離 0.08 以上なら 0，0.077 以下なら 1，その間はなめらかにつなぐ」という意味になり，**ふちがギザギザしない円** になります．

2つの数の差（0.003）が，**ふちをぼかす幅** です．uv の 1 は画面の高さなので，高さ 800 ピクセルの画面なら 0.003 は約 2.4 ピクセルです．この差を広げるほどふちはぼやけ，0 にするとギザギザになります．

ここまでをまとめて，太陽を追加しましょう．

```diff glsl
 void main() {
   vec2 uv = gl_FragCoord.xy / uResolution;
+  float aspect = uResolution.x / uResolution.y;
 
   // 空のグラデーション
   vec3 skyBottom = vec3(0.85, 0.92, 1.0); // 地平線付近：白っぽい水色
   vec3 skyTop = vec3(0.10, 0.35, 0.75);   // 上空：濃い青
   vec3 col = mix(skyBottom, skyTop, uv.y);
 
+  // 太陽（円）
+  vec2 p = vec2(uv.x * aspect, uv.y);
+  vec2 sunPos = vec2(0.5 * aspect, 0.7);
+  float d = length(p - sunPos);
+  float sun = smoothstep(0.08, 0.077, d);
+  col = mix(col, vec3(1.0, 0.95, 0.7), sun);
+
   gl_FragColor = vec4(col, 1.0);
 }
```

# 2.5 上下で塗り分ける：`step`

最後に海です．「画面の下 40% は海」にしたいので，`step` を使います．

```glsl
float isSea = step(uv.y, 0.4);
```

`step(a, b)` は「`b` が `a` 以上なら 1，そうでなければ 0」という関数です．ここでは `uv.y <= 0.4` のとき 1（海），それより上で 0（空）になります．

あとは `mix` で，`isSea` が 1 のところだけ海の色に置き換えます．

```glsl
col = mix(col, sea, isSea);
```

`mix(col, sea, 0.0)` は `col` のまま，`mix(col, sea, 1.0)` は `sea` になるので，`if` を使わずに塗り分けができました．

:::message
この **「0〜1 のマスクを作って `mix` で重ねる」** という書き方は，この本でこれから何十回も出てきます．
:::

太陽の後ろに，海を追加します．

```diff glsl
   col = mix(col, vec3(1.0, 0.95, 0.7), sun);
 
+  // 海（画面の下 40%）
+  vec3 sea = mix(vec3(0.0, 0.10, 0.25), vec3(0.1, 0.4, 0.6), uv.y * 2.0);
+  float isSea = step(uv.y, 0.4);
+  col = mix(col, sea, isSea);
+
   gl_FragColor = vec4(col, 1.0);
 }
```

# 2.6 完成コード

ここまでの変更をすべて反映した `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution;
  float aspect = uResolution.x / uResolution.y;

  // 空のグラデーション
  vec3 skyBottom = vec3(0.85, 0.92, 1.0); // 地平線付近：白っぽい水色
  vec3 skyTop = vec3(0.10, 0.35, 0.75);   // 上空：濃い青
  vec3 col = mix(skyBottom, skyTop, uv.y);

  // 太陽（円）
  vec2 p = vec2(uv.x * aspect, uv.y);
  vec2 sunPos = vec2(0.5 * aspect, 0.7);
  float d = length(p - sunPos);
  float sun = smoothstep(0.08, 0.077, d);
  col = mix(col, vec3(1.0, 0.95, 0.7), sun);

  // 海（画面の下 40%）
  vec3 sea = mix(vec3(0.0, 0.10, 0.25), vec3(0.1, 0.4, 0.6), uv.y * 2.0);
  float isSea = step(uv.y, 0.4);
  col = mix(col, sea, isSea);

  gl_FragColor = vec4(col, 1.0);
}
```

![空と海と太陽](/images/books/p5js-glsl-ocean/03_scene.png)

# やってみよう

* 太陽の位置 `sunPos` を変えてみる
* `smoothstep(0.08, 0.077, d)` を `smoothstep(0.08, 0.0, d)` にすると？（ぼんやりした太陽になります）
* `step(uv.y, 0.4)` を `smoothstep(0.42, 0.38, uv.y)` にすると？（空と海の境界がぼやけます．2つの数の差がぼかす幅です）
* 空の色を夕焼け色（オレンジ〜紫）にしてみる

# まとめ

* `gl_FragCoord.xy / uResolution` で 0〜1 の **uv 座標** を作る
* 値をそのまま色にすると，計算結果が目で見える
* `mix(a, b, t)`：a と b を t の割合で混ぜる
* `length`：距離を測る → 円が描ける
* `smoothstep` / `step`：0〜1 の **マスク** を作る
* 「マスク + `mix`」で塗り分ける

次の章では，ここで出てきた関数たちをグラフにして，もう少し仲良くなりましょう．
