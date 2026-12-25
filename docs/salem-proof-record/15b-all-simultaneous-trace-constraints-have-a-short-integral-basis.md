# Salem campaign · 15b · All simultaneous trace constraints have a short integral basis

**Full joint integral basis.** For the powered factors forced on short multiples of Fʳ, the dual lattice contains a basis of the entire integral recurrence lattice at polynomially small norm, including the integral compatibility conditions between the powered orders. Here a basis means a basis over ℤ, stronger than a collection spanning over the rationals.

# 1. Statement

Let F be the degree-d minimal polynomial of a nontorsion algebraic unit α, L its logarithmic Mahler measure. Assume the p-th powers of its conjugates are distinct for p in a finite nonempty set of primes S. This always holds for a Salem number since a collision could be transported to its unique exterior conjugate. Write Fₚ for the monic polynomial on the powered roots. Put

$$
P=F^r,\quad n=N-rd,\quad G=\prod_{p\in S}F_p,\quad e=d|S|\le n,\quad
U=\min_{p\in S}\left(r\log p-\frac{(N-1)pL}d\right).
$$

Use the dual norm on integer sequences of length n from [15a, §1](15a-a-common-recurrence-for-all-small-dual-vectors.md). The sequences satisfying the G recurrence, equivalently annihilating all multiples of G of degree below n in the free coefficient coordinates, have an integral basis with each vector of dual norm at most

$$
e^2\sqrt{Ne/d}\,\exp(-U).\tag{1}
$$

Here e denotes degree, and the exponential in (1) is the usual real exponential.

# 2. All integral sequences and their representatives

The Fₚ are distinct monic irreducible polynomials of degree d and log measures pL, disjoint from F. Use the order and its rational algebra

$$
\mathcal O=\mathbb Z[X]/(G),\qquad K=\mathbb Q[X]/(G)=\prod_{p\in S}\mathbb Q(\alpha^p),\qquad \beta=X\bmod G.
$$

For v in the trace dual Oᵛ = {v ∈ K | Tr(vO) ⊂ ℤ}, the sequence yᵢ = Tr(vβⁱ) for 0 ≤ i < n is integral and satisfies the G recurrence. Conversely the first e entries of any such sequence give a unique trace functional on the power basis by nondegeneracy, so there is a unique such v. Monicity of G forces the rest of the entries. In particular this parameterizes the full lattice even when the Chinese remainder decomposition of K does not hold integrally in O.

For each v put xⱼ = Tr(vβʲ/P(β)) for 0 ≤ j < N. Then

$$
\langle x,PX^i\rangle=y_i.
$$

Thus the dual norm of y is at most the Euclidean norm of x. In the real conjugation-symmetric embedding space, with norm squared summed over all e embeddings, put

$$
w_\sigma=\frac{\max(1,|\sigma\beta|)^{N-1}}{|F(\sigma\beta)|^r}.
$$

Cauchy–Schwarz gives ‖x‖₂ ≤ √(Ne) ‖wv‖₂.

# 3. Transference

The Euclidean dual of the weighted lattice wOᵛ is the conjugate of w⁻¹O. This follows from the trace pairing and the conjugation symmetry of the weights. Conjugation is isometric. Any nonzero a in O has a nonzero component aₚ in some ℤ[αᵖ]. On those d embeddings,

$$
\prod_{\sigma\mid p}|w_\sigma^{-1}\sigma(a_p)|
=|N(a_p)|\,|\operatorname{Res}(F,F_p)|^r
 \exp(-(N-1)pL)\ge\exp(dU).
$$

Indeed |N(aₚ)| ≥ 1 and Fₚ ≡ F modulo p by Frobenius and symmetry. Thus F(αᵖ) belongs to pℤ[αᵖ] and has nonzero norm divisible by pᵈ. The arithmetic-geometric mean inequality gives shortest length at least √d exp(U) in the dual of wOᵛ.

By Banaszczyk's Euclidean transference theorem, the last successive minimum of wOᵛ is at most e exp(−U)/√d. For clarity, e independent vectors of length at most R yield a basis with each length at most eR. Use the filtration by the intersections of the lattice with their successive real spans. Each quotient is infinite cyclic. At step j choose a generator with coefficient in the j-th vector of modulus at most one, possible because the j-th vector itself belongs to the lattice. Subtract integer multiples of the earlier independent vectors to reduce each of their coefficients to modulus at most 1/2. Lifts chosen this way form a basis and satisfy the asserted bound. Applying §2 gives (1).

# 4. At the proposed scale

Let H = log d, h = log H, T = H/h. Take fixed positive constants C,A,K and assume

$$
L\le C/T^3,\quad r\sim AT,\quad N\sim Kdr^2H,\quad cT\le p\le2cT.
$$

For sufficiently small fixed c > 0, r log p = (A+o(1))H and (N−1)pL/d ≤ (2KcA²C+o(1))H, giving U ≥ (A/2−o(1))H. Taking all primes in this interval gives e of order dT/h and N = d to the power 1+o(1). The basis in (1) has lengths at most d to the power −A/2+5/2+o(1). Any fixed polynomial smallness can therefore be imposed by choosing A large first, then c small.

# 5. Consequence for all short duals

In the same parameter range fix B > 0 and let D be the common primitive recurrence for all dual vectors of norm ≤ d⁻ᴮ from [15a](15a-a-common-recurrence-for-all-small-dual-vectors.md), with g its degree. Choose A,c as in §4 so the displayed basis is within this radius. Then G divides D. Indeed evaluation by every such trace functional annihilates D by the recurrence at shift zero, forcing D(β) = 0. If F is reciprocal, reversal preserves the norm and the small vectors. The uniqueness of the minimal annihilator in [15a, §2](15a-a-common-recurrence-for-all-small-dual-vectors.md) forces D to be reciprocal up to sign.

For any polynomial R, b(R,j) ≥ j log M(R). Indeed the successive distances in Gram–Schmidt are norms of R times monic real polynomials, bounded below by M(R) by Jensen and Parseval. Take k = n−g+1 in [15a, equation (3)](15a-a-common-recurrence-for-all-small-dual-vectors.md) with divisor one. We get

$$
(n-2g+1)\log M(D)+g B H\le b(F^r,n)-(n-2g+1)rL.
$$

The initial volume estimate in 15a gives g = O(dr²) and the right side is at most (1/2+o(1))dr² H. Hence

$$
g\le (1/(2B)+o(1))dr^2,\qquad
\log M(D)\le 1/(2K)+o(1).
$$

The compulsory G has degree of order dT/h and log measure O(1/H). Both fit these allowances. Thus full integral compatibility alone gives no contradiction.
