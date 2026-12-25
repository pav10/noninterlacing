# Salem campaign · 14a · Rigidity from finitely many omitted trace levels

**Theorem.** There is a fixed δ > 0 with the following property. Let E ⊂ [−2,2] be finite and within distance δ of every point of [−2,2]. Let H be meromorphic on the unit disk, omitting E, with a pole of order r ≥ 1 at zero. Assume that

$$
1/H(z)\in z^r\mathbf Z[[z]],\qquad [z^r](1/H)\ne0.
$$

Then H(z) = ±(zʳ + z⁻ʳ). This statement allows other poles in the original hypotheses. It uses the actual finite set E without assuming all intermediate values to be omitted.

# 1. Normalization of the universal cover

Write D for the unit disk and J(z) = z+1/z, viewed meromorphically at zero. For |E| ≥ 3 let π be the universal covering of the Riemann sphere punctured at E by D, normalized at zero by

$$
\pi(w)=R/w+c+O(w),\qquad R>0.
$$

These choices follow by uniformization, since infinity is an unramified ordinary point. Since J omits the full interval, it lifts to a holomorphic map χ₀ of D to D fixing zero and with derivative R. Thus R ≤ 1.

**Claim.** R tends to one as the mesh of E tends to zero.

**Proof.** Take any such sequence. Choose three punctures approaching three distinct limits and apply Möbius transformations taking them to 0,1,∞. These transformations and their inverses converge, so Montel's theorem gives normality of the covering maps. Take a locally uniformly convergent subsequence in the spherical metric. At zero the limit takes value infinity. In a neighborhood of zero the reciprocals converge holomorphically, with derivatives at zero equal to 1/R ≥ 1. Hence the limit is nonconstant, with a simple pole there.

Every point of the interval is a limit of omitted points, so Hurwitz's theorem shows the limit omits the whole interval. Composing it with the inverse branch of J into D gives a holomorphic self-map fixing zero, with derivative lim 1/R. By Schwarz's lemma that derivative is at most one. This proves the claim.

# 2. A coefficient comparison

Choose δ small enough that every eligible E has R > 2(1−R²) and R > 1/2. Lift H through π to χ fixing zero. Its leading term is Rb zʳ where b is the leading coefficient of 1/H. By the order-r Schwarz lemma, |Rb| ≤ 1, so b = ±1. Consequently H has integral Laurent coefficients by formal inversion. The comparison map is H₀ = J(b zʳ), with lift ψ = χ₀(b zʳ). Both χ/zʳ and ψ/zʳ are holomorphic of modulus at most one with constant Rb.

If H and H₀ differ, let j ≥ 1 be the first index of difference in zʳ(H−H₀). Its coefficient is a nonzero integer. From the local expansion of π,

$$
H-H_0=(\chi-\psi)\left(-\frac R{\chi\psi}+O(1)\right).
$$

The coefficient of index j in (χ−ψ)/zʳ thus has modulus at least R. On the other hand, each bounded map just described has every positive-index coefficient of modulus at most 1−R². For index j, average the map over j-th roots of unity times its argument, write the result as a bounded function of zʲ and apply Schwarz–Pick at zero. This is the Wiener coefficient inequality. The two bounds contradict the choice of R.

# 3. Application to rational fibers

Let g = P/Q over the integers with P monic, deg P > deg Q and Q nonzero. If every complex preimage of every t in E belongs to [−2,2], then

$$
g=\pm C_r,\qquad r=\deg P-\deg Q,\qquad C_r(J(z))=J(z^r).
$$

Indeed the hypothesis on 1/H holds for H = g ∘ J by division with a unit leading coefficient. The conclusion follows by the theorem. Here Cᵣ is the monic integral Chebyshev polynomial of degree r, by its elementary recurrence.

For Salem trace polynomials f of growing degree and bounded Salem number, the ordinary trace roots become dense even after deleting any o(degree) of them. Indeed the Salem numbers have height log λ divided by their degree, tending to zero. Growing degree gives a strict sequence in the multiplicative group, and Bilu's equidistribution theorem gives Haar measure on the unit circle. Removing the two exceptional conjugates and applying J gives arcsine measure, which has full support. Compactness then gives the mesh assertion.

Assume P,Q coprime and the full monic pullback

$$
\prod_{f(t)=0}(P(X)-tQ(X))
$$

has at most one distinct root outside [−2,2]. Delete at most one ordinary target level. The remaining levels force g = ±Cᵣ for all sufficiently large trace degrees, with no restriction on deg P. The exterior trace level then has r distinct inverse images outside the interval, since ±Cᵣ maps [−2,2] into itself and all critical values belong to the interval by the cosine formula. Thus r = 1. The only maps are X and −X, with no decrease of the exterior absolute trace.

**Scope.** This extends the monic polynomial full-fiber test in the proof ledger to arbitrary rational functions with a pole at infinity and to meromorphic series under the indicated integral normalization. It gives an obstruction to full pullback descent. It does not constrain a selected irreducible factor to have the same root distribution as the entire pullback.
