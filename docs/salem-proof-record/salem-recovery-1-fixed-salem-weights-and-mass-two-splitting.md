# Salem recovery 1 · Fixed Salem weights and mass-two splitting

**Complete recovered argument for finite support.** Fix the Salem minimal polynomial F of degree n = 2d, roots λ > 1, ρ = 1/λ and n−2 nonreal unit roots. Write H(z) = z⁻ᵈF(z) = f(z + 1/z). It is real on the circle and changes sign at each ordinary root. Throughout, torsion means roots of unity.

# Statement and normalization

A witness of integral mass t ≥ 1 is a sequence on all integer indices

$$
m_j=\sum_{F(u)=0} a_u u^j+\sum_{\zeta\in S}c_\zeta\zeta^j\in\mathbb Z,\qquad m_0=t.
$$

S is finite. Weights are real, strictly positive on their support and equal on reciprocal pairs. Every F-root occurs. For fixed F and t the tuples of F-weights form a finite set. Every witness splits into one such witness on F and torsion of bounded order, plus a positive torsion measure with integral Fourier coefficients, possibly zero. The order bound depends on F and t.

At t = 2 the extra part, if nonzero, is the uniform probability on the solutions of zᵠ = 1 or zᵠ = −1 for some q ≥ 1. The residual witness then has mass one. Thus any witness with a torsion order above the bound has this splitting.

## Lemma 1. The interlacer dictionary

At t = 2 divide the weights by two and push forward by z ↦ z + 1/z. The result is a probability ν. Its moments against the monic integral Chebyshev polynomials Dⱼ with Dⱼ(z + 1/z) = zʲ + z⁻ʲ for j ≥ 1 are mⱼ. Triangular change of basis gives integral power moments. Conversely double such a probability and divide the mass equally over reciprocal preimages, counting ±1 just once.

For a finite support, the Cauchy transform is h/Q, where Q is the monic product of the distinct linear factors of the support. Its expansion at infinity has integral coefficients. It is rational over the rationals because the recurrence equations for its least monic denominator are rational linear equations with unique solution. Uniqueness follows from the Vandermonde matrix on the distinct support points with nonzero weights. Hence the support is Galois stable. All points here are algebraic integers, so Q is integral and equals f times squarefree real cyclotomic factors, with possible linear endpoint factors. Multiplication at infinity gives integral h of degree deg Q − 1 and leading coefficient one.

