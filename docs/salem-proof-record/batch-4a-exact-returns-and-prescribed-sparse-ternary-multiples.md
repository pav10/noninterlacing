# Salem campaign · Batch 4a · Exact returns and prescribed sparse ternary multiples

**The result concerns exact equality in the number field.** It allows arbitrary prescribed sets, including widely separated positions. It is an implication of the pressure theorem cited below. I give separate arguments for fixed list lengths, independent Poisson counts and genuinely ternary polynomials. No statement below asserts the existence of a unit sequence of small measure.

# 1. Target and initial test

Let α be a nontorsion algebraic unit of degree d, F its minimal polynomial, L = log M(α), H = log d and h = log H. Consider m = d² and two independent lists of j uniform positions in I = {0,…,m−1}, allowing repeats. Let Mⱼ denote the probability that the two sums of powers of α agree.

$$
-\log M_j\le mL+d\log(Cj)\qquad(j\ge1).\tag{1}
$$

Indeed in the embedding space the modulus in coordinate z is at most j max(1,|z|)ᵐ. Subdivide each real interval and complex square into boxes with real side 1/3, using one coordinate per conjugate pair. Two distinct readings in the same box would differ by a nonzero algebraic integer with all conjugates of modulus less than one. The norm rules this out. Counting boxes with complex multiplicity two gives (1) by Cauchy–Schwarz.

Put g = (h/H)³. At j = ⌊m/H²⌋ the probability of a permutation match is at most j!/mʲ, with log at most −(2h+1+o(1))j. On any sequence with L = O(g), (1) gives log probability of equality at least −o(j). Thus on such a sequence almost all returns require genuine additive relations. A uniform lower bound on −log Mⱼ divided by mg tending to infinity would prove the unrestricted asymptotic improvement. The arguments below give necessary structure of returns and do not supply that lower bound.

# 2. Analytic input and parameters

In the rest of the proof allow any sequence with

$$
L\to0,\quad d\log(6m)=o(mL),\quad K=mL .
$$

For example m = d² works by the usual Dobrowolski lower bound. Write vᵢ = αⁱ in the additive group Γ = ℤ[α], χ a Haar random character of Γ, zᵢ = χ(vᵢ), and V the mean of the zᵢ on I. Write θᵢ for their arguments. Orthogonality gives Mⱼ = E|V|²ʲ.

We use the critical estimate from [A. Kolpakov, The full limiting pressure for arbitrary contracting conjugates, equation (1)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-full-limiting-pressure-for-arbitrary-contracting-conjugates.md). Specifically, the upper bound we use, a cited theorem in a research note, is

$$
\log\mathbb E\exp\left(L\sum_{i\in I}\cos\theta_i\right)=o(K).\tag{2}
$$

The published status of this input is not assumed. All steps from (2) are given here. The finite-width version follows from the limiting bound since the log integral is superadditive in the width by nonnegative Fourier coefficients and translation invariance. Prescribed rotations only decrease the integral, by taking absolute values after expansion. A grid of m rotations therefore gives

$$
\mathbb E e^{K|V|}\le m e^{O(K/m)+o(K)}=e^{o(K)}.\tag{3}
$$

# 3. Fixed lists at and above the threshold

If 2j ≥ K and log(2j) = O(log(6m)), then (1), (3) and log x ≤ x−1 give

$$
\log M_j=-K+o(K).
$$

Fix c > 1 and 2j/K → c. Under the probability law with density |V|²ʲ/Mⱼ write ω = V/|V|, with an arbitrary choice at V = 0. Then

$$
\mathbb E_j(1-|V|^2)=1-\frac{M_{j+1}}{M_j}=o(1).
$$

In fact for 2j/K ≥ 1+ε the bound is o(K/j). By log convexity the log ratio is bounded below by the secant slope from ⌈K/2⌉ to j. The numerator of that slope is −o(K) and the denominator is comparable to j. Also

$$
\frac1m\sum_i\mathbb E_j|z_i-\omega|^2=2\mathbb E_j(1-|V|).
$$

**Prescribing an entire pattern.** Take any B in the cycle of positions modulo m of size b ≤ A/L. Specify the exact multiplicities of both lists throughout B, of total r on the left and s on the right, with r+s ≤ R. Here A and R are fixed. Translate the entire pattern by a uniform position. For all but a vanishing fraction of translations its probability conditional on equality, divided by its unconditional probability, is 1+o(1). The mean absolute error of this ratio over translations tends to zero uniformly in the initial choice.

To prove this let U denote the average of zᵢ off the translated B and let W be the product of the zᵢ at prescribed left positions and their conjugates at prescribed right positions, counted with multiplicity. Conditional on the pattern, remaining slots are uniform off B after assigning the prescribed slots in any order. The ratio is precisely

