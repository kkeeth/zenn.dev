---
title: "ステップ8: 波打つ海面 ─ レイマーチング"
free: true
---

前の章では平らな海を描きました．この章では，その海面を **3D の波で波打たせ**，レイが波に当たる場所を見つけます．

![法線を色で表示した波](/images/books/p5js-glsl-ocean/09_normals.png)

ちょっと不思議な色ですが，これは「波の面がどっちを向いているか」を色で表したものです．この章の最後には，この画像が動くようになります．

# 8.1 海面 ＝ 高さの地図

3D の海面は，**「海の上の位置 (x, z) を入れると，そこの水面の高さが返ってくる関数」** で表します．

```glsl
float oceanHeight(vec2 p);  // p = (x, z) → 高さ
```

これはステップ4の `waveHeight(x)` の 3D 版です．2D では横位置 x だけで高さが決まりましたが，3D では海面上の位置 (x, z) の2つで決まります．地図の各地点に標高が書いてある **等高線地図** のようなイメージです．

# 8.2 斜めに進む波

2D の波は `sin(x * k + t)` でした．これは「x 方向（右）に並んだ波」です．3D では，波は **いろんな方向** に進みます．

ここで，ステップ3で出てきた **内積 `dot`** を使います．

```glsl
float x = dot(p, dir) * freq + phase;
```

* `dir`：波が進む向き（長さ 1 の `vec2`）
* `dot(p, dir)`：位置 `p` が **`dir` の方向にどれだけ進んだところにあるか**

`dir = (1, 0)` なら `dot(p, dir)` は `p.x` そのもので，2D と同じ波になります．`dir` を斜めにすれば，**斜めに並んだ波** になります．`dot` を使うだけで，好きな方向の波が作れるわけです．

# 8.3 1本の波の形

1本の波を返す関数 `wave` を新しく作り，`skyColor` の前に追加します．

```glsl
// 1本の波：0〜1 の値を返す．sharp を大きくすると波頭がとがる
float wave(vec2 p, vec2 dir, float freq, float phase, float sharp) {
  float x = dot(p, dir) * freq + phase;
  x += 1.5 * noise(p * freq * 0.7);   // ノイズで波の列を少し乱す
  float w = 0.5 + 0.5 * sin(x);
  return pow(w, sharp);
}
```

3つの工夫をしています．

1. `0.5 + 0.5 * sin(x)`：-1〜1 の `sin` を 0〜1 に変換
2. `pow(w, sharp)`：ステップ3でやった **「山だけとがらせる」** 変形．本物の海の波は山がとがって谷が平らなので，ぐっとリアルになります
3. `x += 1.5 * noise(...)`：波の位置をノイズで少しずらす．これがないと，波がまっすぐな列になって **規則的すぎる「ウロコ模様」** に見えてしまいます

:::message
`noise` 関数はステップ5で作ったものと同じです．`hash` と `noise` をステップ5からコピーして，`wave` より前に置いてください．
:::

# 8.4 波を重ねる

2D と同じく，大きな波から小さな波まで重ねます．海面の高さを返す関数 `oceanHeight` を新しく作り，`wave` の後ろに追加します．

```glsl
float oceanHeight(vec2 p) {
  float h = 0.0;
  float amp = 0.8;      // 高さ
  float freq = 0.25;    // 細かさ
  float speed = 0.9;    // 速さ
  vec2 dir = normalize(vec2(0.3, 1.0));
  for (int i = 0; i < OCTAVES; i++) {
    h += amp * wave(p, dir, freq, uTime * speed, 3.0);
    dir = rot(1.1) * dir;   // 次の波は向きを変える
    amp *= 0.5;             // 次の波は半分の高さ
    freq *= 1.9;            // 次の波は約2倍細かく
    speed *= 1.38;          // 次の波は少し速く
  }
  return h;
}
```

ステップ5の fBm とほとんど同じ形ですね！違いは，**1回ごとに波の向きを回転させている** ことです．回転に使う関数 `rot` も新しく作り，`hash` の前に追加します．

```glsl
mat2 rot(float a) {
  float c = cos(a);
  float s = sin(a);
  return mat2(c, s, -s, c);
}
```

