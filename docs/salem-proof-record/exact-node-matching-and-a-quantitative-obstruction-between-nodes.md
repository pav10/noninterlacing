# Salem campaign · Exact node matching and a quantitative obstruction between nodes

**Decision.** Matching the original Salem nodes is always possible. The discrepancy between them must grow as s tends to one, even under arbitrary signed cyclotomic corrections. This gives an elementary explicit gap for the interlaced class, leaving existence unresolved.

# 1. Exact matching

Let s be Salem of degree 2n, with trace polynomial f and ordinary angles 0 < t₁ < ⋯ < t_{n−1} < 1/2 in turns. Take monic integral G,C with roots in [−2,2], deg G − deg C = n−1. Define D(t) as the number of angles of G through t minus those of C on [0,1/2], counting multiplicities. Set E(t) = D(t) − #{i : tᵢ ≤ t}. A strict interlacer G of fC requires D(tᵢ)=i, and E is 0 or 1 almost everywhere, because the exterior trace is the largest node and the angular order starts with G.

For odd N ≥ 3 take A_N with roots 2 cos(2πj/N) for 1 ≤ j ≤ (N−1)/2. This is a product of complete cyclotomic trace orbits. The pair A_{N+2},A_N contributes

$$
\lfloor(N+2)t\rfloor-\lfloor Nt\rfloor\in\{0,1\}.
$$

All bits at the tᵢ can be prescribed independently. Indeed 1,t₁,…,t_{n−1} are rationally independent by exponentiating a relation and moving each chosen conjugate to s in turn, taking absolute values. Thus by Kronecker density along any arithmetic progression we can put each fractional part {Ntᵢ} on the required side of 1−2tᵢ.

Choose n−1 odd Nⱼ in succession with bit at tᵢ equal to 1 precisely when i ≥ j. Require Nⱼ ≡ −1 modulo every previous Nₗ and Nₗ+2. These conditions and oddness are compatible, so all indices are pairwise coprime. Hence G = ∏ A_{Nⱼ+2} and C = ∏ A_{Nⱼ} are disjoint squarefree products of the right degrees and D(tᵢ)=i. One can also prescribe bit one in all blocks at an extra t* in (0,t₁) independent over ℚ of the list and 1. Then E(t*) = n−1 on a neighborhood, violating interlacing for n ≥ 3.

# 2. An unavoidable discrepancy for every choice of G and C

Extend E by odd reflection to the unit circle. Its distributional derivative is μ−ν, with μ the signed angle measure on the reciprocal lifts of G minus C, and ν the ordinary conjugate pairs of s. Each endpoint trace contributes twice in the lift, agreeing with the jumps at zero and at 1/2 by reflection and the degree condition. For k ≥ 1 Parseval gives

$$
a_k=(\widehat\mu(k)-\widehat\nu(k))/k,\qquad \|a\|_2=\sqrt2\,\pi\|E\|_{L^2(\mathbb R/\mathbb Z)}.
$$

For power sums Pₖ of roots of a monic integral polynomial, the number (1/m)Σ_{j|m} μ₀(j)P_{m/j} is integral, where μ₀ is the Möbius function. Indeed ∏ᵢ(1−αᵢz) on its roots factors formally as ∏_{j≥1}(1−zʲ)^{bⱼ} with integral exponents by successively matching coefficients. Logarithmic differentiation and Möbius inversion give the displayed number as bₘ.

Apply this to the reciprocal lifts and the minimal polynomial of s. Since ν omits s and s⁻¹, with L = log s one obtains

$$
w_m=\sum_{j\mid m}\frac{\mu_0(j)}{j}a_{m/j}\equiv r_m=\frac1m\sum_{j\mid m}\mu_0(j)\,2\cosh(mL/j)\pmod{\mathbb Z}.
$$

# 3. Explicit bound

Assume 0 < L ≤ 10⁻⁴. On the increasing branch t > 1/L, take the interval where exp(tL)/t is between 1/4 and 3/4. Its upper endpoint M is at most L⁻² by direct substitution. Its logarithmic ratio is log 3 and the derivative of log(exp(tL)/t) is ≤ L. Thus the number H of integer points satisfies H ≥ (log 3)/L − 1 ≥ 1/L.

For each such m subtract two inside the Möbius sum, which leaves it unchanged. The power series gives, for j ≥ 2,

$$
2\cosh(mL/j)-2\le(2/j)^2(2\cosh(mL/2)-2)\le4e^{mL/2}/j^2.
$$

Thus

$$
|r_m-e^{mL}/m|\le2/m+4(\zeta(2)-1)\sqrt{3/(4m)}<.025,
$$

since m > 10⁴. Hence |wₘ| ≥ .22. Summing over the interval and applying Cauchy–Schwarz for each divisor j, which has at most H/j + 1 multiples in it, gives

$$
.22H\le\|a\|_2\sum_{j\le M}j^{-1}\sqrt{H/j+1}\le\|a\|_2(3\sqrt H+1+\log M).
$$

Here Σ j^{−3/2} ≤ 3 by integration, and (1+log M)/√H ≤ (1+2 log(1/L))√L < .2 in this range. Therefore

$$
\boxed{\|E\|_2\ge\frac{.22}{3.2\sqrt2\,\pi\sqrt L}>\frac{.015}{\sqrt L}.}
$$

This exceeds one for L ≤ 10⁻⁴, ruling out strict cyclotomic interlacing even with arbitrary padding. It applies also to every other signed correction of the stated degrees.

**Limit.** The [previous residue moment argument](full-integral-residue-moments-give-a-uniform-gap-for-cyclotomic-interlacing.md) gives a restricted gap too. The present estimate quantifies the obstruction to approximate interlacing. No upper bound beneath this scale has been established for the best correction. The count construction came from the dual assignment and the Fourier argument from the orbit assignment.
