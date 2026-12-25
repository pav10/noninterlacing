# Salem campaign · Short representatives of powers over a full modular period

**Completed test of the arithmetic lifting step.** This is a restriction on individual integral representatives of powers at arbitrary exponents, including exponents separated by more than a full period. It gives no lower bound beyond Dobrowolski. It uses no numerical computation.

# 1. The counting theorem

Let λ be a Salem number of degree d, L = log λ, A = ℤ[λ], and let τ be the field involution taking λ to its inverse. It preserves A. Let ε > 1 generate the positive elements of A satisfying uτ(u) = 1, with positivity at the real embedding λ > 1. Write λ = εᵃ. Existence is proved below.

Fix integers q ≥ 3, D ≥ 1 and a real B ≥ 1. Call j a hit if some integral P of degree at most D and coefficient Euclidean norm at most B satisfies

$$
P(\lambda)\equiv\lambda^j\pmod{qA}.
$$

Let m be the least positive integer with εᵐ equal to either sign of one modulo qA, put b = gcd(m,a), and put T = m/b. Thus T is the period of the powers of λ modulo signs. Define

$$
U=\log(B\sqrt{D+1}),\qquad V=\log B+\frac{DL}d+C+\frac12\log\left(1+\frac{(D+1)(\log(2d)+L)}d\right),
$$

where C is an absolute sufficiently large constant. Assume

$$
\log q>\log 2+2\min\{U+DL/d,V\}.
$$

Then **every** such representative has value ±εᵏ, with

$$
-aU/L\le k\le aD+aU/L,\qquad k\equiv aj\pmod m.
$$

Consequently, for the number N of hits in any T successive integers,

$$
\min(T,D+1)\le N\le\min\left(T,1+\left\lfloor\frac{a}{b}\left(D+\frac{2U}L\right)\right\rfloor\right),\qquad m\ge\frac{ad\log(q/2)}L.
$$

In particular the proportion of hits satisfies

$$
\frac NT\le\frac{DL+2U+L}{d\log(q/2)}.
$$

One may use the simpler explicit hypothesis q > 2B²(D+1) exp(2DL/d) without the absolute constant. The estimate involving V is useful for moduli polynomial in log d.

# 2. Norm control

For each embedding with z the image of λ let M(z) = max(1,|P(z)|). Direct Cauchy–Schwarz gives

$$
\frac1d\sum_z\log M(z)\le U+DL/d.
$$

We prove the second bound V. Write W for the d−2 roots on the unit circle and sₙ for their nth power sum. For r₀ = exp(−1/d) expansion of the logarithm gives

$$
\sum_{n\ge1}\frac{r_0^n|s_n|^2}n=-\sum_{z,w\in W}\log|1-r_0z\bar w|\ll d(\log(2d)+L).
$$

Indeed the diagonal costs O(d log(2d)). Off the diagonal use |1−r₀v| ≥ √r₀ |1−v| for unit v. The product over the ordered distinct pairs in W is at least (2λ) to the power −4d, since the full absolute discriminant is a positive integer and each omitted distance is at most 2λ.

Put t = exp(−1/(D+1)). On every dyadic interval [K,2K) with K ≥ d the sum of |sₙ|² is O(Kd(log(2d)+L)). Indeed the Fejér sum at order 4K (round K to an integer) dominates half the unweighted sum on this interval. Its kernel is bounded by an absolute constant times the Poisson kernel of radius exp(−1/K), by the sine formula. This Poisson kernel is at most O(K/d) times the kernel at radius exp(−1/d), pointwise by the explicit Poisson formula. Summation over W × W at the latter radius gives O(d²(log(2d)+L)), using the energy estimate at radius exp(−1/(2d)) and n exp(−n/(2d)) = O(d). The energy proof works unchanged at 2d. This proves the dyadic estimate.

Let ρ be the mean of the normalized Poisson kernels centered at the points of W with radius t. Parseval yields

$$
\int\rho^2=1+\frac{2}{(d-2)^2}\sum_{n\ge1}t^{2n}|s_n|^2\ll 1+\frac{(D+1)(\log(2d)+L)}d.
$$

