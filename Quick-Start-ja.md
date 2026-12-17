[ホーム](https://github.com/robmar-net/furigana/wiki) · [English](https://github.com/robmar-net/furigana/wiki/Quick-Start-en)

# はじめに　同じ「日本橋」に二通りの読みを付ける

**[オンラインで試す](https://robmar-net.github.io/furigana/)** · **[furigana.html をダウンロード](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html)** (約 89 MB) · [SHA256SUMS](https://github.com/robmar-net/furigana/releases/latest/download/SHA256SUMS)

**未公開の原稿や機密情報を扱うときは、ダウンロードしたファイルの SHA-256 を確認してから開いてください。** 公開済みの文章や例文なら、オンラインで試せます。どちらも本文はブラウザー内で処理します。GitHub に伝わるのはページへのアクセスだけで、貼り付けた本文は送られません。オンライン版は次に開くまでに予告なく変わることがあります。オフラインで開けるのは保存したファイルだけです。

[SHA-256 の確認方法](https://github.com/robmar-net/furigana/wiki/FAQ-ja#sha-256)

以下の例では AI を使いません。

## 1. 例文を貼り付ける

次の一行を「記事の本文」に貼り付け、編集形式を「HTML・プレーンテキスト」にして「ふりがなを付ける」を押します。

```text
東京の日本橋。大阪の日本橋。
```

![記事の本文に二つの地名を入れ、左下の「ふりがなを付ける」を押す画面](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-start-ja.png)

## 2. 大阪の読みだけを直す

初めはどちらにも「にほんばし」と付きます。辞書の読みが一致しても、地名は文脈によって変わります。

**キーボードで操作する場合**　確認画面が開いたら **Tab** キーを押し、「未確認の項目へ移動」で **Enter** キーを押します。一覧で選んだ箇所にプレビュー内で枠が付きます。**Tab** キーで候補に進み、読みの入力欄からは **Shift+Tab** キーで候補に戻れます。スクリーンリーダー用の説明には、前後の文、読み、確認が必要な理由が含まれます。

- 一つ目は東京です。「にほんばし」でよいので「そのまま」を押します。
- 二つ目は大阪です。候補の **にっぽんばし** を押します。選んだ箇所だけが変わります。別の読みなら「読み（ひらがな）」に入力し、「読みを保存」を押します。

![二つの日本橋が確認対象になり、東京のほうが選ばれている](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-review-ja.png)

![幅の狭い画面で、大阪の日本橋の読みを選ぶ前の状態。二つの候補が並ぶ](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-mobile-ja.png)

ほかの語もプレビューで選べます。「この読みを外す」はその箇所だけに効きます。見落とされた語は「範囲を指定して追加」で語全体を選び、送り仮名を含めて読みを入力します。外した語も次の読み込みでは再び候補になることがあります。

## 3. 結果を確かめる

未確認の項目がなくなったら「結果を見る」を押します。東京に `<rt>にほんばし</rt>`、大阪に `<rt>にっぽんばし</rt>` があれば成功です。「HTML をコピー」で元の編集画面に戻せます。コピーできない場合は選択された結果を手動でコピーします。

![二通りの読みを含む記事本文の HTML と「結果を TXT で保存」「HTML をコピー」](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-result-ja.png)

**途中で休むときは**、読みの確認画面で「確認ファイルを保存」を押します。同じ版の「確認ファイルを開く」で `furigana-private-review.json` を選ぶと再開できます。v0.3.0 で保存した確認ファイルは [v0.3.0 のエディター](https://github.com/robmar-net/furigana/releases/tag/v0.3.0) で開いてください。確認ファイルには原稿全体が暗号化されずに入っています。手元で保管し、AI に渡すのは任意の依頼用 TXT だけにしてください。

「元の本文を見る」からは `original.txt` を、「結果を TXT で保存」からはルビ付きの `furigana.txt` を保存できます。UTF-8 の原稿を「ファイルを開く」で読み込んだ場合、元の改行コードを保つには本文欄を編集せず、確認画面で読みだけを直して結果を TXT で保存します。

次は [はてなブログの下書きで試す](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja) · [ほかのサイトで使う](https://github.com/robmar-net/furigana/wiki/Other-Websites-ja) · [AI に相談する場合](https://github.com/robmar-net/furigana/wiki/AI-Review-ja)
