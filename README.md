# Joint Sato–Tate Law Proved for Elliptic Curve Pairs in Every CM Frobenius Class

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Release:** `v1.23` (December 16, 2026)  
**Preprint (Hexagon):** [hexagon:2612.02881](https://hexagonmath.org/2612.02881)  
**Archive (Zenodo, all versions):** [doi:10.5281/zenodo.25290717](https://doi.org/10.5281/zenodo.25290717)

This repository contains the frozen manuscript (`v1.23`), public LaTeX source, and figures for *Joint Sato–Tate Law Proved for Elliptic Curve Pairs in Every CM Frobenius Class*, the companion paper to *One Universal Tower Makes Elliptic Curves and All Symmetric Powers Permanently Automorphic* ([`david44hello/paper_permanent-potential-automorphy`](https://github.com/david44hello/paper_permanent-potential-automorphy), Hexagon [2612.02879](https://hexagonmath.org/2612.02879), Zenodo [doi:10.5281/zenodo.25290703](https://doi.org/10.5281/zenodo.25290703)).

## Summary

Building on permanent potential automorphy along a universal odd-degree totally real tower, we construct nonnormal mixed-signature and totally imaginary non-CM automorphy fields, prove completed Rankin–Selberg functional equations over both automorphy and original fields, and establish the joint Sato–Tate law for pairs of elliptic curves in every Frobenius conjugacy class of CM Galois extensions and their abelian extensions (Theorems E, F, G, and Corollary H).

## Repository Contents

| Path | Description |
| --- | --- |
| `paper/chebotarev_sato_tate_v1.23.pdf` | Frozen `v1.23` manuscript PDF (24 pages) |
| `paper/chebotarev_sato_tate_v1.23.tex` | Public LaTeX source for `v1.23` |
| `paper/figures/fig1_coverage_grid.pdf` | Figure 1 (automorphy, Rankin–Selberg, and joint Sato–Tate coverage) |
| `paper/figures/fig2_nonnormal_and_triple.pdf` | Figure 2 (nonnormal field obstructions and pairwise vs. triple moments) |
| `SHA256SUMS` | SHA-256 checksums for the manuscript, source, figures, and repository metadata |

## Shared Lean 4 Formalization Companion

The Lean 4 (`v4.35.0`) formalization shared by this paper and its companion is hosted in [`david44hello/paper_permanent-potential-automorphy`](https://github.com/david44hello/paper_permanent-potential-automorphy):

- **Pure-Mathlib core (`lean/`):** 18 core algebraic, group-theoretic, and combinatorial statements across both papers (including the cores of Theorems E–G and Corollary H), checked with `lake comparator` using `nanoda 0.4.32`.
- **TauCeti-based companion (`lean_tauceti/`):** 19 unconditional core theorems covering central-character integral Brauer induction, fiber-product scalar-kernel descent, and complex shift-and-subtract Wiener–Ikehara prime cancellation, checked in Lean 4 without `lake comparator`.
- **Scope boundary:** Automorphy, Grunwald–Wang class field theory, Rankin–Selberg analytic continuation, and global epsilon-factor identities are not formalized in Lean (see Remark 5.4 of the paper).

## License

Copyright (C) Dave Goel 2026–now. All rights reserved. See [`LICENSE`](LICENSE).
