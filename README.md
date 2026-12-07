# わいは！論文 🍎

英語論文のPDFを放り込むと、津軽弁で要約してくれるウェブアプリ。

- サーバー不要（`index.html` 1枚）
- PDFのテキスト抽出はブラウザ内（PDF.js）
- 要約は Gemini API をブラウザから直接呼び出し（BYOK：APIキーは各自のブラウザの localStorage にだけ保存）
- 津軽弁ネイティブ度 Lv.1〜5、津軽三味線風ローディング音、学術論文風レイアウト、𝕏シェア、読み上げ

## 使い方

1. [Google AI Studio](https://aistudio.google.com/apikey) で Gemini APIキーを発行
2. ページ上部にキーを入力
3. 論文PDFをドラッグ＆ドロップ
4. ネイティブ度を選んで「津軽弁で要約する」

## GitHub Pages で公開

1. GitHub で新しいリポジトリを作成し、`index.html` と `README.md` を push
2. Settings → Pages → Source: `Deploy from a branch` / Branch: `main` / `/ (root)` → Save
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開

## 注意

- スキャン画像だけのPDFはテキストが取れません（本文の貼り付け欄を使ってください）
- References 以降は自動でカットし、最大12万文字まで送信します
- AIの要約なので、内容の正確さは原論文で確認してください
