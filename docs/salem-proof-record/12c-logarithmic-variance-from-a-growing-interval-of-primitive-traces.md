# Salem campaign · 12c · Logarithmic variance from a growing interval of primitive traces

**Theorem.** Let F be monic integral with a single root outside the closed unit disk, positive and equal to exp(1/P). Allow arbitrary multiplication and division by cyclotomic polynomials. Assume P tends to infinity. Write Fₐ for the rational function obtained by taking a-th powers of the roots with their signed multiplicities, and put

$$
U_q(t)=\frac1q\sum_{a\mid q}\mu(q/a)\log|F_a(e^{it})|.
$$

For fixed 0 ≤ γ < 1 and 0 < κ < 1/4, uniformly for integers q between 1 and P to power γ, put \(T=P/q\) and \(X=T(\log P)^{1+\kappa}\). Then the positive Fourier frequencies up to 2X already satisfy

$$
\sum_{1\le j\le 2X}|\widehat U_q(j)|\gg X,\qquad
\sum_{1\le j\le 2X}|\widehat U_q(j)|^2\gg X,\qquad
X=(P/q)(\log P)^{1+\kappa}.\tag{1}
$$

Consequently the variance of log |F| on the circle is at least a constant times \(P(\log P)^{1+\kappa}\), regardless of the degree and multiplicity of any cyclotomic modification. For a prime p ≤ P to power γ, the variance of the logarithm of the absolute powered ratio Fₚ/F is at least a constant times \(pP(\log P)^{1+\kappa}\).

The argument bounds the distance of a real sequence from the integers by proving uniform distribution modulo one. It needs neither the existence of a sequence of Salem numbers tending to one nor any lower bound for their degrees. We supply the exponential-sum estimates including their dependence on growing order.

# 1. Reduction to one real sequence

Let μ be the Möbius function and define

$$
\beta_m=\frac1m\sum_{l\mid m}\mu(l)
\left(e^{m/(lP)}-e^{-m/(lP)}\right).
$$

With \(v(j)=2\widehat U_q(j)\), the integer Euler product identity of [12a, equations (2)–(3)](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md) gives

$$
\beta_{qn}-\sum_{\substack{k\mid n\\(k,q)=1}}\frac{\mu(k)}k v(n/k)\in\mathbb Z.\tag{2}
$$

Indeed the squarefree divisors of qn split into a divisor of q and a divisor of n coprime to q. Thus the difference is the primitive trace integer at qn.

We will establish

$$
\frac1X\sum_{X\le n\le2X}\operatorname{dist}(\beta_{qn},\mathbb Z)\longrightarrow\frac14.\tag{3}
$$

Given this, (2) bounds the sum from above by

$$
\sum_{j\le2X}|v(j)|\sum_{X/j\le k\le2X/j}1/k\ll\sum_{j\le2X}|v(j)|,
$$

since the inner harmonic sum is over positive integers in a doubled interval. Thus (1) follows by Cauchy, and the variance statements follow by Parseval.

# 2. A mean value estimate with explicit dependence on order

Here and below e(t) denotes exp(2πit). For sufficiently large integers l and s ≥ 0, let Jₛ,ₗ(Y) be the number of solutions in 1 through floor Y of

$$
\sum_{i=1}^s x_i^j=\sum_{i=1}^s y_i^j,\qquad 1\le j\le l.
$$

Put K = l(l+1)/2 and s = rl, with r a nonnegative integer at most ceil(6l log(2l)). We claim that

$$
J_{rl,l}(Y)\le
\exp(C r l^2\log^2(2l))\,Y^{2rl-K+\Delta_r},\qquad
\Delta_r=K(1-1/l)^r,\qquad Y\ge1.\tag{4}
$$

This form of classical efficient differencing needs only congruences at one prime in each induction step. Here is a counting proof.

The case r = 0 is immediate. In a step from s = rl to s+l, if \(Y\le (2l)^{20l}\), the trivial bound Y to power 2(s+l) would lose O(l³ log l) in the logarithm. For the desired uniform bound at small r use instead

$$
K-\Delta_{r+1}\le (r+1)K/l\le (r+1)l.
$$

The trivial bound then proves (4) directly. Assume henceforth Y exceeds this cutoff.

If a side has fewer than l distinct entries, it has at most l to power s+l times Y to power l−1 choices. Fixing any s entries on the other side leaves at most l! choices by the first l power sums and Newton's identities. This contribution is absorbed by (4), since the exponent on Y there is at least s+l.

