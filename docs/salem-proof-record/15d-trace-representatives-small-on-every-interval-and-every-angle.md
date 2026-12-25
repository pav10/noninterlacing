# Salem campaign · 15d · Trace representatives small on every interval and every angle

**Sharper analytic representatives.** This upgrades the separate prime construction of [15c](15c-explicit-rational-representatives-through-higher-derivative-orders.md) to a supremum estimate on every consecutive truncation. It applies to arbitrary nontorsion algebraic units under the distinctness assumption below.

# 1. Statement

Let F be the minimal polynomial of a nontorsion algebraic unit of degree d tending to infinity, L = log M(F), H = log d. Fix a prime p for each input such that the p-th powers zᵢ of the roots are distinct. Write β for one such power and Δₚ for the absolute discriminant of its polynomial Fₚ. Let

$$
N\ge d,\quad \log N=O(H),\quad NpL/d=O(H),\qquad
0\le J< r,\quad N-rd\ge(J+1)d
$$

with J bounded. For each shift 0 ≤ s < d and Hasse order 0 ≤ k ≤ J there is a rational representative Zₛₖ of a dual vector for L(Fʳ,N−rd), with pʳ⁻ᵏ Zₛₖ integral, such that for every consecutive interval I in 0,…,N−1,

$$
\left\|\sum_{t\in I}Z_{sk}(t)z^t\right\|_{\infty,\mathbb T}
\le d^{o(1)}N\binom Nk p^{k-r}
\Delta_p^{-1/(2d)}
\exp((N+d)pL/d).\tag{1}
$$

The dual vectors are independent and jointly enforce exactly the extra Fₚ divisibility to order J+1. The bound also applies to Euclidean norms by Parseval. For several distinct primes the families are independent when the total jet dimension fits the free width, by coprimality.

# 2. Local angular populations

Fold zᵢ to xᵢ = zᵢ/max(1,|zᵢ|)², set a = exp(−1/N), and uₙ = Σ xᵢⁿ. Then

$$
\sum_{n\ge1}\frac{a^n|u_n|^2}n\le d\log\frac1{1-a}+2dpL+\frac{d^2}{2N}.
$$

Indeed expand minus the logarithm of |1−a xᵢ x̄ⱼ| and sum. The diagonal is bounded by the first term. Off the diagonal use

$$
|1-a x_i\bar x_j|\ge\sqrt a\,\frac{|z_i-z_j|}{\max(1,|z_i|)\max(1,|z_j|)}.
$$

This follows from |1−aw| ≥ √a |1−w| for |w| ≤ 1, the elementary squared inequality |1−u v̄| ≥ |u−v| for points in the disk, and inversion of exterior points. For a mixed pair the unscaled folded comparison is equality. The discriminant gives the distance product at least one.

Call i near if |log |zᵢ|| ≤ H²/N. There are at most 2NpL/H² = O(d/H) other indices by the unit condition. For a near root let wᵢ count all near roots whose arguments are within 2π/N, including itself. Put wᵢ = d on other indices. The Poisson expansion gives

$$
\sum_{i,j}\frac{1-a^4|x_i x_j|^2}{|1-a^2x_i\bar x_j|^2}
=d^2+2\sum_{n\ge1}a^{2n}|u_n|^2
\ll d^2+Nd(\log(2N)+pL),
$$

using naⁿ ≤ N and N ≥ d. Each counted near pair contributes at least a constant times N/H². Indeed δ = 1−a²|xᵢxⱼ| lies between a constant times 1/N and a constant times H²/N. The numerator is at least δ and the denominator is O(δ²). Hence the sum of the near wᵢ is O(dH³). The arithmetic-geometric mean inequality and the small exceptional population give

$$
\prod_i w_i^{1/(2d)}=d^{o(1)}.\tag{2}
$$

# 3. A trace functional with simultaneous bounds

Use the lattice of embeddings of the trace dual of ℤ[β] with one complex coordinate for each complex pair, of covolume 2 to power −r₂ divided by √Δₚ, where r₂ is the number of complex pairs. This follows by taking the inverse transpose of the trace basis matrix and passing from pairs of conjugate complex values to real and imaginary coordinates. Set

