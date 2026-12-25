# Salem campaign · Conductor bounds for exchanges and strict witnesses

**Decision.** At one step above the global minimum, even the smallest possible maximum conductor changed by an improving exchange is unbounded over starting corrections for a fixed polynomial. The construction uses four binomial factors. In contrast, the conductors of a strict final pair have an effective bound depending on the polynomial. Neither fact forces a strict pair to exist.

# 1. Objective and quantifiers

Fix a genuine trace −1 Salem number of trace degree d with ordinary angles 0 < t₁ < ⋯ < t_{d−1} < 1/2 in turns. For disjoint squarefree products G,C of monic real cyclotomic trace factors let D count G angles minus C angles through t, S count ordinary angles through t and E = D−S. Use degree difference d−1, root-sum difference in {−2,−1,0} and D(tᵢ) = i. These are the [previous exchange conditions](global-whole-orbit-replacements-for-trace-1.md). Set

$$
M=\max_{0\le t\le1/2}\max\{-E(t),E(t)-1\}.
$$

The class is nonempty by the [node construction](exact-node-matching-and-a-quantitative-obstruction-between-nodes.md). Its integer minimum m is attained, and zero means strict alternation. A changed conductor is one whose signed indicator in G minus C changes, including removal. We never assume an example with s arbitrarily close to one exists.

# 2. Unbounded conductors are sometimes necessary even for a one-step improvement

**Theorem.** For every integer B ≥ 2 there is a feasible pair with M = m+1 such that every feasible improvement changes a conductor exceeding B. An improvement exists and can be made with four binomial factors.

**Proof.** Fix an optimal pair P with count error E₀. Partition [0,1/2] at its jumps, all Salem nodes, both endpoints and all angles of conductor at most B. In every open cell choose two points x and y so that the entire new list, the ordinary angles and 1 are rationally independent. This is possible by avoiding countable rational spans successively. Independence for the ordinary angles follows by exponentiating a relation and sending any selected conjugate to s by a Galois automorphism. Every other chosen conjugate has unit modulus after this automorphism because no inverse pairs were chosen. Taking moduli kills each coefficient.

For odd n ≥ 3 write Aₙ for the monic trace polynomial on angles j/n, 1 ≤ j ≤ (n−1)/2. Its lift is (1−zⁿ)/(1−z), so it is squarefree, comprises full orbits and has root sum −1. A_{n+2}/Aₙ contributes degree one and count

$$
b_n(t)=\lfloor(n+2)t\rfloor-\lfloor nt\rfloor\in\{0,1\}.
$$

Choose odd N and then odd H congruent to −1 modulo all odd primes through B and every odd prime divisor of an old conductor. For H also include every prime divisor of N(N+2). This makes the four indices pairwise coprime and their nontrivial divisors exceed B and avoid old conductors. Kronecker density along these progressions lets us prescribe both bits zero at each tᵢ, bits (1,0) at every x and (0,1) at every y. Indeed the two alternatives for the fractional part of nt are separated at 1−2t, with both open choices nonempty.

Multiply G/C by

$$
A_{N+2}A_H/(A_N A_{H+2}).
$$

The degree and trace differences are unchanged. Its count contribution g = b_N−b_H vanishes at the nodes, is bounded by one in absolute value and takes both extreme signs in every cell. Thus the new defect is at most m+1 and equals m+1 by testing a cell attaining an extreme of E₀. For m = 0 every cell has E₀ equal to zero or one, so the same conclusion holds.

Suppose an improvement changes only conductors at most B, adding count δ. That identical change is feasible on P because all added factors have larger conductors, and the degree, trace and node constraints agree. Both E₀ and δ are constant on each open cell. The two tests on that cell give

$$
-m\le E_0+\delta+1\le m+1,\qquad -m\le E_0+\delta-1\le m+1.
$$

Hence 1−m ≤ E₀+δ ≤ m everywhere on the open cells. This is impossible for m = 0. Otherwise it improves P by at least one, with all partition points included by right continuity and the final value zero. This contradicts optimality. Removing the added ratio returns P, and the lifted ratio has just four binomial factors. The indices can also be taken beyond any prescribed moment prefix. ∎

