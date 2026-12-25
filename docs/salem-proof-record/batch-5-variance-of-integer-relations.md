# Salem campaign · Batch 5 · Variance of integer relations

**Completed mathematical report, 20 December 2026. Neither target is resolved.** This batch tested whether the fluctuations of a discrete Gaussian on integer relations could exclude every near-Dobrowolski sequence. It identifies exactly where a proposed variance bound would have to use more arithmetic than the comparison classes below.

# What would have to be excluded

Let α be a nontorsion algebraic unit of degree d, L = log M(α), g = (log log d/log d)³ and m = d². Weight each integer relation Σ xᵢ αⁱ = 0 on m positions by qᴿ, R = Σ xᵢ². Denote the partition sum by Z(q).

**[5a. The necessary jump and its parity formula](batch-5a-a-necessary-variance-jump-and-its-parity-formula.md)**

On any hypothetical sequence with L = O(g), using the cited critical pressure theorem for the arbitrary-unit case,

$$
\frac{\log Z(cL/2)}{mL}\to(c-1)_+,\qquad
\max_{L/4\le q\le L}\frac{\operatorname{Var}_q R}{mL}\to\infty.
$$

The divergence occurs at some 2q/L → 1. A uniform variance bound there would prove the unrestricted improvement. For two independent relations, their sum and difference become independent given their common parity class modulo twice the lattice. This gives an exact sum of squares for all the energy covariances. The excess must come from distinct sites.

# Testing the weakest step

**[5b. Genuine principal polynomial ideals](batch-5b-exact-shift-invariant-variance-counterexamples.md)**

A squarefree monic reciprocal cyclotomic product of degree d at m = d² has variance divided by mq tending to infinity at small q, though below the specified scale. A separate construction using two primes and repeated cyclotomic factors gives divergence with q comparable to g and d log m = o(mq), at a different width. The proof bounds the number of occupied residue classes by the root multiplicity and uses the two classes to identify each position. The examples have log measure zero and do not belong to the target class.

**[5c. Sharp jumps and nearby complex zeros](batch-5c-sharp-jumps-with-near-shift-or-modular-constraints.md)**

At m = d² and q ∼ g/2 a saturated integer kernel can have variance of order (mg)² even with every consecutive block of d defining columns unimodular and the stated prefix image bounds. A second saturated example preserves all but one equation under a shift. There the variance is asymptotic to (mg)²/4, and the partition sum has a zero at angle asymptotic to π/(mg). The latter calculation also holds for a fully shift-invariant congruence kernel without saturation.

**[5d. Positive bounds that do hold](batch-5d-deletion-covariance-and-the-full-interval.md)**

The covariance of the energy at one coordinate with occupancy at another is nonnegative. It equals the loss of mean energy on deleting the second coordinate times its probability of being zero. Summing over pairs on their own translated intervals costs O(mq). A related average over random deletions also costs O(mq). The proposed comparison to all pairs measured on the full interval fails for the second model of 5c by a factor of order mg.

# Decision

Close the proposed uniform bound based on parity duplication, unimodularity, or deletion averages alone. The examples distinguish those properties from the required irreducible nontorsion setting with exact shift closure and the specified activity and width. They supply no counterexample in that setting. None of the tested comparisons proves that a sharp transition is impossible for an actual small-measure unit.

[Batch 4 and its six notes](batch-4-cancellation-at-the-two-ends-of-sparse-relations.md) · [Batch 3 and its six notes](batch-3-prime-power-cross-resultants-and-exact-trace-prediction.md). These are algebraic arguments, without a numerical run or external peer review.
