[ホーム](https://github.com/robmar-net/furigana/wiki) · [English](https://github.com/robmar-net/furigana/wiki/FAQ-en) · [furigana.html をダウンロード](https://github.com/robmar-net/furigana/releases/download/v0.1.1/furigana.html)

# よくある質問

## どのブラウザーで使えますか

パソコンの Chrome とテスト用の Playwright WebKit で、ファイルを開いて結果を保存するところまで確認しました。Safari 本体やスマートフォンの実機は未確認です。まず「例文を試す」でお試しください。

## なぜ約 89 MB もありますか

IPADIC で読みを付け、UniDic でも確かめます。辞書と解析用のプログラムをファイルに含めたため、ダウンロード後はオフラインで使えます。

## 読みが違うときは

同じ日本橋でも、東京は「にほんばし」、大阪は「にっぽんばし」です。人名、地名、数の読みは辞書が一致しても確認してください。プレビューでその語だけ選び、送り仮名までひらがなで入力するか、その箇所のルビを外します。[画面で見る](https://github.com/robmar-net/furigana/wiki/Quick-Start-ja)

## 公開 URL から記事全体を取り込めますか

対応するはてなブログの公開記事から、リンクなどを含まない段落を一つ選べます。取得できない場合や記事全体を扱う場合は、[元の編集画面](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja)から本文をコピーしてください。下書きの URL は使いません。

## 保存したらルビが変わりました

保存前の原文に戻し、[短い例](https://github.com/robmar-net/furigana/wiki/Other-Websites-ja)で再度お試しください。保存後に編集画面を開き直し、`ruby`、`rt`、`furigana-auto` を確認します。印が消えたルビは保護されるので、自動では外せません。タグが消える場合は原文を保管し、サイトの HTML 設定を確認してください。

## AI に原稿が送られますか

自動送信はありません。[依頼ファイル](https://github.com/robmar-net/furigana/wiki/AI-Review-ja)には本文も含まれます。共有できない原稿ならこの手順は省いてください。

**AI に渡す前に**　旧版では、はてな記法の `>|` と `|<` で囲んだ内容が依頼用 TXT に含まれることがあります。旧版で作った依頼は共有せず、v0.1.1 以降で原文を開き、記法を選んで作り直してください。

[従来の配信版](https://github.com/robmar-net/furigana/wiki/Legacy) · [使用したツールと辞書](https://github.com/robmar-net/furigana/wiki/Credits)
