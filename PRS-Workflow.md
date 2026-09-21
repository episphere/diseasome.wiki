# PRS Workflow

The end-to-end pipeline implemented in
[`src/app/calculatePrs.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/app/calculatePrs.js)
and driven by the buttons in the **PRS** tab.

```mermaid
flowchart TD
    A[Select risk models<br/>PGS Catalog tab] --> B[fetchScores / loadExampleScores]
    B --> C[loadScoresFromList → getPgsTxt]
    C --> D[loadedScores + window.loadedPgsTxts]

    E[Select genomes<br/>23andMe Data tab or upload] --> F[fetchUsers / loadExampleUsers]
    F --> G[loadUsersFromList → get23Txt]
    G --> H[loadedUsers + window.loadedUsers]

    D --> I[calculatePRS]
    H --> I
    I --> J[calculateAndCachePRS<br/>cache lookup]
    J -->|miss| K[MatchOptimized]
    K --> L[organizeResultsByAllele]
    J -->|hit| L
    L --> M[window.prsResults<br/>results table + downloads]
    M --> N[renderCluster / plots / AI interpretation]
```

---

## 1. Load scores

| Function | Behaviour |
|---|---|
| `fetchScores()` | Reads `window.getSelectedScores()` (the PGS Catalog tab selection) and loads each model. |
| `loadExampleScores()` | Loads the built-in `EXAMPLE_SCORES` set, merged with any pending catalog selection, appending to already-loaded scores. |
| `loadScoresFromList(scores, onProgress?)` | Shared worker. Reuses `score._parsed` when present, otherwise calls `getPgsTxt(score.id)` **one id at a time** so progress can be reported per model. Returns `{ score, parsed }[]`, skipping failures. |

Results populate `loadedScores` (metadata) and `window.loadedPgsTxts` (parsed files).

`window.loadedPgsTxts` is what carries each model's full `meta` — including
`weight_type` — and it is populated **here**, at load time. Calculating PRS is
not required for the models table or the **Model Metadata (JSON)** export to show
it; `calculatePRS()` only fills in models that were never loaded.

`EXAMPLE_SCORES` ships with PGS000001, PGS000004, PGS000055, PGS000740 and
PGS001808, backed by local files in `data/`.

---

## 2. Load genomes

| Function | Behaviour |
|---|---|
| `fetchUsers()` | Reads `window.getSelectedUsers()` (uploads + PGP participants) and loads each genome, keeping previously loaded users. |
| `loadExampleUsers()` | Loads the 10 genomes in `EXAMPLE_USERS` from `data/`. |
| `loadUsersFromList(users, onProgress?)` | Shared worker. Reuses `user._parsed` (uploaded files), otherwise resolves the path with `resolveUserFilePath()` and calls `get23Txt(path, user.id)`. Returns `{ user, parsed }[]`. |

Results populate `loadedUsers` and `window.loadedUsers`.

### Single render path

Two data stores feed the users table — `selectedUsersMap` (Genomic Data tab) and
`loadedUsers` (parsed genomes). `renderPrsUsersTable()` is the **only** function
that writes `#prsUsersAction`; it merges both via `getPrsDisplayUsers()` and
`getPrsLoadedEntries()` so uploads and example users never overwrite each other.
`window.removeLoadedUsers(ids)` drops users when they are unselected upstream.

---

## 3. Calculate

`calculatePRS()`:

1. Collects loaded entries via `getPrsLoadedEntries()`, filtered by the checked
   rows (`.prs-user-select-cb`).
2. Lazily loads any checked user whose genome has not been parsed yet.
3. Resolves scores: the live catalog selection if present, else `loadedScores`,
   filtered by the checked rows (`.prs-select-cb`).
4. Reuses `window.loadedPgsTxts` and fetches only the missing scoring files.
5. For every user × score pair calls `calculateAndCachePRS()`.
6. Publishes `window.prsResults`, mirrors it to `window.sdk.prsResults`, calls
   `window.invalidateClusterCache()`, and renders the results table.

### `calculateAndCachePRS(mypgs, my23, userId, pgsId, userData)`

1. `getCachedPRS(userId, pgsId)` — on a hit, rebuilds `organized` if the cached
   record predates it and returns with `fromCache: true`.
2. On a miss: `MatchOptimized(mypgs, my23)` → `organizeResultsByAllele(...)`.
3. Enriches with `userId`, `userName` (via `resolveUserName()` /
   `nameFromFilename()`), `totalVariants`, `pgs`, and `genome` metadata.
4. `setCachedPRS(...)` stores it with a `cachedAt` timestamp.

> The cache is **not** version-stamped. After changing anything about the scoring
> math, click **Clear PRS Cache** — otherwise stale scores are replayed silently.

---

## What the results table reports

Every row carries the score together with the numbers needed to read it:

| Column | Source |
|---|---|
| PRS Score | `Σ (effect-allele dosage × reported effect_weight)`, on the model's own scale |
| Weight Type | `weight_type` from the scoring file (`beta`, `OR`, `HR`, `NR` = not reported) |
| Matched / Total | `matchedVariants` / `totalVariants` |
| Match % | `matchPercent` |
| Weight % | `weightCoverage` — share of Σ\|w\| that was scored |
| Src | 📦 cached / 🔄 freshly calculated |

Unmatched variants are omitted from the sum, never imputed or mean-substituted,
so `Match %` and `Weight %` are the denominators for the score.

---

## 4. Downstream consumers

| Consumer | Entry point | Source |
|---|---|---|
| Models table + metadata/CSV export | `downloadRiskModelsJson/Csv()` | `calculatePrs.js` |
| Results table + JSON/CSV export | `downloadRiskScoresJson/Csv()` | `calculatePrs.js` |
| Variant plots | `plotAllMatchByEffect4()`, `tabulateAllMatchByEffect()`, `renderPlotPRS()` | `plotPrs.js` |
| File inspection modals | `inspect23File(userId)`, `inspectPGSFile(pgsId)`, `inspectEffectWeights(pgsId)` | `plotPrs.js` |
| Clustering heatmap | `renderCluster()` | `clust.js` |
| AI interpretation | `summarizePrsForAI()`, `buildAIPrompt()`, `callOpenAI()` | `aiInterpret.js` |
| In-browser LLMs | WebLLM / Transformers.js panels | `webLLM.js`, `transformersjs.js` |

All of them read `window.prsResults`, so the cluster cache is invalidated
whenever it changes.

---

## Headless equivalent

The same pipeline without any UI:

```js
const sdk = await import("https://lorenasandoval88.github.io/diseasome/dist/cloud_sdk.mjs");

const pgsIds  = ["PGS000001", "PGS000004"];
const genomes = [{ id: "lw", url: "data/genome_LW_v5_Full_20170924182428.txt" }];

const pgsTxts = [];
for (const id of pgsIds) pgsTxts.push(await sdk.getPgsTxt(id));

const results = [];
for (const g of genomes) {
  const parsed = await sdk.get23Txt(g.url, g.id);
  for (const pgs of pgsTxts) {
    results.push({ userId: g.id, pgsId: pgs.meta.pgs_id, ...sdk.MatchOptimized(pgs, parsed) });
  }
}

// PRS is a weighted sum on the model's own scale — report it with its provenance
for (const r of results) {
  console.log(r.userId, r.pgsId, r.PRS, r.weightType,
              `${r.matchedVariants}/${r.totalVariants}`,
              `${(r.weightCoverage * 100).toFixed(1)}% of |w|`);
}
```
