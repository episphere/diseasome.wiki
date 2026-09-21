# PGS Catalog SDK

Namespace: `sdk.pgs`
Wrappers: [`src/sdk/pgsSdk.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/pgsSdk.js) (browser),
[`src/sdk/pgs_node.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/pgs_node.js) (Node)

Both wrappers re-export the upstream
[`pgs_catalog_sdk`](https://lorenasandoval88.github.io/pgs_catalog_sdk/) so all
PGS Catalog imports are centralized:

- Browser wrapper imports from `https://lorenasandoval88.github.io/pgs_catalog_sdk/dist/sdk.mjs`
- Node wrapper imports from the npm package `pgs_catalog_sdk/cloud_sdk.mjs`
  (where upstream `getTxts` is aliased to `getPgsTxt`)

---

## Metadata

### `fetchAllScores()`

Fetches metadata for every score in the PGS Catalog. This backs the catalog table
in the app's "Polygenic Scores" tab.

```js
const scores = await sdk.pgs.fetchAllScores();
scores[0];
// { id: 'PGS000001', name: 'PRS77_BC', trait_reported: 'Breast cancer',
//   variants_number: 77, date_release: '2019-10-14', ... }
```

### `fetchSomeScores(ids)`

Fetches metadata for a specific list of PGS IDs. Returns `{ scores: [...] }`.
Used when a user pastes PGS IDs directly into the app.

```js
const { scores } = await sdk.pgs.fetchSomeScores(["PGS000001", "PGS000004"]);
```

### `fetchTraits()`

Fetches trait (EFO) metadata used to populate the trait dropdown.

### `getScoresPerTrait()` / `getScoresPerCategory()`

Return scores pre-grouped by reported trait and by trait category respectively.
These power the two-level trait/category filters in the catalog UI.

---

## Scoring files

### `getPgsTxt(pgsId)`

**The main scoring-file loader.** Fetches the harmonized scoring file
(`PGS######_hmPOS_GRCh37.txt`), parses it, and caches the result.

```js
const pgs = await sdk.pgs.getPgsTxt("PGS000004");

pgs.meta.pgs_id;          // 'PGS000004'
pgs.cols;                 // includes hm_chr, hm_pos, effect_allele, other_allele, effect_weight
pgs.dt.length;            // 313
```

Returns a parsed scoring file — see
[Data Structures](Data-Structures#parsed-pgs-scoring-file). Some upstream
versions return an array; the app normalizes with
`Array.isArray(result) ? result[0] : result`.

Cached under `PGS_Catalog:id-PGS######` — see [Caching](Caching).

Harmonized (`hm_*`) columns are required: `Match2` / `MatchOptimized` match on
`hm_chr` and `hm_pos`, not on the original author-reported coordinates.

### `parseScore(text)`

Parses raw scoring-file text into `{ cols, dt, meta }` without fetching.
Browser build only.

---

## Storage utilities (browser only)

| Function | Returns | Description |
|---|---|---|
| `estimateLocalForageSizeKB()` | `Promise<number>` | Approximate total size of the LocalForage store in KB. |
| `checkStorageKB()` | `Promise<Object>` | Usage vs. browser quota. |
| `getTextSizeKB(text)` | `number` | Size of a string in KB. |

These are **not** available in the Node/Cloud build, which has no `navigator.storage`.

### `loadScoreStats()`

Node build only — loads precomputed score statistics from the npm package.

---

## Example: load every score for one trait

```js
const perTrait = await sdk.pgs.getScoresPerTrait();
const breast   = perTrait["Breast cancer"] ?? [];

const files = [];
for (const score of breast.slice(0, 5)) {
  files.push(await sdk.pgs.getPgsTxt(score.id));   // sequential so caching + progress work
}
```

---

## 23andMe chip overlap index

The catalog tab can filter and rank models by how well each model's variants are
covered by the 23andMe **v4** and **v5** genotyping arrays. The overlap fraction
for every score is read from two static tables shipped in the repo:

- [`data/overlap_0_100_v4.json`](https://github.com/lorenasandoval88/diseasome/blob/main/data/overlap_0_100_v4.json)
- [`data/overlap_0_100_v5.json`](https://github.com/lorenasandoval88/diseasome/blob/main/data/overlap_0_100_v5.json)

Each entry maps a `pgsId` to an `overlap` value (0–1) plus supporting counts
(`variantsInFile`, `matched`, …). The UI exposes independent v4 and v5 sliders
(0–100%) so a user can require, say, ≥80% v5 coverage before a model is shown.

> This index is computed once, offline, from array marker sets rather than from
> individual genotype data, and is distributed with the application as a static
> table; no user genotype data is involved at any point in its construction.

The same holds for the **curated 23andMe (v4/v5) marker data** the index is built
from:

> The curated 23andMe marker sets are derived from the arrays' published marker
> definitions rather than from individual genotype data, and are distributed with
> the application as static reference tables; no user genotype data is involved at
> any point in their construction.
