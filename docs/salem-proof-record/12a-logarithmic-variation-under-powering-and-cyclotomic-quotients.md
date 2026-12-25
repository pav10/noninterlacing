# Salem campaign · 12a · Logarithmic variation under powering and cyclotomic quotients

**Theorem.** Let F be a monic integral polynomial with one positive real root λ > 1 outside the closed disk and all other roots in the closed disk. Put P = 1/log λ and assume P → ∞. Its powered polynomial Fₐ takes all roots to their a-th powers, retaining multiplicities. One may also multiply or divide F by arbitrary cyclotomic polynomials, using the same powering convention for them. Use probability measure on the circle and let uₐ be the logarithm of the absolute value of this powered rational function there.

For any fixed 0 < γ < 1 uniformly over primes p ≤ P to power γ,

$$
\|u_p-u_1\|_1\ \ge\ (1/(8\pi)-o(1))p\log(P/p),\qquad
\|u_1\|_1\ \ge\ (1/(8\pi)-o(1))\log P.\tag{1}
$$

The degree and the amount of cyclotomic modification are unrestricted. The first inequality is stronger in growing prime ranges than the Jensen estimate from the integrality of (Fₚ−F)/p. For polynomial inputs it also follows that the Euclidean coefficient norm is at least P to power 1/(16π)−o(1). This is an absolute growth result as λ tends to one. It does not assert a degree-independent lower bound on λ.

# 1. Arithmetic on Fourier coefficients

Let sₙ be the sum of n-th powers of the roots counted with signed multiplicities. The normalized Fourier coefficient is the integral against exp(−int). Folding the exterior root to its inverse gives

$$
2\widehat u_a(n)=\frac{e^{an/P}-e^{-an/P}-s_{an}}{n},\qquad n\ge1.\tag{2}
$$

This follows by expanding logarithms of the linear factors, with radial approximation for boundary factors. The Fourier series converge in mean square because there are finitely many factors and the individual coefficients are bounded by 1/n in magnitude.

The product of 1−αX over the signed roots has an integral power series at zero with constant one. Factoring it successively as a formal product of powers of 1−Xʲ gives integer exponents bⱼ, by matching the next coefficient at each step. The logarithmic derivative gives

$$
s_n=\sum_{j\mid n}j b_j,\qquad
\frac1n\sum_{k\mid n}\mu(k)s_{n/k}\in\mathbb Z.\tag{3}
$$

Here μ is the Möbius function. For all positive q we prove the following more general statement.

$$
U_q=\frac1q\sum_{a\mid q}\mu(q/a)u_a,\qquad
\|U_q\|_1\ge(1/(8\pi)-o(1))\log(P/q),\qquad 1\le q\le P^\gamma.\tag{4}
$$

Set T = P/q, \(v(n)=2\widehat U_q(n)\), and put

$$
A_q(n)=\frac1{qn}\sum_{a\mid q}\mu(q/a)(e^{an/P}-e^{-an/P}).
$$

When n is prime to q the divisors of qn split uniquely into the two parts. By (2) and (3),

$$
\sum_{k\mid n}\frac{\mu(k)}k\big(A_q(n/k)-v(n/k)\big)\in\mathbb Z.\tag{5}
$$

# 2. Selecting an interval and a progression

Take y > 1 satisfying

$$
\frac{e^y}{Py}=\frac{T}{(\log T)^4},\qquad I=[Ty,T(y+1)],\qquad f(x)=e^{x/T}/(qx).
$$

Here y is comparable to log P. Throughout I the exterior part of (5) equals f(n)+o(1), uniformly. Indeed the sum is the Möbius combination at qn. Apart from its leading positive term the divisor 1 costs O(1/(Py)) and divisor 2 contributes at most a constant times

$$
e^{y/2}/(Py)\le(\log T)^{-2}\sqrt{T/(Py)}.
$$

