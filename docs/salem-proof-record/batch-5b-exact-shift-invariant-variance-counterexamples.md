# Salem campaign · Batch 5b · Exact shift-invariant variance counterexamples

**Two exact counterexamples for monic reciprocal power-basis kernels.** Both use principal ideals with the full shift rule. The first is squarefree at width d². The second has a variance jump at activity of the order (log log d/log d)³ and satisfies the long-width inequality with this scale in place of L in [5a](batch-5a-a-necessary-variance-jump-and-its-parity-formula.md), at a different width. Both have cyclotomic factors only. Neither has positive log Mahler measure or is an irreducible nontorsion input.

For monic F of degree d, take Kₘ(F) to consist of integer coefficient vectors of length m divisible by F. Denote by Zₘ(q) the sum of qᴿ over these vectors, R the squared Euclidean norm. This kernel is saturated of rank m−d for m ≥ d by monic division, and multiplication by X preserves membership whenever it fits. When F has constant term a unit, division by X also preserves membership if the constant coefficient vanishes. We use 0 < q < 1 and divide weights by Zₘ(q) for probabilities.

# 1. Squarefree example at width d²

Take distinct odd primes pᵢ in [p,2p] for i = 1,2,3 as p → ∞. Put

$$
B(X)=\frac{\prod_i(X^{p_i}-1)}{(X-1)^2},\quad e=\deg B,\quad P=p_1p_2p_3,\quad a=\lceil P/e^2\rceil,\quad F(X)=-B(-X^a).
$$

The polynomial B is the monic least common multiple of the three binomials and has constant term −1. It is anti-reciprocal of odd degree. Inversion of −Xᵃ gives −X⁻ᵃ. Since e is odd, the sign in the reciprocity formula changes, and −B(−Xᵃ) is monic reciprocal with constant term one. Its roots are distinct roots of unity by the substitution, since none of the original roots is zero.

Write d = ae, m = d² and n = m/a = ae², so d is of order p² and P ≤ n < P+e². Splitting exponents modulo a and alternating signs within each group decomposes Kₘ(F) orthogonally into a copies of Kₙ(B). This follows by the unique decomposition of the polynomial ring into the residue classes of exponents modulo a over the ring in Xᵃ. Membership for one group says precisely that the coordinate sums in each residue class modulo every pᵢ vanish. Both variance and mq add over groups.

Use the partition sum for one group. For q ≤ 1/2 take two independent binary words of Bernoulli parameter b with b(1−b) = q/(1+2q). The probability of equality of their three residue-count arrays is at most Zₙ(q)/(1+2q)ⁿ by expansion of the difference law, and at least (n+1) to the power −Σpᵢ by Cauchy–Schwarz. Thus Zₙ(q) > 2 at q = Cp log p/n for large absolute C. Take q₀ below that value with Zₙ(q₀) = 2 by continuity.

For a relation put u = Σ xⱼ⁺ = Σ xⱼ⁻. Since q to the power b² is at most qᵇ/b! for integers b ≥ 0 and q ≤ 1/2, the weight at fixed u is at most q²ᵘ/(u!)² times the number of ordered positive and negative lists of length u obeying the same residue constraints. The elementary factorial inequality follows from b! ≤ bᵇ ≤ 2 to the power b(b−1). There are nᵘ positive lists. For each of the three primes match the negative list to a permutation of the positive list. At most (u!)³ choices prescribe each negative position modulo P, so at most 2n/P choices remain per position. Thus the weight is at most

$$
u!\left(\frac{2(nq)^2}{P}\right)^u.
$$

At q₀ the sum over 1 ≤ u ≤ p to the power 2/3 is o(1), by the successive ratio bound O(p to the power −1/3 times log² p). The zero vector has probability 1/2 and R ≥ 2p to the power 2/3 has probability 1/2−o(1). The independent-copy formula for variance gives a lower bound of order p to the power 4/3 for one block. Therefore

$$
\frac{\operatorname{Var}_{q_0}R_{\rm full}}{m q_0}\gg p^{1/3}/\log p\to\infty.
$$

This squarefree construction came from the variance audit. It has q₀ much smaller than the critical degree scale.

# 2. A full shift example at the critical degree scale

Take two distinct odd primes p₁,p₂ between p and 2p. Put H = log p and

$$
q=\left(\frac{\log H}{H}\right)^3,\quad r\sim \epsilon\sqrt{p q/H}\ \text{even},\qquad F(X)=\left(\frac{(X^{p_1}-1)(X^{p_2}-1)}{X-1}\right)^r,
$$

