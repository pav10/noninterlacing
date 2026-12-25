# Salem campaign · Frobenius dispersion and exact determinant costs

**Decision.** Stop after the local and field tests. Long Frobenius cycles alone need not improve even one of the standard determinant valuations. A separate family shows why the field discriminant estimate and dispersion alone do not yield an analytic contradiction. Neither family is asserted to have Salem measure tending to one.

# 1. Simultaneous exact determinant valuations

Fix n ≥ 2, a nonempty finite set S of primes, and an integer B ≥ 1 with 2B < p^{n/2} for p in S. There is a Salem number λ of degree 2n with every p in S inert and unramified both in the Salem field and in its degree-n trace field. Thus for r < n the sum of residue degrees dividing r in the trace field is zero.

Write Fₐ for the monic polynomial on the a-th powers of the conjugates. For every 1 ≤ a ≤ B its discriminant is prime to all p in S. For distinct a,b in this interval write a = c pⁱ, b = e pʲ with c,e prime to p. Simultaneously for every p in S,

$$
v_p\operatorname{Res}(F_a,F_b)=\begin{cases}0&c\ne e,\\2n(1+\min(i,j))&c=e.\end{cases}
$$

In particular the base and p-th power blocks contribute exactly 2n for p ≤ B.

# 2. Local construction and cycle sums

Work in the unramified extension of ℚₚ of degree 2n with Frobenius σ. Put h = pⁿ+1 and take a Teichmüller lift ζ of order h. It satisfies σⁿζ = ζ⁻¹. The order of p modulo h is 2n since it divides 2n and every proper divisor is at most n while pⁿ−1 < h. Thus ζ has full residue degree.

Choose an integral local w and put

$$
x=\zeta u,\qquad u=(1+pw)/(1+p\sigma^n w).
$$

Then σⁿx = x⁻¹. The residue y of (u−1)/p ranges over the image of w ↦ w−σⁿw, the trace-zero subspace over the residue field of size pⁿ. Indeed the kernel has size pⁿ and all images have trace zero. Multiplying this image by the residue of δ = ζ−ζ⁻¹ gives exactly the field of size pⁿ since both factors change sign under σⁿ and δ is a unit.

Choose y so that −σ(δy) modulo p generates a normal basis over the prime field, by the finite-field normal basis theorem. This forces y nonzero. For p = 2 also avoid y = 1, possible since the n ≥ 2 conjugates of any normal generator give distinct choices. Then

$$
v_p(u^{c p^i}-1)=1+i\qquad(p\nmid c).
$$

For c prime to p the leading term persists by binomial expansion. Raising to p increases the valuation by one, with the only possible tie at p = 2 and valuation one. There the leading residue after squaring is y+y², nonzero by choice.

Put t = x+x⁻¹ and Cⱼ(z+z⁻¹) = zʲ+z⁻ʲ. The trace has residue degree n since equal traces imply equality or inversion of the underlying roots. Now t ≡ ζ+ζ⁻¹+pδy modulo p², interpreting y by any integral lift. Since Cₚ reduces to Xᵖ and has derivative zero modulo p,

$$
\frac{C_p(t)-\sigma t}{p}\equiv-\sigma(\delta y)\pmod p.
$$

Consequently the n conjugate discrepancies before division have valuation exactly one in every integral linear combination whose coefficients are not all divisible by p. Their product has valuation n. In particular summing around the cycle does not force any extra power of p.

# 3. All powers together

A collision modulo p between powers of two conjugates of x requires a ≡ b pˡ modulo h after adjusting the Frobenius labels. Since pⁿ ≡ −1, one may represent the ratio by ±pᵏ with |k| ≤ n/2. Interchange a,b if necessary to clear negative k. Thus a ≡ ±b pᵏ with 0 ≤ k ≤ n/2 after interchange. Since a+b pᵏ ≤ B(1+p^{n/2}) < h, only exact positive equality is possible. Taking a = b shows each block has distinct residues, as the only possible Frobenius shift is zero modulo 2n.

For distinct blocks a collision therefore requires c = e. Conversely if b = a pᵏ with k > 0, each conjugate in the b-block matches just one in the a-block. Compare x^{a pᵏ} and (σᵏx)^a. Their Teichmüller factors agree, while the unit factors differ from one by terms of valuations 1+i+k and 1+i respectively. The difference has valuation 1+i. Taking the product over the 2n matched pairs gives the claimed resultant.

For the full confluent Vandermonde matrix with Hasse derivative orders 0 through mₐ−1 at each root of Fₐ, each pair of nodes contributes its difference to the product of their multiplicities. Indeed in the monomial columns replace the columns for node z and order l by (X−z)ˡ times the product of all preceding node factors with their multiplicities. This is a unitriangular basis change and yields block triangular evaluation with the stated diagonal product. Within-block differences are units. Thus the valuation is exactly the sum over a < b of the displayed resultant valuations times mₐm_b.

