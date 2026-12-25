# Salem campaign · 16d · A two-sided shift proof for arbitrary rational subspaces

**Independent proof by two-sided shifts.** This argument gives the estimate s(P,n) ≤ D(P,n)+b(P,n)/n from [16a](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md) even if D is defined by testing primitive polynomials of their true degree only, provided the test constant is also at least b(P,n)/n. We record it because it explains how a statement about polynomials can control arbitrary rational subspaces.

Let Vₘ be the rational polynomials of degree below m. For a rational subspace U ⊂ Vₘ write b_P(U) for the log volume of P times its integral lattice, using Euclidean coefficient norm. Write b(P,m)=b_P(Vₘ) and b_P(0)=0. Put B=b(P,n). Suppose C ≥ B/n and

$$
b(PG,n-g)\ge B-Cg
$$

for every primitive integral polynomial G of degree g ≤ n. Then every codimension-k rational U ⊂ Vₙ satisfies

$$
b_P(U)\ge B-(C+B/n)k.\tag{1}
$$

By the complementary volume identity proved in [16a](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md) this implies the dual sublattice estimate.

# 1. Two shift operations

For nonzero U ⊂ Vₗ of dimension r define U⁺ = U+XU in width l+1 and U⁻ = {v ∈ U | Xv ∈ U} in width l−1. Put t = dim U⁺−r ≥ 1 by looking at the greatest degree. As U∩XU = XU⁻ we have dim U⁻ = r−t, and

$$
b_P(U^+)+b_P(U^-)\le 2b_P(U).
$$

Indeed the intersection lattice is precisely the shifted U⁻ lattice, and the sum lattice has finite index in the U⁺ lattice. Extend an intersection basis separately in the two summands, then project off the intersection. The combined volume of the projected columns is at most the product of the two projected volumes. Shifting is isometric and saturation cannot increase volume. This proves the inequality.

The integer t never increases under either operation on nonzero spaces. For U⁺ the additional X²U directions are taken modulo U+XU, hence there are at most t. For U⁻ use (U⁻)⁺ ⊂ U. If t=1, induction on r gives U=G Vᵣ for some primitive integral G. The case r=1 is immediate. Otherwise U⁻ has dimension r−1 and growth one, so (U⁻)⁺ = U and induction proves the assertion.

# 2. A terminating choice of moves

Write k=l−r for the current codimension and D=C+B/n. At each nonterminal state the two child codimensions are k−(t−1) and k+(t−1). Therefore the mean of the two child values of

$$
\Psi(U,l)=b_P(U)+Dk
$$

does not exceed the current value. Stop at zero or t=1. Choose a child of strictly smaller value whenever possible, and the plus child when both tie.

An infinite path would eventually have constant t ≥ 2. Opposite consecutive moves in this part of the path return to exactly the same space and width. Indeed U ⊂ (U⁺)⁻ and (U⁻)⁺ ⊂ U become equalities by dimension. This return is impossible since any minus choice strictly decreased the value. Thus all moves would eventually have one sign, making either dimension or codimension negative. This proves termination.

Along the entire path one has n−l ≤ k. For step i put aᵢ = 1/(tᵢ−1) ∈ (0,1], a nondecreasing list. Since lᵢ₊₁−lᵢ = aᵢ(kᵢ−kᵢ₊₁), summation by parts gives

$$
l_j-n=a_0 k_0+\sum_{i=1}^{j-1}(a_i-a_{i-1})k_i-a_{j-1}k_j\ge-k_j.
$$

# 3. The terminal estimate

At zero, l = k, so 2k ≥ n and Dk ≥ B. At a nonzero terminal space U = G Vᵣ we have g = deg G ≤ k and b_P(U) = b(PG,r) by Gauss's lemma. If k ≥ n then Ψ ≥ B by nonnegativity. Otherwise monotonicity and concavity of the shift volumes give

$$
b(PG,n-k)\ge\frac{n-k}{n-g}(B-Cg)\ge B-Ck.
$$

The second inequality uses Cn ≥ B. If r ≥ n−k this is enough. If r < n−k we may assume B−Ck > 0. Concavity gives

$$
b(PG,r)\ge B-Ck-(n-k-r)\frac{B-Ck}{n-k}
\ge B-Ck-k B/n.
$$

The last step uses n−k−r = n−l ≤ k and C ≥ B/n. Thus at termination Ψ ≥ B. Its original value was at least this large, proving (1).

**Attribution.** This is the proof supplied by the two-sided shift assignment. Unlike the window proof it proceeds entirely on the primal rational polynomial spaces until the last application of duality.
