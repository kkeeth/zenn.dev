---
title: "Chapter7 サーバーからデータの取得"
---

いよいよ最終章です．これまではモックデータ（`mock-heroes.js`）をそのまま読み込んでいましたが，今回は **HTTP 経由でサーバーとデータをやり取り** するように変更します．具体的には，以下の機能を実装します．

- サーバーからヒーローの一覧・詳細を取得する
- ヒーローを追加・更新・削除し，その変更をサーバーへ保存する
- ヒーローを名前で検索する

では今回もやっていきましょう！

# サーバーを用意する

Angular のチュートリアルでは，`HttpClient` という HTTP クライアントと，サーバーの代わりにリクエストへ応答する [In-memory Web API](https://github.com/angular/angular/tree/main/packages/misc/angular-in-memory-web-api) を使います．

riot には HTTP クライアントは備わっていませんので，ブラウザ標準の [Fetch API](https://developer.mozilla.org/ja/docs/Web/API/Fetch_API) を使います．サーバー側には，JSON ファイルを置くだけで REST API を立ち上げられる [json-server](https://github.com/typicode/json-server) を使います 💁

## json-server のインストール

以下のコマンドで `json-server` をインストールしてください．

```bash
npm install -D json-server@0.17.4
```

:::message
執筆時点（2026 年 12 月）で，バージョンを指定せずに `npm install json-server` を実行すると，ベータ版の `v1.0.0-beta.x` 系がインストールされます．`v1` 系では `id` が文字列として扱われ，`POST` で追加したデータの `id` も `"PakLOV0FY5A"` のようなランダムな文字列になります．

本書では Angular のチュートリアルと同じように **`id` を連番の数値** で扱いたいため，安定版の `v0.17.4` をバージョン指定でインストールしています．本章のコードはこのバージョンの挙動を前提にしています．
:::

## データの用意

続いて，サーバーが返すデータを用意します．プロジェクトのルート（`package.json` と同じ階層）に `db.json` というファイルを作成し，以下を記述してください．中身は `mock-heroes.js` と同じヒーローたちです．

```json:db.json
{
  "heroes": [
    { "id": 11, "name": "Dr Nice" },
    { "id": 12, "name": "Narco" },
    { "id": 13, "name": "Bombasto" },
    { "id": 14, "name": "Celeritas" },
    { "id": 15, "name": "Magneta" },
    { "id": 16, "name": "RubberMan" },
    { "id": 17, "name": "Dynama" },
    { "id": 18, "name": "Dr IQ" },
    { "id": 19, "name": "Magma" },
    { "id": 20, "name": "Tornado" }
  ]
}
```

データの置き場所がサーバーに移るので，`src/services/mock-heroes.js` は削除してしまいましょう．

## サーバーの起動

`package.json` の `scripts` に，サーバー起動用のコマンドを追加します．`json-server` はデフォルトで `3000` 番ポートで起動します（アプリケーションの開発サーバーは Vite の `5173` 番ポートなので，ぶつかりません）．`--watch` オプションを付けると，`db.json` を直接編集したときにも変更が反映されるようになります．

```diff
   "scripts": {
     "build": "vite build",
     "prepublishOnly": "npm test",
     "start": "vite",
-    "test": "vitest"
+    "test": "vitest",
+    "server": "json-server --watch db.json"
   },
```

追加できましたら，**アプリケーションとは別のターミナル** で以下を実行してください．

```bash
npm run server
```

以下のように表示されれば起動成功です．

```bash
  \{^_^}/ hi!

  Loading db.json
  Done

  Resources
  http://localhost:3000/heroes

  Home
  http://localhost:3000

  Type s + enter at any time to create a snapshot of the database
  Watching...
```

これだけで，以下のような REST API が使えるようになります．とてもお手軽ですね！

| メソッド | パス | 内容 |
| --- | --- | --- |
| `GET` | `/heroes` | ヒーローの一覧を取得 |
| `GET` | `/heroes/:id` | 指定した ID のヒーローを取得 |
| `GET` | `/heroes?name_like=xxx` | 名前が `xxx`（正規表現）にマッチするヒーローを取得（大文字・小文字は区別しない） |
| `POST` | `/heroes` | ヒーローを追加 |
| `PUT` | `/heroes/:id` | 指定した ID のヒーローを更新 |
| `DELETE` | `/heroes/:id` | 指定した ID のヒーローを削除 |

試しに `curl` で叩いてみましょう．

```bash
curl http://localhost:3000/heroes/13
{
  "id": 13,
  "name": "Bombasto"
}
```

:::message alert
`json-server` は `POST` / `PUT` / `DELETE` を受け付けると，**`db.json` ファイルを直接書き換えます**．データを初期状態に戻したくなったときのために，`db.json` を Git にコミットしておくか，コピーを取っておくと良いでしょう．
:::

:::message
`json-server` はデフォルトで CORS を許可するレスポンスヘッダ（`Access-Control-Allow-Origin`）を返すため，`localhost:5173` のアプリケーションから `localhost:3000` の API をそのまま呼び出せます．
:::

# HTTP でヒーローを取得する

それでは `Hero` サービスを，サーバーからデータを取得するように書き換えていきます．

## `fetch` のラッパーを用意する

`fetch` は便利ですが，**`404` や `500` などの HTTP エラーが返ってきても例外を投げない**（`Promise` が reject されない）という特徴があります．毎回 `response.ok` をチェックするのは手間なので，HTTP エラーも例外として扱う小さなラッパー関数 `request` を用意します．

`hero.service.js` を以下のように変更してください．

```diff
- import { HEROES } from '@services/mock-heroes';
  import observable from '@riotjs/observable';
  import messageService from '@services/message.service';

+ const heroesUrl = 'http://localhost:3000/heroes';
+
+ /**
+  * fetch のラッパー．HTTP エラーも例外として扱う
+  */
+ const request = async (url, options = {}) => {
+   const response = await fetch(url, {
+     headers: { 'Content-Type': 'application/json' },
+     ...options,
+   });
+
+   if (!response.ok) {
+     throw new Error(`${response.status} ${response.statusText}`);
+   }
+
+   return response.json();
+ };
+
  const heroService = {
```

## ログとエラーハンドリングのメソッドを追加する

Angular のチュートリアルにならい，メッセージを記録する `log` メソッドと，エラーを処理する `handleError` メソッドを `heroService` に追加します．

```diff
  const heroService = {
    // （中略）
+
+   /** 失敗した処理をメッセージに残し，コンソールにも出力する */
+   handleError(operation, error) {
+     console.error(error);
+     this.log(`${operation} failed: ${error.message}`);
+   },
+
+   /** MessageServiceを使って HeroService のメッセージを記録する */
+   log(message) {
+     messageService.add(`HeroService: ${message}`);
+   },
  };
```

`messageService.add` を毎回呼び出す代わりに `this.log` を使うことで，メッセージの先頭に `HeroService:` を付け忘れることもなくなります．

## `getHeroes` を HTTP で書き換える

それでは本題の `getHeroes` メソッドです．Chapter5 でコメントアウトしていた `fetch` の処理を，いよいよ実装します．

```diff
    async getHeroes() {
      try {
-       // 実際は以下のように実装するが，今回はモックで実装
-       // const response = await fetch('https://api.example.com/heroes');
-       // const heroes = await response.json();
-       const heroes = HEROES;
-       messageService.add('HeroService: fetched heroes');
+       const heroes = await request(heroesUrl);
+       this.log('fetched heroes');
        this.trigger('heroesUpdated', heroes);
      } catch (error) {
-       console.error('Failed to fetch heroes:', error);
+       this.handleError('getHeroes', error);
+       this.trigger('heroesUpdated', []);
      }
    },
```

取得に失敗した場合は，エラーをメッセージに残したうえで **空の配列** をイベントで渡しています．こうしておくと，サーバーが落ちていてもアプリケーション自体は動き続けられます（Angular のチュートリアルでいう `catchError(this.handleError('getHeroes', []))` に相当します）．

## コンポーネントを非同期のデータに対応させる

この状態でブラウザを確認してみると……ヒーローが表示されません 😇

これは，今までは `heroService.getHeroes()` の中身が **同期的に** 実行されていたため，`heroesUpdated` イベントのコールバックがマウント前（`onBeforeMount` の中）に走り，そのまま初回レンダリングに間に合っていたからです．`fetch` を使うようになった今は，データが届くのはマウントが終わった後になるため，コールバックの中で **自分で `this.update()` を呼んで再レンダリングする** 必要があります．

また，もう一つ気をつけたいのが **イベントの監視の解除** です．ルーティングを導入したことで，`heroes` や `dashboard` コンポーネントは画面遷移のたびにマウント・アンマウントされます．アンマウントしたときに `heroService.off` で監視を解除しておかないと，

- 遷移するたびにコールバックが積み重なっていく
- すでに画面から消えたコンポーネントに対して `this.update()` が呼ばれてしまう

といった問題が起きてしまいます．

以上を踏まえて，`heroes.riot` を以下のように変更してください．

```diff
     export default {
       heroes: [],
       onBeforeMount() {
-        heroService.on('heroesUpdated', (heroes) => {
-          this.heroes = heroes;
-        });
+        heroService.on('heroesUpdated', this.handleHeroesUpdated);
         heroService.getHeroes();
       },
+      onBeforeUnmount() {
+        heroService.off('heroesUpdated', this.handleHeroesUpdated);
+      },
+      handleHeroesUpdated(heroes) {
+        this.heroes = heroes;
+        this.update();
+      },
     }
```

`off` で解除するには `on` に渡したものと **同じ関数** を渡す必要があるため，コールバックを無名関数ではなく `handleHeroesUpdated` というメソッドとして定義しています．riot はコンポーネントのメソッドを自動的にコンポーネント自身に `bind` してくれるので，メソッドをそのままコールバックとして渡しても `this` はコンポーネントを指します 💁

`dashboard.riot` も同様に変更しましょう．

```diff
     export default {
       heroes: [],
       onBeforeMount() {
-        heroService.on('heroesUpdated', (heroes) => {
-          this.heroes = heroes.slice(1, 5);
-        });
+        heroService.on('heroesUpdated', this.handleHeroesUpdated);
         heroService.getHeroes();
-      }
+      },
+      onBeforeUnmount() {
+        heroService.off('heroesUpdated', this.handleHeroesUpdated);
+      },
+      handleHeroesUpdated(heroes) {
+        this.heroes = heroes.slice(1, 5);
+        this.update();
+      },
     }
```

ここまでできましたら，ブラウザを確認してみてください．今まで通りヒーローが表示されていれば，サーバーからのデータ取得は成功です！ブラウザの開発者ツールの「ネットワーク」タブを見ると，`http://localhost:3000/heroes` へリクエストが飛んでいることが確認できます．

![サーバーから取得したヒーロー一覧](/images/books/riotjs_toh/07_fetched_heroes.png)

:::message
Chapter5 の「初期レンダリング時のメッセージ表示」で触れた，初回の `HeroService: fetched heroes` が表示されない問題も，データの取得が非同期になったことで `messages` コンポーネントのマウント後にメッセージが追加されるようになり，自然と解消されています．
:::

## エラー時の挙動を確認する

せっかくなので，エラーハンドリングも確認しておきましょう．`npm run server` を実行しているターミナルで `Ctrl + C` を押してサーバーを止め，ブラウザで「Heroes」を表示してみてください．ヒーローは表示されず，メッセージに以下のようなエラーが表示されるはずです（エラーの文言はブラウザによって異なります．以下は Chrome の場合です）．

```
HeroService: getHeroes failed: Failed to fetch
```

確認できましたら，再度 `npm run server` でサーバーを起動しておいてください．

# ID でヒーローを取得する

続いて，ヒーローの詳細画面で使っている `getHero` メソッドも HTTP で書き換えます．`/heroes/:id` にリクエストするだけなので，Chapter6 で実装していた配列の検索処理は不要になります．

```diff
    async getHero(id) {
      try {
-       // const response = await fetch(`https://api.example.com/heroes/${id}`);
-       // const hero = await response.json();
-       const hero = HEROES.find(h => h.id === id);
-       messageService.add(`HeroService: fetched hero id=${id}`);
+       const hero = await request(`${heroesUrl}/${id}`);
+       this.log(`fetched hero id=${id}`);
        this.trigger('getHero', hero);
      } catch (error) {
-       console.error(`Failed to fetch hero id=${id}:`, error);
+       this.handleError(`getHero id=${id}`, error);
      }
    },
