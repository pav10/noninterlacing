# Salem campaign · 17b · A simultaneous determinant bounds the full spread of lattice slopes

**Theorem.** Let Λ be a rank d Euclidean lattice, A a nonsingular endomorphism with AΛ ⊂ Λ, and s₁ ≥ ⋯ ≥ s_d its singular values. Let V₀ = 0 ⊊ V₁ ⊊ ⋯ ⊊ Vₖ be the Harder–Narasimhan flag of Λ, ending at the full space. Slopes μᵢ here are logarithms of covolumes divided by ranks, in increasing order. Then

$$
\sum_{i=1}^{k-1}(\mu_{i+1}-\mu_i)\left(\dim V_i-\dim(V_i\cap AV_i)\right)\ \le\ \sum_{\nu=1}^d\log^+ s_\nu.\tag{1}
$$

If A has no nonzero proper invariant rational subspace then the entire slope spread μₖ − μ₁ is bounded by the same right side. There is no factor depending on the rank.

# Lattice convention

A rational subspace carries the intersection lattice and a quotient carries the projected lattice in the orthogonal complement of the kernel. Log covolumes add under such quotients. A lattice of slope μ is semistable if every nonzero sublattice has slope ≥ μ. Every nonzero quotient by a saturated sublattice then has slope ≤ μ.

For completeness, the flag is obtained by taking the largest subspace of minimum slope and repeating on its quotient. Existence of a minimum follows from discreteness of the exterior lattices, since the covolume of a primitive rank-r sublattice is the length of its basis wedge. Log covolume b on rational subspaces satisfies

$$
b(U+W)+b(U\cap W)\le b(U)+b(W).
$$

Extend an intersection basis to bases on each side and project away the common space. The combined projected volume is at most the product of the two volumes. Saturating the sum can only decrease it. Thus the sum of minimum-slope subspaces is still minimizing. In the quotient by the largest such subspace the minimum slope is strictly greater, by additivity and maximality. This constructs the flag with semistable graded lattices Bᵢ = Vᵢ/Vᵢ₋₁.

# Relative position of the flags

For any rational flag define

$$
a_{ij}=\dim(V_i\cap A^{-1}V_j),\qquad r_{ij}=a_{ij}-a_{i-1,j}-a_{i,j-1}+a_{i-1,j-1}.
$$

These are nonnegative because rᵢⱼ is the dimension of the intersection indexed by (i,j) modulo the sum of those at (i−1,j) and (i,j−1). Choosing representatives of bases in these quotients gives a common adapted basis. Indeed by induction the representatives with indices at most (i,j) span the intersection, and by telescoping their number is its dimension. The row and column sums of r are the block dimensions. In particular

$$
\sum_{u\le i<v}r_{uv}=\dim V_i-\dim(V_i\cap AV_i).\tag{2}
$$

# One simultaneous determinant

Define rational subspaces of the graded spaces and a quotient by

$$
S_i=\big(V_{i-1}+(V_i\cap A^{-1}V_i)\big)/V_{i-1},\quad D_i=B_i/S_i,\quad
T_j=\big(V_{j-1}+(AV_{j-1}\cap V_j)\big)/V_{j-1}.
$$

The dimensions of Dᵢ and Tⱼ are the row and column sums restricted to i < j. Their total on either side is t = Σ_{i<j} rᵢⱼ. Choose bases of Dᵢ and bases of the dual spaces of Tⱼ. Lift the former to vectors u in Vᵢ and the latter to covectors φ vanishing on Vⱼ₋₁. Consider the square matrix with entries φ(Au).

**Lift independence.** In block i a column lift can change by a vector in Vᵢ₋₁ + (Vᵢ ∩ A⁻¹Vᵢ). Subtracting combinations of earlier columns reduces its change to that of a vector with image in Vᵢ. This follows by successively projecting the Vᵢ₋₁ component onto Dᵢ₋₁, then Dᵢ₋₂ and so on, leaving only terms with images in Vᵢ. Thus the remaining change is supported on row blocks j ≤ i.

