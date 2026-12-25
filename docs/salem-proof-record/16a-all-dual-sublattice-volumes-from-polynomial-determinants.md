# Salem campaign · 16a · All dual sublattice volumes from polynomial determinants

**Theorem.** The polynomial determinant test of [15a](15a-a-common-recurrence-for-all-small-dual-vectors.md) controls every dual sublattice, with no dimension loss from a first minimum. This makes a reverse Minkowski theorem applicable.

For nonzero P ∈ ℤ[X] let L(P,n) consist of the coefficients of PR with R integral of degree < n, with Euclidean metric. Its intrinsic log covolume is b(P,n). Use n ≥ 2. Define

$$
\begin{aligned}
s(P,n)&=\max_{0\ne W\subseteq L(P,n)^\vee}
\frac{-\log\operatorname{covol} W}{\operatorname{rank}W},\\
D(P,n)&=\sup_{\substack{1\le j\le n\\J\ {\rm primitive},\ \deg J\le j}}
\frac{b(P,n)-b(PJ,n-j)}j,\qquad
\beta=b(P,n)/n .
\end{aligned}
$$

Here W ranges over sublattices, and the dual is inside the real span. We allow the assigned degree j to include zeros at the ends of the coefficient list. Then

$$
\boxed{\quad\beta\le D(P,n)\le s(P,n)
\le 2D(P,n).\quad}\tag{1}
$$

The estimates hold for all nonzero integral P independently of heights and degrees.

# 1. Covolumes of quotients

In a Euclidean lattice a saturated sublattice is the intersection with its real span. A quotient by a saturated sublattice is measured by orthogonal projection onto the perpendicular complement of the kernel in the given span. Its volume is the volume of the original lattice divided by the kernel volume. This follows by extending a kernel basis and taking a block determinant. The zero lattice has volume one.

The maximum s = s(P,n) is attained on a saturated sublattice W. Indeed for fixed positive rank the nonzero exterior products of lattice vectors form a subset of a lattice in the exterior space. Their lengths are the sublattice covolumes. Passing to saturation can only decrease volume.

For every saturated K in W we have

$$
\log\operatorname{covol}(W/K)\le -s\,\operatorname{rank}(W/K).\tag{2}
$$

This follows by division, using the maximality of s to bound the log covolume of K from below by −s rank K. Two preservation statements are useful.

**Contractions.** If T is a linear contraction on the real span of W and TW is discrete, its full image volume is at most exp(−s rank TW). In fact the kernel on W has rank equal to the dimension of the real kernel by discreteness. After orthogonal projection off the kernel the induced map is still a contraction, so apply (2).

**Sums of images.** If W₁,…,Wₘ are images of the same W by contractions into a single Euclidean lattice, then the saturation of their sum has volume at most exp(−s times its rank). To prove this, add one image at a time. Project the new image orthogonally off the real span of the previous sum. This projection is discrete because the previous span is rational for the ambient lattice, and the composite is still a contraction. By the preceding paragraph the projected volume is bounded by exp(−s times the rank increase). The kernel in the enlarged sum contains the previous sum with finite index and has volume at most that of the previous sum. Multiply the volume bounds and finally saturate. In particular overlap or linear dependence among the images costs nothing in this estimate.

# 2. Restrictions to windows

Identify dual vectors with integer lists yᵢ = ⟨w,XⁱP⟩ for 0 ≤ i < n, equipped with their dual metric. In that metric every map retaining a consecutive interval of t entries and shifting the indices down is a contraction into L(P,t)ᵛ. It is restriction to an isometric copy of the shorter polynomial lattice.

Let Wₜ be the saturation in the shorter dual of the sum of the images of W under all these restrictions, and let gₜ be its rank. Section 1 gives

$$
-b(P,t)\le\log\operatorname{covol} W_t\le -s g_t.\tag{3}
$$

For the first inequality the complementary primal kernel has integral coordinates in the ambient coefficient space, hence volume at least one. Dividing by the volume of the entire primal lattice gives the volume of its saturated dual annihilator, which is Wₜ.

Choose t = floor((n+1)/2). Suppose s > 2D(P,n), since otherwise the desired upper estimate is immediate. The monotonicity of b and (3) give gₜ ≤ b(P,n)/s < n/2, so in particular gₜ < t.

The binary-form argument in [15a, §2](15a-a-common-recurrence-for-all-small-dual-vectors.md) applies verbatim to the integral lists in W. To recall its proof, let Iᵢ consist of homogeneous binary forms of degree i annihilating all these lists in every shift. Regard a length n list as a linear functional on forms of degree n−1, so this means all products with forms of complementary degree vanish under every such functional. Choose a primitive G of minimal degree g with this property. It exists by gₜ < t, and 1 ≤ g ≤ t−1.

If some U ∈ Iᵢ with g ≤ i ≤ n−g is not a multiple of G, divide G and U by their gcd E. The two resulting coprime forms of degrees a,c generate every form from degree a+c−1 on. At that degree count the dimensions of the spaces of multiples, whose intersection is zero. Therefore every multiple of E in degree n−1 is in the ideal of G,U since n−1−deg E ≥ a+c−1. This contradicts minimality. Thus all these Iᵢ consist exactly of the multiples of G.

Consequently g = gₜ < n/2, and for k = n−g+1 the whole window lattice Wₖ is the saturated dual annihilator of L(PG,k−g). We dehomogenize G with assigned degree g. Its multiples give a primitive sublattice by Gauss's lemma.

# 3. Proof of the comparison

For every primitive list J of assigned degree j the corresponding saturated annihilator of L(PJ,n−j) has log volume b(PJ,n−j)−b(P,n) and rank j. Hence D ≤ s. Taking j = n gives D ≥ β as used above. To prove the upper bound apply the same volume identity and (3) at length k,

$$
b(PG,k-g)\le b(P,k)-sg\le b(P,n)-sg.
$$

For any nonzero integral polynomial A, b(A,j) is nondecreasing and concave in j starting at zero. Indeed each new Gram–Schmidt length is at least the absolute leading coefficient and is nonincreasing by shifting the previous best approximation. Thus, with b = b(P,n), D = D(P,n),

$$
b-Dg\le b(PG,n-g)\le\frac{n-g}{k-g}\,b(PG,k-g)
\le\frac{n-g}{k-g}(b-sg).
$$

Using b ≤ nD, rearrangement yields

$$
(n-g)sg\le (n-k)b+(k-g)Dg\le (n-g)(g+n-k)D.
$$

Since n−k = g−1, this contradicts s > 2D. This proves (1), also immediate at n = 1.

# 4. Removing the dense sublattices

Take a real number T > β and minimize b(PG,n−g)+Tg over primitive integral G of assigned degree 0 ≤ g ≤ n. The minimum exists since the Gram determinants are positive integers and g has finitely many possibilities. The constant choice gives

$$
g\le b(P,n)/T<n,\qquad b(PG,n-g)/(n-g)\le\beta.
$$

Writing A = PG and a = n−g, every primitive candidate J of assigned degree j ≤ a would yield the primitive candidate GJ at degree g+j. Hence D(A,a) ≤ T, so by (1),

$$
\operatorname{covol}W\ge\exp(-2T\operatorname{rank} W)
\qquad\text{for all sublattices }W\subseteq L(A,a)^\vee.
$$

In particular scaling this dual lattice by exp(2T) gives a lattice every one of whose sublattices has covolume at least one.

**Attribution.** The quotient and window argument was developed in the campaign. The joint-order assignment supplied the shorter final estimate using the full-width determinant comparison.
