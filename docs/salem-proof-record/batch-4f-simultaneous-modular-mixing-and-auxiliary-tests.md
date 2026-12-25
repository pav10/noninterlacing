# Salem campaign · Batch 4f · Simultaneous modular mixing and auxiliary tests

**Additional exact tests, recorded separately from the main proofs.**

# 1. Sublist expectation and the genuine gap test

In the two-list notation of [4a](batch-4a-exact-returns-and-prescribed-sparse-ternary-multiples.md), condition on equality. Let Zₖ count pairs of k-element subsets of the left and right slots whose selected sums agree. Then

$$
\mathbb E[Z_k\mid\text{equality}]=\binom jk^2\frac{M_k M_{j-k}}{M_j}\ge\binom jk^2 M_k.
$$

For fixed selections, simultaneous equality of the whole and selected sums is equality on both the selected and complementary slots. Their independent probabilities multiply. Sum and divide by Mⱼ. Convolution by a probability measure contracts the ℓ² norm. At k = ⌊j/2⌋ on the hypothetical sequence in 4a this gives 4 to the power j−o(j), by packing and the central binomial coefficient. This expectation does not force any typical decomposition.

If A + XᵇB vanishes at α, where a = deg A < b and each coefficient ℓ¹ norm is at most W, a nonzero A(α) has absolute norm at least one. At expanding roots bound A by W times the root modulus to power a, at contracting ones use the equality with −XᵇB and at neutral ones use W. Since α is a unit the product gives

$$
1\le W^d e^{-(b-a)L}.
$$

Thus a gap greater than d log W/L forces separate vanishing. Sparse lists alone do not supply gaps at that scale. These observations came from the splitting assignment.

# 2. Phase alignment and the adjacent difference

Use zᵢ = χ(αⁱ), V their mean on m sites, Mⱼ = E|V|²ʲ, B = log(1/Mⱼ). Under the density |V|²ʲ/Mⱼ the probability of 1−|V| ≥ δ is at most exp(B−2jδ) by bounding the numerator directly, for 0 < δ ≤ 1. Subtract V inside each difference and use the squared triangle inequality to get

$$
\sum_{i<m-1}|1-\chi((\alpha-1)\alpha^i)|^2\le4\sum_{i<m}|z_i-V|^2=4m(1-|V|^2).
$$

Thus B = o(j) forces both alignment and vanishing mean square drift. Multiplication by α−1 is injective on ℤ[α] for the non-torsion inputs at issue, so the dual map preserves Haar probability. This does not imply it preserves the tilted probability or makes the two events independent. This was the limit of the dual phase test.

# 3. Simultaneous modular equidistribution

Let α be any algebraic unit of degree d, F its minimal polynomial, G = ℤ[α]/qℤ[α], q ≥ 2 integral. Let D be the image of multiplication by α−1 in G. For the difference W of two independent uniform list sums with repeats, m ≥ 2d+1 and j ≥ 1, W lies in D and, uniformly for b in D,

$$
|D|=\frac{q^d}{\gcd(q,F(1))},\quad \left||D|\Pr(W=b\bmod q)-1\right|\le\left(1+2\sum_{k\ge1}e^{-cjk^2/(dq^2)}\right)^d-1
$$

for an absolute c > 0. No condition on the ramification of q is needed.

The quotient G/D is ℤ modulo gcd(q,F(1)) by evaluating at X = 1, so W belongs to D and the order follows. On the finite character group the transform of W is |V|²ʲ. The characters trivial on D give the main term one after normalized inversion. By Section 2 each remaining term has magnitude bounded by

$$
\exp\left(-\frac j{4m}\sum_{i<m-1}|1-\psi(\alpha^i)|^2\right),\qquad \psi=\chi\circ(\alpha-1).
$$

The notation in the composition means multiplication by α−1. Every fiber of the dual map on its image has size |G|/|D|. This cancels the normalizing factor |D|/|G|. Enlarge the image sum to all nontrivial ψ and keep r = ⌊(m−1)/d⌋ whole consecutive d-blocks in the exponent. Each block is a power basis over ℤ/qℤ, since multiplying by the unit preserves a basis. Hölder across the blocks, including the trivial character and then subtracting it, bounds the error by

$$
\left(\sum_{a=0}^{q-1}\exp\left(-\frac{jr}{4m}|1-e^{2\pi ia/q}|^2\right)\right)^d-1.
$$

Use r/m ≥ 1/(3d) and the chord bound |1−exp(2πix)| ≥ 4 dist(x,ℤ). This proves the estimate from the modular assignment.

If j/(dq² log d) → ∞ this gives relative error o(1). Since exact equality implies zero in G,

$$
\log(1/M_j)\ge d\log q-\log\gcd(q,F(1))-o(1).
$$

For m = d² and j = ⌊m/H²⌋, H = log d, use q = ⌊√d/H²⌋ to get (1/2−o(1))dH. This remains smaller in order than m(log H/H)³. The comparison handles simultaneous prime powers but gives no unrestricted improvement.

# 4. Fixed samples and the quotient

Conditioning the pair of lists to agree costs exactly log(1/Mⱼ) in relative entropy from the original law, since the likelihood ratio is constant on the event. In the hypothetical regime and at the list length in 4a this is o(j). Partition the two lists into disjoint corresponding pairs of blocks of fixed length k, ignoring the remainder. Relative entropy from the product law dominates the sum of the marginal relative entropies over these block pairs by the entropy chain rule. Their laws are identical by separate exchangeability. Thus every fixed k slots on each side have marginal divergence o(1). This supplies no bound on a growing collection of slots from which a coefficient of the quotient by F is computed. The quotient assignment did not establish a further entropy saving.

# 5. Rank

At m = d² and j = ⌊m/H²⌋ the ratio j/d tends to infinity. The powers used are elements of a d-dimensional rational vector space, so rank by itself cannot force independence on typical long lists. Translating every term of a relation multiplies its evaluation by a nonzero field element and does not create an additional independent equation. No bound on simultaneous recurrences was obtained in the rank test.

**Decision.** The modular estimate is an actual arithmetic lower bound. None of the five tests gives the stronger uniform estimate sought in 4a.
