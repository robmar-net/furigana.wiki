[Home](https://github.com/robmar-net/furigana/wiki) · [日本語](https://github.com/robmar-net/furigana/wiki/AI-Review-ja) · [Quick start](https://github.com/robmar-net/furigana/wiki/Quick-Start-en)

# Ask an AI chat for a second opinion

This step is optional. Use it on **Check the readings** before exporting your post. To skip it, resolve any remaining decisions and choose **View result**.

## 1. Look at what you would share

Select your language in [the editor](https://github.com/robmar-net/furigana/releases/latest/download/furigana.html), choose **Prepare request** and expand **Review what you will share**. The file includes surrounding text as well as candidate readings. Check that you can share it under the chat provider’s terms. The provider may retain the material you send.

![Request prompt and download controls above the expandable sharing preview and the reply field](https://raw.githubusercontent.com/wiki/robmar-net/furigana/images/local-ai-en.png)

**Keep the review file private.** `furigana-private-review.json` contains the entire draft, including hidden material. Keep it for resuming your work. Check the request TXT before sharing.

## 2. Attach one file

Choose **Download TXT** to save `furigana-L1-…-en.txt` and **Copy prompt** for the short instruction. Keep the editor tab open. Start a new conversation in your usual AI chat, attach that one TXT and paste the prompt. You decide when to send it. The editor makes no automatic submission.

The file begins with instructions in the selected language. They ask the chat to raise only genuine uncertainties and return one corrections file. For example, if it asks whether 日本橋 refers to Tokyo or Osaka, just identify the place in that passage.

## 3. Bring the reply back

Use **Open reply** to load the TXT or JSON corrections file returned by the chat. If you got a block of JSON instead, paste just that block in the reply field. **You only need one of these.** Choose **Review proposals**.

If the reply is stale, incomplete or in the wrong format, keep your current choices and prepare a fresh request. Use a fresh request too if you changed readings while waiting for the reply.

## 4. Decide which readings to use

Read each suggestion in context and choose **Accept**, **Keep current** or your own reading. The group action covers only the indicated number of eligible pending AI readings. Check proposed omissions, earlier decisions and warnings separately. Even an empty reply can leave decisions to make.

Ambiguous words and place names are excluded from batch acceptance. A merged suggestion such as 日本橋駅 applies to the whole phrase. Choose **Decline and review separately** to restore the pending words.

Only **the article shown by View result** goes back to your blog. Choose **Copy HTML** or **Download result as TXT** (`furigana.txt`). Keep the request and reply private.

[Return to Hatena](https://github.com/robmar-net/furigana/wiki/Hatena-local-en) · [Use another website](https://github.com/robmar-net/furigana/wiki/Other-Websites-en)
