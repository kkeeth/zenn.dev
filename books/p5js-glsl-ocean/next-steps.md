---
title: "おわりに：この先へ"
---

ここまで読んでくださって，ありがとうございました！🌊

「数学が苦手」と思っていても，気づけば次のようなものを使いこなしていたはずです．

| 使ったもの | どこで使ったか |
| --- | --- |
| `sin` の足し算 | 2D の波，3D の波 |
| `mix` / `smoothstep` / `step` | 塗り分け，マスク，なめらかな境界 |
| `length`（距離） | 太陽の円，グラフの線 |
| `pow` / `exp` | 波頭をとがらせる，光のにじみ，霧 |
| ハッシュ・ノイズ・fBm | 雲，波の揺らぎ |
| ベクトル・`normalize` | レイの向き，法線 |
| 内積 `dot` | 斜めの波，光の当たり具合，太陽，ハイライト |
| 外積 `cross` | カメラの向き |
| `reflect` | 空の映り込み |
| 行列 `mat2` / `mat3` | 波の向きの回転，ノイズの筋を隠す |
| `exp(-距離 × 濃さ)`（ベール・ランベルトの法則） | 霧，雲の透け具合，雲の影 |
| ボリュームレイマーチング | 雲を体積として描く |
| 位相関数（ヘニエイ・グリーンスタイン） | 逆光で光る雲の縁 |
| SDF・`smin`・スフィアトレーシング | もくもくの雲の形，何もない空間を飛ばす |

これらは，「リアルタイムグラフィックスの数学」のような本で扱われているテーマと，かなりの部分が重なっています．**今のあなたなら，ああいう本を開いても「あ，これ海のときに使ったやつだ」と思えるところがたくさんあるはず** です．ぜひ挑戦してみてください．

# Shadertoy のコードを読むために

[Shadertoy](https://www.shadertoy.com/) は，世界中のシェーダー作品が集まるサイトです．すごい作品がたくさんあり，コードもすべて公開されています．

Shadertoy のコードは，この本のコードとほぼ同じ GLSL ですが，名前が少しだけ違います．

| Shadertoy | この本 |
| --- | --- |
| `iTime` | `uTime` |
| `iResolution` | `uResolution` |
| `iMouse` | （自分で uniform を作る） |
| `void mainImage(out vec4 fragColor, in vec2 fragCoord)` | `void main()` |
| `fragCoord` | `gl_FragCoord.xy` |
| `fragColor = ...` | `gl_FragColor = ...` |

つまり，Shadertoy のコードを p5.js で動かしたいときは，次のように「つなぎ」を書けば，ほとんどそのまま動きます（`iResolution` は Shadertoy では `vec3` ですが，`.xy` しか使っていないことがほとんどです）．これまでの海のコードとは別の，新しい `frag` のひな形です．

```glsl
precision highp float;

uniform vec2 uResolution;
uniform float uTime;

#define iTime uTime
#define iResolution vec3(uResolution, 1.0)

// ↓ ここに Shadertoy の mainImage を貼って，名前だけ renderImage に変える
void renderImage(out vec4 fragColor, in vec2 fragCoord) {
  vec2 uv = fragCoord / iResolution.xy;
  fragColor = vec4(uv, 0.5 + 0.5 * sin(iTime), 1.0);
}

void main() {
  renderImage(gl_FragColor, gl_FragCoord.xy);
}
```

:::message alert
**関数名 `mainImage` は，必ず別の名前（ここでは `renderImage`）に変えてください．** p5.js（1.11 系）は内部でシェーダーのコードを `void main` という文字で区切って処理しているため，`void mainImage` がそのまま残っていると「`main()` がない」というエラーになってしまいます．同じ理由で，コメントの中にも `void main` と書かないようにしましょう．
:::

:::message alert
Shadertoy の多くの作品は，ライセンス（何も書いていなければ CC BY-NC-SA 3.0）が設定されています．勉強のために動かすのは自由ですが，**自分の作品として公開するときは，ライセンスと作者のクレジットを必ず確認** しましょう．
:::

また，Shadertoy の作品の多くは WebGL2（GLSL ES 3.0）で書かれていて，`texture` や `round` など，この本の書き方（WebGL1）では使えない関数が出てくることがあります．エラーが出たら，その関数を調べてみてください．

# 次に学ぶとおもしろいこと

## SDF とスフィアトレーシング

第3部の雲では，楕円体の **SDF（符号付き距離関数）** を `smin` でくっつけて雲の形を作り，「表面までの距離だけ一気に進む」スフィアトレーシングで何もない空間を飛ばしました．SDF は，球・箱・円柱などの形の距離関数を組み合わせることで，岩・船・灯台など，どんな形でもレイマーチングで描ける強力な考え方です．海に岩や灯台を浮かべたくなったら，次はこれです．

## もっとリアルな雲

* **3D テクスチャのノイズ**：ゲームの雲では，ノイズを毎回計算する代わりに，あらかじめ 3D の画像（テクスチャ）に焼いておいて読み込むことで，ぐっと軽くしています（WebGL2 が必要です）
* **時間方向の再利用**：前のフレームの結果を少しずつ混ぜて，1フレームあたりの計算を減らす方法です．「temporal reprojection」で検索すると解説が見つかります
* 「Horizon Zero Dawn」の雲の発表資料（「The Real-time Volumetric Cloudscapes of Horizon Zero Dawn」）は，ゲームの雲の描き方の定番資料です（英語）．この本で出てきたパウダー効果も紹介されています

## もっとリアルな波

* **ゲルストナー波**：波の山がとがるだけでなく，水が円を描くように動く，より本物っぽい波の式
* **FFT による海洋シミュレーション**：映画やゲームの海で使われる本格的な手法．「Tessendorf」で検索すると論文や解説が見つかります

## 参考になるサイト

* [The Book of Shaders](https://thebookofshaders.com/?lan=jp)：シェーダー入門の定番．日本語訳あり．この本のステップ2〜5あたりの内容を，さらに深く学べます
* [Inigo Quilez のサイト](https://iquilezles.org/articles/)：Shadertoy の作者による解説記事．ノイズ・SDF・レイマーチングなどの「本家」です（英語）
* [p5.js のシェーダーのチュートリアル](https://p5js.org/tutorials/intro-to-shaders/)：p5.js 公式のシェーダー入門

# さいごに

シェーダーは，**「数字を変えたら，すぐに絵が変わる」** のが最大の魅力です．数学がわからなくても，数字をいじって，壊して，戻して…を繰り返しているうちに，だんだん「この数字を大きくするとこうなるはず」という感覚が身についてきます．

この本の海や雲海も，ぜひ好き勝手に改造してみてください．色を変える，波を荒くする，月夜にする，霧の海にする，雲の上に浮かぶ島を作る…．あなただけの海ができたら，`#p5js` `#GLSL` をつけて SNS に投稿してもらえると嬉しいです！

それでは，良いシェーダーライフを🌊
