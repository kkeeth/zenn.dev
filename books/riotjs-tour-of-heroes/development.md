---
title: '発展コンテンツ'
---

それぞれのコンテンツは別で単発の記事を書いており，そちらをご参照いただければと思います！

## ① 各コンポーネントのユニットテスト

今まで空のテストファイルを作成してきましたが，ここでテストを書いていきましょう 💁

https://zenn.dev/kkeeth/articles/riotjs-unittest-with-vitest

:::message
本書で利用している「SPA (Vite) Project Template」には，テスティングフレームワークの [Vitest](https://vitest.dev/) と `vitest.config.js` がはじめから含まれています．そのため，上記の記事の「Goodbye `Mocha`」「`Vitest` の導入」の手順は不要で，テストを書くところから進めていただければ OK です．
:::

## ② webpack から Vite への移行

本書は現在 [Vite](https://ja.vite.dev/) を用いた開発環境で進めていますが，以前の版ではバンドラに `webpack` を用いていました．既存の webpack の環境を Vite に移行したい方は，以下の記事をご参照ください 💁

https://zenn.dev/kkeeth/articles/riotjs-with-vite
