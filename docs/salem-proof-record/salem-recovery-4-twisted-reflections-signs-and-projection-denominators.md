# Salem recovery 4 · Twisted reflections, signs and projection denominators

**Complete recovered results.** Use [Batch 3](salem-recovery-3-squarefree-cyclotomic-padding-with-negative-middle-coefficients.md) with F, N, J, A₋, b, jᵢ and C fixed, and large primes Pᵢ still free. Choose N large enough that there are at least two copies each of N and N−1 and each jᵢ is less than one quarter of their total. Write Lᵢ = jᵢPᵢ, D = C + Σ Lᵢ, and Q = F A₋ A₊. We give the choices required for [the mirror obstruction](https://github.com/shiwei-math/lorentzian-lattice-lehmer-sharp-minimum/blob/main/main.tex) in the following batch. The obstruction below concerns these realizations only.

# Lemma 1. Cyclic model

Write qⱼ for the coefficients of Q. On the cyclic basis e₀,…,e_D₋₁ let B be symmetric circulant with diagonal two and entries qₖ₋ⱼ at nonzero differences modulo D. Let S shift the basis forward, v = e₀, and T = rᵥ S, where rᵥx = x − B(v,x)v. These preserve the integral form since the shift preserves differences and B(v,v) = 2. Iterating T gives Tᴰ as the product of the reflections in e₀ through e_D₋₁ in that order. The sign condition makes these the usual simple reflections of the integral Coxeter form.

For j < D−1 one has T eⱼ = eⱼ₊₁ − qⱼ₊₁ v and T e_D₋₁ = −v. This companion matrix has characteristic polynomial Q and v is cyclic by triangularity. The Fourier eigenvalues of B are Q(ζ) at ζᴰ = 1. Thus B is nondegenerate if Q and zᴰ−1 are coprime. Applying the rank-one determinant formula to S = rᵥ T gives

$$
1+\sum_{j\ge1} B(v,T^jv)z^j=\frac{1-z^D}{Q(z)},\qquad a_u=-\frac{1-u^D}{uQ'(u)}\quad(Q(u)=0).
$$

The rational function has constant polynomial part −1 and partial fractions aᵤ/(1−z/u). Reciprocity gives aᵤ = a₁/ᵤ and their sum is two, so B(v,Tʲv) is the sum of aᵤ uʲ also at j = 0. Distinct eigenlines pair only with reciprocal eigenlines by invariance. Consequently each ordinary real eigenplane has the sign of aᵤ, the pairing of the corresponding conjugate projections of v. The two real lines give a split plane with aρ positive since Q changes from positive to negative at its first positive zero ρ.

# Lemma 2. Choice of periods and real weights

One may impose fixed reduced residue classes on the primes Pᵢ, and choose Pᵢ/P tending to prescribed distinct real numbers cᵢ in (1,2) with the jᵢcᵢ linearly independent over the rationals. Such choices of limiting ratios exist by avoiding countably many proper hyperplanes. Then Lᵢ/D stays strictly below one half, and D/Pᵢ tends to a noninteger by independence. Thus no Pᵢ divides D for large P. Requiring D coprime to the old prime factors of A₋ ensures nondegeneracy in Lemma 1, since no Salem root is torsion.

Choose one u = exp(iθᵤ) per ordinary Salem pair. They are multiplicatively independent modulo torsion. In a torsion relation send one chosen root to λ by a Galois automorphism. All the other selected roots remain on the circle, so absolute values force its exponent zero. Repeat for each root.

The phases Lᵢ θᵤ modulo 2π can approach arbitrary prescribed values simultaneously. By the Weyl criterion each nonzero integer combination of the angles divided by 2π is irrational. Vinogradov’s equidistribution theorem for irrational multiples of primes applies also in a fixed reduced progression by the finite additive character expansion of its indicator and the prime number theorem in progressions. Differences of the prime counts at the endpoints work in each fixed proportional interval. Choose the primes independently in shrinking neighborhoods by first fixing tolerances and then taking P sufficiently large, and use a diagonal sequence.

For a simple Salem root u, the formula is

$$
a_u=-\frac{1-u^C\prod_i u^{L_i}}{uJ'(u)\prod_i(1-u^{L_i})}.
$$

Keep all but one phase fixed away from zero so that the product of their phases times uᶜ is exp(iα) ≠ 1. With the last phase x, the varying quotient is a nonzero constant times

$$
\frac{\sin((\alpha+x)/2)}{\sin(x/2)}=\cos(\alpha/2)+\sin(\alpha/2)\cot(x/2).
$$

The constant is real since the original expression is real on the dense set of available phases. This ranges over the real line. Thus arbitrary finite target weights on the ordinary pairs can be approached with all denominators bounded away from zero. Choosing positive targets makes the rational F-subspace Lorentzian. On the real pair aρ tends to −1/(ρ J′(ρ)) for fixed N.

**Recorded normalization as N increases.** If the old primes in Lemma 4 of Batch 3 also tend to infinity and the last primes are taken sufficiently large at each N, the real residue is asymptotic to exp(−γ)/N, with γ Euler’s constant. Indeed set c = −ρF′(ρ) > 0. In the Euler logarithm at tρ subtract log(1−t). The remaining series converges absolutely up to t = 1 since eₖρᵏ = 1/k + O_F(λ⁻ᵏᐟ²) and all higher logarithmic terms are summable. The limiting difference is log c. Thus the product of (1−ρᵏ) raised to eₖ through N is asymptotic to c exp(−γ)/N. The finitely many old clearing ratios tend to one at ρ, as does the final product when its primes are taken sufficiently large. Differentiating at the simple zero gives the stated residue.

# Lemma 3. Two failures of positivity

First take z = exp(4πi/D). For small positive θ,

$$
J(e^{i\theta})=h(\theta)(-i\theta)^{-b}e^{iC\theta/2},\qquad h(\theta)\in\mathbb R,\quad h(0)<0.
$$

This follows from reciprocity of the numerator and 1−exp(ix) = −2i exp(ix/2) sin(x/2), with limiting constant F(1)A₋(1) divided by the product of jᵢ. Multiplication by the b factors 1−zᴸⁱ leaves phase exp(iDθ/2) = 1 and positive sine factors since Lᵢ/D < 1/2. Hence Q(z) < 0. The nontrivial Fourier positivity hypothesis of [T. A. Salem’s circulant theorem](https://github.com/elezior/salem-circulant-lehmer) fails.

Second, every irreducible factor Φ indexed by dPᵢ with d dividing jᵢ has both signs on its ordinary planes. Take ζ = exp(2πim/Lᵢ) for fixed positive m. To give order dPᵢ choose m = (jᵢ/d)k with k congruent to one modulo d, and take Pᵢ larger than m. At this simple zero,

$$
a_\zeta=\frac{1-\zeta^D}{L_i J(\zeta)\prod_{l\ne i}(1-\zeta^{L_l})}.
$$

Substitution of the same sine identity gives sign equal to that of

$$
\frac{\sin\!\left(\pi(mC/L_i+\sum_{l\ne i}mL_l/L_i)\right)}{\prod_{l\ne i}\sin(\pi mL_l/L_i)}.
$$

Indeed the phase (−1)ᵐ cancels the integer m from D/Lᵢ, and the negative h cancels the minus from the powers of i. Removing integer parts of each ratio from both numerator and denominator leaves the sign unchanged. By rational independence of the limiting lengths, one and the other lengths divided by the i-th are independent over the rationals. Kronecker’s theorem along the specified progression lets one choose fixed m with limiting fractional parts strictly inside (0,1) and sum strictly between zero and one, and another with sum strictly between one and two. There are at least two other lengths. The signs persist for large P. There are only finitely many choices of i,d to handle.

# Lemma 4. Denominator of the projected generator

Let W be a rational invariant Lorentzian subspace containing the F-part, with its orthogonal projection w of v. The simple spectrum and rationality force inclusion or exclusion of entire irreducible factors. The split plane uses up the negative index, so Lemma 3 excludes every factor of A₊.

Suppose a positive integer q makes q B(w,Tʲw) integral for all j ≥ 0. Let U be the retained product and V = Q/U. The projected generating function has denominator U since the roots come in reciprocal pairs. Its numerator after multiplication by q is integral by expansion at zero. At λ its value is q(1−λᴰ)/V(λ), since discarded partial fractions and the constant part are regular there. Hence A₊(λ) divides q(1−λᴰ) in the integer ring of the Salem field.

These two factors A₊(λ) and 1−λᴰ are coprime. At a prime dividing Φ indexed by Pᵢ evaluated at λ raised to jᵢ, the latter power has order Pᵢ unless the residue characteristic is Pᵢ. The first case contradicts Pᵢ not dividing D for a common prime. The second would require Pᵢ dividing the fixed nonzero norm of λ raised to jᵢ minus one, impossible for sufficiently large Pᵢ.

Finally the absolute norm of A₊(λ) is at least a fixed positive multiple of λᴰ. This follows by evaluating each ratio (1−uᴸⁱ)/(1−uʲⁱ) on every conjugate. At λ the product grows as λ to the degree of A₊, at ρ it stays bounded away from zero, and the ordinary phases were kept away from zero. Taking norms gives q ≥ c λᴰᐟⁿ with c positive depending on the fixed choices. This estimate concerns w itself. Arbitrary rational changes of vector require the separate parity argument.