All further terms together are O(τ(qn) exp(y/3)/(Py)), which tends to zero by the elementary divisor bound τ(m) = m to power o(1), since qn is of order P log P. That bound follows by bounding each prime-power divisor count by the prime power to any fixed positive exponent, up to constants at the finitely many small primes.

Put K = floor(log T / √(log log T)) and let W be the product of primes at most K. By Chebyshev W = T to power o(1). Restrict to n in I congruent to 1 modulo W. Let J be their count, asymptotic to T/W. The proportion not coprime to q is o(1). Indeed each prime divisor above K excludes a fraction at most 1/K+1/J and there are at most log q divided by log K such divisors.

For each k prime to W at most J/k+1 progression members are divisible by k. Thus

$$
\frac1J\sum_{\substack{n\in I\\n\equiv1\bmod W}}\sum_{\substack{k\mid n\\k>1}}1/k
\ll \frac1{K\log K}+\frac{\log(P\log P)}J.
$$

For the first term use the Euler product for the sum of reciprocal squares of numbers with every prime divisor greater than K, excluding one. It is bounded by a constant times the sum of the reciprocal prime squares above K, which gives the stated bound by dyadic summation and Chebyshev.

We can assume \(D=\|U_q\|_1\) ≤ log T, or else (4) holds already. Since |v(n)| ≤ 2D the mean absolute contribution to (5) of v terms with k > 1 is o(1). Therefore, writing e(t) = exp(2πit) and averaging on the progression,

$$
\frac1J\sum_{n} e(f(n)-v(n))=1+o(1).\tag{6}
$$

# 3. Oscillation against every linear twist

On I we have

$$
f''(x)=\frac{f(x)}{T^2}\bigl(1-2T/x+2T^2/x^2\bigr)\asymp\frac{1}{T(\log T)^4}.
$$

The second derivative on the progression has acquired a factor W². Uniformly in real θ this gives

$$
\left|\frac1J\sum_n e(f(n)+n\theta)\right|
\ll \frac{W}{\sqrt T(\log T)^2}+\frac{(\log T)^2}{\sqrt T}
=T^{-1/2+o(1)}.\tag{7}
$$

For clarity, the second derivative estimate used here holds if a twice differentiable real phase has second derivative between δ and a fixed multiple of δ, with δ small and positive, on an interval of J consecutive arguments. Its first derivative crosses O(1+Jδ) unit intervals. In each, remove the portions where the derivative is within √δ of an integer, costing O(1/√δ) arguments by the lower derivative bound. On the rest the consecutive phase differences stay between that integer plus √δ and the next minus √δ and are monotone, after discarding at most two endpoints. Telescoping consecutive exponentials divided by e(difference)−1 costs O(1/√δ), since the reciprocals have constant real part and monotone imaginary part bounded by O(1/√δ). This gives O(J√δ+1/√δ) in total and proves (7).

# 4. Passing from Fourier coefficients to the logarithm

The measure ν with density \(2U_q\) has total variation 2D and Fourier coefficients v(n). Form the absolutely converging series of measures

$$
\eta=\sum_{j=0}^\infty\frac{(-2\pi i)^j}{j!}\nu^{*j},\qquad
\widehat\eta(n)=e(-v(n)),\qquad \|\eta\|_{\rm TV}\le e^{4\pi D}.
$$

Here the operation is convolution and the zeroth power is point mass at the identity. Inserting the Fourier representation into (6) and using (7) gives

$$
1-o(1)\le e^{4\pi D}T^{-1/2+o(1)}.
$$

This proves (4), hence (1). For a polynomial G giving u₁, Jensen's inequality and Parseval give

$$
\tfrac12(\|u_1\|_1+1/P)=\int\log^+|G|
\le\tfrac12\log(1+\|G\|_2^2),
$$

which gives the coefficient statement.

**Scope.** The Frobenius-pencil assignment supplied the prime and single-polynomial argument. The same arithmetic yields the simultaneous divisor combination (4), even for signed cyclotomic factors. These inequalities force variation. They provide no upper bound for the variation in terms of the degree tight enough to exclude an input at the Dobrowolski scale.
