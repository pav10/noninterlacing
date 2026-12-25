# Salem campaign · Trace −1 and three tests for whole-orbit selection

**Decision.** Three tests fail on a fixed genuine trace −1 Salem polynomial. Finite positive moment tests, local congruences and minimality under deletion leave gaps in the argument for strict interlacing. The constructions below are separate, and none refutes the possible existence of a specially selected pair.

# Setup and common block

Let f be the monic irreducible trace polynomial of degree d of a Salem number s of trace −1. Write R = s + 1/s and let the ordinary nodes be 2 cos(2πtᵢ), with 0 < t₁ < ⋯ < t_{d−1} < 1/2. Put T = z + 1/z, F(z) = zᵈf(T). A pair G,C consists of disjoint squarefree monic integral products of real cyclotomic trace factors, with degree difference d−1. Write D(t) for the number of G angles through t minus the number of C angles through t, and S(t) for the number of ordinary angles through t.

$$
H(T)=f(T)C(T)/G(T),\qquad E(t)=D(t)-S(t).
$$

Strict alternation requires E in {0,1} everywhere. Fix t* in the first gap such that 1, the tᵢ and t* are rationally independent. Indeed, exponentiate an integral relation among 1 and the tᵢ and send one chosen unit conjugate to s by a Galois automorphism. All other selected conjugates stay on the unit circle since no inverse pair was chosen. Taking moduli kills that coefficient. Repeat for each index, then avoid the countable rational span when choosing t*.

For odd n ≥ 3 let Aₙ have angles j/n for 1 ≤ j ≤ (n−1)/2. Its reciprocal lift is (1−zⁿ)/(1−z), so it has root sum −1. The block A_{n+2}/Aₙ has degree difference one, trace difference zero, lift ratio (1−z^{n+2})/(1−zⁿ), and count

$$
\lfloor(n+2)t\rfloor-\lfloor nt\rfloor\in\{0,1\},\qquad 0<t<1/2.
$$

Take n odd and congruent to −1 modulo every previous conductor and every earlier pair of indices. Then n,n+2 are coprime to each other and to all preceding conductors. Kronecker density along the progression realizes arbitrary binary values on the list tᵢ,t* by placing each fractional part of nt on the desired side of 1−2t.

# 1. Minimality under deletion fails

For d ≥ 3 use d−1 such blocks. In block j prescribe bit one at tᵢ exactly for i ≥ j and bit one at t*. Then D(tᵢ) = i, D(t*) = d−1 and the trace difference is zero.

At each step let M be the total degree already used on both sides. Take n = p prime larger than 2(M+d+2) and include every prime up to that bound in the congruence modulus. The required bit choice still holds by Weyl’s criterion and Vinogradov’s theorem on irrational rotations along primes. Indeed any nonzero integer combination of the angles is irrational. Restricting to the fixed reduced progression by finite additive Fourier expansion adds only rational shifts to these frequencies, and the prime number theorem in progressions gives positive relative density.

The negative side Aₚ is irreducible. Each orbit of A_{p+2} has conductor m > 1 dividing p+2, hence every prime factor of m exceeds 2(M+d+2). Its degree φ(m)/2 exceeds M+d+1. Any nonempty proper selection in the block therefore has absolute signed degree greater than M+d. If it includes the negative side, subtract the missing positive degree from the full imbalance one. Otherwise sum the selected positive degrees.

In a deletion take the latest partially selected block. Earlier terms have total degree at most M, and later full blocks contribute at most d−1. Cancellation is impossible. A nonempty union of full blocks has positive imbalance. Thus no nonempty deletion preserves degree. Global minimization allowing replacements remains open.

# 2. Arbitrarily long positive moment tests

For any J ≥ 0 and positive integer B, a pair exists with D(tᵢ) = i, D(t*) ≥ B and

$$
H(T)=T+1-\sum_{j=0}^J m_j T^{-j-1}+O(T^{-J-2}),\quad m_j=\int_{-2}^2 y^j\frac{\sqrt{4-y^2}}{2\pi}\,dy.
$$

The trace difference is zero. The even moments are Catalan numbers by the beta integral and the odd ones vanish. All ordinary Hankel matrices (m_{i+j}) starting at zero within this prefix are positive definite by integration of polynomial squares.