$$
b_i=w_i^{-1/2}\max(1,|z_i|)^{-(N+d)},\qquad
R=C\Delta_p^{-1/(2d)}\exp((N+d)pL/d)\prod_iw_i^{1/(2d)}.
$$

In the conjugation-symmetric embedding space draw independent uniform real coordinates and real and imaginary parts of complex representatives on the intervals [−Rbᵢ,Rbᵢ]. The product of side lengths gives volume greater than four times the lattice covolume for a sufficiently large absolute C. Denote a point by v, repeating complex entries by conjugation. Consider

$$
A(v)=\sum_i v_i\sum_{\substack{t\in I\\t\ge k}}\binom tk z_i^{t+s-k}e^{it\theta}.
$$

The real and imaginary parts have bounded-variable subgaussian estimates with scale O(RN binom(N,k)).

To verify the estimate, for a near root the inner sum after division by max(1,|zᵢ|) to power N+d has modulus at most

$$
C_1\binom Nk\min\left(N,\frac1{\operatorname{dist}(\theta+\arg z_i,2\pi\mathbb Z)}\right).
$$

The radial amplitude is unimodal since its consecutive ratios |zᵢ|(t+1)/(t+1−k) decrease weakly, and its maximum after normalization is at most binom(N,k). Summation by parts against a geometric progression proves the bound. Divide the circle into N equal bins. In each the sum of 1/wᵢ for near roots is at most one. Summing the squared bound by distance of the bins from −θ costs O(N² binom(N,k)²) since Σ 1/j² converges. Use the trivial N binom(N,k) bound and sum of weights 1/wᵢ at most one over the remaining roots. The sum of squares of the resulting coordinate bounds for A is O(R²N² binom(N,k)²), with an absolute factor for the paired coordinates. Hoeffding's inequality gives the claim.

Use 16N equally spaced angles. A union bound over the polynomially many intervals, shifts, orders and net points gives a subset of more than half the volume on which

$$
|A(v)|\le C_2 RN\binom Nk\sqrt{\log(2Nd(J+1))}
$$

simultaneously. The trigonometric Bernstein derivative inequality extends this to the entire circle with an absolute factor, since the distance to the nearest net point is at most π/(16N). By the lattice pigeonhole principle two distinct points of the subset differ by the embedding vector of a nonzero trace-dual element u. Their difference satisfies these bounds with an extra factor two.

# 4. Pairings and variants

Define the ambient representatives by

$$
Z_{sk}(t)=p^{k-r}\binom tk \operatorname{Tr}(u\beta^{t+s-k})\quad(t\ge k),
$$

and zero before k. The construction and (2) give (1). Since u is in the trace dual the denominator assertion holds. The pairing with Q = FʳR for an integral multiplier R is

$$
p^{k-r}\operatorname{Tr}(u\beta^s Q^{[k]}(\beta)).
$$

As Fₚ ≡ F modulo p, the Hasse expression belongs to pʳ⁻ᵏℤ[β], giving an integer. The proof of exact common kernel and independence in [15c, §3](15c-explicit-rational-representatives-through-higher-derivative-orders.md) applies, since uβˢ are a rational basis and all trace pairings are nondegenerate. Projection onto the primal span gives the unique minimum-norm dual representative.

For k = 0 alone one may replace the trace-dual lattice by its multiple F(β)⁻ʳ and omit the explicit factor p⁻ʳ in the definition of Z. Covolume changes by |Res(F,Fₚ)|⁻ʳ. The same proof gives (1) with p⁻ʳ replaced by |Res(F,Fₚ)| to power −r/d.

Under the scale in [15b, §4](15b-all-simultaneous-trace-constraints-have-a-short-integral-basis.md), the right side of (1) is at most

$$
d^{1+k-A+2KcA^2C+o(1)}.
$$

This directly realizes short dual bases over the reals for a fixed number of derivative layers, with control on every truncated polynomial at once. The explicit vectors here need not be an integral basis. The separate construction in 15b gives integral bases of the joint recurrence lattice for order zero.