Otherwise choose l distinct entries on each side, with at most (s+l) to power 2l choices of slots. There is a list of 2l³+1 primes in [Y to power 1/l, twice Y to power 1/l], by the prime number theorem for large l. We only need (4) for sufficiently large l. Each nonzero difference between the selected entries on one side has fewer than l prime factors in the interval, counting distinct primes. Thus at least one listed prime p separates the l entries modulo p on both sides.

Fix the slots and p. Write S for the exponential sum in l coefficients over the full range and Sᵤ for its restriction to one residue u modulo p. Let G be the sum for the l selected entries restricted to distinct residues, using the phase given by their summed powers. By orthogonality the solution count for these restrictions is

$$
\int |G|^2|S|^{2s}\le p^{2s}\max_u\int |G|^2|S_u|^{2s},
$$

where the integrals are over the unit l-dimensional torus. This is the power mean inequality, with the same bound trivial at s = 0.

Translate all entries by −u, preserving the equalities by the binomial theorem. The selected l-tuples now have equal sums of j-th powers modulo pʲ. Fix the first selected tuple. There are at most

$$
l!\prod_{j=1}^l p^{l-j}=l!\,p^{l(l-1)/2}
$$

choices of the second one modulo p to power l. Indeed first lift the target power sums from modulus pʲ to modulus p to power l. The target fixes the unordered entries modulo p by Newton since p > l. Each ordering with distinct residues lifts uniquely one digit at a time because the Jacobian determinant is a Vandermonde times l!, invertible modulo p. This digit step follows directly by first-order Taylor expansion in multiples of the previous modulus. Since p to power l is at least Y, the residue classes determine the original entries.

After these choices, rescale the remaining variables by dividing by p after translation. The remaining equations have prescribed differences of power sums. By orthogonality and the triangle inequality their number of solutions is at most Jₛ,ₗ(ceil(Y/p)), since translation of an entire interval preserves the zero-difference mean value and each nonzero Fourier coefficient of the absolute power is bounded by its integral. Thus, apart from the slot and prime counts, the good contribution is bounded by

$$
p^{2s}Y^l\,l!\,p^{l(l-1)/2}J_{s,l}(\lceil Y/p\rceil).
$$

Insert (4), bound the ceiling by 2Y/p, and use p ≤ twice the l-th root of Y. The exponent on Y is

$$
2s+l-K+\Delta_r+\frac{K-\Delta_r+l(l-1)/2}{l}
=2(s+l)-K+\Delta_{r+1}.
$$

All extra factors cost at most exp(C₀ l² log²(2l)) in this step since s = O(l² log(2l)). The small-support contribution fits within the same enlargement after increasing C. This proves (4) by induction.

# 3. Uniform cancellation for polynomials

Let R be a real polynomial of degree k with leading coefficient α. Suppose k tends to infinity, M is an integer and

$$
\frac{\log M}{k^3\log^3(2k)}\to\infty,\qquad
|k\alpha|M\le1/4,\qquad |k\alpha|M^{k-1}\ge1.\tag{5}
$$

We claim

$$
\sum_{n=1}^M e(R(n))=o(M)\tag{6}
$$

uniformly under (5), with arbitrary other coefficients. Set l = k−1 and s = l ceil(6l log(2l)). For each shift y between 1 and M, write the sum in (6) as a sum of e(R(y+h)) over h in the corresponding interval inside [−M,M]. Fourier completion of that interval gives an upper bound

$$
C\int_0^1\min(2M+1,1/\|\theta\|_{\mathbb R/\mathbb Z})
\left|\sum_{|h|\le M} e(R(y+h)+h\theta)\right|\,d\theta.
$$

This follows by Fourier inversion of the interval indicator using the geometric series bound. The weight has integral O(log M). Average over y.

For fixed θ raise the inner exponential sum to power s. Up to a unit scalar it is

$$
\sum_{\mathbf m} c_{\mathbf m}e\left(\sum_{j=1}^{l}\gamma_j(y)m_j\right),
\qquad |m_j|\le sM^j,\qquad
\gamma_l(y)=k\alpha y+\text{constant}.
$$

Here mⱼ groups s-tuples by their summed j-th powers of h. The coefficients include the top degree terms αhᵏ, independent of y. By counting pairs of tuples with identical m, their squared absolute values sum to at most Jₛ,ₗ(2M+1).

Use Cauchy over all mⱼ except mₗ at cost at most (3s) to power l−1 times M to power K−l. For the last coordinate, any sum with coefficients bₐ indexed by |a| ≤ sMˡ obeys

