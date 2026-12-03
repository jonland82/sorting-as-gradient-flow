# Sorting as Gradient Flow on the Permutohedron

Jonathan R. Landers, 2026

This repository accompanies the manuscript **Sorting as Gradient Flow on the Permutohedron**. The paper treats sorting as directed motion through permutation space: adjacent swaps walk along edges of the permutohedron, comparison half-spaces shrink the set of feasible order types, and a continuous flow moves directly toward the sorted vertex $v_s=(1,2,\ldots,n)$. Comparisons remove informational ambiguity, while the flow removes metric distance; these are complementary descriptions rather than the same process.

The continuous model begins with a quadratic measure of rank displacement, whose ambient gradient points straight toward the sorted state:

$$
V(x)=\frac12\|x-v_s\|^2,
\qquad
\dot x=-\nabla V(x)=v_s-x.
$$

Solving this linear flow gives exact exponential contraction, so the farthest starting point determines the maximal time to reach a fixed Euclidean threshold $\varepsilon$:

$$
\|x(t)-v_s\|=\|x(0)-v_s\|e^{-t},
\qquad
t_{\max}(\varepsilon)
=\log\frac{\mathrm{diam}(\mathcal P_n)}{\varepsilon}
=\Theta(\log n).
$$

The permutohedron has $\dim(\mathcal P_n)=n-1$ independent directions, and multiplying this dimension by the relaxation time recovers the classical sorting scale; equivalently, if $C(n)$ is the optimal worst-case comparison count, then its per-item normalization has the same logarithmic order:

$$
\dim(\mathcal P_n)t_{\max}(\varepsilon)=\Theta(n\log n),
\qquad
\frac{C(n)}{n}=\Theta(\log n)=\Theta\!\left(t_{\max}(\varepsilon)\right).
$$

The decision-tree argument remains the computational proof that $C(n)=\Theta(n\log n)$; the flow independently produces the same scale from the permutohedron's dimension, diameter, and contraction law.

## Project Page

Live project page: <https://jonland82.github.io/sorting-as-gradient-flow/>

Code repository: <https://github.com/jonland82/sorting-as-gradient-flow>

The GitHub Pages entry point is [`index.html`](index.html). It gives an intuitive project-page version of the paper: the decision-tree lower bound supplies the information scale, the permutohedron supplies the geometry, and the paper's ambient gradient-flow formulation supplies the continuous relaxation that makes contraction visible.

## Main Paper

[**Sorting as Gradient Flow on the Permutohedron**](sorting_as_gradient_flow.pdf) is the main paper of this repository. The mathematical overview, figure-generation script, and proof verification suite below accompany this manuscript.

