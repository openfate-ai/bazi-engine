<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hero-en-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hero-en-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hero-en-dark.webp">
  <img src="learn/figures/hero-en.webp" width="100%" alt="OpenFate Bazi Engine (子平八字). True Solar Time, 28 patterns, 1.11 million chart records. npm install @openfate/bazi-engine">
</picture>

<p align="center">
  <a href="https://www.npmjs.com/package/@openfate/bazi-engine"><img alt="npm" src="https://img.shields.io/npm/v/@openfate/bazi-engine?style=flat-square&label=npm&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/openfate-ai/bazi-engine/ci.yml?branch=main&style=flat-square&label=tests&labelColor=0e0e0d&color=eaeaea"></a>
  <a href="LICENSE"><img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="corpus/DATASET-LICENSE.md"><img alt="Data: CC BY 4.0" src="https://img.shields.io/badge/data-CC%20BY%204.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
  <a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0"><img alt="Corpus v2.1.0" src="https://img.shields.io/badge/corpus-v2.1.0-eaeaea?style=flat-square&labelColor=0e0e0d"></a>
</p>

<p align="center"><a href="https://openfate-ai.github.io/bazi-engine/library/"><strong>Read a chart</strong></a>　·　<a href="https://openfate-ai.github.io/bazi-engine/library/atlas/">Explore 28 patterns</a>　·　<a href="https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v2.1.0">Download the corpus</a>　·　<a href="#developer">Developer guide</a>　·　<a href="README.md">繁體中文</a>　·　<a href="README.zh-Hans.md">简体中文</a></p>

<p align="center"><em>Every calculation rule is public: check it, change it, and recompute the whole corpus.</em></p>

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/stats-en-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/stats-en-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/stats-en-dark.webp">
  <img src="learn/figures/stats-en.webp" width="100%" alt="1,112,328 chart records, 14,460,264 reading chapters, 28 pattern rules, sampled daily from 1900 to 2026.">
</picture>

Calculate the Four Pillars in TypeScript or open a chart in your browser. The public corpus contains **1.11 million chart records and 14.46 million reading chapters** in Traditional Chinese. Each passage points back to the chart features it uses. To see your own chart, enter your birth time at [OpenFate][chart-cta].

<p><a id="one-character"></a><a id="which-of-these-charts-did-ren-tieqiao-call-his-own"></a>
<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/one-character-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/one-character-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/one-character-dark.webp">
  <img src="learn/figures/one-character.webp" width="100%" alt="One Character Apart. Two charts from Ren Tieqiao’s commentary, in year, month, day and hour order. Chart A reads 癸丑, 戊午, 丙午, 壬辰. Chart B reads 癸巳, 戊午, 丙午, 壬辰. Only the year branch changes, from 丑 to 巳.">
</picture></p>

<details>
<summary><strong>Which chart did Ren Tieqiao call his own?</strong> Read his answer.</summary>