This theorem concerns the conductors touched by the exchange. It does not require large newly introduced conductors, since the inverse move only deletes factors. Nor does it exclude dependence on the current pair or its cell lengths.

# 3. Effective bound on every strict final pair

**Claim.** For the fixed input, every strict pair has all conductors below an effectively computable bound. This proof uses only one irrational ordinary angle for the crucial separation.

Write A₀ = 2(d−1). Express the reciprocal lift ratio as a product of (1−zⁿ)^{uₙ} with finitely supported integral exponents by cyclotomic factorization. Use ψ(x) = {x}−1/2 away from integers. Counting roots of unity, including half the lifted endpoint multiplicity at angle zero, gives off the jumps

$$
E(t)=A_0t-S(t)-\sum_n u_n\psi(nt).
$$

Indeed the degree sum is Σ n uₙ = A₀, and the net multiplicity at z = 1 is Σ uₙ. When strict, D is between 0 and d on the half-circle. Thus the odd periodic sawtooth sum has circle norm at most d. Its positive Fourier coefficients times −2πi are

$$
c_j=\sum_{n\mid j}(n/j)u_n,\qquad \|c\|_2\le\sqrt2\,\pi d.
$$

If k is the support size, inversion gives uₙ = Σ_{r|n} μ(r)c_{n/r}/r. On the support the terms r ≤ k have combined norm at most (1+log k)‖c‖₂ by the triangle inequality. The tail at each coordinate has modulus at most ‖c‖₂/√k by Cauchy–Schwarz. Consequently

$$
\sqrt{k}\le\|u\|_2\le(2+\log k)\sqrt2\,\pi d.
$$

This bounds k by an effective K since √k/(2+log k) increases for k > 1 and tends to infinity. Cauchy–Schwarz then gives an effective W ≥ Σ|uₙ|.

**Excluding a large gap.** Fix integer A ≥ 1. Suppose the low indices are at most A, with a nonempty high part at indices ≥ B > A. Omit the high part in the formula for E to obtain Eₗ. Partition the half-circle at all ordinary angles, the endpoints and all j/n for n ≤ A. Let N count open cells and η be their minimum length. On each cell Eₗ has half-integer intercept and the same integral slope

$$
h=A_0-\sum_{n\le A}nu_n,\qquad |h|\le H=A_0+AW.
$$

Take γ positive and at most 1/2 and at most the distance from ht₁ to the half-integer lattice for every nonzero integer h with |h| ≤ H. This is effective by irrationality and finite approximation. Put r = min(η/2,γ/(4H)). Choose an integer

$$
B>\max\{A,4W/(r\gamma),4\pi^2NW\}.
$$

On any interval the integral of the omitted sum has modulus at most W/B since full periods of each sawtooth integrate to zero. On the adjacent length-r intervals either side of t₁, the actual averages therefore differ from the corresponding one-sided limits of Eₗ by less than γ/2, including the slope error Hr/2. Since E takes values zero or one and Eₗ jumps down by one at t₁, its left limit differs from one by less than γ/2. The separation defining γ forces h = 0, and the left limit is exactly one.

The remaining jumps of Eₗ are integral. Hence Eₗ is constant and integral on each cell. Averaging there gives distance at most W/(Bη) < 1 from [0,1], so Eₗ is also binary. Consequently

$$
\int_0^{1/2}(E-E_\ell)^2\,dt=\int_0^{1/2}(1-2E_\ell)(E-E_\ell)\,dt\le NW/B<1/(4\pi^2).
$$

But the omitted sawtooth sum has a first nonzero positive Fourier coefficient of modulus at least 1/(2π) by its first nonzero integer exponent. Parseval, conjugate symmetry and odd reflection force its half-circle squared norm to be at least 1/(4π²). This contradiction excludes the gap.

Start A = 1 and iterate A ↦ B(A) at most K times. Whenever larger indices remain, at least one occurs strictly between the old and new cutoffs. Thus all indices are bounded. Every conductor in a reduced pair divides some index, proving the claim.

**Stopping point.** If a positive residual violation is allowed, the adjacent averages no longer pin the left limit to one. The argument bounds strict witnesses but supplies no existence theorem. Neither proof assumes a special prime or an additional rate of convergence.
