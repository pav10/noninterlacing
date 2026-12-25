# Salem campaign · Batch 2a · Derivative content, resultants and ramified primes

**Proved.** This rules out the proposed way of obtaining a small integral logarithmic derivative. It gives a bound for every admissible multiplier and handles primes dividing the discriminant. It does not exclude small Salem numbers.

# A. A bound for the content of a derivative

Let F be monic in ℤ[X], of degree d ≥ 2, with distinct nonzero roots α. Assume no quotient of two distinct roots is a root of unity. Let G be any nonzero integral polynomial coprime to F over the rationals. Let q ≥ 1 be an integer dividing every coefficient of (FG)′. Define

$$
L=\log M(F)=\sum_{F(\alpha)=0}\log^+|\alpha|,\qquad H=\log d,\qquad E=H-\frac{\log|\operatorname{disc}F|}{d},
$$

$$
A=\frac1d\log|\operatorname{Res}(F,G)|,\qquad r_p=\frac{v_p(\operatorname{Res}(F,G))}{d},\qquad a_p=v_p(q).
$$

Here log⁺ x = max(0,log x), and valuations have vₚ(p) = 1. Put B = 2 + max(E,0). For any fixed L₀ < (log 2)/4 and all inputs with L ≤ L₀,

$$
\boxed{\quad\log q\ \le\ 2A+O_{L_0}\left(\frac{B}{\log(2+B)}\right),\qquad A\le \log\|G\|_1+\frac{\deg G}{d}L.\quad}
$$

The norm is the sum of absolute coefficients. The theorem imposes no degree or height cutoff. The size of G enters through the resultant.

**In particular**, if d tends to infinity, log ‖G‖₁ = o(log d) and (deg G)L = o(d log d), every such q is d to the power o(1). This follows because B ≤ 2+log d by the nonzero integer discriminant. For L ≤ C(log log d/log d)³ the degree condition holds throughout

$$
\deg G=o\left(d\frac{(\log d)^4}{(\log\log d)^3}\right).
$$

For a Salem polynomial the quotient hypothesis is automatic. A collision of powers could be moved by a Galois automorphism to a collision involving λ, the only root with its modulus. The whole interval through Lehmer fits the stated height restriction, since Lehmer’s number is less than 19/16 and (19/16)⁴ < 2. A direct verification of that numerical comparison is in the counterexample proof for this batch.

# Proof

## Lemma A1. Derivative divisibility forces local clustering

Fix a prime p, write a = aₚ and extend vₚ to a splitting field over the p-adics. Each α has nonnegative valuation by monicity. For any integer k ≥ 1 set

$$
c_k=\frac{1}{p^{k-1}(p-1)}.
$$

For every root α,

$$
\sum_{\substack{F(\beta)=0\\\beta\ne\alpha}}\min(c_k,v_p(\alpha-\beta))\ \ge\ a-k+1-v_p(G(\alpha)).
$$

Write P = FG and expand P(α+T) = Σ bⱼTʲ. The constant term is zero. Since P′ has coefficients divisible by pᵃ, its expansion at the integral α does too. Therefore vₚ(bⱼ) ≥ a−vₚ(j) for all j ≥ 1, with infinite valuation allowed. We have

$$
v_p(j)\le k-1+(j-1)c_k.
$$

Indeed for u = vₚ(j) ≥ k the difference pᵘ−1 is at least (u−k+1)pᵏ⁻¹(p−1) by summing successive differences from pᵏ⁻¹ to pᵘ. Smaller u are immediate. Thus the weighted Gauss valuation w of P(α+T), defined as the minimum of vₚ(bⱼ)+jcₖ, is at least a−k+1+cₖ.

This valuation is additive on products. To verify it, substitute T = πZ with vₚ(π) = cₖ after a finite extension. Divide each polynomial by one of its coefficients of minimal valuation. The reductions are nonzero and so is their product, which proves additivity. Factoring F(α+T) gives one contribution cₖ at β = α and contributions min(cₖ,vₚ(α−β)) otherwise. For G(α+T) the minimum is at most the valuation of its constant term. Subtracting these bounds proves the lemma.

## Lemma A2. A power adapted to the local precision

For integral p-adic numbers x,y with x ≠ y, write v = vₚ(x−y). The binomial expansion of xᵖ−yᵖ gives

$$
v_p(x^p-y^p)\ge v+\min(1,(p-1)v).
$$

Consequently for any k ≥ 1,

$$
v_p(x^{p^k}-y^{p^k})-v\ \ge\ (p^k-1)\min(v,c_k).
$$

To see this, iterate the map T(u) = u+min(1,(p−1)u). On [0,cₖ] the first k steps multiply the input by p at every step, including possible equality at the last threshold. The total increase Tᵏ(u)−u is nondecreasing because it is a sum of nondecreasing increments evaluated at nondecreasing iterates. This proves the claimed lower bound also when v > cₖ.

## Lemma A3. The discriminant inequality

Let Fₙ be the monic polynomial with roots αⁿ, counted once for each root of F. It is integral by symmetry and has distinct roots by hypothesis. For n = pᵏ the quotient

$$
\frac{\operatorname{disc}F_n}{\operatorname{disc}F}=\prod_{\{\alpha,\beta\}}\left(\frac{\alpha^n-\beta^n}{\alpha-\beta}\right)^2
$$

