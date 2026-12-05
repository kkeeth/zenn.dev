---
title: "ステップ9: 光と色 ─ 海を完成させる"
free: true
---

前の章で，波の形と法線（面の向き）が手に入りました．この章では，それを使って **光と色** をつけていきます．ここが一番「絵が化ける」瞬間です✨

![3D の海の完成形](/images/books/p5js-glsl-ocean/10_ocean3d.png)

海の色は，ざっくり次の要素の組み合わせでできています．

1. **反射**：水面に映り込んだ空の色
2. **水の色**：水の中から出てくる，青緑の色
3. **フレネル効果**：見る角度によって，1 と 2 の割合が変わる
4. **ハイライト**：太陽がギラッと映る光
5. **泡**：波頭の白
6. **霧**：遠くが空に溶ける

1つずつ足していきましょう．水面の色の計算は長くなるので，`shadeOcean` という関数にまとめます．まず，前の章の完成コードの `oceanNormal` の後ろに，次の関数を新しく追加します．中身はひとまず前の章と同じ「法線を色として表示」です．

```glsl
vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
  vec3 col = n * 0.5 + 0.5;   // 法線を色として表示
  return col;
}
```

`main()` からはこの関数を呼ぶように変えます．

```diff glsl
     vec3 n = oceanNormal(p.xz, max(0.02, t * 0.004));
-    col = n * 0.5 + 0.5;   // 法線を色として表示
+    col = shadeOcean(p, n, rd);
     float fog = 1.0 - exp(-t * 0.008);
```

* `p`：レイが海面に当たった場所
* `n`：その場所の法線
* `rd`：視線の向き

以降は，この `shadeOcean` の中身を書き換えていきます．

# 9.1 太陽を置く

前の章で，空の関数に太陽を入れておきました．

```glsl
#define SUN_DIR normalize(vec3(0.0, 0.18, 1.0))

vec3 skyColor(vec3 rd) {
  float y = max(rd.y, 0.0);
  vec3 col = mix(vec3(0.80, 0.86, 0.92), vec3(0.18, 0.40, 0.75), pow(y, 0.6));
  float sun = max(dot(rd, SUN_DIR), 0.0);
  col += vec3(1.0, 0.85, 0.6) * pow(sun, 2000.0) * 3.0; // 太陽の本体
  col += vec3(1.0, 0.7, 0.4) * pow(sun, 64.0) * 0.3;    // 太陽のまわりの光
  return col;
}
```

* `SUN_DIR`：太陽がある方向．「前（z）に 1，上に 0.18」なので，**正面の少し上** に太陽があります
* `#define` は「`SUN_DIR` と書いたところを，後ろの式に置き換えて」という命令です

ここでも **内積 `dot`** が登場します．`dot(rd, SUN_DIR)` は「視線と太陽の方向がどれくらい同じ向きか」．まっすぐ太陽を見ていれば 1 です．

これを `pow` で大きく累乗すると，**1 にすごく近いところ以外はほぼ 0** になります．

* `pow(sun, 2000.0)`：ほんの一点だけ光る → 太陽の本体
* `pow(sun, 64.0)`：もう少し広く光る → まわりのにじみ

ステップ3で「`pow` でカーブの形を調整する」とやったのが，ここで効いてきます．

# 9.2 光の当たり具合（拡散光）

一番シンプルな光の計算は，**面が太陽のほうを向いているほど明るい** というものです．

法線の色の代わりに，この明るさで海の色を塗ってみます．

```diff glsl
 vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
-  vec3 col = n * 0.5 + 0.5;   // 法線を色として表示
+  float diff = max(dot(n, SUN_DIR), 0.0);
+  vec3 col = vec3(0.0, 0.3, 0.4) * diff;
   return col;
 }
```

法線 `n` と太陽の方向の内積なので，

* 面が太陽に正対している → 1 → 明るい
* 面が太陽と直角 → 0 → 暗い
* 太陽と反対を向いている → マイナス → `max` で 0 にする

試してみると，波の立体感は出ますが，なんだか **粘土でできた海** のようになります．水は粘土と違って，**光を反射したり透かしたり** するからです．

