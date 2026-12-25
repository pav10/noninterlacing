# Salem campaign · 11b · Integral multiples down to multiplicity one

**Result.** A single copy of an irreducible polynomial at the hypothetical Dobrowolski scale already forces a large Euclidean coefficient norm in every short integral multiple. This extends the lower bound in the [earlier real and integral separation](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md), where the multiplicity in the Euclidean lower bound was at least log d / log log d.

# 1. Statements

All logarithms are natural. Let F be monic irreducible integral of degree d with nonzero roots αᵢ. Assume

$$
H=\log d,\quad h=\log H,\quad T=H/h,\qquad
c_0T^{-3}\le L=\log M(F)\le C_0T^{-3}
$$

along a sequence d → ∞ for fixed positive constants. Write Fₚ for the polynomial with roots αᵢᵖ. Assume these roots are distinct for the primes in use, so Fₚ is irreducible. It suffices to have distinctness for all primes p ≤ H²/h. This holds for Salem numbers because an equality could be transported to the unique conjugate of modulus greater than one. For nontorsion algebraic integers the lower scale bound is classical, as in [Voutier](https://arxiv.org/abs/1211.3110). The theorem takes both bounds as hypotheses.

Let Q be a nonzero polynomial of degree D over the integers of any number field. Use E for the uniform average over embeddings into the complex numbers. Put

$$
r=\frac1d\,\mathbb E_\sigma\sum_{i=1}^d\operatorname{ord}_{\alpha_i}(\sigma Q),\qquad
\mathcal H_2(Q)=\mathbb E_\sigma\log\|\sigma Q\|_2,
$$

with Euclidean coefficient norm. For a rational integral polynomial, r is the multiplicity of F.

**Theorem.** Fix A > 0. If r > 0 and D ≤ A d r T, then uniformly in Q and its coefficient field,

$$
\mathcal H_2(Q)\gg_{A,c_0,C_0} r h.\tag{1}
$$

If Q is rational integral and 1 ≤ r = o(T), then under the same degree bound,

$$
\log\|Q\|_2\ \ge\ (2-o(1))r h.\tag{2}
$$

More generally for rational integral Q, fixed 0 ≤ δ < 1/2, and F dividing Q,

$$
D\le A d T^{1+\delta}\quad\Longrightarrow\quad
\log\|Q\|_2\ \ge\ (2-2\delta-o(1))h.\tag{3}
$$

In particular, a polynomial with coefficients in {0,1,−1} divisible by F up to degree A d T needs at least H to the power 4−o(1) nonzero coefficients.

# 2. A sampling lemma with small neighborhoods

Let β₁,…,βₙ be all the roots of a squarefree monic integral polynomial with nonzero constant term, and put V = Σ log⁺|βᵢ|. For any nonzero complex polynomial P of degree at most D and any real R ≥ 2,

$$
\frac1n\sum_i\log\left(
\frac{\max_{|u-\beta_i|\le 1/R}|P(u)|}{\max(1,|\beta_i|)^D}\right)
\le\log\|P\|_2+O(1+D/R)+\frac12\log\left(1+\frac{R(\log(2n)+V)}{n}\right).\tag{4}
$$

All constants in this lemma are absolute.

**Proof.** Fold a complex number into the closed disk by keeping it inside and replacing it by its inverse conjugate outside. Let zᵢ be the folded βᵢ. Direct comparison in the three cases of two inner, two outer, or mixed radii gives

$$
|1-z_i\bar z_j|\ge\frac{|\beta_i-\beta_j|}{\max(1,|\beta_i|)\max(1,|\beta_j|)}.
$$

Indeed for two inner points the left side squared minus the right side squared equals the product of the two factors one minus squared radius, the outer case reduces to the inner one, and the mixed case gives equality. With a = exp(−1/n) and Sₖ = Σ zᵢᵏ,

$$
\sum_{k\ge1}a^k|S_k|^2/k=-\sum_{i,j}\log|1-a z_i\bar z_j|
\ll n(\log(2n)+V).
$$

Here the diagonal contributes at most n log(2n). Off the diagonal use the preceding inequality, the nonzero integral discriminant and the elementary bound |1−aw| ≥ √a |1−w| for |w| ≤ 1. The latter costs at most n/2 in total.

Use probability measure on the circle and write Pᵥ for the Poisson kernel with pole v in the disk. With ρ = exp(4/R), set w₀ = n⁻¹ Σ P over the poles zᵢ/ρ. Then

$$
\int w_0^2=1+\frac{2}{n^2}\sum_{k\ge1}\rho^{-2k}|S_k|^2
\ll 1+R(\log(2n)+V)/n.\tag{5}
$$

For R ≤ n use the previous sum and the bound k ρ⁻²ᵏ/aᵏ = O(R). For R > n expand the integral as an average over pairs of the Poisson kernels at 1 with pole exp(−8/R) zᵢ times the conjugate of zⱼ. Each kernel is at most O(R/n) times its value for R = n. Indeed, with s = exp(−8/R)|zᵢzⱼ| and t = exp(−8/n)|zᵢzⱼ| the ratio at any angle is largest at angle zero, where it is at most 2(1−t)/(1−s) = O(R/n). This proves (5).

Choose a maximizer uᵢ in each disk and let vᵢ be its fold. Folding is 1-Lipschitz. This is immediate for pairs on the same side and follows by splitting a segment at the circle in the mixed case. Thus the displacement between the poles vᵢ/ρ and zᵢ/ρ is at most 1/(Rρ), at most one quarter of the latter pole's distance to the circle. By the Poisson formula the density w obtained by averaging at the new poles is at most a constant times w₀ pointwise.

Let P* be the conjugate reverse polynomial padded to degree D. At each vᵢ, either P or P* has modulus |P(uᵢ)| divided by max(1,|uᵢ|)ᴰ. Using |βᵢ| in that denominator instead costs at most D/R in the logarithm. Subharmonicity on radius ρ therefore bounds the left side in (4) by

$$
D/R+\frac12\int w\log J,\qquad
J(\xi)=|P(\rho\xi)|^2+|P^*(\rho\xi)|^2.
$$

Jensen applied to J/w and to w under the probability w gives

$$
\int w\log J\le\log\int J+\int w\log w
\le\log(2\rho^{2D}\|P\|_2^2)+\log\int w^2.
$$

This and (5) prove (4).

# 3. A simultaneous Frobenius inequality

Let m count embeddings of the coefficient field. The polynomial U = ∏ σQ is rational integral and divisible by F to exact order mr. Indeed it is the field norm, and the multiplicity at any conjugate equals its average over them. Put eₚ = ord of Fₚ in U. For any nonempty set S of s of the allowed primes put n = ds and V = L Σₚ∈S p. Then

$$
r\,\frac{\sum_{p\in S}\log p}{s}
\le\mathcal H_2(Q)+\frac{DV}{n}+
\frac{\log R}{ms}\sum_{p\in S}e_p
+O(1+D/R)+\frac12\log\left(1+\frac{R(\log(2n)+V)}n\right).\tag{6}
$$

To prove it note the distinct powered polynomials have distinct measures pL on the logarithmic scale and so are coprime, also to F. At a root β = αᵢᵖ the eₚ-th Hasse derivative of U is

$$
U^{[e_p]}(\beta)=F_p'(\beta)^{e_p}
\left(U/F_p^{e_p}\right)(\beta).
$$

This is nonzero. The quotient is integral and still contains F to power mr. Since F(αᵢᵖ) belongs to p times the ring of integers of the field of αᵢ by Frobenius, the absolute norm of the derivative value over the d conjugates is at least p to power dmr. On the other hand Cauchy's estimate gives

$$
|U^{[e_p]}(\beta)|\le R^{e_p}
\prod_\sigma\max_{|u-\beta|\le1/R}|(\sigma Q)(u)|.
$$

Apply (4) to each embedding at the roots of the squarefree product of all Fₚ for p in S. Summing and dividing by mn gives (6).

A complementary estimate, by multiplicativity, Jensen and Parseval, is

$$
\mathcal H_2(Q)\ge m^{-1}\log M(U)
\ge m^{-1}L\sum_{p\in S}p e_p.\tag{7}
$$

The unused integral factor has Mahler measure at least one.

# 4. Proof of (1)

Take all primes in [P/2,P] with P = η H T, where η > 0 is a small fixed constant at most 1. The prime number theorem gives

$$
s\asymp_\eta T^2,\quad \frac1s\sum\log p=(2+o(1))h,\quad
V\asymp_{\eta,c_0,C_0} H.
$$

Use R = B d T/h, with B a large fixed constant. The term DV/n is at most A C₀ η rh. The derivative term in (6) is at most

$$
\frac{2\log R}{sPL}\mathcal H_2(Q)\ll_{\eta,c_0}\mathcal H_2(Q)
$$

by (7). The logarithm at the end of (6) is bounded in terms of the fixed constants, since T H/(h s) is bounded. The O(D/R) term is at most an absolute constant times A rh/B. Choose η small and B large so the two terms proportional to rh together cost at most rh/2. This gives

$$
rh\le C_1\mathcal H_2(Q)+C_2
$$

for fixed constants and all large d. The additive constant can be absorbed. Indeed Q has at least two nonzero coefficients because its norm polynomial has a nonzero root. The Euclidean norm is at least √2 times the square root of the absolute product of any two such coefficients. Each coefficient has nonzero integer absolute norm, so averaging gives at least (log 2)/2. This proves (1).

# 5. The low multiplicity range

For (2) take f = min(h, √(T/r)), so f tends to infinity, and P = H T/f. In the interval [P/2,P] remove all p with eₚ positive. At most D/d ≤ A r T primes are removed by degree, a vanishing fraction of the order T²/f primes available. Apply (6) on the rest with R = dT. The derivative term vanishes. The average log p is (2+o(1))h, V is O(H), DV/n is O(rh/f), D/R is O(r), and the final logarithm is O(log(2+hf)) = o(h). This proves (2).

For (3) use the following parameters.

$$
P=H T^{1-\delta}/h,\qquad R=d T^{1+\delta}.
$$

Again remove all p with eₚ positive from [P/2,P]. The number removed is at most A T to power 1+δ, negligible against T to power 2−δ divided by h since δ < 1/2. The average log p is (2−δ+o(1))h. Now D/R, DV/n are bounded, V = O(H), and

$$
\tfrac12\log\left(1+\frac{R(\log(2n)+V)}n\right)
\le\tfrac12\log(1+O(h^2 T^{2\delta}))=(\delta+o(1))h.
$$

Since r ≥ 1, (6) implies (3).

# 6. Interpretation

For a Salem sequence at the displayed scale the [real construction](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md) has a real multiple of degree at most A d T, constant term one and Euclidean norm bounded in terms of A. The integer lower bound (2) at r = 1 separates the norms already at this first multiplicity. It is an absolute bound for integral multiples. Rescaling to constant one after arbitrary rational approximation would lose the conclusion.

The partial-diagonal assignment suggested the field norm transfer. The sampling lemma and its use over the entire prime interval replace a loss of order log d in an individual point estimate by o(log log d) in (2). Neither a general construction of shorter integral multiples nor a contradiction to the near-Dobrowolski hypothesis follows.