`rot(a) * dir` で，矢印 `dir` を角度 `a`（ラジアン．1.1 ≒ 63°）だけ回転できます．`mat2` は「矢印を回転・変形させる道具（行列）」ですが，ここも **おまじないとしてコピペで OK** です．いろんな方向の波が重なることで，3D の海らしい複雑な表面になります．

## 細かい波ほど少し速い？

`speed *= 1.38` に注目してください．波が約2倍細かくなるとき，速さは約1.4倍にしています．

実は，**深い海では，細かい波ほど遅く，大きなうねりほど速く進みます**．ただし，このコードの `speed` は `sin` の中で「位相」をずらす速さなので，波の山が実際に動く速さは `speed / freq` です．`freq` が 1.9 倍になる一方 `speed` は 1.38 倍（≒ 1.9 の平方根）なので，実際の進む速さは **細かい波ほど遅く** なります．物理の法則に（ざっくり）合わせているわけです．数字の意味がわからなくても，「この比率にすると自然に見える」と思っておけば OK です．

`amp` の合計は 0.8 + 0.4 + 0.2 + … ≒ 1.58 なので，海面の高さは **0〜1.6 の間** に収まります．これを `MAX_H` という定数にしておきます．次で使います．波を重ねる回数 `OCTAVES` と一緒に，`uniform` の下に追加します．

```diff glsl
 uniform vec2 uResolution;
 uniform float uTime;
+
+const int OCTAVES = 6;
+const float MAX_H = 1.6;     // 波の最大の高さ（振幅の合計より少し大きく）
```

# 8.5 レイと波の当たりを探す（レイマーチング）

平らな海なら `t = ro.y / -rd.y` で一発で当たる場所がわかりました．でも波打つ海面では，そんな簡単な式はありません．

そこで，**レイに沿って少しずつ進みながら，海面より下に潜ったかどうか** を調べます．これが **レイマーチング** です（march ＝ 行進する）．

## 「海面より上か下か」の判定

レイの上の点 `p` について

```glsl
float d = p.y - oceanHeight(p.xz);
```

を計算します．

* `d > 0`：点が海面より **上**（まだ空中）
* `d < 0`：点が海面より **下**（水中に潜った！）

`d` がプラスからマイナスに変わったところに，海面があります．

## 探す範囲をしぼる

ここで `MAX_H` が活躍します．海面の高さは必ず 0〜`MAX_H` の間にあるので，

* 高さ `MAX_H` の面に届く前は，絶対に海面に当たらない
* 高さ 0 の面に届いたときには，絶対に海面より下にいる

ことがわかります．つまり，**当たる場所は，この2つの面の間に必ずある**．平らな海と同じ計算で，

```glsl
float tNear = (ro.y - MAX_H) / -rd.y;  // 高さ MAX_H の面に届く距離
float tFar = ro.y / -rd.y;             // 高さ 0 の面に届く距離
```

がわかるので，`tNear` から `tFar` までを，80等分して順番に調べていきます．分割数は定数 `STEPS` にしておきます．

```diff glsl
 const int OCTAVES = 6;
 const float MAX_H = 1.6;     // 波の最大の高さ（振幅の合計より少し大きく）
+const int STEPS = 80;
```

レイと海面の当たりを探す関数 `traceOcean` を新しく作り，`skyColor` の後ろに追加します．

```glsl
float traceOcean(vec3 ro, vec3 rd) {
  if (rd.y >= 0.0) return -1.0;   // 上を向いていたら当たらない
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
      // 潜った！ 直前の点との間で，ちょうど d = 0 になる場所を推定する
      return mix(tPrev, t, dPrev / (dPrev - d));
    }
    tPrev = t;
    dPrev = d;
  }
  return tFar;
}
```

* `dt`：1歩の大きさ
* ループで1歩ずつ進み，`d < 0`（潜った）になったら止まる
* 戻り値は「当たるまでの距離 `t`」．上を向いていて当たらないときは `-1.0`

`tFar` を `600.0` で打ち切っているのは，地平線ギリギリのレイだと `tFar` がとんでもなく大きくなるからです．そんな遠くは霧で見えないので，問題ありません．

