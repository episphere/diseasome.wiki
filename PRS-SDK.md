# PRS SDK

Module: [`src/sdk/prs.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/prs.js)
Namespace: `sdk.prs`

This is the only SDK module implemented locally rather than re-exported — it
contains the actual polygenic risk score math.

---

## Algorithm

For every variant in a harmonized PGS scoring file:

1. Find genotype rows in the 23andMe file at the same `hm_chr` : `hm_pos`.
2. Resolve duplicate probes at the locus deterministically (`MatchOptimized`
   only): called ACGT duplets beat no-calls, rsID-labeled probes beat
   vendor-internal `i`-probes, and surviving candidates must agree on the
   unordered genotype — otherwise the locus is treated as missing. See
   [Duplicate Genotype SNPS](Duplicate-Genotype-SNPS).
3. Keep the locus when the resolved genotype contains the PGS `effect_allele` or `other_allele`.
4. Count how many copies of the `effect_allele` the genotype carries (0, 1, or 2).
5. Multiply that dosage by the variant's reported `effect_weight`.
6. Sum across matched variants:

$$\text{PRS}_i = \sum_{j} G_{ij} \cdot w_j$$

where $G_{ij} \in \{0,1,2\}$ is the effect-allele dosage of sample $i$ at variant
$j$ and $w_j$ is the `effect_weight` **as reported by the PGS Catalog**.

Only genotypes matching `/^[ACGT]{2}$/` are scored — indels, no-calls (`--`),
and single-character haploid calls are skipped.

### Weights are not interpreted

The scorer makes **no assumption about what `effect_weight` means**. The PGS
Catalog's `weight_type` (`beta`, `OR`, `HR`, `NR` = not reported, …) is carried
through as metadata on the result (`weightType`) and surfaced in the UI and in
every export. It is never inferred from the values and never used to transform
them.

Consequences:

- The score is a **plain weighted sum on the original model's scale**. It is not
  exponentiated, not standardized, and not normalized against a reference panel.
- Scores are comparable **across samples for the same model**, not across models.
- Variants with no usable genotype are **omitted**, not imputed or mean-substituted,
  so the score is computed over the matched subset only. Read `matchPercent` and
  `weightCoverage` alongside every score.

> Earlier releases exponentiated the sum and applied `QC` / `QCtext` heuristics
> that guessed whether the weights "looked like" betas. Both were removed — see
> [Migration](#migration-from-the-qcexp-api).

---

## `Match2(mypgs, my23)`

Reference implementation. For each PGS row it scans the entire genome array and
filters by position, chromosome, and allele regex.

- **Complexity:** `O(n × m)` (PGS rows × genome rows).
- **Use for:** validation and small inputs.

```js
const result = sdk.prs.Match2(pgs, genome);
```

---

## `MatchOptimized(mypgs, my23)`

Production implementation. Builds a `Map` keyed by `"chr:pos"` over the genome
once, then does an `O(1)` lookup per PGS variant.

- **Complexity:** `O(n + m)`.
- Resolves genome column indexes by name (`rsid`, `chromosome`, `position`,
  `genotype`) and falls back to positions `0`, `1`, and `2` when headers are absent.
- Collapses duplicate probes at the same locus to one deterministically resolved
  genotype (called > no-call, rsID > `i`-probe, same-tier conflicts → missing,
  ties broken by probe id) — see [Duplicate Genotype SNPS](Duplicate-Genotype-SNPS).
- Adds a `complexity` block to the result for benchmarking.

```js
const result = sdk.prs.MatchOptimized(pgs, genome);

result.complexity;
// {
//   bigO: 'O(n + m)',
//   hashIndexOps: genomeRows + pgsRows,
//   nestedScanOps: genomeRows * pgsRows,
//   genomeRows, pgsRows
// }
```

This is the function the web app calls from `calculateAndCachePRS()`.

---

## Return value

### Score and provenance

| Field | Type | Description |
|---|---|---|
| `pgs_id` | `string` | From `mypgs.meta.pgs_id`. |
| `PRS` | `number \| null` | `Σ (dosage × effect_weight)` over matched variants. `null` when nothing matched — never a string, never exponentiated. |
| `weightType` | `string` | `mypgs.meta.weight_type` verbatim, or `"NR"` when the file does not report one. |
| `pgsMatchMy23` | `Array[]` | One entry per matched locus. `MatchOptimized`: `[resolvedGenomeRow, pgsRow]`; `Match2`: `[...genomeRows, pgsRow]`. The last element is always the PGS row. |
| `alleles` | `number[]` | Effect-allele dosage (0/1/2) per matched locus. |
| `calcRiskScore` | `number[]` | `dosage × effect_weight` per matched locus. |
| `matchType` | `string[]` | `'allele'` or `'position'` per entry. Position-only entries (no-call, duplicate-probe conflict, incompatible alleles) always score 0. `MatchOptimized` only. |
| `alleleMatchCount` / `positionOnlyCount` | `number` | Split of `matchType`. Only allele matches contribute to `PRS`. `MatchOptimized` only. |
| `complexity` | `Object` | `MatchOptimized` only. |

### Coverage metrics

Reported per sample × model so a score is never read without its denominator.

| Field | Type | Description |
|---|---|---|
| `totalVariants` | `number` | Variants in the scoring file. |
| `matchedVariants` | `number` | Variants that contributed to `PRS`. |
| `unmatchedVariants` | `number` | `totalVariants − matchedVariants`. |
| `missingGenotypes` | `number` | Unmatched because the locus is absent from the array, no-called (`--` / haploid) across all probes, or duplicate probes conflicted. |
| `unmatchedReasons` | `Object` | `{ positionAbsent, noCall, genotypeConflict, alleleIncompatible }`. `MatchOptimized` only. |
| `matchPercent` | `number \| null` | `matchedVariants / totalVariants × 100`. |
| `weightCoverage` | `number \| null` | $\sum_{j \in \text{matched}} \lvert w_j \rvert \big/ \sum_{j \in \text{total}} \lvert w_j \rvert$ — the share of the model's **total absolute weight** that was actually scored. |

`weightCoverage` uses absolute values so positive and negative weights cannot
cancel and inflate the apparent coverage. A model can match 40 % of its variants
but only 12 % of its weight, or vice versa.

### Defensive behaviour

If `mypgs` or `my23` is missing a `cols` array, both functions log an error and
return `{ pgs_id, PRS: null, error: "Invalid ... data structure" }` instead of
throwing.

---

## Migration from the QC/exp API

| Removed | Replacement |
|---|---|
| `PRS = exp(Σ w·z)` | `PRS = Σ w·z`. Compute `Math.exp(result.PRS)` yourself **only** if `result.weightType` is `beta`, `log(OR)`, or `log(HR)`. |
| `PRS: "there are no matches"` (string) | `PRS: null` |
| `QC: boolean` | Read `matchPercent` and `weightCoverage` and apply your own threshold. |
| `QCtext: "these are not betas :-("` | `weightType` — reported, not guessed. |
| `QCtext: "Invalid ... data structure"` | `error` |

> ⚠️ PRS results are cached in LocalForage under `PRS: <userId>_<pgsId>` with no
> version stamp. After upgrading, run `clearPRSCache()` (or the **Clear PRS
> Cache** button) or you will keep reading pre-migration exponentiated scores.

---

## Example

```js
const sdk = await import("https://lorenasandoval88.github.io/diseasome/dist/sdk.mjs");

const pgs    = await sdk.pgs.getPgsTxt("PGS000004");        // 313-variant breast cancer model
const genome = await sdk.pgp.get23Txt("data/genome_LW_v5_Full_20170924182428.txt", "lw");

const fast = sdk.prs.MatchOptimized(pgs, genome);
const ref  = sdk.prs.Match2(pgs, genome);

console.log(fast.PRS === ref.PRS);            // same score
console.log(fast.complexity.bigO);            // 'O(n + m)'
console.log(fast.alleles.filter(a => a === 2).length, "homozygous effect loci");

// Always read the score with its coverage and its weight type
console.log(fast.weightType);                 // 'NR' — PGS000004 reports no weight type
console.log(fast.PRS.toFixed(4));             // 0.2137 — a weighted sum, not a risk ratio
console.log(fast.matchedVariants, "/", fast.totalVariants);
console.log((fast.weightCoverage * 100).toFixed(1) + "% of |w| scored");
console.log(fast.unmatchedReasons);           // { positionAbsent, noCall, genotypeConflict, alleleIncompatible }
```

Reference values against `data/genome_LW_v5_Full_20170924182428.txt`:

| Model | `weightType` | `PRS` | Matched | `weightCoverage` |
|---|---|---|---|---|
| PGS000001 | `NR` | 0.7485 | 72 / 77 | 0.956 |
| PGS000004 | `NR` | 0.2137 | — | — |
| PGS001808 | `beta` | 0.1512 | 30 / 117 | 0.362 |

See also: [Data Structures](Data-Structures), [PRS Workflow](PRS-Workflow).
