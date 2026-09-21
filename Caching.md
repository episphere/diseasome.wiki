# Caching

All caching uses [LocalForage](https://localforage.github.io/localForage/)
(IndexedDB in the browser). The same instance is re-exported as
`sdk.localforage`, so SDK modules and app code share one store.

Caching matters here: a single 23andMe genome is ~600,000 rows and a full
catalog sweep pulls hundreds of scoring files.

---

## Key namespaces

| Prefix | Written by | Contents |
|---|---|---|
| `Genome:23andMe-txt-<id>` | `get23Txt()` | Parsed genome `{ cols, dt }`. |
| `PGS_Catalog:id-PGS######` | `getPgsTxt()` | Parsed scoring file `{ cols, dt, meta }`. |
| `PRS: <userId>_<pgsId>` | `setCachedPRS()` | Enriched PRS result plus `cachedAt`. |
| `pgs:` summaries | PGS Catalog SDK | Trait / category / all-score summaries. |

Older builds used a `pgs:id-PGS` prefix for scoring files; current code matches
`PGS_Catalog:id-PGS`.

---

## PRS result cache

```js
// src/app/calculatePrs.js
const key = `PRS: ${userId}_${pgsId}`;
```

- `getCachedPRS(userId, pgsId)` returns the cached record or `null`; failures are
  logged and treated as a miss, never thrown.
- `setCachedPRS(userId, pgsId, result)` stores the result with a `cachedAt`
  ISO timestamp.
- `calculateAndCachePRS()` rebuilds `organized` on the fly for records cached
  before that field existed, so old entries stay usable.
- Results served from cache are marked `fromCache: true` and shown with a 📦
  badge in the results table (🔄 = freshly calculated).

> ⚠️ **Entries are not version-stamped.** The cache is keyed only by user and
> model, so a record written by an older build of the scorer is replayed as-is.
> After any change to the PRS math — including the removal of exponentiation —
> click **Clear PRS Cache** (or call `clearPRSCache()`) or you will keep seeing
> stale scores. This is deliberate: invalidation is manual so cached work is
> never thrown away automatically.

---

## Clearing caches

| Function | Removes | Side effects |
|---|---|---|
| `clearPRSCache()` | Every `PRS:` key | Empties `window.prsResults`, clears the results table, invalidates the cluster cache. |
| `clearPGSCache()` | Every `PGS_Catalog:id-PGS*` key | Resets `loadedScores` and `window.loadedPgsTxts`; returns the number removed. |
| `clearGenomeCache()` | Every `Genome:23andMe-txt-*` key | Resets `loadedUsers` and `window.loadedUsers`; returns the number removed. |
| `clearPgsTxtCache()` | Scoring files only (from the catalog tab UI) | — |

All three are on `window.sdk` and on `window`:

```js
await window.sdk.clearPRSCache();
await window.sdk.clearPGSCache();
await window.sdk.clearGenomeCache();
```

Trait/category summaries are deliberately **not** cleared by `clearPGSCache()` —
only per-score files are, so the catalog UI stays responsive afterwards.

---

## Inspecting usage

```js
await window.sdk.getBrowserStorageInfo();
// { usageGB: '1.42', quotaGB: '59.30', percentUsed: '2.4%' }

await sdk.pgs.estimateLocalForageSizeKB();   // browser build only
await sdk.pgs.checkStorageKB();

await window.showPgsCacheInfo();             // per-score breakdown in the catalog tab
```

To list keys directly:

```js
const keys = await sdk.localforage.keys();
keys.filter(k => k.startsWith('Genome:'));
```

---

## In-memory caches

Not everything is persisted:

| Cache | Scope | Invalidation |
|---|---|---|
| `clusterCache` (`clust.js`) | Pivoted matrix, PGS IDs, user IDs | Hash of `window.prsResults`; `invalidateClusterCache()` is called whenever results change. |
| `loadedScores` / `loadedUsers` | Current page session | Reset by the corresponding `clear*Cache()` call. |
| `user._parsed` / `score._parsed` | Attached to uploaded files and pre-loaded scores | Reused by `loadUsersFromList()` / `loadScoresFromList()` to skip refetching. |

---

## Node / Cloud Run

The Node build (`dist/cloud_sdk.mjs`) contains no browser-only storage code —
`estimateLocalForageSizeKB`, `checkStorageKB`, and `getTextSizeKB` are omitted.
Persist results yourself (filesystem, GCS, a database) when running headless.
