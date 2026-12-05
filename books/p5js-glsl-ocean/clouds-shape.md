---
title: "ステップ14: もくもくの形 ─ 雲の粒を集める"
---

前の章で光は本物っぽくなりましたが，雲の形はノイズのかたまりで，どこか **霧っぽい** ままでした．この章では，雲海らしい **もくもくした形** を作ります．

![粒を集めて作った雲](/images/books/p5js-glsl-ocean/15_cloud_puffs.jpg)

ひとつひとつの雲が「かたまり」になり，大きな雲・小さなちぎれ雲・その間からのぞく海，という雲海らしい景色になりました．

# 14.1 ノイズだけでは「もくもく」にならない

飛行機から見下ろす雲海の雲（積雲）をよく見ると，

* カリフラワーのような **丸いこぶの集まり** でできている
* **底は平ら** で，上はふくらんでいる
* 大きな雲のまわりに，**小さなちぎれ雲** が散らばっている

という特徴があります．ノイズは「なめらかに増えたり減ったりする模様」なので，こういう **丸いかたまり** はなかなか作れません．

そこで発想を変えて，

> 丸い「粒（パフ）」をたくさん置いて，それをくっつけて雲にする

という方法をとります．綿をちぎって並べていくようなイメージです．

# 14.2 距離で形を表す（SDF）

丸い粒を描くために，**「その点から形の表面まで，どれだけ離れているか」** で形を表す方法を使います．これを **SDF**（Signed Distance Function：符号付き距離関数）と呼びます．

たとえば，中心が `c`，半径が `r` の球なら，

```glsl
float d = length(p - c) - r;
```

* `d > 0`：球の **外**．値は表面までの距離
* `d = 0`：ちょうど **表面**
* `d < 0`：球の **中**

という値になります．ステップ2で太陽の円を描いたとき，`length` で中心からの距離を測りましたね．あれの 3D 版です．

球を **楕円体**（つぶれた球）にしたいときは，座標を半径で割ってから球として測ります．

```glsl
vec3 q = (p - c) / vec3(rx, ry, rx);   // 横 rx，縦 ry に引き伸ばした球
float d = (length(q) - 1.0) * min(rx, ry);
```

最後の `* min(rx, ry)` は，割り算で縮んだ距離をだいたい元のスケールに戻すためです（正確な距離ではありませんが，雲には十分です）．

# 14.3 マス目ごとに粒を1つ置く

粒を何千個も置いて，全部との距離を測るのは重すぎます．そこで，ステップ5のノイズと同じように **床をマス目に区切り，1マスに粒を1つずつ置く** ことにします．

```
  ┌─────┬─────┬─────┐
  │  ●  │    ●│ ●   │   各マスの中に，でたらめな位置・大きさの粒を1つ
  ├─────┼─────┼─────┤
  │   ● │  ★  │  ●  │   ★ の点から近い粒を探すときは，
  ├─────┼─────┼─────┤   自分のマスと，まわりの 8 マスだけ見ればいい
  │●    │   ● │  ●  │
  └─────┴─────┴─────┘
```

ある点から一番近い粒は，自分のマスか，そのまわりの8マスのどれかに入っているはずです．なので **9マス分だけ** 調べれば OK です．

粒の位置や大きさを決めるのには，4つのでたらめな数をまとめて返すハッシュを使います．

```glsl
// 4 つの乱数をまとめて返すハッシュ
vec4 hash42(vec2 p) {
  vec4 p4 = fract(vec4(p.xyxy) * vec4(0.1031, 0.1030, 0.0973, 0.1099));
  p4 += dot(p4, p4.wzxy + 33.33);
  return fract((p4.xxyz + p4.yzzw) * p4.zywx);
}
```

マスの番号を入れると，`h.x`〜`h.w` の4つの数（どれも 0〜1）が出てきます．同じマスなら毎回同じ数が出るので，粒はちらつかずにその場にとどまります．

# 14.4 粒をなめらかにくっつける（smin）

いくつもの形の SDF を **ひとつにまとめる** には，`min` を使います．「どれか一番近い表面までの距離」が，まとめた形の距離になるからです．

ただ `min` だと，粒と粒のつなぎ目がカクッと折れて，ボールを並べたように見えてしまいます．そこで，**つなぎ目をなめらかにふくらませる `min`** を使います．

```glsl
// なめらかな min：2つの形をくっつける
float smin(float a, float b, float k) {
  float h = max(k - abs(a - b), 0.0) / k;
  return min(a, b) - h * h * k * 0.25;
}
```

* `a` と `b` が離れている（`k` 以上違う）ときは，ふつうの `min` と同じ
* `a` と `b` が近いとき（2つの粒の境目あたり）は，`min` より少し **小さい値** になる．距離が小さい ＝ 形がふくらむ，なので，つなぎ目が肉付きよくなめらかにつながる
* `k` が大きいほど，広い範囲でなめらかにつながる

```
   min（カクッ）           smin（なめらか）
    ○○                    ⬭
   （くびれる）            （溶け合う）
```

# 14.5 一階層ぶんの粒を作る

ここまでの道具で，「ある大きさの粒をマス目に並べた形」の距離を返す関数を作ります．

