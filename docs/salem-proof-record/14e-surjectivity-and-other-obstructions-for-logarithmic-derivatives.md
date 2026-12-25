# Salem campaign · 14e · Surjectivity and other obstructions for logarithmic derivatives

**Scope.** This is a direct test of extracting omitted values from the logarithmic derivative of the actual input. Let P = FC for F a Salem polynomial, C any cyclotomic product with multiplicities allowed. Put L = log λ, N = deg P, and let m count the distinct roots of P. Write

$$
D=zP'/P,\qquad B=N-2D=\sum_\alpha\frac{\alpha+z}{\alpha-z},
$$

summing with multiplicities. D and B have one interior pole at ρ = exp(−L).

# 1. Surjectivity

If N−2 > 4/(cosh L−1) then B and D each take every value of the Riemann sphere in the open disk. This condition holds eventually for all sequences of bounded Salem numbers of growing degree by the classical Dobrowolski bound.

**Proof.** On the unit circle write B = i b(t) at z = exp(it). Every unit root exp(iφ) contributes cot((t−φ)/2) to b, with derivative at most −1/2. The real pair contributes

$$
\frac{2\sin t}{\cosh L-\cos t},\qquad
\frac{d}{dt}\frac{2\sin t}{\cosh L-\cos t}
=\frac{2(\cosh L\cos t-1)}{(\cosh L-\cos t)^2}
\le\frac{2}{\cosh L-1}.
$$

Thus b decreases strictly between consecutive distinct poles, taking every real value exactly once on each intervening arc. The degree of B is m since the poles are simple with nonzero residues and infinity is regular. Each imaginary value has exactly m−2 simple boundary preimages. The two remaining preimages are exchanged by reflection in the circle, since B(1/z̄) is the negative conjugate of B(z). Exactly one is interior.

Preimage count in the disk is constant on each open half-plane off the imaginary axis because the boundary maps into the axis and infinity. An interior preimage of an imaginary value persists on both sides by openness, so both half-planes are covered. The pole supplies infinity.

The same argument applies to positive linear combinations of such B-functions after rotations and substitutions z ↦ ζ zᵐ with |ζ|=1 and positive integral m, provided every block satisfies the strict derivative condition. Extra unit-root terms with positive weights are allowed. Under substitution the residue at a pole w from a root of multiplicity a becomes −2aw/m. Thus positive weights prevent cancellation of coincident poles. Boundary derivatives remain strictly negative away from poles. With k interior poles there are k reflected exterior poles, and the same count gives exactly k preimages of every imaginary target inside. Any nonconstant rational postcomposition remains surjective.

# 2. Additive corrections

For r ≥ 1 and U holomorphic near the closed disk with U(0) ≠ 0, D+z⁻ʳU takes every value w with

$$
|w|+\|U\|_\infty<N/2.
$$

Indeed Re D = N/2 on the boundary off its poles. Multiply the homotopy zʳD+s(U−wzʳ), 0 ≤ s ≤ 1, by the monic squarefree part of P. At boundary poles the cleared first summand is nonzero and the perturbation vanishes. Elsewhere on the boundary the perturbation is strictly smaller than the first summand. The zero count inside is constant, at least r+1 from the zero at zero when s = 0. For s = 1 neither zero nor the pole of D can be a cleared zero. This proves the claim. In particular z⁻ʳ+zʳ+D covers [−2,2] for N > 8.

# 3. Centered corrections

Assume L → 0 and NL²/log(1/L) → ∞ as supplied by Dobrowolski. Let E be any fixed triple of distinct real numbers. For U bounded analytic on the open disk with U(0) ≠ 0, r ≥ 1 arbitrary, and

$$
\|U\|_\infty=o(NL/\log(1/L)),
$$

the function H = B+z⁻ʳU cannot omit E eventually.

**Proof.** Suppose it omits E along a subsequence. Lift H through the universal cover of the sphere minus E with π(0)=∞, π(w)=R/w+O(1). Take the lift g fixing zero. Then g(z)=zʳh(z), |h| ≤ 1. Choose δ > 0 so zero is the only point in π⁻¹(∞) of modulus below δ. If ρʳ ≥ δ then rL ≤ log(1/δ). Otherwise g(ρ) = 0 and the simple pole gives by Schwarz–Pick

$$
2\rho=\frac{|R|}{|g'(\rho)|}\ge |R|(1-\rho^2)\rho^{-r}.
$$

Thus r ≪ log(1/L)/L. On the circle |z| = 1−η, η = L/log(1/L), the correction has modulus at most a constant times its original norm. The ordinary roots contribute at least (N−2)η/(2−η) to Re B by the Poisson kernel. The exterior root contributes positively and the interior root contributes at worst −O(1/L) by distance to the contour. Therefore Re B ≫ NL/log(1/L). For each fixed w in E, the function H−w has positive real part on the contour, hence winding zero. It has r+1 poles inside counted with multiplicity and therefore the same number of zeros, a contradiction.

# 4. Multiplicative correction

Suppose λ < 1.18, m ≥ 6. Then z⁻ʳD takes every value of modulus below N/2 in the disk for any r ≥ 1.

**Proof.** First D has m−1 zeros inside with multiplicity. The interior preimage count for targets to the right of Re w = N/2 is one. For large positive w the single interior pole supplies one, while at any boundary pole u of root multiplicity a the solution is z = u+au/w+O(1/w²), outside. By reflection the interior count on the left is m−1, giving the assertion for target zero.

Let h be the zero order of D at zero. If h = m−1, writing R for the monic squarefree part of P shows RD = N zᵐ+bzᵐ⁻¹. Since D(z)+D(1/z)=N and R is reciprocal up to sign ε = R(0), we get

$$
R=z^m+a z^{m-1}+\varepsilon a z+\varepsilon,\qquad
a=b/N\in\mathbf Z.
$$

Consequently λᵐ⁻¹ = |(aλ+1)/(λ+a)|. For a ≥ 0 the right side is at most λ, for a = −1 it is one, and for a ≤ −2 it is bounded above by (2λ−1)/(2−λ). This last ratio is less than λ⁴ for 1 < λ < 1.18. Its logarithmic derivative with respect to log λ is 2λ/(2λ−1)+λ/(2−λ) < 4 there, and both quantities compared equal one at λ = 1. This contradicts m ≥ 6, so h ≤ m−2.

The boundary homotopy of §2 applied to D−wzʳ preserves the interior zero count m−1 when |w| < N/2. For r > h exactly h zeros remain at the origin, leaving a nonzero solution. For r ≤ h divide by zʳ, which removes at most r ≤ h zeros, leaving a solution in the disk in that case as well.

**Decision.** These families cannot provide the required omitted levels. The results do not cover arbitrary signed combinations or arbitrary corrections comparable to the full degree.
