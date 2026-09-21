# Data Structures

Shapes of the objects passed between the SDK modules.

---

## Parsed 23andMe genome

Returned by `sdk.pgp.get23Txt()` and `sdk.pgp.parse23Txt()`.

```js
{
  cols: ['rsid', 'chromosome', 'position', 'genotype'],
  dt: [
    ['rs4477212', '1', '82154',  'AA'],
    ['rs3094315', '1', '752566', 'AG'],
    // ...~600k rows
  ]
}
```

- `dt` is an array of arrays, ordered to match `cols`.
- Genotypes are two-character strings for diploid autosomal calls; `--`,
  single-character, and indel calls exist and are ignored by the PRS matchers,
  which require `/^[ACGT]{2}$/`.
- `MatchOptimized` looks up column indexes by name and falls back to index `1`
  (chromosome) and `2` (position) when the headers are missing.

---

## Parsed PGS scoring file

Returned by `sdk.pgs.getPgsTxt()` and `sdk.pgs.parseScore()`.

```js
{
  meta: {
    pgs_id: 'PGS000004',
    trait_reported: 'Breast carcinoma',
    trait_mapped: '...',
    // ...remaining header fields from the scoring file
  },
  cols: ['rsID', 'chr_name', 'chr_position', 'effect_allele',
         'other_allele', 'effect_weight', 'hm_chr', 'hm_pos', ...],
  dt: [ /* one array per variant */ ]
}
```

Columns required by the PRS matchers:

| Column | Used for |
|---|---|
| `hm_chr` | Harmonized chromosome — join key |
| `hm_pos` | Harmonized position — join key |
| `effect_allele` | Allele whose dosage is counted |
| `other_allele` | Allowed alternative allele when filtering genotypes |
| `effect_weight` | Weight applied per effect-allele copy, used exactly as reported |

`meta.weight_type` states what the weights are (`beta`, `OR`, `HR`, or `NR` when
the submitter did not report it). The SDK reads it, passes it through, and never
infers it from the values. `meta.txt` holds the raw `#key=value` header lines.

---

## PRS result

Returned by `Match2` / `MatchOptimized`.

```js
{
  pgs_id: 'PGS000004',
  pgsMatchMy23: [ [genomeRow, pgsRow], ... ],       // MatchOptimized: resolved genome row + PGS row
                                                    // (Match2: [...genomeRows, pgsRow])
  alleles:       [0, 1, 2, 1, ...],                 // effect-allele dosage per matched locus
  calcRiskScore: [0, 0.041, 0.082, ...],            // dosage × effect_weight
  matchType:     ['allele', 'position', ...],       // MatchOptimized only

  PRS: 0.2137,               // Σ calcRiskScore — plain weighted sum, null if nothing matched
  weightType: 'NR',          // meta.weight_type verbatim; 'NR' = not reported

  totalVariants: 313,
  matchedVariants: 192,
  unmatchedVariants: 121,
  missingGenotypes: 118,     // positionAbsent + noCall + genotypeConflict
  unmatchedReasons: { positionAbsent: 101, noCall: 15, genotypeConflict: 2, alleleIncompatible: 3 },
  matchPercent: 61.34,       // matchedVariants / totalVariants × 100
  weightCoverage: 0.5871,    // Σ|w| matched / Σ|w| total

  alleleMatchCount: 192,     // MatchOptimized only
  positionOnlyCount: 0,      // MatchOptimized only
  complexity: { bigO: 'O(n + m)', ... }             // MatchOptimized only
}
```

- `PRS` is **not** exponentiated and **not** normalized — it is on the original
  model's scale. Exponentiate it yourself only when `weightType` is `beta`,
  `log(OR)`, or `log(HR)`.
- `PRS` is `null` (not a string) when no variant matched.
- `weightCoverage` sums **absolute** weights, so positive and negative weights
  cannot cancel.