# 4. Global realization

At each p take the monic polynomial of the n conjugates of t over ℚₚ. Choose a monic degree-n integral f₀ agreeing coefficientwise with all of these modulo p² by CRT. Fix a degree-(n−1) integral polynomial G with positive leading coefficient and distinct rational zeros in (−2,2). Put f = f₀ − A G for arbitrarily large A divisible by all the p². There are n−1 real roots near the simple zeros of G by sign changes. The last root tends to positive infinity by the sum of roots.

Then F = Xⁿ f(X+X⁻¹) is irreducible modulo every p in S since its reduction is monic of degree 2n with the residue of ζ as root. Likewise f is irreducible modulo p. Both reductions are separable, proving inertness and absence of ramification. The real root description gives a Salem polynomial. Hensel lifting gives roots congruent to the chosen x modulo p² since the roots modulo p are simple. This preserves the first-order unit coefficients used above and hence every valuation proved in §§2–3. The exterior root grows with A, which is precisely the limitation of the construction.

# 5. Field-level test of the analytic approach

There are totally real fields E of degrees n tending to infinity with root discriminant ≤ n and B_E(q) ≪ √q for every prime power q = pʳ. Here B is the sum of residue degrees dividing r above p. In particular B_E(q) log p = o(n) uniformly for q ≤ n log n / g(n), with g(n) = (log log n / log n)³. This follows immediately by substitution. They are actual number fields, so ordinary unconditional explicit formula identities apply.

**Proof.** Fix a totally real field A of degree m > 8 rd(A), where rd denotes absolute root discriminant. For existence take the maximal real subfield of the cyclotomic field of squarefree conductor M equal to a product of odd primes up to a growing cutoff. By the cyclotomic discriminant formula and the discriminant tower identity,

$$
\frac{m}{\operatorname{rd}(A)}\ge\frac12\prod_{p\mid M}(1-1/p)p^{1/(p-1)}.
$$

The product diverges since the logarithm of each sufficiently large factor is at least 1/p and the prime reciprocal sum diverges. Fix M once the required inequality holds.

Take the trace fields k_N of degree a tending to infinity from the [previous Salem construction](prime-ideal-concentration-and-a-uniform-obstruction.md). There H_N = XᴺP + P*, P = X³ − X − 1, and B_{k_N}(q) ≪ √q. The Salem numbers λ_N are eventually below 2. The Vandermonde row bound gives |disc F_N| ≤ (2a)^{2a} λ_N^{2(2a−1)} for the Salem polynomial. Since the discriminant of the field divides the polynomial discriminant, the discriminant tower formula gives rd(k_N) ≤ 2a λ_N² < 8a.

Choose even N divisible by each prime p ramified in A and by p^{2f}−1 for these p and 1 ≤ f ≤ 6. Then H_N is squarefree modulo each such p. Indeed a repeated root must annihilate XP(P*)′ − (NP+XP′)P*, a nonzero polynomial of degree at most six since its linear coefficient is 1 modulo p when p divides N. Thus its degree over the prime field is f ≤ 6. On nonzero elements of that field H_N equals P+P* = −X(X+1), and −1 is simple because H_N′(−1) ≡ 1 modulo p. Zero is not a root.

Consequently k_N is unramified at all primes ramified in A. Their normal closures have disjoint finite ramification sets, since unramified local extensions remain unramified under compositum. Their intersection is ℚ by Minkowski’s discriminant theorem. Thus E = A k_N has degree n = ma. Products of integral bases give a full order with discriminant disc(A)^a disc(k_N)^m by the tensor product trace matrix. Hence rd(E) ≤ rd(A) rd(k_N) < n. Above a prime of k_N the sum of relative residue degrees is at most m, giving B_E(q) ≤ m B_{k_N}(q), as desired.

Every such E can be a Salem trace field, without control of the size of the Salem generator. In its embedding lattice use Minkowski’s convex body theorem with first absolute coordinate bounded by a sufficiently large number and all others by 1/2. A nonzero integer obtained has first absolute coordinate at least 2^{n−1} by its norm. Change sign for positivity. For n ≥ 3 that coordinate exceeds two and is unique, forcing the element to generate E. Its quadratic reciprocal lift is irreducible by negative discriminant at the ordinary embeddings and yields a Salem number.

**Limit.** These tests separate information on the field and its local reductions from information on a specific generator of very small measure. The constructions in §§1–4 and §5 are separate. No claim is made that a single example realizes both. The cycle assignment contributed the normal basis and global realization argument, the ideal assignment the compositum obstruction, and review added the simultaneous determinant calculation, prime two case and cyclotomic choice of A. No improvement over Dobrowolski follows.
