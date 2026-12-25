# Salem campaign · Exact saturation of short modular representatives

**Completed mathematical report.** In the following range every short representative is literally a signed monomial. This sharpens the [previous full-period theorem](short-representatives-of-powers-over-a-full-modular-period.md) and removes the primitivity restriction. Neither target is resolved.

# Theorem

Take a nontorsion algebraic unit α of degree d tending to infinity, F its reciprocal minimal polynomial, L = log M(F) tending to zero, H = log d. Assume no distinct conjugates have root-of-unity quotient, automatic for Salem numbers by moving a collision to the unique exterior conjugate. Let t,B ≥ 1, 1 ≤ D ≤ td, q a positive integer, and suppose

$$
B^2 t^2 H L=o(1),\qquad q/(B^2tH)\to\infty.
$$

For all sufficiently large inputs every integral polynomial P of degree at most D and Euclidean coefficient norm at most B satisfying

$$
P(\alpha)\equiv\alpha^j\pmod{q\mathbb Z[\alpha]}
$$

for any integer j is a signed monomial. The hit count modulo the order of α up to signs is exactly D+1. That order exceeds D since for 1 ≤ k ≤ D the absolute norm of αᵏ ± 1 is at most 2ᵈ exp(DL) < qᵈ. The monomials themselves give every listed class.

At L = O((log H/H)³), take t = 1, B = Hᵝ for any fixed 0 ≤ β < 1 and q ≥ H^(1+2β+η) for fixed η > 0.

# Lemma 1. Simultaneous evaluation

For a ≥ 1 integral with aL ≤ 2/t, let zᵢ be all ath powers of conjugates, Mᵢ = max(1,|zᵢ|), xᵢ = zᵢ/Mᵢ², r = exp(−1/(D+1)), uₙ = Σᵢ xᵢⁿ. Then

$$
\sum_{n\ge1}r^n|u_n|^2/n\le d\log(1/(1-r))+2daL+d^2/(2(D+1)).
$$

Expand the logarithm of |1−r xᵢ conjugate(xⱼ)| with a minus sign and sum. Diagonal terms cost at most log(1/(1−r)) each. Off the diagonal use

$$
|1-rx_i\bar x_j|\ge\sqrt r|1-x_i\bar x_j|\ge\sqrt r\,|z_i-z_j|/(M_iM_j).
$$

The first inequality follows by squaring. For the second there is equality across the unit circle. Inside, the squared difference is (1−|zᵢ|²)(1−|zⱼ|²), and inverting both points handles the exterior. The polynomial Fₐ on the distinct powered roots has nonzero integral discriminant, and Σ log Mᵢ = aL, giving the bound.

Let ρ be the mean of the probability Poisson kernels centered at r xᵢ. Parseval and n rⁿ ≤ D+1 give

$$
\int\rho^2=1+2d^{-2}\sum_{n\ge1}r^{2n}|u_n|^2\ll 1+(D+1)(\log(2D+2)+aL)/d\ll tH.
$$

Here t is at most polynomial in H by the classical Dobrowolski bound. Set P* = XᴰP(1/X). Let f be the maximum of one and the moduli of P and P* at radius 1/r, so ∫f² ≤ 1+2e²B² by Parseval with normalized circle measure. At exterior points use |P(zᵢ)| = Mᵢᴰ |P*(xᵢ)| by real coefficients. Subharmonicity on the disk of radius 1/r and Jensen applied to f²/ρ and to ρ under probability density ρ give

$$
\frac1d\sum_i\log^+|P(z_i)|\le DaL/d+\int\rho\log f\le 2+\tfrac12\log\int f^2+\tfrac12\log\int\rho^2.
$$

# Lemma 2. Two exact vanishing steps

Put R = PP*−Xᴰ. Inversion permutes the conjugates and their product has modulus one. Thus Lemma 1 gives

$$
|N(R(\alpha^a))|\le 2^d\prod_i\max(1,|P(z_i)|)^2\le(C B^2tH)^d.
$$

The involution α ↦ α⁻¹ preserves ℤ[α], so R(α) belongs to qℤ[α]. Any nonzero member has absolute norm at least qᵈ. Taking a = 1 forces R(α) = 0, hence F divides R integrally.

Now for every prime p in [1/(tL),2/(tL)], F(αᵖ) belongs to pℤ[α] by Frobenius. So does R(αᵖ). Since p/(B²tH) tends uniformly to infinity the same norm argument forces R(αᵖ) = 0. Each Fₚ is irreducible of degree d because its d roots are distinct conjugates. The Fₚ are different by their log measures pL. There are more than 2t such primes eventually by the prime number theorem since t²L log(1/(tL)) tends to zero by Dobrowolski and the hypothesis. Hence R of degree at most 2D vanishes identically. In P(X)P(1/X) = 1 the coefficient at the positive difference of the extreme occupied sites would be a nonzero endpoint product. Thus only one site occurs and its coefficient is ±1.

# Covering and decision

The number of all short residues is at most the binomial coefficient with upper index 2(D+1)+⌊B²⌋ and lower index ⌊B²⌋, since integral vectors of squared norm at most B² have absolute coefficient sum at most B². Count positive and negative parts by stars and bars. In the displayed example its logarithm is O(H^(1+2β)), whereas the quotient has log size d log q. Generic covering gives no lower bound on the particular orbit.

The period assignment and the main analysis independently found the second vanishing step. The covering and sparse assignments tested the lower-bound mechanisms. The exact classification still permits hypothetical small-measure inputs. We did not force an additional hit, and no claim is made for all larger B. No numerical experiment was used.
