<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hero-zh-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hero-zh-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hero-zh-dark.webp">
  <img src="learn/figures/hero-zh.webp" width="100%" alt="OpenFate 子平八字引擎。真太阳时排盘、28 类格局、111 万笔命盘库。npm install @openfate/bazi-engine">
</picture>

<p align="center">
  <a href="https://www.npmjs.com/package/@openfate/bazi-engine"><img alt="npm" src="https://img.shields.io/npm/v/@openfate/bazi-engine?style=flat-square&label=npm&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/openfate-ai/bazi-engine/ci.yml?branch=main&style=flat-square&label=tests&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="LICENSE"><img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="corpus/DATASET-LICENSE.md"><img alt="Data: CC BY 4.0" src="https://img.shields.io/badge/data-CC%20BY%204.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0"><img alt="Corpus v2.1.0" src="https://img.shields.io/badge/corpus-v2.1.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
</p>

<p align="center"><a href="https://openfate-ai.github.io/bazi-engine/library/"><strong>在线读盘</strong></a>　·　<a href="https://openfate-ai.github.io/bazi-engine/library/atlas/">查 28 类格局</a>　·　<a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0">下载命盘库</a>　·　<a href="#developer">开发手册</a>　·　<a href="README.md">繁體中文</a>　·　<a href="README.en.md">English</a></p>

<p align="center"><em>排盘算法与判准全部公开：可以查证，可以改写，也可以重算整个命盘库。</em></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/stats-zh-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/stats-zh-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/stats-zh-dark.webp">
  <img src="learn/figures/stats-zh.webp" width="100%" alt="1,112,328 笔排盘样本、14,460,264 章生活解读、28 类格局判准、1900 至 2026 年逐日采样。">
</picture>

用 TypeScript 排四柱，也可以直接在线读盘。开放命盘库收录 **111 万笔排盘样本、1,446 万章繁体中文生活解读**。解读附有盘面依据，可以从段落查回四柱或起运数据。想直接看自己的盘，到 [OpenFate 在线排盘][chart-cta] 输入出生时间即可。

<p><a id="one-character"></a><a id="一字之差哪一張是任鐵樵的八字"></a>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/one-character-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/one-character-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/one-character-dark.webp">
  <img src="learn/figures/one-character.webp" width="100%" alt="《一字之差》对读任铁樵《滴天髓阐微》两例。依年、月、日、时排列，第一造是癸丑、戊午、丙午、壬辰，第二造是癸巳、戊午、丙午、壬辰。两造只差年支丑与巳。">
</picture></p>

<details>
<summary><strong>哪一张是任铁樵自己的八字？</strong>　展开原注</summary>

