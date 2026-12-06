---
title: "番外編：波飛沫 ─ 波頭が砕ける海"
free: true
---

ステップ10で海は完成しましたが，この番外編ではもう一歩，**よりリアルな海** を目指します．

荒れ気味の海をよく見ると，ときどき波の山が崩れて **白く砕け**，風にあおられて **しぶきが吹き飛ぶ** のが見えます．これがあるだけで，海が一気に「生きている」感じになります．

![波飛沫](/images/books/p5js-glsl-ocean/11_breaking_waves.gif)

この章では，ステップ10の完成コード（`ocean.frag`）に，次の3つを足していきます．

* どこで波が崩れるかを決める **崩れやすさの地図**
* 崩れた波頭の **白い泡**
* 波頭から舞い上がり，風下へ流れる **しぶき**

`sketch.js` と `ocean.vert` は変えません．

# 1. 波はどこで崩れる？

本物の海では，すべての波が崩れるわけではありません．

* 波の **山が高くなりすぎた** ところで崩れる
* 風が強い場所や，波が重なった場所など，**崩れやすい海域** がある
* 崩れやすい場所は，時間とともに **移り変わる**

これをそのまま「2つの条件の掛け算」で表します．

```glsl
#define WIND normalize(vec2(0.3, 1.0))   // 風の向き（波の進む向きと同じ）

// 波が崩れている度合い：場所と時間でゆっくり変わる「崩れやすい海域」 × 波の山
float breaking(vec2 p, float h) {
  float zone = noise3(vec3(p * 0.09, uTime * 0.25));
  zone = smoothstep(0.55, 0.75, zone);              // ところどころだけ
  float crest = smoothstep(0.5, 0.85, h / MAX_H);   // 高い山だけ
  return zone * crest;
}
```

* `zone`：**崩れやすい海域**．`noise3` は 3D のノイズですが，ここでは「x, z の場所」と「時間」の3つを入れています．こうすると，場所によってムラのある模様が，時間とともにゆっくり形を変えていきます．`smoothstep(0.55, 0.75, ...)` で，ノイズの値が高いところ（全体のごく一部）だけを残します
* `crest`：**波の山**．高さ `h` を最大の高さ `MAX_H` で割って 0〜1 にし，高いところだけ 1 に近くなるようにします．ステップ9の泡と同じ考え方です
* 2つを掛け算するので，**崩れやすい海域に，高い山が来たときだけ** 1 に近くなります

`WIND` は風の向きです．しぶきや泡を流す向きに使います．波の進む向き（`oceanHeight` の最初の `dir`）と同じにしておくと自然です．

## 3D のノイズ

ステップ5で作ったノイズは 2D（`vec2` を入れる）でした．今回は「場所 + 時間」を入れたいので，3D 版を使います．

```glsl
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
```

* `hash13`：3D の座標から 0〜1 のでたらめな数を作る関数です．ステップ5の `hash` は `sin` を使っていましたが，ここでは掛け算と `fract` だけで作るハッシュを使っています（`sin` に大きな数を入れると，GPU によって結果がずれることがあるためです）
* `noise3`：2D のノイズは，マス目の **4つの角** の数をなめらかに混ぜていました．3D のノイズは，サイコロのような立方体の **8つの角** の数を混ぜます．`mix` が3段になっているだけで，やっていることは同じです

# 2. 崩れた波頭を白くする

まずは海面そのものを白く泡立たせます．`shadeOcean` の最後，泡の後ろに追加します．

```diff glsl
   float foam = smoothstep(0.55, 0.8, hNorm);
   col = mix(col, vec3(0.75, 0.55, 0.45), foam * 0.4);
+
+  // 崩れた波頭の白い泡
+  float b = breaking(p.xz, p.y);
+  float fn = noise3(vec3(p.xz * 4.0 - WIND * uTime * 1.5, uTime * 0.8));
+  float white = b * smoothstep(0.3, 0.7, fn);
+  vec3 foamCol = vec3(1.0, 0.8, 0.65) * (0.35 + 0.65 * max(dot(n, SUN_DIR), 0.0)) + skyColor(vec3(0.0, 1.0, 0.0)) * 0.3;
+  col = mix(col, foamCol, white * 0.9);
   return col;
 }
```

