# Salem campaign · 13d · Exact projection of substitutions and block separation

**Question.** Do gaps produced by replacing X with a high power of X allow one to choose a binomial multiplier of much smaller Mahler measure? For a pure substitution the extra coordinates give no such freedom. With additional low-degree cyclotomic factors there is a quantitative contraction of the extreme block, and a complete separation under height hypotheses.

# 1. Exact projection and translated projection

Use the degree-N convolution and Mahler inequality of [13a](13a-an-antisymmetric-bound-for-binomial-convolution.md). Write

$$
G(X)=\sum_{j=0}^N\binom Nj c_jX^j
$$

for any monic complex polynomial. For positive m and nonnegative a,d with a+md ≤ N, put

$$
H_a(Y)=\sum_{i=0}^d\binom di c_{a+mi}Y^i.
$$

Then M(Hₐ) ≤ M(G). Indeed convolving G with the nominal-degree-N template Xᵃ(1+Xᵐ)ᵈ gives XᵃHₐ(Xᵐ). The template has Mahler measure one and power substitution preserves Mahler measure.

When P = F(Xᵐ) and N = md with F monic of degree d, H₀ is monic and

$$
P\star_N G=(F\star_d H_0)(X^m).
$$

Integrality descends coefficientwise. The resulting output measure can therefore be achieved without the substitution.

# 2. A contraction for normalized derivatives

If the roots of G are zᵢ and \(J=b! G^{(N-b)}/N!\), then

$$
\log M(J)\le \frac bN\sum_i (|z_i|-1)_+\le \frac bN (M(G)-1).\tag{1}
$$

For a proof let D be the diagonal matrix of zᵢ, w the unit constant vector and V an isometry onto its orthogonal complement. The characteristic polynomial of V*DV is G′/N. Indeed the corresponding cofactor in an orthonormal basis ending in w is

$$
G(X)\langle(XI-D)^{-1}w,w\rangle=G'(X)/N.
$$

By polynomial continuation this holds across the roots. Schur triangularization yields an orthonormal basis of the complement with each eigenvalue the average of the zᵢ weighted by the squared coordinate magnitudes of its basis vector. Convexity of (|z|−1)₊ and summation over the basis give a contraction by 1−1/N for the sum, since the diagonal of projection onto the complement is constant. Iterate to degree b and use log⁺ x ≤ (x−1)₊. The last inequality of (1) follows by expanding the product in Mahler measure.

# 3. A short extreme block after padding

Take P = F(Xᵐ)B(X) with F monic integral of degree d ≥ 1 and B a monic cyclotomic product of degree b < m. Let N = md+b. Suppose the convolution Q is integral, G monic with M(G) ≤ M₀ for a fixed constant. Its highest block

$$
K(X)=\sum_{j=0}^b B_j c_{md+j} X^j
$$

is monic integral. Normalized differentiation retains the top b+1 normalized coefficients of G, so K is the convolution of B with J from (1). Hence

$$
\log M(K)\le (M_0-1)b/N.\tag{2}
$$

For b growing, if

$$
b/N=o((\log\log b/\log b)^3),\tag{3}
$$

