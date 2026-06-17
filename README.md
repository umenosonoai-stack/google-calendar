# カレンダー埋め込みページ

Googleカレンダーを画面いっぱいに表示するだけの静的ページです。

## 公開のしかた（GitHub Pages）

1. このリポジトリを GitHub に push する
2. リポジトリの **Settings → Pages** を開く
3. **Source** を `Deploy from a branch`、Branch を `main`（フォルダは `/root`）に設定して保存
4. 数十秒〜数分で `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

`index.html` がトップに置いてあるので、ルートにアクセスすればそのままカレンダーが開きます。

## ファイル

- `index.html` … カレンダー本体（これ1枚で動きます）

## カレンダーを差し替えるとき

`index.html` の `<iframe>` の `src` を、Googleカレンダーの「埋め込みコード」で取得した新しいURLに置き換えてください。
