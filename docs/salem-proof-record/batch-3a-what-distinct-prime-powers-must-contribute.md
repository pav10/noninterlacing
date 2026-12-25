# Salem campaign · Batch 3a · What distinct prime powers must contribute

**Status.** These necessary conditions hold for general units after [degree reduction](batch-2a-derivative-content-resultants-and-ramified-primes.md). Neither condition excludes a sequence attaining the order of Dobrowolski’s bound.

# The loss between distinct primes

Let F be the monic minimal polynomial of a non-torsion unit of degree d. Suppose no ratio of distinct conjugates is a root of unity. Write αᵢ for the conjugates and Fₐ for the polynomial with roots αᵢᵃ. Put

$$
H=\log d,\qquad h=\log H,\qquad L=\log M(F)\le C(h/H)^3,\qquad D_{a,b}=d(a+b)L-\log|\operatorname{Res}(F_a,F_b)|\quad(a\ne b).
$$

The constant C is fixed and d tends to infinity. Each Fₐ is irreducible of degree d since all powered conjugates are distinct. Its logarithmic measure is aL, so different indices give coprime polynomials.

**Proposition 1.** If S is any set of s primes with log p = (2+o(1))h uniformly and max pL = o(h), then

$$
\frac1{ds^2}\sum_{\substack{p,q\in S\\p\ne q}}D_{p,q}\ \ge\ (4-o(1))\frac{h^2}H-(1+o(1))\frac Hs .
$$

Take P = K H²/h with K fixed and any subset of lower relative density ρ > 0 among the primes of [P,2P]. For K sufficiently large depending on ρ, a positive proportion of its ordered distinct pairs satisfy

$$
\log|\operatorname{Res}(F_p,F_q)|\le d(p+q)L-dh^2/H .
$$

Indeed the prime number theorem gives s ≥ (ρK/2+o(1))H²/h². The mean is then at least twice the stated deficit for K large, whereas every D is at most 4CKdh²/H by integrality. The proportion may depend on C, K and ρ.

# Folded moments and proof

Define xᵢ = αᵢ/max(1,|αᵢ|)² and uⱼ = Σᵢ xᵢʲ. These moments are real by conjugation symmetry. Put

$$
v_a(n)=\frac{u_{an}}{\sqrt{dn}},\qquad v_{a,t}(n)=e^{-tn/2}v_a(n),\qquad n\ge1,\quad t>0.
$$

Only the damped sequences and finite restrictions are used as Hilbert vectors. Write Δₐ for the absolute discriminant of Fₐ.

**Lemma 1.** For every t > 0,

$$
\langle v_{a,t},v_{b,t}\rangle\le D_{a,b}/d+dt/2\quad(a\ne b),\qquad \|v_{a,t}\|^2\le-\log(1-e^{-t})+2aL-d^{-1}\log\Delta_a+dt/2.
$$

For z,w in the complex plane set x = z/max(1,|z|)² and y = w/max(1,|w|)². Then

$$
|1-x\bar y|\ge\frac{|z-w|}{\max(1,|z|)\max(1,|w|)}.
$$

There is equality when the moduli lie on opposite sides of one. Inside the disk the difference of the squared sides is (1−|z|²)(1−|w|²) ≥ 0. Inverting both points reduces the exterior case to the interior case. Also |1−rZ|²−r|1−Z|² = (1−r)(1−r|Z|²) ≥ 0 for |Z| ≤ 1 and 0 < r < 1. Expand −log|1−rZ| by its Taylor series with r = exp(−t), Z = xᵢᵃ times the conjugate of xⱼᵇ. Sum over ordered root pairs and divide by d. Different indices give the resultant. For equal indices use the discriminant off the diagonal and bound each of the d remaining terms by −log(1−r).

**Lemma 2.** For every prime p, the absolute resultant of F and Fₚ is a nonzero multiple of pᵈ. Indeed each elementary symmetric function of the pth powers is congruent modulo p to the pth power of the corresponding integer elementary symmetric function, hence to that integer itself. Thus Fₚ ≡ F modulo p coefficientwise. Evaluating at a root and taking its degree-d norm proves the assertion.

Take t = 1/(dH³). For the primes of Proposition 1 the two lemmas give

$$
\langle v_{1,t},v_{p,t}\rangle\le-(2-o(1))h,\qquad \max_{a\in S\cup\{1\}}\|v_{a,t}\|^2\le(1+o(1))H .
$$

By Cauchy–Schwarz the squared norm of the mean of the prime vectors is at least (4−o(1))h²/H. Subtract the diagonal upper bound (1+o(1))H/s and apply Lemma 1 to the remaining ordered pairs. The error dt/2 is negligible. This proves Proposition 1.

# A common direction on a restricted frequency interval

**Proposition 2.** Fix 0 < ε < 1/2. Let Y be any finite set of positive integers for which the sum of Euler’s totient over all distinct divisors of its members is at most d to the power 1−2ε. It may depend on F and S. For example Y may contain every integer through d to the power 1/2−ε. Set

$$
k=\lceil d/\sqrt h\rceil,\qquad I=\{1\le n<k:n\notin Y\}.
$$

