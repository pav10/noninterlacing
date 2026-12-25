# Salem campaign · 12b · Powering at the inverse log-measure scale

**Result.** In the notation of [12a](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md), there are absolute positive constants c,η such that with at most O(P to power 1−η) exceptional integers q in [P,1.1P],

$$
\|U_q\|_1\ge c\sqrt{\log P},\qquad
U_q=q^{-1}\sum_{a\mid q}\mu(q/a)\log|F_a|,\qquad P=1/\log\lambda.
$$

The exceptional integers can be chosen independently of the cyclotomic modification and indeed of all the other roots once P is fixed. In particular for all but a vanishing fraction of primes in the interval we have

$$
\|\log|F_p|-\log|F|\|_1\gg p\sqrt{\log P}.
$$

Here F may have arbitrary cyclotomic factors in numerator and denominator as in 12a. All norms and integrals on the circle use probability measure.

# 1. Reduction to a family of phases

Use \(v(n),A_q\) and the trace identities (2)–(3) from 12a. For every n the following version holds, even if n and q have a common divisor.

$$
\sum_{\substack{k\mid n\\(k,q)=1}}\frac{\mu(k)}k\big(A_q(n/k)-v(n/k)\big)\in\mathbb Z.
$$

Indeed the squarefree divisors of qn split uniquely into a divisor of q and a divisor of n coprime to q. Thus the expression is the integer primitive trace at qn.

Put N = log P and take the integers j in the interval J = [5N/4,4N/3]. Write x = q/P and

$$
a_j(x)=\frac{\exp(jx)}{Pxj}.
$$

All exterior terms apart from this one are o(1) uniformly, since the largest possible remaining exponential is bounded by P to power 11/15 and the divisor count is P to power o(1). Consequently

$$
\operatorname{dist}\left(a_j(x)-
\sum_{\substack{k\mid j\\(k,q)=1}}\frac{\mu(k)}k v(j/k),\ \mathbb Z\right)=o(1).\tag{1}
$$

# 2. Counting Fourier vectors of small variation

Write m = floor(4N/3). For fixed small δ > 0, the first m Fourier coefficients of signed real measures of total variation at most c′√m admit a Euclidean net of radius δ√m and cardinality at most \(\exp(o_{c'\to0}(1)m)\). More precisely the limsup of the log cardinality divided by m tends to zero as c′ tends to zero.

To prove this take the Fejér kernels Kᵣ with Fourier multipliers (1−|k|/r)₊. Convolve with 2K₂ₘ−Kₘ. This preserves coefficients through frequency m and produces a trigonometric polynomial of degree below 2m. Sample on 4m+1 equally spaced angles and divide by that grid size Q. The resulting weights represent the first m Fourier coefficients exactly by discrete orthogonality. Their absolute sum is at most 3c′√m because the positive kernels have grid average one even after any translation. Round the weights toward zero in steps δ/(3√Q). By discrete Parseval the Fourier error is at most δ√Q/3 ≤ δ√m. In units of this step the rounded vector has integer entries with absolute sum at most a constant times c′m/δ. Counting its positive and negative parts by stars and bars gives the claimed cardinality.

The measure with density \(2U_q\) has the coefficients v. The real parts of the approximants suffice. The error sequence b in the first m values satisfies

$$
\sum_{j\le m}\left|\sum_{\substack{k\mid j\\(k,q)=1}}\frac{\mu(k)}k b_{j/k}\right|
\le\sum_{l\le m}|b_l|(1+\log(m/l))\ll\delta m,
$$

by Cauchy and summation of the squared logarithmic factor. There are at most 2 to power π(m) possible coprimality patterns, depending only on which primes through m divide q. This has logarithm o(m). Thus if the claimed norm bound fails for sufficiently small c, then there is a real vector t in a family of size at most exp(εN), with ε arbitrarily small for fixed δ by decreasing c, such that

$$
\frac1{|J\cap\mathbb Z|}\sum_{j\in J\cap\mathbb Z}\operatorname{dist}(a_j(x)-t_j,\mathbb Z)\le C\delta+o(1).\tag{2}
$$

# 3. Measuring a phase pattern

For any such t define a nonnegative Riesz product over the integer indices in J,

$$
R_t(x)=\prod_j\left(1+\tfrac12\cos(2\pi(a_j(x)-t_j))\right).
$$

Its integral from 1 to 1.1 is O(1) uniformly in t. In fact

$$
a'_j(x)=\frac{\exp(jx)}{Px}\left(1-\frac1{jx}\right),\qquad
a''_j(x)=\frac{j\exp(jx)}{Px}\left(1-\frac2{jx}+\frac2{(jx)^2}\right).
$$

For any nonzero combination with coefficients 0 and ±1, the term at the largest index dominates the sum of all earlier terms in both derivatives. The ratio of the earlier sum of absolute values to this term is bounded by 1/(e−1)+o(1). The combined first derivative is monotone and has magnitude at least a constant times P to power 1/4. Each nonconstant exponential in the product expansion thus has integral O(P to power −1/4), by integration by parts with the reciprocal derivative. The sum of absolute coefficients in the expansion is at most (3/2) to power N/12+O(1), proving the assertion.

The periodic function log(1+cos(2πt)/2) is Lipschitz and has value log(3/2) at zero. Hence on (2) the logarithm of the product is at least

$$
|J\cap\mathbb Z|\bigl(\log(3/2)-C'\delta-o(1)\bigr).
$$

Choosing δ small bounds the measure of this set by exp(−c₁N) for an absolute c₁ > 0. Taking ε < c₁/2 bounds the measure after the union over t. Finally the maximum derivative of aⱼ on the interval is O(P to power 7/15). Every exceptional q/P has a neighborhood of radius 1/(3P), intersected with the interval, satisfying (2) with an additional o(1) error. These neighborhoods are disjoint and each has length at least 1/(3P). The measure bound proves the exceptional count.

# 4. Consequences for reciprocal polynomials

Let F be a Salem polynomial, p prime, Dₚ the L¹ difference in the statement and Gₚ = (Fₚ−F)/p. This polynomial is integral by Frobenius and has degree below d = deg F. Both degree-d polynomials have the same reciprocal symmetry, so their values on the unit circle are real after the same rotation. With m denoting log Mahler measure,

$$
m(F_p+iF)\ge ((p+1)/P+D_p)/2,\qquad
m(G_p^2+F^2)\ge(p+1)/P+D_p-2\log p-O(1).
$$

For the first use the pointwise maximum of the two absolute values, then integrate its logarithm. For the second the sum of squares after rotation is at least a constant times the larger squared absolute value divided by p², by the triangle inequality. The second output is monic integral.

There is also a real-pencil interpretation. For t in [−1,1] put

$$
E(t)=\int_{\mathbb T}
\left[\log\max(1,|F_p/F|)-\log|F_p/F-t|\right]_+.
$$

Uniformly for any real s the integral over t of the larger of 1 and the square root of max(1,|s|)/|s−t| is bounded. This is immediate outside |s| ≤ 2 and follows by integrating a square-root singularity inside. Jensen and Fubini give an absolute bound on the integral of exp(E(t)/2). Consequently outside a parameter set of measure O(exp(−b/2)),

$$
m(F_p-tF)\ge ((p+1)/P+D_p)/2-b.
$$

This last assertion does not specify the status of t = 1. The Frobenius-pencil assignment developed the prime case, the measure net and Riesz-product method. Allowing all integers q uses the coprimality pattern count above. The conclusions concern large measures of auxiliary outputs, and do not settle either target.
