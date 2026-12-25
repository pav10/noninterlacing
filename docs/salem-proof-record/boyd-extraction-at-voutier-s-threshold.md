# Salem campaign · Boyd extraction at Voutier’s threshold

**Decision.** Stop after this test. There is no proof forcing the required low-measure integral auxiliary polynomial. The results below exclude specific extraction arguments. They do not exclude a Salem number. See the [previous stopping record](10-17-stopping-record-and-proof-index.md).

Write F for the minimal polynomial of a Salem number λ, d for its degree, and P* for the reversal of P to its true degree. Assume m ≥ 1, P integral with P(0) ≠ 0 and P nonreciprocal, C a product of cyclotomic polynomials, possibly 1. Let μ = 1.3956780534879… be the exact threshold M(P₀) in [Voutier, Theorem 1.4](https://arxiv.org/pdf/2612.35409). We invoke that preprint as stated. We have not audited the computational proof.

# 1. What the threshold forces

Suppose λ ≥ √λ_L and CF = XᵐP ± P* with M(P) < μ. The leading and constant coefficients of P have absolute value one. By Smyth every irreducible nonreciprocal factor has measure at least θ₀ = 1.324717…, the plastic number. There is exactly one such factor counted with multiplicity, since θ₀² > μ and a product of reciprocal factors is reciprocal up to sign.

Each irreducible reciprocal factor of P divides CF since it divides P*. The factor F is impossible because λθ₀ > μ. All remaining factors are cyclotomic. Cancel these, adjusting signs under reversal. Voutier’s theorem applied to the remaining irreducible factor, followed by multiplication by its reciprocal cyclotomic correction, gives

$$
C'F=X^m T\pm T^*,\qquad T=X^n\pm X^k\pm1,\qquad 0<k<n,\quad M(T)<\mu.
$$

The coefficient ℓ¹ length of the right side is at most six even with overlaps. Conversely a nonreciprocal T as displayed already works for the formulation allowing reducible P. A reciprocal T would have to be cyclotomic by the shape of the trinomial, and the right side would have only torsion roots. This reduction therefore asks for a special short multiple. In the powered interval [√λ_L,λ_L) the length-six exclusion recorded in the [earlier ledger](smallest-salem-number-proof-ledger.md) would finish the proof if one could force the representation.

# 2. A whole family of exact splittings misses the threshold

For every Salem F, including without any bound on λ, take k > 3d integral and m = d+k. There is no integral P with nonzero constant term and M(P) < μ satisfying

$$
(X^{d+2k}-1)F=X^m P-P^*.
$$

**Proof.** Degree forces deg P = m and P monic. A particular solution is XᵏF + 1. A difference Q between two solutions has degree < m and obeys XᵐQ = XᵐQ(1/X). Thus Q is constant. Since the absolute constant term is at most M(P), the only candidates under the threshold are

$$
P=X^kF+c,\qquad c\in\{-1,1\},\qquad P^*=F+cX^m.
$$

Both have P(λ) = c, so every irreducible reciprocal factor divides the cyclotomic part of the left side. Both are nonreciprocal because P*/P ≡ F modulo Xᵏ as Taylor series, with F nonconstant of degree d < k. If the measure were below μ, Smyth and Voutier as in §1 would give a normalized ratio of reversed trinomials after canceling reciprocal factors. Its constant term is one, so for r,s positive and a,b,c′ signs,

$$
F(X)\equiv\frac{1+aX^r+bX^{r+s}}{1+c'X^s+bX^{r+s}}\pmod{X^k}.
$$

If s > d then comparison through d gives a constant or a binomial with unit endpoints, impossible. If s ≤ d < r, it gives the geometric sum Σⱼ(−c′Xˢ)ʲ for 0 ≤ j ≤ ⌊d/s⌋, all of whose roots are torsion. If r,s ≤ d, cross multiplication gives exact equality because the degrees are at most 3d < k. The two degrees differ by d, a contradiction. This proves the assertion. The plus sign for this same cofactor is impossible by reversal symmetry.

Thus even exact unit evaluations P(λ) = ±1 and P*(λ) = ±λᵐ with the required cofactor are compatible with failure of the threshold for every choice at the specified delay and cofactor. The choice of delay and cofactor remains free in the original problem.

# 3. Real splittings cannot be rounded by small changes of phase

With normalized circle measure and g_P = P/P*, for each sign η and integral nonreciprocal P Jensen’s formula gives

$$
\int\log|g_P-\eta|=\log M(P-\eta P^*)-\log M(P)\ge-\log M(P).
$$

The numerator is nonzero integral. The arithmetic-geometric mean inequality implies ‖g_P − η‖₁ ≥ 1/M(P) > 1/μ when M(P) < μ. Values at the finite set of zeros may be ignored.

In contrast set Pₜ = F + t(X − X^{d−2}) for real t. Then XPₜ + Pₜ* = (X+1)F, both endpoints are one, and Pₜ is nonreciprocal for t ≠ 0 since d ≥ 4. As t tends to zero, M(Pₜ) tends to λ by continuity and g_{Pₜ} tends to one in L¹ by dominated convergence, since all phases have modulus one almost everywhere. For λ < μ these real solutions meet the threshold. Their L¹ phase distance from every admissible integral solution is at least 1/μ − o(1), uniformly over all choices of delay and padding. This excludes perturbative phase rounding near the reciprocal solution.

# 4. Shortness alone does not imply the threshold globally

The polynomial F = X⁴ − 2X³ − 2X + 1 has length six and trace roots 1 ± √3. The trace quadratic is irreducible and the quadratic lift is irreducible over the trace field because its discriminant is negative at the ordinary embedding. Hence F is Salem and its root λ exceeds 9/4 by evaluation.

In the representation of §1 put D = m+n. Each of the two interior mirror pairs contributes at most λ^{D−1} + λ in absolute value by convexity. Thus λ^{D−1}(λ−2) ≤ 2λ + 1, impossible for D ≥ 5 by evaluation at 9/4 and monotonicity of the ratio for λ ≥ 9/4. Therefore D = 4 and C′ = 1. The two contributions at degree three must both be −1, forcing m = 1, n = 3, k = 2 and T = X³ − X² − 1. This has a root above 7/5 by evaluation, contradicting the threshold. The example is outside the target interval.

**Attribution and scope.** The arithmetic, analytic and reverse-implication assignments supplied the three tests. Review added uniqueness up to a constant in §2 and preserved both endpoints in §3. No proof is known here that an arbitrary small Salem input selects a favorable delay and cofactor or a different integral phase.
