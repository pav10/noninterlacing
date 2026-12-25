# Salem campaign · Prime ideal concentration and a uniform obstruction

**Stopping decision.** The trace norm test needs exceptional concentration at a single prime power. The following genuine Salem fields avoid it uniformly. Their generators tend to the plastic number, so the possibility of forcing concentration using Mahler measure tending to one remains open.

# Required concentration

Let λ be Salem of degree 2n, L = log λ, t = λ + λ⁻¹ and k = ℚ(t). For q = pʳ let B(q) be the sum of residue degrees f of prime ideals of k above p with f dividing r. Count each ideal once, including ramified primes. Write Cⱼ(z+z⁻¹) = zʲ+z⁻ʲ.

Since C_q(X) ≡ X^q modulo p, each counted ideal divides C_q(t) − t. This integer of k is nonzero, below exp(qL) at the distinguished embedding and bounded in absolute value by four elsewhere. Thus

$$
B(q)\log p\le(n-1)\log4+qL.\tag{1}
$$

Put g = (log log n / log n)³. Contradicting L ≤ Cg for fixed C > 0 requires B(q) log p > (n−1) log 4 + Cqg. Since B(q) ≤ n this implies q/log q < n/(Cg), hence q ≪_C n log n/g and B(q) ≫_C n/log n. Nonnegative weighted sums of (1) yield at most the best individual lower bound.

Expanding prime ideal powers gives ψₖ(Y) = Σ_{pʳ≤Y} B(pʳ) log p. Even an asymptotic ψₖ(Y) ∼ Y in the relevant range would only give a weighted average of 1+o(1). The formal unramified splitting type (1,n−1) at every prime reproduces the ordinary ψ(Y) exactly up to Y < 2^{n−1}, with B(q) = 1 throughout. This is a numerical illustration only.

# Actual Salem fields with B(q) ≪ √q uniformly

For even N tending to infinity put

$$
P=X^3-X-1,\quad P^*=1-X^2-X^3,\quad H_N=X^NP+P^*.
$$

The plastic number θ is the only real root of P, and the other two have squared modulus 1/θ by their product. For 0 < u < 1, Rouché on the unit circle gives exactly one exterior root of XᴺP + uP*. By continuity H_N has at most one. Since H_N(θ) < 0 it has one real root λ_N > θ, tending to θ by evaluation at every fixed x > θ. Reciprocity supplies its inverse and all remaining roots have modulus one.

The minimal polynomial F_N of λ_N contains its inverse, since otherwise the absolute constant term would equal λ_N strictly between 1 and 2 for large N. The degrees tend to infinity by finiteness of bounded-degree monic integral polynomials with roots bounded by 2 and λ_N tending to θ strictly from above. Thus these are eventually Salem numbers. Write F_N = Xⁿ f_N(X+X⁻¹) with trace polynomial f_N.

**Multiplicity.** Multiplication by t on the ring of integers of k modulo p has characteristic polynomial f_N modulo p by using an integral basis. Filter each prime ideal component by powers of the prime ideal. A prime of degree f and ramification index e gives e successive copies of its residue field, on each of which the characteristic polynomial has as roots the f images of the reduced t with repetitions. For f dividing r all these roots belong to the field of q elements. Thus B(q) is at most the total multiplicity of roots of f_N in this field, with no restriction on the index of ℤ[t].

Each such root y gives two roots with multiplicity of X²−yX+1, hence of H_N, with z^q = z or z⁻¹. We need only count roots in the groups of orders q−1 and q+1.

Over every prime field P and P* are coprime since P+P* = −X(X+1) and P(0) = P(−1) = −1. A root of multiplicity m in H_N contributes at least m−1 to the multiplicity in

$$
XP H_N'-(NP+XP')H_N=XP(P^*)'-(NP+XP')P^*.
$$

This polynomial has degree at most six and constant term N. If p divides N its coefficient of X is 1. Thus m ≤ 7 in all characteristics.

