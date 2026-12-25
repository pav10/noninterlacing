# Salem campaign · Batch 2d · Sparse cofactors of unrestricted degree

**Proved.** Let F be a Salem minimal polynomial of degree d tending to infinity and exterior root 1 < λ ≤ 2. Write L = log λ. Let G be any nonzero integral polynomial whose coefficient length B = ‖G‖₁ satisfies log B = o(log d). Suppose the positive integer q divides (FG)′ coefficientwise. There is no degree restriction on G, and G may itself contain F. Then

$$
\boxed{\quad q\le d^{1/2+o(1)},\qquad \max_{p\mid q}\log p=o(\log d).\quad}
$$

For q = 1 take the maximum to be zero. The first conclusion uses the real expanding root. The second uses a separate argument in residue characteristic p and the local discriminant inequality of [Theorem A](batch-2a-derivative-content-resultants-and-ramified-primes.md).

# D1. A gap in a product forced by divisibility

## Step 1. Reduce to a bounded segment without limiting the input degree

Split the nonzero terms of G at consecutive exponent gaps larger than d. Each resulting group J contributes to FG in the exponent interval from the first exponent of J to the last plus d. These intervals are disjoint. They remain disjoint for the Euler derivative X(FG)′. Thus q divides X(FJ)′ separately for every group.

Choose any group and write J = XᵃH with H(0) nonzero. Its span is at most (B−1)d because it has at most B terms. The first coefficient in X(FJ)′ gives q dividing aH(0), as F(0) = 1. Let q₀ = gcd(a,q), taking q₀ = q for a = 0. Then

$$
q_0\ge q/B,\qquad q_0\mid X(FH)',\qquad D=\deg(FH)\le Bd.
$$

Indeed q/q₀ divides H(0), and after removing Xᵃ from X(FJ)′ the extra term aFH is zero modulo q₀.

## Step 2. Power sums and the first nonzero coefficient

Write Sⱼ for the full power sums of F and Uⱼ for the sum over its ordinary roots of modulus one. Then

$$
\sum_{j\le d}\frac{|U_j|^2}{j}\ll d\log d,\qquad S_j=\lambda^j+O(1+\sqrt{jd\log d})\quad(1\le j\le d).
$$

For completeness take r = exp(−1/d). Expanding the logarithm gives

$$
\sum_{j\ge1}\frac{r^j|U_j|^2}{j}=-\sum_{u,v\ {\rm ordinary}}\log|1-ru\bar v|.
$$

The diagonal costs O(d log d). Off diagonal, |1−rz| ≥ √r |1−z| on the circle. The ordinary pair distances have total logarithm bounded below by −O(d), since the full discriminant is a nonzero integer and only O(d) pairs involving the real roots were removed, each of distance at most four. The damping costs another O(d). Use rʲ ≥ exp(−1) through d, and add the two real roots.

By reciprocity and the integral inverse series at zero,

