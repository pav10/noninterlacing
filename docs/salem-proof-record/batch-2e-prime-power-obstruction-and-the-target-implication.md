# Salem campaign · Batch 2e · Prime-power obstruction and the target implication

**Two checks on the scope of the derivative method.** The first controls prime powers even when the cofactor can be arbitrarily long. The second explains how the proposed divisibility would have contradicted a sequence at the Dobrowolski scale. The latter is a verification using the existing discriminant argument. Neither check improves the unrestricted lower bound.

# E1. Every individual prime power is subpolynomial

Let F be a monic irreducible algebraic-unit polynomial of degree d tending to infinity, with no quotient of distinct roots a root of unity. Write L = log M(F) and assume L ≤ L₀ < (log 2)/2. Let G be any nonzero integer polynomial with log ‖G‖₁ = o(log d), with no bound on its degree and no coprimality condition. If q divides (FG)′ coefficientwise, then

$$
\max_{p^a\parallel q} a\log p=o(\log d).
$$

The maximum is zero for q = 1. This includes the sub-Lehmer Salem interval. [D2](batch-2d-sparse-cofactors-of-unrestricted-degree.md) proves the corresponding claim for log p and applies to these general units. The additional step below is needed when a grows.

## Lemma E1a. A residue class of moderate multiplicity exists

Fix p and let n = pᵏ, k ≥ 1 minimal such that n log p ≥ C log d, for a sufficiently large fixed C depending only on L₀. Some root of the reduction of F over the algebraic closure of the residue field has multiplicity e < n.

First consider a residue root γ of multiplicity m. All m characteristic-zero roots reducing to γ are within valuation at least 1/m of a common lift. To see it, lift γ to a root τ of a monic integer lift of its separable minimal polynomial over the residue field of p elements, taking the root reducing to γ. Such a lift lies in a finite unramified extension of the p-adics by the standard unramified lifting theorem, or by Hensel lifting the simple residue root in the unramified extension with that finite residue field. In the expansion F(τ+Y), the terms of degree below m have coefficients divisible by p and the coefficient at degree m is a unit. At a root with 0 < vₚ(Y) < 1/m, the term of degree m would be the unique term of least valuation, which is impossible. A zero value of Y satisfies the valuation bound as well. Hence any two roots in the class have difference valuation at least 1/m.

Suppose all multiplicities m were at least n. Lemma A2 of the [local discriminant proof](batch-2a-derivative-content-resultants-and-ramified-primes.md) gives an increase of valuation at least (n−1)/m under n-th powering for each ordered pair of distinct roots in such a class. Indeed 1/m ≤ 1/n < 1/(pᵏ⁻¹(p−1)). Pairs from different classes lose no valuation. Summing per root, a class of size m contributes at least (m−1)(n−1)/m per root. Thus

$$
d\frac{(n-1)^2}{n}\log p\ \le\ \log|\operatorname{disc}F_n|\ \le\ d\log d+2dnL,
$$

where Fₙ has roots αⁿ. Here we used the nonzero integral discriminant quotient and Hadamard’s bound from A3. Dividing by dn log p gives

$$
(1-1/n)^2\le 1/C+2L_0/\log 2.
$$

Choose C with right side strictly below one. Since n log n ≥ C log d, n tends to infinity uniformly over the primes. This is a contradiction for all sufficiently large d, proving the lemma.

## Lemma E1b. Sparse support limits the multiplicity needed for a prime power

Let pᵃ divide q. Write b for the p-adic valuation of the content of G. It satisfies b log p ≤ log ‖G‖₁. If b ≥ a the bound follows at once. Otherwise set M = pᵃ⁻ᵇ and reduce G/pᵇ to a nonzero polynomial J over the residue field. Let s be the number of terms of G. The reduction of F times J belongs to the polynomials in Xᴹ. Indeed each coefficient at a positive exponent not divisible by M must vanish modulo p by the derivative condition.

At any nonzero residue root γ of F of multiplicity e, we claim

$$
M\le s e.
$$

This is immediate for e ≥ M. Otherwise write J = Σ_{j=0}^{M−1} Xʲ Jⱼ(Xᴹ). Remove from all the Jⱼ the largest common power of T−γᴹ in their variable T, working over the algebraic closure. This removes a multiple of M from the multiplicity of J at γ and leaves at least one nonzero value Jⱼ at γᴹ. In the ring with Yᴹ = 1 substitute X = γY in the remaining polynomial. The resulting vector of M coefficients is nonzero and supported on at most s sites. Its order at Y = 1 is the residual multiplicity of J modulo M, since Yᴹ−1 = (Y−1)ᴹ. This order equals M−e because the product with the reduction of F has multiplicity divisible by M.

Multiplication by this vector on the ring has rank e. Indeed in the basis of powers of Y−1 it is multiplication by (Y−1)ᴹ⁻ᵉ times an invertible element. Equivalently, its cyclic shifts span a space of dimension e. A basis of e such shifts has to cover all M coefficient positions in its combined support, since the shifts of any nonzero vector together cover every position. Each basis vector has at most s nonzero coordinates, proving the claim.