Use the lift P̂(z) = z^{deg P}P(T). Match Ĝ/Ĉ to U = F(z)/(1+z) through K = J+2. Indeed zH = F Ĉ/Ĝ and the semicircle Cauchy transform is (T−√(T²−4))/2 = z near infinity by the Catalan expansion. Hence zH = 1+z+O(z^{K+1}) suffices.

Any integral series with constant one can be matched through K by a product of integer powers of 1−z^m for m ≤ K. Successively choose the exponent at m to correct coefficient m without changing earlier coefficients. Factor these binomials into cyclotomic polynomials normalized to constant one. Replace each occurrence of a signed factor Φₐ by the opposite sign of Φₐₚ with a distinct fresh prime p > max(K,2). This works because

$$
\Phi_{ap}(z)=\Phi_a(z^p)/\Phi_a(z)\equiv\Phi_a(z)^{-1}\pmod{z^{K+1}}
$$

with the constant-one convention. All new conductors are distinct and exceed two, so descending inverse pairs gives disjoint squarefree trace products.

Use the common blocks with n > K, leaving the prefix intact. Use blocks or their inverses with all bits zero to correct the degree. A block with one bit set and an inverse block with all bits zero correct that count by one while leaving the degree fixed. Reverse signs for a negative change. Repetition proves the claim.

The actual H has H(R) = 0. The comparison function takes value s+1 there. No convergence at R uniform in the growing degree or positivity of the full residue sequence follows.

# 3. Preserving old residues and local tests

Start with any pair G,C. Fix a prefix length K, any finite collection of rational test angles including all old orbit angles, and any finite collection of finite quotient rings of ℤ[T], for example ℤ[T]/(m,f^k). There are extensions G′ = GU, C′ = CV preserving degree difference, trace difference, D at all test angles and ordinary nodes, the Laurent expansion of H through any prescribed finite order, and every residue at an old pole. Both U and V equal one in each finite ring. Yet D(t*) increases by one. This can be iterated with the enlarged supports.

Write Pₐ(z+1/z) = zᵃ + z^{−a}. Choose b a power of two greater than K and every test denominator. For odd n use

$$
B_n(T)=P_{bn}(T)/P_b(T),\qquad \widehat B_n(z)=(1+z^{2bn})/(1+z^{2b}).
$$

These are squarefree whole-orbit products since the denominator cancels and the numerator has simple torsion roots. Their lift conductors are 4b times divisors of n greater than one. Thus coprime indices give disjoint products avoiding all old orbits. In each finite ring the sequence on odd indices is periodic since

$$
B_{n+2}=P_{2b}B_n-B_{n-2},\qquad B_{-1}=B_1=1
$$

is invertible on consecutive pairs. Choose h even divisible by twice every period in the odd-index parameter and by every test denominator. Then for n ≡ 1 modulo h, Bₙ is one in all the rings and exactly one at all test traces, since P_b is nonzero there and P_{bn} agrees with it.

Take N,M ≡ 1 modulo h and put

$$
U=B_{N+h}B_M,\qquad V=B_N B_{M+h}.
$$

The four indices may be chosen pairwise coprime. Each pair differing by h is coprime. After choosing N, for each prime dividing N(N+h) exclude the two residue classes 0,−h for M. These primes are odd and coprime to h, so CRT leaves a progression. The degrees agree, and the lift ratio agrees with one through K, which can be taken as large as needed. Since U and V equal one at all old roots, H times V/U has unchanged old pole residues.

The count of P_{bn} through t is floor(2bnt+1/2). Thus the change of count equals

$$
\Delta_N(t)-\Delta_M(t),\quad \Delta_n(t)=\lfloor 2b(n+h)t+1/2\rfloor-\lfloor 2bnt+1/2\rfloor.
$$

At rational test points these increments agree since 2bht is integral. At each ordinary node choose both increments to be the lower of their two possible values. At t* choose the upper for N and the lower for M. All choices are open nonempty fractional-part conditions since 2bht is irrational at these angles. Kronecker density in the successive progressions gives the choices. This completes the proof.

**Limit.** All three arguments hold with f fixed, so every restriction on its own trace field remains unchanged. The third preserves evaluations in the listed rings, not the complete factorization of the enlarged G and C modulo p. No assertion is made about tests whose required length depends on the final padding degree. The remaining problem is to select a pair with control at every newly introduced orbit, or justify an exchange that achieves it. See the [explicit restricted gap](exact-node-matching-and-a-quantitative-obstruction-between-nodes.md).
