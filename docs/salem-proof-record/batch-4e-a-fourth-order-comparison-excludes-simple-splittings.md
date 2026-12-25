# Salem campaign · Batch 4e · A fourth-order comparison excludes simple splittings

**A stronger splitting theorem for arbitrary units.** This proof uses a discrete Gaussian whose error against the ternary law starts at fourth order. It excludes all proper contiguous returns in the ordered nonzero terms and also many noncontiguous ones. The probability bound needs no critical pressure theorem.

# 1. Statement

Let α be a nontorsion algebraic unit of degree d, L = log M(α), tending to zero with

$$
\sqrt L\log d\to0,\qquad \log(1/L)=O(\log\log d).
$$

Both hypotheses hold on any sequence of the order of the Dobrowolski bound. Put N equal to the floor of d times L to the power −5/2. For fixed c > 1, use independent ternary digits, probability p/2 for each sign, p = cL, and probability 1−p at zero. Condition their reading on the first N powers of α to vanish. There are constants κ,δ > 0 such that, except with conditional probability at most exp(−κdL), both assertions hold.

- No nonempty proper consecutive section of the ordered list of nonzero terms has reading zero.

- For every two-coloring of the N positions with at most δ/L runs and each color occupying at least d positions, the two color readings do not both vanish. A run is a maximal consecutive interval of a single color. Zero digits are also assigned colors.

The exceptional probability statement remains true at any integer length N in a fixed positive constant factor of this scale. The choices δ,κ may depend on c and those factors. The second assertion imposes a size condition on the positions of each color. It does not exclude small interlaced vanishing subcollections.

# 2. A submodular comparison

Let Γ = ℤ[α], write θⱼ for the angle at αʲ of a Haar random character of Γ, and write I = [0,N) in integer positions. For a finite set S put

$$
Z(S)=\mathbb E\prod_{j\in S}g(\theta_j),\qquad g(x)=1-p+p\cos x,\qquad A(S)=-\log Z(S).
$$

By orthogonality Z(S) is its return probability. Put a = p/(2(1−p)), and define

$$
h(x)=\frac{\sum_{k\in\mathbb Z}a^{k^2}e^{ikx}}{\sum_{k\in\mathbb Z}a^{k^2}},\qquad Y(S)=\mathbb E\prod_{j\in S}h(\theta_j),\qquad B(S)=-\log Y(S).
$$

The normalized first three terms for k = 0, ±1 give g exactly. The total of the other coefficients before normalization is O(a⁴). Both functions are between 1/2 and 1 for small p. Hence

$$
|A(S)-B(S)|\le C|S|p^4.\tag{1}
$$

The function B is increasing, translation invariant and submodular. Translation uses the unit action. For submodularity, the mean of a cosine under a normalized product of h factors increases on adding another h factor. To check this use two independent characters, expressed as u+v and u−v in additive notation, which preserve product Haar measure. The paired weight at one site, apart from a positive normalization, is

$$
\sum_{r=0,1}\left(\sum_{k\equiv r\bmod 2} a^{k^2/2} e^{ikx}\right)\left(\sum_{l\equiv r\bmod 2} a^{l^2/2} e^{ily}\right),
$$

where x,y are the phases of u,v. Indeed substitute k = i+j, l = i−j in the two Fourier sums for h(x+y)h(x−y). The two series for a fixed parity are the same real function in their respective arguments. The product over sites therefore separates into a sum of identical functions of u and v multiplied together. In half the expectation of the product of two cosine differences, each difference contributes −2 sin w(u) sin w(v). Integration gives a sum of squares. All expansions converge absolutely. Thus every pair of cosines has nonnegative covariance under the tilted product. Since h is a nonnegative linear combination of cosines, adding an h interaction increases the mean of every other h. This is precisely diminishing increments of B, proving the assertion.

For disjoint sets E,G write

$$
\mathcal D(E,G)=B(E)+B(G)-B(E\cup G).
$$

It is nonnegative and increases weakly on enlarging either set while keeping them disjoint, by diminishing increments. For the complementary sets E,G in I the conditional probability of two returns is exactly Z(E)Z(G)/Z(I), so by (1) it is at most

$$
\exp\{-\mathcal D(E,G)+O(Np^4)\}.\tag{2}
$$

Here Np⁴ = O(d L √L) = o(dL). The fourth power is important. An error of order Np² would exceed the scale being tested.

# 3. Long runs and the first sites of the other color

Write Bᵤ for the cost on an interval of length u. Its increments decrease by submodularity and translation invariance. Also

$$
B_u\le uL+O(d\log(6u)+up^4).\tag{3}
$$

For A the bound follows by realizing g as the characteristic function of the difference of two independent Bernoulli digits, each with success probability q satisfying 2q(1−q) = p. The two readings agree with probability at least the reciprocal of their support size. In embedding coordinates this size is at most exp(uL+O(d log(6u))) by the norm argument in [4a, Section 1](batch-4a-exact-returns-and-prescribed-sparse-ternary-multiples.md). Use (1) for B.