```

`hero-detail.riot` も，`heroes.riot` と同様に `this.update()` の呼び出しと監視の解除を追加します．

```diff
     export default {
       selectedHero: {},
       onBeforeMount(props) {
-        heroService.on('getHero', (hero) => {
-          this.selectedHero = hero;
-        })
-
+        heroService.on('getHero', this.handleGetHero);
         heroService.getHero(Number(props.id));
+      },
+      onBeforeUnmount() {
+        heroService.off('getHero', this.handleGetHero);
+      },
+      handleGetHero(hero) {
+        this.selectedHero = hero;
+        this.update();
       },
```

ブラウザで任意のヒーローをクリックし，詳細が表示されれば OK です．また，存在しない ID（例：http://localhost:5173/hero-detail/999 ）にアクセスすると，`json-server` が `404` を返すため，メッセージに以下が表示されます．

```
HeroService: getHero id=999 failed: 404 Not Found
```

# ヒーローを更新する

ここで，ヒーローの詳細画面で名前を変更してから「go back」ボタンで一覧に戻ってみてください．**名前の変更が反映されていない** はずです．

Chapter6 までは，`getHero` が返していたのはモックデータの配列の中のオブジェクトそのもの（参照）だったため，詳細画面で名前を書き換えると一覧のデータも一緒に書き換わっていました．しかし今は，サーバーから取得したデータを毎回新しく受け取っているため，変更内容をサーバーへ **保存** しない限り，次に一覧を取得したときには元の名前に戻ってしまいます．

そこで，詳細画面に保存（save）ボタンを追加します．

## `updateHero` メソッドの追加

まずは `hero.service.js` に，ヒーローを更新する `updateHero` メソッドを追加します．`PUT` メソッドで，更新後のヒーローのデータを JSON にして送信します．

```diff
+   /** PUT: サーバー上でヒーローを更新する */
+   async updateHero(hero) {
+     try {
+       await request(`${heroesUrl}/${hero.id}`, {
+         method: 'PUT',
+         body: JSON.stringify(hero),
+       });
+       this.log(`updated hero id=${hero.id}`);
+     } catch (error) {
+       this.handleError('updateHero', error);
+     }
+   },
```

:::message
取得系のメソッド（`getHeroes` / `getHero`）は，Chapter5 以降と同じく `trigger` でイベントを発火させてデータを渡しています．一方，これから追加する更新系のメソッド（`updateHero` / `addHero` / `deleteHero`）は，**呼び出したコンポーネントだけが結果を知れれば十分** なので，イベントは使わずに `async` 関数の戻り値（`Promise`）で完了や結果を返すことにします．
:::

## 保存ボタンの追加

続いて，`hero-detail.riot` に保存ボタンと，そのクリックイベントのハンドラ `save` を追加します．

```diff
     <button type="button" onclick={ goBack }>go back</button>
+    <button type="button" onclick={ save }>save</button>
   </div>

// （中略）

       goBack() {
         history.back();
-      }
+      },
+      async save() {
+        await heroService.updateHero(this.selectedHero);
+        this.goBack();
+      },
     };