# 9.3 空の映り込み（反射）

水面は鏡のように空を映します．鏡に映るものを計算するには，**視線が水面で跳ね返った方向** を求めて，その方向の空の色を取ってきます．

拡散光の代わりに，跳ね返った方向の空の色をそのまま使ってみます．

```diff glsl
 vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
-  float diff = max(dot(n, SUN_DIR), 0.0);
-  vec3 col = vec3(0.0, 0.3, 0.4) * diff;
+  vec3 refl = skyColor(reflect(rd, n));
+  vec3 col = refl;
   return col;
 }
```

`reflect(rd, n)` は，「`rd` の向きで飛んできた視線が，法線 `n` の面で跳ね返ったときの向き」を計算してくれる GLSL の組み込み関数です．ビリヤードの球が壁で跳ね返るのと同じです．

これだけで，**水面に空と太陽が映った** 銀色っぽい海になります．でも，これだと今度は「水銀の海」です😅

# 9.4 フレネル効果

プールの水面を思い出してください．

* **真上から** 見下ろすと，水の中（底）が透けて見える
* **遠くを** 斜めに見ると，水面に空や景色が映って，中は見えない

このように「見る角度によって，反射する量が変わる」現象を **フレネル効果** と呼びます．水だけでなく，ガラスや床など，身の回りのほとんどのものに起きています．

```glsl
float fresnel = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
```

これは **シュリック近似** と呼ばれる，フレネル効果の有名な近似式です．

* `dot(n, -rd)`：法線と「目の方向」の内積．真上から見ると 1，真横から見ると 0
* `1.0 - ...`：反転．真上から見ると 0，真横から見ると 1
* `pow(..., 5.0)`：真横に近いところだけ急に大きくなるカーブ
* `0.02 + 0.98 * ...`：真上から見ても 2% は反射する（水の性質）

つまり **斜めから見るほど 1（反射が強い）** に近づく値です．これを使って，水の色と反射を混ぜます．

```glsl
col = mix(water, refl, fresnel);
```

水の色 `water` は次の 9.5 で作るので，コードへの追加は 9.5 でまとめて行います．

# 9.5 水の色

フレネルの「反射しない分」は，水の中から出てくる色です．深い海は濃い紺色，光が透ける波の上のほうは明るい青緑に見えます．

9.4 のフレネルと合わせて，`shadeOcean` を次のように変えます．

```diff glsl
 vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
+  float fresnel = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
   vec3 refl = skyColor(reflect(rd, n));
-  vec3 col = refl;
+
+  vec3 deep = vec3(0.01, 0.06, 0.12);
+  vec3 shallow = vec3(0.05, 0.30, 0.32);
+  float hNorm = clamp(p.y / MAX_H, 0.0, 1.0);
+  vec3 water = mix(deep, shallow, hNorm * hNorm);
+  water += shallow * 0.3 * max(dot(n, SUN_DIR), 0.0);
+
+  vec3 col = mix(water, refl, fresnel);
   return col;
 }
```

* `hNorm`：当たった場所の高さを 0〜1 にしたもの（谷が 0，山のてっぺんが 1）
* 波の **山のほうほど明るい青緑** にする．波の山は薄いので光が透けて見える，という現象をざっくり真似しています
* 最後の行で，9.2 の拡散光を少しだけ足して立体感を出す

:::message
本物の光の透け方（サブサーフェス・スキャッタリング）は複雑ですが，「それっぽく見えればいい」のがリアルタイムグラフィックスの良いところです．**物理的に正しいかより，それっぽく見えるか** を大事にしましょう．
:::

# 9.6 ハイライト（鏡面反射）

太陽の光が水面でギラッと光る，あのきらめきです．

`return` の前に追加します．

```diff glsl
   vec3 col = mix(water, refl, fresnel);
+
+  float spec = pow(max(dot(reflect(rd, n), SUN_DIR), 0.0), 300.0);
+  col += vec3(1.0, 0.9, 0.7) * spec * 3.0;
   return col;
 }
```

