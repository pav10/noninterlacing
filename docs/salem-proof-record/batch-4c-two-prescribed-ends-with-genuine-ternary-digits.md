# Salem campaign · Batch 4c · Two prescribed ends with genuine ternary digits

**Two-sided comparison and a ternary consequence.** The conclusion concerns exact multiples, with bounded digits even at positions far from the prescribed ends. It does not depend on the critical pressure theorem cited in 4a. We use A and F꜀ from [the one-sided edge formula, Sections 1 and 6](batch-4b-exact-edge-law-for-salem-relations.md), including the proof of strict positivity there.

# 1. Statement

Let λ be a Salem number of degree d, L = log λ → 0, and let d log(6N) = o(NL). Fix c > 1, T > 0 and a positive integer R. For every sufficiently large N one can prescribe the first and last ⌊T/L⌋ digits of a ternary polynomial of length N, arbitrarily with at most R nonzeros in these two blocks. Then there are at least

$$
\exp\big((c+o(1))NL\log(1/L)\big)
$$

distinct such polynomials, each divisible by the minimal polynomial of λ and each having (c+o(1))NL nonzero digits. Prescribing nonzero outermost digits fixes both the degree and the constant term. The leading log count is sharp at this weight by the binomial bound. If a single exact relation may be assembled out of two shorter returns, no exception in the length is needed. A stronger probability comparison below is asserted only for a proportion tending to one of the lengths in [N,2N].

Use independent ternary digits D with probability p/2 for each sign, p = cL, and probability 1−p for zero. Let Yₙ = Σ from j = 1 to n of Dⱼ λ⁻ʲ and write Zₙ = Pr(Yₙ = 0), fₙ(w) = Pr(Yₙ = w)/Zₙ. These definitions refer to the ternary law throughout this proof. For n in [N,2N] outside o(N) exceptions,

$$
f_n\left(\sum_i\epsilon_i\lambda^{k_i}+\sum_j\eta_j\lambda^{-n-1-l_j}\right)=F_c\left(\sum_i\epsilon_i\lambda^{k_i}\right)F_c\left(\sum_j\eta_j\lambda^{l_j}\right)+o(1).\tag{1}
$$

Here the signs are ±1 and the total number of terms is at most R, with exponents kᵢ,lⱼ between 0 and T/L. Even repeats are allowed in (1). The exceptions and the error may be chosen uniformly over all these data.

# 2. A comparison with arbitrary phase offsets

Let aᵢ be vectors in a real Euclidean space, bᵢ nonnegative weights, and θᵢ arbitrary angles. Under the probability density proportional to

$$
\exp\left(-\delta |x|^2+\sum_i b_i\cos(\langle a_i,x\rangle+\theta_i)\right),\qquad \delta>0,
$$

the mean of cos(⟨w,x⟩+β) is at most the mean for all angles θᵢ and β set to zero.

Take independent copies from the unshifted and shifted densities and put their arguments equal to u+v and u−v. The difference of the two test cosines is

$$
-2\sin(\langle w,u\rangle+\beta/2)\sin(\langle w,v\rangle-\beta/2).
$$

The sum of each pair of interaction terms is 2bᵢ times cos(⟨aᵢ,u⟩+θᵢ/2) cos(⟨aᵢ,v⟩−θᵢ/2). The Gaussian separates. Expand each interaction exponential in its Taylor series. In each term the v integral is the negative of the u integral by v ↦ −v, and the leading minus sign gives a nonnegative square. Absolute convergence follows from the Gaussian bound for a finite sum of interactions. This proves the comparison.

# 3. Uniform upper estimate for the actual ternary product

On the Haar character torus of Γ = ℤ[λ], use the unnormalized positive weight

$$
G_n(\chi)=\prod_{j=1}^n g(\arg\chi(\lambda^{-j})),\qquad g(z)=1-p+p\cos z .
$$

Its integral is Zₙ and the normalized cosine mean at w is fₙ(w). Let σ be the automorphism λ ↦ λ⁻¹ of the Salem field, and define the real two-coordinate map

