# Salem campaign · Batch 3e · The arithmetic cost of simultaneous interpolation

**Question.** Could the small joint index of the prime-power orders make simultaneous interpolation cheap enough to force many independent divisibilities? The calculation below prices those divisibilities exactly at the level of their projected residue lattices. It also bounds the volume of the original graph without assuming any estimates on pair resultants.

# 1. Interpolation and the forcing threshold

Use a monic irreducible non-torsion unit polynomial F of degree d, with no torsion quotient of distinct roots. Let α be one root. As in [3a](batch-3a-what-distinct-prime-powers-must-contribute.md), the polynomials Fₚ of powered roots are pairwise coprime of degree d and Fₚ ≡ F modulo p. Put

$$
L=\log M(F),\qquad \Delta=|\operatorname{disc}F|,\qquad Q=\prod_{p\in S} F_p,\quad n=d|S|,\quad k=n-1,\quad \Pi=\prod_{p\in S}p,
$$

where S is a nonempty finite set of primes. Partition S into nonempty groups S_b. Fix 1 ≤ r ≤ |S|. Consider integral polynomials G₀,…,Gᵣ₋₁ and H_b of degree at most k, with

$$
G_j(\alpha^p)=p^jG_0(\alpha^p)\quad(1\le j<r),\qquad H_b(\alpha^p)=\mathbf1_{p\in S_b}p^rG_0(\alpha^p).
$$

Their tuples form a lattice Λ in the product of Euclidean coefficient spaces, of rank n by rational interpolation and clearing denominators. For 0 ≤ t < r put

$$
b_t=\log\Pi+\frac t d\log\Delta-\frac12\log n-\log\binom{k}{t}-\frac{k-t}{d}L.
$$

**Lemma 1.** If the Euclidean norms of all columns other than G₀ are below exp(min bₜ), then every H_b is divisible by Fʳ.

Give H_b index r. At step t suppose Fᵗ divides all columns of index at least t, which is automatic for t = 0. For a later column G the quotient V = G/Fᵗ has value at αᵖ equal to an integer multiple of p times the value of Gₜ/Fᵗ there. This includes the case of zero multiplier. We have F(αᵖ) ≠ 0, so division is legal. The polynomial difference expressing the equality is divisible by Fₚ over the integers. Reduction modulo p and Fₚ ≡ F give V(α) in pℤ[α], hence in Πℤ[α] by the distinct primes.

Write G⁽ᵗ⁾/t! for the Hasse derivative of order t. At α it equals F′(α)ᵗ V(α). Unless V(α) vanishes, its absolute field norm is at least ΔᵗΠᵈ. The coefficient row for this Hasse evaluation at a conjugate β has length at most √n times the binomial coefficient (k choose t) times max(1,|β|) to the power k−t. Cauchy–Schwarz over the d evaluations now forces log‖G‖₂ ≥ bₜ. The hypothesis excludes this. Thus F divides V and induction proves the lemma.

# 2. Why splitting the outputs also increases the cost

**Theorem.** For t_b = min(r,|S_b|) and R = d Σ_b t_b,

$$
\boxed{\log\operatorname{covol}\Lambda\ge d\sum_b\sum_{0\le j<t_b} b_j .}
$$

The same lower bound holds for the log product of norms of any R graph vectors whose final residues H_b modulo F to the power t_b are jointly independent.

**Proof.** For t = t_b every H_b belongs, on reduction modulo Fᵗ, to the kernel of

$$
\mathbb Z[X]/(F^t)\longrightarrow\bigoplus_{p\in S}\mathbb Z[X]/(F_p,p^t).
$$

Indeed Fᵗ maps to zero since F ≡ Fₚ modulo p, and H_b vanishes there by the defining interpolation and r ≥ t. The map is onto by the Chinese remainder theorem on the distinct prime powers. As each Fₚ is monic of degree d, the kernel has index Π to the power dt.

Over the rationals these final residue maps jointly have rank R. The values of G₀ modulo Fₚ are independently arbitrary. Therefore each H_b independently ranges over all

$$
Q_{\neg b}W_b,\qquad Q_{\neg b}=\prod_{p\notin S_b}F_p,\qquad \deg W_b<d|S_b| ,
$$

