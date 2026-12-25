# Salem campaign · Batch 3c · Predicting integral power sums with arbitrary exterior roots

**Theorem.** Let d ≥ 2. Among monic squarefree integer polynomials F of degree d with log M(F) ≤ 1, the number of possibilities is at most

$$
\exp\!\left(O(\sqrt{d\log(2d)})\right).
$$

For any prescribed first K power sums, 1 ≤ K ≤ d, the log of the number of completions, when nonempty, is at most

$$
O\!\left(\frac{d\log(2d)}K\log\!\left(e+\frac K{\log(2d)}\right)\right).
$$

There is one deterministic predictor for this entire class. Outside indices whose sum is O(d log(2d)), each next power sum is the nearest integer to the prediction in the residue class fixed by Newton’s identities. The predictor uses only d and previous power sums. It is valid without knowing the number, locations or separation of the roots outside the disk.

# 1. Controlling all exterior roots by a bounded analytic function

Write αᵢ for the roots, xᵢ = αᵢ/max(1,|αᵢ|)², sₙ = Σᵢ αᵢⁿ and uₙ = Σᵢ xᵢⁿ. Set W = d⌈log(2d)⌉. We claim

$$
\sum_{n\le d}\frac{|u_n|^2}n\ll W.
$$

Indeed use the diagonal argument of [3a, Lemma 1](batch-3a-what-distinct-prime-powers-must-contribute.md) at t = 1/d with the original roots. At a = 1 it needs only squarefreeness, a nonzero integer discriminant and the stated measure bound. The exponential weight is at least 1/e up to d.

Define a power series with real coefficients by

$$
B(z)=\prod_{|\alpha_i|>1}\frac{1-\alpha_i z}{1-x_i z}=1+\sum_{j\ge1} b_j z^j,\qquad \sum_{n\ge1}y_nz^n=B(z)\sum_{n\ge1}s_nz^n .
$$

The second identity is formal near zero. The first function has no poles on the closed disk, is real on the real axis by conjugation symmetry and has modulus M(F) on the circle. Parseval gives Σⱼ≥₁ |bⱼ|² ≤ e²−1. By logarithmic differentiation of the root products,

$$
\sum_{n\ge1} y_n z^n=B(z)\sum_{n\ge1}u_nz^n-zB'(z).
$$

For a series f starting in degree one, multiplication by B increases the truncated norm with squared weights 1/n by at most a factor e in norm. Indeed truncate f through d, which does not change the required coefficients of Bf. Apply the maximum modulus principle and the identity

$$
\sum_{n\ge1}\frac{|f_n|^2}n=\frac1\pi\int_{|z|<1}|f(z)/z|^2\,dA(z).
$$

Since Σ over j ≤ d of j|bⱼ|² ≤ d(e²−1), this proves

$$
\sum_{n\le d}\frac{|y_n|^2}n\ll W.\tag{1}
$$

# 2. A predictor from past observations

For k from 1 to d, in dimension d define

$$
x^{(k)}=\frac1{\sqrt k}(s_{k-1},s_{k-2},\ldots,s_1,0,\ldots,0)^{\mathsf T},\qquad t_k=s_k/\sqrt k.
$$

The first input is zero. Use the regularized least-squares predictor

$$
A_{k-1}=WI+\sum_{i<k}x^{(i)}(x^{(i)})^{\mathsf T},\qquad w_{k-1}=A_{k-1}^{-1}\sum_{i<k}x^{(i)}t_i,\qquad \widehat s_k=\sqrt k\,(x^{(k)})^{\mathsf T} w_{k-1}.
$$

Each prediction is rational, since all square roots cancel. Let

$$
J_k=\min_w\left(W\|w\|^2+\sum_{i\le k}\big(t_i-(x^{(i)})^{\mathsf T}w\big)^2\right).
$$

For the comparison vector w = −(b₁,…,b_d) the residual at i is yᵢ/√i. Hence J_d ≪ W by (1).

It is essential to control the size of each new input in the norm from the earlier inputs. The convolution defining y gives the vector identity

$$
x^{(k)}+\sum_{i<k} b_{k-i}\sqrt{i/k}\,x^{(i)}=v_k=\frac1{\sqrt k}(y_{k-1},\ldots,y_1,0,\ldots,0)^{\mathsf T} .
$$

By (1), the squared norm of vₖ is O(W). For every real vector a, Cauchy–Schwarz and the squared coefficient bound on B give

$$
|a^{\mathsf T}x^{(k)}|^2\le2\|v_k\|^2\|a\|^2+2\sum_{j\ge1}|b_j|^2\sum_{i<k}|a^{\mathsf T}x^{(i)}|^2\ll a^{\mathsf T}A_{k-1}a.
$$

It follows that ℓₖ = (x⁽ᵏ⁾)ᵀ Aₖ₋₁⁻¹ x⁽ᵏ⁾ is bounded by an absolute constant, by taking a = Aₖ₋₁⁻¹ x⁽ᵏ⁾. Completing the square about the previous minimizer gives

$$
J_k-J_{k-1}=\min_b\left(b^{\mathsf T}A_{k-1}b+\left((s_k-\widehat s_k)/\sqrt k-(x^{(k)})^{\mathsf T}b\right)^2\right)=\frac{(s_k-\widehat s_k)^2}{k(1+\ell_k)}.
$$

The minimizer is Aₖ₋₁⁻¹ x⁽ᵏ⁾ times (sₖ−ŝₖ)/(√k(1+ℓₖ)). Summing, using J₀ = 0 and the uniform bound on ℓₖ, proves

$$
\sum_{k\le d}\frac{|s_k-\widehat s_k|^2}k\ll W.\tag{2}
$$

# 3. Exact decoding and counting

Write F(X) = Xᵈ+c₁Xᵈ⁻¹+…+c_d. Newton’s identities give

$$
s_k+c_1s_{k-1}+\cdots+c_{k-1}s_1+kc_k=0.
$$

The preceding sums determine c₁,…,cₖ₋₁ and a single residue class for sₖ modulo k. Let rₖ be the point of this class nearest the prediction, taking the smaller in a tie, and let eₖ = (sₖ−rₖ)/k. If eₖ is nonzero then |sₖ−ŝₖ| ≥ k(|eₖ|−1/2) ≥ k|eₖ|/2. Hence

$$
\sum_{k\le d} k e_k^2\ll W.
$$

Starting at k = 1 the previous sums and the next digit eₖ determine sₖ and then cₖ. This is an injective encoding. In particular the sum of indices with nonzero digits is O(W).

The positive and negative parts of the digits describe two integer partitions whose combined size is at most CW for an absolute C, since |eₖ| ≤ eₖ². For t > 0 the number of such pairs is bounded above by

$$
\exp(tCW)\prod_{k\ge1}(1-e^{-tk})^{-2} .
$$

The log of the product is 2Σ over r ≥ 1 of 1/(r(exp(tr)−1)), at most (2/t)Σ 1/r². Taking t = W to the power −1/2 proves the first bound. With a fixed prefix, the remaining absolute digit sum is at most N = ⌊CW/K⌋. By counting nonnegative vectors in 2d coordinates with sum at most N, the number of completions is at most

$$
\binom{2d+N}{N}\le \left(e(1+2d/N)\right)^N
$$

when N ≥ 1, and is at most one otherwise. This gives the second bound.

**Scope.** The prediction argument came from the exterior-root assignment. It uses full integrality through Newton’s identities and makes no Salem signature assumption. It gives a bound on the number of possible inputs. It does not show that the set of small non-torsion inputs is empty, and no priority over other counting estimates is claimed.
