# Salem campaign · Batch 3b · Repeated close encounters are too small

**Theorem.** Use the hypotheses and notation of [3a](batch-3a-what-distinct-prime-powers-must-contribute.md). Fix σ > 1/2, A > 0 and 0 < ε < 1/2. For all sufficiently large d there is a dyadic scale and a subset S of the primes in [P,2P) with

$$
H^{2+\epsilon}\le P\le H^{2+2\epsilon},\qquad |S|\sim A H^2/h^2.
$$

Measure close encounters using

$$
\delta(u,v)=\frac{|u-v|}{\max(1,|u|)\max(1,|v|)},\qquad Z_{ij}^{pq}=\log^+\frac{d^{-\sigma}}{\delta(\alpha_i^p,\alpha_j^q)},\qquad \log^+ x=\max(0,\log x).
$$

Then the total depth after removing the deepest encounter of each ordered conjugate pair satisfies

$$
\boxed{\frac1{|S|^2}\sum_{i,j}\left(\sum_{p\ne q\in S} Z_{ij}^{pq}-\max_{p\ne q\in S} Z_{ij}^{pq}\right)=o(dh^2/H).}
$$

All prime pairs are ordered. No restriction is placed on the distribution of the root moduli beyond the Mahler measure hypothesis.

For A > 1 the mean deficit for these same primes is at least (4−1/A−o(1))dh²/H. Indeed the proof of Proposition 1 in 3a uses only the lower bound log p ≥ (2−o(1))h and pL = o(h) to obtain the stated inequality. Both hold here. Thus repeated encounters at the specified scale cannot account for this deficit. The deepest encounter of each ordered pair and all shallower effects outside this definition remain available.

# 1. Integrated populations near rational angles

Write e(x) = exp(2πix), M = ⌈16·H⁴⁺⁴ᵋ⌉ and take 1/2 < σ′ < σ. For rational classes x modulo one of order at most M, put

$$
n_x(s)=\#\{i:|\alpha_i-e(x)|\le e^{-s}\},\qquad N_k(s)=\sum_{\operatorname{ord}(x)=k}n_x(s),\qquad s\ge\sigma'H .
$$

All depth integrals without limits below run from σ′H to infinity. For a nonempty set T of distinct integers between 1 and M put

$$
w_y=\sum_{t\in T}\sum_{tx=y}n_x,\quad B=\prod_{t\in T}F_t,\quad D=d|T|,\quad J=\log M(B)=L\sum_{t\in T}t.
$$

**Lemma 1.** With constants allowed to depend on the fixed parameters,

$$
\int\sum_y w_y(s)^2\,ds\ll D(H+J).
$$

Indeed B is squarefree by the hypotheses. For each root β write zᵦ = β/max(1,|β|)². By the distance comparison and power series in 3a and the integral discriminant, at r = 1−d⁻ᵇ for b ≥ 2,

$$
\sum_{n\ge1}\frac{r^n}{n}\left|\sum_\beta z_\beta^n\right|^2\le bDH+2DJ+O(D^2d^{-b}).\tag{1}
$$

Choose 1/2 < σ₁ < σ₂ < min(σ′,1). At dyadic U between d to the powers σ₁ and σ₂, sum the order-U Fejér kernels centered at the root arguments, Poisson-smoothed to radii |zᵦ|. The resulting nonnegative function f has mean D and nonconstant Fourier coefficients of modulus

$$
(1-|n|/U)\left|\sum_\beta z_\beta^{|n|}\right|\quad (0<|n|<U).
$$

On an arc of radius c/U around y every root counted by w_y(σ′H) contributes at least c′U. In fact its argument differs from y by O(Md to the power −σ′), and its radius differs from one by the same amount, which is o(1/U). For c small every cosine in the kernel at that displacement is bounded below by a positive constant, as are all radius powers through U. The arcs are disjoint by rational separation. For w_y ≥ 2D/(c′U) integrate |f−D|² on these arcs. For smaller populations use the trivial bound and at most M² centers. Parseval gives