where the product uses primes in S. Since Q outside the group is coprime to F and t_b ≤ |S_b|, all residues modulo F to the power t_b are possible over the rationals.

Evaluate the first t Hasse derivatives, starting at order zero, at all d roots. They depend only on the residue modulo Fᵗ. On the monomial basis of remainders of degree below dt this map has absolute determinant Δ to the power t²/2. Indeed the confluent Vandermonde determinant is obtained by taking t nearby nodes per root, dividing by the within-cluster Vandermonde factors using divided differences, and letting nodes in each cluster coincide. The monomial divided differences tend to the Hasse derivatives. Every remaining root difference occurs t² times. Use the real Euclidean structure on conjugation-symmetric outputs, equivalently √2 times real and imaginary parts for one representative of each nonreal pair, which preserves this absolute determinant.

Thus the image lattice of the joint evaluations has covolume at least

$$
\prod_b\Delta^{t_b^2/2}\Pi^{dt_b} .
$$

On coefficient vectors of length n the R-dimensional volume expansion of the joint evaluations is at most

$$
\prod_b\prod_{0\le j<t_b}\left[\left(\sqrt n\binom{k}{j}\right)^d e^{(k-j)L}\right]
$$

by Hadamard’s bound on the rows, also valid after restriction to the graph subspace. This immediately proves the assertion about independent vectors by division and taking logarithms. For the full lattice take a basis of its kernel and lifts of a basis of its image. The integer kernel has covolume at least one, by any nonzero maximal integral minor. Its orthogonal complement must map onto the image with expansion at most the displayed product. Multiplying the two volumes gives the asserted bound. Here Σ over j < t of j is t(t−1)/2, so the determinant actually supplies an additional nonnegative term t log Δ/2 for each group beyond the stated inequality.

In particular when all group sizes are at most r, the image rank is n. The geometric mean of the lattice volume per dimension is already at least exp(min bₜ), the threshold needed in the forcing argument. This rules out the suggested determinant-volume saving. It does not assert that every lattice has all its successive minima equal.

# 3. Exact index on the prime-power orders

For p in S let Aₚ = ℤ[αᵖ], and let O be the image of ℤ[X] in B = ∏ Aₚ by simultaneous evaluation. Its index is

$$
I=[B:O]=\prod_{p<q\in S}|\operatorname{Res}(F_p,F_q)| .
$$

To see this use the monomial basis through degree n−1 of ℤ[X]/(Q), and divide the absolute determinant of evaluation at all n roots by the product of the within-factor Vandermonde determinants. The same formula holds on any subset of the primes.

Let D be the image of permissible G₀ in O and J = [O:D]. Let I_cross be the product in I restricted to primes in different groups.

**Proposition.** I_cross divides J, and J divides I.

The direct sum of the singleton ideals

$$
C=\bigoplus_{p\in S}\left(\prod_{\substack{q\in S\\q\ne p}}F_q(\alpha^p)\right)A_p
$$

lies in O, by representing each term separately by a polynomial supported on that factor. It is stable under every integral scalar label on each coordinate, so C lies in D. Its index in B is I², by taking the norm of each generator. Thus [O:C] = I and J divides I.

For the other divisibility, fix any rational prime ℓ. Work over the ℓ-adic integers and omit the group containing ℓ, or any one group if ℓ is absent. Project onto the remaining groups. The image of O is the joint order on those groups. For each retained group b, the scalar labels pʳ are ℓ-adic units. An output supported on this group belongs there to Q outside the group times its joint order O_b, since its representing polynomial is divisible by all other factors. The index of that ideal in the full product of Aₚ on b is the within-group index times the product of all resultants from b to other groups. Multiplication by the labels is an automorphism of the full product at ℓ. Consequently the ℓ-adic index valuation of the projected D in the full product is at least the sum of those valuations over retained groups.

Subtract the index valuation of the projected O. This removes every within-group term and one copy of each term between two retained groups. Each term involving the omitted group was counted once and remains. Hence the projected index valuation is at least that of I_cross. Projection is onto for O and cannot increase the quotient order, so the same lower bound holds for J. This proves the claim at every ℓ. For singleton groups J = I.

**Scope.** The interpolation assignment supplied the construction and the joint residue argument. Both the archimedean volume and the order index charge for separate output groups. This blocks obtaining a gain merely by duplicating final columns of the interpolation problem.