For n ≤ d use the original energy and n exp(−2n/(D+1)) ≤ O(D+1) exp(−n/d) on this range. For larger n use the dyadic estimate and sum K exp(−2K/(D+1)) over K = d,2d,4d,…, which is O(D+1).

By subharmonicity of log max(1,|P|) on the disk of radius 1/t, the average of log M over W is at most the integral of ρ log max(1,|P(eⁱˣ/t)|) against normalized circle measure. For f = max(1,|P(eⁱˣ/t)|), Jensen applied to f²/ρ and then to ρ, both with probability density ρ, gives

$$
\int\rho\log f\le\tfrac12\log\int f^2+\tfrac12\log\int\rho^2,\qquad \int f^2\le1+e^2B^2.
$$

The two real roots contribute at most 2U + DL before division by d. The excess log(D+1)/d can be absorbed into the absolute constant for D+1 ≤ d². For larger D the ordinary-root bound is weighted by (d−2)/d, saving log(1+(D+1)(log(2d)+L)/d)/d. The remaining excess is at most log d/d. This gives V.

# 3. Lifting and counting

For a hit, y = P(λ) satisfies yτ(y)−1 ∈ qA. The absolute norm of this difference is at most

$$
2^d\prod_z M(z)^2
$$

because τ permutes the embeddings. The hypothesis makes this strictly less than qᵈ. A nonzero member of qA has absolute norm at least qᵈ. Therefore yτ(y) = 1.

At the ordinary embeddings τ is complex conjugation. Thus every element u satisfying that unit equation has absolute value one at all ordinary places and reciprocal real values at the two remaining places. The logs of the positive such units form an additive subgroup of the line. A bounded log interval contains only finitely many of them, since all embeddings are bounded and A is a lattice in its real embedding space. The subgroup contains L > 0, so it is cyclic with a least positive generator. This proves the assertion about ε and yields y = ±εᵏ. Applying the real bounds |P(λ)| ≤ exp(U+DL) and |P(λ⁻¹)| ≤ exp U gives the stated interval for k.

The quotient A/qA is finite and ε is a unit there. In the group of units modulo signs it has order m. Hence k ≡ aj modulo m, and each k divisible by b determines just one j modulo T. Counting multiples of b in the interval proves the upper bound. The monomials through D give the lower bound. Finally εᵐ minus the sign to which it reduces is a nonzero member of qA, of absolute norm at most 2ᵈ exp(mL/a). This proves the bound on m. Dividing the count by T and using b ≤ a gives the proportion asserted above.

# 4. Scope at the target scale

For a hypothetical Salem sequence with L comparable to (log log d/log d)³, take D = d, B = (log d)ᵝ for fixed β ≥ 0 and q ≥ (log d)^(1+2β+η), η > 0 fixed. Then V gives the strict norm test for large d. The proportion is O(L/log log d), while 2U/L = o(d). When a = b the hit count is (1+o(1))d, matching the forced monomials. No assumption a = b is needed for the proportion estimate.

The obstruction is that Frobenius gives residue identities and does not give a dense family of representatives with these coefficient bounds. The order estimate is a lower bound only. Neither argument forces more than D+1 hits. The proof concerns a Salem field, where the norm-one group has rank one. Several expanding places invalidate this rank argument.

# 5. Relation to arithmetic tensor geometry

The [manuscript](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/build/main.tex) proves a two-error bound for a product of shared indices. Its rank theorem requires a prescribed target, a dyadic approximation, a divisible error and a small Frobenius-norm error. An exact modular identity with integral approximant and zero real error at an identity matrix already forces full rank by reduction. The archimedean transfer theorem requires a cheaper approximation at other embeddings with total weighted precision at least H/g⁴ in the paper’s notation. The finite-prime theorem requires a polynomial family with bounds on complex specializations and superpolynomial Q/P. A congruence of powered roots supplies neither input.

The argument above instead uses the involution to turn a congruence into an equality. It closes a specific representation test without a tensor transfer theorem. It does not establish a Salem gap or an unrestricted asymptotic improvement. [Previous campaign report](audited-mathematical-report-batches-3-5.md).
