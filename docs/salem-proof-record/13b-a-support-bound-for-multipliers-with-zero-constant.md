# Salem campaign · 13b · A support bound for multipliers with zero constant

**Result.** In a normalized coefficientwise product a zero constant term forces a sequence of operations on the two input polynomials. They give an upper bound at the first nonzero output position depending only on the support and coefficients of one input. This restricts the gaps that can be used to produce a nontrivial integral output. For a broad class of Salem polynomials it excludes every bounded-measure multiplier with zero constant.

# 1. A bound using the entire lower support

Let P,G be monic polynomials of degree N and use the binomial convolution of [13a](13a-an-antisymmetric-bound-for-binomial-convolution.md). Suppose Q = P ⋆ G is integral, with its first nonzero coefficient at index t. Then

$$
1\le |Q_t|\le M(G)\,C_t(P),\qquad
C_t(P)=|P_t|\prod_{\substack{0\le j<t\\P_j\ne0}}\frac{t-j}{N-j}.\tag{1}
$$

**Proof.** For degree m polynomials A,B with B(0) zero, the coefficient identity

$$
(A\star B)/X=(A'/m)\star(B/X)
$$

uses nominal degree m−1 on the right. This follows from the binomial factors. Division by X when the constant is zero preserves Mahler measure. The normalized derivative cannot increase Mahler measure. Indeed X times that derivative is the convolution with \(X(1+X)^{m-1}\), which has measure one, so [13a, (1)](13a-an-antisymmetric-bound-for-binomial-convolution.md) suffices.

Process the indices j = 0 through t−1 in order. The current constants are nonzero multiples of Pⱼ and Gⱼ respectively. If Pⱼ is nonzero divide the second input by X and differentiate the first with normalization. If Pⱼ vanishes divide the first by X and differentiate the second. In both cases the convolution loses a factor X. The eventual constant of the first polynomial is precisely Pₜ times the product in (1), because each derivative contributes the ratio indicated there. The second polynomial has constant term of absolute value at most its Mahler measure, bounded by M(G). Their product is Qₜ. This proves (1). The operations also show Cₜ(P) ≤ M(P).

# 2. A restriction on central indices

For the rest of the note let P itself be a Salem minimal polynomial of degree N, λ ≤ 2. Set H = log N. We will prove below that log |Pⱼ| ≤ C \(\sqrt N H\) whenever the coefficient is nonzero. It follows immediately from (1) that if M(G) stays bounded and the first output index t is between εN and (1−ε)N for a fixed positive ε, then

$$
\#\{j<t:P_j\ne0\}=O_\epsilon(\sqrt N H).
$$

Indeed every factor in (1) is at most t/N. This holds even if the intermediate zero coefficients of G have been chosen arbitrarily.

# 3. A density obstruction including both ends

Fix the first nonconstant occupied index r ≥ 1 of P. Fix real β,δ satisfying

$$
3/4<\beta<1,\qquad \delta\beta>1/(2r),\qquad J=\lfloor N^\beta\rfloor.
$$

Suppose the coefficient support has the following lower density only on prefixes through J.

$$
\#\{0\le j<x:P_j\ne0\}\ \ge\ \delta x
\quad\text{for every integer }1\le x\le J.\tag{2}
$$

Then for some c > 0 depending on the fixed parameters and all sufficiently large N,

$$
\max_{1\le t<N} C_t(P)\le N^{-c}.\tag{3}
$$

In particular any integral convolution with G(0) = 0 and bounded M(G) must be the monomial Xᴺ. The result permits holes. For example, with r = 1 a fixed prefix density above 1/2 suffices if β is chosen sufficiently close to one.

## Coefficient estimates

Write Sₖ for the sum of the k-th powers of the N−2 roots on the circle. With a = exp(−1/N) we have

$$
\sum_{k\ge1}a^k |S_k|^2/k\ll NH.\tag{4}
$$

Indeed expand the kernel \(-\log|1-au\bar v|\) over pairs of ordinary roots u,v. The diagonal costs O(NH). For other pairs use |1−az| ≥ √a |1−z| on the circle. The total log distance on the ordinary distinct pairs is bounded below by −O(N), since the full discriminant is a nonzero integer and all pairs involving a real root have distances at most four.

Expand the logarithm of the ordinary factors of P on radius a. By Cauchy–Schwarz their log absolute product there is bounded above by

$$
\left(\sum a^k|S_k|^2/k\right)^{1/2}
\left(\sum a^k/k\right)^{1/2}\ll\sqrt N H.
$$

The two real factors cost O(1) from above. Cauchy's estimate for the coefficients proves the global bound since a to power −N is bounded.

Set B = √(NH). A more precise estimate holds near an edge,

$$
\log|P_t|\le\frac tr\log(B/t)+O_r(t),\qquad 1\le t\le B,\quad P_t\ne0.\tag{5}
$$

Indeed let sₖ be the full power sums. They vanish for 1 ≤ k < r by the reciprocal power series at zero and Newton's identities. For k ≥ r, (4) bounds |sₖ| by a constant times \(B\sqrt{k}\exp(k/(2N))+2^k+1\), with the last two terms accounting for the two real roots. Thus on radius ρ ≤ 1/4 the series for log P at zero gives

$$
\log|P(z)|\le\sum_{k\ge r}|s_k|\rho^k/k\ll_r B\rho^r.
$$

Use \(\rho=(t/B)^{1/r}/4\) and apply Cauchy to obtain (5).

## Lower and middle indices

We may decrease δ to assume δ < 1/r, maintaining the strict hypothesis. For t ≤ J the logarithm of the product in (1) is at most −δt log(N/t). When t ≤ B, combine with (5). Dividing by t gives the bound

$$
\frac1t\log C_t(P)\le
(1/(2r)-\delta)H+\frac{\log H}{2r}
+(\delta-1/r)\log t+O_r(1).
$$

This is at most −cH with c positive. For B ≤ t ≤ J the cost δt log(N/t) is at least δ(1−β)BH, which dominates the global coefficient bound.

Put u = N−t. For t ≥ J and u ≥ ρ₀ J, where ρ₀ > 0 is any fixed constant, the first J sites give a negative logarithmic contribution of magnitude at least

$$
\delta J\log(N/t)\ge\delta \rho_0 J^2/N.
$$

This dominates √N H since β > 3/4.

## Upper indices

For 1 ≤ u < ρ₀ J use the coefficients at j = N−i for u < i ≤ J. By reciprocity their support is the same as at i. Their factors in (1) are 1−u/i. By partial summation of (2),

$$
\sum_{\substack{u<i\le J\\ P_i\ne0}}\frac1i\ge \delta\log(J/u)-O(1).
$$

For example the counting function of the occupied indices in (u,x] is at least δx−(u+1)−O(1) for x ≤ J, and integration against the inverse square gives the estimate. The negative logarithmic cost is therefore at least u times the displayed lower bound.

For u ≤ B, use Pₜ = Pᵤ and (5). Dividing by u gives

$$
\frac1u\log C_t(P)\le
(1/(2r)-\beta\delta)H+\frac{\log H}{2r}
+(\delta-1/r)\log u+O_r(1).
$$

This is at most −cH. Choose ρ₀ small enough that for B ≤ u < ρ₀ J the cost is at least (δ/2)u log(J/u), increasing in this range. Its minimum is then at least a positive constant times BH, again dominating the global bound. This completes (3).

**Scope.** The product formula (1) uses the full support of an arbitrary monic input and applies to arbitrary padding. The density consequence uses the simple Salem spectrum of P itself. It excludes a source of integral multipliers on a stated class of inputs. It does not show that every small Salem input has the support pattern (2).
