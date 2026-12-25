# Salem recovery 5 · Opposite valuation parities obstruct rational mirrors

**Complete recovered obstruction for selected realizations.** For every Salem polynomial F one can make the choices of [Batch 3](salem-recovery-3-squarefree-cyclotomic-padding-with-negative-middle-coefficients.md) and [Batch 4](salem-recovery-4-twisted-reflections-signs-and-projection-denominators.md) so the F-subspace is Lorentzian and no rational vector in any invariant Lorentzian subspace containing it gives a transverse integral reflection. This remains true after orthogonal direct sum with any rational positive definite space carrying a finite-order isometry. The lattice, if chosen, must be preserved by the isometry and the reflection and have the indicated rational structure.

The conclusion concerns this fixed rational form and action. It cannot rule out a mirror for the same Salem number in another realization. In particular it applies when the input is Lehmer’s number.

# Lemma 1. The finite list to be avoided

Write K = ℚ(λ), k = ℚ(λ+λ⁻¹), and put a bar over an element of K for the involution sending λ to ρ = λ⁻¹. This quadratic extension has fixed field k since λ solves the trace quadratic and is distinct from its reciprocal conjugate.

By [Batch 1](salem-recovery-1-fixed-salem-weights-and-mass-two-splitting.md) only finitely many positive λ-weights occur in integral mass-two witnesses for F with arbitrary finite torsion. Each is in k. Indeed the moment generating function is rational over ℚ by the recurrence argument in that batch. The coefficient at a simple pole, in the basis 1/(1−uz), belongs to ℚ(u) by evaluation after removing that pole. The reciprocal coefficients agree, so the λ-coefficient is fixed by the involution. Hence outside finitely many rational primes every possible weight is a unit at every place above the prime. The same argument applies to a prescribed finite set of integral masses.

# Lemma 2. Two inert places with different orders

Let E be the splitting field of F. Take α₁ = λ and one ordinary conjugate α₂. Choose the old primes in A₋ large enough to avoid ramification in E and let M be their squarefree product, or one for the empty product. There is an automorphism τ of E inverting the two indicated pairs and fixing all other roots. Indeed complex conjugation flips all pairs except the real pair. Its conjugate fixing the second pair flips all except that pair. Their product is τ.

The two units α₁,α₂ are multiplicatively independent modulo torsion by the absolute-value argument of Batch 4. For every sufficiently large odd prime ℓ their classes are independent modulo ℓ-th powers in E. In a basis for the free part of the unit group a nonzero two-row minor of their coordinate matrix stays nonzero modulo ℓ outside a finite set. Any ℓ-th root in E of a unit is itself a unit by valuations.

Choose ℓ also unramified in E and prime to M. The field E is disjoint from the cyclotomic field of conductor ℓ²M. Their intersection is unramified at every finite prime by disjoint ramification, hence is ℚ by Minkowski’s discriminant bound. In particular E does not contain a primitive ℓ-th root of unity.

Independence persists in E′ = E(μ of order ℓ²M). Otherwise some product γ of the two units, with exponents not both divisible by ℓ, has an ℓ-th root β in this abelian extension of E. The degree of β over E must be ℓ. Indeed taking norms in β raised to ℓ equal to γ shows that any degree prime to ℓ would make γ an ℓ-th power by Bézout. The degree is at most ℓ. This degree-ℓ extension is not normal, since normality would put a primitive ℓ-th root of unity in it, whereas the latter has degree ℓ−1 over E. This contradicts abelianity.

On E′ choose τ on E, the identity on the M-th roots, and exponent −1+ℓ on the ℓ²-th roots. Disjointness and the Chinese remainder theorem permit these choices. By Kummer theory the two independent radicals βᵢ with βᵢ raised to ℓ equal to αᵢ admit independent multiplication by ℓ-th roots of unity over E′. Thus the automorphism can be extended with

$$
\beta_i\longmapsto \zeta_\ell^{c_i}\beta_i^{-1},\qquad (c_1,c_2)=(1,0).
$$

Extend to a normal closure. Chebotarev gives arbitrarily large rational primes p with this Frobenius at a chosen place, since choosing a place selects a representative of the conjugacy class. Avoid all exceptions in Lemma 1, all fixed ramification and discriminant primes, and primes dividing the norms of A₋(λ) and F′(λ).