Chart B. In his commentary on *Di Tian Sui* (《滴天髓闡微》), Ren looked at the year stem 癸 (water) and the month stem 戊 (earth). In Chart A, he wrote, the damp earth of 丑 retained water, so the stems combined without transforming. In his own chart, 巳 strengthened fire. He read the same combination as transforming into fire. [Ren’s commentary, 官殺, under 四曰合官留殺格](https://zh.wikisource.org/zh-hant/滴天髓闡微#二十一、官杀)

| Chart | Year | Month | Day | Hour |
| --- | --- | --- | --- | --- |
| A | 癸**丑** | 戊午 | 丙午 | 壬辰 |
| B | 癸**巳** | 戊午 | 丙午 | 壬辰 |

</details>

Two modern dates reproduce the Four Pillars Ren recorded for himself. Both examples use 08:30 civil time at 120° east, UTC+8, with True Solar Time correction. [June 24, 1953][ren1953] · [June 9, 2013][ren2013]

<a id="dataset"></a>

| Corpus edition | Birth inputs | Distinct pillars | Reading chapters | Annual observations | Years |
| :-- | --: | --: | --: | --: | :-- |
| **[v2.1.0][release]** (2026‑11‑23) | **1,112,328** | **402,736** | **14,460,264** | **100,092,240** | 1900–2026 |
| [v1.0.0][v1-release] (2026‑11‑22) | 850,296 | 340,343 | 13 technical segments per chart | — | 1930–2026 |
| Change | +30.8% | +18.3% | 13 everyday-life chapters | new | 30 more years |

The median sample carries about 10,834 Chinese characters of readings (308 sampled, range 10,098–11,377). v2.1 rewrote every chapter opening: across 132 adjacent-hour career comparisons, pairs with different advice went from 0 in v2.0 to 74. [Edition manifest][manifest]

<a id="contents"></a><a id="start-here"></a>

| Section | What you'll find |
| :-- | :-- |
| [**01　Classics and patterns**](#guide) | Classical cases read against 28 pattern rules |
| [**02　Worked readings**](#readings) | Same birthday, different hour: what changes |
| [**03　Chart archive**](#archive) | 1.11M records, 1900–2026, offline-ready |
| [**04　Developer guide**](#developer) | TypeScript SDK, rule IDs and MCP |
| [**05　What the engine does**](#capabilities) | True Solar Time, historical DST, day boundary, second-level Da Yun, branch relations |
| [**06　Changelog**](#changelog) | Releases from March to December 2026 |
| [**07　Open-source scope**](#scope) | What lives here and what stays on OpenFate.ai |
| [**08　Corrections, contributing and licensing**](#credits) | How to report, change rules and cite |
| [**09　About and contact**](#about) | Mission, stack and how to reach us |

<a id="guide"></a><a id="learn-to-read-a-chart"></a>

## 01　Classics and chart patterns

Shen Xiaozhan’s *Zi Ping Zhen Quan* (《子平真詮》) starts with the month branch. Find the Heavenly Stems hidden there, then look for the same characters among the visible year, month and hour stems. The field guide pairs the classical treatment with worked charts and gives page references for the passages it cites. [English field guide](learn/en.md) · [Editions and page references](learn/sources.md)

### How one hidden stem changes a classification

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/hidden-stems-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/hidden-stems-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/hidden-stems-dark.webp">
  <img src="learn/figures/hidden-stems.webp" width="100%" alt="March 12, 1903. At 00:30 the 甲子 hour branch holds 癸 alone and the chart matches the rule. At 02:30 the 乙丑 hour branch holds 己, 癸 and 辛. The hidden 己 roots the Day Master.">
</picture>

In both charts for March 12, 1903, the first three pillars are 癸卯, 乙卯 and 己亥. At 00:30 the hour pillar is 甲子. Its branch 子 holds only 癸, and none of the four branches contains a peer or resource for the 己 Earth Day Master. At 02:30 the hour pillar becomes 乙丑. The stem 己 hidden in 丑 gives the Day Master a root. Both charts have four qualifying Officer or Seven Killings positions out of seven. Only the first passes the atlas rule for 從殺格.

Of **556,164 birth time slots**, 19 meet this version of the rule, representing 14 distinct Four Pillars combinations. Each of the atlas’s **12 month categories and 16 special patterns** includes a rule, a matching chart and a near miss. You can also filter by branch relation or luck-cycle timing. [Compare the two charts][follow] · [Browse the atlas][atlas] · [Rules and reproducibility](corpus/ATLAS.md)

- ***Zi Ping Zhen Quan* (《子平真詮》).** Which stems hidden in the month branch also appear above it? How does the text handle a branch that both combines and clashes? [Source pages](learn/sources.md)
- ***Qiong Tong Bao Jian* (《窮通寶鑑》).** Two autumn Xin Metal charts differ only in their hour pillar. The book prints the hour first. Line up its cases with a modern chart. [Classical and modern examples](learn/schools.md)
- ***San Ming Tong Hui* (《三命通會》).** A 甲 Wood day sees 辛 Metal as its Direct Officer. Where does 辛 appear in the January 1, 1900 chart if all four visible stems lack it? [Worked chart](learn/reading-pillars.md)
- **Ren’s commentary on *Di Tian Sui* (《滴天髓闡微》).** Which difference between his two charts changed his reading of the same stem combination? [Revisit the opening case](#one-character)

The seven lessons lead up to luck cycles and annual readings. Try an unseen chart before opening the answer. [Course in Traditional Chinese](learn/README.md) · [Three practice charts](learn/practice.md) · [Illustrated exercises](learn/reader-pilot/lessons.md)

<a id="readings"></a><a id="how-the-birth-hour-changes-a-reading"></a>

## 02　What changes when the birth hour moves?

On August 15, 1997, the first three pillars are 丁丑, 戊申 and 己丑. Both examples use the female input, 120° east, UTC+8, True Solar Time and the 23:00 day boundary. Moving the birth time from 08:30 to 12:30 changes the hour pillar and the question in the relationship chapter.

**08:30 · 戊辰.** The day and hour branches, 丑 and 辰, form a destruction (相破). Two people agreed to take turns buying groceries. The weekend comes and the fridge is empty. Where did the handoff break down?

**12:30 · 庚午.** The day and hour branches, 丑 and 午, form a harm (相害). Someone bought the groceries and also invited friends to dinner. Which part of the decision did the other person want to make for themselves?

OpenFate wrote these scenarios for the selected rules. Open the evidence beneath either passage to see the branches and their relationship. [Compare the full readings][compare] · [Calculate your chart][chart] · [Reading rule](src/readings/relationship.ts)

<details>
<summary>See the pillars and the comparison reader for 1997</summary>

<div>
<a href="https://openfate-ai.github.io/bazi-engine/compare/"><picture>
  <source media="(max-width: 600px)" srcset="learn/cover-mobile.webp">
  <img src="learn/cover.webp" alt="August 15, 1997. The first three pillars stay 丁丑, 戊申 and 己丑. Changing the birth time from 08:30 to 12:30 changes the hour pillar from 戊辰 to 庚午. Open the comparison." width="100%">
</picture></a>
</div>

[![Comparison reader showing both relationship chapters and their chart evidence.](learn/relationship-comparison.webp)](https://openfate-ai.github.io/bazi-engine/compare/)

</details>

### Two charts with a clash and a combination

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/branch-pairs-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/branch-pairs-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/branch-pairs-dark.webp">
  <img src="learn/figures/branch-pairs.webp" width="100%" alt="October 18, 1991. At 06:30 the hour 卯 combines with the month 戌 and clashes with the day 酉. At 08:30 the hour 辰 clashes with the month and combines with the day.">
</picture>

In the October 18, 1991 examples, the 06:30 hour branch 卯 combines with the month 戌 and clashes with the day 酉. At 08:30, the hour branch 辰 clashes with the month and combines with the day. The branch names are enough to spot each pair. Their positions tell you which part of the chart it involves. [Original diagram](learn/relationship-map.png) · [Worked lesson](learn/interactions.md) · [Compare the career chapters][career-reader]

The online reader keeps the chapter and comparison hour in the URL. The chapters and exercises are in Traditional Chinese. [Full career readings](learn/career-readings.md) · [Six pairs of sample readings](learn/reader-pilot/readings.md)

<a id="one-set-of-pillars-two-different-luck-cycles"></a>

### The same pillars, nearly four years between onset dates

Both 08:30 records for that date resolve to 08:44:40 True Solar Time and the pillars 辛未, 戊戌, 辛酉 and 壬辰. Change the sex input used by the traditional direction rule and the calculation counts from the birth instant toward a different solar term.

| Direction input | Term used | First cycle and onset (UTC+8) |
| --- | --- | --- |
| Female | Forward to Start of Winter (立冬) | 己亥, October 6, 1998 |
| Male | Back to Cold Dew (寒露) | 丁酉, November 14, 1994 |

On July 1, 2026, both records have the annual pillar 丙午. The female record is in the 辛丑 cycle, the male record in 甲午. Keep the full birth ID when joining records to distinguish the two timelines. [Worked timings](learn/luck-direction.md) · [Annual comparison](learn/annual-reading.md) · [Luck-cycle exercise][practice]

<a id="archive"></a><a id="offline-corpus"></a>

## 03　The open chart archive

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/sampling-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/sampling-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/sampling-dark.webp">
  <img src="learn/figures/sampling.webp" width="100%" alt="Corpus v2.1.0. Sampling 12 times a day from 00:30 to 22:30 across 46,347 days gives 556,164 time slots. Two direction inputs per slot give 1,112,328 chart records.">
</picture>

The frozen edition covers **January 1, 1900 through November 22, 2026**. It samples 12 times a day, from 00:30 to 22:30, at UTC+8, 120° east, with no daylight saving time. Each time has two sex inputs for luck-cycle direction. The **1,112,328 records** contain **402,736 distinct Four Pillars combinations**. [Dataset guide](corpus/README.md)

Every record has 13 life chapters with five scenario questions each. The **14,460,264 chapters** can share natal text across equivalent charts. Each resolved onset has 90 midyear observations, for a total of **100,092,240 annual projections**. [Read a complete record](corpus/examples/1991-10-18T08-30-female.md) · [Counts and checksums by year][manifest]

### Find a chart by its features

The browser and the dependency-free Node CLI use the same index. At **75,159 time slots** a pillar both combines and clashes. In **391,676 pairs** the two onset dates differ by at least 1,096 days. **96 slots (192 records)** meet the solar-term boundary condition. The three groups can overlap. [Search the corpus][search] · [Index definitions](corpus/PATTERNS.md)

[Two career chapters][career-case] · [Two onset dates][luck-case] · [Forty seconds past a solar term][boundary-case]

<a id="download-year"></a><a id="download-one-year"></a>

### Download one year in about 4.8 MB

Open the [offline reader][offline] (242 KB) and load the [1991 chart file][year1991] (4.57 MB). Select October 18, 08:30, female. The reader shows 辛未, 戊戌, 辛酉 and 壬辰. To download both files from a terminal, run the command below.

```sh
gh release download corpus-v2.1.0 --repo openfate-ai/bazi-engine \
  --pattern reader.html --pattern 1991.jsonl.gz --dir openfate-1991
```

The same year’s [life chapters][book1991] are 4.80 MB. Its [annual observations][annual1991] are 8.87 MB. Join the JSON Lines records on their birth ID. [Files for all years][release]

| Full archive | Size | Contents |
| --- | ---: | --- |
| [Core][core] | 590 MB | Chart fields, tags, 13 technical readings, offline reader and lookup tools |
| [Books][books] | 616 MB | The 13 life chapters with their scenarios, selection conditions and evidence |
| [Yearbooks][years] | 1.12 GB | Midyear observations with annual pillars and chart references |

The archives extract to the same directory. Sizes use decimal units.

<details>
<summary>Read a record by birth ID with Python</summary>

Run this in the folder containing <code>1991.jsonl.gz</code>. It uses the Python 3 standard library.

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

For model evaluation, group records by Four Pillars combination before splitting the dataset to keep shared natal text in the same split. [Lookup tool](corpus/lookup.py) · [Fields and reproduction instructions](corpus/README.md)

</details>

<a id="what-the-release-verifies"></a>

<details>
<summary>Check text volume, calendar conversion and timing boundaries</summary>

| Measure | Published result |
| --- | --- |
| Reading length | Across 308 sampled records, the 13 chapters had a median of 10,834 Han characters per record, ranging from 10,098 to 11,377. The full edition counts 72,301,320 scenario questions across records. [Sample IDs and counts][manifest] · [Counting script](corpus/audit-volume.mjs) |
| Lunar calendar | On all 46,347 dates, the 12:30 sample matched the reference lunar year, month, day and leap-month flag. The audit used Purple Mountain Observatory data for 1900 and Hong Kong Observatory tables from 1901. [Calendar audit][calendar] |
| Timing boundaries | For 192 records, the birth instant and the solar-time chart fall on opposite sides of a term boundary. Their natal chapters are present and their annual lists are empty. [The 1932 example](learn/solar-term.md) |
| Hour-sensitive openings | Of 132 adjacent-hour pairs in the published comparison, 74 selected different opening career advice in v2.1.0. [Opening comparison][openings] · [Reader feedback and study method](learn/reader-pilot/README.md) |

</details>

<a id="developer"></a><a id="reproduce-the-example"></a>

## 04　Developer guide

Calculate a chart locally and retrieve its relationship chapter, rule ID and evidence. The live reading is in Traditional Chinese and runs without an API key. [npm package][npm] · [SDK checks][ci] · [Install the MCP server for Claude or Cursor][mcp-install]

```sh
npm install @openfate/bazi-engine@^2.1.0
```

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="learn/figures/rule-trace-small-dark.webp">
  <source media="(max-width: 700px)" srcset="learn/figures/rule-trace-small.webp">
  <source media="(prefers-color-scheme: dark)" srcset="learn/figures/rule-trace-dark.webp">
  <img src="learn/figures/rule-trace.webp" width="100%" alt="August 15, 1997 at 08:30. The destruction rule is day-hour-destruction. Its evidence reference /interactions/1/id has the value DESTRUCTION:day:丑|hour:辰.">
</picture>

For the 08:30 chart, the SDK returns `day-hour-destruction`. Its evidence points to `/interactions/1/id` in the supplied chart, with the value `DESTRUCTION:day:丑|hour:辰`. At 12:30 the selected rule changes to `day-hour-harm`. This example prints both receipts.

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

The live SDK defaults to a midnight day boundary and the legacy onset calculation. Keep both explicit settings in this example to reproduce the two readings. [Selection rule](src/readings/relationship.ts) · [Regression charts](tests/relationship-reading.test.ts)

### Choose a version

| Task | Entry point |
| --- | --- |
| Calculate from a civil birth time and location | [SDK v2.2.0][sdk-rel] supports IANA time zones and explicit numeric offsets. The second-resolution onset includes the instants, direction and rounding policy. |
| Reproduce the published 13 chapters | [Corpus v2.1.0][release] pins its chart dependency at SDK 2.0.0. SDK 2.2.0 includes that pinned corpus runtime in `dist/corpus.mjs`. |
| Read a chart from an AI client | [OpenFate MCP][mcp] exposes the live engine and relationship chapter with rule IDs and evidence. |

<details>
<summary>Read a published career chapter in JavaScript</summary>

Supply the complete birth ID from the archive.

```js
import { readCorpusChapter } from '@openfate/bazi-engine/dist/corpus.mjs';
const { chart, chapter } = readCorpusChapter('1991-10-18T08:30:00+08:00/female', 'work');
console.log(chart.fourPillars, chapter.parts[0].text, chapter.parts[0].ref);
```

</details>

### API reference

<a id="calculatebazichartinput-baziinput-bazichart"></a>

**`calculateBaziChart(input: BaziInput): BaziChart`** returns the pillars, their calendar context and the policies applied to the calculation.

| Chart field | What it contains |
| --- | --- |
| `pillars`, `dayMaster` | Year, month, day and hour. Each pillar retains stem, branch and element, plus Ten Gods, hidden stems, Na Yin, Xun, void branches and growth stage. The Day Master includes element, polarity and pinyin. |
| `daYun`, `interactions` | Nine major luck cycles with start year, age and versioned timing. Raw branch relations preserve every pillar occurrence. |
| `solarTimeInfo`, `calendar`, `metadata` | True Solar Time details (null if disabled), civil and calculation dates, lunar date, zodiac, timezone, DST and day boundary. |

<a id="readbazirelationshipchart-relationshipreading"></a>

**`readBaziRelationship(chart): RelationshipReading`** returns the title, body, practice, rule ID, rules version and evidence. Read `otherRelations` for coexisting day–hour relations. With no birth hour, the hour pillar stays null and the result has `status: 'unknown-hour'`.

<a id="generatepillarsfromsolar-pillarresult"></a>

**`generatePillarsFromSolar(...): PillarResult`** generates pillars after you have applied your own time correction. [SDK entry point](src/index.ts) · [Pillar calculations](src/core/pillars.ts)

<a id="lunar-calendar-input"></a>

<details>
<summary>Lunar calendar input</summary>

```typescript
const chart = calculateBaziChart({
  year: 1998, month: 10, day: 25,  // Lunar date
  calendarType: 'lunar',
  hour: 12, gender: 'male', longitude: 116.39, timezone: 8,
});
// Automatically converts to Solar 1998-12-13 before calculating
```

</details>

<a id="configuration"></a>

<details>
<summary>True Solar Time, historical offsets and day boundaries</summary>

```typescript
calculateBaziChart({
  // ...
  enableTrueSolarTime: true,        // default: true (requires longitude)
  dayBoundaryMode: 'MIDNIGHT_00',   // 'MIDNIGHT_00' (default) or 'ZI_HOUR_23' (traditional)
  calendarType: 'solar',            // 'solar' (default) or 'lunar'
  timezoneId: 'Asia/Shanghai',      // Preferred for historical civil-time rules
  // Or provide the complete explicit pair: timezone: 8, dstOffset: 1
  daYunTimingVersion: 'DAYUN_SECOND_V2', // opt in; legacy timing remains the default
});
```

If a `timezoneId` is present and either numeric offset is omitted, the IANA zone determines the historical standard offset and DST adjustment. A complete numeric `timezone` and `dstOffset` pair takes precedence. With a birth hour, `metadata.dstOffset` reports the resolved DST value even when True Solar Time is disabled.

</details>

<a id="versioned-da-yun-onset"></a>

<details>
<summary>Da Yun onset and the timing receipt</summary>

`LEGACY_SHICHEN_V1` is the default. Choose `DAYUN_SECOND_V2` to measure the physical interval from birth to the applicable Jie boundary. It converts three days to one year at second resolution.

```typescript
const chart = calculateBaziChart({
  year: 2001, month: 7, day: 2, hour: 3, minute: 14,
  gender: 'male', longitude: 112.6986, timezoneId: 'Asia/Shanghai',
  dayBoundaryMode: 'ZI_HOUR_23',
  daYunTimingVersion: 'DAYUN_SECOND_V2',
});

console.log(chart.daYun.startDate); // 2010-03-23 19:14:00
console.log(chart.daYun.timing);    // birth/Jie UTC instants, interval, policy, rounding
```

V2 rejects ambiguous or nonexistent IANA wall times. If the birth time, timezone or Jie lookup is unavailable, the legacy scalar fields remain available and `daYun.timing` gives `status: 'UNAVAILABLE'`, a reason and `fallbackVersion: 'LEGACY_SHICHEN_V1'`. Check that receipt before reporting an exact onset. IANA resolution is labeled `HOST_INTL`. For a frozen offset, supply the complete numeric pair. [Onset calculation](src/core/dayun-timing.ts)

</details>

<a id="detectinteractionsnatal-annualbranchorcontext-branchinteraction"></a>

<details>
<summary>detectInteractions, coexisting relations and v2 migration</summary>

**`detectInteractions(natal, annualBranchOrContext?): BranchInteraction[]`** accepts natal branches and optional Da Yun or annual (太歲) branches. The original annual-string argument still works. For an unknown birth time, omit the hour or pass an empty string. Empty slots drop out. Invalid non-empty branches throw `RangeError`.

```typescript
const relationships = detectInteractions(
  { year: '申', month: '寅', day: '申' },
  { dayunBranch: '申', annualBranch: '子' },
);
// Three distinct 寅申 clashes: year/month, month/day, month/dayun.
```

- All distinct pairs and full groups are retained. Three 午 occurrences produce three self-punishment pairs, four produce six. These counts identify occurrences and carry no independent penalty weights.
- The eight types are `CLASH`, `COMBINATION_2`, `COMBINATION_HALF`, `TRINE`, `DIRECTIONAL`, `PUNISHMENT`, `DESTRUCTION` and `HARM`.
- Half trines require the central branch. The eight pairs are 申子、子辰、寅午、午戌、亥卯、卯未、巳酉、酉丑. The endpoints 申辰 alone do not qualify. Half trines remain visible alongside a full trine. Count their overlap only once when applying your own model.
- The three-branch punishments 寅巳申 and 丑戌未 require all three branches. 子卯 and the 辰、午、酉、亥 self-punishments use distinct pairs. This profile covers full three-branch groups.
- Each `branches[i]` belongs to `pillars[i]`. Roles follow `year`, `month`, `day`, `hour`, `dayun`, `annual`. IDs include type and occurrence, for example `CLASH:year:申|month:寅`. Results sort by type, then role order, independently of input property order.
- Combinations have `transformationStatus: 'NOT_EVALUATED'`. Other types receive `'NOT_APPLICABLE'`. Half and full trines and directional groups expose elemental affinity in `targetElement`. Full trines and directional groups also retain the legacy `resultElement` alias. Half trines and 六合 omit `resultElement`. These fields record affinity only. The branch detector leaves strength, weights, transformation, classical pattern judgments and life outcomes to the caller.

Version 2 requires `id` and `transformationStatus`, types `pillars` as a role union, adds an `InteractionType` member and removes the former 六合 `resultElement`. For a v1 consumer, review exhaustive switches and any assumption of one result per pair or a fixed array position. Store by stable ID, and account for overlapping occurrences before assigning weights. [Branch relation implementation](src/core/interactions.ts)

</details>

The corpus has separate sources for its [chapter openings](corpus/chapter-openings.mjs), [work scenarios](corpus/cases-work.mjs) and [annual observations](corpus/yearbook.mjs). Join passages to their chart references using the full birth ID.

<details>
<summary>Run the comparison on your own computer</summary>

To run the comparison page locally, clone this repository, run `npm ci` and `npm run build:pages` in its root, then run `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs`. Open `http://127.0.0.1:8000/compare/` in your browser.

</details>

<a id="capabilities"></a>

## 05　What the engine does

| Capability | How it works | Source |
| :-- | :-- | :-- |
| True Solar Time | On by default; corrects by birth longitude and returns both clock and solar time | [pillars.ts](src/core/pillars.ts) |
| Historical timezones and DST | Pass an IANA timezone name to get that date's offset and DST, or set them explicitly | [dst-civil tests](tests/dst-civil.test.ts) |
| Lunar input | `calendarType: 'lunar'` accepts a lunar birthday | [types.ts](src/types.ts) |
| Day boundary | Midnight by default, or switch to 23:00 (子初); late-zi hours have their own tests | [late-zi tests](tests/late-zi-doctrine.test.ts) |
| Second-level Da Yun onset | `DAYUN_SECOND_V2` computes to the second and returns the UTC instants it used | [dayun-timing.ts](src/core/dayun-timing.ts) |
| Branch relations | Clash, six combinations, half combinations, trines, directional sets, punishment, destruction, harm; every occurrence kept with a stable ID | [interactions.ts](src/core/interactions.ts) |
| Chart fields | Ten Gods, hidden stems, Na Yin, void branches, twelve growth stages | [pillars.ts](src/core/pillars.ts) |
| Traceable readings | The relationship chapter returns rule ID, rules version and evidence | [relationship.ts](src/readings/relationship.ts) |
| Pattern rules | 12 month-command patterns and 16 special patterns | [Pattern atlas](corpus/ATLAS.md) |
| Production parity | Outputs are checked against fixed cases from OpenFate.ai production | [app-parity tests](tests/app-parity.test.ts) |

<a id="changelog"></a>

## 06　Changelog

| Date | Version | What changed |
| :-- | :-- | :-- |
| 2026‑12‑02 | README | Ink cover, black-and-white figures, dark mode, the One Character Apart case |
| 2026‑11‑25 | Chart search | Chart-pattern search index and the 28-pattern atlas |
| 2026‑11‑24 | SDK v2.2.0 | 13-chapter reader and Da Yun practice |
| 2026‑11‑23 | Corpus v2.1.0, SDK v2.1.0 | Classical lessons, chart-led chapter openings, six same-day/different-hour pairs, traceable readings and the two-chart demo |
| 2026‑11‑22 | Corpus v1.0.0, v2.0.0 | First public corpus; v2.0 extends to 1900–2026 and 1,112,328 records |
| 2026‑09‑20 | v2.0.0 | Every branch-relation occurrence kept; second-level Da Yun onset `DAYUN_SECOND_V2` |
| 2026‑09‑16 | v1.1.3 | Historical DST derived from IANA timezone data |
| 2026‑07‑02 | v1.1.1–v1.1.2 | DST offset fix and Da Yun tests |
| 2026‑06‑18 | v1.1.0 | Deterministic engine: the same input always gives the same chart |
| 2026‑03‑22 | v1.0.0 | First release |

Full history: [Releases](https://github.com/openfate-ai/bazi-engine/releases).

<a id="scope"></a>

## 07　Open-source scope

The engine in this repository is extracted from the OpenFate.ai core. Production uses the same rules, and the `app-parity` tests check that both give the same output.

| In this repository | Stays on OpenFate.ai |
| :-- | :-- |
| Calculation engine (MIT) | Paid full reports |
| Open corpus and original readings (CC BY 4.0) | AI chat and Q&A |
| 28 pattern rules and the atlas | Accounts, points and membership |
| Online reader, chart search and classical lessons | Zi Wei Dou Shu, Western astrology and other systems |
| All tests and the corpus rebuild scripts | |

<a id="credits"></a><a id="contributing"></a>

## 08　Corrections, contributing and licensing

Issues and pull requests are welcome. The workflow and checklist are in [CONTRIBUTING.md](CONTRIBUTING.md); community standards are in [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

A reading rule change should include a chart that selects the new rule and a second chart that keeps its original advice. Update the rules version. From the project root, run `npm ci`, `npm test`, `npm run build` and `npm run build:pages`. [Tests](tests) · [Reading rules](src/readings/relationship.ts)

For a calendar discrepancy, include the civil input, timezone, longitude, day boundary and Da Yun timing version. For a source correction, name the lesson, edition and page. If two editions differ, include both passages. [Report an issue][issues] · [Course corrections][course-issue] · [Editable figures](learn/figures/plates.html)

<a id="license"></a>

The code is available under [MIT](LICENSE). The chart data and original readings use [CC BY 4.0][cc], which permits commercial reuse and adaptation. Credit OpenFate, link to the source and license, and identify any changes. [Dataset attribution](corpus/DATASET-LICENSE.md)

<a id="about"></a>

## 09　About and contact

**Mission**　Every step of a Bazi reading should be traceable: which rule, which version, which characters on the chart. So the engine, the rules, the corpus and the classical cross-references are all public, for anyone to recompute, challenge or rewrite.

**Stack**　TypeScript SDK (npm `@openfate/bazi-engine`) · Python 3 rebuild and audit scripts · static reader on GitHub Pages · [OpenFate MCP][mcp] for Claude, Cursor and other AI clients

**Contact**　Questions and suggestions: open a [GitHub issue][issues]. Product and partnerships: [OpenFate.ai](https://openfate.ai/en?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine).

[Back to contents](#contents) · [Read a chart][library] · [繁體中文](README.md) · [简体中文](README.zh-Hans.md)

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
[openings]: https://github.com/openfate-ai/bazi-engine/releases/download/corpus-v2.1.0/opening-comparison.json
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
[chart]: https://openfate.ai/en/bazi-chart
[chart-cta]: https://openfate.ai/en/bazi-chart?utm_source=github&utm_medium=readme&utm_campaign=bazi_engine
[v1-release]: https://github.com/openfate-ai/bazi-engine/releases/tag/corpus-v1.0.0
