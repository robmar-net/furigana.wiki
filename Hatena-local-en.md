[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/Hatena-local-ja) · [Illustrated quick start](https://github.com/robmar-net/furigana/wiki/Quick-Start-en)

# Add furigana to a Hatena Blog post

**[Open online](https://robmar-net.github.io/furigana/)** · **[Download furigana.html](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html)** (about 89 MB) · [SHA256SUMS](https://github.com/robmar-net/furigana/releases/latest/download/SHA256SUMS)

**For non-public or confidential text, use the downloaded file and verify its SHA-256 before opening it.** For public text or a sample, you can open the online version. Both process the text in your browser. GitHub sees your visit but receives no pasted text. The online version can change between visits without notice. Only the downloaded file can be opened offline.

[How to verify SHA-256](https://github.com/robmar-net/furigana/wiki/FAQ-en#sha-256)

Choose **English**. Try one paragraph in a disposable draft first. Ordinary ruby displays without any design changes.

## 1. Copy your source

Save a separate copy of the latest draft. **Use the same tab to copy the source and paste the result.**

| Hatena editing mode | Where to copy and paste | Format in Furigana |
| --- | --- | --- |
| 見たまま (visual) | **HTML編集** | HTML or plain text |
| Markdown or はてな記法 | **編集** | Markdown or Hatena notation |
| Dedicated HTML mode, if in use | HTML source field | HTML or plain text |

Switching to the visual tab can rewrite tags. In Markdown or Hatena notation, check lines with links and special syntax as the tool may skip them. [Hatena’s editor tabs](https://help.hatenablog.com/entry/editor/textarea) · [Editing modes](https://help.hatenablog.com/entry/editing-mode)

In **Markdown or Hatena notation**, the editor preserves a recognized Fotolife tag such as `[f:id:sample:20260101000000j:plain]` and checks ordinary text on either side. It leaves unsupported markup alone. Check the original line numbers shown for skipped lines. Some lines have no excerpt to avoid revealing protected text. Compare them with your source before publishing.

## 2. Check the readings

Paste your source and choose **Add furigana**. Read the context for each item in the review queue. Choose **Keep current**, **Save reading** or **Omit here**. This is also where you can [ask an AI chat for suggestions](https://github.com/robmar-net/furigana/wiki/AI-Review-en). Once no decisions remain, choose **View result**.

Choose by meaning. In 辛い唐辛子, select からい. In 仕事が辛い, keep つらい. 人気 can mean ひとけ in 人気のない夜道 or にんき in 人気のある歌手. The editor asks about each occurrence when its dictionary lists several readings for a matching common noun or adjective. Check names and unmarked words too.

**Taking a break?** On the review screen choose **Save review file**. Reopen `furigana-private-review.json` with **Open review file** in the same editor version. It contains the full, unencrypted source. Keep it private. Only the optional request TXT is intended for a chat.

## 3. Replace the same passage

Choose **Copy HTML** and replace only the range you copied in step 1. The tool previews readings. It preserves original code, including scripts, in the output, so use only source you trust.

**Preview in Hatena, save the draft and reopen it.** Check where the readings appear, along with handwritten ruby, links, images, embeds and line breaks. Look for `ruby`, `rt` and `class="furigana-auto"` in the saved source. If anything unexpected changed, restore that passage from your backup before publishing.

### Starting from a public post

In the first Pages test (v0.2.1, 16 December 2026), **Public URL** offered 20 plain paragraphs from [this public Hatena post](https://robmar.hatenablog.com/entry/2026/12/04/124330). The blog allowed the cross-origin request. If another blog blocks it or you need the full post, paste the original editing source.

For a supported Hatena entry, choose **Public URL**, enter the address and choose **Get paragraphs**. This contacts the public blog without signing in. Select one plain paragraph and choose **Use passage**. You can also select a paragraph from a saved public page.

**The result covers only the contents of that paragraph.** Keep its surrounding tags. Use step 1 for drafts, full posts, custom domains or a blocked request. Split long articles at paragraph boundaries if the input exceeds 4 MB or the selected text exceeds 100,000 characters.

## Correct or remove readings later

Start again from the **current** source in step 1.

- Choose **Edit existing** to correct one marked reading without generating new candidates.
- Choose **Remove generated** and check the result. `<ruby class="furigana-auto">駅<rt>えき</rt></ruby>` returns to 駅. Handwritten `<ruby>澪<rt>みお</rt></ruby>` stays intact.

If the site changed the class or structure, the tool leaves unrecognized ruby alone. Compare with your backup and restore just the affected part to preserve later edits. Repeat step 3.

## Only if readers need a switch

1. Expand **Optional reader switch** and choose **Copy footer code**. Keep it separate from the article.
2. Open **デザイン → カスタマイズ → フッタ**. Back up the current HTML and add the code once. In the [standard design editor](https://help.hatenablog.com/entry/blogparts), **変更を保存する** applies the changes. If your plan offers [design drafts](https://help.hatenablog.com/entry/design-staging), use **保存する → プレビュー** and review all pending changes before choosing **変更を公開する**.
3. Check an individual entry and a list on desktop and phone. Only the prepared entry should have a button. It hides only generated readings. The button may be absent from a draft preview. Check [separate smartphone design settings](https://help.hatenablog.com/entry/design/smartphone) if applicable. To undo, remove just the added code. The readings remain in the post.

A URL still indexed by the [hosted edition](https://github.com/robmar-net/furigana/wiki/Legacy) can have a stale control. Test an unindexed copy first and coordinate the switch with the publisher so that other hosted posts keep working.
