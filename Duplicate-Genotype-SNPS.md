# Duplicate Genotype SNPs

## Summary

Diseasome matches PGS variants to 23andMe variants using only:

```text
chromosome:position
```

When multiple 23andMe rows share the same coordinate - typically one conventional
rsID-labeled probe plus a vendor-internal `i`-probe - the production scorer
(`MatchOptimized`) collapses them to a single genotype using **deterministic
precedence rules**. The calculated PRS no longer depends on the order of the rows
in the input file.

Duplicate probes are uncommon and generally concordant, but a first-encountered
rule is not sufficient when they disagree, so precedence is resolved explicitly.

## Resolution rules

Applied once per locus when the `"chr:pos"` genome index is built:

1. **Called beats no-call** - ACGT duplets outrank `--`, `II`, `DD`, and
   single-character haploid calls.
2. **rsID beats `i`-probe** - among called rows, `rs*`-labeled probes take
   precedence over vendor-internal probes.
3. **Unresolved conflicts are missing** - if the surviving candidates disagree on
   the unordered genotype (`AG` = `GA`), the locus is treated as missing and can
   never contribute to the score.
4. Remaining ties are broken by lexicographic probe id, so the representative row
   is stable regardless of file order.

Positions that are no-called across **all** duplicate probes cannot contribute to
direct scoring; when they coincide with PGS variants they reduce recoverable
model coverage and are counted in `missingGenotypes`.

## Example

Two 23andMe variants occur at the same coordinate:

```text
i3002758     18    29172937    AG
rs28933979   18    29172937    GG
```

Suppose the PGS variant has:

```text
Effect allele: G
Effect weight: 0.20
```

Both probes are called, so rule 2 applies: `rs28933979` wins and the genotype is
`GG` - always, regardless of row order:

```text
Effect allele count = 2
Contribution = 2 x 0.20 = 0.40
```

Had both probes been rsID-labeled (or both `i`-probes), the `AG` / `GG`
disagreement would be an unresolved conflict and the locus would be dropped as
missing instead of contributing either value.

## Accounting

Conflicts are surfaced in the result rather than silently resolved:

```js
result.unmatchedReasons;  // { positionAbsent, noCall, genotypeConflict, alleleIncompatible }
result.missingGenotypes;  // positionAbsent + noCall + genotypeConflict
```

Conflicted and all-no-call loci stay visible in `pgsMatchMy23` as
`matchType: 'position'` entries with a dosage of 0; only `'allele'` entries score.

## Scope

- `MatchOptimized` - production implementation used by the app and both bundles;
  resolves duplicates as described above.
- `Match2` - `O(n x m)` reference implementation; still uses the first compatible
  row and should only be used for validation on inputs without
  duplicate-coordinate probes.

> PRS results are cached in LocalForage without a version stamp. After
> upgrading, run `clearPRSCache()` (or the **Clear PRS Cache** button) -
> otherwise stale first-encountered scores are replayed silently.

See also: [PRS SDK](PRS-SDK), [Data Structures](Data-Structures#prs-result).