## Conclusion

Choose γ from E1a, which is nonzero since F has unit constant term. Then M ≤ s n. The minimality in E1a gives

$$
n\le p\max(1,C\log d/\log p).
$$

Therefore a log p ≤ log ‖G‖₁ + log s + log p + O(log log d). All terms are o(log d), using D2 for the prime term and s ≤ ‖G‖₁. This finishes E1.

# E2. Why the proposed divisor would have sufficed

The following background calculation states the precise contradiction that motivated the test. It retains the discriminant in the standard confluent determinant bound from the [approach archive, messages 647 and 654](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive). Its role is to check the implication. We obtain no improvement by varying determinant weights.

Let F be as in E1 with 0 < L tending to zero. Set U = L to the power −1/3 and δ = log |disc F|/d. Then for an absolute c > 0,

$$
\delta\le\log d-cU\log U.
$$

**Proof.** Each polynomial Fₙ of powered roots has degree d, is irreducible since the powers are distinct, and has log measure nL. The polynomials at distinct positive indices are therefore pairwise coprime. For primes p the polynomial Fₚ reduces to F modulo p, by applying Frobenius to the elementary symmetric functions. Thus Fₚ(α) belongs to p times the order ℤ[α] for any root of F. Taking norms gives |Res(F,Fₚ)| ≥ pᵈ. The discriminant of every Fₚ has magnitude at least that of F by the integral divided-difference product in A3.

Choose a finite set of s primes and an integer m ≥ 1. Form the confluent Vandermonde matrix at the roots of F with multiplicity m and at the roots of each Fₚ with multiplicity one. Its width is N = d(m+s). At a root α the row of order j has entries binom(i,j)αⁱ⁻ʲ for 0 ≤ i < N, with zero when i < j.

The absolute determinant is the product over unordered distinct nodes of their distances raised to the product of their multiplicities. This follows by starting with the ordinary Vandermonde determinant at distinct nearby nodes in each cluster, dividing by the within-cluster Vandermonde factors using successive divided differences, and letting each cluster coalesce. On a monomial of degree i the j-th divided difference tends to the displayed binomial entry by Taylor expansion. Discarding the other nonzero integral resultants gives the lower bound

$$
|\det V|\ge|\operatorname{disc}F|^{(m^2+s)/2}\prod_p p^{dm}.
$$

Each row has norm at most N to the power j+1/2 times max(1,|α|)ᴺ, using the corresponding node in each row. Hadamard and the Mahler measures therefore yield

$$
(m^2+s)\delta+2m\sum_p\log p\le(m^2+s)\log N+2(m+s)L\left(m+\sum_p p\right).
$$

For the usual size choice take P = η U² log U for a small fixed η > 0, the primes in [P,2P], and m = ⌈√s⌉. For fixed η and large U the prime number theorem gives s comparable to ηU², with absolute comparison constants. After division by m²+s, the prime logarithm term is at least c₁√η U log U. The term from the exterior moduli is at most C₁η² U log U for sufficiently large U, since Σ p ≤ 2Ps and L = U⁻³. Choose η once so that this costs at most half the former term. The difference log N−log d = O(log U) is negligible. This proves the claimed background bound.

**The exact implication.** For any G coprime to F and q dividing (FG)′, at a root α one has

$$
\left((FG)'/q\right)(\alpha)=F'(\alpha)G(\alpha)/q.
$$

The norm of the left side is a nonzero integer. Hence with A as in Theorem A,

$$
q^d\mid\operatorname{disc}(F)\operatorname{Res}(F,G),\qquad \log q-A\le\delta.
$$

This last inequality needs only algebraic integrality at the one root. The more stringent [Theorem A](batch-2a-derivative-content-resultants-and-ramified-primes.md) uses coefficientwise divisibility.

Suppose L ≤ C(log log d/log d)³ along a sequence of unbounded degree for any fixed C. Then U log U is bounded below by a positive constant depending on C times log d. A construction yielding log q−A ≥ (1−o(1))log d on every such input would contradict the discriminant bound. The reduction in Theorem A allows the distinct-powers hypothesis for this test on arbitrary non-torsion units. A nonzero algebraic number of measure sufficiently near one is necessarily a unit, since the nonzero integer leading and constant coefficients of its primitive minimal polynomial are each bounded in modulus by the measure.

**Outcome.** The required gain fails independently of this discriminant ceiling. Theorem A proves that the positive part of log q−A is o(log d) for q of polynomial size, and in the proposed small-cofactor regime the entire log q is o(log d). Thus no construction of this specified form can supply the needed gain on an input. The hypothetical inputs remain unexcluded.

**Attribution.** The reduction-multiplicity argument comes from the unit-mode assignment, and the rank bound in E1b gives a support-sensitive version. The analytic audit checked the public [negative-moment approach](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-18/negative-moments-with-an-arbitrary-integral-numerator.md). The direct norm calculation and existing determinant inequality above suffice to verify the motivating implication without relying on that note.
