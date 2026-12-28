# Sharp radius thresholds for extracting regular simplices from ball intersections

Siyuan Li

Read the [paper](main.pdf) or the [LaTeX source](main.tex).

Suppose an intersection of closed balls in Euclidean space contains
$k$ points at pairwise distances at least one. How small must the
radii be to guarantee $k$ points in the intersection at pairwise
distances exactly one?

## Results

For $k \ge 3$ and $d \ge k-1$, let $R_{k,d}$ be the largest radius
bound that works for all such intersections in dimension $d$.
The family of balls may be infinite and the radii may differ.

* For each fixed $k$, the sharp bound is independent of the
  dimension once $d \ge k-1$.
* For an equilateral triangle, the sharp radius bound is $1$.
* For a regular tetrahedron, it is $\sqrt{5-2\sqrt2}/2$.
* The sharp bound uniform in $k$ and $d$ is $1/\sqrt2$.
  As $k$ tends to infinity, uniformly in $d \ge k-1$,

$$
R_{k,d}^2 = \frac12 + \frac{(2-\sqrt2)^2}{k^2} + O(k^{-3}).
$$

For each $k,d$ the implication holds at $R_{k,d}$. For every
$R>R_{k,d}$, finitely many balls of radius exactly $R$ suffice for a
counterexample. The given points can be affinely independent interior
points with all pairwise distances strictly greater than one.

The finite bounds in Theorem 1 come from two constructions. The
upper bound uses a cross-polytope in a lens and is strict for odd
$k \ge 5$. The proof of the asymptotic formula builds the simplex
in two groups and translates both groups by the same vector.

The paper also classifies optimal triples and quadruples under the
corresponding radius bounds when the maximum possible minimum
distance is one. For four points the only possible shapes are a unit
regular tetrahedron and a unit square. In dimension at least four,
a finite family of defining balls rules out the square.

The positive triangle implication also appears in
[Lemma 2 of a companion paper](https://github.com/SatoriYoukai/borsuk-diameter-triangles/blob/a3d0823bbb5eb8b1aae022a21c1243c36ad44268/main.pdf).
The present paper treats extraction and sharpness in arbitrary
dimension. It does not resolve the four-dimensional Borsuk problem.

## Verification

The proofs are self-contained. Run `tectonic main.tex` to rebuild
the PDF, including the vector diagram. The [checksums](SHA256SUMS)
identify the distributed files. PDF metadata may change on recompilation.

Siyuan Li organised the research and set the goals and acceptance
criteria. OpenAI Codex with GPT models developed the proofs, wrote
the manuscript and conducted the internal reviews. There has been
no independent human verification. We make no priority claim.
