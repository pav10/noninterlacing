# Salem recovery 6 · Short multiples over the reals and the integers

**Complete recovered separation.** All logarithms are natural. Let F be a Salem minimal polynomial of degree n tending to infinity, λ ≤ 2, L = log λ, H = log n and h = log H. Fix D > 0 and put N = floor(D n r H/h) for integral r ≥ 1. Norms below are Euclidean norms of coefficient vectors.

There is a real multiple of Fʳ of degree at most N, constant coefficient one and norm at most exp(O_D(r)). If in addition L ≤ C(h/H)³ for a fixed C and r ≥ H/h, the minimum norm of a nonzero **integer** multiple of Fʳ of degree at most N lies between exp(c r h) and exp(C′ r h), for positive constants depending only on C,D.

The second statement is conditional on inputs at the specified scale. It gives no existence or exclusion of such a sequence. The real estimate uses the crowded-arc argument in [the project archive, message 599](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive).

# Real multiples

## Lemma 1. Energy of the unit roots

Let U contain the n−2 ordinary roots and Sⱼ be their j-th power sum. Then

$$
\sum_{j\le n}\frac{|S_j|^2}{j}\ll nH.
$$

The full discriminant is a nonzero integer. The O(n) pairs involving the two real roots each have distance at most four, so the sum of log distances over ordinary unordered pairs is at least −O(n). At a = exp(−1/n), expand the logarithm to get

$$
\sum_{j\ge1}\frac{a^j|S_j|^2}{j}=-\sum_{u,v\in U}\log|1-au\bar v|.
$$

The diagonal costs O(nH). Off diagonal use |1−az| ≥ √a |1−z| for |z| = 1. The loss is O(n) and the distance bound applies. Since aʲ ≥ exp(−1) through n, the estimate follows.

## Lemma 2. A determinant ratio for the endpoint

Let Vₘ have rows indexed by u in U and 0 ≤ l < r, columns 0 ≤ j < m and entry binom(j,l)uʲ. Let Gₘ = Vₘ Vₘ* where the star denotes conjugate transpose. It is positive definite for m ≥ r(n−2) by confluent interpolation. Vanishing of the rows on a coefficient vector means vanishing to order r at each u.

The minimum squared norm of such a polynomial of degree at most m and constant one is

$$
R_m=\frac{\det G_{m+1}}{\det G_m}.
$$

Indeed the minimum is the reciprocal of the squared norm of the projection of the first coordinate vector onto the null space, by Cauchy–Schwarz with equality on that projection. The squared projection is one minus the quadratic form of the inverse Gram matrix on the first column. The determinant lemma gives the Gram determinant after deleting that column divided by the full determinant. By Pascal’s identity the shifted columns result from multiplying Vₘ by a block triangular row transformation of diagonal u in each block, of determinant modulus one. This proves the formula. Conjugation preserves the constraint space so the unique minimizer is real. Enlarging the degree makes Rₘ nonincreasing.

## Lemma 3. Counting crowded arcs

Put M = floor(N/3), t = M/(nr), and fix a sufficiently small absolute δ > 0. Use circular distance measured in radians. At dyadic scales s = 1,2,4,… up to n, mark a root if its radius s/n arc contains more than δts roots. Let q(s) count the marked roots. Then

$$
\sum_s ts\,q(s)\ll_\delta \frac{nH}{\log t}.
$$

For each marked root use its largest marked scale. Greedily select disjoint such arcs by decreasing radii. Write sᵢ for their scales and bᵢ for their populations. A rejected center lies within twice a selected radius of at least its own size. The enlarged selected arc contains O(bᵢ) roots by maximality at the next dyadic scales. Indeed sᵢ ≤ n/(δt), so these scales exist for large n. Charging each center’s smaller marked scales by their geometric sum gives a total Oδ(Σ bᵢ²).

For clarity take the Fejér kernel of order J normalized to integral one on probability Haar measure. Its sine quotient formula gives a lower bound cJ within c/J of zero and Fourier coefficients between zero and one supported at frequencies below J. Let V be its convolution with the counting measure of U. For indices i with

$$
\frac{n}{s_i\sqrt t}\le J\le c_0\frac n{s_i}
$$

and small fixed c₀, the contribution from the selected arc is at least c′J bᵢ on an arc of length comparable to 1/J around its center. This exceeds twice the mean n−2 for large t since J bᵢ ≥ δn√t. Even on overlaps the contributions sum to at most V because the source arcs are disjoint. Thus their squared lower bounds sum pointwise to at most four times the squared deviation of V from its mean, where any such arc is active. Integration and Parseval give

$$
J\sum_{i\text{ active}} b_i^2\ll\sum_{1\le j\le J}|S_j|^2.
$$

Sum over integers J ≤ n with weight 1/J². Each active interval contributes a harmonic sum comparable to log t, since its lower endpoint is at least δ√t. On the right each j has total weight O(1/j). Lemma 1 proves the result.

## Lemma 4. A bound for the remaining rows

Fix a scale s and use only unmarked rows, writing xⱼ for any linear combination of their entries continued to j ≥ 0. Put a = s/n and

$$
f(z)=\sum_{j\ge0}e^{-aj}x_j z^j,\quad B(z)=\prod_{u\ {\rm unmarked}}\left(\frac{z-e^{-a}\bar u}{1-e^{-a}uz}\right)^r,\quad R=e^{a/2}.
$$

Each row sums to a constant times zˡ/(1−exp(−a)uz) raised in the denominator to power l+1. Consequently f/B is regular outside the unit disk including infinity, where it vanishes. Its squared circular mean cannot increase there by its negative-power Laurent expansion. Since |B| = 1 on the circle, the squared mean of f on radius R is at most the squared maximum of |B| there times the squared mean of f on radius one.

