# Salem campaign · 11a · Simultaneous interpolation on conjugate grids

**Result.** Moving several coordinates at a time in grids of conjugates permits interpolation in lower degree per coordinate. With ordinary Frobenius information and the usual row norm estimate, the derivative cost consumes that saving. The ceiling below allows any dimension, all subsets of coordinates at the same prime simultaneously, and arbitrary finite sets of partial derivatives closed under decreasing their orders. It accounts for local dependence between the different subsets at each prime.

# 1. The test and its scope

Let F be a monic integral polynomial of degree d ≥ 3 with distinct nonzero roots α. Let Fₚ have roots αᵖ with multiplicities. Suppose Fₚ is squarefree and coprime to F for the primes in the test. This holds for Salem numbers. Write L = log M(F), H = log d, h = log H, T = H/h, and consider large d. Choose an integer r ≥ 1. Use the full grids of dʳ points with the following coordinates.

- At the center use F in every coordinate. The set of derivative indices is A.

- For a prime p and a nonempty subset I of the r coordinates, use Fₚ on I and F elsewhere. Denote the derivative set at that grid by \(A_{p,I}\).

All derivative sets are finite subsets of the nonnegative integer r-tuples and closed under coordinatewise decrease. Allow empty sets and use finitely many primes. Write n for the sum of their cardinalities, N = dʳn, and Mᵢ for one plus the largest order of differentiation in coordinate i in any row. Take any N monomials in r variables with individual degrees at most Wᵢ for which the evaluation matrix with these Hasse derivatives is invertible. An order a Hasse derivative takes the coefficient at increment to the power a in Taylor expansion. Use |a| for the sum of the entries.

$$
B=\frac{n}{2}\log N+\sum_{\text{grids}}\sum_{a\text{ at grid}}\sum_{i=1}^r\log\binom{W_i}{a_i},\qquad
D=\sum_{\text{grids}}\#\{\text{indices at grid}\}\sum_{i=1}^r\frac{W_i}{d}\,q_i.
$$

Here qᵢ = p on the changed coordinates of a p-grid and 1 elsewhere. The standard row estimate and the local determinant exponents cₚ defined below give

$$
\sum_p c_p\log p\ \le\ B+LD.\tag{1}
$$

We measure the contribution obtainable from the elementary amount of collision between F and Fₚ. Put

$$
w_p=d^{-1}v_p\operatorname{Res}(F,F_p)\ge1,\qquad G=\sum_p(c_p/w_p)\log p.
$$

The bound wₚ ≥ 1 follows from Fₚ ≡ F modulo p. When the p-part is minimal, cₚ/wₚ = cₚ. In particular the theorem bounds any local exponents guaranteed for general pairs of monic polynomials congruent modulo p, since the pair F, F+p has wₚ = 1. It also bounds normalized exponents for the actual inputs.

**Theorem.** Uniformly in all the choices above,

$$
\frac{(G-B)_+}{D}=O(T^{-3}).
$$

If every changed set I has at least two elements, the bound is O(T to power −7/2). Thus the extra coordinates and their simultaneous local interpolation do not improve the order in this comparison. The theorem does not bound surplus divisibility wₚ, simultaneous coincidences with other prime grids at p, extra divisibility particular to a chosen minor, or savings from a better archimedean estimate.

# 2. Integral rows and the size of a minor

For a grid with coordinate polynomials Gᵢ expand any integral polynomial uniquely as

$$
P(X)=\sum_a P_a(X)\prod_i G_i(X_i)^{a_i},\qquad \deg_i P_a<d.
$$

This is successive division by monic polynomials. Keep the dʳ ordinary coefficients of Pₐ for each derivative a in the set at the grid. These are the integral rows. For p use the map from all integral polynomials to the integral rows of just the center and all grids labelled by p. Define dʳcₚ to be the p-adic valuation of the index of its image in the integer target, with zero for an empty target. Full row rank follows from invertibility and the change of rows below. Every square determinant of all N integral rows is divisible by p to at least this valuation, by expansion along the specified rows.

At the roots the map to the Hasse derivative rows is block triangular by total order. Its diagonal maps Pₐ to its grid evaluation multiplied pointwise by the product of the derivatives Gᵢ′ raised to powers aᵢ. This follows by Taylor expansion and closure of the indices under decrease. Each diagonal determinant has absolute value at least one. Its factors are powers of absolute nonzero integral discriminants, with the evaluation factor a tensor product of Vandermonde matrices. Each row at a tuple of powered roots has Euclidean norm at most

$$
\sqrt N\prod_i\binom{W_i}{a_i}\max(1,|\alpha_i|)^{q_iW_i}.
$$

Multiply over the grids and divide logarithms by dʳ to get (1). For each i, fix the other root values at a grid attaining Mᵢ. The dMᵢ rows with only the i-th derivative varying are independent, requiring Wᵢ+1 ≥ dMᵢ. Since the binomial coefficient with entries W and j ≥ 1 is at least (W/j)ʲ,

$$
B\ge H\sum_{\text{grids}}\sum_{a\text{ at grid}}(r/2+|a|),\qquad W_i/d\ge M_i/2.\tag{2}
$$

# 3. Simultaneous local interpolation

For fixed nonempty I of size k split a derivative into (j,b) on I and its complement. Put

$$
t_{I,b}=\min\{|\gamma|:\ (\gamma,b)\notin A\},\qquad \gamma\in\mathbb Z_{\ge0}^I.
$$

