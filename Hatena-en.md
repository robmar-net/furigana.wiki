> **This guide covers the [hosted edition (Legacy)](https://github.com/robmar-net/furigana/wiki/Legacy).** If you downloaded the HTML file, use [the single-file Hatena guide](https://github.com/robmar-net/furigana/wiki/Hatena-local-en).

[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/Hatena-ja)

# Add furigana to a Hatena blog

A button above the article lets readers show or hide furigana. The original post stays as written. This guide covers the hosted edition on the `legacy` branch. Set up the footer once per reader version. For each new or revised post, repeat steps 2 and 3, then check the result in step 5.

![The button and the original text](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-off.png)

![With readings enabled, きじ appears above 記事](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-1120-on.png)

Local preview of [博物館](https://robmar.hatenablog.com/entry/2026/11/28/122135). With readings on, look for きじ above 記事. The example uses automatic readings without editorial review.

[Phone preview without readings](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-off.png) · [With readings](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/museum-390-on.png)

## 1. Set up the editor

You need permission to edit the blog design, an HTTPS folder for public files, Git, npm and Node.js 22.13+ in the 22 series or 24+. Run these commands in a terminal.

```sh
git clone --branch legacy https://github.com/robmar-net/furigana.git
cd furigana
npm ci
```

Create `site.local.json` next to `package.json`. Replace the example address with your blog’s HTTPS address. Leave off the trailing slash and article path.

```json
{"site":"hatena","origin":"https://your-blog.hatenablog.com"}
```

## 2. Prepare one post

Use a separate project folder per blog. If upgrading from the earlier editor, privately back up the old folder and prepare each post again. Earlier approvals cannot show which changes you reviewed.

In the project folder run `npm start`. Open the printed local URL and choose **English**. Keep the terminal open.

- Paste the public URL of one post. Choose **Load article**, check the text and choose **I can share this article** only if you may share it.
- Manual ruby contributes only its base text as context. Choose **Download request**. Attach that TXT to your AI chat and paste the prompt from **Copy prompt**.
- Choose **I have the reply**. Load the reply or paste its JSON. All proposals start pending. Use a suggestion, keep the original, omit it or type hiragana. The batch button accepts only the indicated number of remaining AI readings. Check the separate warnings even when the reply is empty. Choose **Save corrections** once no decisions remain.

Move only the new `furigana-…-corrections.json` into `corrections/`. Keep one approval per post, including earlier posts. Move superseded versions to a separate backup folder. [Editor screenshots](https://github.com/robmar-net/furigana/blob/legacy/docs/guide-en.md)

## 3. Upload the reader files

In a second terminal in the same folder run `npm run build -- --base-url https://static.example.org/furigana/` with your own public directory URL. Include the final slash. Keep the printed tag. Back up existing files. Upload **only the contents of `dist/`** to your HTTPS folder (for example `https://static.example.org/furigana/`) in this order.

1. `maps/` and `LICENSE` — keep older maps available.
2. `reader.<hash>.js` — keep the old script available during the change.
3. `index.json` last.

Keep `workspace/` and `corrections/` private. If the files are on another domain, configure CORS to allow your blog to load the script and all JSON files. Check that `reader.<hash>.js`, `index.json` and one map open directly without login or redirects. [Hosting details](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-en.md)

## 4. Add one line to Hatena

On a computer select your blog and open **デザイン → カスタマイズ → フッタ**. Look for the wrench, then **フッタ** just below **サイドバー** in the left panel. Copy the existing footer HTML to a safe place. Paste the full tag printed in step 3. Replace any previous Furigana tag. Keep `integrity`, `crossorigin` and `referrerpolicy` intact. Only a reader update needs a new tag if the directory URL stays the same. The browser checks the script bytes. The index is unsigned. [See the controls in Hatena’s screenshot](https://cdn-ak.f.st-hatena.com/images/fotolife/h/hatenablog/20260629/20260629172233.png)

In the [standard design editor](https://help.hatenablog.com/entry/blogparts), **変更を保存する** applies the changes. If your plan offers [design drafts](https://help.hatenablog.com/entry/design-staging), use **保存する → プレビュー** and review all pending changes before choosing **変更を公開する**.

## 5. Check the public article

Use the public post URL for this check. The design preview may use a different address or layout. Open the post on a computer and a phone. Choose **ふりがなを表示**, then **ふりがなを隠す**. The added readings should disappear and any original ruby should remain. Check that an unprepared post, the home page and the archive have no button.

**Missing on phones?** Responsive mode shares the desktop footer. For a separate phone layout, Hatena Pro offers **スマートフォン → フッタ → カスタムHTML → フッタ**. Add the same line there once if needed. [Mobile settings](https://help.hatenablog.com/entry/design/smartphone)

**No button?** Check the public post URL, script URL, matching integrity value, index and CORS. If the article changed, prepare it again. **To switch off**, remove only the added line from each affected footer and publish the design again.

[Hatena footer help](https://help.hatenablog.com/entry/blogparts) · [Furigana](https://github.com/robmar-net/furigana) · [MIT](https://github.com/robmar-net/furigana/blob/legacy/LICENSE) · robmar / Robert Maron
