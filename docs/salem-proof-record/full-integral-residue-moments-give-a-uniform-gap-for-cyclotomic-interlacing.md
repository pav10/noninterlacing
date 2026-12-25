# Salem campaign · Full integral residue moments give a uniform gap for cyclotomic interlacing

**Theorem.** Let s be a Salem number, f its monic trace polynomial, and C,G monic integral polynomials with roots in [−2,2], with C possibly 1. Suppose G strictly interlaces F = fC, one root per internal gap, with simple roots and no common root. Put a equal to the sum of the roots of F minus the sum of the roots of G. For a in {−1,0,1}, s is bounded away from 1 by an absolute constant, independently of all degrees and conductors. In fact for every fixed upper bound below the plastic number there are only finitely many such s. No assertion of existence of the interlacer is made.

# 1. What the moment integrality says

With β = s+s⁻¹ and y running over the roots of G, partial fractions give

$$
\frac{F(T)}{G(T)}=T-a-S(T),\qquad S(T)=\int\frac{d\nu(y)}{T-y},\qquad \nu=\sum_y\frac{-F(y)}{G'(y)}\delta_y.
$$

The weights are strictly positive by the alternating signs. The coefficients of T^{−j−1} in S are the power moments Mⱼ. All are integral by division by the monic integral G at infinity. Conversely with a integral and G fixed of degree m, the first m moments M₀ through M_{m−1} suffice for F to be integral, by taking the polynomial part of G(T)(T−a−S(T)). Thus full integrality is equivalent to a finite condition whose size grows with the support.

# 2. Mass and first moment

Write B = M₀. At the exterior root and at −2 we get

$$
\int\frac{d\nu}{\beta-y}=\beta-a,\qquad \int\frac{d\nu}{2+y}\le2+a.
$$

The endpoint −2 is never a root of G. The second inequality follows from F(−2)/G(−2) ≤ 0 by interlacing and may be equality for padding. Cauchy–Schwarz applied to each integral gives

$$
\frac{B^2}{2+a}-2B\ \le M_1\le\beta B-\frac{B^2}{\beta-a},\qquad B\le(\beta-a)(2+a).
$$

In particular B is absolutely bounded for s ≤ 2. In the Lehmer range β < 2.027, integrality gives B ≤ 4−a². The top value B = 4−a² is impossible. Indeed the lower bound then equals −aB. The upper bound is −aB at β = 2 and increases by at most .027 times B+(2+a)², less than one. Thus M₁ = −aB and equality holds at the left. Equality in Cauchy–Schwarz forces a single support point y = −a. The exterior equation then gives β² = B+a² = 4, impossible. Therefore

$$
B\le2\quad(a=\pm1),\qquad B\le3\quad(a=0).
$$

Even if a is not specified, for β < 2.027 and nonempty G we have −2 < a < β by the two integrals, and a = 2 would imply B ≤ 4(β−2) < 1. Hence all cases in the Lehmer range have been included.

# 3. Full moment sequence to bounded coefficient length

Let Cₖ(z+z⁻¹) = zᵏ+z⁻ᵏ, including C₀ = 2. The integers cₖ = ∫ Cₖ dν are periodic in k. Indeed each y = ζ + ζ⁻¹ for a root of unity ζ by Kronecker applied to the reciprocal lift of G. On a cyclic group of common period N the sequence has Fourier algebra norm exactly 2B. Each weight contributes two characters with that positive weight, so merging equal characters preserves the sum.

Apply the quantitative idempotent theorem for integer-valued functions on finite abelian groups (Green–Sanders, A quantitative version of the idempotent theorem in harmonic analysis). A bound on this norm gives a bound on the number K of signed coset indicators needed, independent of the group order. Cosets here are single residue classes modulo divisors of N. Thus for signs εᵢ and 0 ≤ rᵢ < mᵢ,

$$
W(z)=\sum_{k\ge0}c_kz^k-B=\sum_{i=1}^K\frac{\epsilon_i z^{r_i}}{1-z^{m_i}}-B=\frac{1-z^2}{z}S(z+z^{-1}).
$$

The last identity follows by summing the two geometric series at each ζ and subtracting one copy of its weight. Put D = ∏ᵢ(1−z^{mᵢ}) and J = z+z⁻¹. Then

$$
H=(1-z^2)(1+z^2-az)D-z^2DW=(1-z^2)D\,z\,\frac{F(J)}{G(J)}.
$$

This is integral with constant coefficient 1 and coefficient ℓ¹ length at most (4+2|a|+B+K)2ᴷ by submultiplicativity. In the right expression z F(J)/G(J) is exactly the ratio of the monic reciprocal lifts, since their degrees differ by one. The lift of f is the Salem polynomial. All other numerator or denominator factors are cyclotomic up to sign. Since H is polynomial, it is up to sign the Salem polynomial times a cyclotomic product. In particular M(H) = s. The bound on K is uniform for s ≤ 2. This is the step where all Fourier coefficients at once enter.

# 4. Gap and finiteness

Here is a direct gap argument. If s tended to one, the associated H would have bounded coefficient length. Pass to a subsequence with a fixed list of nonzero coefficients in order of increasing exponents. Let vⱼ be the vectors of these exponents. Pass diagonally so for every integer vector u the condition u·vⱼ = 0 stabilizes. The eventual relations form a saturated sublattice R, whose finite basis vanishes simultaneously for all sufficiently large j. The quotient by R is free abelian. In its Laurent polynomial ring use the fixed coefficients and the images of the standard basis vectors as exponents to obtain a single polynomial P. Its specializations by vⱼ are Hⱼ, and no fixed nonzero quotient vector maps to zero infinitely often. Hence the shortest nonzero specialization relation tends to infinity. By Boyd–Lawton, M(P) = lim M(Hⱼ) = 1. Multivariate Kronecker makes P a signed monomial times cyclotomic polynomials in monomials. Its nonzero specializations here cannot have a nonzero root off the circle, contradicting the Salem root.

For the stronger finiteness assertion apply the [bounded-term theorem in the pinned project notes](https://github.com/pav10/noninterlacing/blob/ca2da2f7511fa7e532a2a38e9095f8b1e0a9f5fd/notes/salem_minimum.md). It applies to arbitrary cyclotomic multiplication with multiplicities and bounded term count. The constructed H satisfies precisely these hypotheses. Thus the only possible finite accumulation points of this class are at least the plastic number.

**Scope.** This is a direct proof of the gap for a restricted class, consistent with the earlier [level-one obstruction](smallest-salem-number-proof-ledger.md). It does not show the gap reaches Lehmer’s number or that arbitrary small Salem inputs have a witness. The three assignments converged independently on the Fourier reduction. Review supplied the first-moment sharpening and checked the use of the bounded-term theorem.
