[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/Quick-Start-ja)

# Give 日本橋 two different readings

**[Open online](https://robmar-net.github.io/furigana/)** · **[Download furigana.html](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html)** (about 89 MB) · [SHA256SUMS](https://github.com/robmar-net/furigana/releases/latest/download/SHA256SUMS)

**For non-public or confidential text, use the downloaded file and verify its SHA-256 before opening it.** For public text or a sample, you can open the online version. Both process the text in your browser. GitHub sees your visit but receives no pasted text. The online version can change between visits without notice. Only the downloaded file can be opened offline.

[How to verify SHA-256](https://github.com/robmar-net/furigana/wiki/FAQ-en#sha-256)

Choose **English**. This example needs no AI.

## 1. Paste a sample

Copy the line below into **Article source**, select **HTML or plain text** and choose **Add furigana**.

```text
東京の日本橋。大阪の日本橋。
```

![Both place names in Article source, with Add furigana at the lower left of the card](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-start-en.png)

## 2. Change only the Osaka reading

Both occurrences start with にほんばし. Even when the dictionaries agree, a place name can depend on context.

**Using a keyboard?** From the review heading, press **Tab** and then **Enter** on **Skip to pending items**. Choose an occurrence in the queue. The preview frames the selected word. Tab through the choices or use **Shift+Tab** from the reading field to return to them. Screen reader descriptions include the context, readings and reason for checking.

- The first 日本橋 is in Tokyo. Choose **Keep current** for にほんばし.
- The second is in Osaka. Choose the **にっぽんばし** button. Only this occurrence changes. For a different reading, type it under **Reading in hiragana** and choose **Save reading**.

![The review queue has two items. The first 日本橋, in Tokyo, is selected.](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-review-en.png)

![Narrow view showing both choices before selecting にっぽんばし for Osaka.](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-mobile-en.png)

You can also select a marked word in the preview. **Omit here** removes only that occurrence’s reading. For a missed word use **Add by selection**, select the entire word in its segment and enter the reading including any kana ending. An omitted word can become a candidate again on a later import.

## 3. Check your result

When no decisions remain, choose **View result**. Look for `<rt>にほんばし</rt>` after the Tokyo name and `<rt>にっぽんばし</rt>` after the Osaka name. Choose **Copy HTML** to take the result back to your editor. If the browser blocks copying, copy the selected output manually.

![Article HTML with the two distinct readings, Download result as TXT and Copy HTML](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-result-en.png)

**Taking a break?** On the review screen choose **Save review file**. Reopen `furigana-private-review.json` with **Open review file** in the same editor version. For a review saved in v0.3.0, use [the v0.3.0 editor](https://github.com/robmar-net/furigana/releases/tag/v0.3.0). The review file contains the full, unencrypted source. Keep it private. Only the optional request TXT is intended for a chat.

**View original** lets you save `original.txt`. **Download result as TXT** saves your annotated source as `furigana.txt`. To preserve line endings from a UTF-8 file, use **Open file**, leave the source field untouched, edit readings on the review screen and download the result as TXT.

Next, [try a Hatena draft](https://github.com/robmar-net/furigana/wiki/Hatena-local-en), [use another website](https://github.com/robmar-net/furigana/wiki/Other-Websites-en) or [ask an AI chat for a second opinion](https://github.com/robmar-net/furigana/wiki/AI-Review-en).
