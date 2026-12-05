---
title: "ステップ12: 雲を体積として描く ─ ボリュームレイマーチング"
---

前の章では，雲の層全体を同じ濃さの霧にしました．この章では，**場所によって濃さが違う** 本物の雲にしていきます．

![体積として描いた雲](/images/books/p5js-glsl-ocean/13_cloud_volume.jpg)

まだ光の当たり方は「仮」なので，のっぺりした白いかたまりですが，雲の切れ間から海がのぞき，雲が「透けたり透けなかったり」するようになります．

# 12.1 濃さがバラバラだと，式一発では解けない

前の章の霧は，どこでも濃さが同じだったので，

```glsl
float T = exp(-len * 0.04);
```

と，通り抜ける長さ `len` だけで透け具合が計算できました．

でも本物の雲は，濃いところ・薄いところ・何もないところが入り混じっています．こうなると式一発では計算できません．そこで，

1. レイの上を **少しずつ進みながら**
2. その場所の **雲の濃さ** を調べて
3. 一歩ぶんの「透け具合」と「雲の色」を **積み重ねていく**

という方法をとります．第2部のステップ8でも「少しずつ進む」レイマーチングを使いましたが，あのときは「海面に当たったら止まる」ものでした．今回は **止まらずに通り抜けながら，色を集めていく** のが違いです．これを **ボリュームレイマーチング** と呼びます．

# 12.2 3D のノイズ

雲の濃さを作るには，ステップ5で作ったノイズを **3D に拡張** します．

```glsl
float hash13(vec3 p3) {
  p3 = fract(p3 * 0.1031);
  p3 += dot(p3, p3.zyx + 31.32);
  return fract((p3.x + p3.y) * p3.z);
}
```

`hash13` は「3D の座標を入れると，0〜1 のでたらめな数が1つ出てくる」関数です．ステップ5の `hash` は `sin` を使っていましたが，`sin` に大きな数を入れると GPU によって結果がずれることがあるので，ここでは `fract` と掛け算・足し算だけで作るハッシュを使います（中身の計算は理解しなくて大丈夫です．「でたらめな数を作る道具」として使ってください）．

```glsl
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

ステップ5の2Dノイズは，マス目の **4つの角** のでたらめな数を，なめらかに混ぜていました．3Dノイズは，サイコロのような立方体の **8つの角** の数を混ぜます．`mix` が x → y → z の順に3段になっているだけで，やっていることは同じです．

そして fBm（大きさの違うノイズを重ねる）も 3D にします．

```glsl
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
```

ステップ5の fBm と比べて，3つ工夫があります．

* **`oct` で重ねる枚数を変えられる**：遠くや，細かさがいらない場所では枚数を減らして軽くするためです．GLSL（WebGL1）では `for` の回数に変数を使えないので，「最大 5 回まわして，`oct` 回目で `break`」と書きます
* **`ROT` で回転させながら重ねる**：ノイズはマス目から作っているので，同じ向きのまま重ねるとマス目の筋が目立ちます．1枚ごとに3D の回転行列で向きを変えて，筋を隠します（ステップ8で波の向きを `mat2` で回したのと同じ考え方の 3D 版です）
* **`s / w` で割る**：重ねた重みの合計で割って，結果がいつも 0〜1 に収まるようにしています

# 12.3 雲の濃さを決める

3D ノイズを使って，「その場所の雲の濃さ」を返す関数を作ります．

```glsl
#define COVERAGE 0.42     // 雲の量（0〜1）