Read on arXiv: [arXiv:2504.16706](https://arxiv.org/abs/2504.16706).

The geometry note and flattening-entropy manuscript are supplemental and future work, collected [below](#supplemental-and-future-work).

## Supporting Code

- [`sorting-as-gradient-flow_paper-figures.py`](sorting-as-gradient-flow_paper-figures.py)
  Figure-generation script for the manuscript.

## Mathematical Story

Sorting starts with a factorial search space. For distinct inputs, there are

$$
n!
$$

possible order types. A deterministic comparison sorter can be modeled by a binary decision tree, so a correct tree must have at least the factorial number of leaves. A binary tree of height h has at most that many leaves only if

$$
2^h \ge n!,
$$

and therefore

$$
h \ge \log_2(n!) = \Theta(n \log n).
$$

The paper places this familiar lower bound inside the geometry of the permutohedron. Let

$$
v_s = (1,2,\ldots,n)
$$

be the sorted rank word. The permutohedron is

$$
\mathcal P_n = \mathrm{conv}\{\pi(v_s): \pi \in S_n\}.
$$

Its vertices are rank words. Adjacent transpositions are edges of the 1-skeleton, so adjacent-swap algorithms move locally from vertex to vertex. That local geometry resolves inversions one at a time and naturally gives the quadratic regime. The same quadratic potential used by the continuous flow decreases strictly under every inversion-removing adjacent swap.

General comparisons act differently. Comparisons occur between current positions, but their outcomes must be recorded in a common coordinate frame. If positions $a$ and $b$ contain original items $p_t(a)$ and $p_t(b)$, a less-than outcome becomes the candidate-rank inequality

$$
r_{p_t(a)} < r_{p_t(b)}.
$$

Each outcome selects a half-space in fixed original-item coordinates. A sorting algorithm therefore does not merely walk the polytope; it repeatedly cuts the feasible candidate rank maps until one vertex remains. This is the geometric version of the decision-tree story: comparison information collapses the feasible set.

## Gradient-Flow Relaxation

The continuous part of the paper introduces the potential

$$
V(x) = \frac{1}{2}\|x-v_s\|^2,
$$

whose ambient Euclidean gradient flow is

$$
\dot{x}(t) = -\nabla V(x(t)) = v_s - x(t).
$$

The solution contracts exactly:

$$
x(t) = v_s + (x(0)-v_s)e^{-t},
$$

so that

$$
\|x(t)-v_s\|^2 = \|x(0)-v_s\|^2 e^{-2t}.
$$

This is the manuscript's central modeling move. It is not claimed to be the literal path of a discrete sorting algorithm; it is a relaxation that puts local walks, global comparison constraints, and straight-line rank-displacement contraction inside one frame.

For a Euclidean threshold $0<\varepsilon<\mathrm{diam}(\mathcal P_n)$, the exact worst-case relaxation time over the permutohedron is

$$
t_{\max}(\varepsilon)
= \log\frac{\mathrm{diam}(\mathcal P_n)}{\varepsilon}
= \frac{1}{2}\log\frac{n(n^2-1)}{3\varepsilon^2}.
$$

For every fixed $\varepsilon>0$, this gives

$$
\dim(\mathcal P_n)\,t_{\max}(\varepsilon)
= \Theta(n\log n).
$$

Equivalently, $\dim(\mathcal P_n)\log\mathrm{diam}(\mathcal P_n)=\Theta(n\log n)$. This factorization is intrinsic to the polytope and its quadratic relaxation.

To compare it with classical sorting, let $C(n)$ be the optimal worst-case number of comparisons and define the normalized comparison clock

$$
\tau(n)=\frac{C(n)}{n}.
$$

The classical bounds give $\tau(n)=\Theta(\log n)$, matching the asymptotic order of $t_{\max}(\varepsilon)$. This does not identify a unit of flow time with a sweep of comparisons: the rigorous lower-bound proof remains the classical decision-tree argument, while the flow supplies an independently derived geometric scale.

The relationship between constraint geometry and the ambient flow is especially simple. If a closed convex metric constraint

$$
K \subseteq \mathcal P_n
$$

contains the sorted vertex $v_s$, then for every $x\in K$ the descent direction already lies in the tangent cone and projection is inactive:

$$
v_s-x\in T_K(x),
\qquad
\Pi_{T_K(x)}(v_s-x)=v_s-x.
$$

Thus the projected flow agrees with the ambient flow whenever the target remains feasible. Comparison half-spaces should be read as describing information reduction, while the Euclidean flow separately measures metric contraction. If a metric constraint excludes $v_s$, constrained descent instead approaches the point in that region nearest to $v_s$.

## Proof Verification Suite

The supporting [`proof_verification_suite/`](proof_verification_suite/) provides reproducible checks for the paper's principal mathematical claims. Install its small scientific-Python dependency set and run every check from the repository root:

```powershell
python -m pip install -r proof_verification_suite/requirements.txt
python proof_verification_suite/run_all.py
```

The suite checks the decision-tree bound, permutohedron affine geometry, fixed-coordinate comparison histories, adjacent-swap potential descent, the exact gradient-flow solution and contraction law, reverse-permutation distance and diameter, subset-sum constraints, braid hyperplanes, and target-feasible tangent-cone projection. See [`proof_verification_suite/README.md`](proof_verification_suite/README.md) for the claim-by-claim coverage table and commands for running individual scripts.

Symbolic identities are checked exactly. Exhaustive permutation checks cover explicitly documented finite ranges, while numerical optimization checks use a fixed random seed and floating-point tolerances. Those numerical experiments are diagnostics rather than formal proofs in arbitrary dimension, and the suite preserves the manuscript's distinction between comparison information and metric flow.

## Supplemental and Future Work

These companion works develop broader directions inspired by the main sorting paper.

### Supplemental Note: Extracting Geometry from Computation

[**Extracting geometry from computation: distance, disorder, and algorithmic bounds**](geometry_note/geometry_note.pdf) (December 1, 2026) explores legal operations, geometric progress certificates, and runtime bounds. [LaTeX source](geometry_note/operation_geometry.tex).

The [geometry note](geometry_note/geometry_note.pdf) makes the operational connection explicit. Start with states, goals, and legal transitions of cost $c(x,y)$. If a nonnegative potential $h$ vanishes exactly at the goals and satisfies

$$
h(x)-h(y)\leq c(x,y),
$$

then telescoping along any terminating computation gives a total cost of at least $h(x)$. If every non-goal state admits a move attaining equality and move costs have a fixed positive lower bound, repeatedly choosing such moves reaches a goal at cost exactly $h(x)$. Finding the moves and evaluating the potential also require accounting.

For finite connected reversible unit-cost systems, the note gives an exact reconstruction procedure within the class of **partial cubes**: graphs admitting a binary embedding that preserves every graph distance. Edge-distance comparisons recover the unique nonconstant coordinate partitions, up to reordering and complementation, using the minimum number of binary coordinates. Adjacent-swap sorting gives a concrete example: each coordinate records the relative order of an item pair, and

$$
d_G(\pi,\sigma)
=\sum_{a<b}|f_{ab}(\pi)-f_{ab}(\sigma)|.
$$

For the increasing target, this is the inversion count. Every inversion-removing adjacent swap decreases it by exactly one, so any sequence of such moves is optimal in the adjacent-swap model. The minimum binary dimension is $\binom n2$; the usual permutohedron has affine dimension $n-1$. These dimensions describe different representations, and the exact worst-case $\Theta(n^2)$ adjacent-swap bound concerns a different operation model from comparison sorting.

Dijkstra supplies a second geometry. For a directed graph with nonnegative arc lengths, the input inequalities $p_s=0$ and $p_v-p_u\leq w_{uv}$ define a polyhedron whose coordinatewise greatest point is the shortest-path distance vector on reachable vertices. A hybrid ODE advances the distance frontier between arrival events and resets residual arrival times during relaxation. Exact event simulation reproduces Dijkstra: $n$ settlements and $m$ arc scans, implemented with an indexed binary heap, give $O((n+m)\log n)$ work.

This ties the overall framework together: gradient flow describes metric contraction, comparisons remove information, and operation-based certificates explain when geometric progress yields a computational bound. Continuous time alone does not determine runtime. The note accounts for geometry construction and traversal costs, and its automatic extraction result is limited to partial cubes; a general discovery procedure remains an open direction.

### Future Work: Flattening Entropy

[**Flattening Entropy**](flattening_entropy.pdf) is an in-progress companion manuscript on preprocessing and residual comparison work.

The companion manuscript develops the broader idea that computational models induce geometries on state space. In that language, a lower bound is a geometric obstruction to flattening the problem inside the permitted model.

Counting sort is treated as a literal flattening in histogram coordinates. Comparison sorting carries flattening entropy

$$
F_{\mathrm{cmp}}(n) = \log(n!) + O(1).
$$

Ordered bucketization removes an exact multinomial block of entropy. If the bucket occupancies are

$$
n_1,\ldots,n_B,
$$

the flattening gain is

$$
G(x;\beta)
= \log(n!) - \sum_{j=1}^B \log(n_j!)
= \log\frac{n!}{\prod_{j=1}^B n_j!},
$$

and the residual within-bucket comparison entropy is

$$
F_{\mathrm{res}}(x;\beta)
= \sum_{j=1}^B \log(n_j!).
$$

Radix sorting appears as the iteration of this partial-flattening principle: each ordered pass removes another layer of residual entropy until the comparison problem has been trivialized.

## Repository Status

Archived materials are in [`old_draft/`](old_draft/).