- `QC` / `QCtext` no longer exist; structural failures return an `error` string
  instead. See [PRS SDK → Migration](PRS-SDK#migration-from-the-qcexp-api).

### Enriched app result

`calculateAndCachePRS()` in `src/app/calculatePrs.js` wraps the above with
provenance and display fields before caching it and pushing it onto
`window.prsResults`:

```js
{
  userId, userName, userDate,
  pgsId,
  totalVariants,               // mypgs.dt.length
  ...matchResult,              // PRS, weightType, alleles, calcRiskScore,
                               // matchPercent, weightCoverage, pgsMatchMy23, ...
  organized: { ... },          // see below
  pgs:    { cols, dt, meta },
  genome: { cols, variantCount },
  fromCache: false,
  cachedAt: '2026-…'           // added on write
}
```

---

## Organized-by-allele result

`organizeResultsByAllele(matchResult, pgsData)` restructures a PRS result for
plotting. Returned object:

| Key | Contents |
|---|---|
| `matched` | All matched variants: `chrPos`, `dt`, `alleles`, `risk`, `risk_x_allele`, `count`. |
| `not_matched` | PGS variants with no genotype match, plus Plotly style arrays (`size`, `color`, `opacity`, `symbol`). |
| `all` | Every PGS variant (invisible background trace). |
| `matched_by_alleles` | `zero_allele` / `one_allele` / `two_allele` groups, each with `chrPos`, `risk`, `allele`, `risk_x_allele`, `riskScores`, and style arrays. |
| `items` | The four groups flattened into an array of row objects for plotting. |
| `summary` | See below. |

```js
organized.summary;
// {
//   totalPgsVariants, totalMatched, totalNotMatched,
//   zeroAlleleCount, oneAlleleCount, twoAlleleCount,
//   matchRate: '61.34%',
//   missingGenotypes, weightCoverage, weightType,
//   PRS, pgsId, trait
// }
```

`summary` is what the PRS results table and the CSV/JSON downloads read from.
`weightType` and `weightCoverage` travel with the score everywhere so it is never
displayed or exported bare.

---

## User / participant object

Accepted by `loadUsersFromList()` and `resolveUserFilePath()`. Several shapes are
tolerated; the file path is resolved in this order:

```
user.downloadUrl → user.download_url → user.url
  → user.genotypes[0].download_url → user.genotypes[0].file
```

Example (from `EXAMPLE_USERS`):

```js
{
  id: 'hu09B28E',
  name: 'Joshua Yoakem',
  participant_id: 'hu09B28E',
  publishedDate: '2025-01-27',
  gender: null, ethnicity: null, race: null,
  version: 'v5', build: 37,
  genotypes: [{
    filename: 'PGP_hu09B28E_genome_Joshua_Yoakem_v5_Full_20250127054538.txt',
    filetype: '23andme',
    download_url: 'data/PGP_hu09B28E_genome_Joshua_Yoakem_v5_Full_20250127054538.txt'
  }]
}
```

Uploaded files carry `_parsed` (an already-parsed genome) instead of a URL, and
`dataSource: 'file Upload'`.

---

## Score object

```js
{
  id: 'PGS000001',
  name: 'PRS77_BC',
  trait_reported: 'Breast cancer',
  weight_type: 'NR',                             // catalog records only
  variants_number: 77,
  date_release: '2019-10-14',
  local_file: 'data/PGS000001_hmPOS_GRCh37.txt'   // examples only
}
```

Like users, a score may carry `_parsed` to skip re-fetching.

`EXAMPLE_SCORES` entries are deliberately sparse (no `weight_type`); the UI and
the **Model Metadata (JSON)** export fall back to the parsed scoring file's
`meta.weight_type` from `window.loadedPgsTxts`, and finally to `"NR"`.

### Model metadata export

`downloadRiskModelsJson()` emits one object per listed model — the score object
above (minus internal `_`-prefixed keys such as `_parsed`) plus the full parsed
header block:

```js
[{
  id: 'PGS000001',
  name: 'PRS77_BC',
  trait_reported: 'Breast cancer',
  variants_number: 77,
  date_release: '2019-10-14',
  meta: {
    pgs_id: 'PGS000001', pgs_name: 'PRS77_BC',
    trait_reported: 'Breast Cancer', trait_efo: 'EFO_0000305',
    genome_build: 'GRCh38', HmPOS_build: 'GRCh37',
    weight_type: 'NR', variants_number: '77',
    txt: ['###PGS CATALOG SCORING FILE ...', ...]   // raw header lines
  }
}]
```

`meta` is `null` for any model whose scoring file has not been parsed yet. The
variant rows (`dt`) are never included — use **Inspect PGS** or the catalog FTP
link for those.

---

## Cluster matrix

`pivotPrsResults(window.prsResults)` produces a ClustJS-compatible matrix — an
array of row objects with one `label` field and one field per PGS ID:

```js
[
  { label: 'hu09B28E', PGS000001: 1.23, PGS000004: 0.87 },
  { label: 'lw',       PGS000001: 0.95, PGS000004: 1.44 },
]
```

`standardizePivot()` z-scores each PGS column; `relabelPgsColumns()` appends the
reported trait to each column label for display.