float density(vec3 p) {
  float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);   // 層の中での高さ 0〜1
  if (y01 < 0.0 || y01 > 1.0) return 0.0;
  float n = fbm3(p * 0.12 + vec3(0.0, 0.0, uTime * 0.02), 4);
  // 上ほど細く，下はすっぱり：高さで「雲になれる量」を変える
  float shape = smoothstep(0.0, 0.1, y01) * smoothstep(1.0, 0.3, y01);
  float d = n * shape - (1.0 - COVERAGE) * 0.6;
  return clamp(d * 4.0, 0.0, 1.0);
}
```

順番に見ていきましょう．

* `y01`：雲の層の中での高さを 0（底）〜1（てっぺん）にしたもの．層の外なら雲はないので 0 を返します
* `fbm3(p * 0.12 + ...)`：その場所のノイズの値．`0.12` を掛けて，ノイズを大きく引き伸ばしています（雲のかたまりの大きさになります）．`uTime * 0.02` で，雲の模様がゆっくり形を変えます
* `shape`：高さによる形．底の近く（`y01` が 0〜0.1）で急に濃くなり，上に行くほどだんだん薄くなります．これで「底は平ら，上はもこもこ細る」雲らしい形に近づきます
* `- (1.0 - COVERAGE) * 0.6`：ノイズの値から一定の数を引いて，**低いところを 0 以下にする**（＝雲のない場所を作る）．`COVERAGE` を大きくすると引く量が減り，雲が増えます
* `clamp(d * 4.0, 0.0, 1.0)`：4倍してコントラストを強め，0〜1 に収めます

ステップ6で，ノイズに `smoothstep` をかけて「雲のある・なし」を作ったのと同じ考え方です．それを 3D でやっているわけです．

# 12.4 透過率を積み重ねる

いよいよボリュームレイマーチングです．前の章の「一様な霧」の部分を，次のループに置き換えます．

```glsl
    vec3 bg = ocean(rd);
    vec3 acc = vec3(0.0);   // 雲から届いた光の合計
    float T = 1.0;          // 透けて見える割合（最初は 100%）

    if (tEnter < MAX_DIST) {
      float t = tEnter;
      for (int i = 0; i < 180; i++) {
        if (t > tExit || T < 0.015) break;
        vec3 p = ro + rd * t;
        float dt = 0.035 + t * 0.008;            // 遠くほど大またで進む
        float d = density(p);
        if (d > 0.002) {
          float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);
          vec3 S = mix(vec3(0.35, 0.40, 0.50), vec3(1.0), y01);   // 仮の色：上ほど明るい
          float Tr = exp(-d * EXTINCTION * dt);  // この一歩で透ける割合
          acc += T * S * (1.0 - Tr);
          T *= Tr;
        }
        t += dt;
      }
    } else {
      bg = HORIZON;
    }
    col = acc + T * bg;
```

ここがこの章の核心です．**薄いすりガラスを何枚も重ねる** ところを想像してください．

```
  目 ●──→ |▒| |▒| |▒| |▒| ──→ 海
          1枚目 2枚目 3枚目 …
```

レイが一歩進むたびに，その一歩ぶんの雲を「1枚のすりガラス」と考えます．

1. `Tr = exp(-d * EXTINCTION * dt)`：この1枚が **どれだけ透けるか**．前の章の `exp(-長さ × 濃さ)` と同じ式で，長さが一歩ぶんの `dt`，濃さが `d * EXTINCTION` になっただけです
2. `acc += T * S * (1.0 - Tr)`：この1枚が **光る量** を足す．透けなかった分 `(1.0 - Tr)` だけ雲の色 `S` が見えますが，それより手前のガラスに遮られて，目に届くのは `T` の割合だけです
3. `T *= Tr`：ここから先は，この1枚の分だけさらに見えにくくなる

最後に，雲を通り抜けて残った割合 `T` だけ，背景（海）が見えます．

```glsl
    col = acc + T * bg;
```

`T` は 1.0 から始まって，雲を通るたびにどんどん小さくなります．`T < 0.015`（もう 1.5% しか透けない）になったら，その先は何があってもほとんど見えないので，ループを抜けて計算を省きます．

:::message
`EXTINCTION` は「雲がどれだけ光をさえぎりやすいか」を表す数で，定数のところに `#define EXTINCTION 3.2` を追加しています．大きくすると雲がかたく，白く，透けにくくなります．
:::

