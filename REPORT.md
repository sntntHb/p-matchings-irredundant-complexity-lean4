# Technical Report: FORM-21120 (Part 2, `arXiv:1805.03334`)

## 1. Source Problem and Literature Audit (2018–2026)

- **Target Paper**: T. Fenstermacher, S. Ganguly, S. T. Hedetniemi, and R. Laskar, *"P-Matchings in Graphs: A Brief Survey with Some Open Problems"*, `arXiv:1805.03334` [math.CO] (9 May 2018); *Congressus Numerantium* **231** (2018), pp. 231–238.
- **Excluded / Previously Resolved Scope**:
  - Complexity of disconnected matching $`\beta_{dc}`$ (Gomes et al. 2021/2023).
  - Nordhaus–Gaddum bounds (OP-4), acyclic matching sum/product bounds, OP-1 bounds for $`\beta_{cn}, \beta_{on}, \beta^e_{IR}, \beta^v_{IR}, \beta_i, \beta_i^-, \beta_b, \beta_b^-`$, and OP-5 Karp reductions for $`\beta_i, \beta_b, \beta_{cn}, \beta_{on}`$ (Part 1).
- **Verified Still-Open Targets Resolved Here**:
  - Literature searches across 2018–December 2026 confirm zero prior NP-completeness proofs or polynomial-time algorithms for $`\beta^v_{IR}`$ (Definition 4.1) or $`\beta^e_{IR}`$ (Definition 4.2).
  - This work resolves **OP-5 (Computational Complexity)** for both $`\beta^v_{IR}`$ (vertex-irredundant matching, proved NP-complete even on split graphs) and $`\beta^e_{IR}`$ (edge-irredundant matching, proved NP-complete via a linear-size reduction), completing OP-5 for all six Section-4 $P$-matching classes.
- **Remaining Open Parts in `arXiv:1805.03334`**:
  - OP-2 (characterization theorems for maximum $P$-matchings) and OP-3 (non-circular Gallai-type parameters $`\alpha_P`$).

## 2. Formalized Theorems (`IrredundantMatchingsComplexity.lean`)

All 9 main theorems are proved from first principles in standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms, zero warnings):

| Theorem | Mathematical Statement | Axioms |
| :--- | :--- | :--- |
| `ext_private_nbr_iff` | $w$ is an external private neighbor of $u$ wrt $S \iff u \in S \land w \notin S \land uw \in E \land \forall x \in S \setminus \{u\}, xw \notin E$ | `[]` |
| `edge_irred_iff_ext_neighbor` | $M$ is edge-irredundant (literal Def. 4.2) $\iff M$ is a matching and $\forall uv \in M, \exists w \notin V(M), uw \in E \lor vw \in E$ | `[propext, Classical.choice, Quot.sound]` |
| `vertex_irred_implies_edge_irred` | Every vertex-irredundant matching is edge-irredundant ($`\beta^v_{IR}(G) \le \beta^e_{IR}(G)`$) | `[propext, Classical.choice, Quot.sound]` |
| `completeGraph_irred_separation` | For all $n \ge 3$, $`\beta^v_{IR}(K_n) = 0`$ and $`\beta^e_{IR}(K_n) \ge \lfloor (n - 1)/2 \rfloor`$ | `[propext, Classical.choice, Quot.sound]` |
| `splitFromBip_is_split` | $S(B)$ is a split graph (clique $X \sqcup Y$, independent set $P$) | `[propext]` |
| `bip_induced_matching_iff_split_vertex_irred` | $\text{HasInducedMatching}(B, k) \iff \text{HasVertexIrredMatching}(S(B), k)$ for every bipartite $B$ and $k \in \mathbb{N}$ | `[propext, Classical.choice, Quot.sound]` |
| `karp_mis_to_bip_induced_matching` | $`\text{HasIndepSet}(G, k) \iff \text{HasInducedMatching}(B_{n+1}(G), (n+1)k)`$ | `[propext, Classical.choice, Quot.sound]` |
| `karp_reduction_beta_v_IR` | $`\text{HasIndepSet}(G, k) \iff \text{HasVertexIrredMatching}(S(B_{n+1}(G)), (n+1)k)`$ (split graph of order $3n(n+1)$) | `[propext, Classical.choice, Quot.sound]` |
| `karp_reduction_beta_e_IR` | $`\text{HasIndepSet}(G, k) \iff \text{HasEdgeIrredMatching}(H(2G_+), k + 2m + 3)`$ (order $2n + 4m + 8$) | `[propext, Classical.choice, Quot.sound]` |

## 3. Proof Ideas Summary