```

`updateHero` の完了を `await` で待ってから，前の画面に戻っています．Angular のチュートリアルでいう `this.heroService.updateHero(this.hero).subscribe(() => this.goBack())` と同じ流れですね．

![保存ボタンを追加したヒーロー詳細](/images/books/riotjs_toh/07_hero_detail_save.png)

名前を変更して「save」ボタンをクリックしてみてください．一覧に戻ると変更後の名前が表示され，ブラウザを再読み込みしても変更が残っているはずです．`db.json` を開いてみると，ファイルの中身も書き換わっていることが確認できます．

# 新しいヒーローを追加する

続いて，ヒーローの一覧画面から新しいヒーローを追加できるようにします．

## `addHero` メソッドの追加

`hero.service.js` に，ヒーローを追加する `addHero` メソッドを追加します．`POST` メソッドで送信すると，`json-server` が `id` を採番（既存の最大値 + 1）した新しいヒーローを返してくれるので，それをそのまま戻り値として返します．

```diff
+   /** POST: サーバーに新しいヒーローを登録する */
+   async addHero(hero) {
+     try {
+       const newHero = await request(heroesUrl, {
+         method: 'POST',
+         body: JSON.stringify(hero),
+       });
+       this.log(`added hero w/ id=${newHero.id}`);
+       return newHero;
+     } catch (error) {
+       this.handleError('addHero', error);
+     }
+   },
```

## 追加フォームの実装

続いて，`heroes.riot` にヒーローの名前の入力欄と追加ボタンを追加します．

```diff
 <heroes>
   <h2>My Heroes</h2>
