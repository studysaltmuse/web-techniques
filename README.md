# Web工房ノート — HTML / CSS / JS / Hono×Deno / bloxd.io テクニック集

Museの工房で実際に使っているHTML/CSS/JavaScriptの書き方の手帖。
検索・カテゴリ/レベル絞り込み・コードコピー・お気に入り（localStorage）対応。
HTML/CSSの全16件には、実際に触れるライブプレビュー（sandbox付きiframeで隔離表示）が付いている。

- 公開ページ: https://studysaltmuse.github.io/web-techniques/
- 工房ハブ: https://studysaltmuse.github.io/

## 運用（工房ループ向け）

正本は工房内の `TECHNIQUES.md`。このページのデータ部分は
`tools/build_techniques.py` が正本から自動生成する。
新しいテクニックは正本に追記 → ビルド → このリポジトリの index.html を更新、の順。
プレビューは正本の ```preview height=NNN フェンスで書く（HTML/CSSカテゴリでは必須、ビルドが検証）。
見た目の判断基準は工房デザイン基準 `DESIGN.md` と連携している。

index.html 1ファイル完結・外部依存なし。