$$
B_n(v)=(v,\lambda^{-n-1}\sigma(v)),\qquad a_j=B_n(\lambda^{-j})=(\lambda^{-j},\lambda^{-(n+1-j)}).
$$

By invariance, multiplying χ by the character v ↦ exp(i⟨Bₙ(v),x⟩) for any x in the plane leaves both unnormalized integrals unchanged. Average these translated integrals over a Gaussian exp(−δ|x|²). The ratio is a positive weighted average over χ of the ratios of the inner integrals over x, with θⱼ = arg χ(λ⁻ʲ), β = arg χ(w).

For fixed δ > 0 we may replace each shifted g factor by a cosine exponential of weight p in these inner ratios, with total error o(1) uniform in every angle, n and w. Indeed divide each product by its value at x = 0. The derivative of log g(z)−p cos z is O(p²) uniformly, so the difference of the two normalized log products is at most

$$
C p^2 |x|\sum_j |a_j|\le C' p^2 |x|/L=O_c(L|x|).
$$

Both normalized log products have absolute value O꜀(|x|). The Gaussian now bounds the integrated difference by o(1) and the denominators are bounded below by the integral over the unit ball with the lower envelope. This step avoids any loss proportional to nL².

Section 2 bounds each resulting ratio by the zero-offset one. When nL → ∞ the latter normalized Gaussian density converges in L¹, at fixed δ, to the normalization of

$$
\exp\left(-\delta |x|^2-c A(x_1)-c A(x_2)\right).
$$

Indeed the two coordinates individually give Riemann sums as in 4b. The absolute error in separating the cosines at fixed x is at most p n exp(−(n+1)L)|x₁x₂|, by the mixed second derivative bound. Letting δ decrease to zero after this comparison, L¹ convergence again applies by c > 1.

Consequently, uniformly in w, for every sequence with nL → ∞,

$$
f_n(w)\le F_c(w)F_c(\lambda^{-n-1}\sigma(w))+o(1).\tag{2}
$$

# 4. Average equality in the upper estimate

Fix s > T+2 and m = ⌊s/L⌋. Let W be the sum of two independent random blocks as on the left side of (1), with independent ternary digits on all m positions at either end. By symmetry and translation,

$$
\mathbb E_W f_n(W)=Z_{n+2m}/Z_n .
$$

In the right side of (2) the opposite block contributes o(1) to each real coordinate in mean absolute value, since its expected number of marks is mp = O(1) and its powers have modulus at most exp(−nL). For the main block its expected F꜀ value tends to exp(−s). Indeed the integral for that expectation has the weight exp(−cA(x)) multiplied by

$$
\prod_{k=0}^{m-1}g(e^{kL}x)\ \longrightarrow\ \exp[-c(A(e^s x)-A(x))].
$$

This follows by the Riemann sum and mp² = o(1). Use dominated convergence and change variables. Independence gives exp(−2s) for the limit of the product. Thus if Aₙ = −log Zₙ,

$$
A_{n+2m}-A_n\ge 2s-o(1)\qquad(nL\to\infty).\tag{3}
$$

Also Aₙ increases because g is between zero and one. Iterating (3) from lengths of order √(N/L) proves Aₙ ≥ nL−o(NL) uniformly for N ≤ n ≤ 3N. Indeed the starting length is o(N) and its product with L tends to infinity, so the error bound on each step is uniform. There are O(NL) steps. For the other direction the ternary digit is a difference of two independent Bernoulli variables of parameter q satisfying 2q(1−q) = p. The norm packing argument in Section 2 of 4b and Cauchy–Schwarz give Aₙ ≤ nL+O(d log(6n)).

Average Aₙ₊₂ₘ−Aₙ for N ≤ n ≤ 2N. Telescoping and monotonicity bound this average above by

$$
\frac{2m}{N+1}(A_{2N+2m}-A_N)=2s+o(1).
$$

Together with the uniform lower bound (3), this gives Aₙ₊₂ₘ−Aₙ = 2s+o(1) outside o(N) lengths, by taking a slowly shrinking error threshold. For those lengths (2) and equality to leading order in expectation give

$$
\mathbb E_W\left|f_n(W)-F_c(W)F_c(\lambda^{-n-1}\sigma(W))\right|=o(1).\tag{4}
$$

