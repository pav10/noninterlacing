# Salem campaign · Batch 2c · Exact minimum degree at every prime power

**Exact result.** For a monic F the least degree of a nonzero multiple with derivative divisible by q can be determined at every prime power when the multiple is required to be primitive or monic. This result separates the degree question from the coefficient-length obstruction in [Theorem A](batch-2a-derivative-content-resultants-and-ramified-primes.md). No control of coefficient length is asserted.

# C1. Local data

Fix a monic F ∈ ℤ[X] of positive degree d and a prime p. Write A = ℤₚ[X]/(F), with x the class of X. The coefficient ring is the ring of p-adic integers. Set

$$
B_0=A,\qquad B_j=\mathbb Z_p[x^{p^j}]+pB_{j-1}\quad(j\ge1).
$$

These are nested subrings. Indeed x to the power pʲ is the p-th power of the preceding generator, and pBⱼ₋₁ is an ideal in Bⱼ₋₁. Each contains pʲA and has rank d as a free ℤₚ-module. Write h₀ for F reduced modulo p. Define hⱼ, for j ≥ 1, by the presentation

$$
\mathbb F_p[T]/(h_j)\ \simeq\ B_j/pB_{j-1},\qquad T\longmapsto x^{p^j}\bmod pB_{j-1},
$$

taking the unique monic generator of the kernel. This quotient is generated over the residue field by the indicated element, so the presentation exists. It is nonzero since 1 does not belong to pA. Set

$$
\ell_j=\deg h_j=d-\log_p[B_{j-1}:B_j],\qquad D_j=p^j\ell_j,\qquad D_0=d.
$$

The dimension formula for j ≥ 1 follows from the index pᵈ of pBⱼ₋₁ in Bⱼ₋₁. Reduction of the relation hⱼ in Bⱼ₋₁/pBⱼ₋₂ for j ≥ 2, or in A/pA for j = 1, gives

$$
h_{j-1}(T)\mid h_j(T^p)=h_j(T)^p,\qquad D_j\ge D_{j-1}.
$$

# C2. The exact local degree

**Theorem.** For a ≥ 1 the minimum degree of an integral multiple P of F, nonzero modulo p, with pᵃ dividing every coefficient of P′, is Dₐ. There is a monic example Eₐ of that degree. The reductions of all admissible multiples, now allowing zero reduction, form exactly

$$
h_a(X^{p^a})\,\mathbb F_p[X^{p^a}].
$$

**Necessity.** The coefficient of Xⁿ for positive n must be divisible by p to the power max(0,a−vₚ(n)). Grouping monomials by min(vₚ(n),a) and putting the constant term at the top gives

$$
P(X)=U_a(X^{p^a})+pU_{a-1}(X^{p^{a-1}})+\cdots+p^aU_0(X),\qquad U_i\in\mathbb Z[X].
$$

Conversely any such expression has the derivative divisibility. If P is a multiple of F then evaluation at x gives zero. The lower terms evaluate into pBₐ₋₁ by definition. Thus hₐ divides the reduction of Uₐ. For P nonzero modulo p this forces degree at least Dₐ.

**Construction.** Let Hₐ be a monic ordinary integer lift of hₐ of the same degree. Then Hₐ evaluated at x to the power pᵃ belongs to pBₐ₋₁. Divide this residual by p in the free module A, and represent its class in Bₐ₋₁/pBₐ₋₂ by a polynomial Uₐ₋₁ of degree below ℓₐ₋₁ in that quotient’s generator, using ordinary integer representatives. Subtract the corresponding term with its factor p. When a = 1 omit this step.

More explicitly, whenever the residual lies in pᵃ⁻ʲBⱼ for j = a−1,…,1, divide by pᵃ⁻ʲ and represent the class modulo pBⱼ₋₁ using degree below ℓⱼ. Subtract pᵃ⁻ʲ times that representative evaluated at x to the power pʲ. The next residual lies in pᵃ⁻ʲ⁺¹Bⱼ₋₁. All the corrections have ordinary degree below Dⱼ ≤ Dₐ.