$$
W=\frac{X(FH)'}{F}=XH'-H\sum_{j\ge1} S_jX^j\in q_0\mathbb Z[[X]].
$$

For 1 ≤ n ≤ K ≤ d put Tₙ = Σ_{i<n} Hᵢ λⁿ⁻ⁱ and T₀ = 0, where Hᵢ are coefficients of H including zeros. Then for an absolute constant C,

$$
\left|[X^n]W+T_n\right|\le E_K=CB(K+1+\sqrt{Kd\log d}),\qquad T_{n+1}=\lambda(T_n+H_n).
$$

If E_K ≤ q₀/10 and C ≥ 1, every coefficient of W through K is zero. Indeed, given |Tₙ| ≤ E_K, the next T has modulus at most 2(E_K+B) ≤ 4E_K. The next coefficient of W, if within the range, has modulus at most 5E_K < q₀, forcing it to vanish. This restores the bound E_K for that next T, starting at zero. Multiplying back by F proves that FH has no terms in degrees 1 through K over the integers.

## Step 3. A short gap contradiction from the exterior root

Suppose q ≥ d to the power 1/2+ε along a subsequence for some fixed ε > 0. Take K = ⌊d to the power min(ε/2,1/2)⌋. Then E_K = o(q₀), using B = d to the power o(1). The gap in Step 2 follows.

Let α₁,…,α_D be the inverse roots of FH with multiplicities. Since FH has nonzero constant term and this gap, its logarithmic derivative at zero implies Σ αᵢʲ = 0 for 1 ≤ j ≤ K. Put the roots of modulus at least √λ first, and let their count be b. They include λ. The reversed H has coefficient length at most B, and Mahler measure at most B by Jensen’s inequality and the circle maximum. Thus

$$
1\le b\le1+\frac{2\log B}{L}.
$$

By [Voutier’s explicit Dobrowolski bound](https://arxiv.org/abs/1211.3110), L is bounded below by a positive constant times (log log d/log d)³ for large d. Thus b and 1/L are bounded by fixed powers of log d. Set m = ⌊K/b⌋ and βᵢ = (αᵢ/√λ)ᵐ for i ≤ b. Cancellation with the omitted roots gives

$$
\left|\sum_{i=1}^{b}\beta_i^j\right|\le D\qquad(1\le j\le b),
$$

since mj ≤ K. Newton’s identities imply |eⱼ(β)| ≤ Dʲ by induction. Indeed j times the j-th elementary symmetric function is an alternating sum of j products of earlier ones and power sums, each bounded by Dʲ. The monic polynomial of these b numbers has no root of modulus above 2D, by bounding its nonleading terms relative to the leading term by a geometric series. Yet one β has modulus λ to the power m/2, larger than 2D for large d since mL/log D tends to infinity. This contradiction proves the bound for q. No coprimality was used.

# D2. No large prime factor at any degree

Fix ε > 0 and suppose that a prime p ≥ dᵋ divides q. For large d the number s of nonzero terms of G is at most B < p, and no coefficient in the support disappears modulo p. Work first over the field of p elements, with reductions understood.

**Remove p-th powers.** Factor G = U(Xᵖ)T by removing the largest p-th power divisor, so each root of T has multiplicity below p. Because (FG)′ = 0 in this field, FG belongs to the polynomials in Xᵖ. Thus (FT)′ = 0 as well. Since F(0) = 1, any power of X dividing G has exponent divisible by p after removing the nonvanishing factor at zero. In particular T(0) is nonzero.

**Multiplicity bound.** At any nonzero root γ of T, the multiplicity in T is at most s−1. To prove this, write G = Σ XʲVⱼ(Xᵖ) over the distinct residues 0 ≤ j < p of its exponents. Work over an algebraic closure. From all Vⱼ(Xᵖ) remove the common power of X−γ with exponent pv, where pv is the least of their orders at γ. Each remaining factor is still a polynomial in Xᵖ, and at least one is nonzero at γ. If the remaining sum had multiplicity at least the number t of residue classes, its first t Euler derivatives, including order zero, would vanish there. They give a Vandermonde system on the distinct residues j with unknowns γʲ times the remaining factors evaluated at γ. This contradicts the nonvanishing just noted. Thus the remaining multiplicity is below t ≤ s < p, so it is exactly the original multiplicity reduced modulo p, which is the multiplicity in T.

Since FT is a p-th power, every distinct root of T consumes at least p−s+1 copies in F. Therefore

$$
b=\deg T\le\frac{(s-1)d}{p-s+1}.
$$

**Find a shorter cofactor.** The identity G′T−GT′ = 0 holds in characteristic p. Split the original integer G at consecutive exponent gaps larger than b. In X(G′T−GT′) the contributions of these groups have disjoint exponent ranges. Each group J separately satisfies J′T−JT′ = 0 modulo p. The identity

$$
T(FJ)'=J(FT)'+F(J'T-JT')
$$

then gives (FJ)′ = 0 modulo p. If the first exponent of J is a, the lowest term in X(FJ)′ implies p divides a, since that coefficient of J survives modulo p and F(0) = 1. Hence for J₀ = X⁻ᵃJ,

$$
p\mid(FJ_0)',\qquad \deg J_0\le(s-1)b\le\frac{(s-1)^2 d}{p-s+1}=o(d),\qquad \|J_0\|_1\le B.
$$

Now J₀ is nonzero and coprime to F over the rationals by irreducibility and degree. Apply Lemma A3 at k = 1 with q replaced by p and G by J₀. That lemma requires no fixed small upper threshold for L. Since the discriminant is a nonzero integer, we obtain

$$
\log p\le\log\|J_0\|_1+\frac{\deg J_0}{d}L+\frac{\log d+2pL}{p-1}=o(\log d).
$$

This contradicts p ≥ dᵋ. The argument for large prime factors also works for an irreducible monic algebraic-unit polynomial with bounded log measure and distinct powers, with F(0) = ±1.

**Scope and attribution.** The initial gap came independently from the local, rotation and cyclotomic checks. The cyclotomic check completed the Newton argument. The gluing check supplied the large-prime reduction. Splitting at gaps of length greater than d removes the degree bound in the Newton argument. The estimates are restrictions on a chosen auxiliary multiple. They do not give a new lower bound on L.
