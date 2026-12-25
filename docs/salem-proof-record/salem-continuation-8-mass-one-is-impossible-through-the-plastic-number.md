# Salem continuation 8 · Mass one is impossible through the plastic number

**New argument following [the mass-two splitting theorem](salem-recovery-1-fixed-salem-weights-and-mass-two-splitting.md).** Let θ be the real root greater than one of θ³ = θ+1. For 1 < λ ≤ θ, there is no integral mass-one witness. Consequently, for each fixed Salem F in this range, the orders in **every** finite mass-two witness are bounded in terms of F. The splitting theorem previously bounded a replacement witness. This argument eliminates the unbounded family of possible additions.

# Theorem and conventions

Let L = log λ > 0. Suppose 0 < a ≤ 1 and μ is a positive symmetric measure on the unit circle, of total mass 1−a. Write

$$
m_j=a\cosh(jL)+\int_{\mathbb T} z^j\,d\mu(z),\qquad j\in\mathbb Z.
$$

If every mⱼ is an integer, then λ > θ. Symmetry means invariance under complex conjugation. In the normalization of the splitting theorem a is the **combined** weight of the reciprocal real pair. No assumption of algebraicity or finite support is used in this exclusion.

## Lemma 1. The first nonzero moment

Assume λ ≤ θ. Since x³−x−1 increases above one and is positive at 4/3, λ < 4/3. Every positive-index moment is greater than −1, hence nonnegative. They tend to positive infinity. Let k be the first positive index with mₖ nonzero.

Use the real space of triples (p,q,f) with f in the realification of L²(μ), with form pp′−qq′ plus the real part of the L² inner product. Define

$$
e_j=(\sqrt a\cosh(jL),\sqrt a\sinh(jL),z^j),\qquad (e_i,e_j)=m_{i-j}.
$$

The first k vectors are orthonormal. Center the real coordinates by a Lorentz boost subtracting (k−1)L/2 from each argument. Put cᵢ = cosh((i−(k−1)/2)L) and sᵢ = sinh((i−(k−1)/2)L) for 0 ≤ i < k. Their dot product vanishes by symmetry. The Gram matrix of the circle components is I−a ccᵀ+a ssᵀ, positive semidefinite. Testing against c gives

$$
a\le\frac{1}{\sum c_i^2}=\frac{2}{k+\sinh(kL)/\sinh L}.
$$

The equality follows by summing cosh squared using the geometric progression of exponentials. For j = 0 when k = 1, and for j = 0,1,2 when k ≥ 2, we obtain

$$
m_{k+j}\le 1+a(\cosh((k+j)L)-1)<1+2\sinh(L)\lambda^j\le 2.
$$

Indeed j ≤ k, so exp(−kL) cosh(jL) < 1. Subtracting gives cosh((k+j)L)−1 < exp(jL) sinh(kL), which combines with the bound on a. The final bound uses 2 sinh(L) λ² = λ³−λ ≤ 1.

In particular mₖ = 1. Only the case k ≥ 3 will use the estimates at the next two indices.

## Lemma 2. A null difference forces the next moments

Put dᵢ = eᵢ₊ₖ−eᵢ and b = 2a(cosh(kL)−1) > 0. The dᵢ have square zero. Their real-plane components have square −b and mutual pairing −b cosh((i−j)L), by the hyperbolic addition formula. The circle components therefore have squared norm b. Cauchy–Schwarz gives, for j positive,

$$
-b(\cosh(jL)+1)\le(d_0,d_j)=2m_j-m_{k+j}-m_{k-j}\le-b(\cosh(jL)-1)<0.
$$

These pairings are integers. At j = 1 this requires b(1+cosh L) ≥ 1. If k = 1, b ≤ 2(cosh L−1). If k = 2, Lemma 1 gives a ≤ 1/(1+cosh L), hence b ≤ 4(cosh L−1). Both contradict the requirement since cosh L < 25/24.

Thus k ≥ 3. At j = 1,2 both mⱼ and mₖ₋ⱼ vanish, forcing mₖ₊ⱼ ≥ 1. The upper bound from Lemma 1 gives

$$
m_k=m_{k+1}=m_{k+2}=1.
$$

## Lemma 3. The projection of a lightlike vector

