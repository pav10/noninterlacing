# Salem campaign · Batch 1 · Report on periodic characters and Fourier corrections

**Batch closed · 20 December 2026. Neither unrestricted target was reached.** Six focused checks tested whether the two real Salem roots could generate a periodic character of unusually low cost. Local gluing fails. The strongest result is a lower bound that survives subtraction of many Fourier modes, including modes chosen after seeing the character. It quantifies why concentrating the correction into the largest modes does not work.

# The test and what it would exclude

Let F be a Salem minimal polynomial of degree d, λ its exterior root, L = log λ, and S the forward cyclic shift on N entries. A periodic character y is a solution of F(S)y = 0 in (ℝ/ℤ)ᴺ. Its action in turns is

$$
\Delta(y)=\sum_{j=0}^{N-1}(1-\cos(2\pi y_j)).
$$

The target of this batch was the asymptotic question for Salem numbers. Put g(d) = (log log d/log d)³. Fix any constant C and suppose there are arbitrarily large degrees with L ≤ Cg(d). At a prime period N with d log(6N) ≤ NL², the [existing pressure bound, equation (7)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-nuclear-norm-of-phase-translates-at-critical-pressure.md) rules out a nonconstant orbit of cost O(1/L) along that sequence. A construction for every such input would therefore rule out the sequence. Doing so for every C would force L/g(d) to diverge over Salem numbers. This would still leave the general algebraic-number version and the exact Salem minimum as separate questions.

The candidate pulse is the periodization of a times λ to the power −|j|, with a fixed small positive amplitude. Its cost is O(1/L), and it satisfies the real second-order recurrence off one site. The first test was whether the error at that site could become an integer recurrence error for F. It cannot. A second test allowed distributed corrections and asked if they could be confined to a small collection of Fourier modes.

# The main proof and counterexample

**[A. Action after removing Fourier modes](batch-1a-periodic-salem-characters-after-removing-fourier-modes.md)**

For L tending to zero, prime N with d log(6N) ≤ NL² and any nonconstant periodic character y, let P be any real vector on the cycle with at most O(d) nonzero Fourier coefficients and norm bounded by a fixed power of N. Then

$$
\boxed{\quad 6L\,\Delta(y-P)\ge \log(1/L)-O(1).\quad}
$$

The constants in this corollary can depend on the fixed rank and norm bounds. The general theorem prices each removed coefficient separately. It applies before or after rounding y−P modulo one. In particular every polynomially bounded lift has squared energy at least (log(1/L)−O(1))/(12π²L) outside any conjugation-invariant set of O(d) frequencies. Ranking the coefficients by size first is allowed.

Each removed mode is represented by a pair of Gaussian coordinates. The Gaussian translation realizes its cyclic shifts with bounded translation length. An entropy estimate controls the effect on the count of equal sums of Salem powers. The character translation argument now sees the residual. To prove the residual is still nontrivial, choose a lift after subtraction, apply the integer norm over the prime cyclotomic field, and bound the share of the logarithmic product lost at the deleted modes.

**Why a size bound matters.** For prime N, all real linear combinations of just the first sine and cosine are dense modulo one in the sum-zero torus. This follows by computing the integer characters that annihilate the two vectors. A concrete nonconstant character occurs for F = X⁴−X³−X²−X+1, N = 5 and y = (1/2,−1/2,0,0,0). Thus unrestricted coefficients can approximate an orbit arbitrarily accurately. The proof also gives nonconstant sum-zero orbits for all but at most d−2 primes in an appropriate large dyadic interval.

# Other complete proofs

**[B. The pulse, erased samples and rounding](batch-1b-real-root-pulses-sample-deletion-and-integer-rounding.md)**

If Y is a real lift with F(S)Y integral, and (S²−(λ+1/λ)S+1)Y vanishes on d−2 consecutive sites, then Y is integral. A separate companion-matrix bound survives arbitrary sample deletion. At the specified periods a lift obtained by rounding the single pulse error and inverting F(S) could have nonzero class and action O(log(1/L)/L) only if at least a constant times log(1/L)/L entries changed on reduction. A quantitative gap estimate on ordinary errors is also proved.

The converse inference from a large real norm to large torus cost is false. Every periodic character admits a lift with errors in the last d sites, and the absolute value of every entry can simultaneously be made arbitrarily large while preserving the class and this error constraint. A one-sided real exponential also provides a finite-interval counterexample at the boundary.

**[C. The dual Gaussian sum and the fixed-input cutoff](batch-1c-gaussian-sums-and-the-fixed-polynomial-cutoff.md)**

With the normalization of C1 and ϑ(t) = Σ exp(−πtm²) over integer m, all terms of the dual sum with some d consecutive zero input coordinates contribute at most

$$
N(2\lambda/\sqrt t)^d\vartheta(t/\lambda^2)^{N-d}.
$$

For λ ≤ 2, log N = o(d) and t/log N tending to infinity this tends to zero, while the zero vector on the original side contributes one. The bound also treats arbitrary specified values at the cut. For each fixed F and each fixed squared norm budget, an explicit finite cutoff rules out every nonzero class at all longer periods. Its dependence on F prevents an inference about a suitably chosen period as the degree varies.

