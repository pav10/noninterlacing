# Salem campaign · 14d · A linear Mahler bound for full pullbacks of subexponential degree

**Stronger full-pullback bound.** Under exactly the hypotheses and notation of [14c](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md), there are ε > 0 and n₀ depending only on Λ such that

$$
n\ge n_0,\qquad M+\log(2k)\le\varepsilon n
\quad\Longrightarrow\quad h=\pm C_k.
$$

In particular every other normalized integral full pullback has logarithmic Mahler measure at least a positive constant times the trace degree n if log k = o(n). There is no restriction on the coefficient heights. This is a statement about the product of all factors, including each with its multiplicity.

**Method.** The logarithmic derivative comparison in the cyclic-cover assignment suggests measuring the nearest exceptional value separately. We pass from the remaining discrete average to the arcsine potential using the discriminant. The extremal maps for the resulting integral inequality are forced using two bounded holomorphic functions.

# 1. Notation and analytic normalization

Suppose there is a sequence of counterexamples with n growing and M+log(2k) = o(n). We use the integrality and discriminant facts in §1 of [14c](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md). Scale P,Q so a = 1 if b = 0 and b = 1 otherwise. Put

$$
U(z)=z^k P(J(z)),\quad V(z)=z^k Q(J(z)),\quad H=U/V,\qquad J(z)=z+1/z.
$$

The polynomials U,V of degree at most 2k are coprime, with constants a,b. For any pair (u,v) define R(u,v) as the larger modulus of the two roots of w²−uw+v² = 0. Thus |v| ≤ R, |u| ≤ 2R, and R is continuous and nonzero away from (0,0). Write G(x) = log R(x,1). For real x this vanishes on [−2,2] and equals log((|x|+√(x²−4))/2) outside. Use normalized circle measure dm and put

$$
B=\int\log R(U,V)\,dm.
$$

Take the nonvanishing analytic outer function S with boundary modulus 1/R(U,V) and positive constant exp(−B), obtained by exponentiating the analytic completion of the Poisson integral of −log R(U,V). This boundary datum is continuous and bounded, so S and 1/S are bounded. Define

$$
A=US,\qquad Y=VS,\qquad A/Y=H.
$$

On the boundary both roots of w²−Aw+Y² have modulus at most one almost everywhere. Their m-th power sum is YᵐCₘ(H), a polynomial expression in A,Y. By the maximum principle for bounded analytic functions this power sum has modulus at most two throughout the disk for every m ≥ 1. Thus the same root bound holds inside, since the power sums of two numbers have limsup m-th root equal to their maximum modulus. This last fact follows from the poles of their power sum generating function, with equal roots reinforcing each other. In particular

$$
|Y|\le1,\quad |A|\le2,\quad B\ge\log R(a,b)\ge0.
$$

For each target tᵢ Jensen gives

$$
\int\log|U-t_i V|\,dm=\log|a-t_i b|+M_i.\tag{1}
$$

# 2. A large set of roots with a controlled logarithmic tail

There is a subset I of the ordinary indices of size n−o(n) such that, uniformly for real X, choosing j in I closest to X,

$$
\frac1{|I|}\sum_{i\in I}\log|X-t_i|
\ \ge\ G(X)-o(1)-\frac{\log^+(1/|X-t_j|)}{|I|}.\tag{2}
$$

**Proof.** For fixed δ in (0,1) use the truncated logarithm log max(δ,|X−t|). Its average over all roots tends to its arcsine integral uniformly in X. This follows by weak convergence and compactness for X in bounded intervals and comparison with log|X| at infinity. The integral is at least G(X) by Jensen applied to J and the untruncated logarithm.

The ordered off-diagonal sum of log|tᵢ−tⱼ| equals log |disc f| ≥ 0. Hence

$$
\lim_{\delta\downarrow0}\limsup_{n\to\infty}
\frac1{n^2}\sum_{i\ne j}\log^+\frac{2\delta}{|t_i-t_j|}=0.
$$

Indeed, upper bound it by the average of the logarithms truncated below at log(2δ), omitting the diagonal. The limiting double integral tends to zero, since the arcsine potential G is zero throughout the interval. The diagonal of the truncated integral costs Oδ(1/n) for fixed δ.

Choose thresholds δ tending to zero slowly. Discard the exterior index and the o(n) rows where the last sum over i for that j exceeds o(n), using the square root of the normalized total as the row threshold after dividing each row by n. For the required lower bound on the retained truncated averages, only an upper bound on the discarded summands is needed. For X bounded the deleted summands are bounded above by a fixed constant, and the lower bound for the original normalized truncated sum is G(X)−o(1) ≥ −o(1). For unbounded X subtract log⁺|X| first, after which the same argument applies with uniform bounds above and uniform lower bounds for the averages.

For i ≠ j in I, |X−tᵢ| ≥ |tᵢ−tⱼ|/2, since j is closest. Thus the loss on removing the truncation outside the nearest index is at most the retained row bound. This proves (2).

# 3. The nearest target

