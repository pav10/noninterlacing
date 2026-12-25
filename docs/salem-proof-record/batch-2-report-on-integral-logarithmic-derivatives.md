# Salem campaign · Batch 2 · Report on integral logarithmic derivatives

**Batch 2 closed · 20 December 2026. Neither unrestricted target was reached.** We proved an arithmetic obstruction to obtaining a cheap integral logarithmic derivative. It applies to the whole sub-Lehmer Salem interval and to the nondegenerate representatives relevant to the unrestricted asymptotic question. All proofs and counterexamples are linked below.

# What was tested

Let F be a monic irreducible unit polynomial of degree d, L = log M(F), and H = log d. For a Salem polynomial L = log λ. We tested integral multipliers G coprime to F and positive integers q dividing every coefficient of (FG)′. The intended competitor was

$$
R=\frac{X(FG)'}q,\qquad \frac{R}{F}=\frac{G}{q}\frac{X(FG)'}{FG}.
$$

The question was whether q could absorb essentially the entire derivative cost while G remained cheap. This differs from the finite-difference prescription on arbitrary input coefficients. Here G may depend on the complete arithmetic of the input F, and the congruence is imposed only on the actual product.

The [public negative-moment estimate](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-18/negative-moments-with-an-arbitrary-integral-numerator.md) motivated the test. The relevant target implication also has a direct proof from the discriminant, supplied in [E2](batch-2e-prime-power-obstruction-and-the-target-implication.md). Put

$$
A=\frac1d\log|\operatorname{Res}(F,G)|,\qquad \delta=\frac1d\log|\operatorname{disc}F|.
$$

Taking norms at a root gives log q−A ≤ δ. On a hypothetical sequence with L ≤ C(log log d/log d)³ and no quotient of distinct roots a root of unity, the existing determinant bound gives δ ≤ (1−c_C)log d for some c_C > 0. Producing log q−A ≥ (1−o(1))log d on every such input would therefore exclude that sequence. For the unrestricted question this reduction is legitimate. Passing to lower degree by a relative norm and a root-of-unity twist removes collisions of powers without increasing the log measure, as proved in [A](batch-2a-derivative-content-resultants-and-ramified-primes.md).

# Main result

**[A. Derivative content, resultants and ramified primes](batch-2a-derivative-content-resultants-and-ramified-primes.md)**

Assume no quotient of distinct roots of F is a root of unity. For every fixed L₀ < (log 2)/4 and all inputs with L ≤ L₀,

$$
\boxed{\quad \log q\le 2A+O_{L_0}\left(\frac{\log d}{\log\log d}\right),\qquad A\le\log\|G\|_1+\frac{\deg G}{d}L.\quad}
$$

This is an asymptotic statement for d tending to infinity. The proof gives a finite version using the actual discriminant. The coefficient norm here is the sum of absolute coefficients. The distinct-powers hypothesis holds for every Salem polynomial, and L₀ can be chosen to cover all Salem numbers up to and including Lehmer’s number.

In particular, for log ‖G‖₁ = o(log d) and (deg G)L = o(d log d), every possible q is d to the power o(1). At the proposed Dobrowolski scale this excludes all such G throughout

$$
\deg G=o\left(d\frac{(\log d)^4}{(\log\log d)^3}\right).
$$

A second conclusion controls the gain directly. For bounded L and any polynomially bounded q, the positive part of log q−A is o(log d), with no degree or length limit on G. The intended gain was of order log d.

## Key inequality

For every prime p, let aₚ be its exponent in q and rₚ its exponent in the resultant divided by d. With E = log d−δ, for every k ≥ 1 we have

$$
(p^k-1)(a_p-k+1-r_p)_+\log p\le E+2p^k L.
$$

The derivative condition bounds every Taylor coefficient at a p-adic root. Using the Gauss valuation at weight 1/(pᵏ⁻¹(p−1)) relates these bounds to the valuations of root differences. Raising the roots to pᵏ then raises the discriminant valuation. Choosing k separately at each prime controls the combined modulus, even in wild ramification.

# Additional proofs and verified counterexamples

**[B. The distinct-powers hypothesis is needed](batch-2b-squarefree-rotation-counterexample-at-lehmer-s-measure.md)**

