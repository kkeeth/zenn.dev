---
title: "ステップ5: ノイズ ─ 自然なランダムさを作る"
free: true
---

`sin` の足し算で波は作れましたが，どうしても「規則正しさ」が残ります．自然の海・雲・炎などには，**ランダムだけどなめらか** な揺らぎがあります．それを作るのが **ノイズ** です🌫️

この章は少し理屈っぽいですが，**コードはコピペで使って OK** です．しくみは「なんとなく」わかれば十分です．

![左：ハッシュ，中：バリューノイズ，右：fBm](/images/books/p5js-glsl-ocean/06_fbm.png)

# 5.1 ステップA：ハッシュ（ザラザラのランダム）

GLSL には JavaScript の `random()` のような関数がありません．そこで，「座標を入れると，でたらめっぽい数が出てくる関数」を自分で作ります．これを **ハッシュ関数** と呼びます．ここから 5.3 までは，新しく作る関数です．

```glsl
float hash(vec2 p) {
  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
}
```

何をしているかというと：

1. `dot(p, vec2(127.1, 311.7))`：x と y を混ぜて1つの数にする
2. `sin(...)`：-1〜1 の数にする
3. `* 43758.5453`：ものすごく大きな数を掛ける
4. `fract(...)`：小数部分だけ取り出す → 0〜1

`sin` の結果の小数点以下のずっと下の桁は，入力が少し違うだけで全然違う数になります．それを大きな数を掛けて表に引っ張り出しているので，**でたらめっぽい** 0〜1 の値が得られるわけです．`127.1` や `43758.5453` に特別な意味はなく，「それっぽくバラける数」として昔から使われているものです．

大事な性質は，**同じ座標を入れたら必ず同じ値が返ってくる** ことです．`random()` と違って，毎フレーム結果が変わったりしません．

これを `floor` で整数にした座標に使うと，上の画像の左のような **マス目ごとにランダムな模様** になります．

# 5.2 ステップB：バリューノイズ（なめらかなランダム）

ハッシュはザラザラすぎて，そのままでは使えません．そこで，**マス目の角ごとにランダムな値を置いて，その間をなめらかにつなぐ** ことにします．

```glsl
float noise(vec2 p) {
  vec2 i = floor(p);   // どのマス目にいるか
  vec2 f = fract(p);   // マス目の中のどこにいるか（0〜1）
  vec2 u = f * f * (3.0 - 2.0 * f);  // なめらかにする（smoothstep と同じカーブ）

  // マス目の4つの角のランダムな値
  float a = hash(i);
  float b = hash(i + vec2(1.0, 0.0));
  float c = hash(i + vec2(0.0, 1.0));
  float d = hash(i + vec2(1.0, 1.0));

  // 4つの角の値を混ぜる
  return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
}
```

イメージとしては：

```
c ───────── d
│           │
│     ●     │   ● の値 = 4つの角の値を，
│           │      近さに応じて混ぜたもの
a ───────── b
```

1. 下の辺で `a` と `b` を混ぜる（横方向の位置 `u.x` で）
2. 上の辺で `c` と `d` を混ぜる
3. その2つを縦方向の位置 `u.y` で混ぜる

`mix` を3回使っているだけです．`u = f * f * (3.0 - 2.0 * f)` は，ステップ3の `smoothstep` と同じ S字カーブで，これを使うとマス目の境目が目立たなくなります．

結果は上の画像の中央のように，**ぼんやりしたなめらかなランダム模様** になります．

# 5.3 ステップC：fBm（ノイズを重ねる）

バリューノイズは，まだ「ぼやっとしたかたまり」です．ここで前の章の **「波を重ねる」** のと同じことをします．

```glsl
float fbm(vec2 p) {
  float v = 0.0;
  float amp = 0.5;
  for (int i = 0; i < 5; i++) {
    v += amp * noise(p);
    p *= 2.0;     // 次は2倍細かく
    amp *= 0.5;   // 次は半分の強さで
  }
  return v;
}
```

