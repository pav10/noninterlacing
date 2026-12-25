# Salem campaign · Batch 1c · Gaussian sums and the fixed-polynomial cutoff

**Status.** These are two obstructions to forcing a cheap periodic character. First, the ordinary, unwrapped part of a dual Gaussian sum is negligible even compared with the contribution of the zero vector on the original side. Second, at fixed Salem input and fixed energy, all sufficiently long periods fail. Neither obstruction settles the choice of a particular period depending on a varying Salem input.

Let F be a Salem minimal polynomial of degree d, with real roots λ > 1, ρ = 1/λ, log λ = L, all other roots on the unit circle. Use the forward shift S on N entries, N ≥ d, and set

$$
A=F(S),\qquad D=|\det A|=\prod_{F(\alpha)=0}|1-\alpha^N|\le 2^{d-2}e^{NL}.
$$

The determinant identity follows by diagonalizing the shift. It is positive in absolute value since no root of F is a root of unity. The two real factors together have product λᴺ(1−ρᴺ)². The finite group of solutions modulo one is A⁻¹ℤᴺ/ℤᴺ, of order D by the lattice index formula.

# C1. What a Gaussian lower estimate must detect

For t > 0 write ϑ(t) = Σ_{m∈ℤ} exp(−πtm²). Gaussian Poisson summation on the lattice A⁻¹ℤᴺ gives

$$
\Theta(t)=\sum_{v\in A^{-1}\mathbb Z^N}e^{-\pi t\|v\|_2^2}=D t^{-N/2}\sum_{h\in\mathbb Z^N}e^{-\pi\|A^{\mathsf T}h\|_2^2/t}.
$$

Indeed the covolume is 1/D and the dual lattice is Aᵀℤᴺ. The zero class alone contributes ϑ(t)ᴺ ≥ 1. More precisely, the entire contribution from constant classes is

$$
\Theta_{\rm const}(t)=\sum_{a=0}^{f-1}\left(\sum_{m\in\mathbb Z}e^{-\pi t(m+a/f)^2}\right)^N,\qquad f=|F(1)|.
$$

This follows from the condition F(1)y = 0 modulo one for a constant entry y. If every nonconstant class has squared distance greater than R from the integer lattice, then

$$
\Theta(t)-\Theta_{\rm const}(t)\le D e^{-\pi tR/2}\vartheta(t/2)^N.
$$

Extract the exponential for half the exponent in each term. In each remaining shifted integer lattice the Gaussian sum is at most the unshifted one, by the one-dimensional Poisson formula with nonnegative Fourier coefficients and multiplication over coordinates. This proves the estimate. The distinction between total mass and excess over constant classes is essential.

# C2. Cutting the cycle in the dual sum

**Lemma.** Fix any d consecutive coordinates of h to any particular integers. Their total contribution to the right side of the Poisson formula, including its prefactor, is at most

$$
\boxed{\quad \left(\frac{2\lambda}{\sqrt t}\right)^d\vartheta(t/\lambda^2)^{N-d}.\quad}
$$

This bound is independent of the height of F and the prescribed values.

By cyclic rotation take the last d coordinates fixed. Write m = N−d. Under the coefficient identification h ↦ Σ hⱼXʲ the transpose shift is multiplication by X modulo Xᴺ−1. For the m free entries the columns of Aᵀ are precisely the ordinary coefficient vectors of XʲF for 0 ≤ j < m, since no exponent reaches N. The prescribed entries add a fixed real vector.

Let rⱼ be the successive distances of these columns from the span of their predecessors. Each is at least λ. In fact for a real polynomial Q of degree below j, the polynomial F(X)(Xʲ−Q(X)) has Mahler measure at least λ by multiplicativity and monicity of the second factor. Its coefficient norm is at least its Mahler measure by Jensen’s inequality for the circular mean and Parseval. Taking the infimum over Q proves the assertion, including j = 0 with Q zero.

Orthogonalize in increasing j. In the first orthogonal direction the coordinate is r₀h₀ plus a shift determined by later coordinates and by the prescribed vector. No later orthogonal direction involves h₀. Discard any nonnegative squared norm in the perpendicular complement. Summing over h₀ costs at most ϑ(r₀²/t) by the shifted Gaussian estimate in C1. Continue with the remaining coordinates to bound the sum before normalization by

$$
\prod_{j<m}\vartheta(r_j^2/t)\le\vartheta(\lambda^2/t)^m=\left(\frac{\sqrt t}{\lambda}\vartheta(t/\lambda^2)\right)^m.
$$

The equality uses the one-dimensional Gaussian Poisson formula. Multiply by D t⁻ᴺᐟ² and apply the displayed determinant bound to prove C2.

**Consequence.** The part with any d consecutive zeros is bounded by N times the boxed expression. Even the part with some d consecutive entries all in [−K,K], K a nonnegative integer, has bound

$$
N(2K+1)^d(2\lambda/\sqrt t)^d\vartheta(t/\lambda^2)^{N-d}.
$$

For λ ≤ 2, t/log N tending to infinity, log N = o(d), and K = o(√t), this tends to zero. Indeed ϑ(t/λ²) = 1+O(exp(−πt/4)) and the base (2K+1)2λ/√t tends to zero. Thus truncating to any of these families cannot even account for the zero vector on the original side.

