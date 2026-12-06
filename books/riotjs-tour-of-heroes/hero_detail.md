---
title: 'Chapter4 フィーチャーコンポーネントの作成'
---

今回はリファクタリングの回となります．機能としては前回のものから何も真新しいものはなく，動作も全く同じですが，コンポーネント単位でファイルを分割することで保守性・拡張性の向上が望めます．

では今回もやっていきましょう！

# hero-detail コンポーネントを作成する

それではまずはヒーローの詳細を表示するためのコンポーネントと，それを格納するディレクトリを作成します．具体的には以下です．
※`spec.js` ファイルはテスト用ファイルですが，後の回にて説明しますので，一旦空ファイルのままで良いです．

- `src/components/hero-detail` ディレクトリ
- `src/components/hero-detail/hero-detail.riot` ファイル
- `src/components/hero-detail/hero-detail.spec.js` ファイル

作成できましたら，それぞれのファイルの中身を書いていきましょう．

## template を記述する

では `hero-detail.riot` ファイルに追記します．こちらは既存の `heroes.riot` ファイルのヒーローの詳細を表示する部分を丸っと持っていきます．

**heroes.riot**

```diff
     </li>
   </ul>

-  <div if={ selectedHero.id }>
-    <h2>{ selectedHero.name.toUpperCase() } Details</h2>
-    <div><span>id: </span>{ selectedHero.id }</div>
-    <div>
-      <label for="hero-name">name:</label>
-      <input
-        id="hero-name"
-        type="text"
-        value={ selectedHero.name }
-        placeholder="name"
-        oninput={ handleInput }
-      />
-    </div>
-  </div>
-
   <script>
```

**hero-detail.riot**

```html
<hero-detail>
  <div if={ selectedHero.id }>
    <h2>{ selectedHero.name.toUpperCase() } Details</h2>
    <div><span>id: </span>{ selectedHero.id }</div>
    <div>
      <label for="hero-name">Hero name: </label>
      <input
        id="hero-name"
        type="text"
        value={ selectedHero.name }
        placeholder="name"
        oninput={ handleInput }
      />
    </div>
  </div>

  <script>
    export default {
      selectedHero: {},
      onBeforeUpdate(props) {
        this.selectedHero = props.hero;
      },
    };
  </script>
</hero-detail>
```

`hero-detail` コンポーネントを記述するに当たり，表示する `hero` オブジェクトを親コンポーネントから `props` で受け取れるようにしています．初期レンダリング時はヒーローが選択されていないため `selectedHero` の初期値は空オブジェクトとし，親コンポーネントの更新に伴って `hero-detail` が更新される直前（`onBeforeUpdate`）に，受け取った `props.hero` で `selectedHero` を差し替えています．

# hero-detail コンポーネントを表示する

それでは作成した `hero-detail` コンポーネントを表示しましょう．`heroes` コンポーネントにて，`hero-detail` コンポーネントを読み込み，配置します．

```diff
     </li>
   </ul>
+  <hero-detail hero={ selectedHero } />

   <script>
     import { HEROES } from './mock-heroes';
+    import HeroDetail from "@components/hero-detail/hero-detail.riot";

     export default {
+      components: {
+        HeroDetail,
+      },
       heroes: HEROES,
```

読み込みと一緒に，`hero` というキーで `props` として選択した `selectedHero` オブジェクトを渡しています．ここまでできますと，画面からも選択したヒーローの詳細情報が表示されるようになります．

## ヒーローの名前を変更できるように

ヒーローの詳細を表示はできましたが，現状では `name` のテキストボックスを変更しても画面には反映されません．

というのも，`hero-detail` コンポーネントの `<input>` で `oninput` イベントハンドラとして `handleInput` というハンドラをセットしていますが，こちらのハンドラは元々 `heroes` コンポーネントで定義しており，`hero-detail` コンポーネントには存在しません．そこで，`heroes` コンポーネントから `props` としてハンドラを渡すように修正しましょう．

**hero-detail.riot**

```diff
         value={ selectedHero.name }
         placeholder="name"
-        oninput={ handleInput }
+        oninput={ props.handleInput }
       />
     </div>
```

**heroes.riot**

```diff
     </li>
   </ul>
-  <hero-detail hero={ selectedHero } />
+  <hero-detail hero={ selectedHero } handle-input={ handleInput } />

   <script>
     import { HEROES } from './mock-heroes';

     (中略)

     handleInput(e) {
       this.selectedHero.name = e.target.value;
+      this.heroes.forEach((item) => {
+        if (item.id === this.selectedHero.id) {
+          item.name = e.target.value;
+        }
+      });
       this.update();
     },
```

`handle-input` のようにケバブケースで書いた属性は，子コンポーネント側では `props.handleInput` のようにキャメルケースで受け取れます．

入力したヒーローの名前を `hero-detail` コンポーネントにて更新するだけなら `handleInput` の変更は不要ですが，ヒーローリストの名前の部分にも適用させたいので，上記のように `this.heroes` を走査して合致するヒーローの名前を更新しました 💁

ここまでできましたら入力フォームの値を自由に変更すると，タイトルの部分と上部のリストの名前も同時に変更されるかと思いますのでご確認ください．

![詳細と一覧のヒーローの名前を変更](https://storage.googleapis.com/zenn-user-upload/773a9e71989b-20240709.png)

最後にスタイルを微調整します 💁

```diff
    </script>
+   <style>
+     /* HeroDetail's private CSS styles */
+     input {
+       padding: .5rem;
+     }
+   </style>
  </hero-detail>
```

以上で Chapter4「フィーチャーコンポーネントの作成」は完了です．何かわからないことがあれば，遠慮なくコメントしてください！