Then p ≡ 1 modulo M, and p ≡ −1+ℓ modulo ℓ². Write m = (p+1)/ℓ. Reduction of the radical action gives

$$
\alpha_1^m=\zeta_\ell,\qquad \alpha_2^m=1\quad\text{in the residue field}.
$$

The trace roots are fixed by Frobenius and distinct modulo p, so p splits completely in k. The two places corresponding to the reductions of the indicated traces are distinct. At each the two roots of the trace quadratic are exchanged and distinct, so both places are inert in K/k. Denote the normalized valuations there, and their unramified extensions, by v₁,v₂. In the first reduction λ has order divisible by ℓ, and in the second its order divides m.

# Lemma 3. Imposing the parity in the degree

Require D divisible by m and congruent to one modulo ℓ and M. These conditions are compatible since m is prime to ℓ and the odd primes of M divide p−1. Set s = v₂(1−λᵐ) ≥ 1 and require the exponent of p in D to be zero or one so that s plus that exponent is odd. This is a reduced or nonreduced congruence on D modulo p², as appropriate.

Then v₁(1−λᴰ) = 0 and v₂(1−λᴰ) is odd. For the latter, in the unramified local field raising a unit congruent to one to a power prime to p leaves its distance valuation from one unchanged. Raising it to the odd prime p increases the valuation by exactly one, by the binomial expansion. Iterating gives s plus the exponent of p in D/m.

These conditions can be imposed on D = C + Σ jᵢPᵢ while keeping every Pᵢ in a reduced class. At each odd prime power modulus there are at least two coefficient units among the jᵢ by the repeated consecutive indices. Fix other variables to units. Every residue is a sum of two units modulo an odd prime power, by choosing the first unit to avoid zero and the target modulo the prime. Divide each summand by its coefficient. At two, D is automatically even for odd Pᵢ, since n and the degree of A₋ are even. The desired residue is even since m is even. Adjust one variable of odd coefficient by an even residue. Combine the local choices by the Chinese remainder theorem and use the simultaneous phase selection of Batch 4, with all Pᵢ greater than p+1. The F-subspace can still be given positive ordinary weights. Coprimality with M removes the old degeneracies.

The new factors are units at both places. Otherwise λ raised to jᵢ would have order Pᵢ there, impossible since the reduction of λ has order dividing p+1. The coefficient

$$
a_\lambda=-\frac{1-\lambda^D}{\lambda F'(\lambda)A_-(\lambda)A_+(\lambda)}
$$

is in k by reciprocal equality. All denominator factors are units at the two places. Its valuations therefore have opposite parity.

# Lemma 4. Why every rational change of normal fails

Extend B,T by any rational positive definite finite-order summand, retaining the notation B,T. Suppose an invariant Lorentzian subspace containing the F-part has a rational spacelike normal w with a transverse axis crossing. In the real split plane that crossing means the projection of w has positive square. Indeed a timelike axis vector must be orthogonal to the projection, which must be nonzero for transversality. Conversely such a spacelike projection has a timelike orthogonal line. All other components of this Lorentzian subspace are positive definite.

If a lattice in the indicated rational structure is invariant under T and the reflection, take a primitive lattice vector on the normal line. The quantities below are unchanged by rescaling. Applying the reflection to each orbit vector and using primitivity shows

$$
m_j=\frac{2B(w,T^jw)}{B(w,w)}\in\mathbb Z\qquad(j\in\mathbb Z).
$$

The split contribution has equal positive coefficients on λ and ρ. The positive definite complement contributes nonnegative Fourier weights by orthogonal spectral decomposition. All other eigenvalues are ordinary F-roots or torsion. The F-part is fully present because the normal has nonzero rational projection onto the irreducible F-space. Thus this is a mass-two witness.

By cyclicity the original component of w is g(T)v for some rational polynomial g. The additional summand has no λ-eigenvalue. Pairing reciprocal eigenlines as in Batch 4 makes the new λ-weight exactly

$$
\frac{2}{B(w,w)}\,a_\lambda\,g(\lambda)g(\rho).
$$

The first factor is rational and has equal valuations at the two places since p splits in k. The last two factors form a nonzero relative norm and have even valuations at the inert places. The opposite parities from Lemma 3 survive. This contradicts Lemma 1, which requires both valuations to vanish. The proof handles any finite rank of the added positive definite summand because the list in Lemma 1 already allows arbitrary finite torsion.