Take any coloring as in the theorem and a longest run J, say of color E. Its length q₀ is at least NL/δ, and consequently

$$
B_{q_0+1}-B_{q_0}\le B_{q_0}/q_0\le L+o(L)
$$

by (3), since d log(6N)/(q₀L) = O(√L log d) = o(1). On at least one side of J there are k = ⌊d/2⌋ sites of the other color. Start with J and continue in that direction until the first k such sites, retaining every intervening site of either color. Let E′ and G′ be the two color classes in this shorter interval, with |G′| = k.

Build the shorter interval in this order. The sum of the increments of B for the E′ sites, computed against all preceding sites, is at most B(E′) by diminishing increments. Each of the k increments of the other color is at most L+o(L), since the preceding sites form an interval of length at least q₀. Thus

$$
\mathcal D(E,G)\ge \mathcal D(E',G')\ge B(G')-k(L+o(L)).\tag{4}
$$

The k sites in G′ form r ≤ δ/L intervals each of length at most d. Within any one of these intervals the phases are jointly uniform, because consecutive powers of length at most d are rationally independent. All nonconstant integral Fourier coefficients of that marginal vanish. Hölder across the r intervals yields

$$
e^{-B(G')}\le\left(\int_0^{2\pi}h(x)^r\,\frac{dx}{2\pi}\right)^{k/r}.
$$

For rp sufficiently small, the negative log of the integral is rp+O((rp)²+rp⁴). Indeed log h(x) = −p(1−cos x)+O(p²) uniformly by the pointwise Fourier-tail bound preceding (1), and Taylor expansion and integration give the claim, with the O(rp²) error absorbed by O((rp)²). Fix δ small enough depending on c that this gives B(G′) ≥ (1+γ)kL for some fixed γ > 0. By (4), the exponent saved is at least γkL/2 for all sufficiently large d, uniformly in the coloring.

# 4. Union over colorings and arbitrary intervals

There are at most twice the sum of the binomial coefficients of order N−1 through index ⌊δ/L⌋ possible colorings, by choosing changes of color. Their log count is O((log N)/L) = o(dL) since log(1/L) = O(log log d). Equation (2) and the union bound prove the second assertion.

For the first assertion take the full interval I₀ from the first to last term of a nonempty proper vanishing section of the ordered nonzero terms. By minimality of d it has length at least d. If its complement has length at least d, color the interval one color and the complement the other. There are at most three runs, covered by the second assertion.

Otherwise the prefix and suffix outside I₀ have total length less than d, and they have a nontrivial return together. Write their polynomial as U(X)+XᵃV(X), where a is the start of the suffix. If either polynomial is zero, the other could not vanish by its degree. If both are nonzero then V(α) is a nonzero algebraic integer. For each conjugate z of modulus above one the return gives

$$
|V(z)|=|z|^{-a}|U(z)|\le N |z|^{-|I_0|}.
$$

For all other conjugates the bound is N. The absolute norm is at most exp(d log N−|I₀|L) < 1 since |I₀| > N−d. This contradiction proves the assertion. Equivalently, the path of cumulative sums at the ordered nonzero digits has no repeated value except the required final return.

# 5. Nontriviality and density

For nontriviality the empty word alone has conditional probability at most

$$
\frac{(1-p)^N}{Z(I)}\le \exp\{-(c-1)NL+O(d\log(6N))\}
$$

by the packing bound. In particular these words exist. More precisely, for arbitrary units use the critical estimate cited in 4a to get −log Z(I) = NL+o(NL). Indeed log g ≤ −p(1−cos θ), and decreasing p to L bounds the integral above by exp(−NL) times the integral of exp(L Σⱼ cos θⱼ). The latter has log o(NL) by the cited critical pressure bound. Its finite-length upper bound follows from superadditivity of log integrals, since the nonnegative Fourier coefficients retain at least all terms with separate returns on two consecutive intervals. The packing bound gives the other direction. The same applies to the probability peᵛ/(1−p+peᵛ) for small fixed v of either sign. Applying exponential Markov exactly as in Section 5 of [4d](batch-4d-sparse-ternary-multiples-without-a-returning-proper-prefix.md) gives (c+o(1))NL nonzeros with conditional probability tending to one and at least exp((c+o(1))NL log(1/L)) such words. For Salem numbers the same final assertion follows directly from 4c without an external pressure input.

**Limit.** Neither this comparison nor the path conclusion rules out general interlacing of supports. A decomposition may change color more than δ/L times or may use only a few isolated positions of one color. This argument supplies no bound forcing a vanishing interval or one of the tested colorings. It therefore falls short of a lower bound beyond Dobrowolski.
