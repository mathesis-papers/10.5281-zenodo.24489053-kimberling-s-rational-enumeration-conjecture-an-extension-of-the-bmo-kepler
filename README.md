# Kimberling's rational-enumeration conjecture: an extension of the BMO–Kepler closure lemma

**Authors:** Haobo Ma, Wenlin Zhang

For Kimberling's conjecture in the second Comments line of OEIS A371279, revision 11, and A371280, revision 10, we prove that the prescribed ordered construction enumerates the rationals in (0,1] exactly once, by extending the denominator descent for the BMO–Kepler closure lemma in Saha (2025, Solution 14) and Grytczuk–Kisielewicz–Przesławski (2026, Theorem 6.2). For 1 <= p <= q, the fraction p/q belongs to the first q generations, whose minimum is 2^(1-q); a continued-fraction digit sum gives a further generation bound. We determine every position's multiplicity in the related array A371353, correcting its prime-occurrence assertion and displayed examples. We also give short proofs of the linked rational-closure results of Kimberling and Moses (2014).

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24489054](https://doi.org/10.5281/zenodo.24489054)
- Concept DOI: [https://doi.org/10.5281/zenodo.24489053](https://doi.org/10.5281/zenodo.24489053)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [kimberling-rational-enumeration](https://mathesis-omega-research.apps.chrono-ai.fun/papers/kimberling-rational-enumeration?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Kimberling's rational-enumeration conjecture: an extension of the BMO–Kepler closure lemma. Mathesis, version 2. https://doi.org/10.5281/zenodo.24489054

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f3466406d8191001830cf15e84db4578d4891435/D5/S3/Arith/CounterSequences/KimberlingA371279.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f3466406d8191001830cf15e84db4578d4891435/D5/S3/Arith/CounterSequences/KimberlingA371279.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f3466406d8191001830cf15e84db4578d4891435/D5/S3/Arith/CounterSequences/KimberlingA371279.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/f3466406d8191001830cf15e84db4578d4891435/D5/S3/Arith/CounterSequences/KimberlingA371279.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