```glsl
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
```

長いですが，やっていることは 14.3 の図そのものです．

* `id = floor(p.xz / cell)`：今いるマスの番号．`cell` はマスの大きさ
* 二重ループで，自分のマスとまわり8マスを順番に見る
* `cxz`：粒の中心の位置（x と z）．マスの中で 20%〜80% の範囲のでたらめな位置
* `rx`, `ry`：粒の横と縦の半径．`rxR` や `ryR` で指定した範囲の中から，でたらめに選ぶ
* `cy`：粒の中心の高さ．`h3 * h3` と2乗しているので，低い位置の粒が多くなります
* `ryy = q.y > 0.0 ? ry : ry * 0.45`：**粒の中心より下は，縦の半径を半分以下にする**．これで「底が平らで，上がふくらんだ」雲らしい粒になります
* 最後に `smin` で，9つの粒をなめらかにくっつけていく

`d = 1e3` は「とても遠い（1000）」という意味の初期値です．

## 粒が出るか出ないか

```glsl
      float s = smoothstep(h.w - 0.12, h.w + 0.12, prob);
      if (s <= 0.0) continue;
```

すべてのマスに粒があると，雲がびっしり敷き詰められてしまいます．そこで，マスごとのでたらめな数 `h.w` と，その場所の「粒の出やすさ」`prob` を比べて，**`prob` が `h.w` より大きいマスにだけ粒を置く** ようにしています．`prob` が 0.3 なら約 30% のマスに，0.8 なら約 80% のマスに粒が出ます．

`smoothstep` で境目をぼかしているのがポイントです．`prob` が少しずつ下がっていくと，粒は **パッと消えるのではなく，`sz` で小さくなりながら消えていきます**．時間とともに雲の量が変わっても，粒がちらつきません．

# 14.6 群れの場（どこに雲が集まるか）

本物の雲海は，雲がびっしり詰まっている場所もあれば，まばらな場所もあります．この「どこに雲が集まるか」を決めるのが，**群れの濃さ** です．

```glsl
#define COVERAGE 0.66     // 雲の量．下げると粒がまばらになり，海が見えやすくなる

// 群れの濃さ（0 = 粒がまばら / 1 = 粒が密集して大きな塊になる）
float coverage(vec2 xz, int oct) {
  float c = fbm2(xz * 0.03 + vec2(13.1, 7.7), oct);
  return clamp((c - 0.5) * 2.6 + (COVERAGE - 0.5) * 1.6 + 0.5, 0.0, 1.0);
}
```

* `fbm2(xz * 0.03 ...)`：とても大きく引き伸ばした **2D のノイズ**．床の上に「雲が集まりやすい地域」と「まばらな地域」の地図を作ります．高さには関係ないので 2D で十分です
* `(c - 0.5) * 2.6`：コントラストを強めて，集まる・まばらの差をはっきりさせる
* `(COVERAGE - 0.5) * 1.6`：全体の雲の量を調整する

`fbm2` は，前の章までの `fbm3` の 2D 版です（`noise2` や `hash12` と一緒に，完成コードに入っています）．中身は `fbm3` と同じ作りで，回転に 2D の回転行列 `ROT2` を使っています．

:::message
前の章までの `COVERAGE 0.42` は削除して，この `COVERAGE 0.66` に置き換えます．同じ名前ですが，役割が「ノイズから引く量」から「群れの濃さ」に変わったので，ちょうどいい値も変わっています．
:::

# 14.7 大・中・小の粒を重ねる

雲の形の全体は，大きさの違う3つの階層の粒を重ねて作ります．

```glsl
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
```

| 階層 | マスの大きさ | 粒の出やすさ | 役割 |
| --- | --- | --- | --- |
| 大 | 11.0 | 群れが濃い場所にだけ | どっしりした大きな雲の塊 |
| 中 | 4.6 | 群れの濃さに比例 | 雲の本体 |
| 小 | 2.3 | どこにでも少し | ちぎれ雲，塊の表面のこぶ |

群れの濃さ `cov` によって，それぞれの階層の粒の出やすさを変えているのがポイントです．群れが濃い場所では大きな塊ができ，薄い場所では小さなちぎれ雲だけが散らばります．`seed`（`1.7`, `7.3`, `3.9`）は，階層ごとに違うでたらめな数が出るように，マスの番号をずらすための数です．

`lod` が `false` のときは，小さな粒を省きます．これは遠くの雲や，光の計算（ライトマーチ）で使います．小さな粒は遠くからは見えないし，影の計算にもあまり影響しないので，省いて軽くするわけです．

# 14.8 距離から濃さへ

`cloudSDF` が返すのは「雲の表面までの距離」です．ボリュームレイマーチングに必要なのは「その場所の雲の濃さ」なので，変換します．

```glsl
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
```

