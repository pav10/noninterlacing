# Salem campaign · Batch 2b · Squarefree rotation counterexample at Lehmer’s measure

**Counterexample.** The hypothesis on quotients of roots in [Theorem A](batch-2a-derivative-content-resultants-and-ramified-primes.md) cannot simply be dropped. The example uses a squarefree divisor made of arbitrarily many primes. Its polynomial F is monic, reciprocal, irreducible, noncyclotomic and has exactly Lehmer’s Mahler measure. It is not a Salem polynomial once the dilation exceeds one.

# B1. The base polynomial

Put

$$
f(t)=t^5+t^4-5t^3-5t^2+4t+3,\qquad F_0(X)=X^5f(X+X^{-1}).
$$

Expanding gives Lehmer’s polynomial X¹⁰+X⁹−X⁷−X⁶−X⁵−X⁴−X³+X+1. Modulo two the trace polynomial is t⁵+t⁴+t³+t²+1. It has no root in the two-element field and remainder t upon division by t²+t+1, the only irreducible quadratic there. A reducible quintic has a factor of degree one or two, so f is irreducible.

The values at −2, −3/2, −1, 0, 1, 2 are respectively −1, 3/32, −1, 3, −1, −1. Also

$$
f(2+x)=-1+36x+69x^2+43x^3+11x^4+x^5.
$$

Thus there are four distinct roots inside (−2,2) and one in (2,2+1/34). At the latter root t the extension by a solution of X²−tX+1 has degree two over ℚ(t), since t²−4 is negative at the other real embeddings and therefore is not a square. Thus F₀ is irreducible and Salem. Its exterior root λₗ satisfies

$$
1<\lambda_L<19/16,\qquad (19/16)^4<2,
$$

because 2+1/34 < 19/16+16/19 and x+1/x increases for x > 1. Its log measure is strictly below (log 2)/4.

# B2. Irreducibility after dilation

Set K = ℚ(λₗ). For all sufficiently large primes p the unit λₗ is not a p-th power in K. Indeed a putative p-th root in K is integral by transitivity of integrality and has degree at most ten, with every conjugate of modulus at most 19/16. The coefficients of its minimal polynomial are then bounded by the elementary symmetric functions, so only finitely many roots can occur. A single such root cannot work at two different exponents since λₗ is not torsion.

For every squarefree product q of sufficiently large odd primes we claim Xᑫ−λₗ is irreducible over K. We use the elementary fact that Xᵖ−b over a characteristic-zero field with b nonzero is irreducible if b is not a p-th power. If a factor had degree 0 < j < p, the product of its roots would be in the field and its p-th power would equal bʲ. Bézout applied to j and p would make b a p-th power.

Induct on the factors of q. Suppose Xʳ−λₗ is irreducible over K, with r an odd product already used, and take a root η. Its norm to K is λₗ because r is odd. For the next prime p, if η were a p-th power in K(η), its norm would be a p-th power in K. This is impossible by the first paragraph. Hence adjoining a p-th root of η has relative degree p. The resulting root generates K(η) as a subfield over K and has degree rp, completing the induction. The base r = 1 is immediate.

Finally a q-th root of λₗ generates a field containing K and has degree 10q over ℚ. Consequently F = F₀(Xᑫ) is irreducible over ℚ. Its Mahler measure is λₗ since each base root contributes q roots with the q-th root of its modulus. In particular it has q distinct exterior roots and their quotients are roots of unity.

# B3. Simultaneous derivative congruences without exact rotation invariance

Let q be the product of the first k odd primes beyond the fixed cutoff of B2, with k tending to infinity. Put d = 10q and

$$
H(X)=1+X^q,\qquad G(X)=H(X)+\sum_{p\mid q}p\left(X^{q/p}+X^{q-q/p}\right).
$$

Both auxiliaries are primitive, monic and reciprocal of degree q, hence coprime to F. By the prime number theorem the largest prime used is O(k log(2k)), and q ≥ k!. Thus log ‖G‖₁ = o(log d). The coefficient length of F is fixed.

The derivatives of F, H and G are all divisible coefficientwise by q. For each additional term of G the relevant products are p(q/p) = q and p(q−q/p) = (p−1)q. In particular

$$
q\mid(FG)',\qquad q\mid(FH)',\qquad q=d/10.
$$

For every p dividing q, the three polynomials reduce to polynomials in Xᵖ over the field of p elements. Their pairwise rational quotients also lie in the field of rational functions in Xᵖ after reduction because the denominators are monic. This gives simultaneous congruences for all the prime rotations.

Nevertheless G, FG, G/F and G/H have no nonidentity exact rotation symmetry in characteristic zero. In their Taylor series about zero they agree in all degrees below q, since H and F have constant one and no positive terms of degree below q. Every exponent q/p occurs with nonzero coefficient in that range. Their greatest common divisor is one since q is squarefree. Invariance under X ↦ ζX would force ζ to every one of those powers to equal one, so ζ = 1.

# Consequence and scope

By the elementary resultant upper bound,

$$
\frac1d\log|\operatorname{Res}(F,G)|\le \log\|G\|_1+\frac{1}{10}\log\lambda_L=o(\log d).
$$

Thus the conclusion of Theorem A would fail if applied to this family without its distinct-powers hypothesis. The example simultaneously disproves the inference from the displayed modular rotation conditions to an exact rotation of the product or the auxiliary, even with squarefree modulus and a noncyclotomic irreducible F. The input F itself retains a dilation symmetry. Its log measure stays positive and fixed. This is not a small Salem counterexample.

**Attribution.** The rotation test supplied the sparse exponents and the simultaneous congruence counterexample in a cyclotomic model. The replacement by a dilated Lehmer polynomial and the proof over its field above make the model noncyclotomic with squarefree modulus.