## 最後のひと工夫：線形補間

1歩ずつ進んでいるので，「潜った」とわかった時点では，本当の海面より **少し行き過ぎて** います．そのままだと，海面がガタガタの階段状に見えてしまいます．

そこで，**直前の点（まだ上にいた）と今の点（潜った）の間で，ちょうど `d = 0` になる場所を推定** します．

```
d
 │●  ← dPrev（プラス）
 │  ＼
─┼────●──────── d = 0 ← ここを求めたい
 │       ＼
 │          ●  ← d（マイナス）
 └──────────────── t
   tPrev        t
```

2点を直線で結んで，それが 0 を横切る場所を求めています．

```glsl
return mix(tPrev, t, dPrev / (dPrev - d));
```

`dPrev / (dPrev - d)` は「全体の落差のうち，0 までの落差の割合」です．たとえば `dPrev = 0.3`，`d = -0.1` なら，0.3 / 0.4 = 0.75 なので，`tPrev` から `t` までの 75% のところが当たりです．たったこれだけで，ガタガタがほとんど消えます．

# 8.6 法線 ＝ 面の向き

当たった場所がわかったら，次の章で光を当てるために **その場所の面がどっちを向いているか** が必要です．この「面に垂直な向き」を **法線（ほうせん）** と呼びます．

```
      ↑ 法線        ↗ 法線
  ────────      ／
  平らな面    傾いた面
```

* 平らな水面の法線は真上 `(0, 1, 0)`
* 傾いた面の法線は，傾いた分だけ倒れる

法線は，**すぐ隣の高さと比べる** ことで求められます．法線を求める関数 `oceanNormal` を新しく作り，`traceOcean` の後ろに追加します．

```glsl
vec3 oceanNormal(vec2 p, float eps) {
  float h = oceanHeight(p);
  float hx = oceanHeight(p + vec2(eps, 0.0));  // 少し右の高さ
  float hz = oceanHeight(p + vec2(0.0, eps));  // 少し奥の高さ
  return normalize(vec3(h - hx, eps, h - hz));
}
```

* 右のほうが高い（`hx > h`）→ 面は左に傾いている → 法線は左（x マイナス）に倒れる
* 奥のほうが高い（`hz > h`）→ 法線は手前（z マイナス）に倒れる
* 平らなら `h - hx = 0`，`h - hz = 0` → 法線は真上

`eps`（イプシロン）は「どれだけ隣を見るか」の小さな距離です．遠くの海は細かい波がチラつくので，**遠くほど `eps` を大きく** して，細かい凹凸をならしています．

```glsl
vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
```

## 法線を色で見る

計算結果を目で確かめるために，ステップ2の「値をそのまま色にする」テクニックを使います．

`main()` の平らな海の部分を，`traceOcean` と `oceanNormal` を使う形に置き換えます．

```diff glsl
   vec3 col = skyColor(rd);
-
-  // 高さ 0 の平らな海と交差するか？
-  if (rd.y < 0.0) {
-    float t = ro.y / -rd.y;
+  float t = traceOcean(ro, rd);
+  if (t > 0.0) {
     vec3 p = ro + rd * t;
-
-    // 市松模様（遠近感の確認用）
-    vec2 cell = floor(p.xz);
-    float checker = mod(cell.x + cell.y, 2.0);
-    vec3 sea = mix(vec3(0.0, 0.15, 0.3), vec3(0.0, 0.3, 0.5), checker);
-
-    // 遠くほど空の色に溶かす（霧）
-    float fog = 1.0 - exp(-t * 0.02);
-    col = mix(sea, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
+    vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
+    col = n * 0.5 + 0.5;   // 法線を色として表示
+    float fog = 1.0 - exp(-t * 0.008);
+    col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
   }
```

法線の各成分は -1〜1 なので，`* 0.5 + 0.5` で 0〜1 に変換して色にしています．霧は，波が見えるように `0.02` → `0.008` と薄くしました．

* 真上を向いた面 `(0, 1, 0)` → `(0.5, 1.0, 0.5)` → 明るい緑
* 法線が右に倒れた面 → 赤っぽく
* 法線が手前（z マイナス）に倒れた面 → 青が減って黄緑っぽく

