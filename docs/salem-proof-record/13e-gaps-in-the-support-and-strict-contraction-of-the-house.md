# Salem campaign · 13e · Gaps in the support and strict contraction of the house

**Audit.** A coefficient deficit bounds which multipliers can use a zero constant. This requires that the first occupied input position of the multiplier is also occupied in the polynomial being transformed. We include an exact counterexample to omitting this qualification. A separate strict house contraction holds for all nontrivial disk-stable multipliers, without a support hypothesis.

# 1. Uniform deficit with padding

Let F be a Salem polynomial of degree d = 2n ≥ 56, t = λ+1/λ < 2.027, ordinary trace roots u₁,…,uₙ₋₁ in (−2,2). Let P be F times any monic cyclotomic product of total combined degree N. Then

$$
|F_j|/\binom dj<0.65\quad(0<j<d),\qquad
|F_1|/d=|F_{d-1}|/d<0.52.
$$

**Proof.** The monic integral trace polynomial is nonzero at both endpoints. Thus

$$
(t-2)\prod_i(2-u_i)\ge1,\qquad(t+2)\prod_i(2+u_i)\ge1.
$$

The arithmetic-geometric mean inequality gives Σ uᵢ < n−1 and Σ uᵢ ≥ −(n−1)−log(t+2), using exp(−x) ≥ 1−x. Replace the real pair in F by two copies of 1. The resulting unit numbers zᵢ have sum S with |S| ≤ d/2+1.

The normalized elementary symmetric sum of degree j is the expected product of a uniform j-subset. For 2 ≤ j ≤ d−2 choose by random permutation two disjoint pairs, each with one selected and one unselected position. Average over independent exchanges in the pairs. The absolute conditional mean is at most the product of the two quantities |zᵣ+zₛ|/2. Bound the product by the mean of the squares and average. Each pair is marginally uniform, giving

$$
\frac{|e_j(z)|}{\binom dj}\le\frac{d(d-2)+|S|^2}{2d(d-1)}
\le\frac{1+(1/2+1/d)^2}{2}.
$$

At the endpoints j = 1,d−1 use |S|/d. Restoring the real roots changes each normalized sum by at most (t−2)j(d−j)/(d(d−1)), by expanding their quadratic factor. Substitution gives the claimed bounds.

Write ℓ = min(j,N−j) for 0 < j < N. The absolute values of the coefficients of P are symmetric by reciprocity up to sign. Condition a uniform ℓ-subset of all N roots on how many are among the d Salem roots. The conditional mean of the product has modulus at most 0.65 when this number is strictly between 0 and d, and at most one otherwise. The probabilities of choosing none or all are bounded above by (1−d/N) to the power ℓ and (ℓ/N) to the power d respectively, by sampling without replacement. Consequently

$$
\frac{|P_j|}{\binom Nj}\le0.65+0.35\big((1-d/N)^\ell+2^{-d}\big).
$$

Also the ratio is strictly below one for every interior index since the intermediate event has positive probability. For ℓ = 1 the sharper upper bound 1−0.48d/N follows directly.

# 2. What integrality excludes

Let G be real monic of degree N, whose first occupied index r satisfies 0 < r < N. Put

$$
Q=P\star G=\sum_j\binom Nj^{-1}P_j G_j X^j.
$$

Suppose Q has integral coefficients and **Pᵣ ≠ 0**. The constant of G divided by Xʳ after polynomial division, namely Gᵣ, has modulus at most M(G). Therefore

$$
1\le|Q_r|\le M(G)\frac{|P_r|}{\binom Nr}.
$$

This is impossible for M(G) = 1. If M(G) < θ/λ, θ the plastic number, it requires

$$
(1-d/N)^{\min(r,N-r)}+2^{-d}>(\lambda/\theta-0.65)/0.35.
$$

In particular N ≤ 1.9d is impossible. For ℓ = 1 use 1−0.48/1.9 < 1/θ. For ℓ ≥ 2 use 0.65+0.35((1−1/1.9)²+2⁻⁵⁶) < 1/θ. Here θ < 1.325.

**Counterexample to dropping the condition on r.** For any Salem F, put a = F_{d−1}. If a > 0 append a copies of X²−X+1, and if a < 0 append −a copies of X²+X+1. For a = 0 no padding is needed. The resulting P has P_{N−1}=0. The monic G = X^{N−1}(X+1) has M(G) = 1, is not a monomial, and Q = Xᴺ. This disproves the proposed unrestricted assertion about G. Whether a nonmonomial Q is possible with a gap requires a separate argument. See [13b](13b-a-support-bound-for-multipliers-with-zero-constant.md) for a bound at the first occupied index of Q.

# 3. Strict contraction of the house

Here d and t need no numerical bounds. Suppose G is real monic of degree N with every root in the closed unit disk. Unless G = (X+1)ᴺ or (X−1)ᴺ, every zero of Q has modulus strictly below λ.

**Proof.** For a polynomial H of degree at most N write H*(X) = XᴺH(1/X). Let D be the symmetric multiaffine polarization with diagonal G*. If αᵢ are the roots of P then expansion gives

$$
Q(x)=x^N D(-\alpha_1/x,\ldots,-\alpha_N/x).
$$

G* has no zeros in the open unit disk. The Grace–Walsh–Szegő coincidence theorem on the open disk therefore gives nonvanishing of D when all coordinates are in that disk. This covers |x| > λ. For |x| = λ only one coordinate can be on the boundary. In that coordinate write D(z,w) = A(w)+zB(w). On the remaining open polydisk A ≠ 0 and |B/A| ≤ 1. A boundary zero would force equality there, hence by the maximum modulus principle B/A is a unimodular constant c. By symmetry every factor 1+czᵢ divides D. Multiaffinity and D(0) = 1 give D = ∏(1+czᵢ). Reality gives c = ±1 as required.

If G(0) = ±1 and M(G) = 1, every root has modulus one and G* = G(0)G. Hence Q* = P(0)G(0)Q. More generally for real monic G with G(0) = s = ±1 and an output satisfying Q* = P(0)sQ, replacing G by (G+sG*)/2 preserves Q by linearity and reversal. On the circle the replacement has modulus at most |G|, so its Mahler measure does not increase.

The strict house bound alone gives no Salem descent. An integral output may be cyclotomic up to powers of X, or it may have several exterior roots.