+
+  <div>
+    <label for="new-hero">Hero name: </label>
+    <input id="new-hero" />
+    <button type="button" class="add-button" onclick={ add }>Add hero</button>
+  </div>
+
   <ul class="heroes">

// （中略）

       handleHeroesUpdated(heroes) {
         this.heroes = heroes;
         this.update();
       },
+      async add() {
+        const input = this.$('#new-hero');
+        const name = input.value.trim();
+        input.value = '';
+        if (!name) return;
+
+        const hero = await heroService.addHero({ name });
+        if (hero) {
+          this.heroes.push(hero);
+          this.update();
+        }
+      },
     }
```

Angular では `<input #heroName />` のようにテンプレート参照変数で入力欄の値を参照しますが，riot にはこれに相当する機能はありませんので，コンポーネントの中の要素を取得できる `this.$()` メソッドで `<input>` 要素を取得しています．

入力された名前が空でなければ `addHero` でサーバーに登録し，返ってきた新しいヒーローを `this.heroes` に追加して再レンダリングしています．

# ヒーローを削除する

一覧の各ヒーローの横に削除ボタンを追加し，ヒーローを削除できるようにします．

## `deleteHero` メソッドの追加

まずは `hero.service.js` に，ヒーローを削除する `deleteHero` メソッドを追加します．