# 12.5 遠くほど大またで進む

```glsl
        float dt = 0.035 + t * 0.008;            // 遠くほど大またで進む
```

一歩の長さ `dt` は，カメラからの距離 `t` に比例して大きくしています．遠くの雲は画面の上で小さく見えるので，細かく調べても違いがわからないからです．近くは細かく，遠くは大まかに調べることで，同じ 180 歩でずっと遠くまで届くようになります．

また，雲がない場所（`d` がほぼ 0）では，色を足す計算をまるごと飛ばしています．

# 12.6 完成コード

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

// ---- 雲の濃さ --------------------------------------------------
#define COVERAGE 0.42     // 雲の量（0〜1）

float density(vec3 p) {
  float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);   // 層の中での高さ 0〜1
  if (y01 < 0.0 || y01 > 1.0) return 0.0;
  float n = fbm3(p * 0.12 + vec3(0.0, 0.0, uTime * 0.02), 4);
  // 上ほど細く，下はすっぱり：高さで「雲になれる量」を変える
  float shape = smoothstep(0.0, 0.1, y01) * smoothstep(1.0, 0.3, y01);
  float d = n * shape - (1.0 - COVERAGE) * 0.6;
  return clamp(d * 4.0, 0.0, 1.0);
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
      float t = tEnter;
      for (int i = 0; i < 180; i++) {
        if (t > tExit || T < 0.015) break;
        vec3 p = ro + rd * t;
        float dt = 0.035 + t * 0.008;            // 遠くほど大またで進む
        float d = density(p);
        if (d > 0.002) {
          float y01 = (p.y - CLOUD_BOT) / (CLOUD_TOP - CLOUD_BOT);
          vec3 S = mix(vec3(0.35, 0.40, 0.50), vec3(1.0), y01);   // 仮の色：上ほど明るい
          float Tr = exp(-d * EXTINCTION * dt);  // この一歩で透ける割合
          acc += T * S * (1.0 - Tr);
          T *= Tr;
        }
        t += dt;
      }
    } else {
      bg = HORIZON;
    }
    col = acc + T * bg;
  }

  // 仕上げ：トーンマッピングとガンマ補正
  col = 1.0 - exp(-col * 1.2);
  col = pow(col, vec3(1.0 / 2.2));

  gl_FragColor = vec4(col, 1.0);
}
```

:::message alert
この章から，シェーダーがかなり重くなります．1ピクセルあたり最大 180 歩，1歩ごとに 3D ノイズを何枚も重ねているので，パソコンによってはカクカクするかもしれません．重すぎるときは `createCanvas(960, 540, WEBGL)` を `createCanvas(640, 360, WEBGL)` に小さくしてください．ステップ17で，もっと賢い軽量化をします．
:::

# やってみよう

* `COVERAGE` を `0.3` や `0.6` に変える（雲の量が変わるはず）
* `EXTINCTION` を `1.0` にすると？（ふわふわの薄い雲になります）
* `p * 0.12` の `0.12` を `0.3` にすると？（雲のかたまりが小さくなります）
* 仮の色 `S` を `vec3(1.0)` にすると，のっぺり真っ白になります．次の章でここを本物の光にします

# まとめ

* 濃さが場所によって違うときは，少しずつ進みながら透け具合を積み重ねる（ボリュームレイマーチング）
* 一歩ごとの透け具合は `exp(-濃さ × 一歩の長さ)`．すりガラスを1枚ずつ重ねるイメージ
* 雲から届く光は `T × 雲の色 × (1 - 透け具合)` を足していく
* `T` が十分小さくなったら打ち切る．遠くほど大またで進む

形はできてきましたが，雲の色は「上ほど明るい」という仮のものです．次の章では，太陽の光が雲の中でどう散らばるかを考えて，**本物の立体感** を出していきます．