* `-sdf`：SDF は「中ほどマイナス」なので，符号を反転すると **「表面から中へ入るほど大きくなる値」** になります．これがそのまま濃さのもとになります．雲の中心ほど濃く，縁ほど薄い
* `(n - 0.5) * 2.0 * NOISE_AMP`：3D ノイズで表面を最大 `NOISE_AMP`（0.55）だけ **ふくらませたり，へこませたり** します．つるつるの楕円体が，ぐっと雲らしいでこぼこになります
* `detail` のときだけ，もう一段細かいノイズで **縁を削ります**．`1.0 - abs(dn * 2.0 - 1.0)` は，ノイズの値が 0.5 付近で 1，0 や 1 に近いと 0 になる「山の尾根」のような模様です．これで縁を削ると，雲の表面にカリフラワーのような **丸いこぶ** が浮き出ます．`(1.0 - smoothstep(0.0, 0.55, d))` で，削るのは縁の薄いところだけにしています
* `smoothstep(0.0, 0.08, y01)`：雲の層の底すれすれでは濃さを 0 にして，底をすっぱり平らにします

# 14.9 何もないところは一気に進む

粒の雲にすると，雲と雲の間に **何もない空間** がたくさんできます．そんな場所を細かい歩幅で調べるのはもったいないですよね．

ここで SDF が活躍します．SDF は「一番近い雲の表面までの距離」なので，**その距離までは絶対に雲がない** とわかります．だったら，そこまで一気に進んでしまえばいいんです．

```glsl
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
```

* ノイズで表面が最大 `NOISE_AMP` だけふくらむので，安全のため `sdf - NOISE_AMP` だけ進みます
* `continue` で，その回の残りの計算（濃さや光の計算）をまるごと飛ばします

この「表面までの距離だけ進む」方法は **スフィアトレーシング** と呼ばれ，SDF でいろいろな形を描くときの基本テクニックです．

さらに，雲の近くでも濃さがほぼ 0 だったときは，歩幅を少し大きくしています．

```glsl
          T *= Tr;
        } else {
          dt *= 1.3;                              // 雲の外側はさらに大またに
        }
        t += dt;
```

# 14.10 ライトマーチも粒の雲に

最後に，太陽に向かうライトマーチも，新しい雲の形を使うように変えます．小さな粒は省いた `cloudSDF(p, cov, false)` を使い，表面の近くのときだけ濃さを調べます．

```diff glsl
-float lightMarch(vec3 p) {
+float lightMarch(vec3 p, float cov) {
   float od = 0.0;
   float stepL = 0.14;
   for (int i = 0; i < 6; i++) {
     p += SUN_DIR * stepL;
     if (p.y > CLOUD_TOP) break;
-    od += density(p) * stepL;
+    float s = cloudSDF(p, cov, false);
+    if (s < NOISE_AMP) od += densityFromSDF(p, s, false) * stepL;
     stepL *= 1.55;                // だんだん大またに
   }
   return od;
 }
```

呼び出す側も，`lightMarch(p, cov)` と群れの濃さを渡すように変えます．群れの濃さは，ライトマーチで少し移動しても大きくは変わらないので，最初の点で計算したものを使い回しています．前の章までの `density` 関数は，もう使わないので削除します．

# 14.11 完成コード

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

vec3 sky(vec3 rd) {
  float h = max(rd.y, 0.0);
  vec3 c = mix(HORIZON, ZENITH, 1.0 - exp(-h * 6.5));
  float sd = max(dot(rd, SUN_DIR), 0.0);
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

vec3 ocean(vec3 rd) {
  vec3 n = vec3(0.0, 1.0, 0.0);              // 今は平らな海
  vec3 r = reflect(rd, n);
  float fres = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
  vec3 water = vec3(0.005, 0.04, 0.10);
  return mix(water, sky(r) * 0.7, fres);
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

    vec3 bg = ocean(rd);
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

      float t = tEnter;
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
    } else {
      bg = HORIZON;
    }
    col = acc + T * bg;
  }

  // 仕上げ：トーンマッピングとガンマ補正
  col = 1.0 - exp(-col * 0.8);
  col = pow(col, vec3(1.0 / 2.2));

  gl_FragColor = vec4(col, 1.0);
}
```

# やってみよう

* `COVERAGE` を `0.4` や `0.85` にしてみる（ちぎれ雲の海から，ぎっしりの雲海まで変わります）
* `ryy` の `0.45` を `1.0` にすると？（底が丸くなって，浮かんだボールのような雲になります）
* `cloudSDF` の中の `smin` を，ふつうの `min` に変えてみる（粒のつなぎ目に注目）
* `NOISE_AMP` を `0.0` にすると？（つるつるの楕円体の集まりになります．ノイズがどれだけ「雲らしさ」を作っているかがわかります）

# まとめ

* もくもくの雲は，丸い「粒」をくっつけて作る
* 形は SDF（表面までの距離）で表す．楕円体は座標を半径で割った球
* 粒はマス目に1つずつ置き，まわり9マスだけ調べる
* `smin` で粒をなめらかにくっつける
* 大きな群れの場で，どこに大きな塊ができ，どこがちぎれ雲になるかを決める
* SDF の値だけ一気に進めば，何もない空間を素早く飛ばせる（スフィアトレーシング）

雲海らしくなってきましたね！次の章では，雲の切れ間から見える **海** と，遠くの雲が空に溶けていく **空気遠近** を作り，景色として仕上げていきます．