```diff
+   /** DELETE: サーバーからヒーローを削除する */
+   async deleteHero(id) {
+     try {
+       await request(`${heroesUrl}/${id}`, { method: 'DELETE' });
+       this.log(`deleted hero id=${id}`);
+     } catch (error) {
+       this.handleError('deleteHero', error);
+     }
+   },
```

## 削除ボタンの実装

続いて，`heroes.riot` の各ヒーローに削除ボタンを追加します．

```diff
     <li each={ hero in heroes }>
       <a href={`/hero-detail/${hero.id}`}>
         <span class="badge">{ hero.id }</span>
         <span class="name">{ hero.name }</span>
       </a>
+      <button
+        type="button"
+        class="delete"
+        title="delete hero"
+        onclick={ () => remove(hero) }
+      >x</button>
     </li>

// （中略）

+      async remove(hero) {
+        this.heroes = this.heroes.filter((h) => h !== hero);
+        this.update();
+        await heroService.deleteHero(hero.id);
+      },
     }
```

Chapter3 では，`onclick={ handleSelect(hero) }` のように書くと初回レンダリング時に関数が実行されてしまうため，`data` 属性を経由して選択したヒーローを取得していました．今回は `onclick={ () => remove(hero) }` のように **アロー関数** で包んでいます．こうすると，レンダリング時に評価されるのは「関数そのもの」になるため，クリックしたときに初めて `remove(hero)` が実行されます．引数を渡したいときはこちらの書き方がシンプルですね 💁

`remove` メソッドでは，Angular のチュートリアルと同様に，サーバーの応答を待たずに先に画面からヒーローを取り除いてから，`deleteHero` でサーバーに削除をリクエストしています．

## スタイルの追加

最後に，入力欄と追加ボタン，削除ボタンのスタイルを `heroes.riot` の `<style>` に追記します．

