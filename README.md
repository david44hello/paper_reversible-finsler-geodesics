# Reversible Finsler Metrics Guarantee Infinitely Many Closed Geodesics on Projective Spaces and Exotic Spheres

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/TUYSZ.GTCIQ  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25550558  
**Preprint (Zenodo, all versions):** https://doi.org/10.5281/zenodo.25177380  
**Preprint (Hexagon):** https://hexagonmath.org/2612.01952

## Summary

We prove that every smooth, strongly convex, reversible Finsler metric on a closed smooth manifold finitely covered by a simply connected manifold admitting a mod-two homology equivalence in either direction with a simply connected compact rank-one symmetric space (S^n, CP^m, HP^m, or OP^2) carries infinitely many geometrically distinct prime closed geodesics, with no curvature, pinching, genericity, or nondegeneracy assumption. This establishes the unrestricted reversible Finsler closed geodesic theorem across all projective spaces, exotic spheres, homotopy rank-one spaces, simply connected mod-two cohomology spheres, CP^m's, HP^2's, and OP^2's, and all their finite quotients. Combining this with minimal mod-two cobar models, a rank-two differential-operator Hochschild trace, and characteristic-two spectral-sequence squaring, we prove the same unrestricted theorem for every closed smooth manifold of dimension 2 <= n <= 7 with finite fundamental group (arbitrary torsion) and every closed 3-manifold, reaching Katok's sharp irreversibility barrier.

## Repository Contents

- `paper/reversible_finsler_geodesics_v4.pdf` — preprint PDF (`v4`, 31 pages)
- `paper/reversible_finsler_geodesics_v4.tex` — LaTeX source (`v4`, compiles with `pdflatex`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_reversible-finsler-geodesics/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000052&version=1 ). The one checked statement (the algebra behind part 2 of Lemma 6.3 for every q ≥ 2: the differential, a rank-two trace that vanishes on boundaries and commutators, and a number of independent cycle classes that grows without bound) is proved unconditionally using only Lean's three standard axioms. Theorems 1, 2, and 4.9, Propositions 2.3, 3.3, 4.4, 4.6, 5.1, 6.1, and 6.2, Corollary 2.2, and Lemmas 2.1, 3.1, 3.2, 4.1–4.3, 4.5, 4.7, 4.8, 6.3, and A.1–A.5 are not formalized as stated.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:24 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 03:21:10 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981266** (`2026-12-23 03:27:48 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
