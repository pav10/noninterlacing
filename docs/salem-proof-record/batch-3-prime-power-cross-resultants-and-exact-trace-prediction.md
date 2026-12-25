# Salem campaign · Batch 3 · Prime-power cross-resultants and exact trace prediction

**Completed mathematical report · 20 December 2026. Neither unrestricted target is proved.** This batch tested whether the loss in Dobrowolski’s argument can be recovered from resultants between different prime powers. The sharpest conclusion for actual conjugates is that, at a suitable prime scale, repeated close encounters contribute too little. The tests left over are substantial. A single encounter per root pair can still contribute, and even the entire family of numerical inequalities in 3d permits the required loss.

# What a counterexample would require

Let d be the degree, H = log d, h = log H and L the log Mahler measure. An unrestricted asymptotic improvement would follow by ruling out sequences with L ≤ C(h/H)³ for every fixed C. We may assume a monic unit polynomial F with no root-of-unity quotients among distinct roots, by [the degree reduction](batch-2a-derivative-content-resultants-and-ramified-primes.md). Let Fₚ be the polynomial of pth powers and write

$$
D_{p,q}=d(p+q)L-\log|\operatorname{Res}(F_p,F_q)| .
$$

**[3a. Cross-resultants and restricted angular frequencies](batch-3a-what-distinct-prime-powers-must-contribute.md)**

For any s primes with log p ≥ (2−o(1))h and pL = o(h) uniformly,

$$
\frac1{ds^2}\sum_{p\ne q}D_{p,q}\ge(4-o(1))\frac{h^2}H-(1+o(1))\frac Hs .
$$

Thus a positive fraction of the distinct pairs in every sufficiently dense subset of the primes near KH²/h have deficit at least dh²/H when K is large enough. This follows by projecting the mean of the damped prime-power moments on the original moments. An additional argument using the cited one-sided Ramanujan estimate shows that positive off-diagonal correlation survives on frequencies between d to the power 1/2−ε and d/√h. The frequency-restricted assertion uses a corrected vector for the projection and the original vectors in the off-diagonal sum.

**[3b. Removing all but one encounter per ordered root pair](batch-3b-repeated-close-encounters-are-too-small.md)**

For any σ > 1/2, A > 1 and 0 < ε < 1/2 we find s asymptotic to AH²/h² primes in a dyadic interval of scale between H to the powers 2+ε and 2+2ε. Put

$$
Z_{ij}^{pq}=\log^+\!\left(\frac{d^{-\sigma}\max(1,|\alpha_i^p|)\max(1,|\alpha_j^q|)}{|\alpha_i^p-\alpha_j^q|}\right).
$$

For these same primes,

$$
\frac1{s^2}\sum_{i,j}\left(\sum_{p\ne q} Z_{ij}^{pq}-\max_{p\ne q}Z_{ij}^{pq}\right)=o(dh^2/H).
$$

Two hits force both endpoints near rational angles with a denominator dividing the determinant of their two slopes. Integrating a bound for populations near such angles, sieving the small denominators and sampling primes for the large ones proves the estimate. The write-up includes the logarithmic factor needed in the integrated bound. The result does not discard the deepest encounter of each pair.

# What integrality adds

**[3c. A predictor for arbitrary exterior roots](batch-3c-predicting-integral-power-sums-with-arbitrary-exterior-roots.md)**

For monic squarefree integer polynomials of degree d and log measure at most one, a predictor based only on previously decoded power sums gives integer correction digits eₖ with

$$
\sum_{k\le d}k e_k^2\ll d\log(2d).
$$

A bounded analytic factor cancels every growing exponential in the power sums. It gives a comparison vector for least squares and bounds the loss in predicting a new term. Newton’s identities then give exact decoding. In particular there are at most exp(O(√(d log(2d)))) polynomials in this class. This extends the prediction argument beyond the single expanding Salem root. Counting candidates does not exclude the exceptional one that matters.

**[3d. A real configuration passing all the stated numerical tests](batch-3d-a-real-model-for-all-powers-and-primitive-twists.md)**

For every fixed ε > 0 below 1/2, in every sufficiently large even degree there is a real monic reciprocal polynomial with one real reciprocal pair, all other roots on the circle, L = C(h/H)³, and integral coefficients through offset d to the power 1/2−ε at both ends. Simultaneously all powered discriminants and distinct-power resultants have modulus at least one, the full prime-power numerical lower bounds hold, and all primitive twist and ordinary cyclotomic inequalities stated in 3d hold. Even the distinct-prime deficit in 3a occurs pointwise at the prescribed prime scales.

The proof constructs a covariance above √d, biases the cyclotomic logarithms, rounds the low traces in their exact Newton classes and moves a stratified angular sample slightly to meet them. The estimates include the logarithmic tails and all integer power indices. This closes the listed numerical test even with a long integral prefix. The polynomial has a nonintegral middle coefficient. The example is not a Salem polynomial.

**[3e. Joint interpolation and divisibility](batch-3e-the-arithmetic-cost-of-simultaneous-interpolation.md)**

Splitting an interpolating polynomial into outputs supported on disjoint groups of prime powers creates independent conditions modulo powers of F. Each output already belongs to a kernel whose index is the product of the test primes raised to the full residue dimension. The confluent evaluation calculation shows why the proposed volume saving disappears. The index of the permissible first column is divisible by the product of the resultants between groups.

**[3f. Genuine Salem examples avoiding prescribed local primes](batch-3f-salem-polynomials-avoiding-prescribed-local-primes.md)**

For arbitrary finite sets of local primes and exponent primes, Salem numbers of unbounded degree tending to the plastic number can avoid every specified local prime in every distinct pair resultant. A second family covers the full exponent window at slowly growing log measure. Neither family approaches measure one.

# Decision

Close the proposed route from scalar pair inequalities and initial Newton identities alone. The bound on repeated encounters is insufficient to finish the arithmetic argument. The angular example demonstrates a specific failure of the numerical inference. The repeated-encounter theorem concerns genuine algebraic conjugates. We have not deduced that the real example meets any additional unlisted arithmetic constraints. The interpolation and local arguments show why two attempts to add arithmetic do not close it. The exact unresolved issue is the simultaneous contribution of the unrestricted angular terms and the largest close encounter per pair on a fully integral polynomial. No comparison proved here makes their sum smaller than the required deficit.

These are mathematical derivations, with proofs linked individually. They were checked within the campaign, without a numerical run or external peer review. The previous [proof ledger](smallest-salem-number-proof-ledger.md) and [Batch 2 report](batch-2-report-on-integral-logarithmic-derivatives.md) remain unchanged.
