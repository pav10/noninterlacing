# Salem campaign · Batch 3f · Salem polynomials avoiding prescribed local primes

**Scope.** These examples show why automatic divisibility at a predetermined set of primes cannot be deduced from Salem signature alone. In particular neither sequence has logarithmic measure tending to zero. Write Sₚ for the polynomial of pth powers of the conjugates of a Salem polynomial S.

# 1. Bounded measure and simultaneous avoidance

**Theorem.** For any finite set ℒ of rational primes and finite set ℰ of prime exponents there are Salem numbers of arbitrarily large degree tending from above to the plastic number θ, the real root of X³−X−1, such that

$$
\ell\nmid\operatorname{Res}(S_p,S_q)\qquad(\ell\in\mathcal L,\ p\ne q\in\mathcal E).
$$

Let P = X³−X−1 and P* = X³P(1/X). We have P+P* = −X(X+1) and P(0) = P(−1) = −1.

**Lemma 1.** Over each finite field of characteristic ℓ the rational function R = −P*/P satisfies

$$
R(z^q)^p\ne R(z^p)^q
$$

as a rational function identity for distinct primes p,q. Indeed the numerator and denominator are coprime by the two evaluations of P. The distinct zeros of R form a nonempty finite set Z of nonzero elements in the algebraic closure. The number of distinct zeros on the left is |Z|q if q ≠ ℓ and |Z| if q = ℓ. The counts on the right replace q by p, so they differ.

**Lemma 2.** For sufficiently divisible even n put

$$
T_n(X)=\frac{X^nP(X)+P^*(X)}{X+1} .
$$

This is a monic integral reciprocal polynomial with constant term one, since the numerator vanishes at −1 and is reciprocal. The nonzero roots of the equations obtained by clearing denominators in Lemma 1 form finitely many finite sets over the given fields. Take n divisible by all their multiplicative orders, by every prime in ℒ and by two.

If two roots α,β of Tₙ modulo ℓ satisfy αᵖ = βᑫ, they can be written α = zᑫ and β = zᵖ. Indeed choose a,b with aq+bp = 1 and take z = αᵃβᵇ. Since P and P* are coprime, αⁿ = R(α) and βⁿ = R(β). Thus z solves the equation of Lemma 1 and zⁿ = 1. Then αⁿ = 1 implies α = −1 by the identity for P+P*. But differentiating the numerator gives Tₙ(−1) = n+1 ≠ 0 modulo ℓ. This excludes every collision. Reduction commutes with forming the polynomials of powered roots by symmetric functions, so the exclusions apply to the stated resultants for any monic factor.

**Lemma 3.** For all sufficiently large even n, Tₙ has a Salem factor with exterior root λₙ tending to θ from above.

The two nonreal roots of P have modulus θ to the power −1/2. On the unit circle |XⁿP| = |P*| ≠ 0. For 0 < t < 1, Rouché’s theorem applied to XⁿP+tP* gives exactly one exterior root by counting interior roots and using the degree. Continuity at t = 1 gives at most one exterior root there. The numerator is negative at θ and eventually positive at each fixed u > θ. Thus the exterior root exists and has the claimed limit.

Reciprocal symmetry gives its inverse as the only interior root. The irreducible factor containing the exterior root must contain the interior root as well because it has constant term of modulus one. Degree two is impossible eventually since 2 < λₙ+λₙ⁻¹ < 3. Thus this factor is Salem. The roots for distinct n are different by the equation λₙⁿ = R(λₙ). Bounded degree and bounded roots allow only finitely many monic integer polynomials, so the degrees escape every fixed bound. This proves the theorem.

**Quantitative range.** If the local primes are at most Y and exponent primes at most B, the equations in Lemma 1 have degree at most 6B² after clearing denominators. Each nonzero root belongs to a field of degree at most 6B² over its base field. We may therefore take

$$
n=2\prod_{\ell\le Y,\ \ell\ {\rm prime}}\left(\ell\prod_{a=1}^{\lfloor6B^2\rfloor}(\ell^a-1)\right).
$$

Chebyshev’s prime estimate gives log n ≪ YB⁴. With Y = B tending to infinity and d the Salem degree at most n+2, one obtains simultaneous avoidance for all local and exponent primes through c(log d) to the power 1/5, for some absolute c > 0.

# 2. Avoidance on the whole exponent interval with larger measure

**Theorem.** For any fixed nonempty finite set ℒ of local primes there are Salem polynomials of degrees d tending to infinity with log M(S) = Oℒ(log log log d) for which no prime of ℒ divides any pair resultant at distinct prime exponents through (log d) to the power 5/2. This includes every fixed multiple of the scale in [3a](batch-3a-what-distinct-prime-powers-must-contribute.md).

Take m tending to infinity and r = ⌈20 log log m⌉. For each ℓ in ℒ take a generator β of the norm-one group of order N = ℓʳ+1 in the field of size ℓ²ʳ. It has degree 2r since any proper subfield has size at most ℓʳ. Its minimal polynomial Gℓ is reciprocal since the rth Frobenius power acts by inversion.

A collision at distinct prime exponents p,q would imply p ≡ qℓʲ modulo N. Using ℓʳ ≡ −1 and exchanging p,q if necessary gives p ≡ ±qℓᵏ with 0 ≤ k ≤ r/2. For p,q ≤ (log m)³ and large m we have 2(log m)³ℓ to the power r/2 below N. This forces equality as integers, impossible for distinct prime p,q. The same avoidance holds for Gℓ(Xᵐ) by raising any collision to the mth power.