- **OP-5 Part A ($`\beta^v_{IR}`$ on Split Graphs)**:
  1. **Bipartite Induced Matching → Split Vertex-Irredundant Matching** (`bip_induced_matching_iff_split_vertex_irred`): Given a bipartite graph $B = (X, P, F)$, form the split graph $S(B)$ with clique $C = X \sqcup Y$ ($Y \cong X$), independent set $P$, and cross-edges $F$ between $X$ and $P$ (no edges between $Y$ and $P$). An induced matching $`\{x_i p_i\}_{i=1}^k`$ in $B$ maps to $`\{x_i y_{x_i}\}_{i=1}^k`$ in $S(B)$ with external private neighbors $`p_i \in P \setminus V(M)`$. Conversely, for any vertex-irredundant matching $M$ in $S(B)$ of size $k \ge 2$, every edge of $M$ intersects the clique $C$, so $|V(M) \cap C| \ge 2$, which prevents any $w \in C \setminus V(M)$ from being an external private neighbor. Hence every edge $e \in M$ has an external private neighbor $`p_e \in P \setminus V(M)`$ adjacent to a unique endpoint $`u_e \in e \cap X`$, yielding an induced matching $`\{u_e p_e : e \in M\}`$ of size $k$ in $B$. (The cases $k = 0, 1$ also hold identically.)
  2. **Maximum Independent Set → Bipartite Induced Matching** (`karp_mis_to_bip_induced_matching`): Given $G$ on $n$ vertices, let $`B_{n+1}(G)`$ have $X = P = V(G) \times \{0, \dots, n\}$ with edge $((u, r), (v, s))$ iff $(u = v \land r = s) \lor uv \in E(G)$. Any independent set $I$ of size $k$ gives $(n+1)k$ diagonal edges. Conversely, in any induced matching $`M_*`$ of size $(n+1)k$, let $D$ be the set of vertices $u \in V(G)$ having a diagonal edge in $`M_*`$. Then $D$ is independent in $G$, each $u \in D$ contributes at most $n+1$ edges to $`M_*`$, and each $u \notin D$ contributes at most $1$ edge (any cross-edge $`((u, r_1), (v, s_1))`$ has $uv \in E(G)$, so all $`(u, r_2)`$ are adjacent to $`(v, s_1)`$). Thus $(n+1)k \le (n+1)|D| + n$, forcing $|D| \ge k$.
- **OP-5 Part B ($`\beta^e_{IR}`$ via Linear-Size Reduction)**:
  Given $G$ on $n$ vertices and $m$ edges, form $`G_+ = G \sqcup K_2`$ (order $n+2$, $m+1$ edges) and $`2G_+ = G_+ \sqcup G_+`$. Construct $`H(2G_+)`$ of order $2n + 4m + 8$ by making $`V(2G_+)`$ a clique and attaching to each edge $`e = uv \in E(2G_+)`$ a 2-vertex gadget $`(a_e, b_e)`$ with edges $`a_e b_e, a_e u, a_e v`$ ($`b_e`$ has degree 1). An independent set $S$ of size $k$ in $G$ yields $`I_+ = S \cup \{p\}`$ in $`G_+`$ (size $k+1$); pairing $(v, 0)(v, 1)$ for $`v \in I_+`$ together with all $2(m+1)$ edges $`a_e b_e`$ yields an edge-irredundant matching of size $k + 2m + 3$. Conversely, for any edge-irredundant matching $M$ of size $k + 2m + 3$, the unsaturated set $`U = V(H(2G_+)) \setminus V(M)`$ has size $|U| = 2(n + 1 - k)$. For each edge $`e = uv \in E(2G_+)`$, if neither $`a_e`$ nor $`b_e`$ lies in $U$, then $`b_e`$'s unique neighbor forces $`a_e b_e \in M`$, and edge-irredundancy forces $u \in U$ or $v \in U$. Thus $U$ induces a vertex cover $C$ of $`2G_+`$ with $|C| \le |U| = 2(n + 1 - k)$; by pigeonhole, one copy $`C_c`$ of $`G_+`$ has $`|C_c| \le n + 1 - k`$ and must cover the extra $`K_2`$ edge, leaving a vertex cover of $G$ of size at most $n - k$ and hence an independent set of $G$ of size at least $k$.

## 4. Verification Summary

- `verify_all.py` passes with exit code `0`:
  - Exhaustive check of Definition 4.2 equivalence and $`\beta^v_{IR} \le \beta^e_{IR}`$ on all 74 graphs of order $n \in \{2, 3, 4\}$, plus exact separation on $`K_3, \dots, K_7`$.
  - Exhaustive check of OP-5 Part A: Theorem 6 on all 170 bipartite graphs ($1 \le |X|, |P| \le 3, |X|+|P| \le 5$), Theorem 7 on all 12 graphs of order $n \in \{0, 1, 2, 3\}$, and composed Theorem 8 on all graphs of order $n \in \{0, 1, 2\}$.
  - Exhaustive check of OP-5 Part B (Theorem 9) on all graphs with $`|V(H(2G_+))| \le 16`$.
  - Source hygiene scan + Lean 4 (`v4.36.0`) compilation (0 errors, 0 warnings) + `#print axioms` audit on all 9 main theorems.