For arbitrarily large squarefree products q of odd primes, F = F₀(Xᑫ) with F₀ Lehmer’s polynomial is irreducible and reciprocal of degree d = 10q. It has exactly Lehmer’s measure. A primitive reciprocal cofactor G of degree q and length d to the power o(1) satisfies q divides (FG)′. Nevertheless G, FG and the two indicated rational quotients in the proof have no nonidentity rotation symmetry. The congruences at all primes of q therefore need not lift to any such exact symmetry. The polynomial F has q exterior roots, so it is outside the Salem class.

**[C. The exact degree problem is solvable](batch-2c-exact-minimum-degree-at-every-prime-power.md)**

An explicit chain of subrings in ℤₚ[X]/(F) determines the minimum degree of an integral multiple, nonzero modulo p, with derivative divisible by pᵃ. It also gives the possible reductions, a monic construction, and the exact composite-modulus answers for primitive and monic multiples. The two Salem quartics

$$
X^4-2X^3-2X^2-2X+1,\qquad X^4-4X^3+4X^2-4X+1
$$

both reduce to (X−1)⁴ modulo two. For a derivative divisible by four their minimum degrees are eight and four, respectively. Using only the factor pattern modulo p would miss this difference.

**[D. Arbitrary degrees, including multipliers containing F](batch-2d-sparse-cofactors-of-unrestricted-degree.md)**

For Salem λ ≤ 2 and log ‖G‖₁ = o(log d), one has q ≤ d to the power 1/2+o(1) regardless of the degree of G. The first step splits widely separated terms into groups. Divisibility then forces an exact coefficient gap. Newton identities for the reciprocal roots contradict such a gap because the exterior root outgrows all the small roots. A separate argument in characteristic p shows that each prime dividing q is subpolynomial.

**[E. Individual prime powers and the target implication](batch-2e-prime-power-obstruction-and-the-target-implication.md)**

For the distinct-powers unit class with L bounded above by a fixed constant less than (log 2)/2, the entire prime power pᵃ in q is d to the power o(1), under the same coefficient-length assumption and still with arbitrary cofactor degree. The proof compares support with the rank of the cyclic shifts in characteristic p and uses a residue class of moderate multiplicity. Many small prime powers can occur, so this conclusion alone would not bound their product by a subpolynomial.

**[F. A sharp residue-class threshold](batch-2f-sharp-local-threshold-for-absorbing-a-derivative-divisor.md)**

If a residue root of F has multiplicity m ≤ p/2 and pᵃ divides (FG)′, then G at every lift of that root already has valuation at least a, for vₚ(p) = 1. This entire class contributes no positive gain from the divisor. For every odd p and p/2 < m ≤ p the irreducible unit polynomial F = (X+1)ᵐ+pX and G = (X+1)ᵖ⁻ᵐ violate this inference. These examples have distinct powers, with no small-measure claim. The proof also explains why imposing integrality at just one algebraic root is a different condition.

# Approach registry addendum

**Decision.** Close the construction based on dividing the ordinary derivative of a padded polynomial by a common coefficient divisor at the stated cost. The quantitative obstruction is independent of the existence of the hypothetical Salem sequence. The exact degree construction has no coefficient-size guarantee. The counterexamples do not disprove either original target.

**Boundary of the result.** The arguments do not treat all small-measure cofactors of unrestricted coefficient length and superpolynomial modulus. A change of approach would need different arithmetic information. Simply replacing the coefficientwise condition by evaluation at one root allows an exact Bézout identity that spends the full discriminant, as shown in F3.

**Sources and credit.** The six checks covered local orders, p-adic root differences, reduction multiplicities, sparse and cyclotomic products, rotation congruences and the analytic implication. The local Gauss valuation and exact prime-power classification were the most consequential inputs. The gap proof was reached independently in several checks. The rotation test inspired the noncyclotomic counterexample. The ledger’s ordinary determinant ceiling was used as background, with no further optimization.

Consulted the [approach ledger](smallest-salem-number-proof-ledger.md), [proof audit](smallest-salem-number-standalone-audit-note.md), [pinned noninterlacing archive](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive), [real and integral short multiples](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md), [finite-difference obstruction](salem-recovery-7-other-exact-obstructions-and-limits-of-the-record.md), and [Batch 1](batch-1-report-on-periodic-characters-and-fourier-corrections.md). The present batch used symbolic arguments with no execution environment or numerical search. The proof record makes no priority claim.