There is a single real vector w supported on I with

$$
\|w\|^2\ll_\epsilon H,\qquad \sum_{n\in I}w(n)v_p(n)\le-(2-o(1))h\quad(p\in S).
$$

Consequently for some c depending only on ε,

$$
\frac1{s^2}\sum_{\substack{p,q\in S\\p\ne q}}\sum_{n\in I}\frac{u_{pn}u_{qn}}{dn}\ge c_\epsilon\frac{h^2}H-(1+o(1))\frac Hs .
$$

The off-diagonal sum uses the original prime moments. The common vector may include a cyclotomic correction. A single restricted pairing need not be bounded above by its full resultant deficit.

**Lemma 3.** For |Z| ≤ 1 and integer k ≥ 2 there are weights 0 ≤ aₙ ≤ 1 with

$$
\sum_{n=1}^{k-1}a_n\frac{\operatorname{Re}(Z^n)}n\le-\log|1-Z|+\frac{\log 2}k .
$$

Indeed multiply the Poisson kernel at radius t by the factor below, which is at most one.

$$
\frac{1-t^2}{1-2t\cos\theta+t^2}\left(1-\frac{2t^k(1+\cos(k\theta))}{(1+t^k)^2}\right).
$$

Its Fourier coefficient at n of absolute value below k equals (t to the power |n| minus t to the power 2k−|n|)/(1+tᵏ)². All other coefficients vanish, by multiplication of the geometric series. Subtract one and integrate against dt/(2t) from zero to one. The constant term gives −(log 2)/k and the coefficients of cos(nθ) equal

$$
\frac{a_n}{n}=\int_0^1\frac{t^{n-1}-t^{2k-n-1}}{(1+t^k)^2}\,dt\in[0,1/n].
$$

The unmodified Poisson kernel gives −log|1−exp(iθ)| after the same subtraction and integration, as follows by integrating the geometric series first to radius less than one. This proves the boundary inequality. Poisson extension gives the disk inequality, since the boundary logarithm is integrable and has the displayed harmonic extension.

**Proof of Proposition 2.** The input for deleting Y is the one-sided Ramanujan matrix estimate in [Kolpakov, 19 December 2026, equation (3)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/a-bound-on-the-negative-angular-overlap.md#a-one-sided-estimate-for-ramanujan-sums). We give the deduction explicitly. For nonempty Y let R consist of all products of a divisor of a member of Y with an integer through d to the power ε/2. Then Σ over R of φ(q) is O(d to the power 1−ε), by φ(qt) ≤ tφ(q). Write c_q(n) for the sum of the nth powers of the primitive qth roots of unity and set

$$
U_{qn}=\frac{c_q(n)}{\sqrt{\phi(q)n}}\quad(q\in R,\ n\le d),\qquad V=U|_Y.
$$

The cited estimate with N = d and σ = 2ε gives

$$
\|U\|\ll\sqrt H,\qquad \|(Vx)_+\|^2\gg_\epsilon H\|x\|^2 .
$$

Here the restriction is to columns, and the positive part is entrywise. Minimize half the squared positive-part norm plus the inner product of x with the restriction of v₁ to Y. This differentiable function is coercive. At the minimizer the derivative and comparison with zero give, with f = (Vx)₊,

$$
V^{\mathsf T} f=-(v_1)_Y,\qquad \|x\|\ll_\epsilon H^{-1/2},\qquad \|f\|\ll_\epsilon1.
$$

Indeed Lemma 1 at t = 1/(dH³) bounds the norm of v₁ through d by O(√H). Use the nonnegative real weights b_q = f_q √(d/φ(q)) on the primitive qth roots. Their total mass b satisfies

$$
b=\sum_q b_q\phi(q)\ll_\epsilon d^{1-\epsilon/2} .
$$

The moment vector z = v₁ + Uᵀf through d is zero on Y and has squared norm Oε(H). For empty Y take z = v₁, b = 0. No rounding is necessary because each primitive orbit has its own nonzero integer resultant against Fₚ.

Apply Lemma 3 to the folded roots of F and the additional weighted roots of unity against the folded roots of Fₚ, using Lemma 1’s distance comparison. The additional primitive orbits have logarithmic measure zero and nonnegative log resultant. By Lemma 2,

$$
\sum_{n<k}a_n z(n)v_p(n)\le L+(1+b/d)pL-\log p+(d+b)\log(2)/k=-(2-o(1))h.
$$

Thus w(n) = aₙz(n) on I works. Cauchy–Schwarz bounds the squared norm of the mean of the restricted vectors from below by cεh²/H. Lemma 1 at t = 1/(dH³) bounds each restricted squared norm by (1+o(1))H. Subtract the diagonal to finish.

**Scope and attribution.** The folded kernel, finite-frequency test and cyclotomic deletion belong to the cited angular line of work. The propositions give the loss required on distinct pairs, keeping the diagonal subtraction explicit, and the restricted version uses a real weighted correction. The two lower bounds can come from different pairs. Neither one proves that the angular contribution is small for an actual algebraic integer.