```diff
     .heroes .badge {
       /* （中略） */
     }
+
+    input {
+      display: block;
+      width: 100%;
+      padding: .5rem;
+      margin: 1rem 0;
+      box-sizing: border-box;
+    }
+
+    .add-button {
+      padding: .5rem 1.5rem;
+      font-size: 1rem;
+      margin-bottom: 2rem;
+    }
+
+    .add-button:hover {
+      color: white;
+      background-color: #42545C;
+    }
+
+    button.delete {
+      position: absolute;
+      left: 210px;
+      top: 5px;
+      background-color: white;
+      color: #525252;
+      font-size: 1.1rem;
+      margin: 0;
+      padding: 1px 10px 3px 10px;
+    }
+
+    button.delete:hover {
+      background-color: #525252;
+      color: white;
+    }
   </style>
```

ここまでできましたら，ヒーローを追加・削除してみましょう．以下は「Riot Man」を追加した状態です．`id` には連番の `21` が採番されていますね．

![ヒーローの追加と削除](/images/books/riotjs_toh/07_add_delete_heroes.png)

# 名前で検索する

最後に，ダッシュボードにヒーローを名前で検索する機能を追加します．入力するたびに検索結果が更新される，いわゆるインクリメンタルサーチです．

## `searchHeroes` メソッドの追加

まずは `hero.service.js` に，検索用の `searchHeroes` メソッドを追加します．`json-server` の `name_like=` というクエリパラメータを使うと，名前が指定した正規表現にマッチするヒーロー（つまり，指定した文字列を含むヒーロー）を取得できます．

```diff
+   /** 検索語を含む名前のヒーローを取得する */
+   async searchHeroes(term, signal) {
+     if (!term.trim()) {
+       // 検索語がない場合，空のヒーロー配列を返す
+       this.trigger('heroesSearched', []);
+       return;
+     }
+     try {
+       const heroes = await request(
+         `${heroesUrl}?name_like=${encodeURIComponent(RegExp.escape(term))}`,
+         { signal },
+       );
+       heroes.length
+         ? this.log(`found heroes matching "${term}"`)
+         : this.log(`no heroes matching "${term}"`);
+       this.trigger('heroesSearched', heroes);
+     } catch (error) {
+       // 新しい検索によって中断されたリクエストはエラーとして扱わない
+       if (error.name === 'AbortError') return;
+       this.handleError('searchHeroes', error);
+       this.trigger('heroesSearched', []);
+     }
+   },
```

`name_like` の値は正規表現として扱われるため，そのままだと `[` などの記号を入力したときにサーバー側でエラーになってしまいます．そこで [`RegExp.escape()`](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape) で正規表現の特殊文字をエスケープしてから，さらに `encodeURIComponent()` で URL に埋め込める形に変換しています．

第 2 引数の `signal` は，後述する `AbortController` でリクエストを中断するためのものです．中断されたリクエストは `AbortError` という例外になるので，これはエラーとして扱わずに無視しています．

## `hero-search` コンポーネントの作成

続いて検索用のコンポーネントを作ります．以下のフォルダとファイルを作成してください．

- `src/components/hero-search/`
- `src/components/hero-search/hero-search.riot`
- `src/components/hero-search/hero-search.spec.js`

`hero-search.riot` に以下を記述してください．今回はスタイルも一緒に書いてしまいます．

```html:hero-search.riot
<hero-search>
  <div id="search-component">
    <label for="search-box">Hero Search</label>
    <input id="search-box" oninput={ handleInput } />

    <ul class="search-result">
      <li each={ hero in heroes }>
        <a href={ `/hero-detail/${hero.id}` }>
          { hero.name }
        </a>
      </li>
    </ul>
  </div>

  <script>
    import heroService from '@services/hero.service';

    export default {
      heroes: [],
      timerId: null,
      lastTerm: '',
      controller: null,
      onBeforeMount() {
        heroService.on('heroesSearched', this.handleHeroesSearched);
      },
      onBeforeUnmount() {
        heroService.off('heroesSearched', this.handleHeroesSearched);
        clearTimeout(this.timerId);
        this.controller?.abort();
      },
      handleHeroesSearched(heroes) {
        this.heroes = heroes;
        this.update();
      },
      handleInput(e) {
        const term = e.target.value;
        // 前回の入力から 300ms 経つまで待つ
        clearTimeout(this.timerId);
        this.timerId = setTimeout(() => this.search(term), 300);
      },
      search(term) {
        // 検索語が前回と同じであれば何もしない
        if (term === this.lastTerm) return;
        this.lastTerm = term;

        // 実行中のリクエストがあれば中断して，新しい検索を開始する
        this.controller?.abort();
        this.controller = new AbortController();
        heroService.searchHeroes(term, this.controller.signal);
      },
    };
  </script>

  <style>
    /* HeroSearch private styles */
    label {
      display: block;
      font-weight: bold;
      font-size: 1.2rem;
      margin-top: 1rem;
      margin-bottom: .5rem;
    }
    input {
      padding: .5rem;
      width: 100%;
      max-width: 600px;
      box-sizing: border-box;
      display: block;
    }
    input:focus {
      outline: #336699 auto 1px;
    }
    li {
      list-style-type: none;
    }
    .search-result li a {
      border-bottom: 1px solid gray;
      border-left: 1px solid gray;
      border-right: 1px solid gray;
      display: inline-block;
      width: 100%;
      max-width: 600px;
      padding: .5rem;
      box-sizing: border-box;
      text-decoration: none;
      color: black;
    }
    .search-result li a:hover {
      background-color: #435A60;
      color: white;
    }
    ul.search-result {
      margin-top: 0;
      padding-left: 0;
    }
  </style>
</hero-search>
```