$$
\frac{\mathbb E[W U^{j-r}\overline U^{\,j-s}]}{M_j}.
$$

On |V| < 1/2 we have |U| ≤ 1/2+O(b/m). To see the required exponential saving even for c just above 1, use (3). For x in [0,1/2] and δ = O(b/m) nonnegative, the maximum of

$$
(2j-r-s)\log(x+\delta)-Kx
$$

is attained at 1/2 for large m. Its value is −(c log 2 + 1/2 + o(1))K, strictly smaller than −K. Thus this part is negligible in the ratio. The same calculation shows that the omitted tilted probability tends to zero.

On |V| ≥ 1/2 divide the integrand by |V|²ʲ. The prescribed factor W/(Vʳ V̄ˢ) differs from one in mean absolute value by o(1) over translations and the tilted law, by the preceding squared-distance identity and the bounded number of factors. Also

$$
\left|U/V-1\right|\le \frac2{m-b}\sum_{i\in B}|z_i-V|.
$$

The right side times j is bounded uniformly and tends to zero in mean over the same two choices, by jb/m = O(1) and the squared-distance identity. The two remaining powers of U/V and its conjugate therefore have bounded product tending to one in mean absolute value. This proves the assertion. No cyclic rule for powers of α was used.

# 4. Poisson counts at specified positions, without translation

At each position take two independent Poisson counts of mean t/2 for the two signs. For a finite set D write

$$
Z_D(t)=\mathbb E\exp\left(-t\sum_{i\in D}(1-\cos\theta_i)\right).
$$

This is the exact return probability on D. Denote the probability measure with density the integrand divided by Z by ν(D,t). Each character mean is real and nonnegative by symmetry and Fourier expansion. Furthermore every cosine mean increases weakly on adding nonnegative cosine interactions at any labels.

For the latter assertion the derivative is a covariance. With two independent copies use half the expectation of the product of their cosine differences. Substitute their arguments x+y and x−y on the two copies of the character torus. This integer map is surjective, so Haar probability pushes to Haar probability. Each difference is −2 sin u(x) sin u(y), and each doubled interaction has exponential exp(2a cos v(x) cos v(y)) for a ≥ 0. Taylor expansion gives a sum of squares with nonnegative weights. This proves monotonicity.

Fix c > 1, allow cL ≤ t ≤ mᴮ for any fixed B > 0, and let D be any interval of length n comparable with m. Uniformly,

$$
-\log Z_D(t)=nL+o(nL).\tag{4}
$$

Indeed monotonicity of the integrand in t and (2) give the lower bound on the cost. For the other direction condition the two Poisson totals to equal ⌊nt/2⌋. Stirling’s formula costs O(log(6mt)) in the log probability for this event. Given the totals, apply (1) on D of length n, which is translation invariant as α is a unit. The total additional cost is o(nL).

Write aᵢ(D,t) for the mean of 1−cos θᵢ under ν(D,t), allowing i outside D. Let C be the positions at distance at least εm from both endpoints, with fixed 0 < ε < 1/2. For t₀ = cL and n = ⌊εm⌋, take D = [0,n). For i in C, monotonicity and translating D to put any of its positions at i give

$$
a_i(I,u)\le\frac1n\sum_{k\in D}a_k(D,u)=\frac1n\frac{d}{du}[-\log Z_D(u)].
$$

The derivative is decreasing by the variance formula. Taking the secant between (1+c)L/2 and cL in (4), then integrating the displayed bound from t₀ to t, proves uniformly in i in C

$$
a_i(I,t_0)=o(1),\qquad \int_{t_0}^t a_i(I,u)\,du=o(L).\tag{5}
$$

Let E be any subset of C of size at most A/L. Removing its interactions at t₀ multiplies the unnormalized integrand by a factor between 1 and exp(2cA). The mean excess of that factor is o(1), using exp(x)−1 ≤ exp(2cA)x on this range and (5). Moreover the means of all central defects after removal are still o(1) by the bounded change of density. For larger t the defects only decrease. Finally

$$
0\le \log\frac{Z_{I\setminus E}(t)}{Z_I(t)}\le \log\frac{Z_{I\setminus E}(t_0)}{Z_I(t_0)}+\sum_{i\in E}\int_{t_0}^t a_i(I,u)\,du=o(1).
$$

The inequality follows by differentiation and cosine monotonicity on the retained positions.

For any pattern of exact counts on E let w be the resulting signed reading. Its conditional-to-unconditional probability ratio is

$$
\frac{Z_{I\setminus E}(t)}{Z_I(t)}\,\mathbb E_{\nu(I\setminus E,t)}\cos\arg\chi(w).
$$