* `breaking(p.xz, p.y)`：海面の点 `p` の高さ `p.y` は，ちょうどその場所の波の高さです
* `fn`：泡の **まだら模様**．細かいノイズを風下へ流しながら（`- WIND * uTime * 1.5`），時間で形を変えています．`smoothstep` でまだらにして，のっぺりした白にならないようにします
* `foamCol`：泡の色．泡は水と違って光をよく跳ね返すので，**太陽に向いた面ほど明るい**（ステップ9の拡散光と同じ `dot(n, SUN_DIR)`）白に，空からの光を少し足しています．夕日に照らされるので，ほんのりオレンジがかった白です

ステップ10の泡（`foam`）は「高い山はいつも少し白っぽい」というものでしたが，こちらは「崩れた山だけが，はっきり白く砕ける」ものです．両方あることで，穏やかな波頭と砕けた波頭の違いが出ます．

# 3. しぶきは「体積」

次はしぶきです．しぶきは無数の小さな水滴の集まりで，海面のような「面」ではありません．

* 光は水滴の間をすり抜けて，**向こうが透けて見える**
* 水滴が密集しているところほど，向こうが見えなくなり，しぶきの色が見える

という，霧や湯気のような性質を持っています．こういうものは **体積（ボリューム）** として描きます．

体積の描き方は，「レイの上を少しずつ進みながら，その場所のしぶきの濃さを調べて，色と透け具合を積み重ねていく」というものです．

```
  目 ●──→ |░| |▒| |▓| |▒| ──→ 海面
          一歩ごとに「薄いすりガラス」を1枚重ねていくイメージ
```

一歩進むごとに，その一歩ぶんのしぶきを「1枚の薄いすりガラス」と考えます．

1. この1枚がどれだけ透けるか：`Tr = exp(-濃さ × 一歩の長さ)`
2. この1枚が光る量（しぶきの色 × 透けなかった分）を，それより手前で遮られた分を差し引いて足す
3. ここから先は，この1枚の分だけさらに見えにくくなる（`T *= Tr`）

最後に，しぶきを通り抜けて残った割合 `T` だけ，海面の色が見えます．`exp(-濃さ × 長さ)` は，ステップ7の霧と同じ式です．

:::message
この「体積を少しずつ積み重ねて描く」方法は **ボリュームレイマーチング** と呼ばれ，第3部の雲海では，これを本格的に使って雲を描きます．この章はその予告編のようなものです．
:::

# 4. しぶきを集める関数

```glsl
float hg(float c, float g) {
  float g2 = g * g;
  return (1.0 - g2) / (4.0 * 3.14159 * pow(1.0 + g2 - 2.0 * g * c, 1.5));
}

// 海面すれすれを飛ぶしぶきを集める．xyz = 光，w = 透けて見える割合
vec4 traceSpray(vec3 ro, vec3 rd, float tHit) {
  vec3 acc = vec3(0.0);
  float T = 1.0;
  float top = MAX_H + 1.0;                           // しぶきが届く高さの上限
  float t0 = rd.y < 0.0 ? max((ro.y - top) / -rd.y, 0.0) : 0.0;
  float t1 = min(tHit, 30.0);
  if (t1 <= t0) return vec4(acc, T);
```

まずは調べる区間を決めます．

* `acc` は集めた光，`T` は透けて見える割合（最初は 100%）
* しぶきは波の山から最大 1.0 くらいまでしか上がらないので，`MAX_H + 1.0` より上には存在しません．レイがこの高さまで下りてくる距離 `t0` から調べ始めます（ステップ8で探す範囲をしぼったのと同じ考え方です）
* 調べ終わりは，レイが海面に当たる距離 `tHit`．ただし遠くのしぶきは小さくて見えないので，30 で打ち切ります

```glsl
  vec3 sunCol = vec3(1.0, 0.8, 0.6);
  vec3 skyCol = skyColor(vec3(0.0, 1.0, 0.0));
  float ph = 0.35 + 5.0 * hg(dot(rd, SUN_DIR), 0.6);
```

