[ホーム · Home](https://github.com/robmar-net/furigana/wiki) · [配布情報 · Release notes](https://github.com/robmar-net/furigana/releases/latest)

# 使用したツールと辞書 · Credits

辞書を編んだ方々、解析ツールの開発者、日々保守を続けてくださる皆様に、心より感謝します。私たちはその成果に支えられて、この小さな編集ツールを作ることができました。お役に立つ部分があれば、ぜひご自身のサイトにも取り入れてください。

We are grateful to the lexicographers, developers and maintainers whose work makes this editor possible. If part of our work helps you, please copy it and adapt it for your own site.

**© 2026 robmar / Robert Maron** · [MIT](https://github.com/robmar-net/furigana/blob/main/LICENSE)

自作のコードと文書を再利用する際は、著作権表示と MIT ライセンスを残してください。外部のソフトウェアと辞書には、それぞれの条件が適用されます。配布ファイルの「ライセンスと謝辞」で全文を確認できます。

Keep the copyright and MIT notice when reusing our original code and documentation. The bundled software and dictionaries retain their own terms. Open **Credits and licenses** in the downloaded file for the included notices.

| 単一ファイル版の構成 · Component | 役割 · Purpose | 利用条件 · Terms |
| --- | --- | --- |
| [@patdx/kuromoji 1.0.4](https://github.com/patdx/kuromoji.js) | 読みの候補 · Initial readings | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| MeCab-IPADIC 2.7.0-20070801 via [kuromoji 0.1.2](https://github.com/takuyaa/kuromoji.js) | 辞書 · Initial lexicon | [NAIST / ICOT](https://github.com/takuyaa/kuromoji.js/blob/master/NOTICE.md) |
| [lindera-wasm 7.4.2](https://github.com/lindera/lindera/tree/v7.4.2/lindera-wasm) | 別系統の解析 · Second analysis | [MIT](https://github.com/lindera/lindera/blob/v7.4.2/lindera-wasm/LICENSE) |
| [UniDic 2.1.2 via Lindera 7.4.2](https://github.com/lindera/lindera/releases/tag/v7.4.2) | 読みの照合 · Comparison lexicon | [UniDic Consortium, BSD](https://clrd.ninjal.ac.jp/unidic/copying/BSD) |
| [fflate 0.8.3](https://github.com/101arrowz/fflate) | 辞書の展開 · Decompression | [MIT](https://opensource.org/license/mit) |
| [parse5 8.1.1](https://github.com/inikulin/parse5) | HTML の解析 · Parsing | [MIT](https://opensource.org/license/mit) |
| [entities 9.0.0](https://github.com/fb55/entities) | 文字参照 · Character references | [BSD-2-Clause](https://opensource.org/license/bsd-2-clause) |

[開発・配信ツールを含む一覧 · Full credits including build and hosted tools](https://github.com/robmar-net/furigana/blob/main/docs/credits.md)
