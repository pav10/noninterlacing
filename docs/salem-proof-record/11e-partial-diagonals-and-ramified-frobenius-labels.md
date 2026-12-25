# Salem campaign · 11e · Partial diagonals and ramified Frobenius labels

**Problem.** A polynomial in one variable can be obtained by first fixing any number of other conjugate labels. Could vanishing at selected conjugates make evaluations along the Frobenius graph substantially cheaper? The first estimate below controls the forced first unit of divisibility, including ramification. A second estimate compares the full contribution from the specified root factors with three scalar tests.

# 1. Hypotheses and a local estimate

Let F be a Salem minimal polynomial of degree d, roots aᵢ paired by inversion i ↦ i*, and L its log Mahler measure. Fix a Galois number field K containing these roots and the coefficients in use. Write G for its Galois group and m = |G|. At a place over p normalize v(p) = 1, and put

$$
w_{il}=v(a_i^p-a_l).
$$

The entries are finite because the powered and original polynomials have different measures. Every row sums to at least one since F(aᵢᵖ) is divisible by p. There are numbers 0 ≤ bᵢₗ ≤ wᵢₗ summing to one on each row with

$$
\sum_i(b_{ii}+b_{i,i^*})\le8p.\tag{1}
$$

**Proof.** Use as much as possible from columns l other than i,i*. The residual for row i is

$$
e_i=\left(1-\sum_{l\ne i,i^*}w_{il}\right)_+.
$$

If eᵢ is positive the reduction of aᵢ has order dividing p−1 or p+1. It has a unique root-of-unity lift ζ of that prime-to-p order, by Hensel's lemma, and ζᵖ equals ζ or its inverse. Work in a local extension containing these lifts. Put tᵢ = v(aᵢ−ζ). Each of the two exceptional entries is either zero or tᵢ by simplicity of the corresponding roots of unity of order dividing p±1. Thus eᵢ ≤ 2tᵢ.

For each ζ choose i with tᵢ largest among its positive residual rows. For any other such j except i,i*, the valuation wᵢⱼ is at least tⱼ when ζᵖ = ζ. When ζᵖ is its inverse the valuation w at (i,j*) is at least tⱼ. This follows by the triangle inequality and v(aᵢᵖ−ζᵖ) ≥ tᵢ. All the columns so obtained are distinct outside the two exceptional ones. Their valuations sum to at most one by positivity of eᵢ. Hence the other residuals sum to at most two. Together with i,i* the sum is at most four. There are at most 2p lifts in question. This proves (1).

# 2. A section and its forced valuations

Now assume the action of G on ordered pairs has just the three orbits of equal, inverse, and other pairs. Let P in \(\mathcal O_K[Y]\) be a nonzero polynomial of degree D ≥ 1. Define

$$
r_l=\operatorname{ord}_{a_l}P,\quad \bar r=d^{-1}\sum_l r_l,\quad
h_\infty=m^{-1}\sum_{g\in G}\log\|gP\|_{\infty,\mathbb T}.
$$

For any distinguished label j, (1) and orbit counting give

$$
\frac1m\sum_g\sum_l r_l b_{g j,g l}
\le\frac{d\bar r}{d-2}+\frac{8p}{d}\max_l r_l.\tag{2}
$$

Indeed the other pairs average at most d divided by d(d−2), and the two exceptional types use (1).

For completeness the maximum multiplicity satisfies

$$
\max_l r_l\ll\sqrt{D h_\infty}+DL/d.\tag{3}
$$

Strip off any initial monomial, leaving a nonzero constant b, with the same circle norm and same indicated multiplicities. Fix a root of multiplicity r > 0. If r ≥ 1000 DL/d, at least half the embeddings carry it to a point z with ||z|−1| ≤ r/(100D), by Markov applied to |log |z||, of mean 2L/d. On the disk of radius R = r/(2D) about z, the embedded polynomial has modulus at most its circle norm times exp(0.51r), by the exterior maximum principle. Divide by the vanishing factor to power r and apply the maximum principle on that disk. A circle arc of angular half-width r/(100D) centered at the argument of z is within distance R/25. There the modulus is at most the circle norm times exp(−2r). Jensen's formula now gives a gap of at least a constant times r²/D between the log circle norm and log |g b|. All the other embeddings have nonnegative gap. The average of log |g b| is nonnegative by integrality, proving (3). For smaller r the second term already suffices.

Thus the exceptional term of (2) tends to zero for D bounded by d times a fixed power of log d, with p and h∞ at most fixed powers of log d. This uses L bounded. The b entries record an allocation of the first unit of guaranteed valuation. Larger valuations require separate accounting.

# 3. Full root-factor contributions

Write a for any root of F. Define three rational integral polynomials

$$
U_0(X)=\prod_g(gP)(X),\qquad
U_+(X)=\prod_g(gP)(g(a_j)X),\qquad
U_-(X)=\prod_g(gP)(g(a_{j^*})X).
$$

They are Galois invariant with algebraic integer coefficients, of degrees at most mD. Their log circle norms divided by m are at most h∞ for the first and h∞+DL/d for the others by the exterior degree bound. The first contains F to power m times the mean multiplicity. The others contain X−1 to powers mrⱼ and mr at the inverse label respectively.

Use b₀ = p, b₊ = p−1 and b₋ = p+1. Let Fₙ be the minimal polynomial of aⁿ, of degree d for every positive n by the unique expanding conjugate. Let eᵤ,ₚ be the multiplicity of F with index bᵤ in Uᵤ. Define

$$
A_{u,p}=\frac1{dm}\log\left|
\operatorname{Norm}_{\mathbb Q(a)/\mathbb Q} U_u^{[e_{u,p}]}(a^{b_u})\right|,\qquad
C_p=\frac1m\sum_{g,l}r_l\log|g(a_j^p-a_l)|.
$$

The derivatives are Hasse derivatives. Then

$$
C_p\le\frac d{d-2}A_{0,p}+A_{+,p}+A_{-,p}.\tag{4}
$$

**Proof.** The products of the differences over each of the three ordered pair orbits are nonzero rational integers by Galois invariance. The logarithms of their absolute values are nonnegative. Thus the total log for the third orbit is at most the log absolute resultant of F and Fₚ. The third orbit contributes at most the latter times the mean multiplicity times 1/(d−2) to Cₚ, by counting orbit sizes. The equal and inverse terms contribute respectively rⱼ/d times log absolute norm of aᵖ⁻¹−1 and the inverse multiplicity divided by d times log absolute norm of aᵖ⁺¹−1, since a is a unit.

For the scalar tests, first divide Uᵤ by its full factor with index bᵤ. The indicated factors F in U₀ and X−1 in U₊ and U₋ survive. Evaluating the Hasse derivative contributes in addition the corresponding nonzero derivative of the removed factor's base polynomial raised to its multiplicity. Every remaining norm is a nonzero integer. The three retained factors therefore give exactly the required lower estimates for the right side of (4).

For a set of s primes the sum of eᵤ,ₚ is at most mD/d for each fixed u, since the factors are distinct. In a circle-norm upper estimate the average additional derivative cost after division by m is at most

$$
\frac1{ms}\sum_p\log\binom{mD}{e_{u,p}}\le\frac D{ds}\log(e d s).
$$

This follows by concavity of x log(e mD/x), extended by zero. For D of order at most d H/h and s of order H²/h² this is O(h) with H = log d and h = log H.

**Scope.** The three tests bound the contributions of the specified linear factors. They do not account for all possible cancellations in the section after those factors are removed. The full estimate requires the three pair orbits, while (1) and (3) do not. The partial-diagonal assignment supplied these proofs.