with ε > 0 a sufficiently small fixed constant. This is monic reciprocal of degree d = r(p₁+p₂−1) with constant term one. The repeated factors matter. We have log d ∼ (3/2)H, so q is comparable to (log log d/log d)³.

## 2.1. Existence of a crossing in the length

Put P = p₁p₂. For a polynomial of length P, collect for each i = 1,2 its coefficients on each residue b modulo pᵢ into a polynomial Qᵢᵦ in a new variable. Specifically the coefficient at index b+kpᵢ becomes the coefficient at k. Divisibility by (Xᵖⁱ−1)ʳ, where the inner exponent is pᵢ means precisely that each Qᵢᵦ vanishes at one to order at least r. This follows by the same direct-sum decomposition over the subring in X to the power pᵢ. Imposing both conditions gives the least common multiple F.

Record the first r Taylor coefficients at one of every Qᵢᵦ for a binary word. The coefficient of order j has at most (1+P) to the power j+1 possible values using the binomial sum bound, so the log of the number of records is at most C p r² H for an absolute C. Equality of records means the difference lies in K. The binary collision argument of Section 1 gives

$$
\log Z_P(q)\ge P\log(1+2q)-C p r^2 H \ge \tfrac12 P q
$$

for ε small and p large. Let m ≤ P be the first length with Zₘ(q) ≥ 2. At any length fixing the new coordinate to k leaves a coefficient sum on the preceding positions for a prescribed reading. The zero reading maximizes this sum because the one-site Fourier series is positive for small q. This argument uses the additive group ℤ[X]/(F), a free abelian group of rank d. Consequently with θ(q) = Σ over integers k of q to the power k²,

$$
2\le Z_m(q)\le \theta(q)Z_{m-1}(q)<2(1+O(q)).\tag{2}
$$

## 2.2. Small energies contribute negligibly

At length at most P, the pair of residue classes modulo the two primes determines each position uniquely. In a nonzero relation of energy R there are at most R nonzero sites. Every occupied residue class modulo either prime must contain at least r+1 such sites. Indeed a polynomial with s distinct exponents that vanishes at one to order at least s has zero coefficients, by the Vandermonde equations obtained by applying the Euler derivatives of orders 0 through s−1.

For each prime choose the occupied classes, at most R/r of them. There are at most exp(O(RH/r)) choices in total for R ≥ r, using the elementary sum of powers bound for subsets. Their intersection permits at most (R/r)² sites. For any one permissible set the sum of qᴿ over vectors of energy exactly R is at most

$$
2^{-R}\theta(2q)^{(R/r)^2}\le\exp\left(-R\log2+CqR^2/r^2\right).
$$

Take a small absolute κ > 0. Since H/r → 0, after the cost of the choices the right side is at most exp(−cR) throughout r ≤ R ≤ κr²/q. There is no nonzero vector below the first threshold r. Thus the sum of weights of nonzero vectors up to κr²/q is o(1). By (2) the normalized law puts probability 1/2+o(1) at zero and 1/2+o(1) above κr²/q. Therefore

$$
\frac{\operatorname{Var}_{q}R}{m q}\gg \frac{r^4}{P q^3}\gg_\epsilon\frac1{H^2q}=\frac H{(\log H)^3}\to\infty .\tag{3}
$$

## 2.3. Checking that the crossing length is long

There is a nonzero relation at the crossing with R ≤ P. The tail weight for R > P is at most 2 to the power −P times θ(2q)ᴾ, which tends to zero, while nonzero mass is at least one. Its coefficient ℓ¹ norm is at most P by integrality. Take any nonzero residue-class polynomial Q from the first prime, remove its initial monomial and let u be its degree. Then u ≥ r, u ≤ m/p₁, Q(0) is a nonzero integer, its coefficient ℓ¹ norm is at most P and it vanishes at one to order r.

For Chebyshev T of the first kind of degree r−1 take the test polynomial B(j) = T(1+2(1−j)/(u−1)). It has absolute value at most one for 1 ≤ j ≤ u, and its coefficient pairing Σ Qⱼ B(j) vanishes by the Euler equations. Hence

$$
P\ge |B(0)|=\cosh\left((r-1)\operatorname{arcosh}(1+2/(u-1))\right)\ge\tfrac12 e^{c r/\sqrt u} .
$$

The last inequality follows from the Taylor estimate for cosh at zero, reducing c if needed. Thus u ≫ r²/H², and m ≫ p r²/H². In particular

$$
\frac{mq}{d\log(6m)}\gg \frac{rq}{H^3}\to\infty.
$$

This proves the long-width claim. We used the critical numerical scale q for comparison. The input F itself has L = 0. The repeated cyclotomic factors and the different length prevent (3) from settling the question for irreducible nontorsion inputs at m = d².