しぶきの明るさの準備です．`ph` が大事なところで，**太陽のほうを見たときほど，しぶきがまぶしく光る** ようにしています．

水滴は，光を **ほとんど元の進行方向のまま，少しだけ曲げて散らす** 性質があります．だから太陽を背にして見るより，太陽のほうを向いて見た（逆光の）しぶきのほうが，ずっと明るく輝きます．`hg` はこの「光がどの向きに散らばりやすいか」を表す関数（ヘニエイ・グリーンスタイン関数）で，`dot(rd, SUN_DIR)` が 1 に近い（太陽のほうを見ている）ほど大きな値を返します．式の中身は覚えなくて大丈夫です．

```glsl
  float dt = (t1 - t0) / 48.0;
  float t = t0 + dt * hash13(vec3(gl_FragCoord.xy, uTime));
  for (int i = 0; i < 48; i++) {
    vec3 p = ro + rd * t;
```

区間を 48 歩に分けて進みます．歩き始めを `hash13` でピクセルごとに少しずらしているのは，すべてのピクセルが同じ位置で調べると，しぶきに **縞模様** が出てしまうからです．ずらすと縞がわずかなザラつきに変わり，目立たなくなります．

## 風に吹き流されるしぶき

```glsl
    // しぶきは風下へ吹き流される：高く舞うほど，風上の山から来たものとみなす
    float hgt0 = p.y - oceanHeightOct(p.xz, 3);
    vec2 src = p.xz - WIND * max(hgt0, 0.0) * 1.2;
    float h = oceanHeightOct(src, 3);
    float y = p.y - h;                               // その山からの高さ
```

ここがこの章のいちばんの工夫です．

しぶきは，波頭から **風下へ吹き流されながら** 舞い上がります．つまり，高いところにあるしぶきほど，**少し風上の山から飛んできた** ものです．

```
   風 →
            ░░▒  ← 高いしぶきは，風上の山から流されてきた
         ░▒▓▒
        ▓▓▓
   〜〜／＼〜〜〜  波の山
```

そこで，調べている点 `p` の海面からの高さ `hgt0` に応じて，**風上にずらした場所 `src`** の波の山を「しぶきの出どころ」とみなします．高く舞うほど，風上の山を見にいくわけです．こうするだけで，しぶきが波頭から風下へ斜めにたなびく形になります．

`y` は，その出どころの山からの高さです．

## しぶきの濃さ

```glsl
    if (y > 0.0 && y < 1.0) {
      float b = breaking(src, h);
      if (b > 0.0) {
        float n = noise3(vec3(p.xz * 3.0 - WIND * uTime * 2.0, p.y * 3.0 - uTime * 1.5));
        float n2 = noise3(p * 5.0 + uTime * 3.0);
        float d = b * exp(-y * 2.8) * smoothstep(0.35, 0.8, n * 0.7 + n2 * 0.3);
```

* 山より上（`y > 0`），1.0 未満の高さだけを調べます
* `b`：出どころの山が崩れているか．崩れていない山からは，しぶきは出ません
* `n`, `n2`：しぶきの **ムラ**．風下へ流れ（`- WIND * uTime * 2.0`），上へ舞い上がる（`- uTime * 1.5`）ノイズを，大きさ違いで2枚重ねています
* `exp(-y * 2.8)`：山に近いほど濃く，高く舞うほど薄くなる

```glsl
        float Tr = exp(-d * 14.0 * dt);
        acc += T * (sunCol * ph + skyCol * 0.8) * (1.0 - Tr);
        T *= Tr;
      }
    }
    t += dt;
  }
  return vec4(acc, T);
}
```

3. で説明した「すりガラスを1枚ずつ重ねる」計算です．しぶきの色は，太陽の光（逆光ほど強い `ph`）と，空からの光の足し算です．`14.0` はしぶきの「光のさえぎりやすさ」で，大きくするとしぶきが濃く，白くなります．

## 軽い高さの関数