$$
\sum_{y=1}^M\left|\sum_a b_a e(a\gamma_l(y))\right|^2
\le C\left(sM^l+\frac{\log(2M)}{|k\alpha|}\right)\sum_a|b_a|^2.
$$

Indeed the Gram matrix on the y indices has diagonal at most 2sMˡ+1. By (5) its off-diagonal magnitudes are bounded by a constant divided by |kα| times the reciprocal distance of the indices. Sum by rows and use the equality of the squared operator norms of a matrix and its adjoint.

Combining these estimates with (4) gives, for the inner exponential sum Sᵧ at fixed θ,

$$
\frac1M\sum_{y=1}^M|S_y/M|^{2s}
\le \exp(O(k^3\log^3(2k)))\log(2M)\,M^{-1+\Delta_r},
\qquad r=\lceil6l\log(2l)\rceil.
$$

Here (5) bounds the reciprocal spacing by Mˡ and Δᵣ tends to zero. The right side is at most M to power −1/2 for large k. Taking the 2s-th root and multiplying by O(log M) still tends to zero since s log log(2M) = o(log M) by (5). This proves (6).

# 4. Uniform distribution of the primitive exterior term

Fix a nonzero integer h₀. Set \(B=(\log P)^\kappa\), so X = TB log P. On [X,2X] drop all terms with l > 4B in β at qn and all terms with negative exponents. Their total is o(1) uniformly, since qn has order PB log P, the largest discarded exponential is at most √P, and the number of divisors is P to power o(1).

Divide n into residue classes modulo W = floor(4B) factorial. The divisibility conditions l dividing qn are constant on each class for l ≤ 4B. There the remaining expression extends to the smooth function

$$
g(x)=\frac1{qx}\sum_{\substack{l\le4B\\l\mid qn}}\mu(l)e^{x/(lT)},
\qquad g_1(x)=e^{x/T}/(qx).
$$

The e raised to a power in these expressions denotes the ordinary real exponential. For integers 0 ≤ j ≤ Cγ B with any fixed constant Cγ depending only on γ we have

$$
g^{(j)}(x)=(1+o(1))g_1(x)T^{-j},\qquad X\le x\le2X.\tag{7}
$$

Indeed the relative sum of absolute errors in differentiating the leading term is at most the geometric sum of (jT/x)ᵐ for m ≥ 1. The remaining positive exponentials have a factor at most exp(−x/(2T)) and the same derivative bound in absolute units of g₁(x)T⁻ʲ, since every extra inverse power of l is at most one.

Starting at any current point n₀ on the progression choose k nearest to 1+log(g₁(n₀))/log T. Write

$$
\sigma=k-\frac{\log g_1(n_0)}{\log T},\qquad
\tfrac12\le\sigma\le\tfrac32,\qquad
M=\left\lfloor T^{(\sigma+1/4)/k}\right\rfloor.
$$

Then k is between fixed positive multiples of B depending only on γ. Take a block n = n₀+Wj for j from zero to M−1 when it fits. The variation of x/T on the block tends uniformly to zero.

Expand h₀g(n₀+Wj) as a Taylor polynomial in j of degree k. By (7) the leading coefficient α satisfies

$$
|k\alpha|=T^{-\sigma+o(1)},\qquad
\log M\asymp_\gamma\log P/B.
$$

Indeed log W = O(B log(2B)) and both k log W and log(k!) are o(log T). The Taylor error is bounded by

$$
T^{-\sigma-1+o(1)} M^{k+1}\le T^{-3/4+o(1)}.
$$

Consequently (5) holds, since B⁴ log³(2B) = o(log P), |kα|M tends to zero, and \(|k\alpha|M^{k-1}=T^{1/4+o(1)}\). The block average of e(h₀g(n)) tends to zero uniformly by (6), with an immaterial translation of the integer interval.

Repeat on each progression until the next block no longer fits. The total discarded length in indices across all progressions is at most W times the maximum block size, P to power o(1), whereas X is at least P to power 1−γ. Thus

$$
\frac1X\sum_{X\le n\le 2X}e(h_0\beta_{qn})=o(1).
$$

Approximate distance to the nearest integer by periodic trigonometric polynomials uniformly. Its mean is 1/4. This proves (3) and completes the theorem.

# 5. Limitation

The trace congruences needed here extend only through index \(2P(\log P)^{1+\kappa}\). In particular, on the putative Dobrowolski scale the real countermodel with an integral prefix in [3d](batch-3d-a-real-model-for-all-powers-and-primitive-twists.md) satisfies these bounds as well. The proof exploits quantization on a growing frequency interval. It does not turn it into a contradiction for integral polynomials of arbitrary degree.
