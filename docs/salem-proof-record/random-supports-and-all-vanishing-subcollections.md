# Salem campaign · Random supports and all vanishing subcollections

**Completed report.** For the unrestricted target we obtain an equivalent test involving the probability that a random set of exponents admits even one assignment of signs giving an exact zero. We prove the test in both directions below, and prove that all sufficiently small combined congruence tests fail it. The required estimate on exact zeros remains open.

# 1. The criterion

Let α run through nontorsion algebraic units of degree d tending to infinity with L = log M(α) → 0. Put

$$
g=(\log\log d/\log d)^3,\qquad n=d^2,\qquad K=cng
$$

for fixed c > 0. Independently retain each position 0 ≤ i < n with probability cg. Call the resulting support S signable if some signs σᵢ in {−1,1} satisfy Σ over i in S of σᵢαⁱ = 0. Define E to require signability and K/2 ≤ |S| ≤ 2K.

The unrestricted improvement L/g → ∞ is equivalent to the following assertion for every such sequence and every fixed c > 0.

$$
\limsup_{d\to\infty}K^{-1}\log\Pr(E)<0. \tag{A}
$$

In fact the improvement implies that this upper limit is minus infinity. If the improvement fails, some sequence and some fixed c instead have Pr(E) ≥ exp(−o(K)), even with |S| = (1+o(1))K in a suitably chosen window. The probability is over the support alone. There is no penalty for choosing the signs after seeing it.

It suffices to use sequences L → 0 since a bounded ratio to g forces this, and a nonzero algebraic number of measure below two has primitive integral minimal polynomial with leading and constant coefficients of modulus one. Throughout, the usual height problem excludes zero and roots of unity.

# 2. Input and two exact moments

The external input for arbitrary units is the [critical pressure estimate, equation (1)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-full-limiting-pressure-for-arbitrary-contracting-conjugates.md). We use it as a cited result, without an independent certification of that manuscript. For Salem numbers a proof of the needed estimate is given in Section 6. For Haar χ on the character group of ℤ[α], let θᵢ be the argument of χ(αⁱ), and write

$$
B_n(t)=\mathbb E_\chi\exp(t\sum_{i<n}\cos\theta_i),\qquad \log B_n(L)=o(nL).
$$

The finite-width inequality follows from the cited limiting pressure by supermultiplicativity of Bₙ, since nonnegative Fourier coefficients allow retaining all terms that return separately on consecutive intervals. The unit shift preserves Haar measure. Also log Bₙ is convex, nonnegative by Jensen, and zero at zero, so log Bₙ(t) = o(nt) uniformly for 0 < t ≤ L. For t ≥ L the upper bound is n(t−L)+o(nL) by bounding every cosine by one.

Let f(S) be the fraction of the 2 raised to |S| signings giving zero, and let inclusion probability p tend to zero. Orthogonality and conditioning on S give

$$
\mathbb E f=\mathbb E_\chi\prod_i(1-p+p\cos\theta_i),\qquad \mathbb E f^2=\mathbb E_{\chi,\psi}\prod_i(1-p+p\cos\theta_i\cos\phi_i),
$$

where φ is from an independent character ψ. Replacing log(1−x) by −x makes error O(np²) uniformly. The two characters χψ and χ/ψ are independent Haar because the sum and difference map is a surjective homomorphism of the product torus. Therefore

$$
\log\mathbb E f=-np+\log B_n(p)+O(np^2),\quad \log\mathbb E f^2=-np+2\log B_n(p/2)+O(np^2). \tag{1}
$$

A lower bound at all p < 1/2 is

$$
\mathbb E f\ge\exp(-nL-O(d\log(6n))). \tag{2}
$$

Indeed a random ternary digit with nonzero probability p and fair signs is the difference of two independent Bernoulli digits with parameter u satisfying 2u(1−u) = p. Each Bernoulli reading lies in the embedding boxes of radii n max(1,|z|)ⁿ for conjugates z. Partition real coordinates, including both coordinates of every complex representative, in intervals of length 1/3. Distinct readings in one box would differ by a nonzero algebraic integer with norm below one. Thus the support size is at most exp(nL+O(d log(6n))). Cauchy–Schwarz bounds the probability that two readings agree.