Thus the ratio is at most 1+o(1) for every pattern, uniformly. In particular the entire marginal is within o(1) in total variation of the original independent counts, by summing positive differences. If the sum of absolute net counts is bounded by a fixed R, the ratio is 1+o(1) in both directions. Indeed expand χ(w) as a product of at most R factors zᵢ or their inverses. The triangle inequality in L² and the central defect estimate after removal show this product tends to one in L². These bounds require no translation.

# 5. Ternary polynomials with prescribed interior digits

Fix c > 1, A, R and ε as above. For any at most A/L positions at distance at least εm from both endpoints, prescribe digits in {0,1,−1}, of which at most R are nonzero. There exist polynomials Q of degree less than m with exactly those digits, all coefficients in {0,1,−1}, divisible by F, and with (c+o(1))mL nonzero coefficients. In fact their number is at least

$$
\exp\big((c+o(1))mL\log(1/L)\big).
$$

The leading exponent is sharp at this weight by the binomial bound. This is a distinction between the actual number of such polynomials and a local probability statement for one specified window. We do not assume cosine monotonicity for a ternary product.

First take length n comparable with m, t = cL, and let Sₙ(t) be the total weight of ternary polynomials vanishing at α, where a polynomial of weight k in nonzero digits contributes (t/2)ᵏ. By orthogonality

$$
S_n(t)=\mathbb E\prod_{i<n}(1+t\cos\theta_i),\qquad \log S_n(t)=(c-1)nL+o(nL).\tag{6}
$$

The upper estimate follows by comparing each factor with the exponential, using (2) and cos ≤ 1 on the excess. For the lower estimate normalize the product by (1+t)ⁿ. This gives the collision probability of two independent binary words with Bernoulli parameter p satisfying 2p(1−p) = t/(1+t), by the one-site characteristic function. The count of possible readings is at most exp(nL+O(d log(6n))) by the same norm argument as (1). Cauchy–Schwarz and log(1+t) = t+O(t²) give the lower estimate.

Under the normalized product measure on characters in (6), the average squared distance of zᵢ from one tends to zero. Indeed on the event that the mean cosine is below 1−δ the product is at most exp(LΣ cos θᵢ + (c−1)nL(1−δ)). By (2) and (6) this event has vanishing probability for each fixed δ > 0. Boundedness gives the assertion.

Take a fixed 0 < η < ε/2 and n = ⌊(1−η)m⌋. Embed the shorter word inside I with zero padding, choosing its left endpoint from 0 to m−n. Every prescribed site remains in the shorter word. Averaged over these placements, the sum of the mean squared distances at the at most R prescribed nonzero sites is o(1), since each traverses a fixed positive fraction of the shorter word. Choose a placement attaining that bound.

Delete all specified positions from the product in (6). The ratio of the resulting integrand to the original is between exp(−O(cA)) and exp(O(cA)) because t = cL. Thus in the new normalized law the product of the prescribed signed characters has mean 1+o(1), by the same L² argument as before. Orthogonality now shows that the total weight of completions, including their prescribed factors (t/2) for each nonzero mark, is at least

$$
S_n(t)\exp(-O(cA))(t/2)^R(1-o(1))=\exp((c-1)nL-o(nL)).
$$

Here log(1/L) = O(log m) = o(nL) by the width assumption. The cost of the prescribed digits is negligible on this scale.

For each fixed δ > 0 the total weight of all words vanishing at α with |k/(nL)−c| ≥ δ is exponentially smaller. For the upper tail bound it by Sₙ(teᵘ) exp(−u(c+δ)nL), where u > 0 is small. Relative to (6) the exponent per nL is at most c(eᵘ−1)−u(c+δ)+o(1), which is negative. Use u < 0 and c−δ for the lower tail, keeping ceᵘ > 1. Hence near the stated weight there are at least exp((c−δ)nL log(2/t)+(c−1)nL−o(nL)) completions. Zero padding preserves distinctness and divisibility. Taking η and δ down to zero by a diagonal choice proves the claim uniformly over the prescriptions. Uniformity follows because none of the estimates for fixed η,δ depends on the specified positions or signs.

# 6. What this does and does not exclude

For example a prescribed isolated coefficient +1 may be surrounded by zeros in an interval of any fixed multiple of 1/L in the interior, even at very small total density. The construction permits no conclusion that the first or last occupied position has such a gap, or that every pair of occupied positions is separated this way. For a Salem number λ = exp L, spacing every pair by more than (log 2)/L would be impossible. After division by the highest power, the sum of the lower absolute contributions would be bounded by the geometric series with ratio below 1/2, too small to cancel the leading sign. The number of positions one would have to prescribe to impose global spacing is outside the result. Neither target follows.
