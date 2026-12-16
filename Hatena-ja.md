> **[配信版（Legacy）](https://github.com/robmar-net/furigana/wiki/Legacy) の手順です。** ダウンロードした HTML を使う方は [単一ファイル版のはてなブログ手順](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja) をご覧ください。

[ホーム](https://github.com/robmar-net/furigana/wiki)　·　[English](https://github.com/robmar-net/furigana/wiki/Hatena-en)

# はてなブログにふりがなを付ける

本文はそのままに、記事の冒頭にふりがなの表示を切り替えるボタンを置けます。ここでは `legacy` ブランチの配信版を扱います。フッタは初回とスクリプトを更新したときに設定します。記事を追加したり書き直したりしたら、手順 2 と 3 を繰り返し、手順 5 で表示を確かめます。

![表示前の本文と「ふりがなを表示」ボタン](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-off.png)

![表示後は「記事」の上に「きじ」と付きます](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-on.png)

[「博物館」](https://robmar.hatenablog.com/entry/2026/11/28/122135)を手元で表示した例です。ふりがなを表示すると「記事」の上に「きじ」と付きます。この例では自動で付けた読みをそのまま使っています。

[スマートフォンでの表示例（ふりがななし）](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-off.png) · [ふりがなあり](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-on.png)

## 1. 校正ツールを用意する

ブログのデザインを変更できる権限、ファイルを HTTPS で公開できる場所、Git、npm、Node.js（22 系なら 22.13 以上、または 24 以上）を用意します。ターミナルで次のコマンドを実行します。

```sh
git clone --branch legacy https://github.com/robmar-net/furigana.git
cd furigana
npm ci
```

`package.json` と同じ場所に `site.local.json` を作ります。下の URL をご自身のブログの URL に置き換えます。末尾のスラッシュや記事のパスは付けません。

```json
{"site":"hatena","origin":"https://your-blog.hatenablog.com"}
```

## 2. 記事を一つ選んで読みを確認する

ブログごとに作業フォルダーを分けます。旧版でどの提案を確認したかは判別できないため、以前のフォルダーを非公開で保管し、各記事を新たに校正してください。

プロジェクトのフォルダで `npm start` を実行し、表示された URL をブラウザーで開きます。ターミナルは開いたままにします。

- 公開済みの個別記事の URL を貼り付け、「記事を読み込む」を押します。本文を確かめ、AI に渡してよければ「共有できるので次へ」を押します。
- 手動ルビは親文字だけを文脈として使います。「依頼ファイルを保存」で入手した TXT を普段の AI チャットに添付し、「依頼文をコピー」を押して、同じチャットに依頼文を貼り付けます。
- 「回答を受け取ったら次へ」を押し、回答ファイルを開くか JSON を貼り付けます。初めはすべて未選択です。提案の採用、元のまま、非表示のいずれかを選ぶか、ひらがなで入力します。一括採用の対象は表示された件数の未選択の AI の読みだけです。回答が空でも注意事項を確認し、未確認が 0 件になったら「校正結果を保存」を押します。

ダウンロードしたファイルのうち、`furigana-…-corrections.json` だけを `corrections/` に移します。記事ごとに一つずつ残し、旧版は別の場所に保管します。[画面で見る校正の手順](https://github.com/robmar-net/furigana/blob/legacy/docs/guide-ja.md)

## 3. 公開用のファイルを置く

もう一つターミナルを開き、同じフォルダで `npm run build -- --base-url https://static.example.org/furigana/` の URL を配信先の URL に置き換えて実行します。末尾のスラッシュは残します。表示されたタグを控えます。公開先のファイルをバックアップしてから、`dist/` の中身だけを HTTPS の公開先（例 `https://static.example.org/furigana/`）に次の順でアップロードします。

1. `maps/` と `LICENSE`（以前の読みのファイルも残します）
2. `reader.<hash>.js`（切り替え中は以前のスクリプトも残します）
3. 最後に `index.json`

`workspace/` と `corrections/` は手元に保管します。別のドメインで配信するときは、ブログからスクリプトとすべての JSON を読み込めるように CORS を設定します。ログインや転送なしで各ファイルを開けることも確かめます。[配信の設定](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-ja.md)

## 4. はてなブログのフッタに一行追加する

パソコンの管理画面で対象のブログを選び、**デザイン → カスタマイズ → フッタ** を開きます。左のスパナのアイコンを選ぶと、「サイドバー」のすぐ下に「フッタ」があります。現在の HTML のコピーを保存してから、手順 3 で表示されたタグを丸ごと貼り付けます。以前のふりがな用タグは差し替えます。`integrity`、`crossorigin`、`referrerpolicy` は残してください。配信先が同じでマップだけの変更ならタグの変更は不要です。ブラウザーがスクリプトの内容を検証します。索引には署名がありません。[はてなの設定画面で位置を確認する](https://cdn-ak.f.st-hatena.com/images/fotolife/h/hatenablog/20260629/20260629172233.png)

[通常の設定](https://help.hatenablog.com/entry/blogparts)では「変更を保存する」で反映されます。[デザインの下書き機能](https://help.hatenablog.com/entry/design-staging)を利用できる場合は「保存する」→「プレビュー」でほかの変更も確認してから「変更を公開する」を押します。

## 5. 公開中の記事で試す

デザインのプレビューでは URL やレイアウトが異なる場合があります。パソコンとスマートフォンで、対象の記事の公開 URL を開いてください。「ふりがなを表示」を押し、次に「ふりがなを隠す」を押します。追加した読みだけが消え、もともとのルビは残ります。未設定の記事、トップページ、記事一覧にはボタンが出ないことも確かめます。

**スマートフォンだけ表示されないとき**　レスポンシブデザインではパソコンと同じフッタが使われます。スマートフォン専用のデザインを使う場合は、はてなブログ Pro の **スマートフォン → フッタ → カスタムHTML → フッタ** にも必要に応じて同じ一行を追加します。[スマートフォンの設定](https://help.hatenablog.com/entry/design/smartphone)

**ボタンが出ないとき**　記事とスクリプトの URL、`integrity` の値、`index.json`、CORS を確認します。本文を変更した場合は手順 2 からやり直します。元に戻すには、各フッタに追加した一行だけを削除し、デザインを再度公開します。

[はてなブログのヘルプ](https://help.hatenablog.com/entry/blogparts) · [ふりがな](https://github.com/robmar-net/furigana) · [MIT](https://github.com/robmar-net/furigana/blob/legacy/LICENSE) · robmar / Robert Maron
