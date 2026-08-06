# PRS SDK

Module: [`src/sdk/prs.js`](https://github.com/lorenasandoval88/diseasome/blob/main/src/sdk/prs.js)
Namespace: `sdk.prs`

This is the only SDK module implemented locally rather than re-exported — it
contains the actual polygenic risk score math.

---

## Algorithm

For every variant in a harmonized PGS scoring file:

1. Find genotype rows in the 23andMe file at the same `hm_chr` : `hm_pos`.
2. Keep only genotypes containing the PGS `effect_allele` or `other_allele`.
3. Count how many copies of the `effect_allele` the genotype carries (0, 1, or 2).
4. Multiply that dosage by the variant's `effect_weight` (β).
5. Sum across matched variants and exponentiate:

$$\text{PRS} = \exp\!\left(\sum_i L_i \cdot \beta_i\right)$$

where $L_i \in \{0,1,2\}$ is the effect-allele dosage and $\beta_i$ the effect weight.

Only genotypes matching `/^[ACGT]{2}$/` are scored — indels, no-calls (`--`),
and single-character haploid calls are skipped.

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
- Resolves genome column indexes by name (`chromosome`, `position`, `genotype`)
  and falls back to positions `1` and `2` when headers are absent.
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

Both functions return the same shape:

| Field | Type | Description |
|---|---|---|
| `pgs_id` | `string` | From `mypgs.meta.pgs_id`. |
| `pgsMatchMy23` | `Array[]` | One entry per matched locus: `[...genomeRows, pgsRow]`. |
| `alleles` | `number[]` | Effect-allele dosage (0/1/2) per matched locus. |
| `calcRiskScore` | `number[]` | `dosage × effect_weight` per matched locus. |
| `PRS` | `number \| string` | `exp(Σ calcRiskScore)`, or an explanatory string when no matches exist. |
| `QC` | `boolean` | `true` only when all quality checks pass. |
| `QCtext` | `string` | Reason the QC flag failed (empty when `QC === true`). |
| `complexity` | `Object` | `MatchOptimized` only. |

### QC rules

| Condition | `QC` | `QCtext` |
|---|:-:|---|
| No matched variants | `false` | `there are no matches :-(` |
| `max(calcRiskScore) > 100` | `false` | `these are large betas :-(` |
| `min(effect_weight) > -0.00002` (no negative weights ⇒ probably odds ratios, not betas) | `false` | `these are not betas :-(` |
| Otherwise | `true` | `""` |

### Defensive behaviour

If `mypgs` or `my23` is missing a `cols` array, both functions log an error and
return `{ pgs_id, PRS: "error", QC: false, QCtext: "Invalid ... data structure" }`
instead of throwing.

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
```

See also: [Data Structures](Data-Structures), [PRS Workflow](PRS-Workflow).