**[D. Integer obstruction to low-rank approximation](batch-1d-an-integer-obstruction-to-low-rank-approximation.md)**

For a lift v in [−1,1]ᴺ of a nonconstant periodic character, form the matrix with entries vᵢ₊ⱼ, indices cyclic. Write T = log(1/L). Under the hypotheses of the main corollary, no matrix of rank o(NLT/log N) approximates every row with maximum error at most 1/(16T) and squared error at most 1/(4096LT). The proof maps a random exact polynomial relation injectively into an integral output and shows that a low-dimensional approximation would encode that output with too little information. The approximating matrix need not be circulant.

# Two further checks

## E1. Interior versus boundary on a finite interval

Assume L tends to zero and d log(6N) ≤ NL². Let y be a circle-valued word on an interval J of length at least 2N−1 satisfying F on each internal window. For any k whose radius N−1 interval lies in J, and with Δ_J denoting the total action on J,

$$
|e^{2\pi i y_k}-1|\le \frac{\sqrt{2\delta(\exp(6L\Delta_J)-1)}}{1-\delta},\qquad \delta=O(L).
$$

Indeed use the tilted law of Lemma A2 without Gaussian features. Its means mⱼ have average 1−δ, so choose an index j₀ with m at least this large. The word extends to both sides by the recurrence since both endpoint coefficients are one. As in Lemma A3 this gives a character with phases y at indices k+j−j₀ for 0 ≤ j < N. Translating by it has density ratio R of second moment at most exp(6LΔ_J). At the coordinate j₀ the change in mean equals the expectation of (R−1)(X at j₀ minus one). The second factor has mean squared modulus at most 2δ. Cauchy–Schwarz proves the bound. Thus o(log(1/L)/L) action forces every such interior coordinate to be within O(L to the power 1/2−o(1)) turns of zero. The boundary example in B1 shows the need for the interior condition.

## E2. Integer filters and changes of step

Suppose D is an integral polynomial of bounded coefficient length, s ≥ 1 is coprime to N with sL bounded, and wⱼ = (D(S)y) at index sj is nonzero as a torus vector. Let Fₛ be the minimal polynomial of λˢ. Its degree remains d, since a collision of powered conjugates could be moved by a Galois automorphism to one involving λ, which is unique at its modulus. Its roots are the corresponding powers, so Fₛ is Salem. The polynomial F divides Fₛ(Xˢ), hence Fₛ(S)w = 0.

A principal lift of w has norm at most the coefficient length of D times the principal norm of y, by the shift triangle inequality, permutation and coordinatewise minimization. If its integral Fₛ errors lie in one run of length d + O(d/(sL)), B2 gives a squared norm at least a constant times (N/d) to the power 1−2/d. Indeed use M = N−O(d/(sL)) and no erasures, so N−ds′ = O(d+d/(sL)) for the retained span s′ in B2, and the exponential with L replaced by sL is bounded below. This grows faster than log(1/L)/L under d log(6N) ≤ NL². The same lower order follows for the action of y by the sine chord bound. Thus bounded integer filtering and this change of step do not repair the local construction.

# Approach registry addendum

**Tested and blocked.** A compact second-order source, rounding followed by an unwrapped norm estimate, small residual after removal of controlled Fourier modes, and dual summation restricted to ordinary products after cutting the cycle. No integer interlacer or low-complexity correspondence is assumed anywhere.

**What would change the assessment.** A direct construction by rounding must address integer changes distributed around the cycle. A proof by Gaussian summation must control the nonconstant part of the sum. The estimates here supply no such construction. A further pass confined to local pulse rounding, optimizing the pressure constant or choosing a larger period for the same fixed input would leave the obstruction intact. A subsequent batch should use a substantially different mechanism.

**Attribution and checks.** The most consequential exploratory contribution was the distributed-correction argument behind D, which prompted A. The pressure audit supplied the elementary real-root density proof. The gluing and cyclic rounding checks supplied B and its erased-sample extension, with an independent Hankel derivation from the unit-mode check. The Gaussian lattice check supplied the cut and fixed-polynomial tests in C. The proofs above have been checked algebraically, with no numerical search or execution environment. No claim is made of priority over the literature.

**Record consulted.** [Approach ledger](smallest-salem-number-proof-ledger.md), [standalone audit](smallest-salem-number-standalone-audit-note.md), [pinned noninterlacing notes](https://github.com/pav10/noninterlacing/tree/d32273890193d17f8e8674f2a088ff06688def1e/notes), [fixed-input padding](salem-recovery-2-the-finite-padding-cutoff.md), [rational-mirror obstruction](salem-recovery-5-opposite-valuation-parities-obstruct-rational-mirrors.md), [real and integral short multiples](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md), and [mass one through the plastic number](salem-continuation-8-mass-one-is-impossible-through-the-plastic-number.md). The [public notes on integer carries](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/integer-carries-in-a-short-periodic-orbit.md) already give a separated-cluster obstruction. That prior result is distinguished from the sample-deletion and Fourier-residual arguments here.
