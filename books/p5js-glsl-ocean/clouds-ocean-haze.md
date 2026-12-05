---
title: "ステップ15: 雲の切れ間の海と，空気遠近"
---

雲の形と光ができました．この章では，雲のまわりの景色を仕上げます．

* 雲の切れ間からのぞく **海**（雲の影が落ちる）
* 遠くの雲が空に溶けていく **空気遠近**
* 空の仕上げ（**太陽の円盤** と **巻雲**）
* 色の仕上げ（**ACES トーンマッピング** と，縞模様をなくす工夫）

![海と空気遠近を加えた雲海](/images/books/p5js-glsl-ocean/16_cloud_ocean.jpg)

この章が終わると，第3部の完成形とほぼ同じ見た目になります．

# 15.1 雲の切れ間の海

ステップ11では，海を「平らな水面に空が映るだけ」にしていました．これを，雲の下にある海らしくしていきます．`ocean` 関数を，次のように書き換えます．

```glsl
vec3 ocean(vec3 ro, vec3 rd, float t) {
  vec3 p = ro + rd * t;
```

レイが海面に当たる場所 `p` を使いたいので，引数にカメラの位置 `ro` と，海面までの距離 `t` を追加しました．呼び出す側は次のようになります．

```glsl
    // 背景：雲の切れ間から見える海
    float tOcean = (OCEAN_Y - ro.y) / rd.y;
    vec3 bg = ocean(ro, rd, tOcean);
```

## さざ波

```glsl
  // 波の法線（遠くから見るので，細かい起伏だけ）
  vec2 w = p.xz * 1.6;
  float e = 0.05;
  float h0 = fbm2(w + uTime * 0.25, 3);
  float hx = fbm2(w + vec2(e, 0.0) + uTime * 0.25, 3);
  float hz = fbm2(w + vec2(0.0, e) + uTime * 0.25, 3);
  vec3 n = normalize(vec3(-(hx - h0) / e * 0.06, 1.0, -(hz - h0) / e * 0.06));
```

海はずっと下にあるので，第2部のような大きな波はいりません．`fbm2` で細かい起伏を作り，その **法線** だけを求めます．少しだけ右（`e`）と少しだけ奥の高さを比べて，傾きから面の向きを作る方法は，第2部のステップ8の `oceanNormal` と同じ考え方です．`0.06` は起伏の強さで，大きくすると海面がざわつきます．

## 雲の影

雲の切れ間から見える海は，**雲の影が落ちている** ところと，日なたのところがあります．これがあると，雲と海の位置関係がぐっとわかりやすくなります．

影を正確に計算するなら，海面の点から太陽に向かってライトマーチすればいいのですが，海のピクセルでそれをやるのは重すぎます．そこで，**群れの濃さ（`coverage`）を影の代わりに使う** という手抜きをします．

```glsl
  // 雲が落とす影：太陽の方向へさかのぼって，雲の層の群れの濃さを見る
  vec3 pc = p + SUN_DIR * ((CLOUD_BOT + 1.2 - p.y) / max(SUN_DIR.y, 0.05));
  float shadow = 1.0 - 0.9 * smoothstep(0.15, 0.65, coverage(pc.xz, 3));
```

```
                ☀
               ／
     ░░▒▒▓▓▒▒░●pc ← 太陽の方向へさかのぼって，雲の層を通る点
             ／
            ／
  〜〜〜〜〜●p〜〜〜〜 海面の点
```

* 海面の点 `p` から太陽の方向へさかのぼって，雲の層の高さ（底から 1.2 くらい）を通る点 `pc` を求めます．「レイと水平な面の交差」の式をここでも使っています
* その点の群れの濃さが濃ければ，そこには雲がたくさんあるはず → 影にする

さらに，雲の **真下** は，太陽の光だけでなく空からの光もさえぎられて暗くなります．

```glsl
  // 雲の真下は，空からの光もさえぎられて暗い
  float skyOcc = 1.0 - 0.75 * smoothstep(0.1, 0.7, coverage(p.xz, 2));
```

## 海の色

```glsl
  vec3 r = reflect(rd, n);
  float fres = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
  vec3 water = vec3(0.003, 0.03, 0.075) * (0.3 + 0.7 * shadow) * SUN_COL * 0.5
             + vec3(0.005, 0.04, 0.10) * skyOcc;
  vec3 refl = sky(r) * skyOcc * 0.7;
  vec3 col = mix(water, refl, fres);
  float spec = pow(max(dot(r, SUN_DIR), 0.0), 180.0);
  col += SUN_COL * spec * 2.5 * shadow;
```

