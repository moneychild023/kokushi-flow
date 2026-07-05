# 国試Flow mobile/PWA版

## iPhone/iPadで使う一番安定した方法

1. このZIPを解凍する
2. 中のファイル全部を GitHub Pages / Netlify / Vercel などにアップロードする
   - 必ず `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` を同じフォルダに置く
3. iPhone/iPadのSafariでURLを開く
4. 共有ボタン → 「ホーム画面に追加」
5. 以後はホーム画面のアイコンから起動

## 注意

- iPhone/iPadでHTMLファイルを直接開くだけでは、保存機能やオフライン機能が不安定になりやすいです。
- PWAとして安定動作させるには、https のURLで開く必要があります。
- GitHub Pagesなら無料で使えます。