If b = 0 set r = k−deg Q, write H = z⁻ʳ/d₀ + lower pole terms with d₀ the leading coefficient of Q, and set D₀ = 1. If b = 1 write H = x+c zʳ+O(zʳ⁺¹) with x = a, c ≠ 0 and r ≥ 1, and set D₀ = (1+|x|)²/|c|. We claim

$$
\int\max_{i\in I}\log^+(1/|H-t_i|)\,dm
\ll 1+\log(nk)+\log^+D_0+\frac Mn .\tag{3}
$$

First, for every nonzero polynomial W of degree d′,

$$
\int|W'/W|^{1/2}\,dm\le C d'.
$$

Expand logarithmic derivatives over the roots with repetition, use subadditivity of the square root and the uniform boundedness of the integral of |z−u| to power −1/2 over the unit circle. The latter follows by distance from the circle for |u| outside [1/2,2], and comparison to angular distance otherwise. Consequently the integral of log⁺ of the maximum of O(n) such derivatives, or of differences of two, for degrees ≤ 2k, is O(1+log(nk)) by Jensen applied to 1 plus their summed square roots.

Choose two disjoint pairs of targets (s,t), with all four mutually separated by fixed positive distances and each corresponding Mᵢ ≪ M/n, using four separated intervals of positive limiting mass. For each pair set

