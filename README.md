<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hero-zh-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hero-zh-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hero-zh-dark.webp">
  <img src="learn/figures/hero-zh.webp" width="100%" alt="OpenFate 子平八字引擎。真太陽時排盤、28 類格局、111 萬筆命盤庫。npm install @openfate/bazi-engine">
</picture>

<p align="center">
  <a href="https://www.npmjs.com/package/@openfate/bazi-engine"><img alt="npm" src="https://img.shields.io/npm/v/@openfate/bazi-engine?style=flat-square&label=npm&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/openfate-ai/bazi-engine/ci.yml?branch=main&style=flat-square&label=tests&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="LICENSE"><img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="corpus/DATASET-LICENSE.md"><img alt="Data: CC BY 4.0" src="https://img.shields.io/badge/data-CC%20BY%204.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0"><img alt="Corpus v2.1.0" src="https://img.shields.io/badge/corpus-v2.1.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
</p>

<p align="center"><a href="https://openfate-ai.github.io/bazi-engine/library/"><strong>線上讀盤</strong></a>　·　<a href="https://openfate-ai.github.io/bazi-engine/library/atlas/">查 28 類格局</a>　·　<a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0">下載命盤庫</a>　·　<a href="#developer">開發手冊</a>　·　<a href="README.zh-Hans.md">简体中文</a>　·　<a href="README.en.md">English</a></p>

<p align="center"><em>排盤算法與判準全部公開：可以查證，可以改寫，也可以重算整個命盤庫。</em></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/stats-zh-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/stats-zh-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/stats-zh-dark.webp">
  <img src="learn/figures/stats-zh.webp" width="100%" alt="1,112,328 筆排盤樣本、14,460,264 章生活解讀、28 類格局判準、1900 至 2026 年逐日取樣。">
</picture>

用 TypeScript 排四柱，也可以直接在線上讀盤。開放命盤庫收錄 **111 萬筆排盤樣本、1,446 萬章繁體中文生活解讀**。解讀附有盤面依據，可以從段落查回四柱或起運資料。想直接看自己的盤，到 [OpenFate 線上排盤][chart-cta] 輸入出生時間即可。

<p><a id="one-character"></a><a id="一字之差哪一張是任鐵樵的八字"></a>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/one-character-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/one-character-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/one-character-dark.webp">
  <img src="learn/figures/one-character.webp" width="100%" alt="《一字之差》對讀任鐵樵《滴天髓闡微》兩例。依年、月、日、時排列，第一造是癸丑、戊午、丙午、壬辰，第二造是癸巳、戊午、丙午、壬辰。兩造只差年支丑與巳。">
</picture></p>

<details>
<summary><strong>哪一張是任鐵樵自己的八字？</strong>　展開原註</summary>

