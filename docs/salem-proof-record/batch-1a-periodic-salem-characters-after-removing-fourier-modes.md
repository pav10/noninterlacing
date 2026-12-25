# Salem campaign · Batch 1a · Periodic Salem characters after removing Fourier modes

**Proved obstruction.** A nonconstant periodic Salem character must pay logarithmic action even after subtracting a real Fourier polynomial of controlled size. Its coefficients may depend on the character. The proof uses an auxiliary Gaussian variable for each sine and cosine, so subtraction happens on the circle, before measuring the error. This matters when the proposed correction crosses many integers.

**Status of the two targets.** This is a restriction on a construction. It neither proves Lehmer minimality among Salem numbers nor improves the unrestricted asymptotic lower bound. No existence of a sequence tending to one is assumed as a fact.

# Theorem A. Removing Fourier modes

Let F be a Salem minimal polynomial of degree d, with real roots λ > 1 and ρ = 1/λ, and all other roots of modulus one. Put L = log λ. Along any sequence with L tending to zero, take a prime N and a nonconstant y in (ℝ/ℤ)ᴺ with F(S)y = 0, where (Sy)ⱼ = yⱼ₊₁ cyclically. The entries are in turns. For a real vector P write

$$
\widehat P(k)=\sum_{j=0}^{N-1}P_j e^{-2\pi i jk/N},\quad I=\{k:\widehat P(k)\ne0\},\quad r=|I|.
$$

Define the cost B and the error parameter E by

$$
B=\sum_{k\in I}\log\left(2+\sqrt{\frac{rL}{N}}\,|\widehat P(k)|\right),\qquad E=L+\frac{d\log(6N)+B}{NL}.
$$

The empty sum is zero. If E tends to zero, then uniformly in y and P,

$$
\boxed{\quad 6L\,\Delta(y-P)\ \ge\ \log(1/E)-O(1),\qquad \Delta(x)=\sum_{j=0}^{N-1}(1-\cos(2\pi x_j)).\quad}
$$

All logarithms are natural. The constant is absolute. For P = 0 a sharper leading coefficient is already available in [The nuclear norm of phase translates at critical pressure, equation (7)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-nuclear-norm-of-phase-translates-at-critical-pressure.md). The point of this version is the subtraction of modes that need not themselves be characters.

**Two consequences.** Parseval and concavity give

$$
 B\le r\log(2+\sqrt L\,\|P\|_2).
$$

Indeed the average of the squared quantities inside the logarithms after subtracting 2 is L times the squared norm of P. Apply concavity of the square root and of the logarithm. In particular if d log(6N) ≤ NL², r = O(d) and the norm of P is bounded by a fixed power of N, the right side of the theorem is log(1/L) − O(1).

For any real lift v of y of polynomially bounded norm, choose P by retaining any conjugation-invariant set of O(d) Fourier coefficients of v. The complementary coefficients satisfy

$$
\frac1N\sum_{k\ {\rm omitted}}|\widehat v(k)|^2=\|v-P\|_2^2\ge\frac{\log(1/L)-O(1)}{12\pi^2L}.
$$

Here we used 1 − cos(2πx) ≤ 2π²x². The theorem itself also covers a new reduction modulo one after subtracting P.

# Proof

## Lemma A1. A signed return estimate at the real root

For all sufficiently small L > 0, λ = exp L, and N ≥ 1, set