しぶきの計算では，1ピクセルあたり 48 歩 × 2回，波の高さを調べます．ステップ8の `oceanHeight` は 6 本の波を重ねているので，そのまま使うとかなり重くなってしまいます．

そこで，**重ねる本数を指定できる** 版を作り，しぶきでは大きな波 3 本だけで済ませます．しぶきの出どころを決めるだけなら，細かいさざ波までは必要ないからです．

```diff glsl
-float oceanHeight(vec2 p) {
+// oct 本だけ波を重ねた高さ（しぶきの計算では少ない本数で軽く済ませる）
+float oceanHeightOct(vec2 p, int oct) {
   float h = 0.0;
   float amp = 0.8;
   float freq = 0.25;
   float speed = 0.9;
   vec2 dir = normalize(vec2(0.3, 1.0));
   for (int i = 0; i < OCTAVES; i++) {
+    if (i >= oct) break;
     h += amp * wave(p, dir, freq, uTime * speed, 3.0);
```

```glsl
float oceanHeight(vec2 p) {
  return oceanHeightOct(p, OCTAVES);
}
```

GLSL（WebGL1）では，`for` の回数に変数を使えないので，「最大 `OCTAVES` 回まわして，`oct` 回目で `break`」と書きます．`oceanHeight` は全部の本数で呼ぶだけの関数として残しておくので，これまでのコードは書き換えずに済みます．

# 5. しぶきを重ねる

最後に `main()` で，海面の色を計算したあと，霧をかける前に，しぶきを手前に重ねます．

```diff glsl
   if (t > 0.0) {
     vec3 p = ro + rd * t;
     vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
     col = shadeOcean(p, n, rd);
+    vec4 sp = traceSpray(ro, rd, t);
+    col = sp.rgb + sp.a * col;
     float fog = 1.0 - exp(-t * 0.008);
     col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
   }
```

`sp.rgb` がしぶきから届いた光，`sp.a` がしぶきを通して海面が透けて見える割合です．「しぶきの光 + 透けた分の海面」で，しぶき越しの海になります．

しぶきの調べ終わりを，海面に当たる距離 `t` にしているので，**手前の波の山の後ろに隠れたしぶきは，ちゃんと隠れます**．

# 6. 完成コード

`ocean.frag` の全体です．`sketch.js` と `ocean.vert` は，ステップ10の完成版のままで動きます．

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

// oct 本だけ波を重ねた高さ（しぶきの計算では少ない本数で軽く済ませる）
float oceanHeightOct(vec2 p, int oct) {
  float h = 0.0;
  float amp = 0.8;
  float freq = 0.25;
  float speed = 0.9;
  vec2 dir = normalize(vec2(0.3, 1.0));
  for (int i = 0; i < OCTAVES; i++) {
    if (i >= oct) break;
    h += amp * wave(p, dir, freq, uTime * speed, 3.0);
    dir = rot(1.1) * dir;
    amp *= 0.5;
    freq *= 1.9;
    speed *= 1.38;
  }
  return h;
}

