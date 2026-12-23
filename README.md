# Joint Sato–Tate Law Proved for Elliptic Curve Pairs in Every CM Frobenius Class

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v2  
**Permanent record:** https://mathpreprints.org/PIOML.DXUHQ  
**Preprint (Zenodo, v2):** https://doi.org/10.5281/zenodo.25562010  
**Zenodo (all versions):** https://doi.org/10.5281/zenodo.25290717  
**Hexagon:** https://hexagonmath.org/2612.02881  

This repository contains the frozen manuscript (`v2`), public LaTeX source, and figures for *Joint Sato–Tate Law Proved for Elliptic Curve Pairs in Every CM Frobenius Class*, the companion paper to *One Universal Tower Makes Elliptic Curves and All Symmetric Powers Permanently Automorphic* ([`david44hello/paper_permanent-potential-automorphy`](https://github.com/david44hello/paper_permanent-potential-automorphy), Hexagon [2612.02879](https://hexagonmath.org/2612.02879), Zenodo [doi:10.5281/zenodo.25290703](https://doi.org/10.5281/zenodo.25290703)).

## Summary

Building on permanent potential automorphy along a universal odd-degree totally real tower, we construct nonnormal mixed-signature and totally imaginary non-CM automorphy fields, prove completed Rankin–Selberg functional equations over both automorphy and original fields, and establish the joint Sato–Tate law for pairs of elliptic curves in every Frobenius conjugacy class of CM Galois extensions and their abelian extensions (Theorems E, F, G, and Corollary H).

## Repository Contents

- `paper/chebotarev_sato_tate_v2.pdf` — Frozen `v2` manuscript PDF (24 pages).
- `paper/chebotarev_sato_tate_v2.tex` — Public LaTeX source for `v2` (with `paper/figures/*.pdf`).
- Earlier release: tag [`v1.23`](https://github.com/david44hello/paper_chebotarev-sato-tate-cm-pairs/tree/v1.23).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_permanent-potential-automorphy/tree/v1.31/lean (checked with `lake comparator` using `nanoda` 0.4.32). 20 of 28 checked statements are proved unconditionally (18 pure-Mathlib algebraic, group-theoretic, and combinatorial core statements across this paper and its companion covering six core theorems for this paper on nonnormal solvable-tower obstructions, Brauer parity, and pairwise versus triple moment separation and twelve for its companion, together with 2 interface-consistency witnesses), and 8 (the abstract deduction structure of Theorems E–G and Corollary H in this paper and Theorems A–D in its companion) are proved from explicit typed interface structures encoding cited automorphy-lifting results and the arithmetic-geometric and analytic steps proved by hand, passed as theorem inputs (not formalized in Lean, and not custom Lean axioms). Automorphy, Grunwald–Wang class field theory, Rankin–Selberg analytic continuation, global epsilon-factor identities, and the unconditional statements of Theorems E–G and Corollary H are not formalized as stated.

A separate `TauCeti`-based companion (`lean_tauceti/` in the shared repository) holds 19 unconditional core theorems checked in Lean 4 without `lake comparator`.

## License

Copyright (C) Dave Goel 2026–now. All rights reserved. See [`LICENSE`](LICENSE).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v2`** — [`timestamps/v2/TIMESTAMP_PROOF.md`](timestamps/v2/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v2/SHA256SUMS.txt`](timestamps/v2/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 11:00:56 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981310** (`2026-12-23 13:40:58 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