$$
\sum_y w_y(\sigma'H)^2\ll U^{-1}\sum_{1\le n<U}\left|\sum_\beta z_\beta^n\right|^2+M^2(D/U)^2.
$$

The last term is o(d). Sum over the order of H dyadic choices. Each frequency receives weight O(1/n). Equation (1) with b = 3 and monotonicity give the integral bound up to depth 4H.

Beyond depth 4H two distinct powered roots counted at one center satisfy δ(β,γ) ≪ M exp(−s). They have unique centers at that depth, so their total ordered contribution is at most

$$
\sum_{\beta\ne\gamma}\log^+\frac{d^{-2}}{\delta(\beta,\gamma)}.
$$

To bound it, take r = 1−d⁻². The modulus of one minus r times zᵦ times the conjugate of zᵧ is at least both 1−r and √r δ(β,γ). Thus for each unequal pair the displayed summand is bounded by the log of this quantity minus log δ(β,γ) minus half log r. The sum of the first logarithms off the diagonal is at most 2DH, because the total over all pairs is nonpositive by the Fourier expansion and the diagonal logarithms are at least −2H. The sum of the negatives of log δ is at most 2DJ by the discriminant. This gives O(D(H+J)).

For the diagonal, apply (1) to Fₖ and Cauchy–Schwarz to the sum of log|1−r z| over its folded roots. This bounds its absolute value by O(√(d(H+kL)H)), since the squared norm of the second factor is Σ rⁿ/n = 2H. Before damping, the sum is at least −kL by the nonzero integer product of 1−αᵢᵏ, and |1−z| = |1−αᵢᵏ|/max(1,|αᵢᵏ|). The same two lower bounds for the damped factors give

$$
\sum_i\log^+\frac{d^{-2}}{|1-\alpha_i^k|}\ll\sqrt{d(H+kL)H}+kL+1.
$$

For s ≥ 4H, distance exp(−s) from an order-k center implies |1−αᵢᵏ| ≤ 2k exp(−s). A given root is near at most one such center of this order. Summing the last estimate over k ≤ M and t in T bounds the integrated diagonal by d to the power 1/2+o(1). This proves Lemma 1.

**Corollary.** Put aₖ = Nₖ/√k and B₀ as in the display below. Then

$$
\int\sum_x n_x^2\ll dH,\qquad \int\sum_{k\le M}a_k^2\ll B_0=\frac{d h^{3/2}}H .\tag{2}
$$

Use T = {1} for the first bound. For the second use all integers from one to ⌊H²/h³ᐟ²⌋. Contributions from order k have total |T|Nₖ distributed on at most k target centers. Square sums of these separate nonnegative contributions are bounded by the full square sum. Divide the lemma by |T|² and use J ≪ H. These estimates are integrated in depth. In particular the first estimate retains the factor H.

# 2. Selecting the scale

There are order h disjoint dyadic intervals in the required range. For p in such an interval and l < P, p is the unique largest prime divisor of pl. By (2) we can choose one interval with

$$
\int\sum_{P\le p<2P,\ p\ {\rm prime}}\sum_{l<P}a_{pl}^2\ll B_0/h.\tag{3}
$$

Let 𝒫 denote its prime set, m its size, K = Ph/H² and τ = AH²/(mh²). We have m comparable with P/h by the prime number theorem and τ comparable with 1/K. Independently retain primes with probability τ. Lemma 1 with T = 𝒫 gives

$$
\frac1{m^2}\int\sum_y\left(\sum_{p\in\mathcal P}\sum_{px=y}n_x\right)^2\ll d(H/m+PL)\ll Kdh^2/H.\tag{4}
$$

# 3. A lattice sieve

For a unit a modulo k, let Rₖ(a) count ordered distinct primes p,q in 𝒫 with p ≡ aq modulo k. For any fixed 0 < η < 1 and k ≤ P to the power 2−η,

$$
R_k(a)\ll_\eta\frac{P^2}{k\log^2 P}(\log\log P)^{O(1)}.\tag{5}
$$

For larger k, the distinct reduced fractions p/q are spaced by at least k/(4P²), by taking the cross product of two solutions. Thus Rₖ(a) ≪ 1+P²/k.

For (5), the lattice x ≡ ay modulo k has determinant k. A shortest nonzero vector v in the maximum norm has length λ ≪ √k by pigeonhole. It has nonzero coordinates for k > 1, since an axial vector has length at least k and (a,1) with a reduced to a least absolute residue is shorter. The case k = 1 follows from the prime count. The vector v is primitive in this lattice and extends to a lattice basis. Lines det(v,(p,q)) = jk have |j| ≤ 4Pλ/k. The zero line has at most one coprime positive pair. Each other line gives two linear forms uᵢ+tvᵢ on an interval of length at most X = 2P/λ, which satisfies X ≫ P to the power η/2. Their product has two roots modulo every prime ℓ not dividing 2v₁v₂jk.

For clarity, let z = X to the power 1/10. Use squarefree moduli r ≤ z supported on these good primes, and g(r) = 2 to the power ω(r) divided by r. A pair of primes in [P,2P) survives division by all good primes ≤ z. Its indicator is bounded above by the square of the sum of weights λᵣ over the allowed r dividing the product of the forms, with λ₁ = 1. Expanding, the main term is bounded by

$$
X\sum_{a,b}\lambda_a\lambda_b g([a,b])=X\sum_r b(r)y_r^2,\quad b(r)=\prod_{\ell\mid r}\frac{\ell-2}2,\quad y_r=\sum_{r\mid a}g(a)\lambda_a.
$$

Here [a,b] denotes least common multiple. The identity follows by summing b(r) over divisors of the greatest common divisor. Put yᵣ = μ(r)/(b(r)G) with G = Σ 1/b(r) over the allowed moduli. Möbius inversion gives λ₁ = 1 and |λₐ| ≤ 1/(g(a)b(a)) ≤ a. The main term is X/G. The counting error is at most a constant times Σ over a,b ≤ z of ab times 2 to the power ω([a,b]), hence O(z⁶).

In the Euler product of 1+2/(ℓ−2) over good primes through z to a small fixed power c, the mean of log r under normalized weight 1/b(r) is Σ 2 log ℓ/ℓ ≤ (log z)/2 by taking c small. At least half the mass has r ≤ z. By Mertens’ estimate the product before excluding the bad primes other than two is bounded below by a constant times log²z. The omitted integer |2v₁v₂jk| is at most a fixed power of P. Its prime factors through log²P cost at most a fixed power of log log P by Mertens, and the sum of reciprocals of its larger prime factors is O(1). This proves G ≫ log²z/(log log P) to a fixed power. Multiply the resulting line bound by O(Pλ/k) and include the zero line. Since P²/k ≥ P to the power η, this proves (5).

# 4. Counting repeated encounters

At depth u ≥ σH a hit means δ(αᵢᵖ,αⱼᑫ) ≤ exp(−u). Two distinct hits with ordered slopes (p,q) and (p′,q′) imply compatible rational centers x,y satisfying px = qy and p′x = q′y modulo one. In fact PL = o(1), so all powered moduli lie between 1/2 and 2. Thus both logarithmic radii and angles in turns satisfy the two linear equations with error O(exp(−u)), with integer right sides for angles and zero right sides for radii. The determinant pq′−p′q is nonzero and of absolute value at most 4P². Inverting the system puts both original roots within CP exp(−u) of the stated centers with orders dividing the determinant. Here C is a fixed sufficiently large absolute constant. The centers are unique because rational points of orders through M are separated by at least 1/M². Use s = u−log(CP) ≥ σ′H in (1)–(4).

Choose 0 < η < ε/(2+2ε), so P to the power η divided by K tends to zero by a power of H. Count every hit admitting another hit, normalize expectations by (τm)² and integrate over depth. The following cases exhaust all patterns.

**Equal orders k ≤ P to the power 2−η.** The two primes of a hit must both be invertible modulo k since multiplication by different primes cannot reduce the same order to the same smaller order. For fixed x,y of order k the congruence specifies p/q modulo k. Apply (5), using the retention probability τ². The normalized integral is at most (log h) to a fixed power times the second integral in (2), hence o(dh²/H). We have counted even unrepeated hits among these centers.

**Unequal orders.** Distinct first and distinct second coordinates would make the determinant coprime to all four primes, forcing equal orders. Thus up to symmetry p = p′ and q ≠ q′. Then l = ord(y) divides q−q′, l < P, and ord(x) = pl. For l ≤ P to the power 1−η, fixing p,x,y prescribes a unit residue class for q modulo l. Brun–Titchmarsh gives Oη(m/φ(l)) choices, with the trivial count for l = 1. Use l/φ(l) ≪ log log(3l) and Cauchy–Schwarz on the sum of aₚₗaₗ over p,l and depth. By (2)–(3) the normalized integral is

$$
\ll(\log h)^{O(1)}\sqrt{P/m}\sqrt{B_0/h}\sqrt{B_0}=o(dh^2/H).
$$

For larger l the elementary count O(P/l) instead gives at most O(h³ᐟ² B₀) before requiring another retained q′. Conditional on retaining p,q this requirement costs a further factor O(τ P to the power η), sufficient for the same conclusion.

**Large equal orders with four distinct primes.** By the reduced-fraction bound there are O(P to the power η) other possible slope pairs per center pair. Conditional on retaining the first pair, four-distinct repetition costs O(τ² P to the power η). Multiply (4) by this factor to obtain o(dh²/H).

**Large equal orders with three prime labels.** A repeat in the same coordinate would force k < P as in the unequal case. Up to symmetry the remaining pattern is p = q′, p′ = r with k dividing p²−qr. For fixed k,p each of the O(P to the power η) nonzero integers j in qr = p²+jk permits at most two ordered prime factorizations. A ratio acts by a permutation of the order-k centers, so its overlap is at most the sum of nₓ² over those centers by Cauchy–Schwarz. The retention probability is τ³. By (2) the normalized integral is O(dH τ P to the power η divided by m), which is o(dh²/H).

**Reversal.** Here k divides p²−q². Factoring (p−q)(p+q) = jk and using the divisor bound gives at most P to the power η+o(1) possibilities per k. The retention probability is τ². The same permutation estimate gives a normalized integral O(dH P to the power η+o(1) divided by m²), which is o(dh²/H).

For each ordered root pair the sum of the depths minus their maximum equals the integral, over u ≥ σH, of the number of hits beyond the first. The repeated hits counted above majorize this integrand. The retained set has cardinality asymptotic to τm with probability tending to one by its binomial variance. Markov’s inequality on the nonnegative normalized integral gives a choice with the required little-oh bound. This proves the theorem.

**Audit note.** The close-encounter assignment supplied the argument. Its preliminary integrated estimates omitted a factor H. Equations (2) and (4) above include that factor, as do the final incidence bounds. The saving is relative to dh²/H.
