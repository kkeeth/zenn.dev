---
title: "ステップ1: p5.js でシェーダーを動かす"
free: true
---

まずは「シェーダーって何？」というところから，実際に画面に色を出すところまでやってみます💁

# 1.1 シェーダーとは

p5.js で普段書いているコードは，こんな感じですよね．

```js
function draw() {
  background(220);
  circle(200, 200, 100);
}
```

これは「円を描いて」と **形** を命令するスタイルです．

一方，シェーダー（正確には **フラグメントシェーダー**）は，まったく違う考え方をします．

> 画面の **1ピクセルごとに**，「このピクセルは何色？」を答える関数を書く

たとえば 800×600 の画面なら，48万個のピクセルそれぞれについて，同じ関数が呼ばれます．しかも GPU（グラフィックボード）がそれを **同時に** 計算してくれるので，ものすごく速いんです．だから毎フレーム全ピクセルを計算し直しても，ヌルヌル動きます．

この「1ピクセルの色を決める関数」を書くための言語が **GLSL** です．C 言語に似た文法で，JavaScript とは少し違うので，この章で基本を押さえましょう．

# 1.2 準備：p5.js Web Editor

環境構築は不要です．ブラウザで [p5.js Web Editor](https://editor.p5js.org/) を開いてください．

:::message
この本のコードは p5.js 1.11 系で動作確認しています．エディタ右上の設定（歯車）から p5.js のバージョンを選べるので，うまく動かないときは 1.11 系を選んでみてください．
:::

# 1.3 最初のシェーダー

`sketch.js` の中身を，まるごと次のコードに置き換えて，実行（▶）してみてください．

```js
// 頂点シェーダー：今回は「画面全体に四角形を置く」だけの係．おまじないと思って OK
const vert = `
attribute vec3 aPosition;
uniform mat4 uProjectionMatrix;
uniform mat4 uModelViewMatrix;

void main() {
  gl_Position = uProjectionMatrix * uModelViewMatrix * vec4(aPosition, 1.0);
}
`;

// フラグメントシェーダー：ここが本番！1ピクセルごとの色を決める
const frag = `
precision highp float;

void main() {
  gl_FragColor = vec4(0.0, 0.4, 0.8, 1.0);
}
`;

let myShader;

function setup() {
  createCanvas(windowWidth, windowHeight, WEBGL);
  pixelDensity(1);
  noStroke();
  myShader = createShader(vert, frag);
}

function draw() {
  shader(myShader);
  myShader.setUniform('uResolution', [width, height]);
  myShader.setUniform('uTime', millis() / 1000);
  plane(width, height);
}

function windowResized() {
  resizeCanvas(windowWidth, windowHeight);
}
```

画面全体が青くなれば成功です🎉

## 何をしているの？

JavaScript 側でやっていることは，たった 4 つです．

1. `createCanvas(..., WEBGL)`：シェーダーを使うために **WEBGL モード** でキャンバスを作る
2. `createShader(vert, frag)`：2つのシェーダー（文字列）からシェーダーを作る
3. `shader(myShader)`：「これから描くものにはこのシェーダーを使って」と指示
4. `plane(width, height)`：画面いっぱいの四角形を描く → その四角形の全ピクセルでフラグメントシェーダーが実行される

`pixelDensity(1)` は，Retina ディスプレイなどでピクセル数が 2 倍・3 倍になるのを防ぐためのものです．シェーダーは全ピクセル計算するので，ピクセル数が少ないほうが軽くなります．

**頂点シェーダー（`vert`）はこの本では一度も変更しません．** 以降の章では `frag` の中身だけを書き換えていきます．

この本ではしばらく，シェーダーを `sketch.js` の中に文字列として書いていきます．実際の作品づくりではシェーダーを別ファイルに分けることが多いので，最後のステップ10で，ファイルに分けて読み込む形に整理します．

:::details 頂点シェーダーって何をしているの？（気になる人向け）

シェーダーには，実は2種類あります．

| 種類 | 呼ばれる単位 | 役割 |
| --- | --- | --- |
| 頂点シェーダー | **頂点（角）** ごと | 図形の角を，画面のどこに置くかを決める |
| フラグメントシェーダー | **ピクセル** ごと | 図形の内側の各ピクセルを，何色にするかを決める |

GPU は図形を描くとき，次の順番で処理します．

1. 頂点シェーダーで，図形の **角の位置** を決める
2. 角と角で囲まれた内側にある **ピクセルを洗い出す**
3. 洗い出したピクセルごとに，フラグメントシェーダーで **色を決める**

`plane(width, height)` で描く四角形には，角が4つしかありません．なので，頂点シェーダーが呼ばれるのはたった4回です．一方フラグメントシェーダーは，四角形の内側の全ピクセル（数十万回）で呼ばれます．

では，この本の頂点シェーダーを1行ずつ見てみましょう．

```glsl
attribute vec3 aPosition;
uniform mat4 uProjectionMatrix;
uniform mat4 uModelViewMatrix;

void main() {
  gl_Position = uProjectionMatrix * uModelViewMatrix * vec4(aPosition, 1.0);
}
```

* `attribute vec3 aPosition;`：p5.js から渡される **角の座標**．`attribute` は「頂点ごとに違う値」という意味です（これに対して，次の2行の `uniform` は「全部で共通の値」という意味です．`uniform` はこの後の 1.5 で詳しく説明します）
* `uniform mat4 uModelViewMatrix;`：`translate()` や `rotate()`，カメラの位置などをまとめた **変換の情報**．p5.js が自動で渡してくれます
* `uniform mat4 uProjectionMatrix;`：3D の座標を，遠近感をつけて **画面に映す** ための情報．これも p5.js が自動で渡してくれます
* `gl_Position = ...`：角の座標に2つの変換を掛けて，**画面上のどこに置くか** を決めています．`gl_Position` は GLSL の組み込み変数（宣言しなくても使える変数）で，フラグメントシェーダーの `gl_FragColor` に当たる「答えを書き込む場所」です

`aPosition`・`uModelViewMatrix`・`uProjectionMatrix` という名前は p5.js が決めているので，この名前で書けば中身は p5.js が勝手に入れてくれます．

つまりこの頂点シェーダーは，**「p5.js で普通に `plane()` を描いたときと同じ位置に，四角形の角を置く」** ことしかしていません．その結果，四角形がちょうど画面全体を覆い，画面の全ピクセルでフラグメントシェーダーが動きます．

この本で作る絵は，すべて「ピクセルごとに色を計算する」方法で描くので，頂点シェーダーはこの「画面を覆う四角形を置く係」のままで十分なのです．頂点シェーダーを書き換えると，3D モデルの形をぐにゃっと変形させたり，旗をはためかせたりといった表現ができます．興味が出てきたら挑戦してみてください．

:::

## フラグメントシェーダーを読む

```glsl
precision highp float;

void main() {
  gl_FragColor = vec4(0.0, 0.4, 0.8, 1.0);
}
```

* `precision highp float;`：小数の計算精度を「高」にする宣言．毎回1行目に書くおまじないです
* `void main()`：ピクセルごとに呼ばれる関数
* `gl_FragColor`：**このピクセルの色**．ここに代入した色が画面に出ます．`gl_` で始まる名前は GLSL があらかじめ用意している **組み込み変数** で，宣言しなくても使えます
* `vec4(R, G, B, A)`：4つの数をまとめた型．色は **0.0〜1.0** で表します（p5.js の 0〜255 ではないので注意！）

`vec4(0.0, 0.4, 0.8, 1.0)` は「赤 0%，緑 40%，青 80%，不透明度 100%」なので，青っぽい色になるわけです．数字を変えて色が変わることを確かめてみてください．

# 1.4 GLSL のルール（ハマりポイント）

GLSL は JavaScript より厳しい言語です．最初に必ずハマるポイントをまとめておきます．

## 小数には必ず `.0` をつける

```glsl
float a = 1;    // ❌ エラー！（1 は整数）
float a = 1.0;  // ✅
```

GLSL では `1` は整数（`int`），`1.0` は小数（`float`）で，**勝手に変換してくれません**．エラーの 9 割はこれです．

## 型を書く

```glsl
float x = 0.5;                  // 小数1つ
vec2 p = vec2(0.5, 0.3);        // 小数2つ（座標など）
vec3 col = vec3(1.0, 0.0, 0.0); // 小数3つ（色や3D座標）
vec4 c = vec4(col, 1.0);        // vec3 + 1つ → vec4 も作れる
```

## ベクトルの中身へのアクセス

```glsl
vec3 col = vec3(0.1, 0.2, 0.3);
col.r;    // 0.1（col.x と同じ）
col.xy;   // vec2(0.1, 0.2)
col * 2.0 // vec3(0.2, 0.4, 0.6) ← まとめて計算できる！
```

`.x .y .z` と `.r .g .b` はどちらも同じ意味です．座標っぽいときは `xyz`，色っぽいときは `rgb` と使い分けると読みやすくなります．

## エラーの見方

シェーダーにエラーがあると，画面は真っ白（または何も出ない）になり，**コンソールにエラーメッセージ** が出ます．

```
ERROR: 0:5: '=' : cannot convert from 'const int' to 'highp float'
```

`0:5` は「5行目」という意味です（`frag` 文字列の中での行番号です）．

# 1.5 時間で色を変えてみる

最後に，ちょっとだけ動かしてみましょう．

1.3 のコードの `draw()` をよく見ると，JavaScript 側ですでに

```js
myShader.setUniform('uTime', millis() / 1000);
```

として，**経過時間（秒）** をシェーダーに渡しています．このように JavaScript からシェーダーに渡す値を **uniform（ユニフォーム）** と呼びます．「全ピクセルで共通（uniform）の値」という意味です．

 フラグメントシェーダーのコードを以下のように変更してください．
 
```diff js
 const frag = `
 precision highp float;
 
+uniform float uTime;
+
 void main() {
-  gl_FragColor = vec4(0.0, 0.4, 0.8, 1.0);
+  float b = 0.5 + 0.5 * sin(uTime);
+  gl_FragColor = vec4(0.0, 0.3, b, 1.0);
 }
 `;
```

:::message
以降の章でも，コードは基本的に **`frag` の中身（バッククォートの間）だけ** を載せます．JavaScript 側は 1.3 のコードをそのまま使い回してください（JavaScript 側を変えるときは，その章ではっきり書きます）．
:::

画面の青さが，ゆっくり明るくなったり暗くなったりすれば成功です．

* `uniform float uTime;`：「JavaScript から `uTime` という名前の小数を受け取るよ」という宣言．`float` が型，`uTime` が変数名で，先頭の `uniform` は「この変数は JavaScript から値を受け取る」ことを表す目印（修飾子）です．名前の先頭の `u` は uniform であることが分かるようにつける慣習です
* `sin(uTime)`：-1〜1 を行ったり来たりする値
* `0.5 + 0.5 * sin(uTime)`：それを 0〜1 に変換したもの

`sin` についてはステップ3でじっくり扱います．今は「行ったり来たりする値が作れる」とだけ覚えておけば十分です．

:::message
JavaScript 側では `setUniform('uResolution', [width, height])` で画面の幅と高さも渡していますが，今回のシェーダーでは使っていません．使わない uniform は無視されるだけなので問題ありません．次の章から使います．
:::

# まとめ

* フラグメントシェーダーは「1ピクセルの色を決める関数」
* p5.js では `WEBGL` モード + `createShader` + `shader` + `plane` で動かす
* 色は 0.0〜1.0，小数には `.0` をつける
* JavaScript からの値は `uniform` で受け取る

次の章では，「ピクセルの位置」を使って，場所によって違う色を出してみます．