第二张。任铁樵在《滴天髓阐微》〈官杀〉写下「此铁樵自造」。两张盘都是年干癸与月干戊相合。第一张的丑是湿土，能蓄水，癸水还有根，所以他判戊癸合而不化。到了自己的盘，年支换成巳，火势更旺，他便判为戊癸合而化火。[读〈官杀〉「四曰合官留杀格」原文](https://zh.wikisource.org/zh-hant/滴天髓闡微#二十一、官杀)

| 原书命例 | 年柱 | 月柱 | 日柱 | 时柱 |
| --- | --- | --- | --- | --- |
| 第一造 | 癸**丑** | 戊午 | 丙午 | 壬辰 |
| 第二造 | 癸**巳** | 戊午 | 丙午 | 壬辰 |

</details>

在现代命盘库里，有两个上午八点半排出了任铁樵自记的四柱。两例均取东经 120°、UTC+8，并换算真太阳时。[1953 年 6 月 24 日][ren1953] · [2013 年 6 月 9 日][ren2013]

<a id="dataset"></a>

| 命盘库版本 | 出生输入 | 不同四柱 | 生活解读 | 流年观察 | 年份 |
| :-- | --: | --: | --: | --: | :-- |
| **[成稿版 v2.1.0][release]**（2026‑11‑23） | **1,112,328** | **402,736** | **14,460,264 章** | **100,092,240 笔** | 1900–2026 |
| [初版 v1.0.0][v1-release]（2026‑11‑22） | 850,296 | 340,343 | 每盘 13 段技术解读 | — | 1930–2026 |
| 变化 | +30.8% | +18.3% | 改为 13 章生活解读 | 添加 | 往前补 30 年 |

每笔样本的生活解读中位数约 10,834 字（抽 308 笔，范围 10,098–11,377 字）。v2.1 重写各章开头：132 组相邻时辰的职涯比对里，建议不同的组数由 v2.0 的 0 组变成 74 组。[版本清单][manifest]

<a id="contents"></a><a id="從哪裡開始"></a>

| 章节 | 读什么 |
| :-- | :-- |
| [**01　古籍与格局**](#guide) | 古籍命例对读 28 类格局判准 |
| [**02　生活解读**](#readings) | 同一天出生，换个时辰，解读怎么变 |
| [**03　开放命盘库**](#archive) | 1900–2026 年 111 万笔样本，可脱机查 |
| [**04　开发手册**](#developer) | TypeScript SDK、规则编号与 MCP |
| [**05　引擎能做什么**](#capabilities) | 真太阳时、历史夏令时、换日、秒级起运、地支关系 |
| [**06　更新纪录**](#changelog) | 2026 年 3 月到 12 月的版本 |
| [**07　开源范围**](#scope) | 哪些在这个仓库，哪些留在 OpenFate.ai |
| [**08　勘误、贡献与授权**](#credits) | 怎么回报、怎么改规则、怎么引用 |
| [**09　关于与联系**](#about) | 理念、技术组成与联系方式 |

<a id="guide"></a><a id="classics"></a><a id="跟著命例學八字"></a>

## 01　古籍与格局

沈孝瞻《子平真诠》谈月令取格。跟读时，可以先圈出月支里的藏干，再看哪些字也出现在年、月、时的天干。教材把原书命式和现代排盘放在一起，读到有疑问的地方，可以翻回对应的复印页。[月令取格命例](learn/schools.md) · [古籍版本与页码](learn/sources.md)

<a id="這張盤為什麼取這個格"></a>

### 丑里的「己」，为什么会改判从杀格？

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hidden-stems-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hidden-stems-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hidden-stems-dark.webp">
  <img src="learn/figures/hidden-stems.webp" width="100%" alt="1903 年 3 月 12 日。00:30 是甲子时，子藏癸，符合本版从杀格。02:30 换成乙丑，丑中藏己、癸、辛，己土在丑通根。">
</picture>

1903 年 3 月 12 日，两张盘的前三柱都是癸卯、乙卯、己亥。零点半的时柱是甲子，子只藏癸，四支都找不到扶助己土的印比。两点半换成乙丑，丑里就有一个己。两盘的官杀都占七处中的四处，后一张只差「无印比」这个条件。

在 **556,164 个代表时刻**里，19 个符合 OpenFate 这一版的从杀格判准，合计 14 种不同四柱。图鉴的 **12 个月令分类与 16 个特殊格局**都附判准、成例和对照盘，也可加上六合、相冲或起运条件查找。[对读这两张盘][follow] · [28 类格局全目录][atlas] · [公开规则与全库核对](corpus/ATLAS.md)

### 古籍怎么用在盘上？

- **《子平真诠》**　从〈论杂气如何取用〉找出辰月透出的藏干，再读〈论刑冲会合解法〉，看同一柱同时遇合、遇冲。[对照复印页](learn/sources.md)
- **《穷通宝鉴》**　〈三秋辛金〉有两个古例只差时柱。依原书的「时、日、月、年」读过一遍，再和现代盘对照。[读两张原书命式](learn/schools.md)
- **《三命通会》**　卷五写「甲见辛为正官」。1900 年元旦的甲日盘，四个天干都没有辛，还可以在哪一柱找？[看盘与答案](learn/reading-pillars.md)
- **《滴天髓阐微》**　任铁樵把两个只差年支的命例写在一起，留下自己的判语。[回看《一字之差》](#one-character)

初学可从七堂课循序读到起运和流年，再试三张陌生盘。有排盘经验，可以直接做图解练习。[七堂入门课](learn/README.md) · [三题自测](learn/practice.md) · [图解与练习](learn/reader-pilot/lessons.md)

<a id="readings"></a><a id="換個時辰解讀差在哪裡"></a><a id="看一張盤怎麼變成一段解讀"></a>

## 02　同一天出生，解读差在哪里？

1997 年 8 月 15 日，两张女盘都是丁丑年、戊申月、己丑日。早上八点半是戊辰时，中午十二点半是庚午时。同样写买菜，两篇感情章问了不同的事。

**08:30　日支丑与时支辰相破。** 两人说好轮流买菜，到了周末冰箱还是空的。这一篇问，原本约好的交接，在哪一步断了？

**12:30　日支丑与时支午相害。** 菜已经买好了，买菜的人还顺便答应朋友来家里吃饭。这一篇问，哪些事对方想自己决定？

这些生活情境由 OpenFate 编写。两例都取东经 120°、UTC+8，采真太阳时与子初换日。打开「这段依据」能查看日支、时支和采用的关系。[并排读完整感情章][compare] · [用自己的出生时间排盘][chart] · [查感情章规则](src/readings/relationship.ts)

<details>
<summary>看 1997 年的四柱对照与阅读器画面</summary>

<div>
<a href="https://openfate-ai.github.io/bazi-engine/compare/"><picture>
  <source media="(max-width: 600px)" srcset="learn/cover-mobile.webp">
  <img src="learn/cover.webp" alt="1997 年 8 月 15 日，08:30 与 12:30 的前三柱同为丁丑、戊申、己丑。时柱由戊辰换成庚午。点图可比较两张盘。" width="100%">
</picture></a>
</div>

[![双盘实际画面。左侧是辰时的交接问题，右侧是午时的决定权问题。点图可更换时间重新排盘。](learn/relationship-comparison.webp)](https://openfate-ai.github.io/bazi-engine/compare/)

</details>

<a id="從圖上的兩條線讀回原典"></a>

### 两张盘都有合、有冲，牵到的是哪一柱？

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/branch-pairs-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/branch-pairs-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/branch-pairs-dark.webp">
  <img src="learn/figures/branch-pairs.webp" width="100%" alt="1991 年 10 月 18 日。06:30 卯时，月支戌与卯六合，日支酉与卯相冲。08:30 辰时，月支戌与辰相冲，日支酉与辰六合。">
</picture>

1991 年 10 月 18 日，卯时的日支酉与时支卯相冲，月支戌与卯六合。换成辰时，冲落在月支戌，和时支六合的是日支酉。顺着图上的两条线，就能回到《子平真诠》讨论刑冲会合的位置。[原图](learn/relationship-map.png) · [对照教材与古籍](learn/interactions.md)

同一对时辰也可以并排读职涯章。打开后选「这段依据」，网址会保留章节和对照时刻，方便把同一段传给别人。[在阅读器看职涯章][career-reader] · [两篇职涯成稿](learn/career-readings.md) · [六对试读稿](learn/reader-pilot/readings.md)

<a id="四柱相同為什麼起運差了將近四年"></a>

### 四柱相同，起运怎么差了近四年？

同日 08:30 的两笔数据，真太阳时同为 08:44:40，四柱都是辛未、戊戌、辛酉、壬辰。改变排运所用的性别，从月柱戊戌往哪个节数就不同。

| 排运输入 | 所取的节 | 第一运与起运日（UTC+8） |
| --- | --- | --- |
| 女 | 往后数到立冬 | 己亥，1998-10-06 |
| 男 | 往前数到寒露 | 丁酉，1994-11-14 |

到了 2026 年 7 月 1 日，同是丙午流年，女盘走辛丑运，男盘走甲午运。发行档的出生 ID 同时保留时刻与排运性别，可以分开查这两条时间线。[看起运推算](learn/luck-direction.md) · [逐年对照](learn/annual-reading.md) · [练习判顺逆][practice]

<a id="archive"></a><a id="下載-19002026-八字命盤庫"></a>

## 03　开放命盘库

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/sampling-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/sampling-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/sampling-dark.webp">
  <img src="learn/figures/sampling.webp" width="100%" alt="命盘库 v2.1.0。46,347 个公历日期，每天从 00:30 到 22:30 取 12 个代表时刻。共 556,164 个时刻，每个时刻有两笔排运输入，共 1,112,328 笔样本。">
</picture>

从 **1900 年 1 月 1 日到 2026 年 11 月 22 日**，每天由 00:30 起每两小时采样一次，共 12 个时刻。每个时刻各排女、男两笔，得到 **1,112,328 笔排运样本**，其中有 **402,736 种不同四柱**。全库固定 UTC+8、东经 120°，无夏令时间。[排盘规格](corpus/README.md)

每笔有 13 章生活解读，每章附 5 个情境问题。逐笔合计 **14,460,264 章**，遇到相同四柱可以共用原局文本。起运可确定的样本各收录 90 笔年中观察，共 **100,092,240 笔流年推演**。[1991 年完整样稿](corpus/examples/1991-10-18T08-30-female.md) · [逐年笔数与文件哈希][manifest]

<a id="線上讀命盤庫"></a><a id="按問題找命盤"></a>

### 选一张盘，读到段落依据

[在线阅读器][library]可读任一样本的 13 章，并排比较不同时辰。网页以 corpus v2.1.0 的成稿程序和 2.0.0 排盘引擎重现这批固定采样的数据。

按问题找盘时，可以从下列三例进入。全库有 **75,159 个时刻**至少一柱同时六合与相冲。另有 **391,676 组**男女排运的起运日期相差至少 1,096 天，**96 个时刻（192 笔样本）**遇到交节边界而保留空白起运日。这三种条件可以重叠。[查找全库][search] · [索引定义与重制](corpus/PATTERNS.md)

[两个时辰的面试建议][career-case]　·　[同一时刻的两个起运日][luck-case]　·　[立春后四十秒的边界盘][boundary-case]

<a id="download-year"></a><a id="先下載一年大約-48-mb-就能離線讀盤"></a>

### 先下载一年，约 4.8 MB

下载 [脱机阅读器][offline]（242 KB）和 [1991 年排盘档][year1991]（4.57 MB）。用浏览器打开阅读器，选「从年度档查盘」，加载压缩档。输入 **1991-10-18、08:30、女**，会得到辛未、戊戌、辛酉、壬辰。也可以用终端机取回这两个文件。

```sh
gh release download corpus-v2.1.0 --repo openfate-ai/bazi-engine \
  --pattern reader.html --pattern 1991.jsonl.gz --dir openfate-1991
```

做数据分析，可另外下载当年的[生活章节][book1991]（4.80 MB）和[逐年记录][annual1991]（8.87 MB），用同一个出生 ID 连接 JSON Lines 里的三种记录。[所有年份][release]

| 全库下载 | 大小 | 解开后可读 |
| --- | ---: | --- |
| [Core][core] | 590 MB | 排盘、标签、13 段技术解读，以及阅读器与查找工具 |
| [Books][books] | 616 MB | 每笔 13 章生活解读，含情境、选用条件与引用 |
| [Yearbooks][years] | 1.12 GB | 大运中的年中观察、当年干支与盘面依据 |

三个封装可解到同一目录。文件大小均采十进位。

<a id="開一筆-json看文字怎麼接回命盤"></a>

<details>
<summary>用 Python 按出生 ID 找一笔 JSON</summary>

在放有 <code>1991.jsonl.gz</code> 的目录运行。只用 Python 3 标准函数库。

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

做命盘搜索，可以用 `fourPillars` 找相同四柱，保留各笔的 `id` 比较大运。做检索式问答，可把正文与同 ID 的盘面放在一起，回答时带出证据字段。评估模型时先按四柱分组再切分训练集与测试集，避免相同原局文本同时出现在两边。[查找工具](corpus/lookup.py) · [字段与重制](corpus/README.md)

</details>

<a id="一份解讀有多長哪些數字能重查"></a>

<details>
<summary>核对字数、历表与交节边界</summary>

- **章节篇幅**　每笔 65 个情境问题，全库逐笔合计 72,301,320 笔章内情境。工作章涵盖面试、职责与加薪。308 笔抽样的 13 章正文中位数为 10,834 个汉字，范围是 10,098 至 11,377 字。[样本 ID 与字数][manifest] · [计数程序](corpus/audit-volume.mjs)
- **农历换算**　46,347 天的 12:30 样本逐日核对农历年月日和闰月，全部相符。1900 年采紫金山天文台历表，1901 年起采香港天文台对照表。成稿另行核对段落引用的字段。[外部历表纪录][calendar] · [读者回馈与试读方法](learn/reader-pilot/README.md)
- **交节边界**　1932 年立春的 08:30 女盘，民用时刻已过交节 40 秒，真太阳钟面仍在交节前。这类 192 笔样本保留原局与生活章节，逐年观察留空。[看立春当日三张盘](learn/solar-term.md)

</details>

<a id="developer"></a><a id="sdk-start"></a><a id="用-javascript-重現首頁的兩張盤"></a><a id="用-javascript-重排-1997-年的兩張盤"></a>

## 04　开发手册

在本机重排 1997 年的两张盘，可以拿到繁中感情章、规则编号与原始盘面字段。SDK 不需要 API 密钥。[npm 套件][npm] · [SDK 测试与建置][ci] · [在 Claude 或 Cursor 安装 MCP][mcp-install]

```sh
npm install @openfate/bazi-engine@^2.1.0
```

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/rule-trace-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/rule-trace-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/rule-trace-dark.webp">
  <img src="learn/figures/rule-trace.webp" width="100%" alt="1997 年 8 月 15 日 08:30。相破的感情章规则是 day-hour-destruction。其引用 /interactions/1/id 的值是 DESTRUCTION:day:丑|hour:辰。">
</picture>

08:30 那张盘回传 `day-hour-destruction`。它的证据指向 `/interactions/1/id`，值是 `DESTRUCTION:day:丑|hour:辰`。换成 12:30，规则就变成 `day-hour-harm`。下面的程序会印出两个结果。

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

省略出生时辰时，感情章回传 `status: 'unknown-hour'`，时柱留白。SDK 缺省午夜换日与旧版起运算法。重现上例请保留 `ZI_HOUR_23` 和 `DAYUN_SECOND_V2`。[API、时区优先级与 v2 迁移说明](README.en.md#api-reference)

<a id="sdk資料發行版與-mcp-的版本怎麼選"></a>

### 选用哪个版本？

| 要做的事 | 版本与入口 |
| --- | --- |
| 即时排盘、指定出生地与时区 | [SDK v2.2.0][sdk-rel] 可用 IANA 时区，也可明订时差和夏令时间。秒级起运保留出生与交节瞬间及取整方式。 |
| 重现已出版的 13 章成稿 | [Corpus v2.1.0][release] 固定使用 SDK 2.0.0。npm 套件 2.2.0 也附同版成稿程序，可用完整样本 ID 查章节。 |
| 在 AI 客户端查盘 | [OpenFate MCP][mcp] 可调用同一套即时感情章，回传规则编号与盘面依据。 |

<details>
<summary>用 JavaScript 读取一笔已出版的工作章</summary>

```js
import { readCorpusChapter } from '@openfate/bazi-engine/dist/corpus.mjs';
const { chart, chapter } = readCorpusChapter('1991-10-18T08:30:00+08:00/female', 'work');
console.log(chart.fourPillars, chapter.parts[0].text, chapter.parts[0].ref);
```

</details>

<a id="想改哪個結果從哪份原始碼看"></a>

### 从输出找到原代码

**排盘与大运**　先核对真太阳时，再对年月日时四柱。起运数据另记出生与交节的 UTC 瞬间、方向及状态。[SDK 入口](src/index.ts) · [四柱](src/core/pillars.ts) · [秒级起运](src/core/dayun-timing.ts)

**地支与解读**　同一个辰可能出现在数柱。先用关系 ID 找出它冲到哪个戌，再拿感情章的 `ruleId` 找到选文条件。引擎依柱位保留八类关系，合化与强弱另行判读。[地支关系](src/core/interactions.ts) · [感情章规则](src/readings/relationship.ts)

**下载版成稿**　用出生 ID 取出同一笔数据，再对段落引用的字段。[章节开头](corpus/chapter-openings.mjs) · [工作情境](corpus/cases-work.mjs) · [逐年观察](corpus/yearbook.mjs)

<details>
<summary>请程序助理在本机打开双盘示范</summary>

> 请把 `https://github.com/openfate-ai/bazi-engine` 拷贝到新的文件夹，在项目根目录运行 `npm ci` 和 `npm run build:pages`。用 `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs` 启动，再打开 `http://127.0.0.1:8000/compare/`，并排显示范例的两张盘。

</details>

<a id="capabilities"></a>

## 05　引擎能做什么

| 能力 | 做法 | 原代码 |
| :-- | :-- | :-- |
| 真太阳时 | 缺省打开，依出生地经度修正，回传修正前后的时间 | [pillars.ts](src/core/pillars.ts) |
| 历史时区与夏令时 | 传 IANA 时区名称即可查当年的偏移与夏令时，也可手动指定 | [dst-civil 测试](tests/dst-civil.test.ts) |
| 农历输入 | `calendarType: 'lunar'` 直接用农历生日排盘 | [types.ts](src/types.ts) |
| 换日规则 | 缺省午夜换日，可改子初（23:00）换日，夜子时另有测试 | [late-zi 测试](tests/late-zi-doctrine.test.ts) |
| 秒级起运 | `DAYUN_SECOND_V2` 算到秒，并附节气与出生的 UTC 时刻 | [dayun-timing.ts](src/core/dayun-timing.ts) |
| 地支关系 | 冲、六合、半合、三合、三会、刑、破、害 8 类，每次出现都保留，附固定编号 | [interactions.ts](src/core/interactions.ts) |
| 盘面字段 | 十神、藏干、纳音、旬空、十二长生 | [pillars.ts](src/core/pillars.ts) |
| 可追溯解读 | 感情章回传规则编号、规则版本与盘面依据 | [relationship.ts](src/readings/relationship.ts) |
| 格局判准 | 12 类月令格局与 16 类特殊格局 | [格局图鉴](corpus/ATLAS.md) |
| 与正式站一致 | 用 OpenFate.ai 正式环境的固定命例比对输出 | [app-parity 测试](tests/app-parity.test.ts) |

<a id="changelog"></a>

## 06　更新纪录

| 日期 | 版本 | 内容 |
| :-- | :-- | :-- |
| 2026‑12‑02 | README | 改为墨色封面与黑白图版，支持深色模式，加入「一字之差」古籍命例 |
| 2026‑11‑25 | 命盘搜索 | 上线命盘搜索索引与 28 类格局图鉴 |
| 2026‑11‑24 | SDK v2.2.0 | 13 章阅读器与大运练习 |
| 2026‑11‑23 | 命盘库 v2.1.0、SDK v2.1.0 | 古籍课程、从盘面写起的各章开头、六对同日异时命例、可追溯解读与双盘示范 |
| 2026‑11‑22 | 命盘库 v1.0.0、v2.0.0 | 首次公开命盘库，v2.0 扩到 1900–2026 年、1,112,328 笔 |
| 2026‑09‑20 | v2.0.0 | 地支关系改为每次出现都保留，添加秒级起运 `DAYUN_SECOND_V2` |
| 2026‑09‑16 | v1.1.3 | 历史夏令时改由 IANA 时区数据推算 |
| 2026‑07‑02 | v1.1.1–v1.1.2 | 修正夏令时偏移，补大运测试 |
| 2026‑06‑18 | v1.1.0 | 确定性排盘引擎：相同输入一定得到相同结果 |
| 2026‑03‑22 | v1.0.0 | 第一版 |

完整纪录见 [Releases](https://github.com/openfate-ai/bazi-engine/releases)。

<a id="scope"></a>

## 07　开源范围

这个仓库的引擎从 OpenFate.ai 的内核排盘程序抽出，正式站用同一套规则，`app-parity` 测试负责检查两边输出一致。

| 在这个仓库 | 留在 OpenFate.ai |
| :-- | :-- |
| 排盘引擎（MIT） | 付费完整报告 |
| 开放命盘库与原创解读（CC BY 4.0） | AI 对话与问答 |
| 28 类格局判准与图鉴 | 帐号、点数与会员 |
| 在线阅读器、命盘搜索与古籍课程 | 紫微斗数、西洋占星等其他系统 |
| 全部测试与重建命盘库的脚本 | |

<a id="credits"></a><a id="改規則再跑一次"></a>

## 08　勘误、贡献与授权

欢迎提 Issue 与 Pull Request。流程与检查清单在 [CONTRIBUTING.md](CONTRIBUTING.md)，社群守则在 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

**修改解读规则**时，请更新规则版本，并附两个命例。一张应选到新规则，另一张应保留原来的建议。[感情章规则](src/readings/relationship.ts) · [回归命例](tests/relationship-reading.test.ts)

<details>
<summary>从项目根目录重跑与建置</summary>

```sh
npm ci
npm test
npm run build
npm run build:pages
```

</details>

教材勘误请写明课名与原书页次。遇到不同版本的异文，可附两个版本的页次与所指干支。排盘差异请附可重现的出生输入、时区、经度、换日与起运设置，以及修改前后的结果。[教材勘误表][course-issue] · [回报排盘问题][issues] · [本页图版原稿](learn/figures/plates.html)

<a id="授權與引用"></a>

引擎代码采 [MIT](LICENSE)。命盘库与原创解读采 [CC BY 4.0][cc]，可商用及改作。请列出 作者 OpenFate 与来源链接，附上授权并注明修改内容。[数据授权与署名范例](corpus/DATASET-LICENSE.md)

> 数据源：OpenFate《开放八字命盘库》，[成稿版 v2.1.0][release]，采 [CC BY 4.0][cc] 授权。

<a id="about"></a>

## 09　关于与联系

**理念**　八字的每一步都该查得到出处：哪条规则、哪个版本、看了盘上哪几个字。所以引擎、判准、命盘库和古籍对照都公开，任何人都能重算、挑错、改写。

**技术组成**　TypeScript SDK（npm `@openfate/bazi-engine`）· Python 3 重建与验证脚本 · GitHub Pages 静态阅读器 · [OpenFate MCP][mcp]（在 Claude、Cursor 等 AI 客户端查盘）

**联系**　问题与建议请开 [GitHub Issue][issues]。产品与合作请见 [OpenFate.ai](https://openfate.ai/zh-hans?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine)。

[回本页目录](#contents) · [在线读盘][library] · [繁體中文](README.md) · [English](README.en.md)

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
[chart-cta]: https://openfate.ai/zh-hans/bazi-chart?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine
[v1-release]: https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v1.0.0
