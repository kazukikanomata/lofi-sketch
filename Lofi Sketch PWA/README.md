# ローファイ・スケッチパッド（PWA版）

スマホのホーム画面に置けて、オフラインでも動くローファイ作曲スケッチパッドです。
サーバー側の処理はなく、静的ファイルを置くだけで動きます。

## ファイル構成

```
index.html             アプリ本体（HTML / CSS / JS がすべて入っています）
manifest.webmanifest   アプリ名・アイコン・テーマ色
sw.js                  オフライン用のキャッシュ（Service Worker）
icons/                 ホーム画面用アイコン
```

## 公開する（GitHub Pages の場合）

PWA は HTTPS で配信する必要があります。GitHub Pages なら無料で HTTPS になります。

```sh
git init lofi-sketch && cd lofi-sketch
# このフォルダの中身をすべてコピーしてから
git add . && git commit -m "Lofi Sketch PWA"
gh repo create lofi-sketch --public --source=. --push
gh api -X POST repos/{owner}/lofi-sketch/pages -f "source[branch]=main" -f "source[path]=/"
```

数分後に `https://<ユーザー名>.github.io/lofi-sketch/` で開けます。
（リポジトリの Settings → Pages から、ブランチ `main`、フォルダ `/` を選んでも同じです。）

## iPhone のホーム画面に追加する

1. 上の URL を **Safari** で開く
2. 共有ボタン → 「ホーム画面に追加」
3. 以後はアイコンから起動。2回目以降は機内モードでも動きます

Android は Chrome のメニュー →「アプリをインストール」です。

## 使うときの注意

- **iPhone はマナーモードでも音が出るように設定済み**です（iOS 17 以降の Safari）。
  古い iOS では、マナーモードを解除しないと音が出ないことがあります。
- 書き出したファイルは**共有シート**が開きます。「ファイルに保存」を選ぶと、
  ファイルアプリ経由で iPhone 版 GarageBand から読み込めます。
- mp3 書き出しで初回のみ変換ライブラリ（lamejs）をネットから読み込みます。
  読み込めないときは自動で WAV 書き出しになります。
- 作業中のメロディと設定は端末の中（localStorage）に保存されます。

## 更新するとき

`index.html` などを変えたら、`sw.js` の `VERSION` を `lofi-sketch-v2` のように上げてから公開してください。
アプリを一度閉じて開き直すと新しい版になります。

## ローカルで試す

```sh
python3 -m http.server 8000
# → http://localhost:8000
```