* 大きなノイズ + 半分の強さの2倍細かいノイズ + 1/4 の強さの4倍細かいノイズ + …

と重ねていきます．これを **fBm（フラクショナル・ブラウン運動）** と呼びます．名前はいかめしいですが，**やっていることは前の章の波の足し算と同じ** です．

結果は上の画像の右のように，雲や煙のような **自然な模様** になります．

:::message alert
GLSL（WebGL1）の `for` 文は，**回数が固定の数** でないといけません．`i < 5` は OK ですが，`i < n` のように変数を使うとエラーになります．
:::

# 5.4 試してみる

上の画像を出すコードです．前の章のコードとは別の，新しいシェーダーです．`frag` の中身をまるごと置き換えて試してください．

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

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution.y;
  vec2 p = uv * 4.0;
  vec3 col;
  if (uv.x < 0.33 * uResolution.x / uResolution.y) {
    col = vec3(hash(floor(p * 4.0)));         // 左：ハッシュ（ザラザラ）
  } else if (uv.x < 0.66 * uResolution.x / uResolution.y) {
    col = vec3(noise(p * 2.0));               // 中：バリューノイズ（なめらか）
  } else {
    col = vec3(fbm(p + uTime * 0.2));         // 右：fBm（自然な模様）
  }
  gl_FragColor = vec4(col, 1.0);
}
```

右側の fBm は，`p + uTime * 0.2` で時間とともに流れていきます．

# 5.5 波にノイズを混ぜる

前の章の完成コード（4.5）に戻って，波にノイズを混ぜてみましょう．`waveHeight` の上に `hash`・`noise`・`fbm` の3つの関数を追加し，`waveHeight` にノイズの行を1行足します．

```diff glsl
 uniform vec2 uResolution;
 uniform float uTime;
 
+float hash(vec2 p) {
+  return fract(sin(dot(p, vec2(127.1, 311.7))) * 43758.5453);
+}
+
+float noise(vec2 p) {
+  vec2 i = floor(p);
+  vec2 f = fract(p);
+  vec2 u = f * f * (3.0 - 2.0 * f);
+  float a = hash(i);
+  float b = hash(i + vec2(1.0, 0.0));
+  float c = hash(i + vec2(0.0, 1.0));
+  float d = hash(i + vec2(1.0, 1.0));
+  return mix(mix(a, b, u.x), mix(c, d, u.x), u.y);
+}
+
+float fbm(vec2 p) {
+  float v = 0.0;
+  float amp = 0.5;
+  for (int i = 0; i < 5; i++) {
+    v += amp * noise(p);
+    p *= 2.0;
+    amp *= 0.5;
+  }
+  return v;
+}
+
 float waveHeight(float x, float t) {
   float h = 0.0;
   h += 0.050 * sin(x * 3.0 + t * 1.0);   // 大きなうねり
   h += 0.025 * sin(x * 7.0 - t * 1.6);   // 中くらいの波（逆向き）
   h += 0.012 * sin(x * 13.0 + t * 2.3);  // さざ波
+  h += 0.060 * (fbm(vec2(x * 1.5 + t * 0.2, t * 0.1)) - 0.5);
   return h;
 }
```

* `fbm(...)` は 0〜1 くらいの値なので，`- 0.5` で -0.5〜0.5 くらいにしてから足す
* `vec2(x * 1.5 + t * 0.2, t * 0.1)`：x 方向に流れつつ，y 方向にもゆっくり動かすことで，**形そのものがじわじわ変化** する

前の章の結果と比べてみてください．規則正しさが消えて，ぐっと自然になるはずです．

# まとめ

* **ハッシュ**：座標 → でたらめっぽい 0〜1（でも同じ座標なら同じ値）
* **バリューノイズ**：マス目の角にランダムな値を置いて，なめらかにつなぐ
* **fBm**：ノイズを「細かく・弱く」しながら重ねる → 自然な模様
* `sin` の波にノイズを混ぜると，自然な揺らぎが出る

これで 2D の海を作る道具はすべてそろいました．次の章では，これまでの総まとめとして，夕日の海のイラストを完成させます！
