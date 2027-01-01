# ついでに

買い出しで頼まれた物をまとめて、割り勘の金額を計算するWebアプリです。

https://tsuidebuy.com/

## 使い方

1. 買う人がリストを作成し、URLを送る
2. 友だちがURLを開いて注文を書くと、そのままリストに入る
3. 店で買った物に金額を入れる
4. 「精算する」を押すと、1人分の金額が出る。割り勘しない商品は外せる
5. 精算を送る

会員登録は不要です。リストは Firebase Realtime Database に保存されます。URLに入っている長いIDを知っている人は、誰でもそのリストを読み書きできます。

## ファイル

- `index.html` … アプリ本体
- `guide/index.html` … 使い方とよくある質問のページ
- `database.rules.json` … 保存先のルール（Firebaseの「ルール」に貼り付けたもの）
- `ogp.png` … URLを送ったときに出る画像
- `icon.png` / `apple-touch-icon.png` / `favicon.ico` … アイコン
- `robots.txt` / `sitemap.xml` … 検索エンジン向け
