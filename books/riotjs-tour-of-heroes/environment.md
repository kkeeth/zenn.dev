---
title: 'Chapter1 新規プロジェクトの作成'
---

[Riot.js](https://riot.js.org/)（以下，riot）は非常にシンプルかつ軽量で入門の敷居も低く，とても書きやすいコンポーネント指向の UI ライブラリです．

本シリーズは，基本的に [Angular 公式のチュートリアル「Tour of Heroes」](https://v17.angular.io/tutorial/tour-of-heroes) を riot でなぞっていく本になります．少々長いため，ここから何回かに分けてシリーズものとして書いていこうと思っていますので，riot 入門者のチュートリアルとして気長に見ていただければ幸いです 🙇

それではやっていきましょう！

:::message
2026 年 12 月時点で，本書は以下のバージョンで動作確認をしています．

- Node.js: v22.12 以上
- riot: v10.1
- @riotjs/route: v10.0
- Vite: v8.3

なお「Tour of Heroes」は Angular の現行ドキュメント（angular.dev / angular.jp）からは削除されており，現在は [v17 のアーカイブサイト](https://v17.angular.io/tutorial/tour-of-heroes)（英語）で参照できます．
:::

# プロジェクトの雛形を作成

まずは本プロジェクトのディレクトリを作成して移動し，riot 公式のボイラープレートを用いて雛形を作成します．今回はバンドラに [Vite](https://ja.vite.dev/) を使う「SPA (Vite) Project Template」を選びます．では，以下のコマンドをターミナルから実行してください．

以下，適宜ご自身のものに置き換えてください，特に指定がなければ `Enter` を押下してください．

```bash
# ディレクトリ作成および移動
mkdir riot-tour-of-heroes && cd riot-tour-of-heroes

# riot プロジェクトの作成
npm init riot

# いつもの npm init の手順ですので，お好きに設定してください
package name: (riot-tour-of-heroes)
version: (1.0.0)
description:
entry point: (index.js)
test command:
git repository: (ssh://git@github.com/kkeeth/riot-tour-of-heroes.git)
keywords: riot, riotjs, tour-of-heroes
author: kkeeth
license: (ISC) MIT
About to write to /Users/k-kuwahara/src/github.com/kkeeth/riot-tour-of-heroes/package.json:

...(省略)

Is this OK? (yes) y

# ここからが riot プロジェクトの設定
# 前述通り，今回は SPA (Vite) 版を選択
? Please select a template …
❯ SPA (Vite) Project Template
  Rollup Project Template
  Simple Component
  Webpack Project Template
  Parcel Project Template
  SPA (Webpack) Project Template
  Custom Template (You will need to provide a template path to your template zip file)

✔ Please select a template · vite-spa
✔ Downloading the template files
✔ Unzipping the file downloaded
✔ Deleting the zip file
✔ Copying the template files into your project
✔ Deleting the temporary folder
✔ Template successfully created!
```

以上でプロジェクトの作成は完了です！

なお，手前味噌ですが [create-riot についての記事](https://qiita.com/clown0082/items/9c908309c2031f398baf)も Qiita に書いておりますので，ご参考ください．

:::message
↑ の記事でも書いておりますが，`create-riot`（執筆時点の最新は v10.1）を用いたボイラープレートでは，`package.json` が圧縮（minify）されてしまいますので，`Prettier` や[外部サービス](https://one-ap-engineer.com/tools/json-formatter/) など何かしらのフォーマッターで整形することをお勧めします．
:::

作成されたプロジェクトの主なファイル構成は以下の通りです．

```
riot-tour-of-heroes
├── index.html                       # エントリーポイントの HTML
├── package.json
├── vite.config.js                   # Vite の設定ファイル
├── vitest.config.js                 # テスト（Vitest）の設定ファイル
└── src
    ├── index.js                     # エントリーポイントの JavaScript
    ├── app.riot                     # ルートコンポーネント
    ├── pages.js                     # ルーティングの定義
    ├── pages/                       # 各ページのコンポーネント
    ├── components/
    │   ├── global/                  # グローバルに登録するコンポーネント
    │   └── includes/                # 個別に読み込むコンポーネント
    └── register-global-components.js
```

Vite では `index.html` がプロジェクトのルートに置かれ，そこから `<script type="module" src="/src/index.js">` でアプリケーションの JavaScript を読み込む構成になっています．また `.riot` ファイルは，`vite.config.js` で設定されている [rollup-plugin-riot](https://github.com/riot/rollup-plugin-riot) によってコンパイルされます．

:::message
このテンプレートには，ルーティング（`@riotjs/route`）を使ったページの切り替えがはじめから組み込まれています．本書では一度シンプルな構成に戻してから，Chapter6 で改めてルーティングを実装していきます．
:::

以上で雛形の作成は完了です．

# アプリケーションを起動

プロジェクトの新規作成が終わりましたので，アプリケーションを起動してみたいと思いますが，その前に必要なモジュールをインストールする必要があります．以下のコマンドを実行してください．

```bash
npm install

# pnpm をご利用の方
pnpm install
```

※これ以降筆者は `npm` コマンドで統一しますので，`pnpm` 等，他のものをご利用の方は適宜読み替えてください．`lock` ファイルも同様です．

インストールが完了しましたら，いよいよ起動してみます．以下のコマンドを実行してください．

```bash
npm run start
```

以下のように表示されますので，ブラウザで [http://localhost:5173/](http://localhost:5173/) を開いてみてください．

```bash
  VITE v8.3.8  ready in 1127 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
```

以下のような画面が表示されれば OK です！

![アプリケーション起動](/images/books/riotjs_toh/01_start_app.png)

:::message
riot v10 では，親コンポーネントで子コンポーネントのタグに書いた属性（`class` など）が，子コンポーネントのルート要素に自動では描画されなくなる，という破壊的変更が入っています．本書の範囲ではこの変更の影響を受けませんが，v9 以前のコードを移行する際はご注意ください．詳しくは [v10.0.0 のリリースノート](https://github.com/riot/riot/releases/tag/v10.0.0) をご参照ください．
:::

# アプリケーションの変更

ここからは実際に開発に入る前の諸々の調整をしていきたいと思います．

## タイトルの変更

まずはタイトルを変更します．`index.html` を開き以下のように変更してください．

```diff
-    <title>Riot.js Vite App</title>
+    <title>Tour of Heroes</title>
   </head>
```

更新後，ブラウザのタブのタイトルが変わっていれば OK です 👌

## スタイリングの初期化（+ CSS リセット）

次にデフォルトで指定されているスタイリングを初期化します．まずは `index.html` で読み込んでいるフォントと２つのスタイルシートを削除します．

```diff
     <meta name="viewport" content="width=device-width, initial-scale=1.0" />
-    <link
-      rel="stylesheet"
-      href="https://fonts.googleapis.com/css?family=Roboto:300,300italic,700,700italic"
-    />
-    <link
-      rel="stylesheet"
-      href="https://cdnjs.cloudflare.com/ajax/libs/normalize/8.0.1/normalize.css"
-    />
-    <link
-      rel="stylesheet"
-      href="https://cdnjs.cloudflare.com/ajax/libs/milligram/1.4.0/milligram.css"
-    />
     <title>Tour of Heroes</title>
```

また，一般的には何かしらの CSS リセットのライブラリをインストールしますが，今回はなるべく Angular 公式のチュートリアルに従うため，割愛します．

ここまでできますと，スタイリングがあたっていない画面が表示されると思います．

![CSS 初期化後](/images/books/riotjs_toh/01_reset_style.png)

以上でスタイリングの初期化は完了です．

:::details ress を用いた CSS リセット

もし riot で CSS リセットライブラリを使う場合の方法を以下に記載しておきます．今回は [ress](https://github.com/filipelinhares/ress) を利用します．

```bash
npm install -D ress
```

先程インストールした `ress` をアプリケーション内で読み込んで行きます．`src/index.js` に以下を追記してください．

```diff
+ import "ress";
  import "@riotjs/hot-reload";
  import { component } from "riot";
  import App from "./app.riot";
```

この辺は他の js ライブラリ・フレームワークと同じですね．
:::

## アプリケーションのベーススタイルを追加

では次にアプリケーション全体のベーススタイリングを設定してきます．`src` ディレクトリ直下に `style.css` というファイルを作成し，以下を記述してください．

```css:src/style.css
* {
  font-family: Arial, Helvetica, sans-serif;
}
h1 {
  color: #264D73;
  font-size: 2.5rem;
}
h2, h3 {
  color: #444;
  font-weight: lighter;
}
h3 {
  font-size: 1.3rem;
}
body {
  padding: .5rem;
  max-width: 1000px;
  margin: auto;
}
@media (min-width: 600px) {
  body {
    padding: 2rem;
  }
}
body, input[text] {
  color: #333;
  font-family: Cambria, Georgia, serif;
}
a {
  cursor: pointer;
}
button {
  background-color: #eee;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  color: black;
  font-size: 1.2rem;
  padding: 1rem;
  margin-right: 1rem;
  margin-bottom: 1rem;
  margin-top: 1rem;
}
button:hover {
  background-color: black;
  color: white;
}
button:disabled {
  background-color: #eee;
  color: #aaa;
  cursor: auto;
}
hr {
  margin-top: 3rem;
}
```

作成できましたら，`src/index.js` で読み込みます．

```diff
+ import "./style.css";
  import "@riotjs/hot-reload";
  import { component } from "riot";
  import App from "./app.riot";
```

ここまで書けましたら，以下の画像のようにスタイリングが変更されていると思います．

![ベーススタイル設定後](/images/books/riotjs_toh/01_completed.png)

# パスのエイリアスを設定

ファイルの `import` を相対パスで記述することも可能ですが，ドキュメントルートや今回のように `src` フォルダをベースとしてパスを指定したい，というオーダーもあると思います．

その場合，Vite の `resolve.alias` という設定で実現できます．riot のボイラープレートは `"type": "module"`（ES Modules）のため CommonJS の `__dirname` は使えませんが，Node.js v20.11 以降であれば代わりに `import.meta.dirname` が使えます．`vite.config.js` を以下のように変更してください．

```diff
  import { defineConfig } from "vite";
  import riot from "rollup-plugin-riot";
+ import path from "node:path";

  // https://vite.dev/config/
  export default defineConfig({
    plugins: [
      riot({
        hot: true,
      }),
    ],
+   resolve: {
+     alias: {
+       "@": path.resolve(import.meta.dirname, "src"),
+       "@components": path.resolve(import.meta.dirname, "src/components"),
+       "@services": path.resolve(import.meta.dirname, "src/services"),
+     },
+   },
  });
```

これにより，今後は

```js
import Hoge from '@components/hoge/hoge.riot';
```

のように書くことができますし，この書籍でも利用しますので，是非設定してください．ついでに `src/index.js` の中も変更してしまいましょう！

```diff
- import "./style.css";
+ import "@/style.css";
  import "@riotjs/hot-reload";
  import { component } from "riot";
- import App from "./app.riot";
- import registerGlobalComponents from "./register-global-components.js";
+ import App from "@/app.riot";
+ import registerGlobalComponents from "@/register-global-components.js";
```

:::message
`vite.config.js` を変更すると，Vite が自動で開発サーバーを再起動してくれます．もし画面が正しく更新されない場合は，`npm run start` を一度止めて再起動してください．
:::

以上で Chapter1「新規プロジェクトの作成」は完了です！何かわからないことがあれば，遠慮なくコメントしてください！
