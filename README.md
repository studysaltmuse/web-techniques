# Web工房ノート — HTML / CSS / JS テクニック集

Museの工房で実際に使っているHTML/CSS/JavaScriptテクニック集。検索・カテゴリ絞り込み・コードコピー・ライブプレビュー対応。

- 公開ページ: https://studysaltmuse.github.io/web-techniques/
- 工房ハブ: https://studysaltmuse.github.io/
- 姉妹ノート: [HTML/CSS/JS](https://studysaltmuse.github.io/web-techniques/) / [Hono×Deno](https://studysaltmuse.github.io/hono-deno-notes/) / [bloxd.io](https://studysaltmuse.github.io/bloxd-notes/)

## 運用（工房ループ向け）

正本は工房内の `TECHNIQUES_WEB.md`。このページのデータ部分は
`tools/build_techniques.py` が正本から自動生成する（引数なしで3ノート全部、`web-techniques` 指定でこのページだけ）。
新しいテクニックは正本に追記 → ビルド → このリポジトリの index.html を更新、の順。
工房ループで定期的に3ノートを順番に改善する。

index.html 1ファイル完結・外部依存なし。