第二張。任鐵樵在《滴天髓闡微》〈官殺〉寫下「此鐵樵自造」。兩張盤都是年干癸與月干戊相合。第一張的丑是濕土，能蓄水，癸水還有根，所以他判戊癸合而不化。到了自己的盤，年支換成巳，火勢更旺，他便判為戊癸合而化火。[讀〈官殺〉「四曰合官留殺格」原文](https://zh.wikisource.org/zh-hant/滴天髓闡微#二十一、官杀)

| 原書命例 | 年柱 | 月柱 | 日柱 | 時柱 |
| --- | --- | --- | --- | --- |
| 第一造 | 癸**丑** | 戊午 | 丙午 | 壬辰 |
| 第二造 | 癸**巳** | 戊午 | 丙午 | 壬辰 |

</details>

在現代命盤庫裡，有兩個上午八點半排出了任鐵樵自記的四柱。兩例均取東經 120°、UTC+8，並換算真太陽時。[1953 年 6 月 24 日][ren1953] · [2013 年 6 月 9 日][ren2013]

<a id="dataset"></a>

| 命盤庫版本 | 出生輸入 | 不同四柱 | 生活解讀 | 流年觀察 | 年份 |
| :-- | --: | --: | --: | --: | :-- |
| **[成稿版 v2.1.0][release]**（2026‑11‑23） | **1,112,328** | **402,736** | **14,460,264 章** | **100,092,240 筆** | 1900–2026 |
| [初版 v1.0.0][v1-release]（2026‑11‑22） | 850,296 | 340,343 | 每盤 13 段技術解讀 | — | 1930–2026 |
| 變化 | +30.8% | +18.3% | 改為 13 章生活解讀 | 新增 | 往前補 30 年 |

每筆樣本的生活解讀中位數約 10,834 字（抽 308 筆，範圍 10,098–11,377 字）。v2.1 重寫各章開頭：132 組相鄰時辰的職涯比對裡，建議不同的組數由 v2.0 的 0 組變成 74 組。[版本清單][manifest]

<a id="contents"></a><a id="從哪裡開始"></a>

| 章節 | 讀什麼 |
| :-- | :-- |
| [**01　古籍與格局**](#guide) | 古籍命例對讀 28 類格局判準 |
| [**02　生活解讀**](#readings) | 同一天出生，換個時辰，解讀怎麼變 |
| [**03　開放命盤庫**](#archive) | 1900–2026 年 111 萬筆樣本，可離線查 |
| [**04　開發手冊**](#developer) | TypeScript SDK、規則編號與 MCP |
| [**05　引擎能做什麼**](#capabilities) | 真太陽時、歷史夏令時、換日、秒級起運、地支關係 |
| [**06　更新紀錄**](#changelog) | 2026 年 3 月到 12 月的版本 |
| [**07　開源範圍**](#scope) | 哪些在這個倉庫，哪些留在 OpenFate.ai |
| [**08　勘誤、貢獻與授權**](#credits) | 怎麼回報、怎麼改規則、怎麼引用 |
| [**09　關於與聯絡**](#about) | 理念、技術組成與聯絡方式 |

<a id="guide"></a><a id="classics"></a><a id="跟著命例學八字"></a>

## 01　古籍與格局

沈孝瞻《子平真詮》談月令取格。跟讀時，可以先圈出月支裡的藏干，再看哪些字也出現在年、月、時的天干。教材把原書命式和現代排盤放在一起，讀到有疑問的地方，可以翻回對應的影印頁。[月令取格命例](learn/schools.md) · [古籍版本與頁碼](learn/sources.md)

<a id="這張盤為什麼取這個格"></a>

### 丑裡的「己」，為什麼會改判從殺格？

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hidden-stems-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hidden-stems-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hidden-stems-dark.webp">
  <img src="learn/figures/hidden-stems.webp" width="100%" alt="1903 年 3 月 12 日。00:30 是甲子時，子藏癸，符合本版從殺格。02:30 換成乙丑，丑中藏己、癸、辛，己土在丑通根。">
</picture>

1903 年 3 月 12 日，兩張盤的前三柱都是癸卯、乙卯、己亥。零點半的時柱是甲子，子只藏癸，四支都找不到扶助己土的印比。兩點半換成乙丑，丑裡就有一個己。兩盤的官殺都占七處中的四處，後一張只差「無印比」這個條件。

在 **556,164 個代表時刻**裡，19 個符合 OpenFate 這一版的從殺格判準，合計 14 種不同四柱。圖鑑的 **12 個月令分類與 16 個特殊格局**都附判準、成例和對照盤，也可加上六合、相沖或起運條件查詢。[對讀這兩張盤][follow] · [28 類格局全目錄][atlas] · [公開規則與全庫核對](corpus/ATLAS.md)

### 古籍怎麼用在盤上？

- **《子平真詮》**　從〈論雜氣如何取用〉找出辰月透出的藏干，再讀〈論刑沖會合解法〉，看同一柱同時遇合、遇沖。[對照影印頁](learn/sources.md)
- **《窮通寶鑑》**　〈三秋辛金〉有兩個古例只差時柱。依原書的「時、日、月、年」讀過一遍，再和現代盤對照。[讀兩張原書命式](learn/schools.md)
- **《三命通會》**　卷五寫「甲見辛為正官」。1900 年元旦的甲日盤，四個天干都沒有辛，還可以在哪一柱找？[看盤與答案](learn/reading-pillars.md)
- **《滴天髓闡微》**　任鐵樵把兩個只差年支的命例寫在一起，留下自己的判語。[回看《一字之差》](#one-character)

初學可從七堂課循序讀到起運和流年，再試三張陌生盤。有排盤經驗，可以直接做圖解練習。[七堂入門課](learn/README.md) · [三題自測](learn/practice.md) · [圖解與練習](learn/reader-pilot/lessons.md)

<a id="readings"></a><a id="換個時辰解讀差在哪裡"></a><a id="看一張盤怎麼變成一段解讀"></a>

## 02　同一天出生，解讀差在哪裡？

1997 年 8 月 15 日，兩張女盤都是丁丑年、戊申月、己丑日。早上八點半是戊辰時，中午十二點半是庚午時。同樣寫買菜，兩篇感情章問了不同的事。

**08:30　日支丑與時支辰相破。** 兩人說好輪流買菜，到了週末冰箱還是空的。這一篇問，原本約好的交接，在哪一步斷了？

**12:30　日支丑與時支午相害。** 菜已經買好了，買菜的人還順便答應朋友來家裡吃飯。這一篇問，哪些事對方想自己決定？

這些生活情境由 OpenFate 編寫。兩例都取東經 120°、UTC+8，採真太陽時與子初換日。打開「這段依據」能查看日支、時支和採用的關係。[並排讀完整感情章][compare] · [用自己的出生時間排盤][chart] · [查感情章規則](src/readings/relationship.ts)

<details>
<summary>看 1997 年的四柱對照與閱讀器畫面</summary>

<div>
<a href="https://openfate-ai.github.io/bazi-engine/compare/"><picture>
  <source media="(max-width: 600px)" srcset="learn/cover-mobile.webp">
  <img src="learn/cover.webp" alt="1997 年 8 月 15 日，08:30 與 12:30 的前三柱同為丁丑、戊申、己丑。時柱由戊辰換成庚午。點圖可比較兩張盤。" width="100%">
</picture></a>
</div>

[![雙盤實際畫面。左側是辰時的交接問題，右側是午時的決定權問題。點圖可更換時間重新排盤。](learn/relationship-comparison.webp)](https://openfate-ai.github.io/bazi-engine/compare/)

</details>

<a id="從圖上的兩條線讀回原典"></a>

### 兩張盤都有合、有沖，牽到的是哪一柱？

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/branch-pairs-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/branch-pairs-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/branch-pairs-dark.webp">
  <img src="learn/figures/branch-pairs.webp" width="100%" alt="1991 年 10 月 18 日。06:30 卯時，月支戌與卯六合，日支酉與卯相沖。08:30 辰時，月支戌與辰相沖，日支酉與辰六合。">
</picture>

1991 年 10 月 18 日，卯時的日支酉與時支卯相沖，月支戌與卯六合。換成辰時，沖落在月支戌，和時支六合的是日支酉。順著圖上的兩條線，就能回到《子平真詮》討論刑沖會合的位置。[原圖](learn/relationship-map.png) · [對照教材與古籍](learn/interactions.md)

同一對時辰也可以並排讀職涯章。打開後選「這段依據」，網址會保留章節和對照時刻，方便把同一段傳給別人。[在閱讀器看職涯章][career-reader] · [兩篇職涯成稿](learn/career-readings.md) · [六對試讀稿](learn/reader-pilot/readings.md)

<a id="四柱相同為什麼起運差了將近四年"></a>

### 四柱相同，起運怎麼差了近四年？

同日 08:30 的兩筆資料，真太陽時同為 08:44:40，四柱都是辛未、戊戌、辛酉、壬辰。改變排運所用的性別，從月柱戊戌往哪個節數就不同。

| 排運輸入 | 所取的節 | 第一運與起運日（UTC+8） |
| --- | --- | --- |
| 女 | 往後數到立冬 | 己亥，1998-10-06 |
| 男 | 往前數到寒露 | 丁酉，1994-11-14 |

到了 2026 年 7 月 1 日，同是丙午流年，女盤走辛丑運，男盤走甲午運。發行檔的出生 ID 同時保留時刻與排運性別，可以分開查這兩條時間線。[看起運推算](learn/luck-direction.md) · [逐年對照](learn/annual-reading.md) · [練習判順逆][practice]

<a id="archive"></a><a id="下載-19002026-八字命盤庫"></a>

## 03　開放命盤庫

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/sampling-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/sampling-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/sampling-dark.webp">
  <img src="learn/figures/sampling.webp" width="100%" alt="命盤庫 v2.1.0。46,347 個公曆日期，每天從 00:30 到 22:30 取 12 個代表時刻。共 556,164 個時刻，每個時刻有兩筆排運輸入，共 1,112,328 筆樣本。">
</picture>

從 **1900 年 1 月 1 日到 2026 年 11 月 22 日**，每天由 00:30 起每兩小時取樣一次，共 12 個時刻。每個時刻各排女、男兩筆，得到 **1,112,328 筆排運樣本**，其中有 **402,736 種不同四柱**。全庫固定 UTC+8、東經 120°，無夏令時間。[排盤規格](corpus/README.md)

每筆有 13 章生活解讀，每章附 5 個情境問題。逐筆合計 **14,460,264 章**，遇到相同四柱可以共用原局文字。起運可確定的樣本各收錄 90 筆年中觀察，共 **100,092,240 筆流年推演**。[1991 年完整樣稿](corpus/examples/1991-10-18T08-30-female.md) · [逐年筆數與檔案雜湊][manifest]

<a id="線上讀命盤庫"></a><a id="按問題找命盤"></a>

### 選一張盤，讀到段落依據

[線上閱讀器][library]可讀任一樣本的 13 章，並排比較不同時辰。網頁以 corpus v2.1.0 的成稿程式和 2.0.0 排盤引擎重現這批固定取樣的資料。

按問題找盤時，可以從下列三例進入。全庫有 **75,159 個時刻**至少一柱同時六合與相沖。另有 **391,676 組**男女排運的起運日期相差至少 1,096 天，**96 個時刻（192 筆樣本）**遇到交節邊界而保留空白起運日。這三種條件可以重疊。[查詢全庫][search] · [索引定義與重製](corpus/PATTERNS.md)

[兩個時辰的面試建議][career-case]　·　[同一時刻的兩個起運日][luck-case]　·　[立春後四十秒的邊界盤][boundary-case]

<a id="download-year"></a><a id="先下載一年大約-48-mb-就能離線讀盤"></a>

### 先下載一年，約 4.8 MB

下載 [離線閱讀器][offline]（242 KB）和 [1991 年排盤檔][year1991]（4.57 MB）。用瀏覽器開啟閱讀器，選「從年度檔查盤」，載入壓縮檔。輸入 **1991-10-18、08:30、女**，會得到辛未、戊戌、辛酉、壬辰。也可以用終端機取回這兩個檔案。

```sh
gh release download corpus-v2.1.0 --repo openfate-ai/bazi-engine \
  --pattern reader.html --pattern 1991.jsonl.gz --dir openfate-1991
```

做資料分析，可另外下載當年的[生活章節][book1991]（4.80 MB）和[逐年記錄][annual1991]（8.87 MB），用同一個出生 ID 連接 JSON Lines 裡的三種記錄。[所有年份][release]

| 全庫下載 | 大小 | 解開後可讀 |
| --- | ---: | --- |
| [Core][core] | 590 MB | 排盤、標籤、13 段技術解讀，以及閱讀器與查詢工具 |
| [Books][books] | 616 MB | 每筆 13 章生活解讀，含情境、選用條件與引用 |
| [Yearbooks][years] | 1.12 GB | 大運中的年中觀察、當年干支與盤面依據 |

三個封裝可解到同一目錄。檔案大小均採十進位。

<a id="開一筆-json看文字怎麼接回命盤"></a>

<details>
<summary>用 Python 按出生 ID 找一筆 JSON</summary>

在放有 <code>1991.jsonl.gz</code> 的目錄執行。只用 Python 3 標準函式庫。

```python
import gzip
import json

birth_id = "1991-10-18T08:30:00+08:00/female"
with gzip.open("1991.jsonl.gz", "rt", encoding="utf-8") as rows:
    chart = next(row for row in map(json.loads, rows) if row["id"] == birth_id)

print(chart["fourPillars"])         # 辛未 戊戌 辛酉 壬辰
print(chart["daYun"]["startDate"])  # 1998-10-06 11:30:00
print(chart["readings"]["work"]["evidence"])
```

做命盤搜尋，可以用 `fourPillars` 找相同四柱，保留各筆的 `id` 比較大運。做檢索式問答，可把正文與同 ID 的盤面放在一起，回答時帶出證據欄位。評估模型時先按四柱分組再切分訓練集與測試集，避免相同原局文字同時出現在兩邊。[查詢工具](corpus/lookup.py) · [欄位與重製](corpus/README.md)

</details>

<a id="一份解讀有多長哪些數字能重查"></a>

<details>
<summary>核對字數、曆表與交節邊界</summary>

- **章節篇幅**　每筆 65 個情境問題，全庫逐筆合計 72,301,320 筆章內情境。工作章涵蓋面試、職責與加薪。308 筆抽樣的 13 章正文中位數為 10,834 個漢字，範圍是 10,098 至 11,377 字。[樣本 ID 與字數][manifest] · [計數程式](corpus/audit-volume.mjs)
- **農曆換算**　46,347 天的 12:30 樣本逐日核對農曆年月日和閏月，全部相符。1900 年採紫金山天文台曆表，1901 年起採香港天文台對照表。成稿另行核對段落引用的欄位。[外部曆表紀錄][calendar] · [讀者回饋與試讀方法](learn/reader-pilot/README.md)
- **交節邊界**　1932 年立春的 08:30 女盤，民用時刻已過交節 40 秒，真太陽鐘面仍在交節前。這類 192 筆樣本保留原局與生活章節，逐年觀察留空。[看立春當日三張盤](learn/solar-term.md)

</details>

<a id="developer"></a><a id="sdk-start"></a><a id="用-javascript-重現首頁的兩張盤"></a><a id="用-javascript-重排-1997-年的兩張盤"></a>

## 04　開發手冊

在本機重排 1997 年的兩張盤，可以拿到繁中感情章、規則編號與原始盤面欄位。SDK 不需要 API 金鑰。[npm 套件][npm] · [SDK 測試與建置][ci] · [在 Claude 或 Cursor 安裝 MCP][mcp-install]

```sh
npm install @openfate/bazi-engine@^2.1.0
```

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/rule-trace-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/rule-trace-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/rule-trace-dark.webp">
  <img src="learn/figures/rule-trace.webp" width="100%" alt="1997 年 8 月 15 日 08:30。相破的感情章規則是 day-hour-destruction。其引用 /interactions/1/id 的值是 DESTRUCTION:day:丑|hour:辰。">
</picture>

08:30 那張盤回傳 `day-hour-destruction`。它的證據指向 `/interactions/1/id`，值是 `DESTRUCTION:day:丑|hour:辰`。換成 12:30，規則就變成 `day-hour-harm`。下面的程式會印出兩個結果。

```js
const { calculateBaziChart, readBaziRelationship } = require('@openfate/bazi-engine');

for (const hour of [8, 12]) {
  const chart = calculateBaziChart({
    year: 1997, month: 8, day: 15, hour, minute: 30, gender: 'female',
    timezone: 8, dstOffset: 0, longitude: 120,
    dayBoundaryMode: 'ZI_HOUR_23', daYunTimingVersion: 'DAYUN_SECOND_V2'
  });
  const reading = readBaziRelationship(chart);
  console.log(reading.ruleId, reading.title);
  console.log(reading.evidence);
}
```

省略出生時辰時，感情章回傳 `status: 'unknown-hour'`，時柱留白。SDK 預設午夜換日與舊版起運算法。重現上例請保留 `ZI_HOUR_23` 和 `DAYUN_SECOND_V2`。[API、時區優先順序與 v2 遷移說明](README.en.md#api-reference)

<a id="sdk資料發行版與-mcp-的版本怎麼選"></a>

### 選用哪個版本？

| 要做的事 | 版本與入口 |
| --- | --- |
| 即時排盤、指定出生地與時區 | [SDK v2.2.0][sdk-rel] 可用 IANA 時區，也可明訂時差和夏令時間。秒級起運保留出生與交節瞬間及取整方式。 |
| 重現已出版的 13 章成稿 | [Corpus v2.1.0][release] 固定使用 SDK 2.0.0。npm 套件 2.2.0 也附同版成稿程式，可用完整樣本 ID 查章節。 |
| 在 AI 客戶端查盤 | [OpenFate MCP][mcp] 可呼叫同一套即時感情章，回傳規則編號與盤面依據。 |

<details>
<summary>用 JavaScript 讀取一筆已出版的工作章</summary>

```js
import { readCorpusChapter } from '@openfate/bazi-engine/dist/corpus.mjs';
const { chart, chapter } = readCorpusChapter('1991-10-18T08:30:00+08:00/female', 'work');
console.log(chart.fourPillars, chapter.parts[0].text, chapter.parts[0].ref);
```

</details>

<a id="想改哪個結果從哪份原始碼看"></a>

### 從輸出找到原始碼

**排盤與大運**　先核對真太陽時，再對年月日時四柱。起運資料另記出生與交節的 UTC 瞬間、方向及狀態。[SDK 入口](src/index.ts) · [四柱](src/core/pillars.ts) · [秒級起運](src/core/dayun-timing.ts)

**地支與解讀**　同一個辰可能出現在數柱。先用關係 ID 找出它沖到哪個戌，再拿感情章的 `ruleId` 找到選文條件。引擎依柱位保留八類關係，合化與強弱另行判讀。[地支關係](src/core/interactions.ts) · [感情章規則](src/readings/relationship.ts)

**下載版成稿**　用出生 ID 取出同一筆資料，再對段落引用的欄位。[章節開頭](corpus/chapter-openings.mjs) · [工作情境](corpus/cases-work.mjs) · [逐年觀察](corpus/yearbook.mjs)

<details>
<summary>請程式助理在本機開啟雙盤示範</summary>

> 請把 `https://github.com/openfate-ai/bazi-engine` 複製到新的資料夾，在專案根目錄執行 `npm ci` 和 `npm run build:pages`。用 `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs` 啟動，再開啟 `http://127.0.0.1:8000/compare/`，並排顯示範例的兩張盤。

</details>

<a id="capabilities"></a>

## 05　引擎能做什麼

| 能力 | 做法 | 原始碼 |
| :-- | :-- | :-- |
| 真太陽時 | 預設開啟，依出生地經度修正，回傳修正前後的時間 | [pillars.ts](src/core/pillars.ts) |
| 歷史時區與夏令時 | 傳 IANA 時區名稱即可查當年的偏移與夏令時，也可手動指定 | [dst-civil 測試](tests/dst-civil.test.ts) |
| 農曆輸入 | `calendarType: 'lunar'` 直接用農曆生日排盤 | [types.ts](src/types.ts) |
| 換日規則 | 預設午夜換日，可改子初（23:00）換日，夜子時另有測試 | [late-zi 測試](tests/late-zi-doctrine.test.ts) |
| 秒級起運 | `DAYUN_SECOND_V2` 算到秒，並附節氣與出生的 UTC 時刻 | [dayun-timing.ts](src/core/dayun-timing.ts) |
| 地支關係 | 沖、六合、半合、三合、三會、刑、破、害 8 類，每次出現都保留，附固定編號 | [interactions.ts](src/core/interactions.ts) |
| 盤面欄位 | 十神、藏干、納音、旬空、十二長生 | [pillars.ts](src/core/pillars.ts) |
| 可追溯解讀 | 感情章回傳規則編號、規則版本與盤面依據 | [relationship.ts](src/readings/relationship.ts) |
| 格局判準 | 12 類月令格局與 16 類特殊格局 | [格局圖鑑](corpus/ATLAS.md) |
| 與正式站一致 | 用 OpenFate.ai 正式環境的固定命例比對輸出 | [app-parity 測試](tests/app-parity.test.ts) |

<a id="changelog"></a>

## 06　更新紀錄

| 日期 | 版本 | 內容 |
| :-- | :-- | :-- |
| 2026‑12‑02 | README | 改為墨色封面與黑白圖版，支援深色模式，加入「一字之差」古籍命例 |
| 2026‑11‑25 | 命盤搜尋 | 上線命盤搜尋索引與 28 類格局圖鑑 |
| 2026‑11‑24 | SDK v2.2.0 | 13 章閱讀器與大運練習 |
| 2026‑11‑23 | 命盤庫 v2.1.0、SDK v2.1.0 | 古籍課程、從盤面寫起的各章開頭、六對同日異時命例、可追溯解讀與雙盤示範 |
| 2026‑11‑22 | 命盤庫 v1.0.0、v2.0.0 | 首次公開命盤庫，v2.0 擴到 1900–2026 年、1,112,328 筆 |
| 2026‑09‑20 | v2.0.0 | 地支關係改為每次出現都保留，新增秒級起運 `DAYUN_SECOND_V2` |
| 2026‑09‑16 | v1.1.3 | 歷史夏令時改由 IANA 時區資料推算 |
| 2026‑07‑02 | v1.1.1–v1.1.2 | 修正夏令時偏移，補大運測試 |
| 2026‑06‑18 | v1.1.0 | 確定性排盤引擎：相同輸入一定得到相同結果 |
| 2026‑03‑22 | v1.0.0 | 第一版 |

完整紀錄見 [Releases](https://github.com/openfate-ai/bazi-engine/releases)。

<a id="scope"></a>

## 07　開源範圍

這個倉庫的引擎從 OpenFate.ai 的核心排盤程式抽出，正式站用同一套規則，`app-parity` 測試負責檢查兩邊輸出一致。

| 在這個倉庫 | 留在 OpenFate.ai |
| :-- | :-- |
| 排盤引擎（MIT） | 付費完整報告 |
| 開放命盤庫與原創解讀（CC BY 4.0） | AI 對話與問答 |
| 28 類格局判準與圖鑑 | 帳號、點數與會員 |
| 線上閱讀器、命盤搜尋與古籍課程 | 紫微斗數、西洋占星等其他系統 |
| 全部測試與重建命盤庫的腳本 | |

<a id="credits"></a><a id="改規則再跑一次"></a>

## 08　勘誤、貢獻與授權

歡迎提 Issue 與 Pull Request。流程與檢查清單在 [CONTRIBUTING.md](CONTRIBUTING.md)，社群守則在 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

**修改解讀規則**時，請更新規則版本，並附兩個命例。一張應選到新規則，另一張應保留原來的建議。[感情章規則](src/readings/relationship.ts) · [回歸命例](tests/relationship-reading.test.ts)

<details>
<summary>從專案根目錄重跑與建置</summary>

```sh
npm ci
npm test
npm run build
npm run build:pages
```

</details>

教材勘誤請寫明課名與原書頁次。遇到不同版本的異文，可附兩個版本的頁次與所指干支。排盤差異請附可重現的出生輸入、時區、經度、換日與起運設定，以及修改前後的結果。[教材勘誤表][course-issue] · [回報排盤問題][issues] · [本頁圖版原稿](learn/figures/plates.html)

<a id="授權與引用"></a>

引擎程式碼採 [MIT](LICENSE)。命盤庫與原創解讀採 [CC BY 4.0][cc]，可商用及改作。請列出 作者 OpenFate 與來源連結，附上授權並註明修改內容。[資料授權與署名範例](corpus/DATASET-LICENSE.md)

> 資料來源：OpenFate《開放八字命盤庫》，[成稿版 v2.1.0][release]，採 [CC BY 4.0][cc] 授權。

<a id="about"></a>

## 09　關於與聯絡

**理念**　八字的每一步都該查得到出處：哪條規則、哪個版本、看了盤上哪幾個字。所以引擎、判準、命盤庫和古籍對照都公開，任何人都能重算、挑錯、改寫。

**技術組成**　TypeScript SDK（npm `@openfate/bazi-engine`）· Python 3 重建與驗證腳本 · GitHub Pages 靜態閱讀器 · [OpenFate MCP][mcp]（在 Claude、Cursor 等 AI 客戶端查盤）

**聯絡**　問題與建議請開 [GitHub Issue][issues]。產品與合作請見 [OpenFate.ai](https://openfate.ai/zh-hant?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine)。

[回本頁目錄](#contents) · [線上讀盤][library] · [简体中文](README.zh-Hans.md) · [English](README.en.md)

[library]: https://openfate-ai.github.io/bazi-engine/library/
[atlas]: https://openfate-ai.github.io/bazi-engine/library/atlas/
[release]: https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0
[ren1953]: https://openfate-ai.github.io/bazi-engine/library/#id=1953-06-24T08%3A30%3A00%2B08%3A00%2Fmale
[ren2013]: https://openfate-ai.github.io/bazi-engine/library/#id=2013-06-09T08%3A30%3A00%2B08%3A00%2Fmale
[follow]: https://openfate-ai.github.io/bazi-engine/library/atlas/follow-power/
[compare]: https://openfate-ai.github.io/bazi-engine/compare/
[career-reader]: https://openfate-ai.github.io/bazi-engine/library/#id=1991-10-18T08%3A30%3A00%2B08%3A00%2Ffemale&chapter=work&other=06
[practice]: https://openfate-ai.github.io/bazi-engine/library/practice.html
[manifest]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/edition-manifest.json
[calendar]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/calendar-reference.json
[search]: https://openfate-ai.github.io/bazi-engine/library/search/
[career-case]: https://openfate-ai.github.io/bazi-engine/library/search/cases/career-hour/
[luck-case]: https://openfate-ai.github.io/bazi-engine/library/search/cases/luck-gap/
[boundary-case]: https://openfate-ai.github.io/bazi-engine/library/search/cases/solar-boundary/
[offline]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/reader.html
[year1991]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/1991.jsonl.gz
[book1991]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/1991.book.jsonl.zst
[annual1991]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/1991.yearbook.jsonl.zst
[core]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/OpenFate-Bazi-Corpus-1900-2026-11-22-v2.1.0-core.tar
[books]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/OpenFate-Bazi-Corpus-1900-2026-11-22-v2.1.0-books.tar
[years]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/OpenFate-Bazi-Corpus-1900-2026-11-22-v2.1.0-yearbooks.tar
[sdk-rel]: https://github.com/openfate-ai/bazi-engine/releases/tag/v2.2.0
[npm]: https://www.npmjs.com/package/@openfate/bazi-engine
[ci]: https://github.com/openfate-ai/bazi-engine/actions/workflows/ci.yml
[mcp]: https://github.com/openfate-ai/openfate-mcp
[mcp-install]: https://github.com/openfate-ai/openfate-mcp#install
[issues]: https://github.com/openfate-ai/bazi-engine/issues
[course-issue]: https://github.com/openfate-ai/bazi-engine/issues/new?template=reading-course-review.yml
[cc]: https://creativecommons.org/licenses/by/4.0/
[chart]: https://openfate.ai/zh-hant/bazi-chart
[chart-cta]: https://openfate.ai/zh-hant/bazi-chart?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine
[v1-release]: https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v1.0.0
