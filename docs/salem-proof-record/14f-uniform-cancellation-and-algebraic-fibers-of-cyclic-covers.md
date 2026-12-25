# Salem campaign · 14f · Uniform cancellation and algebraic fibers of cyclic covers

**Result of the cyclic-cover test.** Let U,V be coprime complex polynomials with constant one, s ≥ 1 integral. Use normalized circle measure dm, and m(A) = ∫ log|A| dm for the logarithmic Mahler measure. Put

$$
D=\max(\deg V,s+\deg U),\qquad B=\int\log\max(|U|,|V|)\,dm,\qquad
E=\sum_{\substack{|\beta|<1\\U(\beta)V(\beta)=0}}^{\rm distinct}\log(1/|\beta|).
$$

# 1. Uniform cancellation bound

For every complex ξ of modulus one,

$$
B-E-2\log(2D)-C+\log s\ \le\ m(V-\xi z^sU)\ \le\ B+\log2
$$

with an absolute C. Interior multiplicities are not charged in E.

**Proof.** The upper bound is immediate. Put f = zˢU/V and Z = V−ξzˢU. Almost everywhere on the circle,

$$
\frac{\max(1,|f|)}{|1-\xi f|}
=\frac{\max\left(\left|Z'/Z-V'/V\right|,\left|Z'/Z-s/z-U'/U\right|\right)}{|f'/f|}.
$$

Indeed these numerator entries are the logarithmic derivatives in modulus of 1−ξf and 1−ξ̄/f respectively. The integral of the logarithm of the numerator is at most 2 log(2D)+C by the square-root estimate proved in [14d, §3](14d-a-linear-mahler-bound-for-full-pullbacks-of-subexponential-degree.md) and Jensen. The rational function zf′/f takes value s at zero and has only simple poles at the distinct zeros of UV. Rational Jensen therefore gives ∫ log|f′/f| dm ≥ log s−E. Boundary zeros and poles cause integrable logarithmic singularities. The left side has integrated logarithm B−m(Z), proving the claim.

# 2. First integral coefficient of a cyclic root

Let the analytic germ H satisfy H^q = U/V, H(0)=1 with first changed coefficient aₖ a nonzero integer. Define

$$
C_k=\frac1k\sum_{\substack{|\beta|<1\\U(\beta)V(\beta)=0}}
|\operatorname{ord}_\beta(U/V)|\sinh(k\log(1/|\beta|)),
$$

summing over distinct points. Then

$$
B\ge \frac{m(U)+m(V)}2+\frac{q|a_k|}{4}-\frac{C_k}{2}.
$$

**Proof.** The Taylor coefficient of log(U/V) at k is qaₖ. For a root β on or outside the circle the positive-frequency coefficient at k of log|1−z/β| is −β⁻ᵏ/(2k). For an interior root it is −β̄ᵏ/(2k). The absolute difference is sinh(k log(1/|β|))/k. Add the contributions with signed multiplicities to obtain

$$
\big\|\log|U/V|\big\|_1\ge q|a_k|/2-C_k.
$$

The result follows by expanding the logarithm of the maximum in B.

# 3. What is counted

Write W(z)=z⁻ʳH(z)+zʳ/H(z) for an integer r ≥ 1. The numerator of C_q(W)−(ξ+ξ⁻¹), with C_q the monic Chebyshev polynomial and denominator zʳᑫUV, is

$$
(U-\xi z^{rq}V)(U-\xi^{-1}z^{rq}V).
$$

The estimates in §§1–2 apply to each factor after interchanging U,V. Thus if q → ∞ and E+log(rq+deg U+deg V)+Cₖ = o(q), this numerator has logarithmic Mahler measure at least (1/2−o(1))q uniformly over all ξ, with multiplicities included.

If H is nonvanishing and single valued throughout the disk, these are the inverse images of the full Chebyshev level set for W. With interior branch points this only controls the full algebraic equation. The proof does not assign its zeros to any particular branch.

# 4. Powered Salem inputs

For a Salem polynomial F of degree d, write Fₐ for the monic polynomial on the a-th powers of its roots. Fix a prime p and take q = pʲ with j ≥ 1. Then U = F_{pq}, V = F_q are coprime because each is irreducible of degree d with a distinct exterior root. Distinct powered conjugates follow by transporting a hypothetical collision to the unique exterior conjugate. We have

$$
H=(F_{pq}/F_q)^{1/q}\in1+z\mathbf Z[[z]].
$$

Indeed the coefficient of index d−i in Fₐ is (−1)ⁱ times the trace of the a-th power of the i-th exterior power of the integral companion matrix. For any integral matrix the trace of its pʲ-th power is a sum over cyclic words weighted by products of entries. A primitive cycle of period pᵇ with weight w contributes pᵇ times w to power pʲ⁻ᵇ, when b ≤ j. By Fermat and induction on the exponent via binomial expansion, w to power pⁿ⁺¹ minus w to power pⁿ is divisible by pⁿ⁺¹. The new period pʲ⁺¹ terms are also multiples of pʲ⁺¹. This proves U ≡ V modulo pʲ⁺¹.

Consequently U/V belongs to 1+pʲ⁺¹zℤ[[z]]. In the binomial expansion of the 1/q power the term of order l in U/V−1 has p-adic valuation at least l−vₚ(l!) ≥ 0. At every other prime 1/q is a local integer and its binomial coefficients are integral there by continuity from nonnegative integer exponents. Only finitely many terms contribute at each index.

The two interior divisor points are exp(−pqL) and exp(−qL), where L = log λ. Hence

$$
E=(p+1)qL,\qquad C_k=\frac{\sinh(kpqL)+\sinh(kqL)}k.
$$

For example the conclusion of §3 holds if L → 0, q/log d → ∞, log(1+rq) = o(q) and kpqL ≤ (1−ε)log q for a fixed ε > 0. This condition on the first nonconstant index has not been established in general. When it fails the interior correction can be very large.

**Decision.** The obstruction concerns the mass of full algebraic fibers in the stated range. Neither a small first index nor a lower bound on an individual sheet is being inferred.
