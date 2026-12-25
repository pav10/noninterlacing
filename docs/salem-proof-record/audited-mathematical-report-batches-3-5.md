# Salem campaign · Audited mathematical report · Batches 3–5

**20 December 2026 · Neither target was reached.** These three completed batches contain sixteen linked proof notes. The results constrain hypothetical sequences of small measure. They do not prove that such sequences exist or that there is no individual Salem number below Lehmer’s number.

# Two results to reuse

**[An exact law for the ends of a Salem relation](batch-4b-exact-edge-law-for-salem-relations.md)**

Suppose λ is Salem of degree d, L = log λ tends to zero and d log(6n) = o(nL). Let Y be the sum of Xⱼλ⁻ʲ over 1 ≤ j ≤ n, where each digit is the difference of two independent Poisson variables of mean cL/2, independently at each j, with c > 1 fixed. Uniformly for sums w of at most R signed powers λᵏ, 0 ≤ k ≤ T/L, with R,T fixed,

$$
\frac{\Pr(Y=w)}{\Pr(Y=0)}=F_c(w)+o(1),\qquad F_c(y)=\frac{\int_{\mathbb R}\cos(xy)e^{-cA(x)}\,dx}{\int_{\mathbb R}e^{-cA(x)}\,dx},\qquad A(x)=\int_0^1(1-\cos(xu))\,\frac{du}{u}.
$$

Equality on the left is exact in the field. The right uses only the real value. The limiting function is strictly positive and F꜀(1) = 1−1/c. Thus a fixed number of prescribed signed monomials at this scale remains compatible with exact cancellation. For the related [ternary result](batch-4c-two-prescribed-ends-with-genuine-ternary-digits.md), one can prescribe both ends, with the probability limit stated for almost all lengths and the existence result for every sufficiently long length.

**[A restriction on exact cancellations for arbitrary units](batch-4e-a-fourth-order-comparison-excludes-simple-splittings.md)**

Let α be a nontorsion algebraic unit of degree d with L = log M(α), √L log d → 0 and log(1/L) = O(log log d). These hypotheses include a potential failure of the requested asymptotic improvement. Use independent ternary digits with probability cL/2 per sign, c > 1 fixed, on N = ⌊d L⁻⁵ᐟ²⌋ successive powers, conditioned on an exact zero sum.

Outside conditional probability exp(−Ω(dL)), no nonempty proper consecutive section of the ordered nonzero terms vanishes. Nor can one partition all N positions into two returning color classes, each occupying at least d positions, in at most δ/L runs for some δ > 0. General interlaced subcollections are still possible. The proof uses a discrete Gaussian whose comparison error O(NL⁴) is o(dL).

Both results above have proofs independent of the external critical pressure theorem.

# What each batch settled

**[Batch 3 · Prime powers and integral coefficients · Six notes](batch-3-prime-power-cross-resultants-and-exact-trace-prediction.md)**

The required average loss in distinct-prime resultants persists after discounting repeated deep encounters of any one pair of roots, for a suitable family of primes. The [encounter estimate](batch-3b-repeated-close-encounters-are-too-small.md) leaves the deepest encounter of each pair and the other angular contributions. A [real polynomial example](batch-3d-a-real-model-for-all-powers-and-primitive-twists.md) satisfies the listed numerical inequalities and a long window of integral coefficients at both ends. Its middle fails integrality. The audit corrected the summation over ratios in that proof to require coprime numerator and denominator. Unreduced pairs would give a divergent indicator sum.

**[Batch 4 · Exact sparse relations · Six notes](batch-4-cancellation-at-the-two-ends-of-sparse-relations.md)**

The two results above are the main advances. Additional proofs cover interior prescriptions, both ends, no proper returning prefix and relative equidistribution in the precise finite quotient. The modular lower bound for the cost of a return at the tested width is only of order d log d.

**[Batch 5 · Fluctuations of the energy of relations · Four notes](batch-5-variance-of-integer-relations.md)**

Put m = d² and weight every integer relation on m consecutive powers by qᴿ, where R is its squared Euclidean norm. If L = O((log log d/log d)³), the cited pressure result forces an unbounded ratio Var(R)/(mL) somewhere with 2q/L → 1. The [exact parity identity](batch-5a-a-necessary-variance-jump-and-its-parity-formula.md) expresses that variance by second moments in residue classes. [Cyclotomic ideals](batch-5b-exact-shift-invariant-variance-counterexamples.md) and [comparison lattices](batch-5c-sharp-jumps-with-near-shift-or-modular-constraints.md) invalidate several proposed general bounds. None of those examples is an irreducible nontorsion unit with all the specified parameters.

# Sources and scope

The [earlier ledger](smallest-salem-number-proof-ledger.md), [proof record](smallest-salem-number-standalone-audit-note.md), [approach archive](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive), [Batch 1](batch-1-report-on-periodic-characters-and-fourier-corrections.md) and [Batch 2](batch-2-report-on-integral-logarithmic-derivatives.md) are separate records. The arbitrary-unit pressure implications use the [cited pressure argument](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-full-limiting-pressure-for-arbitrary-contracting-conjugates.md). The proofs were checked mathematically in this campaign. No numerical experiment or external peer review was performed.