then all roots of K are zero or torsion for all sufficiently large inputs by [Dobrowolski's bound in explicit form](https://arxiv.org/abs/1211.3110) and Kronecker's theorem. Indeed any nontorsion factor of degree at most b would violate (2), using monotonicity of the displayed scale at large degrees and bounded-degree finiteness. For bounded b the same conclusion holds if b/N tends to zero. If G(0) = ±1 reversal gives the corresponding result for the bottom block.

Suppose K has only zero and torsion roots. Any real root β > 1 of Q satisfies, with H_F the maximum coefficient magnitude of F,

$$
\beta^m\le d H_F M_0\left(\frac{\beta+1}{\beta-1}\right)^b.\tag{4}
$$

Indeed |cⱼ| ≤ M₀ by elementary symmetric functions. Each coefficient of B has absolute value at most its corresponding binomial coefficient. Thus the blocks below X to power md times K have combined absolute value at most d H_F M₀ β to power m(d−1) times (β+1)ᵇ. Use |K(β)| ≥ (β−1)ᵇ and divide. If β is Salem, its degree is at most N. Using Dobrowolski in (4) gives the necessary bound

$$
m\ll (\log N/\log\log N)^3\bigl(\log(d H_F M_0)+b\log\log N\bigr)
$$

for large N with β outside the unit disk as stipulated.

# 4. Exact separation at moderate coefficient heights

In addition let b ≥ 1, F(0) = ±1 and M₀ < 2. With H_B the maximum coefficient magnitude of B, assume

$$
b/N\to0,\qquad H_B\sqrt{b/N}=o(1),\qquad
H_FH_B b/N=o(1),\qquad \log(2H_FH_B)=o(m).\tag{5}
$$

Then eventually either Q = Xᴺ+c₀, or

$$
Q(X)=K(X)R(X^m),\qquad
R=F\star_d H_b,\qquad M(H_b)\le M(G).\tag{6}
$$

Here K and R are monic integral. Under (3) or the bounded-b variant all nontorsion measure in the latter case comes from the unpadded composition R.

## Sampling normalized coefficients

Write G = ∏(X+rᵢ) and \(a_j=c_{N-j}\). Then aⱼ is the mean product of a uniform j-subset of the rᵢ. Put

$$
v=N^{-1}\sum r_i,\qquad V=N^{-1}\sum |r_i-v|^2\le 1+(M_0^2-1)/N-|v|^2.
$$

The inequality follows by expanding the product of max(1,|rᵢ|²). Let R₁,…,R_N be a random ordering and Tⱼ the product of its first j terms. Then

$$
a_{j+1}-v a_j=\frac jN\,\mathbb E[(R_{j+1}-R_1)T_j],
\qquad |a_{j+1}-v a_j|\le M_0 j V/(N-1).\tag{7}
$$

The formula follows by expanding the mean over all positions. The bound follows by swapping R₁ and the next sample in half of the expectation, bounding the product of the other entries by M₀, and using the mean squared difference 2NV/(N−1). The case j = 0 is read as equality with zero.

Since the coefficient at index md in Q equals B₀aᵦ, the number aᵦ is an integer of absolute value below two.

## Case of a nonzero block endpoint

Here |aᵦ| = 1. If |v| < 1 iterate (7) to obtain

$$
1\le |v|^b+\frac{M_0 bV}{N-1}\sum_{j=0}^{b-1}|v|^j.
$$

Cancellation of the geometric sum yields 1−|v| ≤ M₀ bV/(N−1). By the bound on V and (5), V = O(1/N) and 1−|v| = O(b/N²). If |v| ≥ 1, V = O(1/N) and |v|−1 = O(1/N) directly. With ω = v/|v| use (7) and |aⱼ| ≤ M₀ to get

$$
|a_{l+j}-\omega^j a_l|\ll j/N,\qquad 0\le l\le l+j\le N.
$$

The coefficients of R and K in (6) are \(F_i c_{mi+b}\) and \(B_j c_{md+j}\), respectively. Both are integral as entries of Q. The last approximation with j replaced by b−j shows

$$
|Q_{mi+j}-R_i K_j|\ll H_FH_B b/N=o(1).
$$

Thus equality holds by integrality. Section 1 gives the measure assertion.

## Case of a zero block endpoint

Here aᵦ = 0. Then |v| ≤ 4M₀√(b/N) for large N. Otherwise let eⱼ be the elementary symmetric functions of the rᵢ and sₖ their power sums. Newton's identities would imply successively

$$
|e_j|\ge\frac{N|v|}{2j}|e_{j-1}|\qquad (1\le j\le b).
$$

Indeed the first term in j eⱼ has absolute value N|v||eⱼ₋₁|, and by induction the other terms have combined magnitude at most

$$
N|e_{j-1}|\sum_{k\ge2}M_0^k\left(\frac{2b}{N|v|}\right)^{k-1}<N|v||e_{j-1}|/2.
$$

This contradicts eᵦ = 0. By (7) the aⱼ for j between 1 and b have magnitudes O(√(b/N)). The same holds for \(a_{N-j}\). Indeed c₀ is integral by the constant term of Q. If it is zero every nonzero product must avoid a specified zero root, giving \(|a_{N-j}|\) ≤ M₀ j/N. If it has modulus one, reverse G and make it monic. The inverse roots have mean of size O(√(b/N)) since the sum of absolute logarithms of the original moduli is at most 2 log M₀ and hence the sum of |1/rᵢ−conjugate(rᵢ)| is O with a constant depending only on M₀. Use (7) for the reversal.

Finally set zᵢ = rᵢ/max(1,|rᵢ|) and u their mean. Since |u−v| ≤ (M₀−1)/N, u tends to zero. For 0 < ρ < 1,

$$
\frac{|1-\rho+\rho e^{it}r_i|}{\max(1,|r_i|)}
\le\exp\left(-\frac{\rho(1-\rho)}{M_0}
 (1-\Re(e^{it}z_i))\right).
$$

Square the left side. For interior roots bound the quadratic term by ρ² and use 1−x ≤ exp(−x). For exterior roots first divide by their moduli and apply the same bound with the cross term weighted by the reciprocal modulus, which is at least 1/M₀. Multiplication and Cauchy's coefficient estimate with ρ = j/N give

$$
|a_j|\le\frac{M_0\exp(-N\rho(1-\rho)(1-|u|)/M_0)}
{\binom Nj \rho^j(1-\rho)^{N-j}}.
$$

The denominator is bounded below by an absolute constant divided by the square root of 1+min(j,N−j), by Stirling. Thus for m ≤ j ≤ N−m the normalized coefficients are O(exp(−c m)) for some c > 0. By (5) all integral coefficients in the interior blocks vanish, and the earlier estimates kill the endpoint blocks apart from the leading and constant terms. This proves the alternative.

**Scope.** Section 1 is exact at every degree. The rigidity in Section 4 requires (5). The proof does not address all large-height or overlapping blocks. The substitution assignment supplied the projection, derivative and block arguments.
