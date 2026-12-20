# あなたの取扱説明書診断 — GitHub Pages 公開パッケージ

10問・約1分で「あなたの取扱説明書」ができる診断ページです（日本語／한국어切替あり）。
このフォルダの中身をそのまま GitHub リポジトリに入れると、GitHub Pages で公開できます。

## 中身

- `index.html` … ページ本体（忍者AdMax の広告枠2か所入り）
- `assets/` … 女の子8タイプ＋トップ画像、OGP画像、ファビコン
- `.nojekyll` … GitHub Pages でそのまま配信するための空ファイル（消さないでください）

## 1. GitHub Pages で公開する手順

1. GitHub アカウントにログインし、右上「+」→「New repository」でリポジトリを作ります。
   - Repository name の例: `torisetsu-shindan`
   - **Public** を選びます（無料プランで Pages を使うため）。
   - 「Add a README file」などはチェックしなくてOKです。
2. 作成したリポジトリの「uploading an existing file」リンク（または Add file → Upload files）から、
   **このフォルダの中身**（`index.html`、`assets` フォルダ、`.nojekyll`、`README.md`）を
   ドラッグ＆ドロップでアップロードし、「Commit changes」を押します。
   - フォルダごとではなく、**中身**を入れてください。`index.html` がリポジトリの直下にある状態が正解です。
3. リポジトリの **Settings → Pages** を開きます。
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)** を選んで Save。
4. 1〜2分待って同じ Pages 画面を再読み込みすると、公開URLが表示されます。
   - 形式: `https://<ユーザー名>.github.io/torisetsu-shindan/`
5. 公開URLを開いて、診断が最後まで遊べること・画像が表示されることを確認します。

### OGP画像を確実に出す（任意・おすすめ）

X などにURLを貼ったときのサムネイル（`assets/ogp.png`）は、絶対URLで書くのが確実です。
公開URLが決まったら `index.html` の先頭付近にある次の2行を書き換えて、再アップロードしてください。

- `<meta property="og:image" content="assets/ogp.png" />`
- `<meta name="twitter:image" content="assets/ogp.png" />`

→ `content="https://<ユーザー名>.github.io/torisetsu-shindan/assets/ogp.png"` のようにします。

### Xシェアについて

結果画面の「結果をXでシェアする」ボタンは、公開ページのURLを自動で文面に入れます
（`?from=<タイプ>` 付きなので、リンクから来た友達には相性が表示されます）。
コードの修正は不要です。

## 2. 忍者AdMax で広告を付ける手順

1. 「忍者AdMax」で検索して公式サイトからアカウント登録します（無料）。
2. 管理画面でサイトを登録します。URL には GitHub Pages の公開URL
   （`https://<ユーザー名>.github.io/torisetsu-shindan/`）を入力し、審査を待ちます。
3. 審査が通ったら「広告枠」を2つ作ります。
   - **結果画面用**: 300×250
   - **トップ画面下部用**: 468×60 など横長サイズ
   - どちらも **PC/SP切替** と **非同期タグ** を選ぶのがおすすめです（スマホでも崩れにくく、表示も速い）。
4. 発行された広告タグを、`index.html` の次の2か所に貼り付けます。
   - `<!-- 忍者AdMax tag here (top) -->` の直下の `<div class="ad-box">…</div>` を、トップ用タグと置き換え
   - `<!-- 忍者AdMax tag here (result 300x250) -->` の直下の `<div class="ad-box">…</div>` を、結果画面用タグと置き換え
   - 「広告」ラベル（`<span class="ad-label">`）はそのまま残してください。
5. 変更した `index.html` を GitHub に再アップロード（上書き）し、公開ページで広告が表示されるか確認します。
   広告の配信開始まで少し時間がかかる場合があります。

### ads.txt について

忍者AdMax の管理画面で ads.txt の設置案内が出た場合は、その指示に従ってください。
プロジェクトサイト（`ユーザー名.github.io/リポジトリ名/`）では ads.txt がドメイン直下に置けないため、
案内どおりにできないときは、リポジトリ名を `<ユーザー名>.github.io` にしてユーザサイトとして公開する方法もあります。

### 広告まわりの注意

- 自分で自分の広告をクリックしないでください（規約違反になります）。
- 広告枠はボタンや結果カードに重ならない位置に置いてあります。位置を変えるときも、
  誤タップを誘う配置（ボタンのすぐ隣・スクロールで被る固定表示など）は避けてください。
- 結果画面下部の「PR おすすめ枠」はアフィリエイト用の枠です。リンクを入れる場合は
  PR表記を残したまま使ってください。

## ローカルで確認する方法

`index.html` をブラウザで開くだけでも表示できます（フォントは Google Fonts から読み込みます）。
Xシェア文面へのURL自動付与は、公開ページ（http/https）で開いたときに有効になります。
