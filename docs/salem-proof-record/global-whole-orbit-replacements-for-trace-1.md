# Salem campaign · Global whole-orbit replacements for trace −1

**Decision.** A genuine global minimum exists. Every strict improvement must alter a bounded prefix of the current signed power sums. Even when this prefix is frozen, feasible exchanges can move counts on a prime grid in every direction after convexification. This does not produce an improving exchange.

# 1. The global minimum

Fix a Salem number of trace −1 and trace degree d with ordinary angles tᵢ in increasing order in turns on (0,1/2). Take disjoint squarefree monic cyclotomic trace products G,C with degree difference d−1 and root-sum difference in {−2,−1,0}. Let D count G angles minus C angles through t, S count ordinary angles through t and E = D−S. Impose D(tᵢ) = i. Every strict solution for log s ≤ 10⁻⁴ satisfies these requirements by [the residue test](full-integral-residue-moments-give-a-uniform-gap-for-cyclotomic-interlacing.md) and alternation. The [block construction](exact-node-matching-and-a-quantitative-obstruction-between-nodes.md) gives a feasible pair of trace difference zero.

$$
M=\max_{0\le t\le1/2}\max\{-E(t),E(t)-1\}.
$$

This nonnegative integer has an attained minimum by well-ordering. Zero is equivalent to strict alternation since every event is a unit jump and the count ends at zero. For M ≥ 1 there is an open interval I of length ℓ with E = −M or M+1 since the right endpoint has E = 0.

# 2. What any strict improvement must change

Extend δ = D′−D oddly to the full circle. Write P̂(z) = z^{deg P}P(z+1/z). The lift ratio (Ĝ′ Ĉ)/(Ĉ′ Ĝ) has degree difference zero. By cyclotomic factorization and Möbius inversion it is a finite product

$$
\prod_{n\ge1}(1-z^n)^{b_n},\qquad b_n\in\mathbb Z.
$$

The distributional derivative of δ is the signed measure of the replacement roots. Endpoint lifts count twice, agreeing with odd reflection by degree neutrality. Taking Fourier coefficients against exp(−2πikt) and summing kth powers of nth roots of unity gives

$$
2\pi i\widehat\delta(k)=c_k=\sum_{n\mid k}\frac{n}{k}b_n,\qquad k>0.
$$

At the first changed index m, cₘ = bₘ is a nonzero integer. Parseval gives ‖δ‖₂ ≥ 1/(√2 π).

**Maximum test.** If M decreases, δ has one sign and magnitude at least one throughout I. Also |δ| ≤ 2M since the new range is [1−M,M] and the old one is [−M,M+1]. Suppose the first K positive lifted power sums of the signed correction are unchanged. Project the indicator of I onto frequencies above K in absolute value. Its projected squared norm is at most 2/(π²K) by the interval Fourier formula. The mean of δ vanishes by oddness. Thus

$$
\ell\le\left|\int_I\delta\right|\le\frac{2\sqrt2\,M}{\pi\sqrt K}.
$$

Any strict improvement must alter a moment by index ⌊8M²/(π²ℓ²)⌋+1. The cutoff depends on the current correction and does not bound conductors.

**Quadratic test.** Let Y be the odd extension of E−1/2 from the half-circle. The defect 2∫₀^{1/2} E(E−1) dt equals ‖Y‖₂²−1/4. When the first K moments agree its change is

$$
\|\delta\|_2^2+2\langle Y,\delta\rangle\ge\|\delta\|_2\big(\|\delta\|_2-2\|P_{>K}Y\|_2\big).
$$

Once the projected tail norm is below 1/(2√2 π), every nonzero such exchange strictly increases this defect. No attainment assumption on this secondary objective is needed.

**Support test.** For a strict maximum improvement, ‖c‖₂ = √2 π ‖δ‖₂ ≤ 2√2 π M. If k is the number of nonzero bₙ, inversion gives bₙ = Σ_{j|n} μ(j)c_{n/j}/j. On the support the terms j ≤ k have combined norm at most (1+log k)‖c‖₂ by the triangle inequality. The remainder per coordinate is at most ‖c‖₂/√k by Cauchy–Schwarz. Thus

$$
\sqrt k\le\|b\|_2\le(2+\log k)\,2\sqrt2\,\pi M.
$$

This bounds the number of binomial factors changed. Their indices remain uncontrolled.

# 3. A prime grid cannot certify improvement by linear separation

Fix the current pair, any finite prefix K and a prime q ≥ 5 avoiding the current conductors. Write h = (q−1)/2. On the grid a/q, 1 ≤ a ≤ h, the convex hull of feasible count changes preserving the prefix, trace difference, degree and all ordinary node counts is the entire real space of dimension h. Feasibility here imposes no bound on M after the change.

For odd n > K let Aₙ have angles j/n for 1 ≤ j ≤ (n−1)/2. Its lift is (1−zⁿ)/(1−z), so the root sum is −1. For k = 2 or 4 use the ratio

$$
A_{n+k}A_m/(A_n A_{m+k}).
$$

It preserves degree, trace difference and the initial lift coefficients through K, hence also the initial power sums. Choose n,m odd with residues r,u modulo q avoiding 0,−k. At every old odd prime divisor of conductors choose residues avoiding 0,−k, including the primes of n and n+k when choosing m. CRT permits these choices and all four indices are pairwise coprime and coprime to earlier conductors. At each tᵢ prescribe the same floor difference ⌊(n+k)tᵢ⌋−⌊ntᵢ⌋ for n and m, for instance the lower possible value. Kronecker density in the successive progressions applies because 1 and the tᵢ are rationally independent. To see independence, exponentiate an integer relation and send one selected unit conjugate to s by Galois action. All others stay on the unit circle since no inverse pair was selected. Taking moduli kills each coefficient in turn.

Writing vᵣ = ({ra/q}) over the grid, the change is

$$
v_r-v_{r+k}-v_u+v_{u+k}.
$$

Fresh copies give any signed integer combinations. A real linear functional annihilating these directions makes ℓ(v_{2j}) and ℓ(v_{4j}) affine in j from 1 through q−1 by successive differences. The second list reads the first at indices 2j reduced modulo q. Its increments involve both 2 and 2−q times the first slope, forcing zero slope. Since v_{−r} = 1−vᵣ, the functional annihilates all centered vᵣ.

For completeness extend the functional coefficients oddly to the multiplicative group modulo q. The sums against a ↦ {ra/q}−1/2 vanish for every r. Multiplicative Fourier inversion gives zero odd character coefficients of the extension, since for each odd character χ the kernel transform is

$$
\sum_{a=1}^{q-1}(a/q-1/2)\chi(a)=-L(0,\chi)\ne0.
$$

Here the equality is the standard generalized Bernoulli formula, and nonvanishing follows from the primitive odd functional equation and Dirichlet nonvanishing at one. Even coefficients vanish by oddness. Thus the functional is zero. The directions span, and their integer combinations have full convex hull.

**Limit.** The grid result does not ensure an integer point in the desired box. Even a successful grid choice may worsen the count elsewhere. Nothing here forces a change of the initial moments that improves all worst intervals without creating another. The same original Salem field is retained throughout. No special splitting prime or extra growth hypothesis is assumed.