# 5. All prescribed tuples and all lengths for existence

Condition (4) on any fixed numbers of marks on the two sides and any fixed ordered signs, using a random ordering of the selected positions. This has probability bounded below because mp → cs. The positions on each side are uniform without replacement. Replacing them by independent uniform positions changes expectations of bounded tests by o(1) since the number of marks is fixed. Each opposite-block leakage is uniformly o(1) here. This proves (1) on average over tuples of positions, also inside any product of subintervals each occupying a fixed positive fraction of its block.

For completeness the passage to prescribed sites works as follows. Under the normalized weight Gₙ the square of the L² distance of the characters at positions i,j on one side is 2(1−fₙ(vᵢ−vⱼ)), where vᵢ denotes the corresponding power. Translating both positions one step changes the mean by O(p), as the Haar substitution by the unit replaces just one factor at an end of the product with one at the other. The ratio of the two weights is between 1−2p and its reciprocal. This holds in either direction.

If L|i−j| → 0 on that side, shift both forward in their block by the same uniform a between 0 and ⌊δ/L⌋. Compare their phases through the intermediate position i+b with b independent in that range. The two mean squared distances to the intermediate phase tend in upper limit to at most twice the supremum of 1−F꜀(x) for |x| ≤ Cₛδ by the average formula for two opposite signs. The triangle inequality and shift cost O(δ) for the squared distances show that the original distance tends to zero as δ decreases. This works for positions through (T+1)/L on both sides. Finally perturb every prescribed position independently in such a short interval. The error in the character product is bounded in mean by the sum of those distances, by telescoping. The real arguments vary by Oₛ(Rδ). First apply the average formula at fixed δ and then use continuity and the distance conclusion as δ decreases. This proves (1) for every tuple, including repeats.

For the specified total length N put m₀ = ⌊T/L⌋ and let n₁+n₂ = N−2m₀. Choose both nᵢ good lengths in [⌊N/3⌋,2⌊N/3⌋]. This is possible since the two admissible intervals under reflection overlap in length comparable with N and the excluded sets each have size o(N), by applying the theorem at starting scale ⌊N/3⌋. For the left piece use one prescribed outer block and n₁ free sites. For the right piece use the other prescribed block and n₂ free sites. In either orientation a shift of the exponent interval converts divisibility into cancellation of the corresponding block reading by Y for that free length. By (1) and strict positivity on compact sets the probability for the free digits of each piece is at least a constant times Z for its free length. Each piece vanishes separately. Concatenate them. This guarantees at least exp(−NL−o(NL)) probability over the free sites of the required whole-word event.

To check the number of occupied sites, let K be the number of nonzeros on the free sites and E the event that the two pieces separately vanish. For fixed small real v put pᵥ = peᵛ/(1−p+peᵛ). Under this modified law the mean density parameter tends after division by L to ceᵛ > 1. The proof of (3) and its iteration apply unchanged for a convergent sequence of these parameters, by the same Riemann sums and fixed limiting c. For either piece any target probability is at most its zero atom by positivity of the Fourier product. Hence

$$
\mathbb E_p[1_E e^{vK}]=(1-p+pe^v)^{n_1+n_2}\Pr_{p_v}(E)\le\exp\{[c(e^v-1)-1+o(1)]NL\}.
$$

Apply exponential Markov with small positive and negative v to see that on E all but a vanishing fraction of its probability has K/(NL) between c−δ and c+δ for every fixed δ > 0. Take δ slowly to zero. Each such completion has probability at most (p/2)ᴷ. The lower probability bound on E yields the claimed count and weight, since the prescribed sites add at most R nonzeros. Multiplying by the appropriate power of λ to clear negative exponents gives ordinary polynomials of length N, and vanishing implies divisibility by the minimal polynomial.

**Scope.** The product limit (1) is for almost all lengths. The last construction for each length uses two pieces, hence does not assert an indecomposable relation of that length. It allows arbitrary prescribed initial and final zero gaps of fixed size on the 1/L scale. It does not impose global separation of all nonzero digits. No asymptotic improvement in the measure follows here.
