# Salem campaign · 10e · The cost of a joint lift on nearly the same support

**Test.** Can a cancelling word on a nearly typical short support give another exact cancellation on that support after dilation by a large prime? A deterministic count excludes this at comparable support probability, even allowing polynomially bounded replacement coefficients, a small fraction of additional sites, and a single sufficiently large conjugate. A second calculation prices the coupling at the lattice level.

# 1. Dilation on a random support

Let L → 0, nL → ∞ and 0 < c₁ ≤ k/(nL) ≤ c₂ < ∞. Choose a uniform k-set S among positions 0 through n−1. Let β be a complex number with log |β| ≥ L to power 1−κ, for fixed 0 < κ < 1, and let B ≤ L to power −C with C > 0 fixed. There is an η > 0 depending on these constants so that

$$
\Pr\left(\exists S'\supseteq S,\ |S'|\le(1+\eta)k,\quad
 \exists\, a_i\in\mathbb Z,\ 1\le |a_i|\le B\ (i\in S'),\quad
 \sum_{i\in S'}a_i\beta^i=0\right)\le \exp(-\Omega(k\log(1/L))).
$$

For Salem λ of log L and p ≥ L to power −κ take β = λᵖ. The bound holds for composite p as well. There is no restriction on how the coefficients are chosen after observing the support.

**Proof for S′ = S.** Partition the indices into intervals of lengths between W and 2W with W = ⌊L to power −1+κ/2⌋. Call a position good if it is a singleton in its interval and both neighboring intervals are empty, treating absent neighbors as empty. Every bad position is within 4W of another selected position. For any fixed δ > 0 the probability that at least δk sites are bad is exp(−Ω_δ(k log(1/L))). Indeed take a maximal matching among pairs within that distance. The unmatched vertices are mutually more than 4W apart. Each matched endpoint has at most two unmatched neighbors, so at least δk/6 disjoint pairs are available. For r = ⌊δk/6⌋ the probability of r such pairs is at most

$$
\frac{(4nW)^r}{r!}\left(\frac kn\right)^{2r}\le (C_\delta Wk/n)^r,
$$

which gives the claim since Wk/n = O(L to power κ/2).

Reveal the interval counts and the positions of the bad sites, leaving the good singletons conditionally independent and uniform within their intervals. Guessing the coefficients at bad sites costs at most (2B) to power δk. Descend from the highest good interval. Given the choices above, the target x still to be met is fixed. For a good interval beginning at l, the total magnitude of the remaining terms below the interval is at most

$$
B|\beta|^{l-W}/(1-|\beta|^{-1})=o(|\beta|^l),
$$

because W log |β| ≫ L to power −κ/2. Thus a possible digit a and position i in this interval must satisfy

$$
|\beta|^i/2\le |x|\le 2B|\beta|^i,\qquad |x/\beta^i-a|<1/3 .
$$

There are at most 1+log(4B)/log |β| possible indices, and at most one digit per index. Dividing the branching count by the number of equally likely choices gives an upper bound

$$
(2B)^{\delta k}\left(\frac{1+\log(4B)/\log|\beta|}{W}\right)^{(1-\delta)k}.
$$

The base inside parentheses is O(L to power κ/2 times log(1/L)), proving the claim for small fixed δ.

**Enlargements.** The same bound with one fixed exponent constant applies uniformly to k′ between k and 2k. The counting cost of allowing containment in a successful k′-set is at most

$$
\binom n{k'}\binom{k'}k\big/\binom nk=\binom{n-k}{k'-k}.
$$

For k′−k ≤ ηk its log is at most ηk log(1/L)+O_η(k). Summing over the possible sizes gives the assertion for small η. An equation for an algebraic β also holds at each conjugate, so one conjugate with the prescribed modulus suffices.

# 2. Exact cost of coupling coefficients

Let F be the degree d minimal polynomial of a unit with distinct powered conjugates. For finitely many primes p write Fₚ for the minimal polynomial of its pth power. At width n > d, let Kₐ consist of integral multiples of Fₐ with degree below n, and Hₐ their real span, with F₁ = F. Let Πₐ be orthogonal projection onto the complement of Hₐ. Define

$$
\Lambda=\{(P,(R_p)_p): P\in K_1,\quad P+pR_p\in K_p,\ R_p\in\mathbb Z^n\}.
$$

For covolumes taken in the respective real spans,

$$
\operatorname{covol}\Lambda=\operatorname{covol}K_1
\prod_p\operatorname{covol}K_p\,
\det_{H_1}\left(I+\sum_p p^{-2}\Pi_{H_1}\Pi_p|_{H_1}\right)^{1/2},
$$

where Π with subscript H₁ projects onto H₁ itself. The determinant factor is between one and exp((d/2) Σₚ 1/p²).

**Proof.** The coefficients of Fₚ are congruent to those of F modulo p by Frobenius. Writing P = FQ, the condition P+pRₚ = FₚQₚ is equivalent to Qₚ = Q+pBₚ for arbitrary integral Bₚ of degree below n−d, by cancellation modulo p. Thus the projection to K₁ is onto and the kernel is exactly the product of Kₚ in the remaining coordinates. After projection off this real kernel a lift of P has remaining components −ΠₚP/p. The volume factor of this graph is the displayed Gram determinant. Its bound follows by log(1+x) ≤ x and rank Πₚ = d. In the coordinates (P,P+pRₚ) the congruences cost exactly the index Π over p of p to power n−d by the quotient description. The change of coordinates explains why no such gain remains in the graph bound.

**Decision.** For p > 1 an integral word P with signs on S retains nonzero coefficients at those sites after adding pRₚ. At p ≥ L to power −κ and polynomially bounded resulting coefficients, Section 1 prevents that lift on nearly every support in the exponential sense proved above. At c > 1/log 2 this applies even under the returning-word support law by the change of density in [10a](10a-the-signing-threshold-for-salem-powers.md), or directly using E f ≥ exp(−m−o(m)) and f ≤ 1. The count does not address adding an unrestricted number of new sites or genuinely different supports. The coupled-digit assignment supplied both arguments.
