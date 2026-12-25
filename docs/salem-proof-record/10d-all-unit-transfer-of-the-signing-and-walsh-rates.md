# Salem campaign · 10d · All-unit transfer of the signing and Walsh rates

**Extension and literature comparison.** Under the cited all-unit pressure and entropy estimates, the signability rate and all the Walsh moment rates in [10a](10a-the-signing-threshold-for-salem-powers.md) and [10b](10b-exact-walsh-moment-rates-of-the-signing-set.md) hold with λ replaced by an arbitrary nontorsion algebraic unit α, d its degree and L its log Mahler measure tending to zero. Retain d log(6n) = o(m), m = nL. No condition on torsion quotients or the configuration of expanding roots is needed here.

[Kolpakov’s counting theorem](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/counting-signable-sets-between-the-first-two-moment-thresholds.md) already gives the signing threshold for fixed even sizes with the additional balance equation. We use that argument on arbitrary support events to justify exponential tails without the balance equation, then [10c](10c-largest-fibers-for-adaptive-vector-alphabets.md) for the vector observations. This is a deduction from research notes, not an independent verification of the underlying entropy theorems.

# 1. Conditioning on support events

Use p = cL, c > 1, with the notation of 10a. The [pressure input (1)](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-19/the-full-limiting-pressure-for-arbitrary-contracting-conjugates.md) gives log Bₙ(L) = o(m), where

$$
B_n(t)=\mathbb E_\chi\exp\left(t\sum_{i<n}\Re\chi(\alpha^i)\right).
$$

Indeed B is supermultiplicative in width by Fourier positivity and the unit shift. For t ≥ L we have log Bₙ(t) ≤ n(t−L)+o(m). The inequality 1−p+p cos θ ≤ exp(p(cos θ−1)) and the Bernoulli packing lower bound of 10a give log E f = −m+o(m). The proof of (6) in 10a then yields exponential concentration of |S|/m at c under Q.

Take a support event of Q-probability exp(−o(m)). Pass to a size k with k/m → c such that the event together with this size still has Q-probability exp(−o(m)). Use the concentration just proved, decreasing the tolerance slowly, and log(n+1) = o(m). Draw S and a returning signing from this conditional law, then order the signed positions Y uniformly. The resulting word is uniform over the admitted ordered returning words. Before conditioning on return, a uniform k-set with fair signs both belongs to the event and returns with probability exp(−m+o(m)). Indeed the Bernoulli probability of size k is exp(−o(m)) by Stirling at k/m → c. Thus

$$
\operatorname{Ent}(Y)=k\log(2n)-m+o(m). \tag{1}
$$

For any j ≤ θ₀m with a fixed 0 < θ₀ < c−1, the prefix of j signed positions has entropy j log(2n)−o(m). To see this, fix a prefix and discard all constraints except the required value on the remaining b = k−j slots. With t = b/n the sum of fair-sign probabilities of that target over b-subsets of unused sites, multiplied by tᵇ, is at most Bₙ(t). Indeed the required sum is bounded by a Fourier coefficient of the product of 1+t Re χ(αⁱ) over unused sites, by nonnegative Fourier coefficients. This coefficient is bounded by the integral since the product is nonnegative; reinserting factors increases the integral by Fourier positivity. The exponential comparison gives the asserted bound. Now t > L eventually and

$$
\log\left(\binom{n-j}b t^b\right)=b+o(m),\qquad \log B_n(t)\le b-m+o(m).
$$

Thus a prefix likelihood relative to unconstrained sampling without replacement is at most exp(o(m)) by (1). This proves the prefix assertion, uniformly over the permitted lengths.

# 2. Two signings

Draw a second independent returning signing given the same S. Give each signed position one of two colors according as the signs agree or disagree. The ordered colored word W has entropy Ent(Y)+E log A(S). Each color separately sums to zero, by adding and subtracting the equations. Use (3) of 10c with vectors ±e₁ and ±e₂ and with the end of the short block before θ₀m.

For clarity, write b for the prefix length, t for the following block length, b ≤ κt, and ν for the conditional next-position law given the full colored prefix. Its expected total variation distance from uniform is O(√κ)+o(1). Indeed the uncolored signed block given the uncolored prefix has entropy t log(2n)−o(m) by the prefix assertion. Revealing the first b colors costs at most b log 2. Subadditivity and exchangeability bound the resulting block entropy by t times the expected next signed-letter entropy, at most t times (E Ent(ν)+log 2). Apply Pinsker and use that t/m stays bounded below for fixed parameters.

Call a letter marked at mass ≥ a/n as in 10c. The total unmarked probability is at most 4a. Let z be the fraction of sites with both colors marked, meaning at least one marked letter of each color. The expected fraction with neither marked is O(a+√κ)+o(1) by the position estimate. Hence the expected rank sum divided by n is at least 1+E z−O(a+√κ)−o(1). The expected next-letter entropy is at most

$$
\log(2n)+(\mathbb E z)\log2+O(a\log(1/a)+\sqrt\kappa)+o(1).
$$

Indeed give the position and first sign, reveal the unmarked flag, and pay for a color bit only at a site with both colors marked or on the unmarked event. Use the position estimate to replace the probability of those sites by their fraction.

Applying (3) of 10c and (1), then taking errors arbitrarily small, gives

$$
\limsup m^{-1}\mathbb E\log A(S)\le(c\log2-1)_+ .
$$

This is valid on every conditioned sequence chosen in Section 1. Therefore the upper tail exceeding this bound by a fixed positive tolerance under Q has probability exp(−Ω(m)); otherwise choose that tail as the conditioning event on a violating subsequence. For the lower tail use A ≥ 1 under Q and Q(f < exp(−(1+ε)m)) ≤ exp(−εm+o(m)). The proof of (1) in 10a by changing measure now applies verbatim.

# 3. Transfer to Walsh moments

When c ≥ 1/log 2 the preceding result gives log f = −m+o(m) under Q with exponential tails at every fixed tolerance. Thus every support event with probability exp(−Ω(m)) under Bernoulli sampling remains exponentially unlikely under Q, by truncating the density f/E f. In particular (2) of 10c gives the needed upper bounds for vector return probabilities under Q. To pass from fixed size, an exceptional event of subexponential Q-probability could be restricted as in Section 1 to a size k/m → c with subexponential probability also under the uniform k-set law, contradicting 10c.

The difference from (3) in 10b is that 10c uses **affine** subspaces. All bounds for the even sign cube continue to hold. The injection onto free coordinates holds on affine spaces. A graph now has the form Ax+b, and edge differences eliminate b. The scalar anti-concentration estimate for a fixed choice of ξ applies at the shifted target 0 or 1 minus ξ·b with exactly the same bound. For a zero-dimensional subspace the single-point bound 2 to power 1−r already suffices. In the fourth-moment difference estimate the largest atom of the ternary law is still 2/3. Hence Sections 2–4 of 10b prove (1)–(2) there with no change of rates, including the uniform subfamily assertion.

**Scope.** The proof handles unbalanced exact returns under the Bernoulli model, without requiring that fixed odd sizes admit a return. It gives no lower bound for L beyond the stated input theorems.
