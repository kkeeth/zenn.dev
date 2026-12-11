---
title: 'Riot.js 向けのリアクティブなライブラリ riot-composables を作ったまとめ'
emoji: '⚙️'
type: 'tech' # tech: 技術記事 / idea: アイデア
topics: ['riotjs', 'riot', 'javascript', 'vue']
published: false
---

:::message
本記事は [Riot.js Advent Calendar 2026](https://qiita.com/advent-calendar/2026/riotjs) の第 11 日目の記事です！
:::

https://qiita.com/advent-calendar/2026/riotjs

こんにちは．[Keeth](https://x.com/kuwahara_jsri) こと桑原です．

[Riot.js（以下，riot）](https://riot.js.org/) は，非常にシンプルかつ軽量で入門の敷居も低く，とても書きやすいコンポーネント指向の UI ライブラリです．今年もアドベントカレンダーで，riot をいろんな視点から振り返っていきたいと思います！

今回は，そんな riot 向けに Vue 3 の Composables のようにロジックを切り出せるライブラリ riot-composables を作ったので，その話をします．実装の話ではなく，「なぜこの形にしたのか」という経緯の話です．実装の話は次回書きます 🙇‍♂️

https://github.com/kkeeth/riot-composables

:::message
本記事のコードは riot **v10.1.7**，riot-composables **v1.0.0** で動作確認しています．
:::

## TL;DR

- riot には，状態とライフサイクルをまとめて使い回す仕組みが（公式には）ない
- React Hooks をそのまま持ち込むのは riot の作りと噛み合わないので，Vue 3 の Composables に寄せた
- 関数名は馴染みのある `useXxx`，実行モデルは「`onBeforeMount` で 1 回だけ呼ぶ」にした
- リアクティブな値を `this.state` に入れると動かなくなるので注意

## 作ったもの

riot-composables は riot 用の Composables ライブラリです．npm にも v1.0.0 として公開しています．

- Vue 3 の Composition API に寄せた API（`useReactive`，`useEffect`，`useComputed`，`useWatch` など）
- Proxy で値の変更を拾うので，`this.update()` を自分で呼ばなくてよい
- 依存は riot だけ
- TypeScript 対応（型定義を同梱．`defineComponent` で囲むと，`this` に載せたフィールドまで型チェックされる）
- 自作の composable も普通の関数として書ける

使い方はこんな感じです．まずアプリの起動時にプラグインを入れます．

```js:main.js
import { component } from 'riot'
import { installComposables } from 'riot-composables'
import App from './app.riot'

installComposables()

component(App)(document.getElementById('root'))
```

コンポーネント側では，`onBeforeMount` の中で composable を呼びます．

```html:my-counter.riot
<my-counter>
  <p>Count: {reactiveState.count}</p>
  <button onclick={increment}>+</button>

  <script>
    import { useReactive, useEffect } from 'riot-composables'

    export default {
      onBeforeMount() {
        const reactiveState = useReactive(this, { count: 0 })

        useEffect(
          this,
          () => {
            console.log('Count:', reactiveState.count)
          },
          () => [reactiveState.count],
        )

        this.reactiveState = reactiveState
        this.increment = () => reactiveState.count++
      },
    }
  </script>
</my-counter>
```

ボタンを押すと `reactiveState.count` が増え，表示も `useEffect` のログもそれに追従します．`this.update()` はどこにも書いていません 💁

:::message alert
リアクティブな値を `this.state` に入れてはいけません．riot の `update()` は呼ばれるたびに `this.state` を `{ ...oldState, ...newState }` で新しいオブジェクトに作り直すため^[riot v10.1.7 の `src/core/manage-component-lifecycle.js` と `src/core/compute-component-state.js` を参照．]，1 回目の更新で Proxy が普通のオブジェクトに置き換わってしまいます．実際に試すと，1 回目のクリックで表示が `1` になったきり，その後は値が増えても画面が変わりませんでした．上の例の `reactiveState` のように，別の名前で載せてください．
:::

## riot について（知らない人向け）

riot は React や Vue と同じコンポーネントベースの UI ライブラリで，一番の特徴は軽さです．手元で配布ファイルを gzip して比べると，このくらい違います^[どれも配布ファイルを `gzip -9` しただけのざっくりした比較です．React は `react` と `react-dom`（client）を terser で minify してから測っています．]．

| ライブラリ | 対象 | min + gzip |
| :--- | :--- | ---: |
| riot 10.1.7 | `riot.min.js` | 約 6KB |
| Vue 3.5 | `vue.runtime.global.prod.js` | 約 43KB |
| React 19 | `react` + `react-dom`（client） | 約 78KB |

その代わり，機能は最小限です．カウンターを書くとこうなります．

```html:my-counter.riot
<my-counter>
  <p>Count: {state.count}</p>
  <button onclick={increment}>+</button>

  <script>
    export default {
      state: { count: 0 },
      increment() {
        this.state.count++
        this.update() // 手動で更新を呼ぶ
      },
    }
  </script>
</my-counter>
```

`state` を書き換えたあとに，`this.update()` を自分で呼ぶ必要があります．シンプルで分かりやすいのですが，コンポーネントが増えてくると困ることも出てきます．

## riot に「ない」もの

riot を使っていて「ないなぁ」と感じていたのがこのあたりです．

- React の Custom Hooks や Vue 3 の Composables のような，状態とライフサイクルをまとめて切り出す仕組み
- Mixin（v3 まではあったが，v4 で削除された）
- Next.js や Nuxt のようなフレームワーク

コンポーネントや state，`onMounted` などのライフサイクルはもちろんあります．

特に困っていたのが 1 つ目です．ただの関数に切り出すこと自体はできますが，「この state を持って，マウント時にこれをして，アンマウント時に後片付けする」という塊を使い回そうとすると，コンポーネントごとに `onMounted` や `onBeforeUnmount` へ同じことを書くことになります．

## Hooks を持ち込むのは筋が悪い

最初に思いついたのは [uhooks](https://github.com/WebReflection/uhooks) でした．フレームワーク非依存の hooks 実装なので riot にも入れられるのですが，初期化の仕組みの都合で使い勝手が良くなく，カスタムフックも作りにくいと感じていました．

そこで Claude に壁打ちしてもらったところ，「そもそも riot と Hooks は構造的に相性が悪い」と言われました．

- React Hooks は，レンダーのたびにコンポーネント関数が再実行される前提で作られている（だから「呼び出し順を変えるな」というルールがある）
- riot のコンポーネントはオブジェクトで，`onBeforeMount` などのライフサイクルは 1 回ずつしか呼ばれない

これは自分も薄々感じていたことでした．作りがそもそも React と違いますし，hooks を入れるくらいなら「じゃあ React で書くわ」となりがちです．React の真似をしても仕方がないので，riot の軽さとシンプルさを残したまま，ロジックを切り出せる形を探すことにしました．

## 3 つの案

壁打ちしながら，3 つの方向性を考えました．

### 案 1: Mixin を復活させる

v3 には Mixin がありました．

```html:my-form.tag
<!-- v3 の .tag ファイル -->
<my-form>
  <!-- ... -->
  <script>
    this.mixin(formMixin)
    this.mixin(validationMixin)
  </script>
</my-form>
```

v3 からの移行パスにはなりますが，Mixin は v4 で一度捨てられた仕組みです．Vue でも Mixin の欠点として「プロパティの出どころが分かりにくい」「名前が衝突しやすい」が挙げられていて^[[Vue.js 公式ドキュメントの Composables のページ](https://ja.vuejs.org/guide/reusability/composables.html#vs-mixins) に Mixin との比較があります．]，わざわざ復活させるほどではないかなと．

### 案 2: Hooks 風 API

React と同じ実行モデル（レンダーのたびに再実行し，呼び出し順で状態を見分ける）をそのまま持ち込む案です．uhooks を使うのに近い形になります．React ユーザーには馴染みやすい一方で，前述の通り riot の作りとは噛み合いません．

### 案 3: Composition API 風

Vue 3 の `setup()` のように，`onBeforeMount` で 1 回だけ composable を呼び，返り値をコンポーネントのインスタンスに載せる案です．

```js
import { useCounter } from './composables/use-counter.js' // 自作の composable

export default {
  onBeforeMount() {
    this.counter = useCounter(this, 0)
  },
}
```

1 回だけ呼ばれる riot のライフサイクルと，そのまま噛み合います．

## 結局どうしたか

案 2 と案 3 のいいとこ取りにしました．

- 名前は Hooks ではなく Composables
- 関数名は React でも Vue でもおなじみの `useXxx`
- 実行モデルは案 3（`onBeforeMount` で 1 回だけ呼ぶ）
- コンポーネントは `this` で明示的に渡す

冒頭の `my-counter.riot` が，この方針で書いた最終形です．

最後の「`this` を明示的に渡す」は，React のように「いま処理中のコンポーネント」を裏で覚えておく仕組みを作らずに済むようにするためです．引数が 1 つ増えて少し冗長になりますが，どのコンポーネントに何が登録されるのかはコードを見れば分かります．

## 名前を Composables にした理由

| 名前 | 意味 | 使っているところ |
| :--- | :--- | :--- |
| Hooks | 引っかける | React |
| Composables | 組み立てられる | Vue 3 |

riot-hooks という名前にすると「React の真似でしょ？」と思われそうですし，実際に中身も React Hooks とは別物です．Composables（Compose + able）なら「小さな部品を組み立てる」という意味がそのまま伝わりますし，Vue 3 という先行事例もあります．

## 先行事例を探した

作る前に，同じことをやっている人がいないかも調べました^[2025 年 12 月時点で，npm と GitHub を探した範囲です．]．

- 状態管理: [riotx](https://github.com/cam-inc/riotx) や [riot-state](https://github.com/nesterow/riot-state) がある
- ルーター: 公式の [@riotjs/route](https://github.com/riot/route) がある
- Hooks: 汎用の uhooks はあるが，riot 向けのものは見当たらない
- Composables: 見当たらない

riot 向けに composable を組み立てる仕組みは，まだ誰も作っていなさそうでした．それなら作ってみる価値はあるなと．

## この先やりたいこと

ライブラリとフレームワークのどちらを目指すかで最初は迷っていたのですが，どちらもあって困るものではないので，両方やることにしました．

```
Phase 1: riot-composables（今回）
└─ コアの composables だけを npm で公開

Phase 2: エコシステムのパッケージ
├─ @riot-framework/router
├─ @riot-framework/fetch
└─ @riot-framework/forms

Phase 3: riot-framework
└─ Next.js / Nuxt のようなオールインワン
```

まずは riot-composables をちゃんと育てて，その上に広げていく順番です．ただ，ルーターや SSR は公式にも [@riotjs/route](https://github.com/riot/route) や [@riotjs/ssr](https://github.com/riot/ssr) があるので，Phase 2 以降はこれらとどう棲み分けるか（あるいはラップするか）から考えることになりそうです．

## 終わりに

riot の「軽くてシンプル」は崩したくない，でもロジックは使い回したい，というところから始まって，結果的に Vue 3 の Composables に寄せる形になりました．React の Hooks をそのまま持ってくるのではなく，riot のライフサイクルに合わせた形を考えたのが今回のポイントです．

次回は実装の話を書く予定です．

- React Hooks とは実装上どう違うのか
- Proxy を使ったリアクティビティの仕組み
- `riot.install()` を使った 3 層構成
- 自作 composable の作り方

バグや「ここ変じゃない？」があれば，Issue や PR をいただけると嬉しいです．

ではでは(=ﾟ ω ﾟ)ﾉ

## リンク

- [riot-composables（GitHub）](https://github.com/kkeeth/riot-composables)
- [Riot.js 公式サイト](https://riot.js.org/)
- [Vue.js 公式ドキュメント: Composables](https://ja.vuejs.org/guide/reusability/composables.html)
