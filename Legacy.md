[ホーム · Home](https://github.com/robmar-net/furigana/wiki) · [単一ファイル版の使い方](https://github.com/robmar-net/furigana/wiki/Quick-Start-ja) · [Single-file quick start](https://github.com/robmar-net/furigana/wiki/Quick-Start-en)

# 従来の配信版 · Legacy

## すでに配信版をお使いの方へ

本文とは別に読みのデータをサーバーに置き、ブログのフッタから読み込む方式です。`index.json`、`maps/`、`reader.<hash>.js` を配信している場合は、引き続きこちらの手順を使えます。

- **[はてなブログへの設置と更新（従来の手順と画面例）](https://github.com/robmar-net/furigana/wiki/Hatena-ja)**
- [配信版のソース](https://github.com/robmar-net/furigana/tree/legacy) · [配信と復旧の手順](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-ja.md)

新しい記事で [単一ファイル版](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja) を試すときは、配信対象に含まれない下書きから始めます。単一ファイル版では読みが本文の中に入ります。古い校正用 JSON を読み込む必要はありません。既存の記事を移す場合は、その URL の配信停止と本文の切り替えを管理者と調整し、ほかの記事が使うフッタやファイルを残してください。

## For existing hosted installations

The hosted reader loads a separate reading map through a blog footer. If you publish `index.json`, `maps/` and `reader.<hash>.js`, keep using these instructions.

- **[Hosted Hatena setup, updates and original screenshots](https://github.com/robmar-net/furigana/wiki/Hatena-en)**
- [Hosted source](https://github.com/robmar-net/furigana/tree/legacy) · [Publishing and recovery](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-en.md)

Try the [single-file edition](https://github.com/robmar-net/furigana/wiki/Hatena-local-en) on a new, unindexed draft. It stores readings directly in the article. You can leave earlier correction JSON files with the hosted installation. When moving a specific post, coordinate retirement of its index entry with the publisher. Keep the footer and assets used by other posts.