フレネル効果・映り込み・ハイライトの組み立ては，第2部のステップ9と同じです．違うのは，

* 水の色を「太陽に照らされた分（影で暗くなる）」と「空に照らされた分（雲の真下で暗くなる）」の足し算にしている
* 映り込みとハイライトにも，`skyOcc` と `shadow` を掛けている

というところです．

## 雲と海の間の空気

最後に，雲の底から海面までの **空気の層** を通ってくる分，色を空気の色に寄せます．

```glsl
  // 雲の底から海面までの空気
  float depth = (CLOUD_BOT - OCEAN_Y) / max(-rd.y, 0.05);
  vec3 air = mix(ZENITH, HORIZON, 0.25) * 0.35 * (0.4 + 0.6 * skyOcc);
  col = mix(air, col, exp(-depth * 0.02));
  return col;
}
```

`depth` は，雲の底から海面までをレイが通る長さです．斜めに見る遠くの海ほど長くなり，空気の色にかすみます．ここでも `exp(-長さ × 濃さ)` ですね．

`ocean` の中で `coverage` を使うので，`ocean` 関数は `coverage` より **後ろ** に置いてください（GLSL では，関数は使う場所より前で定義しておく必要があります）．

# 15.2 空気遠近 ─ 遠くの雲を霞に溶かす

ステップ11から気になっていた，**地平線の近くの細い帯** を消しましょう．

遠くの山が青白くかすんで見えるように，遠くのものは空気の層を通ってくるので，空の色に近づいて見えます．これを **空気遠近** と呼びます．第2部の海でも「霧」として入れましたね．

まず，遠くの雲海が溶けていく **霞の色** を作ります．

```glsl
// 地平線付近の霞の色（遠くの雲海が溶けていく色）
vec3 hazeColor(vec3 rd) {
  vec3 hd = normalize(vec3(rd.x, 0.015, rd.z));
  vec3 c = sky(hd);
  float sd = max(dot(hd, SUN_DIR), 0.0);
  // 遠くの雲の面が受ける光
  c = mix(c, c * 0.85 + SUN_COL * 0.12, 0.5) + SUN_COL * 0.10 * pow(sd, 6.0);
  return c;
}
```

* `vec3(rd.x, 0.015, rd.z)`：レイを **地平線のほんの少し上** に向け直して，その方向の空の色を取ります
* さらに，遠くの雲の面が太陽に照らされている分の光を少し足します．太陽側の霞が明るく暖かくなります

そして，ループのあとで雲と背景をこの霞に溶かします．

```glsl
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
```

* `tFirst`：レイが **最初に雲に入った距離**．ループの中で，はじめて濃さが 0 より大きくなったときに記録します（コードの変更は完成コードを見てください）．雲がなかったら，雲の層に入った距離 `tEnter` を使います
* `fog = exp(-(距離 / 85)²)`：近くでは 1 に近く，85 くらいから急に 0 に近づく値．第2部の霧は `exp(-距離)` でしたが，こちらは2乗しているので，**近くはくっきり，遠くでいっきにかすむ** カーブになります．雲海の「遠くの地平線までもくもくが続いて，最後にすっと霞む」感じが出ます
* `acc = mix(haze * (1.0 - T), acc, fog)`：雲の色を霞の色に寄せます．`(1.0 - T)` を掛けているのは，**雲が濃かった分だけ** 霞にするためです（薄い雲が霞で真っ白になってしまわないように）
* `farK`：`MAX_DIST` で打ち切ったところ（ステップ11の細い帯）を，霞の色で隠します

霞の色は，ループの前に一度だけ計算しておきます．

```glsl
    vec3 haze = hazeColor(rd);
```

# 15.3 空の仕上げ

## 太陽側の地平線を暖かく

朝焼けや夕焼けの空は，太陽のある側の地平線がより明るく，暖かい色になります．`sky` 関数に追加します．

