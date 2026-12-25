# Salem campaign · 12d · Exact limit of initial-coefficient Frobenius tests

**Result.** A relatively short integral prefix implies many of the inequalities suggested by the divided Frobenius polynomials. The [real countermodel in 3d](batch-3d-a-real-model-for-all-powers-and-primitive-twists.md) satisfies them together with the earlier resultant and twist bounds. It is a counterexample to using this collection of tests as an exclusion, not an algebraic counterexample to either target.

# 1. Prefix transfer

Let F be a real monic reciprocal polynomial of degree d with roots exp(±L), 0 < L ≤ 1, and all other roots on the unit circle. Assume the first J coefficients after the leading one are integers, with

$$
J\le d,\qquad JL\ge 8\log(2d).
$$

Write Fₐ(z) = ∏ᵢ(1−αᵢᵃz) using all roots of F. Write sₙ for their power sums. For a prime p and positive integers a,j put b = apʲ and Q = p to power 1+vₚ(a).

**Claim.** The first nonzero coefficient of Fᵦ−Fₐ is at an index k at most max(1,floor(J/b)), and has absolute value at least Q. Thus for every r > 0,

$$
\int_{\mathbb T}\log|F_b(rz)-F_a(rz)|\ge\log Q+k\log r.
$$

All circle integrals have mass one. In particular

$$
\|\log|F_b|-\log|F_a|\|_1\ge 2\log Q-(a+b)L-2\log 2.
$$

For 0 < r < exp(−bL),

$$
\|\log|F_b(rz)|-\log|F_a(rz)|\|_1\ge Qr^k/2.
$$

**Proof.** Complete the prefix arbitrarily to a monic integral polynomial of degree d. The coefficient at index l of the powered reciprocal product is an integral symmetric polynomial of root degree al. Hence only the original coefficients through al enter, by the fundamental theorem on symmetric polynomials with their usual weights. This proves agreement with the corresponding completion through index floor(J/a).

For an integral matrix V,

$$
\operatorname{tr}(V^{pn})\equiv\operatorname{tr}(V^n)\pmod{p^{1+v_p(n)}}.
$$

Group closed paths in the trace expansion by primitive cyclic words of length e. A word of weight w, the product of its entries, contributes e times w to power n/e when e divides n. For common lengths e dividing n use the divisibility of wᵖᵐ−wᵐ by p to power 1+vₚ(m), from Fermat's congruence and repeated binomial lifting. Each new divisor of pn has p-valuation 1+vₚ(n). This proves the trace formula. Apply it to each exterior power of the companion matrix of the completion. The powered polynomial coefficients are signed traces on these exterior powers. Iteration shows that Fᵦ−Fₐ has coefficients divisible by Q through index floor(J/b).

If b ≤ J put m = floor(J/b). Then bm ≥ J/2 and am ≤ bm/2. Thus

$$
s_{bm}-s_{am}\ge e^{bmL}-e^{bmL/2}-2d>0.
$$

Equality of the two powered polynomials through m would imply equality of these sums by logarithmic differentiation. This proves the claim in this case. If b > J the same estimate with m = 1 bounds the first coefficient difference in absolute value from below by b ≥ Q. Indeed exp(xL)/x increases for x ≥ J and exp(JL) ≥ (2d)⁸ with J ≤ d.

Divide by zᵏ and use Jensen for the radial assertion. The upper bound of the log difference of the polynomials in absolute value by log 2 plus the larger of their two log absolute values gives the circle assertion, since the two logarithmic measures are bL and aL. For the interior estimate take the analytic logarithm of Fᵦ/Fₐ vanishing at zero. Its leading coefficient equals that of Fᵦ−Fₐ. Test the k-th Fourier coefficient of its real part on the indicated radius.

# 2. Products over primitive rotations

For each index pair (a,m) form the product

$$
G_{a,m}(z)=\prod_{\operatorname{ord}(\zeta)=m} F_a(\zeta z).
$$

Take products U,V of these polynomials with nonnegative integer multiplicities. Let wₐₘ be the nonzero array of differences of multiplicities. Denote by A the largest a used, by C the least common multiple of all m used, and by R the number of distinct a in the support of the difference. Put M = Σ |wₐₘ| φ(m). Along a sequence of such data assume

$$
ACR=o(J),\qquad R\log(4/L)+\log(dM)=o(JL/A).
$$

Then U−V has a nonzero coefficient through index T = floor(J/A). If the corresponding difference for every integral completion has content divisible by an integer Q ≥ 1, this first coefficient has absolute value at least Q. The radial Jensen inequality of Section 1 follows again.

**Proof.** If there were agreement through T, logarithmic differentiation would give

$$
\sum_a b_a(k)s_{ak}=0,\qquad
b_a(k)=\sum_m w_{a,m}c_m(k),\qquad 1\le k\le T,
$$

with cₘ the Ramanujan sum. These Ramanujan sums on the residue classes modulo C are linearly independent, being sums of disjoint sets of Fourier characters. Choose a class on which some bₐ(k) is nonzero. On it these integers are constant, and we denote the largest active index by a*. Bounding the contracting and ordinary roots gives

$$
\left|\sum_a b_a e^{akL}\right|\le dM.
$$

Take the last R terms of the progression through T, starting at k₀ ≥ T−CR. Apply the operator

$$
\prod_{a<a_*,\ b_a\ne0}\frac{E-e^{CaL}}{1+e^{CaL}},
$$

where E shifts to the next term. The sum of absolute coefficients is at most one. The smaller exponentials vanish. The largest contributes at least

$$
e^{a_* k_0 L}(L/2)^{R-1},
$$

since its coefficient has absolute value at least one and each difference ratio is at least L/2. This contradicts the displayed assumptions. All the coefficients through T agree with those for an integral completion by weighted degree and multiplication. For the completion the whole rotation products are integral by Galois invariance. The divisibility assertion follows.

# 3. Implication for the current batch

For L comparable to (log log d / log d)³, the countermodel of 3d has a prefix of length floor(d to power 1/2−ε), for any fixed 0 < ε < 1/2. This is more than enough for both tests above when the numbers of powers, largest power, common conductor and logarithms of multiplicities are bounded by fixed powers of log d.

The same example also passes the estimates in [12a](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md), [12b](README.md#source-reference) and [12c](12c-logarithmic-variance-from-a-growing-interval-of-primitive-traces.md). Indeed all uses of integrality there are the primitive traces through indices of size at most a fixed power of log d. Those traces are determined by the prefix. The powered products and Fourier identities themselves remain exact for the real model. In the integral outputs from 12b, it is only the numerical inequalities on the pencil measures that transfer, without a claim that the auxiliary polynomial is integral. The angular-variation assignment supplied the prefix and simultaneous-rotation arguments.
