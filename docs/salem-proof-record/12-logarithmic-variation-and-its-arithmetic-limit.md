# Salem campaign · 12 · Logarithmic variation and its arithmetic limit

**Completed report · 22 December 2026.** This batch uses the logarithms of the powered polynomials on the unit circle and the integer primitive traces of the original input. It gives degree-independent growth of logarithmic variation as a Salem root tends to one. Neither unrestricted objective is proved.

# Notation

Let λ be Salem, F its minimal polynomial, P = 1/log λ and Fₐ the polynomial on the a-th powers of its roots. Allow multiplication and division by any cyclotomic products before taking the powers, retaining signed multiplicities. Write uₐ for log |Fₐ| on the circle, using normalized measure, and set

$$
U_q=q^{-1}\sum_{a\mid q}\mu(q/a)u_a,
$$

with μ the Möbius function. Assume P tends to infinity. All three growth statements below are uniform in the cyclotomic modification.

# Positive results

**[12a. Variation for all smaller powers](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md)**

For any fixed γ < 1 with γ ≥ 0, and positive integers q ≤ P to power γ,

$$
\|U_q\|_1\ge (1/(8\pi)-o(1))\log(P/q).
$$

In particular the L¹ distance between uₚ and u₁ grows at least on the order of p log(P/p) for primes in this range. The proof factors the integer power series at zero, chooses a progression avoiding small divisors, and compares an oscillatory sum with the Fourier transform of a convolution exponential.

**[12b. Powers of size P](README.md#source-reference)**

Outside O(P to power 1−η) exceptional integers q in [P,1.1P] for some absolute η > 0, the L¹ norm of \(U_q\) is at least a constant times √(log P). In particular for almost all primes in that interval,

$$
\|u_p-u_1\|_1\gg p\sqrt{\log P}.
$$

This proof counts possible approximations by measures of small total variation and uses a Riesz product to bound the size of each exceptional parameter set. The note also gives consequences for Mahler measures of the associated polynomial pencil.

**[12c. Variance in a growing Fourier interval](12c-logarithmic-variance-from-a-growing-interval-of-primitive-traces.md)**

For fixed 0 < κ < 1/4 and γ as in 12a,

$$
\operatorname{Var}(u_1)\gg P(\log P)^{1+\kappa},\qquad
\operatorname{Var}(u_p-u_1)\gg pP(\log P)^{1+\kappa}\quad(p\le P^\gamma).
$$

The proof includes a uniform distribution estimate for the exterior-root part of the primitive trace. It uses a mean value estimate with growing derivative order, proved in the note. The variance already occurs within the explicitly given low Fourier frequencies.

# What prevents an exclusion

**[12d. The integral-prefix obstruction](12d-exact-limit-of-initial-coefficient-frobenius-tests.md)**

The new inequalities use only an initial segment of integrality on the scale P comparable to (log d / log log d)³. The [real countermodel in 3d](batch-3d-a-real-model-for-all-powers-and-primitive-twists.md) therefore satisfies them along with the earlier powered resultants and twist bounds. It even passes the stated all-radius inequalities and the simultaneous product tests under the given size conditions. Its middle coefficients are nonintegral. This pinpoints a limit of this batch and leaves open mechanisms using full integrality.

**[12e. Universal simultaneous congruences](12e-simultaneous-congruences-and-the-cost-of-the-number-of-terms.md)**

For short sums of products of powered polynomials, a finite-field lifting argument identifies which coefficient congruences hold on all Salem inputs of given degree. Under these formal congruences, a support count bounds the gain from simultaneous squarefree divisibility when estimating by the sum of absolute values. With a number of terms polynomial in log d, the gain is at most O((log log d)²) on the tested scale. This leaves extra congruences of special inputs and actual cancellation outside the comparison.

**Decision.** The log variation results give necessary conditions even for cyclotomic modifications of unrestricted degree. These particular initial-segment tests cannot close the problem. The arguments were checked by mathematical derivation without computational experiments or external review.