**Distinct roots.** For h = q−1 or q+1 put J = ⌈√h⌉. Two among the J+1 residues jN modulo h for 0 ≤ j ≤ J lie in the same one of J equal subintervals of [0,h). Thus some 1 ≤ b ≤ J and |a| ≤ √h satisfy bN ≡ a modulo h. Every root z of H_N with zʰ = 1 therefore satisfies

$$
z^a=(-P^*(z)/P(z))^b.
$$

Clearing denominators gives a nonzero polynomial of degree at most |a|+3b. It is nonzero because the rational function on the right has a pole away from zero and infinity. This proves B(q) ≪ √q uniformly, using the multiplicity bound.

Consequently the largest lower bound obtainable from (1) on these fields is

$$
\sup_{q=p^r}\frac{(B(q)\log p-(n-1)\log4)_+}{q}\ll\frac{(\log n)^2}{n}=o(g).
$$

Indeed positivity requires √q log q ≫ n, hence q ≫ n²/(log n)². Apply monotonicity of log q / √q in that range.

# Simultaneous absence at small norms

For a cutoff Y tending to infinity choose N twice the product of p(p^{2f}−1) over prime powers pᶠ ≤ Y. On nonzero elements of the field of p^{2f} elements, H_N reduces to P+P* = −X(X+1). The only possible root −1 is simple since p divides N and H_N′(−1) ≡ 1 modulo p. Since N is even, X+1 divides H_N over the integers and the quotient has no roots in that finite field. The Salem factor divides this quotient. A trace prime of residue degree f over p would put the reduction of λ_N in this field by its quadratic equation, a contradiction.

Here log N = O(Y) by the Chebyshev estimate for primes, with f ≥ 2 contributing O(√Y (log Y)²). Since 2n ≤ N+3 these fields have no prime ideals of norm ≤ c log n for some absolute c > 0.

# Pooling many primes with a sparse polynomial

Choose one qₚ = pʳ per selected prime. Suppose an integral nonconstant Q vanishes modulo p throughout the field of qₚ elements for each p and Q(t) ≠ 0. Put R(z) = Q(z+z⁻¹) = Σ aᵢz^{uᵢ} with s nonzero terms, exponent span D and circle supremum H. The norm gives

$$
\sum_p B(q_p)\log p\le n\log H+(D/2)L.
$$

Indeed the selected ideals divide Q(t) and z^{D/2}R(z) is polynomial, bounded by H in the disk. Evaluate at λ⁻¹ and use symmetry.

Select one nonzero coefficient aᵢ. Primes dividing it have total log weight ≤ log H by Fourier inversion. For every other selected prime, R vanishes on the multiplicative group of the field of qₚ elements. Grouping exponents modulo qₚ−1 gives the zero polynomial in characteristic p, since the resulting degree is below the number of roots. Hence qₚ−1 divides a nonzero difference uᵢ−uⱼ. Each divisor specifies at most one underlying prime. With τ the divisor function this gives

$$
\sum_p\log p\le\log H+(s-1)\max_{1\le j\le D}\tau(j)\log(D+1).
$$

Suppose s = n^{o(1)} and every B(qₚ) ≤ n^{1−δ} for fixed δ > 0. The first term after multiplication by n^{1−δ} is absorbed by n log H. By the classical divisor bound τ(j) = j^{o(1)} the remainder is o(n) for D ≤ n² and o(Dg) for D > n². Parseval gives H ≥ √2 from symmetry and nonconstancy. Hence this test cannot contradict L ≤ Cg for any fixed C > 0 using the indicated bounds. The argument leaves open a polynomial chosen to vanish only on specific residues instead of the entire finite field.

**Credits and limits.** The distribution, Salem-family and pooling assignments supplied the average test, finite avoidance construction and sparse polynomial bound. Review added the uniform square-root estimate, multiplicity proof and logarithmic norm cutoff. None proves an unrestricted improvement over Dobrowolski.