$$
Z_N(a)=\sum_{\epsilon\in\{0,\pm1\}^N:\ \sum_j\epsilon_j\lambda^j=0}a^{\#\{j:\epsilon_j\ne0\}}.
$$

Then log Z_N(L) is at most NL + O(NL² + log(N+1)). This is the special parameter needed from [The critical pressure at one real expanding conjugate](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-critical-pressure-at-one-real-expanding-conjugate.md). Here is an elementary density proof.

Let W be the sum of U₁⋯Uⱼ over j ≥ 1 for independent uniforms on (0,1). Its mean is one, so the sum converges almost surely. The identity in law W = U(1+W′), with independent copies on the right, gives the bounded decreasing density on the positive half-line

$$
g(x)=\mathbb E\left[\frac{\mathbf 1_{\{0\le x\le1+W\}}}{1+W}\right].
$$

The difference of two independent copies has even continuous density f(x) = ∫₀^∞ g(v)g(v+|x|) dv, decreasing for x ≥ 0. Continuity follows from translation in L², since g is bounded and integrable. We have f(0) finite and f(1) positive, as W exceeds 1 with positive probability by taking its first two uniforms close to one.

For the two leading uniforms, their maximum A has density 2a on (0,1). Which one is larger is a fair sign σ, and the ratio of the smaller to the larger is uniform, all independent by the change of variables from the two uniforms. The difference therefore has law A(X′+σ), where X′ has density f independently. Indeed the smaller summand after factoring out A has the law of W, and the larger has the law of 1+W. Conditioning and writing a = exp(−s) gives

$$
f(x)=\int_0^\infty e^{-s}\big(f(e^s x+1)+f(e^s x-1)\big)\,ds.
$$

Let K act on functions by the sum of the same expression at s = hL over integers h ≥ 1, without a mesh factor. Then Kf ≤ (1/L + C)f. By symmetry take x ≥ 0. For x ≥ 1 both summands are decreasing in s. For x < 1 only the term with −1 can rise, with total positive variation at most f(0) because the unweighted term has one peak and the weight decreases from one. The error of a right sum times L above its integral is at most L times that positive variation. Use f(x) ≥ f(1) for x < 1.

Read occupied positions in decreasing order starting at position N. The successive positive gaps h advance the state from x to exp(hL)x ± 1, starting at zero. A return ends at zero with sum of gaps at most N. Its term in Kᵏf(0) is at least exp(−NL) f(0) for k occupied sites. Relaxing to all positive gaps and iterating the operator bound gives

$$
Z_N(L)\le e^{NL}\sum_{k=0}^N(1+CL)^k.
$$

This proves the claim.

## Lemma A2. A Gaussian extension which realizes every profile shift

For r > 0 write ξⱼₖ = 2πjk/N + arg P̂(k). In a two-coordinate plane for each k in I, define the j-th feature vector vⱼ and the b-th translation cᵦ by

$$
v_{j,k}=\frac{2\pi\sqrt r}{N}|\widehat P(k)|(\cos\xi_{jk},\sin\xi_{jk}),\qquad c_{b,k}=-\frac1{\sqrt r}(\cos(2\pi bk/N),\sin(2\pi bk/N)).
$$

Thus the squared norm of cᵦ is one and ⟨vⱼ,cᵦ⟩ = −2πPⱼ₋ᵦ by the real part of Fourier inversion. If r = 0 use the zero-dimensional space.

Let χ be a Haar random character of the additive group ℤ[λ], and G an independent standard Gaussian in this auxiliary space. Define

$$
X_j=\chi(\lambda^j)e^{i\langle v_j,G\rangle},\qquad H(t)=\log\mathbb E\exp\left(t\sum_{j=0}^{N-1}\Re X_j\right).
$$

For the law tilted by the exponential in H at t = 3L, write mⱼ for the mean of Xⱼ. They are real by inversion symmetry. Then

$$
\delta=1-\frac1N\sum_jm_j=1-\frac{H'(3L)}N\ll E.
$$

**Upper bound at 2L.** For |t| ≤ 1/2, replacing exp(t Re Xⱼ) by 1+t Re Xⱼ costs O(t²) in the logarithm per factor, uniformly. Expand the product. Haar integration keeps just the signed returns of Lemma A1. Gaussian integration multiplies each surviving coefficient by a number in [0,1]. Consequently

$$
H(2L)\le NL+O(NL^2+\log(N+1)).
$$

**Lower bound at 3L.** Choose independent bit vectors D,D′ with independent entries of probability p of being one, where p(1−p) = 3L/(2(1+3L)). The distribution of Dⱼ−D′ⱼ has masses 1/(1+3L) at zero and (3L/2)/(1+3L) at each sign. Set A(D) = Σ Dⱼλʲ and V(D) = Σ Dⱼvⱼ. The expanded product has expectation

$$
(1+3L)^N\mathbb E\left[\mathbf 1_{\{A(D)=A(D')\}}\exp\left(-\tfrac12\|V(D)-V(D')\|_2^2\right)\right].
$$

The number of possible A(D) is at most (6N)ᵈ exp(NL). In the embeddings the bounds are N except at λ, where the bound is N exp(NL). Divide the real coordinates and the real and imaginary parts of one coordinate from each complex pair into intervals of width 1/2. Two readings in one box would have difference of modulus less than one at every embedding, impossible for a nonzero algebraic integer by its norm.

Use the discrete label consisting of A(D) and the componentwise floor of V(D). Its Shannon entropy is at most d log(6N) + NL + O(B). To see this, each coordinate in the k-th plane has standard deviation at most C√(rL/N)|P̂(k)|, by independence and the variance p(1−p). For a real variable T of standard deviation s, the entropy of its floor is at most C + log(1+s). Indeed compare its probabilities to the law on integers proportional to exp(−|m−𝔼T|/(1+s)). The normalizer is O(1+s) by a geometric series and the expected exponent in absolute value is at most one by Cauchy–Schwarz. Nonnegativity of relative entropy gives the bound. Sum it over coordinates, using r log 2 ≤ B.

The probability of label collision is at least the exponential of minus the label entropy, by Jensen applied to the probability of the sampled label. On collision the squared distance between the V vectors is at most 2r. The Gaussian factor is therefore at least exp(−r). Since log(1+3L) = 3L + O(L²), we get

$$
H(3L)\ge 2NL-O\big(NL^2+d\log(6N)+B\big).
$$

Convexity bounds H′(3L) below by the secant slope from 2L to 3L. This gives δ ≪ E.

## Lemma A3. Translation bound for the residual

Put uⱼ = exp(2πi(yⱼ−Pⱼ))−1 and let U be the circulant matrix with entries uⱼ₋ᵦ in row b, column j. The residual action is denoted by Δ. Then

$$
(1-\delta)\frac1N\sum_k|\widehat u(k)|\le\sqrt{2\delta\left(\exp(1+6L\Delta)-1\right)}.
$$

For each b the prescription ψᵦ(λʲ) = exp(2πi yⱼ₋ᵦ) defines a character on ℤ[λ]. Indeed the kernel of evaluation on ℤ[X] is the ideal (F) by monic division, and the prescribed phases kill each shift of F. Translate the tilted law of Lemma A2 by (ψᵦ,cᵦ), multiplying the character and adding to the Gaussian. This multiplies Xⱼ by 1+uⱼ₋ᵦ. If Rᵦ is the new density relative to the old, then its mean is one and

$$
\mathbb E_t R_b^2\le\exp(\|c_b\|^2+2t\Delta),\qquad t=3L.
$$

For the Gaussian density γ the quotient γ(g−c)²/γ(g) is exp(‖c‖²)γ(g−2c). For each cosine in the tilt use

$$
2\cos(x-a)-\cos x=\cos(x-2a)+2(1-\cos a)\cos(x-a)\le\cos(x-2a)+2(1-\cos a).
$$

The remaining integral is the original normalizer translated twice, which proves the bound. Now

$$
U\operatorname{diag}(m_j)=\mathbb E_t[(R-\mathbf 1)(X-\mathbf 1)^{\mathsf T}].
$$

For a rank-one matrix the sum of singular values is the product of Euclidean norms. Taking that norm and applying the triangle inequality and Cauchy–Schwarz gives an upper bound N√(2δ(exp(1+6LΔ)−1)), because Σ 𝔼ₜ|Xⱼ−1|² = 2Nδ. Average simultaneous cyclic permutations of rows and columns. This replaces the diagonal by (1−δ) times the identity, with no increase of the norm. The circulant singular values are the Fourier moduli of u, proving the claim.

## Lemma A4. The residual still has a large Fourier norm

Use the normalized Fourier norm 𝒜(w) = N⁻¹ Σ |ŵ(k)|. Suppose Δ ≤ log(1/E)/L, since otherwise the theorem holds. Let Rⱼ in [−1/2,1/2) represent yⱼ−Pⱼ and let Y = P+R. The point of this choice is that Y is a genuine lift of y even when subtracting P changes the integer parts. We have

$$
\|R\|_2^2\le\Delta/8\le\log(1/L)/(8L).
$$

The first inequality is the chord bound for the sine on [0,π/2]. The integer vector z = F(S)Y is nonconstant, since F(S) is invertible over the reals and sends the constant line to itself. For prime N a nonconstant integer vector has nonzero Fourier transform at every nontrivial frequency. Indeed vanishing would make its degree below N polynomial divisible by 1+X+⋯+Xᴺ⁻¹. The product at those frequencies is a nonzero integer norm. With ζ = exp(2πi/N), the product formula for F gives

$$
\prod_{k=1}^{N-1}|F(\zeta^k)|=\frac{\prod_{F(\alpha)=0}|1-\alpha^N|}{|F(1)|}\le 2^{d-2}e^{NL}.
$$

Here the two real factors together have product λᴺ(1−λ⁻ᴺ)². Hence the sum of log |Ŷ(k)| over the nontrivial frequencies is at least −NL − d log 2.

Deleting the modes in I loses at most o(N) from this sum. For r > 0, use 1+|Ŷ| ≤ (1+|P̂|)(1+|R̂|), then Parseval and concavity as before, to bound the loss by

$$
B+r\log^+\sqrt{\frac{N}{rL}}+r\log\left(1+\sqrt{\frac Nr}\|R\|_2\right).
$$

For the first two terms use 1+x ≤ max(1,1/a)(2+ax) with a = √(rL/N). For r = 0 the loss is zero. To verify the little-oh estimate, put x = r/N. We have x ≤ EL/log 2 and B/N ≤ EL. After division by N the remaining terms are O(x(1+log(1/x)+log(1/L))), which tends to zero. Also d/N tends to zero.

There are N−o(N) nontrivial frequencies outside I. On them Ŷ = R̂, so the arithmetic–geometric mean inequality gives 𝒜(R) ≥ 1−o(1). Since 𝒜 is submultiplicative for pointwise products and bounds the largest entry, 𝒜(u) < 1 would imply

$$
2\pi\mathcal A(R)=\mathcal A(\log(1+u))\le-\log(1-\mathcal A(u)).
$$

The principal logarithm agrees with 2πiR in this case, and the inequality follows by its power series. In particular 𝒜(u) ≥ 1/2 for all sufficiently late inputs. Lemmas A2 and A3 now yield exp(1+6LΔ) ≫ 1/E, proving Theorem A.

# Why the coefficient cost cannot simply be dropped

**Lemma A5.** For any prime N, real combinations of the two vectors cos(2πj/N), sin(2πj/N), reduced modulo one, are dense in the subtorus of vectors whose coordinate sum vanishes modulo one.

The integer characters trivial on the image are precisely those m with Σ mⱼζʲ = 0, hence the constant integer vectors by irreducibility of the prime cyclotomic polynomial. This is the annihilator of the stated subtorus. For completeness, Haar probabilities on the compact closure and on the stated subtorus have equal Fourier coefficients, one on the annihilator and zero elsewhere by translation. Trigonometric polynomials are dense in continuous functions, so the probabilities and their supports agree.

**Explicit example.** Take F = X⁴−X³−X²−X+1 and N = 5. Modulo two it is the irreducible fifth cyclotomic polynomial, since two has order four modulo five. Dividing by X² gives t²−t−3 at t = X+1/X, with roots (1±√13)/2, one above two and one strictly between −2 and 2. Thus F is Salem. The vector (1/2,−1/2,0,0,0) has zero sum and is a nonconstant orbit because F is the all-ones polynomial modulo two. Lemma A5 makes its residual action arbitrarily small with two modes of unrestricted size.

**Relevance at large primes.** With X large and d log(12X) ≤ XL², for 0 < L < 1/2, all but at most d−2 primes N in [X,2X] admit such a nonzero sum-zero orbit. Indeed on the lattice of integral vectors with sum zero, F(S) has absolute determinant the product of |Φ_N(α)| over the roots α of F, by diagonalizing the shift at the nontrivial frequencies. The inverse image of the lattice modulo the lattice itself embeds in the torus, since the integer vectors in the real sum-zero space are precisely this lattice. Its order is the absolute determinant by the index formula.

If the determinant exceeds N, the quotient has more than N elements and at most N of them can be constant. Otherwise the two positive real factors have product at least exp((N−1)L), so some ordinary root α satisfies

$$
|\Phi_N(\alpha)|\le (2X e^{-(X-1)L})^{1/(d-2)}<1/(4X).
$$

The strict inequality follows from XL ≥ 2d log(12X) and X large. A given α cannot do this for two primes p,q in the interval. Choose integers a,b with ap+bq = 1 and |a| ≤ q, |b| ≤ p. Then |1−α| ≤ |a| |1−αᵖ| + |b| |1−αᑫ| < |1−α|, using |1−αᵖ| = |1−α| |Φₚ(α)| and similarly for q. There are d−2 choices for α. The prime number theorem supplies more than d−2 primes in the interval along the contemplated sequence by the displayed size condition. This counting argument is also used in [A periodic character minimum and a weighted prime-cycle Laplacian](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/a-periodic-character-minimum-and-a-weighted-prime-cycle-laplacian.md).

Thus a statement uniform over two modes of completely unrestricted height would fail on every such input with a nonconstant sum-zero orbit. The finite example alone makes no assertion about Salem numbers tending to one.

**Provenance.** The pressure and circulant argument builds on the two linked notes. The separate real-root density proof came from the pressure audit. The low-rank question arose in the distributed-correction test. The Gaussian translation, entropy bound for the added coordinates and removal of the exceptional Fourier modes give the residual theorem here. No priority claim is made.
