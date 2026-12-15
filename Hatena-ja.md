[ホーム](https://github.com/robmar-net/furigana/wiki)　·　[English](https://github.com/robmar-net/furigana/wiki/Hatena-en)

# はてなブログにふりがなを付ける

本文はそのままに、記事の冒頭にふりがなの表示を切り替えるボタンを置けます。フッタの設定は初回だけです。記事を追加したり書き直したりしたら、手順 2 と 3 を繰り返し、手順 5 で表示を確かめます。

![表示前の本文と「ふりがなを表示」ボタン](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-off.png)

![表示後は「記事」の上に「きじ」と付きます](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-on.png)

[「博物館」](https://robmar.hatenablog.com/entry/2026/11/28/122135)を手元で表示した例です。ふりがなを表示すると「記事」の上に「きじ」と付きます。この例では自動で付けた読みをそのまま使っています。

[スマートフォンでの表示例（ふりがななし）](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-off.png) · [ふりがなあり](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-on.png)

## 1. 校正ツールを用意する

ブログのデザインを変更できる権限、ファイルを HTTPS で公開できる場所、Git、npm、Node.js（22 系なら 22.13 以上、または 24 以上）を用意します。ターミナルで次のコマンドを実行します。

```sh
git clone https://github.com/robmar-net/furigana.git
cd furigana
npm ci
```

`package.json` と同じ場所に `site.local.json` を作ります。下の URL をご自身のブログの URL に置き換えます。末尾のスラッシュや記事のパスは付けません。

```json
{"site":"hatena","origin":"https://your-blog.hatenablog.com"}
```

## 2. 記事を一つ選んで読みを確認する

> **従来版をお使いの方へ**　保存前に「ほかの修正案を見る」を開いてください。要確認の件数が 0 件でも、未確認の提案が選択済みのことがあります。すべての選択内容を確認してから「校正結果を保存」を押してください。

プロジェクトのフォルダで `npm start` を実行し、表示された URL をブラウザーで開きます。ターミナルは開いたままにします。

- 公開済みの個別記事の URL を貼り付け、「記事を読み込む」を押します。本文を確かめ、AI に渡してよければ「共有できるので次へ」を押します。
- 「依頼ファイルを保存」で入手した TXT を普段の AI チャットに添付し、「依頼文をコピー」を押して、同じチャットに依頼文を貼り付けます。
- 「回答を受け取ったら次へ」を押し、回答ファイルを開くか JSON を貼り付けます。要確認の箇所や固有名詞の読みを確かめ、修正がなくても「校正結果を保存」を押します。

ダウンロードしたファイルのうち、`furigana-…-corrections.json` だけを `corrections/` に移します。記事ごとに一つずつ残し、旧版は別の場所に保管します。[画面で見る校正の手順](https://github.com/robmar-net/furigana/blob/main/docs/guide-ja.md)

## 3. 公開用のファイルを置く

もう一つターミナルを開き、同じフォルダで `npm run build` を実行します。公開先のファイルをバックアップしてから、`dist/` の中身だけを HTTPS の公開先（例 `https://static.example.org/furigana/`）に次の順でアップロードします。

1. `maps/` と `LICENSE`（以前の読みのファイルも残します）
2. `reader.js`
3. 最後に `index.json`

`workspace/` と `corrections/` は手元に保管します。別のドメインで配信するときは、ブログからスクリプトとすべての JSON を読み込めるように CORS を設定します。ログインや転送なしで各ファイルを開けることも確かめます。[配信の設定](https://github.com/robmar-net/furigana/blob/main/docs/runbook-ja.md)

## 4. はてなブログのフッタに一行追加する

パソコンの管理画面で対象のブログを選び、**デザイン → カスタマイズ → フッタ** を開きます。左のスパナのアイコンを選ぶと、「サイドバー」のすぐ下に「フッタ」があります。現在の HTML のコピーを保存してから、末尾に次の一行を一度だけ追加します。URL は手順 3 で公開したスクリプトの URL に置き換えます。[はてなの設定画面で位置を確認する](https://cdn-ak.f.st-hatena.com/images/fotolife/h/hatenablog/20260629/20260629172233.png)

```html
<script type="module" crossorigin="anonymous" src="https://static.example.org/furigana/reader.js"></script>
```

画面右上の「保存する」で下書きを保存し、「プレビュー」でレイアウトを確認します。ほかの変更も一緒に公開されるので、内容を確かめてから「変更を公開する」を押します。[保存と公開の違い](https://help.hatenablog.com/entry/design-staging)

## 5. 公開中の記事で試す

デザインのプレビューでは URL やレイアウトが異なる場合があります。パソコンとスマートフォンで、対象の記事の公開 URL を開いてください。「ふりがなを表示」を押し、次に「ふりがなを隠す」を押します。追加した読みだけが消え、もともとのルビは残ります。未設定の記事、トップページ、記事一覧にはボタンが出ないことも確かめます。

**スマートフォンだけ表示されないとき**　レスポンシブデザインではパソコンと同じフッタが使われます。スマートフォン専用のデザインを使う場合は、はてなブログ Pro の **スマートフォン → フッタ → カスタムHTML → フッタ** にも必要に応じて同じ一行を追加します。[スマートフォンの設定](https://help.hatenablog.com/entry/design/smartphone)

**ボタンが出ないとき**　記事とスクリプトの URL、`index.json`、CORS を確認します。本文を変更した場合は手順 2 からやり直します。元に戻すには、各フッタに追加した一行だけを削除し、デザインを再度公開します。

[はてなブログのヘルプ](https://help.hatenablog.com/entry/blogparts) · [ふりがな](https://github.com/robmar-net/furigana) · [MIT](https://github.com/robmar-net/furigana/blob/main/LICENSE) · robmar / Robert Maron
