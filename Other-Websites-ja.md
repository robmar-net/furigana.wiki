[ホーム](https://github.com/robmar-net/furigana/wiki) · [English](https://github.com/robmar-net/furigana/wiki/Other-Websites-en) · [基本の使い方](https://github.com/robmar-net/furigana/wiki/Quick-Start-ja)

# ほかのブログやサイトで使う

まず、記事の HTML を入力できる画面か、HTML ブロックを一つ用意します。独自ドメインでも、本文をコピーして [furigana.html](https://github.com/robmar-net/furigana/releases/download/v0.1.0/furigana.html) に貼り付ければ作業できます。

## 一段落で試す

1. 元の本文を控えてから、次の例を「HTML・プレーンテキスト」で開き、「ふりがなを付ける」を押します。
2. 確認対象の「駅」が「えき」なら「そのまま」を押します。続いて「結果を見る」→「HTML をコピー」で下書きの HTML 入力欄に貼り付けます。
3. プレビューで「駅」の上に「えき」、「澪」の上に「みお」があるか確認します。下書きを保存して開き直します。

入力例

```html
<p><ruby>澪<rt>みお</rt></ruby>は駅へ。</p>
```

保存後の確認例

```html
<p><ruby>澪<rt>みお</rt></ruby>は<ruby class="furigana-auto">駅<rt>えき</rt></ruby>へ。</p>
```

## タグが変わったら

- タグがそのまま文字として見える場合は、HTML を入力できる画面かどうかを確認します。`ruby` や `rt` が保存時に消える場合は、サイトの管理者に対応状況を確認します。
- `furigana-auto` だけが消えても読みが表示されることはあります。その場合、後から「自動ルビを外す」で識別できません。控えを使って該当部分を手作業で戻します。

## サイト管理者の方へ

本文のルビだけならスクリプトは不要です。任意の[切り替えボタンのコード](https://github.com/robmar-net/furigana/blob/main/src/local/toggle.js)は、はてなブログの個別記事向けです。移植する場合は個別ページ、記事、本文の判定をサイトに合わせ、本文が一つに定まる場合だけ動かしてください。手動ルビ、リンク、一覧ページが変わらないことも確認します。

[利用条件と謝辞](https://github.com/robmar-net/furigana/wiki/Credits) · [従来の配信版を移植する場合](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-ja.md#port)
