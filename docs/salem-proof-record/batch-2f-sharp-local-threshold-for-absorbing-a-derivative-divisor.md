# Salem campaign · Batch 2f · Sharp local threshold for absorbing a derivative divisor

**Proved.** For the derivative construction, every residue class of F-roots with multiplicity at most half the residue characteristic contributes no positive gain from dividing the derivative. This cutoff is sharp for general irreducible algebraic units, even with no quotient of distinct conjugates a root of unity. The examples establishing sharpness have no small-measure guarantee.

# F1. A local statement for an entire residue class

Let F be a monic squarefree integer polynomial of degree d, and let G be integral. Write P = FG. Fix a prime p, a positive integer a, and suppose pᵃ divides P′ coefficientwise. In a p-adic splitting field take all roots in one residue class, say α₁,…,αₘ. Normalize v(p) = 1. Then

$$
\boxed{\quad 2m\le p\quad\Longrightarrow\quad v(G(\alpha_i))\ge a\quad\hbox{for every }1\le i\le m.\quad}
$$

This statement allows ramification and requires no bound on the degrees or coefficients. Repeated roots of the reduction are permitted, while the original F is squarefree in characteristic zero.

**First step.** The differences between these m roots have valuation at least 1/m. As in [E1a](batch-2e-prime-power-obstruction-and-the-target-implication.md), choose an unramified lift τ of their common residue. The coefficients below degree m of F(τ+Y) have valuation at least one, and the coefficient at degree m has valuation zero. For 0 < v(Y) < 1/m the degree-m term would be the unique term of least valuation. Hence every root in the class differs from τ by valuation at least 1/m. This gives the pairwise assertion.

**Second step.** Fix one root αᵢ. Write α = αᵢ, uⱼ = αⱼ−α and

$$
C(T)=\prod_{j=1}^m(T-u_j),\qquad \frac{P(\alpha+T)}{p^a}=\sum_{\ell\ge0}b_\ell T^\ell=C(T)D(T).
$$

The derivative assumption gives v(bℓ) ≥ −vₚ(ℓ) for ℓ ≥ 1. The constant term b₀ is zero. At T = 0 the other residue classes contribute only units, so

$$
D(0)=\frac{G(\alpha)}{p^a}\prod_{\beta\ {\rm outside\ the\ class}}(\alpha-\beta).
$$

We can compute this constant term by formal expansion at infinity. Let hᵣ be the complete homogeneous symmetric polynomial of degree r in u₁,…,uₘ, with h₀ = 1. Expanding each inverse factor as a geometric series yields

$$
\frac1{C(T)}=T^{-m}\sum_{r\ge0}h_r(u_1,\ldots,u_m)T^{-r},\qquad D(0)=\sum_{\ell\ge m}b_\ell h_{\ell-m}(u_1,\ldots,u_m).
$$

Only finitely many bℓ are nonzero. Each monomial of hᵣ has valuation at least r/m, so each summand in the expression for D(0) has valuation at least

$$
\frac{\ell-m}{m}-v_p(\ell).
$$

This is nonnegative when 2m ≤ p. Indeed it is clear if p does not divide ℓ. If vₚ(ℓ) = j ≥ 1 then ℓ ≥ pʲ ≥ m(j+1), since p/m ≥ 2 and 2pʲ⁻¹ ≥ j+1. Thus D(0) is integral at p. The formula for D(0) proves F1.

**Consequence.** If the full reduction has no root of multiplicity exceeding p/2, then pᵃᵈ divides Res(F,G). More generally assume F and G coprime. For a modulus q dividing P′, put aₚ = vₚ(q). The normalized excess is bounded by

$$
\log q-\frac{\log|\operatorname{Res}(F,G)|}{d}\ \le\ \sum_{p\mid q}\frac{a_p\log p}{d}\sum_{\gamma:\,2m_\gamma>p}m_\gamma,
$$

where mγ is the multiplicity of the residue root γ of F at that prime. This follows by summing F1 over all light classes and using nonnegative valuations in the others. Primes outside q can only lower the left side.

# F2. Sharpness with an irreducible unit polynomial

For every odd prime p and every integer m with p/2 < m ≤ p, take

$$
F(X)=(X+1)^m+pX,\qquad G(X)=(X+1)^{p-m}.
$$

The polynomial F has constant coefficient one. After the change Y = X+1 it becomes Yᵐ+pY−p, which is Eisenstein at p since m ≥ 2. Thus F is irreducible, with a single residue class of multiplicity m at −1. Also

$$
FG=(X+1)^p+pX(X+1)^{p-m},
$$

so the derivative is divisible by p. For every root α the equation (α+1)ᵐ = −pα and the fact that α is a unit give

$$
v_p(G(\alpha))=\frac{p-m}{m}<1.
$$

In particular the cofactor fails to absorb the full modulus throughout the class. The absolute resultant is exactly p to the power p−m, by evaluating F at −1.

For clarity, these examples satisfy the distinct-powers condition. Under X = −z the root equation is (1−z)ᵐ = pz. There is a unique real solution s in (0,1), by strict monotonicity of the two sides in opposite directions. A solution with |z| ≤ s would have

$$
p|z|=|1-z|^m\ge(1-|z|)^m\ge(1-s)^m=ps.
$$

All inequalities must be equalities, implying z = s. Thus there is a unique least-modulus conjugate. Moving either member of a hypothetical power collision to this conjugate by a Galois automorphism gives a contradiction. This verifies sharpness without allowing a hidden collision of powers.

# F3. Why evaluating at one root is a different condition

For any monic irreducible F of degree d ≥ 2, the existence of G with F′(α)G(α)/q integral at a root alone permits a normalized gain as large as log |disc F|/d. In fact F and F′ are coprime over the rationals. Take integral G,H and a positive integer q by clearing denominators in a Bézout identity

$$
F'G+FH=q.
$$

Then F′(α)G(α)/q = 1 at each root. Taking norms gives the exact equality

$$
\log q-\frac1d\log|\operatorname{Res}(F,G)|=\frac1d\log|\operatorname{disc}F|.
$$

The construction permits large q and large coefficients. It gives no assertion about their size at the target scale.

For an explicit sequence where the last expression is at least log d, use F = Xᵈ−3Xᵈ⁻¹−1. On the unit circle 3 exceeds |Xᵈ−1|, so Rouché’s theorem gives d−1 roots strictly inside and one outside. Any proper monic integral factor missing the exterior root would have nonzero integer constant coefficient of modulus less than one. Hence F is irreducible, and its unique exterior root gives distinct powers by the same Galois argument. The Mahler measure is bounded by five by coefficient length. Using F′ = Xᵈ⁻²(dX−3(d−1)) and F(0) = −1 yields

$$
|\operatorname{disc}F|=\left|d^d F(3(d-1)/d)\right|=d^d+3^d(d-1)^{d-1}.
$$

This comparison explains exactly which local hypothesis the derivative obstruction uses. A coefficientwise divisor remains present after shifting to α and expanding every Taylor coefficient of the derivative. An isolated value at α supplies no such control. The comparison family is outside the hypothetical small-measure regime.