Use the first k vectors and eₖ,eₖ₊₁,eₖ₊₂. Their Gram matrix is

$$
G=\begin{pmatrix}I_k&A\\A^T&I_3\end{pmatrix},\qquad A=\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\\\vdots&\vdots&\vdots\end{pmatrix}.
$$

The zero rows number k−3. Indeed the cross entries are mₖ₊ⱼ₋ᵢ for 0 ≤ j ≤ 2. Put

$$
J=A^TA-I_3=\begin{pmatrix}0&1&1\\1&1&2\\1&2&2\end{pmatrix},\qquad J^{-1}=\begin{pmatrix}-2&0&1\\0&-1&1\\1&1&-1\end{pmatrix}.
$$

These matrices multiply to the identity. Subtracting the projections of the last three vectors on the first k gives the block −J. Thus the span is nondegenerate and contains a negative vector. Its orthogonal complement is positive definite since the ambient form has index one.

Let x = 1/λ, u = xᵏ, v = (1,x,x²)ᵀ and p = (1,x,…,xᵏ⁻¹)ᵀ. The null vector (1,1,0)/√a pairs with eⱼ as xʲ. Its orthogonal projection on this span must have square at most zero, since the complementary projection has nonnegative square. In the orthogonalized blocks the pairing columns are p and u v−t, where t = Aᵀp = (1,1+x,1+x+x²)ᵀ. The square of the projection is therefore pᵀp−(t−u v)ᵀJ⁻¹(t−u v). We have proved the necessary inequality

$$
g(u)=(t-uv)^T J^{-1}(t-uv)-\frac{1-u^2}{1-x^2}\ge0.
$$

## Lemma 4. Both endpoints contradict the projection inequality

Here 1/θ ≤ x < 1, in particular x > 3/4, and 0 < u ≤ x³. Direct multiplication gives

$$
J^{-1}t=(-1+x+x^2,x^2,1-x^2)^T,\qquad t^T J^{-1}t=2x+2x^2-x^4.
$$

$$
B=v^T J^{-1}t=-1+x+2x^2+x^3(1-x)\ge7/8,\qquad C=v^T J^{-1}v=-2+x^2+2x^3-x^4\le0.
$$

The bound on C follows from 1+2x−x² ≤ 2. At the left endpoint,

$$
(1-x^2)g(0)=(1-x^2-x^3)(-1+2x+x^2-x^3)\le0.
$$

The first factor is nonpositive by θ³ = θ+1 and the second is positive. At the right endpoint,

$$
g(x^3)=-1+2x+x^2-2x^4-2x^3B+x^6 C\le\frac12-2(3/4)^3(7/8)<0.
$$

Indeed 2x−1 ≤ x² and 2x²(1−x²) ≤ 1/2. Finally g(u) = g(0)−2Bu + (C+1/(1−x²))u². If the quadratic coefficient is nonpositive this is strictly decreasing for u ≥ 0. Otherwise convexity bounds it by the chord between the endpoint values. Either way g(u) < 0 for every 0 < u ≤ x³, including when x = 1/θ. This contradicts Lemma 3 and proves the theorem.

# Consequences for padded interlacers

Fix a Salem minimal polynomial F with λ ≤ θ. In [Batch 1](salem-recovery-1-fixed-salem-weights-and-mass-two-splitting.md) the only way a mass-two witness can have orders exceeding the fixed cutoff is for a mass-one witness containing the real pair to remain after subtracting a uniform torsion probability. The theorem forbids that residual witness. Consequently every actual mass-two witness has bounded torsion order. The bound from [Batch 2](salem-recovery-2-the-finite-padding-cutoff.md) depends on F and on the quantitative idempotent theorem.

Only finitely many nodes now occur. The integral initial moments of each witness lie in a bounded box for that fixed node set. The Vandermonde system gives finitely many possible weights. Strictness of a monic trace interlacer means positive residue at every node, so unused factors cannot be appended while keeping the same measure. Hence there are only finitely many pairs of a squarefree cyclotomic supplement and a strict monic integral interlacer for this F.

This does not force any such pair to exist. In the sub-Lehmer interval the unresolved implication is still from an arbitrary Salem input to existence of a mass-two witness.