$$
R_{st}=z\left(\frac{(U-sV)'}{U-sV}-\frac{(U-tV)'}{U-tV}\right)
=\frac{(s-t)zH'}{(H-s)(H-t)}.
$$

The absolute leading coefficient at zero is r|s−t| |d₀| for a pole and r|s−t||c|/(|x−s||x−t|) otherwise. In the pole case d₀ is a nonzero integer by [14c, §1](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md). Thus the leading coefficient is bounded below by a fixed constant divided by D₀. Pole mass in the disk is at most the sum of the two selected Mᵢ. Rational Jensen, factoring away the zero at the origin, gives

$$
\int\log^-|R_{st}|\,dm\ll 1+\log k+\log^+D_0+M/n,
$$

where log⁻v = max(0,−log v) and we used the preceding positive-part estimate. For the nearest target tⱼ choose a pair with both distances |H−s|, |H−t| bounded below by a fixed constant, possible by the four-point separation. Then

$$
\frac1{|H-t_j|}\ll \frac{1}{|R_{st}|}
\left|z\left(\frac{(U-t_jV)'}{U-t_jV}-\frac{V'}V\right)\right|.
$$

These estimates hold almost everywhere. Taking positive logarithms and integrating gives (3).

Since H is real on the circle away from poles, (1)–(3) and log R(U,V) = log|V|+G(H) yield

$$
B\le \frac1{|I|}\sum_{i\in I}\log|a-t_i b|+o(1)
+O\left(\frac{\log^+D_0}{n}\right).\tag{4}
$$

The error uses M = o(n) and log k = o(n).

# 4. Finite bounded base values

Here b = 1 and x is bounded. By [14c, equation (1)](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md) we have

$$
|c|\ge (1-o(1))\left(\prod_i |x-t_i|\right)^{2/n}.\tag{5}
$$

The following estimate will control all the small factors even at the discarded indices. Put dᵢ = |x−tᵢ|, and let P₀ be the total Jensen mass of the zeros of Y. Then P₀ ≤ B since Y is bounded by one with Y(0) = exp(−B). We have

$$
\frac{|c|}{d_i}\ll e^{M_i+P_0}\left(1+B+\log^- d_i\right).\tag{6}
$$

**Proof.** Fix a constant K > 2+max|tᵢ| uniformly and take the two Schur functions W₁ = (A−tᵢY)/K, W₂ = Y. Write Wⱼ = Bⱼ exp(−Lⱼ) by dividing off the Blaschke products and taking analytic logarithms, with Re Lⱼ ≥ 0. Their real constant parts are nonnegative and have sum ≤ 2B+log K+log⁻dᵢ by their values at zero. The zero masses are Mᵢ,P₀. We have

$$
e^{L_1+L_2}(W_1'W_2-W_1W_2')
=B_1'B_2-B_1B_2'+B_1B_2(L_2'-L_1').
$$

At order r−1 the left side has modulus r|c| exp(−Mᵢ−P₀)/dᵢ, since W₁/W₂ = (H−tᵢ)/K. On the right the first two terms each contribute at most r by Cauchy–Schwarz on Taylor coefficients and the unit Hardy norms of the Blaschke products. The remaining coefficient is bounded by 2r times the sum of the real constant parts by the Fejér calculation of [14b, Lemma 1](14b-a-feje-r-estimate-for-almost-omitted-values-at-arbitrary-order.md), using the bounded product B₁B₂. This proves (6).

Taking logarithms in (6), with log(1+u) ≤ u/2 + O(1) for u ≥ 0, gives for dᵢ ≤ 1

$$
\log^-d_i\le 2\log^-|c|+2M_i+O(1+B).
$$

Only n/8 roots at most have dᵢ below a sufficiently small fixed δ for large n, by uniform nonconcentration of the arcsine limit. Insert this bound on that set into (5), and use δ elsewhere. It follows that

$$
\log^-|c|\le \tfrac12\log^-|c|+O(1+B)+4M/n.
$$

Now (4) gives B ≤ O(1)+O((1+B)/n), so B is bounded and |c| is bounded below. Thus the negative tails of log dᵢ have uniformly negligible average, by (6), nonconcentration and M = o(n). Passing to a subsequence with x → x₀ gives

$$
\liminf |c|\ge\exp(2G(x_0)),\qquad B\to G(x_0).
$$

Here (5) uses the full average. In (4) an upper bound on the retained average follows already by truncating the logarithm below, taking weak limits and then removing the truncation. The lower bound B ≥ G(x) follows from §1.

# 5. Equality in the analytic normalization

Continue the finite bounded case. If x₀ ∈ [−2,2], Y(0) → 1, so Y → 1 in the boundary L² norm by the Schur bound. Since A = HY with H real there, |Im A| ≤ 4|1−Y| almost everywhere. Indeed, when |Y| ≥ 1/2 use |H| ≤ 4, and otherwise use |A| ≤ 2. Thus every positive-index coefficient of A tends to zero uniformly in the index, by the Fourier coefficients of its imaginary part. This contradicts

$$
[z^r](A-xY)=c Y(0),\qquad\liminf|c|\ge1.
$$

Otherwise replace H,A,x by their negatives if necessary to take x₀ > 2. Write q = exp G(x₀) > 1. We have Y(0) → 1/q, A(0) → 1+q⁻². The function

$$
\Psi=\frac{2Y^2-A}{2-A}
$$

is Schur. Indeed if u,v are the two roots at a point then A = u+v and Y² = uv. The squared modulus of the denominator minus that of the numerator is

$$
2(1-|u|^2)|1-v|^2+2(1-|v|^2)|1-u|^2\ge0.
$$

The denominator cannot vanish inside for large n, by the maximum principle for A/2 and its value at zero. Since Ψ(0) → −1, the norm of 1+Ψ in the Hardy space H² tends to zero. Hence 1−A+Y² does too, by multiplying by (2−A)/2.

Divide by 1−Y/q, whose reciprocal is uniformly bounded. We obtain

$$
1-qY-\frac{(H-x_0)Y}{1-Y/q}\longrightarrow0\quad\text{in }H^2.
$$

At index r the difference from replacing x₀ by x is o(1), and the coefficient of (H−x)Y/(1−Y/q) is cY(0)/(1−Y(0)/q). Wiener's bound |Yᵣ| ≤ 1−|Y(0)|² gives

$$
\limsup|c|\le q^2(1-q^{-2})^2<q^2,
$$

contradicting §4.

# 6. Escaping base values and poles

For b = 1, |x| → ∞, (5) implies lim inf |c|/x² ≥ 1. Thus D₀ is bounded, and (4) and B ≥ G(x) imply B = log|x|+o(1). In particular |A(0)| → 1. From Y = A/H at zero we have

$$
Y_r=A_r/x-A(0)c/x^2.
$$

Since |Yᵣ| ≤ 1 and |Aᵣ| ≤ 2, we get |c|/x² → 1. The escaping-base argument in [14c, §5](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md) gives a contradiction. Explicitly, after a subsequence c/x² → σ = ±1. The conjugate integral coefficients q₁+c/(x−tᵢ) of the normalized factors, with q₁ the common coefficient of Q at degree k−r, differ from σ tᵢ by algebraic integers of diameter o(1). Their distinct-value discriminant forces them all equal. A function q₁+c/(x−T)−σT cannot be constant at three distinct points.

Finally suppose b = 0. Then D₀ = 1 and (4) gives B = o(1). The bounded function Y has leading term d₀ exp(−B) zʳ, so necessarily d₀ = ±1 by integrality. Let H₀ = J(d₀zʳ). For fixed m the analytic function

$$
Y^m(C_m(H)-C_m(H_0))
$$

is bounded by four. Indeed the first term is bounded by two by §1. The second is (d₀)ᵐYᵐ(zʳᵐ+z⁻ʳᵐ), analytic at zero and of boundary modulus at most two. If H differs from H₀, the first nonzero coefficient of zʳ(H−H₀) is a nonzero integer since P,Q are integral with unit highest coefficients. Because Cₘ is monic, the first nonzero coefficient of the displayed bounded function has modulus at least m exp(−mB). Taking m = 5 contradicts the bound for large n. Hence h = ±Cᵣ and k = r.

All base cases have been treated. Failure of the stated existential constants would give counterexamples with n → ∞ and (M+log(2k))/n → 0, which is exactly what we excluded.

**Limit.** The theorem gives a linear lower bound for a large class of structured integral polynomials. An arbitrary irreducible Salem polynomial is not known to arise as a nontrivial normalized full pullback. The signed Chebyshev cases include the identity and are necessary exceptions.
