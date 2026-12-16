[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/FAQ-ja) · [Download furigana.html](https://github.com/robmar-net/furigana/releases/download/v0.2.0/furigana.html)

# Frequently asked questions

## Which browsers have been tested?

We opened the downloaded file and saved the result in desktop Chrome and Playwright WebKit. Safari itself and physical phones remain untested. Start with **Try a sample**.

## Why is the file about 89 MB?

IPADIC supplies readings and UniDic provides a second check. Both dictionaries and the software that runs them are bundled so you can work offline.

## How do I correct a reading?

Tokyo’s 日本橋 is にほんばし. Osaka’s is にっぽんばし. Check names, places and numbers even when the dictionaries agree. Select the word in the preview and enter hiragana including the ending, or choose **Omit here**. [See the example](https://github.com/robmar-net/furigana/wiki/Quick-Start-en).

For 三田 station choose みた in Tokyo or さんだ in Hyogo. The editor offers alternatives and leaves the location to you. If lookup fails, check the reading manually.

## How much review should I expect?

In 18 short synthetic passages we labeled 31 readings before testing. Both versions initially got 27 right and flagged all four errors. With fewer prompts about long vowels in some Sino-Japanese words and more place checks, the total decisions across the passages fell from 19 in v0.1.1 to 12 in v0.2.0. Skipping AI and importing an empty reply gave the same results. This small sample cannot predict the workload for your posts.

## Can I import a whole post from a public URL?

You can select one plain paragraph without links or nested markup from a supported public Hatena Blog post. If it fails or you need the full post, copy the source from the [original editing tab](https://github.com/robmar-net/furigana/wiki/Hatena-local-en). Keep draft URLs private.

## What if my site changes the markup?

Restore your clean copy. Save a [short test paragraph](https://github.com/robmar-net/furigana/wiki/Other-Websites-en), reopen the source and look for `ruby`, `rt` and `furigana-auto`. If the class disappears, the editor protects the reading and cannot remove it automatically. If tags disappear, keep the original and check which HTML your site accepts.

## Does the editor send my draft to AI?

There is no automatic upload. The optional [request file](https://github.com/robmar-net/furigana/wiki/AI-Review-en) contains article text. Skip this step if you cannot share it.

**Before sharing with AI** — An older request TXT may include text between Hatena’s `>|` and `|<` markers. Reopen the original in v0.1.1 or later, select the notation format and create a fresh request. Check it before sharing.

[Legacy hosted edition](https://github.com/robmar-net/furigana/wiki/Legacy) · [Credits](https://github.com/robmar-net/furigana/wiki/Credits)