float oceanHeight(vec2 p) {
  return oceanHeightOct(p, OCTAVES);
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


// ---- 波飛沫 ------------------------------------------------------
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

#define WIND normalize(vec2(0.3, 1.0))   // 風の向き（波の進む向きと同じ）

// 波が崩れている度合い：場所と時間でゆっくり変わる「崩れやすい海域」 × 波の山
float breaking(vec2 p, float h) {
  float zone = noise3(vec3(p * 0.09, uTime * 0.25));
  zone = smoothstep(0.55, 0.75, zone);              // ところどころだけ
  float crest = smoothstep(0.5, 0.85, h / MAX_H);   // 高い山だけ
  return zone * crest;
}

float hg(float c, float g) {
  float g2 = g * g;
  return (1.0 - g2) / (4.0 * 3.14159 * pow(1.0 + g2 - 2.0 * g * c, 1.5));
}

// 海面すれすれを飛ぶしぶきを集める．xyz = 光，w = 透けて見える割合
vec4 traceSpray(vec3 ro, vec3 rd, float tHit) {
  vec3 acc = vec3(0.0);
  float T = 1.0;
  float top = MAX_H + 1.0;                           // しぶきが届く高さの上限
  float t0 = rd.y < 0.0 ? max((ro.y - top) / -rd.y, 0.0) : 0.0;
  float t1 = min(tHit, 30.0);
  if (t1 <= t0) return vec4(acc, T);
  vec3 sunCol = vec3(1.0, 0.8, 0.6);
  vec3 skyCol = skyColor(vec3(0.0, 1.0, 0.0));
  float ph = 0.35 + 5.0 * hg(dot(rd, SUN_DIR), 0.6);
  float dt = (t1 - t0) / 48.0;
  float t = t0 + dt * hash13(vec3(gl_FragCoord.xy, uTime));
  for (int i = 0; i < 48; i++) {
    vec3 p = ro + rd * t;
    // しぶきは風下へ吹き流される：高く舞うほど，風上の山から来たものとみなす
    float hgt0 = p.y - oceanHeightOct(p.xz, 3);
    vec2 src = p.xz - WIND * max(hgt0, 0.0) * 1.2;
    float h = oceanHeightOct(src, 3);
    float y = p.y - h;                               // その山からの高さ
    if (y > 0.0 && y < 1.0) {
      float b = breaking(src, h);
      if (b > 0.0) {
        float n = noise3(vec3(p.xz * 3.0 - WIND * uTime * 2.0, p.y * 3.0 - uTime * 1.5));
        float n2 = noise3(p * 5.0 + uTime * 3.0);
        float d = b * exp(-y * 2.8) * smoothstep(0.35, 0.8, n * 0.7 + n2 * 0.3);
        float Tr = exp(-d * 14.0 * dt);
        acc += T * (sunCol * ph + skyCol * 0.8) * (1.0 - Tr);
        T *= Tr;
      }
    }
    t += dt;
  }
  return vec4(acc, T);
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

  // 崩れた波頭の白い泡
  float b = breaking(p.xz, p.y);
  float fn = noise3(vec3(p.xz * 4.0 - WIND * uTime * 1.5, uTime * 0.8));
  float white = b * smoothstep(0.3, 0.7, fn);
  vec3 foamCol = vec3(1.0, 0.8, 0.65) * (0.35 + 0.65 * max(dot(n, SUN_DIR), 0.0)) + skyColor(vec3(0.0, 1.0, 0.0)) * 0.3;
  col = mix(col, foamCol, white * 0.9);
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
    vec4 sp = traceSpray(ro, rd, t);
    col = sp.rgb + sp.a * col;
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

# やってみよう

* `breaking` の `smoothstep(0.55, 0.75, zone)` を `smoothstep(0.4, 0.6, zone)` にすると？（あちこちで波が砕ける，荒れた海になります）
* `WIND` を `normalize(vec2(1.0, 0.3))` にして，横風にしてみる
* しぶきの `exp(-y * 2.8)` を `exp(-y * 1.5)` にすると，しぶきが高く舞い上がります
* `SUN_DIR` を太陽を背にする向き（`normalize(vec3(0.0, 0.06, -1.0))`）にすると，しぶきの光り方はどう変わる？

:::message
しぶきを足すと，シェーダーはかなり重くなります．カクカクするときは，`traceSpray` の `48`（2か所）を `24` に減らすか，`min(tHit, 30.0)` の `30.0` を `20.0` にして，しぶきを描く範囲を狭めてください．
:::

# まとめ

* 波が崩れる場所は「崩れやすい海域（場所 + 時間のノイズ）× 波の山」で決める
* 崩れた波頭は，まだらのノイズで白い泡にする
* しぶきは体積．少しずつ進みながら，透け具合を積み重ねて描く
* 高く舞うしぶきほど風上の山から来たとみなすと，風下へたなびく形になる
* 水滴は光を前に散らすので，逆光のしぶきはまぶしく輝く

次の第3部では，ここで少しだけ使った「体積を積み重ねて描く」方法を本格的に使って，海の上空に広がる **雲海** を描いていきます☁️