* `reflect(rd, n)`：跳ね返った視線の向き
* それが太陽の方向とどれだけ一致しているか（`dot`）
* `pow(..., 300.0)` で，ほぼぴったり一致したところだけ光らせる

9.1 の太陽と同じしくみです．跳ね返った視線の先にちょうど太陽があると，ギラッと光るわけです．光なので **足し算** です．

波がたくさんあると，それぞれの面が少しずつ違う方向を向いているので，太陽の下に **キラキラした光の道** ができます．ステップ6ではノイズで「それっぽく」描いたキラキラが，ここでは物理的なしくみで自然に生まれます．

# 9.7 泡

波の一番高いところに，うっすら白い泡を乗せます．

ハイライトの後ろに追加します．

```diff glsl
   col += vec3(1.0, 0.9, 0.7) * spec * 3.0;
+
+  float foam = smoothstep(0.55, 0.8, hNorm);
+  col = mix(col, vec3(0.9, 0.95, 1.0), foam * 0.5);
   return col;
 }
```

高さが 55% を超えたあたりから白くしていきます．`0.55` を小さくすると泡だらけの荒れた海に，大きくすると穏やかな海になります．

# 9.8 霧

最後に，ステップ7と同じく，遠くを空の色に溶かします．霧は前の章の完成コードの `main()` にすでに入っているので，コードの変更はありません．

```glsl
float fog = 1.0 - exp(-t * 0.008);
col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
```

ステップ7より霧を薄く（`0.02` → `0.008`）しています．地平線近くで海と空が自然につながるかどうかは，この数字で決まります．

# 9.9 完成コード

ここまでの変更をすべて反映した `frag` の中身です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

const int OCTAVES = 6;
const float MAX_H = 1.6;     // 波の最大の高さ（下の振幅の合計より少し大きく）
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

vec3 shadeOcean(vec3 p, vec3 n, vec3 rd) {
  float fresnel = 0.02 + 0.98 * pow(1.0 - max(dot(n, -rd), 0.0), 5.0);
  vec3 refl = skyColor(reflect(rd, n));

  vec3 deep = vec3(0.01, 0.06, 0.12);
  vec3 shallow = vec3(0.05, 0.30, 0.32);
  float hNorm = clamp(p.y / MAX_H, 0.0, 1.0);
  vec3 water = mix(deep, shallow, hNorm * hNorm);
  water += shallow * 0.3 * max(dot(n, SUN_DIR), 0.0);

  vec3 col = mix(water, refl, fresnel);

  float spec = pow(max(dot(reflect(rd, n), SUN_DIR), 0.0), 300.0);
  col += vec3(1.0, 0.9, 0.7) * spec * 3.0;

  float foam = smoothstep(0.55, 0.8, hNorm);
  col = mix(col, vec3(0.9, 0.95, 1.0), foam * 0.5);
  return col;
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
    col = shadeOcean(p, n, rd);
    float fog = 1.0 - exp(-t * 0.008);
    col = mix(col, skyColor(vec3(rd.x, 0.0, rd.z)), fog);
  }

  gl_FragColor = vec4(col, 1.0);
}
```

ついに完成です🎉🎉

前の章までの「法線の色」だった海が，空を映し，太陽にきらめく海になりました．

# やってみよう

* `SUN_DIR` の `0.18` を変えて，太陽の高さを変える（ハイライトの位置も変わるはず）
* `deep` と `shallow` の色を変えて，南国のエメラルドグリーンの海にしてみる
* フレネルの `0.02` を `0.5` にすると？（ずっと鏡のような海になります）
* 泡の `0.55` を `0.3` にして荒れた海にする

# まとめ

* `dot` + `pow` で，太陽・ハイライトのような「一点の光」が作れる
* `reflect` で跳ね返った視線を求めて，映り込みを作る
* フレネル効果：斜めから見るほど反射が強い → 水らしさの決め手
* 水の色は「深い色」と「浅い色」を高さで混ぜて，それっぽく
* 光は足し算，塗りは `mix`

次の章では，マウスで視点を動かせるようにしたり，夕焼けにしたりと，作品としての仕上げをしていきます．