For a single Blaschke factor with zero w, its squared modulus at z of modulus R equals

$$
1+\frac{(R^2-1)(1-|w|^2)}{|1-\bar w z|^2}\le 1+\frac{C_1 a^2}{a^2+\theta^2},
$$

where θ is the circular angular difference. This follows by expanding the denominator and using 0 < a ≤ 1. Every arc of length a contains at most δts unmarked roots, since if it contains one its radius-a arc covers the others. Summing over successive arcs of length a on both sides, using convergence of the inverse-square sum, gives log max |B| ≤ C₂δrts.

The tail of the squared coefficient norm of f from M onward is at most exp(−aM + 2C₂δrts) times its full norm squared. Since aM = rts, take δ small and n large so this is at most half. Removing the damping gives

$$
\sum_{j<2M}|x_j|^2\le 2e^{4rts}\sum_{j<M}|x_j|^2.
$$

## Lemma 5. Summing the determinant growth

By the variational characterization at most r q(s) generalized eigenvalues of (G₂ₘ,Gₘ), here with m = M, exceed the threshold of Lemma 4. The retained row coefficient space has precisely this codimension. The last scale has q = 0. Starting with the logarithm of the first threshold for every eigenvalue and adding successive increments for at most r q(s) eigenvalues gives

$$
\log\frac{\det G_{2M}}{\det G_M}\ll nr^2t+r^2\sum_s ts\,q(s)\ll_D Mr.
$$

Here t is comparable to H/h and log t to h. The left side sums log Rₘ for M ≤ m < 2M, so log R₂ᴹ, meaning log of the ratio at index 2M, is O_D(r) by monotonicity. Multiply the real minimizer of Lemma 2 by (1−λz)ʳ(1−ρz)ʳ. Its constant stays one, the extra coefficient length is at most 6ʳ, and 2M+2r ≤ N for large n. The convolution norm inequality proves the real estimate.

# Integer multiples

## Lemma 6. Forced power factors

Assume L ≤ C(h/H)³ and r ≥ H/h. Let Q be a nonzero integral multiple of Fʳ of degree at most N with log norm at most c r h. Choose P = a H²/h with a > 0 small enough that DaC ≤ 1/4, and primes P/2 < p ≤ P. The minimal polynomial Fₚ of λᵖ has degree n. A collision of powered conjugates could be moved by Galois action to a collision involving λ, the unique conjugate of its modulus. The polynomials for distinct p are distinct by their exterior roots.

If Fₚ occurs with multiplicity j < r h/(4H), the Hasse derivative Q^[j], the coefficient of Yʲ in Q(X+Y), is nonzero at λᵖ. It belongs there to pʳ⁻ʲ ℤ[λ]. Indeed F(λᵖ) is congruent to F(λ)ᵖ modulo p and at least r−j copies of F remain undifferentiated. Monic division makes the cofactor integral. Taking absolute field norms and using Cauchy–Schwarz at each embedding gives

$$
(r-j)\log p\le\frac{NpL}{n}+\log\|Q\|_2+\frac12\log(N+1)+j\log(eN/j),
$$

with the last term zero at j = 0. Only the exterior embedding costs the exponential factor. The right side divided by rh is at most DaC + c + 1/2 + 1/4 + o(1). Indeed log(N+1)/(rh) is at most 1+o(1) uniformly by taking the smallest r, and the increasing function j log(eN/j) at the cutoff has logarithmic factor H+O(h). The left side divided by rh tends uniformly to two. This is impossible for c ≤ 1/4.

Thus every such power factor has multiplicity at least r h/(4H). By multiplicativity of Mahler measure, Jensen’s inequality on the circle and Parseval,

$$
\log\|Q\|_2\ge\log M(Q)\ge\frac{rh}{4H}L\sum_{P/2<p\le P}p\gg_{C,D} rh.
$$

The last step uses the prime number theorem and [Voutier’s lower bound](https://arxiv.org/abs/1211.3110) L ≫ (h/H)³. Taking c smaller than this positive constant proves the lower estimate.

## Lemma 7. Pigeonhole upper estimate

Consider polynomials of degree at most N with digits 0 through B. For each order j < r record the Hasse value at λ in all embeddings. A value has absolute size at embedding α at most

$$
B(N+1)\binom Nj\max(1,|\alpha|)^N.
$$

Distinct algebraic integers differ by at least one in some embedding by the norm. Partition each real coordinate and the real and imaginary parts of one embedding per complex pair into intervals of length 1/3. Each box contains at most one value. Taking logs of the product of the box counts over all j gives at most

$$
nr\log B+O(nr\log(N+1)+nr^2\log(eN/r)+NrL).
$$

Indeed only one real embedding expands and j log(eN/j) increases up to r. This is at most nr log B + O_D(nr² H + NrL), since log r ≤ r and N/r is O_D(nH/h). Choose B the ceiling of exp(Krh) for a sufficiently large fixed K depending on C,D. Then (N+1−nr) log B dominates the error since N is comparable to DnrH/h and L is bounded. Two distinct polynomials have identical data. Their difference is divisible by Fʳ by separability and has norm at most B√(N+1), giving the asserted upper estimate.

**Correction retained from the record.** The lower estimate is absolute. For an unrestricted nonzero constant coefficient there is no corresponding lower bound of this size for the norm divided by that coefficient’s absolute value. Approximate the real cofactor by rational coefficients keeping constant one and clear denominators. The ratios approach the real one.
