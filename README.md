# FORM-21120 (Part 2): Complexity of Vertex-Irredundant and Edge-Irredundant Matchings

[![Verify Lean 4](https://github.com/sntntHb/p-matchings-irredundant-complexity-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/p-matchings-irredundant-complexity-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311569.svg)](https://doi.org/10.5281/zenodo.25311569)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![Unsolved Science PR](https://img.shields.io/badge/unsolved--science-PR%20%234972-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4972)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Complete Lean 4 formalization resolving **Open Question OP-5** (computational complexity) for the two remaining Section-4 $P$-matching classes from:

> T. Fenstermacher, S. Ganguly, S. T. Hedetniemi, and R. Laskar, *"P-Matchings in Graphs: A Brief Survey with Some Open Problems"*, `arXiv:1805.03334` [math.CO] (2018); *Congressus Numerantium* **231** (2018), pp. 231–238.

Combined with Part 1 (which resolved OP-5 for $`\beta_i, \beta_b, \beta_{cn}, \beta_{on}`$), this completes the NP-completeness classification of all six new $P$-matching parameters introduced in Section 4 of `arXiv:1805.03334`.

## Main Results

1. **Exact Structural Characterizations & Separation**:
   - `ext_private_nbr_iff`: open-neighborhood characterization of external private neighbors with respect to $V(M)$.
   - `edge_irred_iff_ext_neighbor`: exact equivalence between literal Definition 4.2 (existence of an edge $e' \notin M$ incident to $e$ and no other edge of $M$) and the external-neighbor condition ($\forall e = uv \in M, \exists w \notin V(M), uw \in E \lor vw \in E$).
   - `vertex_irred_implies_edge_irred`: every vertex-irredundant matching is edge-irredundant ($`\beta^v_{IR}(G) \le \beta^e_{IR}(G)`$).
   - `completeGraph_irred_separation`: unbounded separation on complete graphs $`K_n`$ ($n \ge 3$): $`\beta^v_{IR}(K_n) = 0`$ while $`\beta^e_{IR}(K_n) = \lfloor(n - 1)/2\rfloor`$.
2. **NP-Completeness of Vertex-Irredundant Matching ($`\beta^v_{IR}`$), even on Split Graphs**:
   - `splitFromBip_is_split` & `bip_induced_matching_iff_split_vertex_irred`: for every bipartite graph $B = (X, P, F)$, the split graph $S(B)$ satisfies $`\beta^v_{IR}(S(B)) = \beta_*(B)`$ (exact equality for all $k \ge 0$).
   - `karp_mis_to_bip_induced_matching`: self-contained polynomial-time Karp reduction from Maximum Independent Set on $G$ (order $n$) to Bipartite Induced Matching on $`B_{n+1}(G)`$: $`\text{HasIndepSet}(G, k) \iff \text{HasInducedMatching}(B_{n+1}(G), (n+1)k)`$.
   - `karp_reduction_beta_v_IR`: exact polynomial-time Karp reduction ($3n(n+1)$ vertices) from Maximum Independent Set to $`\beta^v_{IR}`$ on split graphs.
3. **NP-Completeness of Edge-Irredundant Matching ($`\beta^e_{IR}`$) via Linear-Size Reduction**:
   - `karp_reduction_beta_e_IR`: exact linear-size ($2n + 4m + 8$ vertices) polynomial-time Karp reduction from Maximum Independent Set on $G$ (order $n$, $m$ edges) to $`\beta^e_{IR}`$: $`\text{HasIndepSet}(G, k) \iff \text{HasEdgeIrredMatching}(H(2G_+), k + 2m + 3)`$.

## Files

- `IrredundantMatchingsComplexity.lean`: standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms).
- `lean-toolchain`: pins `leanprover/lean4:v4.36.0`.
- `verify_all.py`: portable stdlib-only Python verification script (exhaustive finite checks, hygiene scan, Lean 4 compilation, and `#print axioms` audit).
- `REPORT.md`: full technical report and theorem summary.

## Verification

```bash
python3 verify_all.py
```

Or compile Lean directly:

```bash
lean IrredundantMatchingsComplexity.lean
```
