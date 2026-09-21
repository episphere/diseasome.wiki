# Core Functions

Every public function exposed by the Diseasome SDK, grouped by namespace.
Availability columns: **B** = browser SDK (`dist/sdk.mjs`), **N** = Node/Cloud SDK (`dist/cloud_sdk.mjs`).

---

## `sdk.pgp` — Personal Genome Project

Re-exported from `personal_genomes_project_sdk` (see [PGP SDK](PGP-SDK)).

| Function | Signature | Description | B | N |
|---|---|---|:-:|:-:|
| `fetch23andMeParticipants` | `() => Promise<Object[]>` | List PGP participants that have 23andMe genotype files. | ✅ | — |
| `allUsersMetaDataByType_fast` | `() => Promise<Object[]>` | Fast bulk fetch of participant metadata with no per-profile round trips. | ✅ | ✅ |
| `fetchAvailableDataTypes` | `() => Promise<string[]>` | List the genotype/data types published by PGP. | ✅ | ✅ |
| `fetchProfile` | `(id) => Promise<Object>` | Fetch one participant profile (demographics, conditions, files). | ✅ | ✅ |
| `get23Txt` | `(pathOrFile, id?) => Promise<{cols, dt}>` | Fetch **and parse** a 23andMe genome file; caches under `Genome:23andMe-txt-*`. Accepts a URL/path or a browser `File`. | ✅ | ✅ |
| `parse23Txt` | `(text) => {cols, dt}` | Parse raw 23andMe text into columns + rows without fetching. | ✅ | — |

---

## `sdk.pgs` — PGS Catalog

Re-exported from `pgs_catalog_sdk` (see [PGS Catalog SDK](PGS-Catalog-SDK)).

| Function | Signature | Description | B | N |
|---|---|---|:-:|:-:|
| `fetchAllScores` | `() => Promise<Object[]>` | Fetch metadata for every score in the PGS Catalog. | ✅ | ✅ |
| `fetchSomeScores` | `(ids) => Promise<{scores: Object[]}>` | Fetch metadata for specific PGS IDs. | ✅ | ✅ |
| `fetchTraits` | `() => Promise<Object[]>` | Fetch trait metadata (EFO traits). | ✅ | ✅ |
| `getScoresPerTrait` | `() => Promise<Object>` | Scores grouped by reported/mapped trait. | ✅ | ✅ |
| `getScoresPerCategory` | `() => Promise<Object>` | Scores grouped by trait category. | ✅ | ✅ |
| `getPgsTxt` | `(pgsId) => Promise<{cols, dt, meta}>` | Fetch **and parse** a harmonized scoring file (`*_hmPOS_GRCh37.txt`); caches under `PGS_Catalog:id-*`. | ✅ | ✅ |
| `parseScore` | `(text) => {cols, dt, meta}` | Parse raw scoring-file text into columns, rows, and header metadata. | ✅ | — |
| `estimateLocalForageSizeKB` | `() => Promise<number>` | Approximate size of the LocalForage store. | ✅ | — |
| `checkStorageKB` | `() => Promise<Object>` | Storage usage vs. quota. | ✅ | — |
| `getTextSizeKB` | `(text) => number` | Size of a string in KB. | ✅ | — |
| `loadScoreStats` | `() => Promise<Object>` | Precomputed score statistics (Node build only). | — | ✅ |

> `getPgsTxt` is aliased from the upstream `getTxts` export in the Node build
> (`src/sdk/pgs_node.js`).

---

## `sdk.prs` — Risk score calculation

Defined locally in `src/sdk/prs.js` (see [PRS SDK](PRS-SDK)).

| Function | Signature | Description | B | N |
|---|---|---|:-:|:-:|
| `Match2` | `(mypgs, my23) => Object` | Reference implementation. Matches PGS variants to genotype rows by `hm_chr`/`hm_pos` with a nested scan — `O(n × m)`. | ✅ | ✅ |
| `MatchOptimized` | `(mypgs, my23) => Object` | Production implementation. Builds a `"chr:pos"` hash index of the genome first — `O(n + m)` — resolving duplicate probes at each locus deterministically ([details](Duplicate-Genotype-SNPS)). Also returns a `complexity` report. | ✅ | ✅ |

Both return `{ pgs_id, PRS, weightType, alleles, calcRiskScore, pgsMatchMy23,
totalVariants, matchedVariants, unmatchedVariants, missingGenotypes,
matchPercent, weightCoverage }`.

`PRS` is the plain weighted sum `Σ (dosage × effect_weight)` — not exponentiated,
not normalized — and `weightType` reports the catalog's `weight_type` verbatim.
The old `QC` / `QCtext` fields were removed.
See [Data Structures](Data-Structures#prs-result) and
[PRS SDK → Migration](PRS-SDK#migration-from-the-qcexp-api).

---

## Top-level exports

| Export | Description |
|---|---|
| `getBrowserStorageInfo()` | `{ usageGB, quotaGB, percentUsed }` via the Storage Estimation API. |
| `clustjs` | Everything re-exported from [clustjs](https://lorenasandoval88.github.io/clustjs/), incl. `hclust_plot` and `d3ToPng`. |
| `localforage` | The shared LocalForage instance backing all SDK caches. |

---

## App-level functions

The web app layers additional orchestration on top of the SDK and mirrors it on
`window.sdk`. See [App Runtime API](App-Runtime-API) for the full list, including:

- `calculatePRS()`, `organizeResultsByAllele()`
- `fetchScores()`, `fetchUsers()`, `loadExampleScores()`, `loadExampleUsers()`
- `clearPRSCache()`, `clearPGSCache()`, `clearGenomeCache()`
- `renderCluster()`, `invalidateClusterCache()`
- `getSelectedScores()`, `getSelectedUsers()`

---

## Minimal end-to-end example

```js
const sdk = await import("https://lorenasandoval88.github.io/diseasome/dist/sdk.mjs");

// 1. Load a scoring model
const pgs = await sdk.pgs.getPgsTxt("PGS000001");

// 2. Load a genome
const genome = await sdk.pgp.get23Txt(
  "data/genome_LW_v5_Full_20170924182428.txt",
  "lw"
);

// 3. Score it
const result = sdk.prs.MatchOptimized(pgs, genome);
console.log(result.PRS, result.weightType);
console.log(`${result.matchedVariants}/${result.totalVariants} variants,`,
            `${(result.weightCoverage * 100).toFixed(1)}% of |w|`);
```
