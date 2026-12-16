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

In 18 short synthetic passages we labeled 31 readings before testing. Both versions initially got 27 right and flagged all four errors. With fewer prompts about long vowels in some Sino-Japanese words and more place checks, the total decisions across the passages fell from 19 in v0.1.1 to 12 in v0.2.0. Skipping AI and importing an empty reply gave the same results. This small sample cannot predict the workload for your posts.

## Can I import a whole post from a public URL?

In the first Pages test (v0.2.1, 16 December 2026), **Public URL** offered 20 plain paragraphs from [this public Hatena post](https://robmar.hatenablog.com/entry/2026/12/04/124330). The blog allowed the cross-origin request. If another blog blocks it or you need the full post, paste the original editing source.

You can select one plain paragraph without links or nested markup from a supported public Hatena Blog post. If it fails or you need the full post, copy the source from the [original editing tab](https://github.com/robmar-net/furigana/wiki/Hatena-local-en). Keep draft URLs private.

## What if my site changes the markup?

Restore your clean copy. Save a [short test paragraph](https://github.com/robmar-net/furigana/wiki/Other-Websites-en), reopen the source and look for `ruby`, `rt` and `furigana-auto`. If the class disappears, the editor protects the reading and cannot remove it automatically. If tags disappear, keep the original and check which HTML your site accepts.

## Does the editor send my draft to AI?

There is no automatic upload. The optional [request file](https://github.com/robmar-net/furigana/wiki/AI-Review-en) contains article text. Skip this step if you cannot share it.

**Before sharing with AI** — An older request TXT may include text between Hatena’s `>|` and `|<` markers. Reopen the original in v0.1.1 or later, select the notation format and create a fresh request. Check it before sharing.

[Legacy hosted edition](https://github.com/robmar-net/furigana/wiki/Legacy) · [Credits](https://github.com/robmar-net/furigana/wiki/Credits)