The final residual lies in pᵃA. Its coordinates in the basis 1,x,…,xᵈ⁻¹ are ordinary integers since we have used only integer polynomials and division by a monic F to compute the residual. Each is divisible by pᵃ as an ordinary integer. Subtract pᵃ times the resulting integer polynomial of degree below d. This constructs a monic Eₐ of degree Dₐ, zero in A and hence divisible by F in ℤ[X]. It has the required derivative divisibility and reduces to hₐ(X to the power pᵃ). Multiplication by any integral polynomial in X to the power pᵃ proves sufficiency for every indicated reduction.

**Further identities.** Put E₀ = F. The derivative of the p-th power of Eⱼ₋₁ is divisible by pʲ. Applying the necessary reduction condition to that power shows hⱼ divides hⱼ₋₁. Consequently

$$
h_j\mid h_{j-1}\mid h_j^p,\qquad D_{j-1}\le D_j\le pD_{j-1}.
$$

If F is squarefree modulo p the two divisibilities force hⱼ = h₀ for all j and Dₐ = dpᵃ. In general the least possible degree of G in P = FG for a nonzero reduction is Dₐ−d. For prescribed content valuation b < a of G, division by pᵇ reduces the minimum to Dₐ₋ᵦ−d. This uses monicity of F.

# C3. Combining primes

Let q > 1 and for each exact prime power pᵃ dividing q compute Dₚ,ₐ by C1. Put D = max Dₚ,ₐ.

**Primitive version.** The least degree of a primitive integral multiple P of F satisfying q divides P′ is D. Necessity follows at each prime. For sufficiency, form the monic local cofactors Eₐ/F, and view them as coefficient vectors through degree D−d by padding with zeros. Apply the Chinese remainder theorem at each coordinate modulo the prime powers. The resulting integer cofactor has exact degree D−d since one local top coefficient is one. Its content is coprime to q because every local cofactor is monic. Divide by the content. Derivative divisibility is preserved and Gauss’s lemma gives a primitive product.

**Monic version.** The minimum is the least multiple M of q with M ≥ D. Necessity follows also from the leading derivative coefficient. For sufficiency multiply each local Eₐ by X to the power M−Dₚ,ₐ. The exponent is divisible by pᵃ, so the local derivative condition persists. Their monic cofactors all have degree M−d. Keep the leading one and combine the remaining coefficients by the Chinese remainder theorem.

# C4. Two wild Salem examples with the same reduction

Take p = 2 and

$$
F_1=X^4-2X^3-2X^2-2X+1,\qquad F_2=X^4-4X^3+4X^2-4X+1.
$$

Their trace polynomials are t²−2t−4 and t²−4t+2, with roots 1±√5 and 2±√2. In each case one trace exceeds two and the other lies in (−2,2). The traces have degree two, and t²−4 is negative at the second embedding, so the reciprocal lifts are irreducible Salem polynomials.

Both reduce to (X−1)⁴ modulo two. In A/2A the minimal polynomial of x² is (T−1)² since (x−1)² is nonzero with square zero. Thus both have D₁ = 4. At precision four the second polynomial already has derivative divisible by four. The first does not. A degree-four primitive-at-two multiple of the first could only be an odd scalar times that polynomial. Since D₂ is a multiple of four and at most eight, the minima are

$$
D_2(F_1)=8,\qquad D_2(F_2)=4.
$$

The degree eight is attained by the square of F₁. For the ramification claim, F₂(1+Y) = Y⁴−2Y²−4Y−2 is Eisenstein at two. For F₁ one has Y⁴+2Y³−2Y²−8Y−4. If a root had valuation below 1/2, the leading term alone would have minimal valuation. If above 1/2, the constant term alone would. Hence every root has valuation 1/2, so the local ramification index is divisible by two. This verifies wild ramification in both cases.

**Scope.** The full factorization modulo p alone does not determine the answer at higher precision. The subrings retain the extra information needed. This classification was supplied by the local rounding assignment.