入力のたびに毎回サーバーへリクエストを送ってしまうと，サーバーに余計な負荷がかかってしまいます．Angular のチュートリアルでは RxJS のオペレーターを使ってこれを抑えていますが，今回は同じことを素の JavaScript で実装しています．

| RxJS のオペレーター | 役割 | 今回の実装 |
| --- | --- | --- |
| `debounceTime(300)` | 入力が 300ms 止まるまで待ってから検索する | `setTimeout` / `clearTimeout` |
| `distinctUntilChanged()` | 検索語が前回と同じなら検索しない | `this.lastTerm` との比較 |
| `switchMap()` | 新しい検索が始まったら，前の検索の結果は捨てる | `AbortController` で前のリクエストを中断 |

`switchMap` 相当の処理がないと，「`ma` の検索結果」が「`mag` の検索結果」よりも後に返ってきた場合に，古い検索結果で画面が上書きされてしまう可能性があります．`AbortController` で古いリクエストを中断しておけば，常に最新の検索語の結果だけが表示されます．

また，アンマウント時にはイベントの監視の解除に加えて，待機中のタイマーと実行中のリクエストも片付けています 💁

## ダッシュボードに組み込む

作成した `hero-search` コンポーネントを，`dashboard.riot` に配置します．

```diff
   <div class="heroes-menu">
     <a each={ hero in heroes } href={ `/hero-detail/${hero.id}` }>
       { hero.name }
     </a>
   </div>
+
+  <hero-search />

   <script>
     import heroService from '@services/hero.service';
+    import HeroSearch from '@components/hero-search/hero-search.riot';

     export default {
+      components: {
+        HeroSearch,
+      },
       heroes: [],
```

## スタイルの修正

この状態で画面を確認すると，検索結果のリンクがダッシュボードのヒーローと同じ濃い色のボタンのような見た目になってしまっていると思います．

これは riot のスコープ付き CSS の仕組みによるものです．riot はコンポーネントの `<style>` のセレクタの先頭にコンポーネント名を付与して（例：`a` → `dashboard a`），スタイルの適用範囲をそのコンポーネント内に限定します．しかしこれは **子孫セレクタ** なので，`dashboard` の中に配置した `hero-search` コンポーネントの `<a>` にも `dashboard a` のスタイルが適用されてしまうのです．

そこで，`dashboard.riot` の `a` のセレクタを `.heroes-menu a` に絞り込みましょう．

```diff
-    a {
+    .heroes-menu a {
       background-color: #3f525c;

// （中略）

     @media (min-width: 600px) {
-      a {
+      .heroes-menu a {
         width: 18%;
         box-sizing: content-box;
       }
     }

-    a:hover {
+    .heroes-menu a:hover {
       background-color: #000;
     }
```

ここまでできましたら，ダッシュボードの検索ボックスに文字を入力してみてください．入力が止まってから少しして，名前に入力した文字列を含むヒーローが表示されます．検索結果をクリックすると，そのヒーローの詳細画面に遷移します．

![ヒーローの検索](/images/books/riotjs_toh/07_hero_search.png)