In particular t can be zero. We claim both bounds

$$
\frac{c_p}{w_p}\le\sum_{I}\sum_{a=(j,b)\in A_{p,I}} (t_{I,b}+k+|a|),\qquad
\frac{c_p}{w_p}\le\sum_I |A_{p,I}|\sum_{i\in I} M_i.\tag{3}
$$

For the first exhibit a square minor of the map from all polynomials. For the central indices use products of F powers specified by the index. Throughout, include as multipliers all monomials of individual degrees less than d for each indicated polynomial. For (I,a) choose a minimizing γ and use

$$
\prod_{i=1}^r (F(X_i)F_p(X_i))^{a_i}
\prod_{i\in I} F(X_i)^{1+\gamma_i}.
$$

The central rows vanish on it because its F powers dominate the missing index (γ,b). At another grid for p, a nonzero row must have derivative index at least a coordinatewise. At equal index the changed set must contain I, owing to the extra F factors. Ordering by total derivative order and then set size gives a triangular minor after placing the center first. The diagonal block at (I,a) acts on the coefficient box by multiplication modulo the coordinate polynomials. The remaining powers of the opposite polynomials total |a|+k+t. Each factor has determinant of absolute value equal to the absolute resultant raised to the power dʳ⁻¹, by univariate multiplication in the corresponding coordinate. Its valuation is dʳwₚ. The center has identity diagonal. This proves the first bound by the index property.

For the second, use instead

$$
\prod_{i\notin I} F(X_i)^{a_i}\prod_{i\in I}\left(F_p(X_i)^{a_i}F(X_i)^{M_i}\right).
$$

Now a nonzero grid must contain I in its changed set and equal sets require at least order a. Order by set size and then total order. The diagonal has the claimed valuation, proving (3).

# 4. Counting shared central derivatives

By the second bound of (3) and (2), primes above H⁶ contribute at most O(h/H⁶)D to G. For smaller primes use the first bound. Assign the part H(r/2+|a|) of (2) to each row group indexed by (p,I,a). Since log p ≤ 6h and k ≤ r, that part covers the entire contribution when

$$
t=t_{I,b}\ \le\ T(r+|a|)/24.
$$

For all other groups it covers the k+|a| term. Fix I,b with at least one remaining group, and let uₚ count the remaining indices j at p, U = Σ uₚ. The contribution still to cover is at most 6h t U, with

$$
t>Tr/24,\qquad |b|<24t/T,\qquad
u_p\le\binom{k+\lfloor24t/T\rfloor}{k}\le (C t/(kT))^k.\tag{4}
$$

Here and below C denotes an absolute constant. The count uses the number of nonnegative k-tuples with sum at most the indicated integer and k ≤ r < 24t/T.

We can assign part of the central cost to each such pair I,b simultaneously. Use all central indices a′ = (j′,b) with each j′ᵢ between t/(4k) and t/(2k) inclusive. These are in A by definition of t. There are at least (t/(8k))ᵏ choices for large d. Their total orders lie between t/4 and t. Each coordinate in I is at least |a′|/(4k), so for a fixed index a′ and fixed k there are at most 4k eligible coordinates and at most (4e)ᵏ possible I. Once I is chosen, b is determined. Assign the fraction \(32^{-k}\) of H|a′| to each such pair. The sum of the fractions over all k is at most one. Each I,b therefore receives at least

$$
\frac{Ht}{4}\left(\frac{t}{256k}\right)^k.
$$

Only pairs with

$$
U>\frac{T}{24}\left(\frac{t}{256k}\right)^k\tag{5}
$$

can contribute a positive remainder.

# 5. Height cost for the surviving groups

Let V denote the last upper bound in (4). By (5) we have U/V ≥ (T/24)(T/C₁)ᵏ with C₁ absolute. No prime carries weight above V. Chebyshev's estimate for the count of primes gives

$$
\sum_p p u_p \ \gg\ U(U/V)\log(U/V)\ \gg\ h U T(T/C_1)^k.
$$

Indeed, primes up to a sufficiently small constant times (U/V) log(U/V) carry at most half the weight, and log T is asymptotic to h.

For these U derivative indices across the different grids, hold the roots in the complementary coordinates fixed. Their complementary derivatives b are the same. The resulting dᵏU independent rows factor through polynomials in the active coordinates of degrees at most Wᵢ, by first evaluating those fixed complementary derivatives. Thus

$$
\prod_{i\in I}(W_i+1)\ge d^k U,\qquad
\sum_{i\in I}W_i/d\ge kU^{1/k}/2\gg T^{1/k}t.
$$

The last bound uses (5). The height cost D assigned to the surviving groups is at least the product of the bounds for the prime sum and the width sum. These groups use disjoint parts of D. Their possible gain divided by this cost is at most

$$
\frac{6h t U}{(\sum_p p u_p)(\sum_{i\in I}W_i/d)}
\ll T^{-1-1/k}(C_1/T)^k.
$$

This is uniformly O(T⁻³) for k ≥ 1, and O(T to power −7/2) for k ≥ 2. Indeed k = 1,2 give the stated exponents, and from k = 3 on a geometric bound suffices. Summing proves the theorem.

**Decision.** The estimate is about the comparison (1) with ordinary normalized local data. It provides no lower bound for the actual log Mahler measure beyond the classical order. It permits all monomial choices satisfying the rank condition and accounts for overlaps at the center. The comparison omits possible savings from a discriminant, additional arithmetic, or a different choice of norm.
