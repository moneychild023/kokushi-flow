# 国試Flow v35 fixed PWA

前回版は service worker 登録用の script が、アプリ内部の「まとめHTMLを保存する機能」の文字列の中へ入ってしまい、
ページ下部にJavaScriptコードがそのまま表示される不具合がありました。

この版では修正済みです。

## GitHub Pages更新方法

1. このZIPを解凍
2. GitHubの kokushi-flow リポジトリで Add file → Upload files
3. 以下をすべて上書きアップロード
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
4. Commit changes
5. 1〜5分待ってページ更新

既にGitHub Pages設定は済んでいるので、Pages設定は触らなくてOKです。
