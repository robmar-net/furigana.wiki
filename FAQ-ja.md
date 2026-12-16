[ホーム](https://github.com/robmar-net/furigana/wiki) · [English](https://github.com/robmar-net/furigana/wiki/FAQ-en)

# よくある質問

**[オンラインで試す](https://robmar-net.github.io/furigana/)** · **[furigana.html をダウンロード](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html)** (約 89 MB) · [SHA256SUMS](https://github.com/robmar-net/furigana/releases/latest/download/SHA256SUMS)

**未公開の原稿や機密情報を扱うときは、ダウンロードしたファイルの SHA-256 を確認してから開いてください。** 公開済みの文章や例文なら、オンラインで試せます。どちらも本文はブラウザー内で処理します。GitHub に伝わるのはページへのアクセスだけで、貼り付けた本文は送られません。オンライン版は次に開くまでに予告なく変わることがあります。オフラインで開けるのは保存したファイルだけです。

## SHA-256

同じリリースの `furigana.html` と `SHA256SUMS` を同じフォルダーに保存します。macOS ではそのフォルダーで `shasum -a 256 -c SHA256SUMS`、Linux では `sha256sum -c SHA256SUMS` を実行し、`furigana.html: OK` を確認してください。Windows では PowerShell で `(Get-FileHash .\furigana.html -Algorithm SHA256).Hash` を実行し、`SHA256SUMS` の先頭の 64 桁と照合します。大文字と小文字は区別しません。一致しない場合は開かず、同じ版の両ファイルを取り直してください。

## どのブラウザーで使えますか

ダウンロード版はパソコンの Chrome と Playwright WebKit でオフライン動作を確認しました。Pages ではパソコンの Chrome とモバイル環境のエミュレーション（WebKit の iPhone 13、Chromium の Pixel 5）で、例文の処理、原稿の入力、はてなブログの公開記事の取得、結果のコピーを試しました。iPhone 17 シミュレーターの Safari ではページが開くところまで確認しました。スマートフォンの実機は未確認です。

## なぜ約 89 MB もありますか

IPADIC で読みを付け、UniDic でも確かめます。辞書と解析用のプログラムをファイルに含めたため、ダウンロード後はオフラインで使えます。

## 読みが違うときは

同じ日本橋でも、東京は「にほんばし」、大阪は「にっぽんばし」です。人名、地名、数の読みは辞書が一致しても確認してください。プレビューでその語だけ選び、送り仮名までひらがなで入力するか、その箇所のルビを外します。[画面で見る](https://github.com/robmar-net/furigana/wiki/Quick-Start-ja)

三田駅のような地名では、東京なら「みた」、兵庫なら「さんだ」を候補から選びます。場所の自動判定はしません。候補が出なければ読みを手で確かめてください。

## 確認の件数はどう変わりましたか

独自の短文 18 例で、あらかじめ読みを指定した 31 か所のうち、最初の読みが正しかったのは両版とも 27 か所でした。残る 4 か所はすべて確認対象になりました。漢語の長音表記だけが異なる場合の確認を一部減らし、地名の確認を増やした結果、全文の未確認項目は v0.1.1 の 19 件から 12 件になりました。AI なしでも修正案が空の回答でも同じ結果です。小さな検証用の例で、実際の記事によって結果は変わります。

## 公開 URL から記事全体を取り込めますか

Pages での初回テスト（2026 年 12 月 16 日、v0.2.1）では、「公開 URL」で[はてなブログの公開記事](https://robmar.hatenablog.com/entry/2026/12/04/124330)から、文字だけの段落を 20 件取得できました。このブログは別のオリジンからの取得を許可していました。取得できない場合や全文を扱う場合は、元の編集画面から本文を貼り付けてください。

対応するはてなブログの公開記事から、リンクなどを含まない段落を一つ選べます。取得できない場合や記事全体を扱う場合は、[元の編集画面](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja)から本文をコピーしてください。下書きの URL は使いません。

## 保存したらルビが変わりました

保存前の原文に戻し、[短い例](https://github.com/robmar-net/furigana/wiki/Other-Websites-ja)で再度お試しください。保存後に編集画面を開き直し、`ruby`、`rt`、`furigana-auto` を確認します。印が消えたルビは保護されるので、自動では外せません。タグが消える場合は原文を保管し、サイトの HTML 設定を確認してください。

## AI に原稿が送られますか

自動送信はありません。[依頼ファイル](https://github.com/robmar-net/furigana/wiki/AI-Review-ja)には本文も含まれます。共有できない原稿ならこの手順は省いてください。

**AI に渡す前に**　旧版では、はてな記法の `>|` と `|<` で囲んだ内容が依頼用 TXT に含まれることがあります。旧版で作った依頼は共有せず、v0.1.1 以降で原文を開き、記法を選んで作り直してください。

[従来の配信版](https://github.com/robmar-net/furigana/wiki/Legacy) · [使用したツールと辞書](https://github.com/robmar-net/furigana/wiki/Credits)
