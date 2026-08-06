# PGP SDK

Namespace: `sdk.pgp`
Wrappers: [`src/sdk/pgpSdk.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/pgpSdk.js) (browser),
[`src/sdk/pgp_node.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/pgp_node.js) (Node)

Both wrappers re-export the same functions from the upstream
[`personal_genomes_project_sdk`](https://lorenasandoval88.github.io/personal_genomes_project_sdk/)
so that all PGP imports in this repo are centralized in one place:

- Browser wrapper imports from `https://lorenasandoval88.github.io/personal_genomes_project_sdk/dist/sdk.mjs`
- Node wrapper imports from the npm package `personal_genomes_project_sdk/cloud_sdk.mjs`

---

## `fetch23andMeParticipants()`

Returns the list of Personal Genome Project participants who have published
23andMe genotype files.

```js
const participants = await sdk.pgp.fetch23andMeParticipants();
```

Browser build only.

---

## `allUsersMetaDataByType_fast()`

Bulk metadata fetch for all participants with **no per-profile round trips** —
this is what the app's "23andMe Data" tab uses by default to populate its table
of ~1000 participants.

```js
const participants = await sdk.pgp.allUsersMetaDataByType_fast();
```

Each entry typically carries `id` / `participant_id`, `name`, demographics, and a
`genotypes[]` array of published files (`filename`, `filetype`, `download_url`).

---

## `fetchAvailableDataTypes()`

Lists the data types published on PGP (e.g. `23andme`, `ancestry`, …). Used to
filter which participants have usable genotype files.

---

## `fetchProfile(id)`

Fetches a single participant profile: demographics (gender, race, ethnicity),
reported conditions, and file listings. The app's `extractDemographics()` and
`extractConditions()` helpers normalize this shape for filtering.

```js
const profile = await sdk.pgp.fetchProfile("hu09B28E");
```

---

## `get23Txt(pathOrFile, id?)`

**The main data-loading function.** Fetches a 23andMe genome file, parses it, and
caches the parsed result.

| Parameter | Type | Notes |
|---|---|---|
| `pathOrFile` | `string \| File` | A URL/relative path, or a browser `File` object from a file input. |
| `id` | `string` | Optional participant id used as the cache key suffix. |

Returns a parsed genome — see [Data Structures](Data-Structures#parsed-23andme-genome):

```js
const genome = await sdk.pgp.get23Txt(
  "data/PGP_hu09B28E_genome_Joshua_Yoakem_v5_Full_20250127054538.txt",
  "hu09B28E"
);

genome.cols;       // ['rsid', 'chromosome', 'position', 'genotype']
genome.dt.length;  // ~600,000 variant rows
```

Cached in LocalForage under `Genome:23andMe-txt-<id>` — see [Caching](Caching).

In the app this is called from `loadUsersFromList()` in `src/app/calculatePrs.js`,
one file at a time so progress can be reported per genome.

---

## `parse23Txt(text)`

Parses raw 23andMe text (tab-separated `rsid / chromosome / position / genotype`
with `#` comment headers) into `{ cols, dt }` without any fetching or caching.
Use it when you already hold the file contents. Browser build only.

```js
const text   = await file.text();
const genome = sdk.pgp.parse23Txt(text);
```