is a nonzero integer, by symmetry of the product of integral divided differences. Its p-adic valuation can be summed over ordered distinct pairs. Lemmas A1 and A2 and the product formula for the resultant yield

$$
v_p\left(\frac{\operatorname{disc}F_{p^k}}{\operatorname{disc}F}\right)\ge d(p^k-1)(a_p-k+1-r_p)_+.
$$

Here x₊ = max(x,0). In taking the positive part we also used integrality of the quotient. Hadamard’s determinant inequality applied to rows (1,αⁿ,…,αⁿ⁽ᵈ⁻¹⁾) gives

$$
\log|\operatorname{disc}F_n|\le d\log d+2(d-1)nL.
$$

It follows for every k ≥ 1 that

$$
\boxed{\quad (p^k-1)(a_p-k+1-r_p)_+\log p\le E+2p^kL.\quad}
$$

No unramified-prime assumption was used.

## Lemma A4. Summing the prime powers

For each prime put eₚ = max(0,aₚ−⌊2rₚ⌋). If eₚ > 0, take k = eₚ in A3. The factor aₚ−k+1−rₚ is then ⌊2rₚ⌋+1−rₚ ≥ 1/2. For n = p to the power eₚ this gives

$$
\left(\tfrac12-\frac{2L_0}{\log 2}\right)n\log p\le\max(E,0)+\tfrac12\log p.
$$

The coefficient on the left is positive. For n sufficiently large depending only on L₀, absorb the last term into half the left side. For bounded n also p ≤ n, so in both cases

$$
p^{e_p}\log p\ll_{L_0} B.
$$

The primes with eₚ ≥ 1 therefore satisfy p log p ≪ B and contribute O(B/log(2+B)) to the sum of their logarithms by the elementary Chebyshev bound Σ_{p≤x} log p ≪ x. For detail, when B is large, the primes up to √B contribute O(√B), and larger ones must be O(B/log B). The additional powers with eₚ ≥ 2 have p ≪ √B and eₚ log p ≪ log(2+B), so contribute at most O(√B log(2+B)), which is also O(B/log(2+B)). The constants here may depend on L₀.

Finally aₚ ≤ 2rₚ+eₚ. Summation gives the claimed inequality since Σ rₚ log p = A. The bound on A follows by multiplying

$$
|G(\alpha)|\le\|G\|_1\max(1,|\alpha|)^{\deg G}
$$

over the d roots. This completes the proof.

# A separate normalized consequence

For bounded L, with no small fixed upper threshold, there is also a bound on the amount by which the divisor can exceed the geometric mean of the resultant. As d tends to infinity, write h = log H. Then

$$
(\log q-A)_+\ll \frac{H+\log q}{\sqrt h}.
$$

In particular, for q bounded by a fixed power of d the excess is at most o(log d), regardless of the degree and length of G. This estimate matters if G is very large but its resultant is relatively small.

**Proof.** Bound the left side above by Σ over p dividing q of (aₚ−rₚ)₊ log p. Put Y = H/√h. For p ≤ Y take k = ⌈log(H+2)/log p⌉. Lemma A3 bounds the summand by (k−1)log p + O(1+L), hence by O(h). There are O(Y/log Y) such primes by Chebyshev’s estimate, so they contribute O(H/√h). For p > Y take k = 1. Each summand is at most H/(Y−1)+4L = O(√h), and there are at most log q/log Y such primes. Adding the two estimates proves the assertion.

# Why the hypothesis on powers is legitimate for testing Dobrowolski

Let α be any non-torsion algebraic unit of degree d. If some power αⁿ loses degree, let K = ℚ(αⁿ), e = [ℚ(α):K] > 1, and g = gcd(e,n). The relative norm of α is αᵉ times a root of unity because all the relative conjugates differ by n-th roots of unity. Choose integers a,b with ae+bn = g. Then

$$
\beta=N_{\mathbb Q(\alpha)/K}(\alpha)^a(\alpha^n)^b\in K
$$

is a non-torsion unit of the form ζαᵍ, ζ a root of unity. Its degree d′ is at most d/e. Summing log⁺ moduli over the embeddings of ℚ(α), each embedding of ℚ(β) occurring d/d′ times, gives

$$
\log M(\beta)=\frac{d'}d\,g\log M(\alpha)\le\log M(\alpha).
$$

Iterate as long as a power loses degree. This strictly decreases degree and ends with all distinct powers, equivalently no ratio of distinct conjugates is a root of unity. Along any sequence of starting measures tending to one the final degrees must still tend to infinity. Indeed bounded degree and bounded measure bound all coefficients by the elementary symmetric functions, and non-torsion integral units have measure strictly above one by Kronecker’s theorem. Since (log log d/log d)³ eventually decreases, a hypothetical bounded ratio of log measure to that scale remains bounded after this reduction. The original, unreduced input need not satisfy the content bound.

**Attribution and limits.** The local clustering test came from the gluing assignment, with a second argument based on reduction multiplicities from the unit-mode assignment. Choosing the Gauss valuation separately for each k permits the unrestricted resultant estimate and the normalized version above. The previous [source archive, message 647](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive) uses powered discriminants for concentrated reductions. Here the additional information comes from divisibility of the entire derivative at the specified local precision. No upper estimate on the measure of an unknown unit, or improved unconditional lower estimate on that measure, follows.
