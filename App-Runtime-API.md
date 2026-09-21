# App Runtime API

When the web app loads, each module merges its public functions into a single
`window.sdk` namespace via `Object.assign(window.sdk ?? {}, { ... })`. Everything
below is callable from the browser console on
https://lorenasandoval88.github.io/diseasome/.

Most entries are also mirrored directly on `window` for inline `onclick` handlers.

---

## PRS calculation — `src/app/calculatePrs.js`

| Function | Description |
|---|---|
| `calculatePRS()` | Runs the full user × score calculation, publishes `window.prsResults`, renders the results table. |
| `organizeResultsByAllele(matchResult, pgsData)` | Restructures a raw PRS result into matched / not-matched / 0-1-2-allele groups plus a `summary`. See [Data Structures](Data-Structures#organized-by-allele-result). |
| `fetchScores()` | Loads the risk models selected in the PGS Catalog tab. |
| `fetchUsers()` | Loads the genomes selected in the 23andMe Data tab. |
| `loadExampleScores()` | Loads the bundled `EXAMPLE_SCORES`, appending to whatever is already loaded. |
| `loadExampleUsers()` | Loads the 10 bundled `EXAMPLE_USERS` genomes from `data/`. |
| `getBrowserStorageInfo()` | `{ usageGB, quotaGB, percentUsed }` from the Storage Estimation API. |
| `clearPRSCache()` | Removes all `PRS:` keys and resets the results table. |
| `clearPGSCache()` | Removes `PGS_Catalog:id-PGS*` scoring files; returns the count removed. |
| `clearGenomeCache()` | Removes `Genome:23andMe-txt-*` genomes; returns the count removed. |
| `EXAMPLE_SCORES`, `EXAMPLE_USERS` | The bundled example datasets. |

Also on `window` only:

| Function | Description |
|---|---|
| `renderPrsUsersTable()` | The single render path for `#prsUsersAction`; merges selected + loaded users. |
| `renderPrsScoresTable()` | The single render path for `#prsScoresAction`; merges the catalog selection with locally loaded/example models. |
| `removeLoadedUsers(ids)` | Drops users from `loadedUsers` when unselected upstream. |
| `downloadRiskModelsJson()` | Per model: the catalog record plus the full `#key=value` scoring-file header (`meta`). Variant rows excluded. Works for example models too. |
| `downloadRiskModelsCsv()` | The models table as shown: PGS ID, Name, Trait, Weight Type, Variants, Release Date. |
| `downloadRiskScoresJson()` | The full `window.prsResults` objects, including every matched variant. |
| `downloadRiskScoresCsv()` | The results table as shown, incl. Weight Type, Match Rate, and Weight Coverage. |

---

## PGS Catalog UI — `src/app/displayScores.js`

| Function | Description |
|---|---|
| `getSelectedPgsIds()` | `string[]` of the currently checked PGS IDs. |
| `getSelectedScores()` | The full score metadata objects for the current selection. |
| `clearSelectedScores()` | Clears the selection and refreshes the UI. |
| `fetchScoresTxts()` | Fetches + parses every selected scoring file into `window.loadedPgsTxts`. |
| `compareSnpOverlap(pgsTxts)` | Per-model overlap with 23andMe v4 / v5 / both SNP sets, by variant count and by effect-weight share. Also written to `window.pgsOverlapResults`. |
| `updatePrsScoresDisplay(pgsTxts, selectedScores)` | Refreshes the PRS tab's loaded-models table. |
| `onPgsTraitChange(trait)` | Trait dropdown handler. |

`window`-only helpers: `showPgsCacheInfo()`, `clearPgsTxtCache()`.

---

## Participants UI — `src/app/displayUsers.js`

| Function | Description |
|---|---|
| `getSelectedUserIds()` | `string[]` of selected participant/upload IDs. |
| `getSelectedUsers()` | The user objects backing that selection (single source of truth). |
| `applyParticipantFilters()` | Re-applies every active filter and re-renders the table. |
| `renderLocalUsers()` | Renders the locally uploaded genome files. |
| `populateVersionSelect()` / `populateBuildSelect()` | Chip/array-genotyping-version filters. |
| `populateGenderSelect()` / `populateRaceSelect()` / `populateEthnicitySelect()` | Demographic filters. |
| `populateConditionSelect()` | Reported-condition filter. |
| `onParticipantsSizeChange()` | File-size slider handler. |
| `onParticipantsConditionSearch()` | Condition search-box handler. |
| `onParticipantsModeChange(mode)` | Switches between fast bulk mode and per-profile mode. |
| `onPgsSelectionChange()` | Recomputes availability when the score selection changes. |

`window`-only: `clearPGPSelections()`, `clearUploadedFiles()`,
`clearCheckboxFilter(containerId)`, `refreshAllParticipants()`.

---

## Clustering — `src/app/clust.js`

| Function | Description |
|---|---|
| `renderCluster()` | Pivots `window.prsResults` into a users × PGS matrix and draws the ClustJS `hclust_plot` heatmap with dendrograms. |
| `invalidateClusterCache()` | Marks the cached pivot stale; called automatically whenever PRS results change. |
| `getClusterCache()` | The cache object `{ prsResultsHash, pivoted, pgsIds, userIds }`. |
| `sdk.pivoted` | Live getter for the current pivoted matrix. |
| `sdk.clusterCache` | Live getter for the cache object. |

Clustering behaviour is controlled by `window.clusterOptions`:

```js
window.clusterOptions = {
  clusterRows: true,          // cluster users
  clusterCols: true,          // cluster PGS models
  clusterMethod: 'complete',  // 'complete' | 'single' | 'average' | 'ward'
  clusterDistance: 'euclidean', // 'euclidean' | 'manhattan' | 'cosine'
  normalize: false            // true = per-PGS z-score
};
window.renderCluster();
```

---

## Plots and inspection — `src/app/plotPrs.js`

| Function | Description |
|---|---|
| `renderPlotPRS()` | Renders the PRS plot page. |
| `plotAllMatchByEffect4(data, errDiv, div)` | Scatter of effect weight vs. chromosome position, coloured by 0/1/2 effect alleles. |
| `tabulateAllMatchByEffect(data, div)` | Tabular companion to the plot above. Shows `PRS = Σⱼ (wⱼ · zⱼ)`, defines `w` (the reported `effect_weight`, with its `weight_type`) and `z` (dosage 0/1/2), and prints `exp(PRS)` separately — flagged as interpretable as a relative risk only when `weight_type` is `beta` / `log(OR)` / `log(HR)`. |
| `inspect23File(userId)` | Paginated viewer for a cached 23andMe genome. |
| `inspectPGSFile(pgsId)` | Paginated viewer for a cached scoring file. |
| `inspectEffectWeights(pgsId)` | Manhattan-style `scattergl` plot of every variant in a scoring file: `effect_weight` on the y-axis, chromosomes laid end-to-end by GRCh37 length on the x-axis, one colour per chromosome. Caption states the model's `weight_type`. |
| `renderInspectPage(page)` | Pagination handler for the inspection modal. |

The pie chart on the PRS plot page sizes its slices by the **sum of absolute
effect weights** (Σ\|w\|) per group, not by variant count, so positive and
negative weights cannot cancel. Its matched slice equals the *Absolute weight
coverage* metric card.

---

## AI interpretation — `src/app/aiInterpret.js`, `webLLM.js`, `transformersjs.js`

| Function | Description |
|---|---|
| `summarizePrsForAI()` | Condenses `window.prsResults` (and the cluster state) into a compact, prompt-sized summary. |
| `buildAIPrompt(question)` | Combines that summary with the user's question and interpretation caveats. |
| `callOpenAI(apiKey, prompt, model)` | Calls the OpenAI API; defaults to `gpt-4.1-mini`. |
| `initModel(...)`, `generateResponse(prompt, max)` | In-browser inference via WebLLM or Transformers.js. |
| `unloadModel()`, `clearModelCache()`, `getCurrentModelInfo()` | WebLLM model lifecycle. |

> The API key is supplied by the user at runtime and is never committed — do not
> hard-code keys into the repo.

---

## Tabs — `src/app/tabs.js`

| Function | Description |
|---|---|
| `tabFunction(evt, openTab, subTab)` | Switches tabs and lazy-loads the heavy PGS / local-data modules on first use. |
| `selectAIMode(mode)` | Switches between the AI Score Insight and Research Assistant modes. |

---

## Shared globals

| Global | Contents |
|---|---|
| `window.prsResults` | Latest PRS results array (also mirrored at `window.sdk.prsResults`). |
| `window.loadedPgsTxts` | Parsed scoring files. |
| `window.loadedUsers` | `{ user, parsed }` entries for loaded genomes. |
| `window.pivoted` | Current cluster matrix. |
| `window.clusterOptions` | Clustering configuration (see above). |
| `window.pgsOverlapResults` | Output of the last `compareSnpOverlap()` run. |
| `window.v4_23andme` / `v5_23andme` / `v4_v5_23andme` | 23andMe chip SNP sets used for overlap statistics. |
