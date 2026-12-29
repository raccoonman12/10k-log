# 10K LOG — 10,000 Reps Tracker

素振り・筋トレ・シュート・音読など「1万回の反復」を静かに積み上げるためのオフライン対応PWAアプリです。

## 同梱ファイル
- `index.html` — アプリ本体（PWA・iPhoneホーム画面対応済み）
- `manifest.json` — PWAマニフェスト（ホーム画面追加・全画面起動）
- `sw.js` — オフライン動作用 Service Worker
- `icons/icon-192.png` / `icons/icon-512.png` — アプリアイコン
- `ogp.png` — SNS共有用サムネイル画像（1200×630px）
- `.nojekyll` — GitHub Pages静的配信用ファイル

## GitHub Pages 公開手順
1. GitHubで新しい公開リポジトリを作成（例：`10k-log`）。
2. このフォルダ内の全ファイル（`icons` フォルダ含む）をリポジトリ直下へアップロード（または GitHub Desktop で配置して Push）。
3. リポジトリの **Settings → Pages** を開く。
4. **Build and deployment** の Branch を `main`、フォルダを `/ (root)` にして **Save**。
5. 1〜2分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開されます。

## SNSサムネイル（OGP画像）の仕上げ（任意）
公開URLが確定したら、`index.html` 内の以下2か所の `ogp.png` を絶対URLに書き換えると、XやLINEにURLを貼った際もサムネイルが確実に表示されます。

```html
<meta property="og:image" content="https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png">
<meta name="twitter:image" content="https://<ユーザー名>.github.io/<リポジトリ名>/ogp.png">
```
