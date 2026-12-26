# 《傷寒六經志》（加藤仲實撰，寬政十年，千葉大學附屬圖書館亥鼻分館，國書 300054888） / Shōkan rokkyōshi — The Six Channels of Cold Damage in Edo Japan (1798)

《傷寒六經志》是加藤仲實用漢文編寫的日本醫書，寬政十年（1798）刊。千葉大學亥鼻分館藏本橫裝一冊，卷首〈例言〉討論古今度量的差別。正文依太陽、陽明、少陽、太陰、少陰、厥陰分列治例，另見〈陰陽易治例〉。各條以「因」「證」「脉」「治」「方」等框題分項，便於比較江戶時代醫家如何重編傷寒文獻與分類病證。

一冊 72 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Shōkan rokkyōshi is a medical handbook written in literary Chinese and published in Japan in 1798. Its opening heading credits 加藤仲實. Chiba University holds a single oblong volume. Introductory notes discuss differences between older and contemporary measures. Six sections arranged by channel are followed by a section on yinyang yi. Small boxed headings distinguish causes, signs, pulse, treatment and prescriptions. Their layout supports the study of medical classification and the adaptation of classical texts in Edo Japan.

All 72 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054888-shokan-rokkyoshi/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054888) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054888/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054888-shokan-rokkyoshi)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

本書橫裝一冊，共 72 幅。卷首見 006L01，署「東都　猶龍加藤仲實撰」。閱讀時先看右面 R，再看左面 L，每面由右向左。004 右面是序末，左面起〈例言〉。各篇起欄如下。

| 篇題 | 起欄 | 篇題 | 起欄 |
|---|---|---|---|
| 太陽治例 | 006L03 | 陽明治例 | 033L01 |
| 少陽治例 | 041L01 | 太陰治例 | 046L01 |
| 少陰治例 | 050L01 | 厥陰治例 | 060L01 |
| 陰陽易治例 | 067L01 | 差後治例 | 068R09 |
| 跋 | 070L01 | 跋末年款 | 071R01 |

逐欄本共 1,513 欄，右面 724 欄、左面 789 欄。框題與夾註隨原欄。逐欄本以〔 〕標小字，閱讀本改用（ ）。保留本文漢字、異體字、框題、標點、整欄註、雙行夾註、單列小字與注量。｜隔開雙行的右列與左列。〖 〗表暫讀，□ 表未辨。 [小字索引](small-text.tsv)可回查各段原位。[逐幅註](frames.tsv)另記版心、藏印、後筆、蟲損與透字。閱讀版收有字的 003–071 共 69 幅。PDF 每幅一頁，頁首連至原圖，頁邊標欄號。

The single oblong volume is indexed in 72 frames. Start with the right side (R) and continue with the left (L). Columns run from right to left on each side. The preface starts in 003 and the introductory notes in 004L01. The table identifies the opening columns of the sections and the postface.

Of the 1,513 recorded columns, 724 are on the right and 789 on the left. Small writing marked with 〔 〕 in the column edition appears in parentheses in the reading edition. This includes whole-column notes, single and paired subcolumns, and quantities. The divider ｜ separates the right and left subcolumns in that order. Character variants, boxed headings and punctuation are retained. Tentative readings use 〖 〗 and unidentified characters use □. The reading PDF links each of the 69 transcribed frames to its source image.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 507 段小字與夾註。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- Small-text offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標直欄、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 58 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 52 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054888-shokan-rokkyoshi/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按原書界欄轉錄，保留框題、異體字、可見圈點及雙行小註。夾註以右列在前，原書空格、後筆、藏印、蟲損與透字分別記於版面或幅註，未將背面透字補入正文。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. Transcription follows the ruled columns. Boxed headings, character variants, visible punctuation and interlinear writing are retained. Paired notes are read from right to left. Frame and layout notes distinguish empty spaces, later marks, seals, worm damage and show-through. Text visible through the paper is excluded.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館，72766，DIG-CBUL-10491。館目題「傷寒六経志」，第 006 幅卷端題「傷寒六經志」，署「猶龍加藤仲實」。第 004 幅序末及第 071 幅跋署寬政戊午。第 041、050、060、067 幅右面空格可見透字。未附館方影像。</p><p>Chiba University Library, Inohana Branch, 72766, DIG-CBUL-10491. Source DOI 10.20730/300054888. The catalogue uses 傷寒六経志 and the printed title in frame 006 reads 傷寒六經志. The preface and postface are dated 1798 (004 and 071). The unprinted right sides in frames 041, 050, 060 and 067 show text from the reverse. Library images are excluded.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《傷寒六經志》（加藤仲實撰，寬政十年，千葉大學附屬圖書館亥鼻分館，國書 300054888） / Shōkan rokkyōshi — The Six Channels of Cold Damage in Edo Japan (1798)*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054888-shokan-rokkyoshi/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054888-shokan-rokkyoshi/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