:::details 最終的な hero.service.js

```js:hero.service.js
import observable from '@riotjs/observable';
import messageService from '@services/message.service';

const heroesUrl = 'http://localhost:3000/heroes';

/**
 * fetch のラッパー．HTTP エラーも例外として扱う
 */
const request = async (url, options = {}) => {
  const response = await fetch(url, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });

  if (!response.ok) {
    throw new Error(`${response.status} ${response.statusText}`);
  }

  return response.json();
};

const heroService = {
  /** サーバーからヒーローを取得する */
  async getHeroes() {
    try {
      const heroes = await request(heroesUrl);
      this.log('fetched heroes');
      this.trigger('heroesUpdated', heroes);
    } catch (error) {
      this.handleError('getHeroes', error);
      this.trigger('heroesUpdated', []);
    }
  },

  /** IDによりヒーローを取得する．見つからなかった場合は404を返却する． */
  async getHero(id) {
    try {
      const hero = await request(`${heroesUrl}/${id}`);
      this.log(`fetched hero id=${id}`);
      this.trigger('getHero', hero);
    } catch (error) {
      this.handleError(`getHero id=${id}`, error);
    }
  },

  /** 検索語を含む名前のヒーローを取得する */
  async searchHeroes(term, signal) {
    if (!term.trim()) {
      // 検索語がない場合，空のヒーロー配列を返す
      this.trigger('heroesSearched', []);
      return;
    }
    try {
      const heroes = await request(
        `${heroesUrl}?name_like=${encodeURIComponent(RegExp.escape(term))}`,
        { signal },
      );
      heroes.length
        ? this.log(`found heroes matching "${term}"`)
        : this.log(`no heroes matching "${term}"`);
      this.trigger('heroesSearched', heroes);
    } catch (error) {
      // 新しい検索によって中断されたリクエストはエラーとして扱わない
      if (error.name === 'AbortError') return;
      this.handleError('searchHeroes', error);
      this.trigger('heroesSearched', []);
    }
  },

  /** POST: サーバーに新しいヒーローを登録する */
  async addHero(hero) {
    try {
      const newHero = await request(heroesUrl, {
        method: 'POST',
        body: JSON.stringify(hero),
      });
      this.log(`added hero w/ id=${newHero.id}`);
      return newHero;
    } catch (error) {
      this.handleError('addHero', error);
    }
  },

  /** PUT: サーバー上でヒーローを更新する */
  async updateHero(hero) {
    try {
      await request(`${heroesUrl}/${hero.id}`, {
        method: 'PUT',
        body: JSON.stringify(hero),
      });
      this.log(`updated hero id=${hero.id}`);
    } catch (error) {
      this.handleError('updateHero', error);
    }
  },

  /** DELETE: サーバーからヒーローを削除する */
  async deleteHero(id) {
    try {
      await request(`${heroesUrl}/${id}`, { method: 'DELETE' });
      this.log(`deleted hero id=${id}`);
    } catch (error) {
      this.handleError('deleteHero', error);
    }
  },

  /** 失敗した処理をメッセージに残し，コンソールにも出力する */
  handleError(operation, error) {
    console.error(error);
    this.log(`${operation} failed: ${error.message}`);
  },

  /** MessageServiceを使って HeroService のメッセージを記録する */
  log(message) {
    messageService.add(`HeroService: ${message}`);
  },
};

observable(heroService);

export default heroService;
```

:::

# まとめ

本章では，以下を実装しました．

- `json-server` で REST API を用意し，`fetch` でヒーローのデータを取得・追加・更新・削除する
- HTTP エラーを例外として扱い，エラーをメッセージとして表示する
- 非同期にデータが届くようになったため，コールバックで `this.update()` を呼び，アンマウント時には `off` でイベントの監視を解除する
- `setTimeout` と `AbortController` を使って，サーバーに優しいインクリメンタルサーチを実装する

以上で Chapter7「サーバーからデータの取得」は完了です．そして，これで Angular の「Tour of Heroes」を Riot.js で一通りなぞることができました 🎉 ここまでお付き合いいただき，ありがとうございました！

何かわからないことがあれば，遠慮なくコメントしてください！