# 3. Proof of the criterion

Suppose first L/g → ∞. Define

$$
Z(x)=\sum_{S\subset[0,n)}x^{|S|} f(S)=\mathbb E_\chi\prod_i(1+x\cos\theta_i)\le B_n(x),\qquad 0<x<1.
$$

Take p = cg and x = A p for an arbitrarily large fixed A > 4. Eventually x ≤ L, so log Z(x) ≤ o(K) at fixed A. On a signable support 1 ≤ 2 raised to |S| times f(S). Therefore

$$
\Pr(E)\le(1-p)^n\left(\frac{2p}{(1-p)x}\right)^{K/2} Z(x).
$$

After taking upper limits the exponent divided by K is at most −1 + (log(2/A))/2. Send A to infinity.

Conversely suppose L ≤ Cg along a sequence and choose c > 2C. Put p = cg. Since d log(6n) = o(K), the pressure bounds, (1), (2), and Jensen give

$$
\log\mathbb E f=-nL+o(K),\qquad \log\mathbb E f^2=-2nL+o(K).
$$

Consequently the probability law with density f/E f assigns probability at most exp(o(K)) times the square root of the original probability to any event, by Cauchy–Schwarz. By binomial concentration this law assigns probability tending to one to |S| = (1+o(1))K, taking the tolerance to zero slowly. It is supported on signable sets. A second application of the same inequality proves the lower bound on Pr(E). In fact under this law log f = −nL+o(K) in probability. The lower tail follows by bounding f on that tail, and the upper tail by the second moment. Thus exp(−o(K)) of the original probability can be retained with this additional condition.

# 4. Failure of simultaneous modular tests

Replace exact cancellation by cancellation in any finite additive quotient of ℤ[α] of size Q. The mean fraction of successful signings is at least 1/Q by the first product in Section 2 on the finite dual group. Every factor is nonnegative and the trivial character contributes one. The probability of signability is at least this mean. Removing the binomial tails outside [K/2,2K] costs at most exp(−Ω(K)). Thus when log Q = o(K), even this window has probability ≥ exp(−o(K)) for every input. For simultaneous integer moduli use their least common multiple q, where Q = qᵈ. This rules out proving (A) through congruences alone whenever log q = o(dg).

# 5. All returning subcollections, including interlaced ones

Keep n = d² and write m = nL. By Dobrowolski, d log(6n) = o(m). Now set p = cL for fixed c > 1, choose fair signs and condition the ternary word to return exactly. The law of its support is f/E f times the original law. Let A be the number of subsets of the occupied sites whose signed sum vanishes, counting both empty and full.

For every such word,

$$
A=2^{|S|} f(S).
$$

Indeed flipping a subset gives another returning signing if and only if the sum on that subset is zero, since the ambient field has characteristic zero. This identity counts all subsets without a restriction on how often membership changes along the word.

For fixed c > 1, |S|/m tends to c in conditional probability with exponential tails outside every fixed tolerance. In fact E f = exp(−m+o(m)) by (1), (2), and the pressure upper bound. Tilting by exp(v|S|) changes p to p exp(v)/(1−p+p exp(v)). For all small fixed v of either sign the new parameter still exceeds L, so the same bounds give log conditional moment generating function divided by m tending to c(exp(v)−1). Exponential Markov gives the assertion.

Under the same conditioning the mean of A is Z(2p/(1−p)) with f replaced by f², divided by Z(p/(1−p)). The numerator with f² is the integral of the product of 1+x cos θᵢ cos φᵢ at x = 2p/(1−p). It is bounded above by Bₙ(x/2)², by the two-character transformation in Section 2. Its log is at most 2(c−1)m+o(m). The denominator has log (c−1)m+o(m) by the formula for E f. Consequently