# C3. Arbitrary affine restrictions

Let V be any real affine subspace of codimension k in the h coordinates. Its contribution is at most

$$
D t^{-k/2}\vartheta(t)^{N-k}.
$$

Indeed AᵀV has dimension N−k. Some N−k coordinate projections taken together are injective on that affine space, by a nonzero maximal minor of a basis matrix for its direction. For integral h the selected coordinates are integers. Dropping the other squared coordinates and summing over all possible integer values gives a bound ϑ(1/t)ᴺ⁻ᵏ for the unnormalized sum. Multiply by the prefactor and apply Poisson summation in one dimension.

For example, consider a union of exp(o(NL)) such spaces of codimension at least k, where k log t ≥ 4NL. If NL tends to infinity, d = o(NL) and t/log N tends to infinity, the union contributes o(1). The logarithm of the union bound is at most NL + O(d) − (k/2) log t + o(NL). In particular one cannot recover the needed Gaussian excess by such a union, even if its restrictions are scattered across the cycle.

# C4. Effective divergence of the minimum energy at fixed polynomial

For fixed F and each R > 0 there is an explicit N₀(F,R) such that, for every N > N₀, every Y in A⁻¹ℤᴺ of squared norm at most R is integral. This is true without primality. Equivalently, the minimum squared distance of a nonzero class from the integer lattice tends to infinity, allowing infinity for an empty minimum.

**Step 1. Bound the number and size of integer errors.** Let ‖·‖₁ on polynomials denote coefficient length, and put

$$
K=\lfloor\|F\|_1^2R\rfloor,\qquad C=\max_{\alpha\ {\rm ordinary}}\|F/(X-\alpha)\|_1.
$$

The vector z = F(S)Y is integral and has squared norm at most K by the triangle inequality for shifted vectors. Its sum of absolute entries is at most K since |m| ≤ m² on integers. If K = 0 or z = 0, invertibility gives Y = 0.

**Step 2. Bound a cluster between long empty gaps.** For each ordinary root α form

$$
u_\alpha=(F/(X-\alpha))(S)Y,\quad u_\alpha(j+1)=\alpha u_\alpha(j)+z_j,\quad \|u_\alpha\|_2^2\le C^2 R.
$$

On a gap of g consecutive zero errors, the magnitude of the state stays constant through all g transitions because |α| = 1. Each boundary therefore has magnitude at most C√(R/g). If an interval [a,a+v) of errors has at least g zeros on each side, write its polynomial in reverse order,

$$
Q(X)=\sum_{j=0}^{v-1}z_{a+j}X^{v-1-j}.
$$

Interpret indices cyclically. The two gaps may be parts of the same complementary run. Iteration gives |Q(α)| = |uα(a+v)−αᵛuα(a)| ≤ 2C√(R/g). At the real roots we have |Q(λ)Q(ρ)| ≤ K² λᵛ. Therefore

$$
K^2\lambda^v(2C\sqrt{R/g})^{d-2}<1\quad\Longrightarrow\quad F\mid Q.
$$

Otherwise the product over all the roots would be a nonzero integer of modulus less than one.

**Step 3. Choose an empty range of gap lengths.** Set g₀ = 1. For 0 ≤ i ≤ K choose gᵢ₊₁ as the smallest integer strictly greater than

$$
\max\{g_i,\ 4C^2R(K^2\lambda^{K g_i})^{2/(d-2)}\}.
$$

One may take N₀ = max(d,K g_{K+1}). For nonzero z, there are at most K cyclic gaps of zeros between successive nonzero entries, counting zero-length gaps. At least one of the K+1 intervals [gᵢ,gᵢ₊₁) contains none of those lengths. Also some gap has length at least g_{K+1}, since otherwise the total number of positions would be at most K g_{K+1}.

Cut at all gaps of length at least gᵢ₊₁ for the empty interval selected. Each cluster from its first to its last nonzero entry has length at most K gᵢ, since the intervening gaps have length below gᵢ. Step 2 and the choice of gᵢ₊₁ imply that every cluster polynomial is divisible by F in ℤ[X]. In the cyclic representation eⱼ ↦ X⁻ʲ each cluster is a monomial shift of that polynomial. Thus z = F(S)q for an integral vector q. Invertibility gives Y = q, as required.

**Scope.** Taking t of order NL²/log(1/L) and N of order d log d/L² along the hypothetical Dobrowolski scale L comparable to (log log d/log d)³ satisfies the asymptotic conditions in C2 for K = 0. In that case t is of order d log d/log log d. The bound C4 is highly nonuniform in F and gives no comparison with that choice of N. The cut test and the fixed-input divergence each close only their specified route.

**Attribution.** The dual cut and fixed-polynomial tests came from the Gaussian lattice check. The uniform affine cut proof here uses ordinary Gram–Schmidt distances. For a different divergence example with varying polynomials see [A periodic character minimum and a weighted prime-cycle Laplacian](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/a-periodic-character-minimum-and-a-weighted-prime-cycle-laplacian.md).
