# 參與貢獻 · Contributing

[繁體中文](#繁體中文) · [English](#english)

## 繁體中文

謝謝你願意幫忙。這個倉庫收三種貢獻：排盤差異、教材勘誤、解讀規則修改。

### 1. 回報排盤差異

請開 [Issue](https://github.com/openfate-ai/bazi-engine/issues)，附上能重現的資料：

- 出生的民用時間與日期，國曆或農曆
- 時區（IANA 名稱，例如 `Asia/Taipei`），或時區偏移加夏令時
- 出生地經度，是否開啟真太陽時
- 換日設定（`MIDNIGHT_00` 或 `ZI_HOUR_23`）與起運版本（`LEGACY_SHICHEN_V1` 或 `DAYUN_SECOND_V2`）
- 你預期的結果、引擎給的結果，以及依據（萬年曆、古籍或其他軟體）

### 2. 教材勘誤

請用 [教材勘誤表](https://github.com/openfate-ai/bazi-engine/issues/new?template=reading-course-review.yml)，寫明課名、原書版本與頁次。不同版本有異文時，附上兩個版本的頁次與所指干支。

### 3. 修改解讀規則

- 更新規則版本號
- 附兩個命例：一張應選到新規則，另一張應保留原本的建議
- 測試放在 [`tests/`](tests)，例如 [`relationship-reading.test.ts`](tests/relationship-reading.test.ts)

### 送出 Pull Request 前

```sh
npm ci
npm test
npm run build
npm run build:pages
```

四個指令都通過再送出。一個 Pull Request 只改一件事，說明裡寫清楚改了什麼、為什麼改。

### 授權

送出的程式碼採 [MIT](LICENSE)，資料與解讀採 [CC BY 4.0](corpus/DATASET-LICENSE.md)。參與本專案請遵守 [行為準則](CODE_OF_CONDUCT.md)。

## English

Thanks for helping. This repository takes three kinds of contributions: calculation discrepancies, course corrections and reading-rule changes.

### 1. Report a calculation discrepancy

Open an [issue](https://github.com/openfate-ai/bazi-engine/issues) with a reproducible input:

- Civil birth date and time, solar or lunar
- Timezone (an IANA name such as `Asia/Taipei`) or offset plus DST
- Birth longitude and whether True Solar Time is on
- Day boundary (`MIDNIGHT_00` or `ZI_HOUR_23`) and Da Yun timing version (`LEGACY_SHICHEN_V1` or `DAYUN_SECOND_V2`)
- The result you expected, the result the engine gave, and your source (a perpetual calendar, a classical text or other software)

### 2. Course corrections

Use the [course correction form](https://github.com/openfate-ai/bazi-engine/issues/new?template=reading-course-review.yml). Name the lesson, the edition and the page. If two editions differ, include both pages and the stems and branches each refers to.

### 3. Change a reading rule

- Bump the rules version
- Add two charts: one that selects the new rule and one that keeps its original advice
- Put tests in [`tests/`](tests), for example [`relationship-reading.test.ts`](tests/relationship-reading.test.ts)

### Before you open a pull request

```sh
npm ci
npm test
npm run build
npm run build:pages
```

All four must pass. Keep one change per pull request and explain what changed and why.

### Licensing

Code contributions are released under [MIT](LICENSE); data and readings under [CC BY 4.0](corpus/DATASET-LICENSE.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).
