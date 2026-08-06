## Summary

Diseasome matches PGS variants to 23andMe variants using only:

```text
chromosome:position
```

When multiple 23andMe rows have the same chromosome and position, they are grouped under the same coordinate. The PRS calculation then uses the first compatible genotype and ignores the remaining rows.

This creates an issue when duplicate-coordinate rows have different genotypes because the calculated PRS can depend on the order of the rows in the input file.

## Example

Two 23andMe variants occur at the same coordinate:

```text
i3002758     18    29172937    AG
rs28933979   18    29172937    GG
```

Both are matched using:

```text
18:29172937
```

Suppose the PGS variant has:

```text
Effect allele: G
Effect weight: 0.20
```

If `AG` is selected:

```text
Effect allele count = 1
Contribution = 1 × 0.20 = 0.20
```

If `GG` is selected:

```text
Effect allele count = 2
Contribution = 2 × 0.20 = 0.40
```

## Issue

The current behavior is:

```text
First compatible row wins
```

Therefore:

- Variant IDs are not used to distinguish duplicate-coordinate records.
- Conflicting genotypes are not detected.
- The PRS can change based on input-file order.
- No QC warning is produced.
- Only one duplicate row contributes to the PRS.
