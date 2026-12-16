[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/Other-Websites-ja) · [Quick start](https://github.com/robmar-net/furigana/wiki/Quick-Start-en)

# Use another blog or website

Find the site’s HTML source editor or an HTML block. Copying source into [furigana.html](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html) also works for a custom domain.

## Try one paragraph

1. Keep a backup. Paste the first example into Furigana, select **HTML or plain text** and choose **Add furigana**.
2. Check the pending item for 駅. If it reads えき, choose **Keep current**. Then choose **View result → Copy HTML** and paste the output in the draft’s HTML field.
3. Preview the page. Look for えき over 駅 and みお over 澪. Save the draft and reopen it.

Starting source

```html
<p><ruby>澪<rt>みお</rt></ruby>は駅へ。</p>
```

What to look for after saving

```html
<p><ruby>澪<rt>みお</rt></ruby>は<ruby class="furigana-auto">駅<rt>えき</rt></ruby>へ。</p>
```

## If the site changes the tags

- If readers see the tags as text, check that you used the HTML editor. If the site removes `ruby` or `rt` when saving, check support with its administrator.
- If only `furigana-auto` disappears, readings can still display. **Remove generated** will no longer recognize those annotations. Use your backup to recover the affected passage by hand.

## For site maintainers

The readings alone need no script. The [optional switch code](https://github.com/robmar-net/furigana/blob/main/src/local/toggle.js) targets a single Hatena entry. To adapt it, change how it identifies an entry page, the article and its body. Run it only when exactly one article body matches. Test that handwritten ruby, links and list pages remain unchanged.

[Terms and credits](https://github.com/robmar-net/furigana/wiki/Credits) · [Porting the hosted edition](https://github.com/robmar-net/furigana/blob/legacy/docs/runbook-en.md#port)