Write a for the number of selected columns in blocks before i and b for the number of selected rows through i. On row blocks j > i those a columns have rank at most

$$
\dim AV_{i-1}-\dim(AV_{i-1}\cap V_i)=\sum_{u<i,\ v>i} r_{uv}=a-b.
$$

Together with the changing column supported on the first b rows, the resulting a + 1 columns have rank at most (a−b) + b = a. Thus the determinant does not change.

To check row lifts and nonvanishing, take first the Dᵢ bases from the common adapted basis, using i < j only. For these column lifts, order columns by target j. Their images lie in Vⱼ and give a basis of Tⱼ modulo Vⱼ₋₁ by the definition of the common adapted basis. The pairing matrix is block triangular with invertible diagonal blocks independent of row lifts. Arbitrary bases of Dᵢ are obtained by invertible column changes within each original domain block i, followed by lift changes already treated. This proves both assertions for all choices.

**Volume bound.** Take integral lattice bases of Dᵢ and dual lattice bases of Tⱼ. Integral lifts exist by the quotient definition and the fact that saturated sublattices are direct summands over ℤ. The determinant is a nonzero integer Δ, with Δ = 1 in the empty case. Take instead orthogonal lifts, realizing D = ⊕ Dᵢ and T = ⊕ Tⱼ in the orthogonal graded decomposition. The same determinant has absolute value

$$
|\Delta|=\left|\det(\operatorname{proj}_{T}A|_{D})\right|\frac{\prod_i\operatorname{covol}D_i}{\prod_j\operatorname{covol}T_j}.
$$

Semistability of the Bᵢ bounds the log covolumes in the numerator above by μᵢ dim Dᵢ and in the denominator below by μⱼ dim Tⱼ. The determinant of the compression is at most the product of the largest t singular values. Hence

$$
\log|\Delta|+\sum_{i<j}r_{ij}(\mu_j-\mu_i)\le\sum_{\nu=1}^{t}\log s_\nu\le\sum_{\nu=1}^d\log^+s_\nu.\tag{3}
$$

Equations (2) and (3) give (1). If A is irreducible every proper nonzero flag space contributes a positive integer in (2), proving the spread bound. If the right side of (1) is < log 2 one also has |Δ| = 1.

# Arithmetic consequence

Let α be a nonzero algebraic integer of degree d, K = ℚ(α), and Λ any full lattice in K preserved by multiplication by α. Use the Euclidean embedding metric with an arbitrary positive weight per real embedding or complex pair, taking the ordinary complex contribution as twice squared modulus. Multiplication by α has singular values given by the absolute conjugates with multiplicities. It has no nonzero proper invariant rational subspace, since such a subspace would be a K-submodule of K. Thus

$$
\mu_{\max}-\mu_{\min}\le\log M(\alpha).
$$

Write μ̄ = log covol(Λ)/d. For every rank-r sublattice W one has

$$
\log\operatorname{covol} W\ \ge\ r\bar\mu-\frac{r(d-r)}d\log M(\alpha).\tag{4}
$$

Intersect W with the successive flag spaces. The projected lattices in Bᵢ have covolumes at least exp(μᵢ times their ranks). Their product is a lower bound for covol W since orthogonal projection away from the whole previous flag space contracts at least as much as projection away from just its intersection with W. The log is therefore bounded below by the sum of the r smallest slopes counted with multiplicity. Their average and the average of the remaining slopes differ by at most log M(α), proving (4). Complementary primitive sublattices give the dual estimate with mean −μ̄.

For a Salem order with metric Eₜ of [17a](17a-the-sharp-relative-unit-gap-and-a-theta-variation.md), μ̄ = log |disc O|/(2d) by the embedding determinant. The spread bound is log λ. It controls relative volumes, without determining the location of their mean. Applying (4) to the vector 1 at t = 0 yields an upper bound on the root discriminant.

**Attribution.** The simultaneous determinant and stability argument are from the joint assignment. The proof here uses adapted columns to handle row lifts directly. No priority claim is intended.
