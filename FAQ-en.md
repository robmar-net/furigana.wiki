[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/FAQ-ja)

# Frequently asked questions

**[Open online](https://robmar-net.github.io/furigana/)** · **[Download furigana.html](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html)** (about 89 MB) · [SHA256SUMS](https://github.com/robmar-net/furigana/releases/latest/download/SHA256SUMS)

**For non-public or confidential text, use the downloaded file and verify its SHA-256 before opening it.** For public text or a sample, you can open the online version. Both process the text in your browser. GitHub sees your visit but receives no pasted text. The online version can change between visits without notice. Only the downloaded file can be opened offline.

## SHA-256

Save `furigana.html` and `SHA256SUMS` from the same release in one folder. In that folder run `shasum -a 256 -c SHA256SUMS` on macOS or `sha256sum -c SHA256SUMS` on Linux. Look for `furigana.html: OK`. On Windows run `(Get-FileHash .\furigana.html -Algorithm SHA256).Hash` in PowerShell and compare all 64 digits with the first field of `SHA256SUMS`, ignoring case. If the check fails, leave the file closed and download both files from the same release again.

## Which browsers have been tested?

We opened the downloaded file offline in desktop Chrome and Playwright WebKit. On Pages we tried the sample, entered source, fetched a public Hatena post and copied the result in desktop Chrome and mobile browser simulations (iPhone 13 in WebKit and Pixel 5 in Chromium). We also checked that the page opened in Safari in an iPhone 17 simulator. Physical phones remain untested.

## Why is the file about 89 MB?

IPADIC supplies readings and UniDic provides a second check. Both dictionaries and the software that runs them are bundled so you can work offline.

## How do I correct a reading?

Tokyo’s 日本橋 is にほんばし. Osaka’s is にっぽんばし. Check names, places and numbers even when the dictionaries agree. Select the word in the preview and enter hiragana including the ending, or choose **Omit here**. [See the example](https://github.com/robmar-net/furigana/wiki/Quick-Start-en).

For 三田 station choose みた in Tokyo or さんだ in Hyogo. The editor offers alternatives and leaves the location to you. If lookup fails, check the reading manually.

## How much review should I expect?

Choose by meaning. In 辛い唐辛子, select からい. In 仕事が辛い, keep つらい. 人気 can mean ひとけ in 人気のない夜道 or にんき in 人気のある歌手. The editor asks about each occurrence when its dictionary lists several readings for a matching common noun or adjective. Check names and unmarked words too.

In those four examples v0.3.0 asked four times, covering both initial errors. In a separate sample of 20 labeled readings, 12 were correct. The new checks flagged six of the eight errors, up from three, while decisions across the full sentences rose from 5 to 13. Three newly flagged targets were already correct. The editor still missed 最中 (もなか for the sweet) and 方 (かた for a person). In the earlier set of 31 targets, 27 were correct and all four errors were flagged, with 13 decisions instead of 12. Skipping AI and importing an empty reply gave identical counts. These small synthetic examples measure review effort and missed errors, without predicting accuracy on your blog.

For reference, the 18 earlier passages (31 targets) required 19 decisions in v0.1.1 and 12 in v0.2.0.

## Pause and reopen a review

1. Keep the matching `furigana.html` and your original source. Pages can change between visits. Save any reading you are typing and apply any reply you want included. Choose **Save review file** on the review screen. There is no autosave.
2. Keep `furigana-private-review.json` private. It contains the full, unencrypted reviewed source, including hidden material, accepted reply rows and your decisions. It excludes unsaved fields and any separate draft you typed after going back. Only the optional `furigana-L1-…-en.txt` or `-ja.txt` request is intended for chat. Paste only the finished article back into your blog.
3. In the same version choose **Open review file** on the source screen. Confirm replacement only if you can discard the current draft and review. The editor checks the file locally and returns to the first pending item. In the same tab, **Resume previous review** still works without a file.
4. An incompatible or damaged file leaves the current work in place. Try a previous copy with the matching editor. Use only your own files. The checksum detects accidental changes and cannot establish authorship.

The review limit is 32 MB and 10,000 actions. A separate limit of 25 million work units accounts for repeated edits, proposal rows and text size. Long or complex reviews can reach it earlier. If saving fails, keep the tab open, preserve the original and finish the current review before closing. Use smaller sections next time. Source and AI reply limits remain 4 MB and 2 MB.

## Can I import a whole post from a public URL?

In the first Pages test (v0.2.1, 16 December 2026), **Public URL** offered 20 plain paragraphs from [this public Hatena post](https://robmar.hatenablog.com/entry/2026/12/04/124330). The blog allowed the cross-origin request. If another blog blocks it or you need the full post, paste the original editing source.

You can select one plain paragraph without links or nested markup from a supported public Hatena Blog post. If it fails or you need the full post, copy the source from the [original editing tab](https://github.com/robmar-net/furigana/wiki/Hatena-local-en). Keep draft URLs private.

## What if my site changes the markup?

Restore your clean copy. Save a [short test paragraph](https://github.com/robmar-net/furigana/wiki/Other-Websites-en), reopen the source and look for `ruby`, `rt` and `furigana-auto`. If the class disappears, the editor protects the reading and cannot remove it automatically. If tags disappear, keep the original and check which HTML your site accepts.

## Does the editor send my draft to AI?

There is no automatic upload. The optional [request file](https://github.com/robmar-net/furigana/wiki/AI-Review-en) contains article text. Skip this step if you cannot share it.

**Before sharing with AI** — An older request TXT may include text between Hatena’s `>|` and `|<` markers. Reopen the original in v0.1.1 or later, select the notation format and create a fresh request. Check it before sharing.

[Legacy hosted edition](https://github.com/robmar-net/furigana/wiki/Legacy) · [Credits](https://github.com/robmar-net/furigana/wiki/Credits)
