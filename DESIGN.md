# karut design notes

These design notes explain why karut keeps its angle map report sorted, small and free of runtime dependencies.

Covers angle map for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dimensionless ratios still need a stated base to compare, so this case is handled explicitly.
