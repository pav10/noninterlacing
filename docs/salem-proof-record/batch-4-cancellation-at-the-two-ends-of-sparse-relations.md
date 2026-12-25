# Salem campaign · Batch 4 · Cancellation at the two ends of sparse relations

**Mathematical report, 20 December 2026. Neither target is resolved.** This batch tested exact cancellation of sparse sums of powers. The new information is a limit law at the ends of a Salem relation and a quantitative exclusion of simple decompositions of sparse returning words. Both are necessary properties of a hypothetical small-measure sequence. Neither implies the existence of that sequence.

# Target test

Let α be a nontorsion algebraic unit of degree d, L = log M(α), H = log d and h = log H. For m = d² take two independent lists of j = ⌊m/H²⌋ indices below m, with repeats. If Mⱼ is their probability of equal sums of powers, embedding boxes give

$$
-\log M_j\le mL+O(d\log m).
$$

An unrestricted improvement would follow from a uniform lower bound on −log Mⱼ divided by m(h/H)³ tending to infinity. At L = O((h/H)³), conditioning on equality costs o(j) in log probability. Permutation matches alone cost at least (2h+1+o(1))j. The proof in 4a gives the precise comparison.

# What was proved

**[4a. Arbitrary interior prescriptions](batch-4a-exact-returns-and-prescribed-sparse-ternary-multiples.md)**

The proofs from the cited critical pressure theorem apply to all units with L → 0. Above the critical count, a bounded number of exact signed marks amid any fixed multiple of 1/L specified positions has its unconditioned probability to relative error o(1) for almost every translation. With Poisson counts the comparison holds at specified interior positions without translating them. For ternary coefficients we prove the corresponding existence and counting result. The probability assertions have distinct hypotheses in the three models.

**[4b. An exact law at the Salem edge](batch-4b-exact-edge-law-for-salem-relations.md)**

Let λ be Salem, L = log λ → 0, c > 1 fixed and d log(6n) = o(nL). Let Y = Σ Xⱼ λ⁻ʲ for 1 ≤ j ≤ n, where the digits are independent differences of Poisson variables of mean cL/2. Uniformly for signed sums w of boundedly many powers λᵏ with 0 ≤ k ≤ T/L, T fixed,

$$
\frac{\Pr(Y=w)}{\Pr(Y=0)}=F_c(w)+o(1),\quad F_c(y)=\frac{\int_{\mathbb R}\cos(xy)e^{-cA(x)}\,dx}{\int_{\mathbb R}e^{-cA(x)}\,dx},\quad A(x)=\int_0^1\frac{1-\cos(xu)}u\,du .
$$

This is exact equality in the field on the left and just a real evaluation on the right. The proof compares the torus to a real Gaussian average, then forces equality by adding a random end block. In particular F꜀(1) = 1−1/c and F꜀ is strictly positive on the whole real axis. The result also forces any character of total phase defect O(1/L) on the past to approximate one real exponential uniformly on the next T/L sites. This proof is independent of the external pressure estimate.

**[4c. Ternary coefficients at both ends](batch-4c-two-prescribed-ends-with-genuine-ternary-digits.md)**

For independent ternary digits with nonzero probability cL and fair signs, the joint ratio for two prescribed end blocks converges to the product of the two real formulas for almost all lengths in [N,2N]. The proof uses a two-dimensional comparison valid for arbitrary phase offsets. For every N with d log(6N) = o(NL), one may prescribe any bounded number of signs and all remaining zeros in the two end blocks of length ⌊T/L⌋ each. The number of ternary multiples of length N with those ends and (c+o(1))NL nonzeros reaches the leading binomial exponent

$$
\exp\big((c+o(1))NL\log(1/L)\big).
$$

**[4d. No returning proper prefix](batch-4d-sparse-ternary-multiples-without-a-returning-proper-prefix.md)**

If also L log d → 0 and the two outermost digits are nonzero, the same count is achieved with no proper nonempty prefix vanishing. To pass from almost all lengths to every length, overlap two words at opposite prescribed signs. This preserves the prefix condition. It does not assert that every interval is free of returns.

**[4e. No proper interval returns and a restriction on interlaced terms](batch-4e-a-fourth-order-comparison-excludes-simple-splittings.md)**

For arbitrary units with √L log d → 0 and log(1/L) = O(log log d), take N the floor of d times L to the power −5/2. With the ternary law above, conditional on an exact return, outside probability exp(−Ω(dL)), no nonempty proper consecutive section of the ordered nonzero terms vanishes. Moreover there is no split into complementary returning sets of positions with at most δ/L runs of color and at least d positions of each color, for some δ > 0. This probability bound is independent of the critical pressure theorem.

The key comparison replaces the ternary characteristic function by the normalized Fourier series with coefficients a to the power k², where a = cL/(2(1−cL)). Its error in log probability is O(NL⁴) = o(dL). The parity separation of the doubled series gives diminishing increments of the negative log return probability. A long run followed by the first sites of the other color then costs order dL in excess of a single return.

# Decision

Close the proposed contradiction from a bounded number of prescribed edge digits or forced splitting into a few long pieces. At this scale one can prescribe both ends, and typical sparse relations survive the stated splitting tests. General interlaced subcollections can still vanish. We have no theorem forcing them or showing that their presence yields the lower bound in the target test. These results concern a sequence tending to one and do not exclude an individual Salem number below Lehmer’s number.

[Previous batch and its six proofs](batch-3-prime-power-cross-resultants-and-exact-trace-prediction.md) · [Earlier proof ledger](smallest-salem-number-proof-ledger.md). The arguments were checked algebraically, with no numerical run or external peer review.

# Parallel checks

**[4f. Simultaneous modular mixing and auxiliary tests](batch-4f-simultaneous-modular-mixing-and-auxiliary-tests.md)**

For any modulus q with j/(dq² log d) tending to infinity, the difference of the two random list sums is asymptotically uniform pointwise, with relative error o(1), on the image of multiplication by α−1 modulo q. The estimate includes ramified prime powers. At the stated list length this gives a lower bound (1/2−o(1))d log d on −log Mⱼ, which is too small for the target. The same note gives the sublist count, norm gap, phase, quotient and rank tests, and identifies the inference that fails in each.