Between successive poles the transform strictly decreases from positive to negative infinity. Thus h strictly interlaces Q. Conversely strict monic integral interlacing gives positive residues h(x)/Q′(x) summing to one, with integral moments by expansion. This is the cyclic measure normalization in [Chen, §6](https://github.com/shiwei-math/lorentzian-lattice-lehmer-sharp-minimum/blob/main/main.tex).

## Lemma 2. Bounded coset decomposition

Let E shift indices forward. The sequence y = H(E)m is integral and periodic. The F part vanishes and the coefficient of ζʲ is cζ H(ζ). Thus on any common cyclic period the sum of absolute normalized Fourier coefficients is at most t times the maximum of |H| on the circle.

Use the finite abelian integer-valued form of the Green–Sanders quantitative idempotent theorem, from *A quantitative version of the idempotent theorem in harmonic analysis*. A bound M on that Fourier norm gives a representation as a sum of at most C(M) signed coset indicators. A coset in a cyclic group is a residue class. We obtain

$$
y_j=\sum_{i=1}^{s}\epsilon_i\,{\bf1}_{j\equiv a_i\pmod{q_i}},\qquad \epsilon_i=\pm1,\quad s\le C(t\|H\|_\infty).
$$

Each summand has Fourier coefficient εᵢ ζ⁻ᵃⁱ/qᵢ on the qᵢ-th roots and zero elsewhere. The next batch records how to obtain a finite cutoff from the complexity bound.

## Lemma 3. Isolating orders that grow together

Take any sequence of witnesses. Pass to a subsequence fixing s and the signs, with each qᵢ and each ordered ratio qᵢ/gcd(qᵢ,qⱼ) either fixed or tending to infinity. Fix the shifts for bounded orders. Group the unbounded indices when both ratios are bounded. This is transitive since the ratio for i,k divides the product of those for i,j and j,k.

In one group let R be the least common multiple of its orders. Each rᵢ = R/qᵢ is bounded by the product of the pairwise indices and can be fixed. On the R-th roots the group contributes C(ζ)/R, with

$$
C(z)=\sum_{i\text{ in group}}\epsilon_i z^{-a_i}\sum_{l=0}^{r_i-1}z^{lq_i}.
$$

This has bounded coefficient length. An outside term with R/gcd(R,qⱼ) tending to infinity touches a vanishing fraction of these roots. Otherwise R/qⱼ tends to zero, since two bounded indices would put it in this group. Pass to subsequences if needed. After multiplication by R the latter terms are uniformly negligible. Thus except on a vanishing fraction, C(ζ) is within o(1) of H(ζ) times a nonnegative real number.

## Lemma 4. Exact division and positivity

Write C as a fixed signed sum of monomials with varying exponents b₁,…,bₖ. Embed the R-th roots as (ζ,ζᵇ¹,…,ζᵇᵏ) in a fixed torus. By a diagonal subsequence each integer character is eventually trivial on the image or eventually nontrivial. Let Λ be the lattice of eventually trivial characters and K its annihilator. The images eventually lie in K because Λ is finitely generated. Their Haar probabilities converge to Haar on K, first on characters by orthogonality and then on continuous functions by trigonometric approximation.

On K let z be the first coordinate and C the signed sum of the others. Lemma 3 and full support of Haar imply Im C = 0 and H(z) C ≥ 0 everywhere. Indeed a strict violation on an open set would persist on a positive proportion of the finite images. Projection onto z is surjective since R tends to infinity, and open since it is a surjective compact group homomorphism. Consequently C vanishes on the whole fiber z = u at an ordinary root u, by the sign change of H.

Write Γ = ℤᵏ⁺¹/Λ and let e represent z, of infinite order. Group the terms of C in the integral group ring by cosets of ℤe. This writes C as a finite sum of distinct coset representatives times integral Laurent polynomials in z. On the fiber z = u the representatives restrict, up to nonzero constants, to distinct characters of the kernel of projection. Orthogonality makes every Laurent polynomial vanish at u. The minimal polynomial F is monic, so integral Laurent division by H is exact in each coset.

Hence C = H D on K with D an integral character sum of fixed finite length. It is real nonnegative wherever H is nonzero and then everywhere by continuity and openness. Lifting its finitely many characters to integer exponents transfers the identity and positivity to every sufficiently late finite image. In particular D(ζ) there is a Laurent polynomial of uniformly bounded length, with exponents allowed to vary.

## Lemma 5. Removing the large groups

The measure with masses D(ζ)/R on the R-th roots is positive and has integral Fourier coefficients. Indeed summing a Laurent monomial times ζʲ over the group and dividing by R gives zero or one. Multiplying these masses by H gives exactly the group contribution to y. Division at torsion points is unique since F has no torsion root.

Subtract these measures for all unbounded groups. The remaining torsion masses are the fixed bounded-order Fourier coefficients of y divided by H. They are nonnegative because the masses subtracted at each individual point tend uniformly to zero. They are symmetric by the real residue-class coefficients and the reality and inversion symmetry of H. The same symmetry holds for each removed measure. The residual moments are integral and keep all F-weights.

This proves a uniform cutoff for fixed F,t by contradiction. Otherwise take witnesses failing the splitting with cutoffs tending to infinity. The subsequence just obtained splits with one fixed cutoff. On bounded support, the first as many moments as there are possible nodes have finitely many integer values since |mⱼ| ≤ t λʲ for j ≥ 0. Vandermonde inversion, allowing zero weights, proves the asserted finiteness.

## Lemma 6. Mass two

Each nonzero removed part has positive integer mass. The residual part also has positive integer mass. At mass two there can therefore be only one nonzero removed part and it is a probability. Its integral Fourier coefficients lie in {−1,0,1}. The indices with modulus one form a subgroup qℤ by equality in the triangle inequality, and q exists by finite period. On that subgroup the coefficients are the successive powers of a fixed sign. Off it they vanish. These are precisely the Fourier coefficients of the uniform probability on zᵠ equal to that sign, which proves the assertion by uniqueness.

Conversely adding any such probability to a mass-one witness works. For existence one may replace it by the uniform probability on ±i, retaining mass two with order at most four for the replacement. This gives a bounded padding test for each input. It supplies no witness for an arbitrary F.