色がなめらかに変化していれば，法線の計算はうまくいっています．

# 8.7 完成コード

完成コードに進む前に，次の章で使う **太陽** を空の関数に入れておきます（`SUN_DIR` が太陽の方向です）．定数の下に `SUN_DIR` を追加し，`skyColor` を次のように変えます．

```diff glsl
 const int STEPS = 80;
 
+#define SUN_DIR normalize(vec3(0.0, 0.18, 1.0))
+
```

```diff glsl
 vec3 skyColor(vec3 rd) {
   float y = max(rd.y, 0.0);
-  return mix(vec3(0.80, 0.86, 0.92), vec3(0.18, 0.40, 0.75), pow(y, 0.6));
+  vec3 col = mix(vec3(0.80, 0.86, 0.92), vec3(0.18, 0.40, 0.75), pow(y, 0.6));
+  float sun = max(dot(rd, SUN_DIR), 0.0);
+  col += vec3(1.0, 0.85, 0.6) * pow(sun, 2000.0) * 3.0; // 太陽の本体
+  col += vec3(1.0, 0.7, 0.4) * pow(sun, 64.0) * 0.3;    // 太陽のまわりの光
+  return col;
 }
```

ここまでの変更をすべて反映した `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

const int OCTAVES = 6;
const float MAX_H = 1.6;     // 波の最大の高さ（振幅の合計より少し大きく）
const int STEPS = 80;

#define SUN_DIR normalize(vec3(0.0, 0.18, 1.0))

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
  vec3 col = mix(vec3(0.80, 0.86, 0.92), vec3(0.18, 0.40, 0.75), pow(y, 0.6));
  float sun = max(dot(rd, SUN_DIR), 0.0);
  col += vec3(1.0, 0.85, 0.6) * pow(sun, 2000.0) * 3.0; // 太陽の本体
  col += vec3(1.0, 0.7, 0.4) * pow(sun, 64.0) * 0.3;    // 太陽のまわりの光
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

void main() {
  vec2 uv = (gl_FragCoord.xy - 0.5 * uResolution) / uResolution.y;

  // カメラ
  vec3 ro = vec3(0.0, 3.0, uTime * 1.5);           // カメラの位置
  vec3 target = ro + vec3(0.0, -0.12, 1.0);        // 見ている点
  vec3 forward = normalize(target - ro);
  vec3 right = normalize(cross(vec3(0.0, 1.0, 0.0), forward));
  vec3 up = cross(forward, right);
  vec3 rd = normalize(uv.x * right + uv.y * up + 1.6 * forward);

  vec3 col = skyColor(rd);
  float t = traceOcean(ro, rd);
  if (t > 0.0) {
    vec3 p = ro + rd * t;
    vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
    col = n * 0.5 + 0.5;   // 法線を色として表示
    float fog = 1.0 - exp(-t * 0.008);
    col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
  }

  gl_FragColor = vec4(col, 1.0);
}
```

# やってみよう

* `OCTAVES` を 1, 2, 3… と変えて，波が重なっていく様子を見る
* `wave` の `sharp`（`3.0`）を `1.0` や `6.0` にしてみる
* `amp` の初期値を 0.8 から 1.5 にして，嵐の海にする（`MAX_H` も合計に合わせて大きくすること！）
* `STEPS` を 20 にすると？（遠くの波がガタつくはずです）

:::message alert
`MAX_H` が実際の波の高さより小さいと，探す範囲から波の頂上がはみ出して，**波のてっぺんが切れたような見た目** になります．振幅を変えたら `MAX_H` も必ず調整しましょう．
:::

# まとめ

* 3D の海面は「(x, z) → 高さ」の関数
* `dot(p, dir)` で好きな方向の波が作れる．回転させながら重ねる
* レイマーチング：少しずつ進んで「海面より下に潜ったか」を調べる
* 探す範囲を「高さ 0〜MAX_H の間」にしぼると効率がいい
* 最後に線形補間すると，ガタガタが消える
* 法線は隣の高さとの差から求める

次の章では，この法線を使って **光と色** をつけ，本物の海に仕上げます！