```diff glsl
 vec3 sky(vec3 rd) {
   float h = max(rd.y, 0.0);
-  vec3 c = mix(HORIZON, ZENITH, 1.0 - exp(-h * 6.5));
   float sd = max(dot(rd, SUN_DIR), 0.0);
+  vec3 c = mix(HORIZON, ZENITH, 1.0 - exp(-h * 6.5));
+  // 太陽側の地平線は，より明るく暖かく
+  float sideK = pow(max(dot(normalize(vec3(rd.x, 0.0, rd.z)), normalize(vec3(SUN_DIR.x, 0.0, SUN_DIR.z))), 0.0), 3.0);
+  c = mix(c, c * vec3(1.3, 1.05, 0.85), sideK * (1.0 - h) * WARM);
   c += SUN_COL * (0.025 * pow(sd, 4.0) + 0.14 * pow(sd, 40.0) + 0.6 * pow(sd, 600.0));
   return c;
 }
```

`sideK` は，レイと太陽を **真上から見て**（y を 0 にして）同じ向きかどうかを内積で測ったものです．太陽と同じ方角ほど 1 に近くなります．それに `(1.0 - h)` を掛けて地平線に近いところだけ，赤みを足しています．`WARM`（定数で 0.9）は暖かさの強さです．

## 太陽の円盤

これまでの太陽は「にじみ」だけでした．くっきりした **円盤** を足します．

```glsl
// 太陽の円盤
vec3 sunDisc(vec3 rd) {
  float sd = dot(rd, SUN_DIR);
  return SUN_COL * smoothstep(0.99955, 0.99975, sd) * 14.0;
}
```

`dot(rd, SUN_DIR)` が 1 にとても近い（太陽のほぼ真ん中を見ている）ときだけ光る，小さな円です．`smoothstep` で縁を少しだけぼかしています．`14.0` は円盤の明るさで，トーンマッピングで白く飛ぶくらい明るくしています．

## 巻雲

空の高いところに，筆でさっと掃いたような **巻雲**（すじ雲）を足します．

```glsl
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
```

* `rd.xz / (rd.y + 0.08)`：レイが **空の高いところにある天井** に当たる位置です．上を向くほど近く，地平線に近いほど遠くなるので，空にかかる雲らしい遠近感が出ます
* `vec2(uv.x * 0.35, uv.y * 1.6)`：縦横の伸ばし方を変えて，ノイズを **筋状** にします
* `fbm2(st + fbm2(...) * 1.5, 5)`：ノイズの座標を，別のノイズでずらしています．これは **ドメインワーピング** と呼ばれるテクニックで，模様が流れるようにうねります
* 色は地平線の色に太陽の光を足したもの．太陽に近い巻雲ほど明るく光ります

これらを，上を向いているレイの空に足します．

```glsl
  } else {
    col = cirrus(rd, col);
    col += sunDisc(rd);
    // 地平線のすぐ上にも，うっすら霞
    col = mix(col, hazeColor(rd), exp(-rd.y * 40.0) * 0.6);
  }
```

最後の行で，地平線のすぐ上の空にも霞をかけて，雲海の霞と空をなめらかにつないでいます．

## 太陽のにじみ

さらに，画面全体に **太陽の光のにじみ** を薄く足します．カメラのレンズに強い光が入ったときのような効果です．

```glsl
  // 太陽のにじみ（画面全体にかかる淡い光）
  float sd = max(dot(rd, SUN_DIR), 0.0);
  col += SUN_COL * 0.025 * pow(sd, 12.0);
```

# 15.4 色の仕上げ

## ACES トーンマッピング

これまでのトーンマッピング `1.0 - exp(-x)` は，明るいところを抑えるのは得意ですが，全体が少し **白っぽく，眠い** 色になりがちです．ここで，映画の色づくりで使われている **ACES** というトーンマッピングの近似式に変えます．

```glsl
// ACES トーンマッピング（映画でよく使われるカーブの近似）
vec3 aces(vec3 x) {
  return clamp((x * (2.51 * x + 0.03)) / (x * (2.43 * x + 0.59) + 0.14), 0.0, 1.0);
}
```

```diff glsl
   // 仕上げ：トーンマッピングとガンマ補正
-  col = 1.0 - exp(-col * 0.8);
+  col = aces(col * EXPOSURE);
   col = pow(col, vec3(1.0 / 2.2));
```

ACES のカーブは，暗いところは少し沈め，中間は少しコントラストを上げ，明るいところはなめらかに抑えます．雲の白さと影の締まりがぐっとよくなります．露出 `EXPOSURE` は定数で 0.68 にしています．

## 縞模様をなくす（ディザ）

ボリュームレイマーチングでは，すべてのピクセルが **同じ距離から，同じ歩幅で** 進むので，雲の中に **等高線のような縞模様** が出ることがあります．