Let D = 2rm+1. Use the Chinese remainder theorem on the coefficients of degree above D/2 in (X+1)Gℓ(Xᵐ) to obtain the upper half U with leading terms Xᴰ−AXᴰ⁻¹. Here A is positive and congruent to −1 modulo the product of ℒ. All other terms have degree at most D−m and may have total coefficient length Oℒ(r), since there are only O(r) prescribed positions. Choose A comparable with r, with constants depending on ℒ, so that A exceeds the length of all remaining terms including the leading monomial.

$$
V=U+X^D U(1/X),\qquad F=V/(X+1).
$$

The reciprocal polynomial V has odd degree so F is integral and F reduces to Gℓ(Xᵐ) at every selected prime. The dominant term of U gives D−1 interior roots by Rouché. Applying Rouché again to U+tXᴰU(1/X) for 0 < t < 1 and taking the limit shows that V has at most one exterior root. At A±1/2 the leading expression Xᴰ⁻¹(X−A) dominates the remaining terms. Thus there is exactly one exterior root λ with |λ−A| < 1/2. Substitution back into V gives

$$
|\lambda-A|\ll_{\mathcal L} r(A-1/2)^{1-m}.
$$

Let S be the irreducible monic factor containing λ, of degree d. It is a unit, so λ is not an integer. All other conjugates have modulus at most one, giving

$$
1\le |S(A)|\le|\lambda-A|(A+1)^{d-1}.
$$

Taking logs yields d ≫ m. Also d ≤ 2rm. The only possible interior root is the inverse by reciprocity and must belong to S by the norm. This proves that S is Salem for large m. The bounds on the degree give log d asymptotic to log m. Since A is comparable with r, the claimed measure and exponent range follow.

**Conclusion.** The local arithmetic assignment produced both examples. They exclude automatic divisibility at a fixed collection of primes based on the stated root signature and exponent window. They leave open a global argument using logarithmic measure tending to zero.

# 3. A separate obstruction to averaging scalar dilations

For distinct exponents p,q, the auxiliary polynomial with roots αᵢᵖ/αⱼᑫ is integral. Its cyclic resultants at common dilation r are the mixed resultants at rp,rq in modulus, by the unit norm. One tempting step is to treat that auxiliary polynomial as an arbitrary monic unit polynomial and infer decay of the deficit on dilation. The following example from the dilation assignment shows why this step needs more information.

Let ℓ tend to infinity through odd primes, n = ℓ+1, B/log n tending to infinity and A = ⌈exp B⌉. For the Chebyshev polynomial of the second kind define

$$
f(t)=(t-A)(t-2)U_{\ell-1}(t/2)-1,\qquad K(X)=X^n f(X+X^{-1}).
$$

Then K is a Salem minimal polynomial of degree 2n, with log M(K) = log A+O(1/A), and uniformly for 1 ≤ r < ℓ,

$$
\log|\operatorname{Res}(K,X^r-1)|=(r-1)\log A+2\log r+\mathbf1_{2\mid r}\log\ell+O(r^3/A).
$$

Thus r log M(K) minus the log resultant is asymptotic to B simultaneously in this entire range.

**Proof.** The Chebyshev recurrence makes f monic integral. At tⱼ = 2cos((j+1/2)π/ℓ), 0 ≤ j < ℓ, its sign is (−1)ʲ by the sine quotient for U and the lower bound of order A/ℓ² for the product of the other factors. Also f(2) = −1, giving ℓ distinct interior roots. The remaining root is in (A,A+1) by substitution. Lifting gives the asserted measure and reciprocal root configuration.

A cyclotomic factor of order k would require φ(k) ≤ 2n, hence k ≤ 8n² by φ(k) ≥ √(k/2), which follows by multiplying the prime-power inequalities for φ(k)²/k. At t = 2cos(2πa/k) the quantity (t−2)Uₗ₋₁(t/2), with index ℓ−1, is either zero or of magnitude at least a constant times k⁻³ by the sine quotient. At t = −2 the magnitude is 4ℓ. Consequently f(t) cannot vanish, since A exceeds every fixed power of n. The factor containing the exterior root must contain its inverse by the unit norm. Every other factor would be cyclotomic by Kronecker, proving irreducibility.

For ζʳ = 1 away from ±1 write ζ = exp(iθ), t = ζ+ζ⁻¹. Then

$$
|(t-2)U_{\ell-1}(t/2)|=2|\tan(\theta/2)\sin(\ell\theta)|\gg r^{-2},
$$

since r is coprime to ℓ. Thus replacing |f(t)| by A times the left side costs O(r²/A) in logarithm per root. The product of |t−2| over ζ ≠ 1 is r². The product of Chebyshev magnitudes away from ±1 is one because ζ ↦ ζ to the power ℓ permutes that set and

$$
U_{\ell-1}(t/2)=(\zeta^\ell-\zeta^{-\ell})/(\zeta-\zeta^{-1}).
$$

The root −1 contributes the extra factor ℓ when present. Since K(1) = −1, multiplication proves the formula. The example is not asserted to be a mixed-ratio polynomial. Its measure grows, so it only tests scalar dilation arguments at the auxiliary level.