$$
\mathbb E[A\mid\mathrm{return}]\le\exp((c-1)m+o(m)).
$$

For every fixed η > 0 this bounds the probability of A ≥ exp((c−1+η)m) by exp(−ηm+o(m)). Taking c down to one sufficiently slowly by a diagonal choice gives returning words with (1+o(1))m occupied sites and only exp(o(m)) returning subsets, with conditional probability tending to one. More explicitly choose c = 1+1/j and tolerance 1/j at stage j, passing to the next stage only beyond a degree where both error probabilities are below 1/j. This gives the result along any sequence under consideration.

In contrast, for every fixed c ≥ 2, (1) gives log E f² = −2m+o(m), including at c = 2. The same two tails as in Section 3 imply

$$
\log A=(c\log 2-1+o(1))m
$$

in conditional probability. Thus many interlaced decompositions are compatible with the earlier [no consecutive return result](batch-4e-a-fourth-order-comparison-excludes-simple-splittings.md) where its width and hypotheses apply. All Section 5 statements also work at that width when d log(6n) = o(nL), since only that inequality was used in place of n = d². The subexponential conclusion near one does not exclude a single proper vanishing subset.

# 6. Salem pressure input without the external theorem

For a Salem λ use the Haar tilt on positions λ⁻ʲ, 1 ≤ j ≤ n, by exp(t Σ cos θⱼ), and let bₙ be the tilted mean of Re χ(1). For t = cL, c > 1 fixed, uniformly in n we have

$$
\limsup_{L\to0}\sup_n b_n\le 1-1/c.
$$

Here is the comparison, also used in the [earlier endpoint proof](batch-4b-exact-edge-law-for-salem-relations.md). Replace Haar by real x with weight exp(−εx² + t Σ cos(xλ⁻ʲ)), testing cos x. At fixed λ,n the mean tends to bₙ as ε decreases to zero by absolutely convergent Fourier expansion and Gaussian integration, which retains exactly zero real frequencies. This mean increases weakly with ε. Its derivative is minus the covariance of cos x and x². In the two-copy covariance formula put x = u+v, y = u−v. The two differences are −2 sin u sin v and 4uv. The Gaussian separates and each doubled cosine weight expands as the exponential of 2t cos(uλ⁻ʲ)cos(vλ⁻ʲ), giving a sum of squares after the minus sign. The same expansion shows that adding a cosine interaction increases the tested mean, since the two cosine differences then both split into products of sines with negative factor. Absolute convergence follows by Gaussian domination for each finite interaction list.

Thus for each ε > 0 one may upper-bound by the real mean with infinitely many past sites after subtracting the constants t from each interaction. The sum of defects converges for fixed x. As L → 0 a Riemann sum gives the density proportional to

$$
\exp(-\epsilon x^2-cJ(x)),\qquad J(x)=\int_0^1(1-\cos(xu))\,du/u.
$$

First use Gaussian domination, then decrease ε to zero using J(x) = log |x|+O(1) at infinity by integration by parts. Integrate the derivative of x exp(−cJ(x)) on the line. Since xJ′(x) = 1−cos x and the boundary terms vanish, the limiting mean of cos x is 1−1/c, as claimed.

Adding the next site and translating the interval by the unit gives B_(n+1)(t)/Bₙ(t) = 1+t bₙ+O(t²), uniformly by boundedness. Hence log Bₙ(cL) ≤ nL(c−1+o(1)). Convexity and nonnegativity give the critical estimate by letting c decrease to one after taking upper limits.

**Decision.** The signability criterion in Section 1 is a reduction to a random support problem. The finite-quotient lower bound shows why ordinary modular mixing cannot prove it. We have not proved exponential scarcity of exact signable supports for every fixed c. No individual Salem number below Lehmer is excluded. [Angular test](angular-distribution-and-sparse-multiples.md) · [Modular test](exact-saturation-of-short-modular-representatives.md).