これを消すには，**歩き始めの位置を，ピクセルごとに少しずつずらします**．

```glsl
      // バンディング対策：歩き始めをピクセルごとに少しずらす
      float dither = fract(52.9829189 * fract(dot(gl_FragCoord.xy, vec2(0.06711056, 0.00583715))) + uTime * 7.3);
      float t = tEnter + (0.035 + tEnter * 0.008) * dither;
```

* `dither` は，ピクセルごとに違う 0〜1 の数です（となりのピクセルと値がなるべくばらけるように作られた式です）
* 一歩の長さ × `dither` だけ，歩き始めをずらします
* `uTime * 7.3` で，毎フレームずらし方を変えています

すると，縞模様はピクセルごとのほんのわずかなザラつきに変わり，目にはほとんど見えなくなります．

## ビネットと粒子感

最後に，第2部のステップ10と同じビネットと，ごく弱い **粒子感**（フィルムのザラつき）を足します．

```glsl
  // ビネット
  vec2 q = gl_FragCoord.xy / uResolution;
  col *= 0.75 + 0.25 * pow(16.0 * q.x * q.y * (1.0 - q.x) * (1.0 - q.y), 0.2);
  // ごく弱い粒子感（グラデーションの縞を目立たなくする）
  col += (hash12(gl_FragCoord.xy + fract(uTime) * 100.0) - 0.5) / 255.0;
```

`/ 255.0` は，画面の色の「1段階」の大きさです．空のゆるやかなグラデーションは，画面の色の段階が足りずに縞に見えることがあるので，1段階ぶんのランダムな揺らぎを足して，段差を目立たなくしています．

# 15.5 完成コード

ここまでをまとめた `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

#define CLOUD_BOT 0.0      // 雲の層の底の高さ
#define CLOUD_TOP 4.0      // 雲の層のてっぺんの高さ
#define OCEAN_Y -14.0      // 海面の高さ（雲のずっと下）
#define MAX_DIST 170.0     // これより遠くは描かない
#define EXTINCTION 3.2     // 雲の「光のさえぎりやすさ」

#define SUN_DIR normalize(vec3(-0.35, 0.12, 1.0))
const vec3 SUN_COL = vec3(2.9, 1.9, 1.1);      // 太陽の光の色（明るさ込み）
const vec3 ZENITH  = vec3(0.09, 0.19, 0.46);   // 天頂の色
const vec3 HORIZON = vec3(0.98, 0.64, 0.42);   // 地平線の色
#define WARM 0.9                                // 太陽側の地平線の暖かさ
#define EXPOSURE 0.68                           // 露出

vec3 sky(vec3 rd) {
  float h = max(rd.y, 0.0);
  float sd = max(dot(rd, SUN_DIR), 0.0);
  vec3 c = mix(HORIZON, ZENITH, 1.0 - exp(-h * 6.5));
  // 太陽側の地平線は，より明るく暖かく
  float sideK = pow(max(dot(normalize(vec3(rd.x, 0.0, rd.z)), normalize(vec3(SUN_DIR.x, 0.0, SUN_DIR.z))), 0.0), 3.0);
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
  float sd = dot(rd, SUN_DIR);
  return SUN_COL * smoothstep(0.99955, 0.99975, sd) * 14.0;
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
    col = cirrus(rd, col);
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
```

# やってみよう

* `ocean` の `0.06`（さざ波の強さ）を `0.3` にしてみる
* 影の `0.9` を `0.0` にすると？（雲の影がなくなり，雲と海の距離感がわかりにくくなるはず）
* `fog` の `MAX_DIST * 0.5` を `MAX_DIST * 0.25` にすると？（霞の深い，幻想的な雲海になります）
* ACES の行を，前の `1.0 - exp(-col * 0.8)` に戻して見比べる

# まとめ

* 雲の影は，太陽の方向にさかのぼった点の「群れの濃さ」で手軽に近似できる
* 空気遠近：遠くの雲ほど霞の色に溶かす．2乗した `exp` で「近くはくっきり，遠くでいっきに」
* 巻雲は「空の天井」に貼った，筋状に伸ばしたノイズ
* ACES トーンマッピングで，白さと影の締まりを両立
* 歩き始めをピクセルごとにずらすと，縞模様が消える（ディザ）

景色としての雲海は完成です！次の章では，**時刻** を動かして，朝焼けから昼，夕焼け，そして月と星の夜まで，一日を巡らせます．
