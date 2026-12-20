# Reversible Finsler Metrics Guarantee Infinitely Many Closed Geodesics on Projective Spaces and Exotic Spheres

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026 UTC; mathematics unchanged since `v2`, Palomar registry link added)
**Preprint:** [Zenodo DOI 10.5281/zenodo.25177380](https://doi.org/10.5281/zenodo.25177380) | [Hexagon 2612.01952](https://hexagonmath.org/2612.01952)

## Summary

We prove that every smooth, strongly convex, reversible Finsler metric on a closed smooth manifold finitely covered by a simply connected manifold admitting a mod-two homology equivalence in either direction with a simply connected compact rank-one symmetric space (S^n, CP^m, HP^m, or OP^2) carries infinitely many geometrically distinct prime closed geodesics, with no curvature, pinching, genericity, or nondegeneracy assumption. This establishes the unrestricted reversible Finsler closed geodesic theorem across all projective spaces, exotic spheres, homotopy rank-one spaces, simply connected mod-two cohomology spheres, CP^m's, HP^2's, and OP^2's, and all their finite quotients. Combining this with minimal mod-two cobar models, a rank-two differential-operator Hochschild trace, and characteristic-two spectral-sequence squaring, we prove the same unrestricted theorem for every closed smooth manifold of dimension 2 <= n <= 7 with finite fundamental group (arbitrary torsion) and every closed 3-manifold, reaching Katok's sharp irreversibility barrier. Key deductions and supporting results are verified in Lean.

## Repository Contents

- `paper/reversible_finsler_geodesics_v3.pdf` — Manuscript (`v3`, 31 pages; MD5 `a349aae88ca140ea4506a68f0fc3df38`)
- `paper/reversible_finsler_geodesics_v3.tex` — Public LaTeX source (MD5 `c5a8907a96e87213c50ce976fb56b2f5`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Key deductions and supporting results are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_reversible-finsler-geodesics/tree/v2.01/lean) (Apache-2.0). The single theorem compared with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000052`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000052&version=1) (December 18, 2026) covers only the rank-two trace calculation (Lemma 6.3(2)); supporting declarations at `v2.01` remain separate from that single registered comparison.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:55:24 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
