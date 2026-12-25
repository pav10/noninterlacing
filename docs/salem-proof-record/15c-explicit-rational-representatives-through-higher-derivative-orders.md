# Salem campaign · 15c · Explicit rational representatives through higher derivative orders

**An explicit basis over the reals with rational representatives.** This construction is independent of the simultaneous lattice transference argument in [15b](15b-all-simultaneous-trace-constraints-have-a-short-integral-basis.md). It gives the higher derivative constraints with small denominators in the ambient coordinates.

# 1. Statement and dual coordinates

Let F have Salem root λ = exp L and degree d. Set P = Fʳ, N > rd, n = N−rd. Let S be a finite set of primes, and choose integers 1 ≤ sₚ ≤ r with d Σ sₚ ≤ n. Set

$$
D_p=\left\lceil4\exp((N+2d)pL/(d-1))\right\rceil.
$$

For each p, 0 ≤ l < sₚ, 0 ≤ j < d, there are independent dual vectors of L(P,n) represented by sequences vₚₗⱼ of length N with

$$
p^{r-l}v_{plj}\in\mathbb Z^N,\qquad
\|v_{plj}\|_2\le\frac{(d^2D_p+2d)\sqrt N\binom Nl}{p^{r-l}}.
$$

Their common orthogonal subspace on the original polynomial multiples Q = PR is exactly the added divisibility by the product of Fₚ to powers sₚ.

For an ambient representative v, the sequence yᵢ = ⟨v,XⁱP⟩, 0 ≤ i < n, is integral exactly when its orthogonal projection to the shift span is a dual vector, by [15a](15a-a-common-recurrence-for-all-small-dual-vectors.md). If y is integral, take an integer vector b with its first rd entries zero and determine its other entries successively by ⟨b,XⁱP⟩ = yᵢ using monicity. Then b−v satisfies the exact P-recurrence. This explains the corresponding near-integral recurrence interpretation.

# 2. One small real embedding

Put β = λᵖ. As in [15b](15b-all-simultaneous-trace-constraints-have-a-short-integral-basis.md), the degree of β is d. Consider the distinct values of sums of its powers from 0 through d−1 with coefficients from 0 to Dₚ. There are (Dₚ+1)ᵈ values in an interval of length at most dDₚβᵈ⁻¹. A difference a of consecutive values is nonzero and has modulus at most

$$
\frac{dD_p\beta^{d-1}}{(D_p+1)^d-1}
\le 2d\beta^{d-1}D_p^{1-d}
\le 2d\exp(-(N+d)pL).
$$

At every other embedding its modulus is at most dDₚ because those conjugates of β have modulus at most one. Thus |Tr(aβᵐ)| ≤ d²Dₚ+2d for 0 ≤ m < N+d.

# 3. Construction and rank

Take vₚₗⱼ to have entries

$$
v_{plj}(i)=p^{l-r}\binom il\operatorname{Tr}(a\beta^{i-l+j})
\quad(0\le i<N),
$$

setting entries with i < l to zero. These give the norms and denominator claims. For integral Q = PR,

$$
\langle v_{plj},Q\rangle
=p^{l-r}\operatorname{Tr}(a\beta^j Q^{[l]}(\beta)),
$$

using the Hasse derivative. As F(β) ∈ pℤ[β], each Hasse product term leaves at least r−l undifferentiated copies, giving an integer pairing.

For fixed p,l, simultaneous vanishing over j is equivalent to Q^{[l]}(β) = 0, since aβʲ form a rational basis and the trace pairing is nondegenerate. Thus vanishing for all the listed vectors is equivalent to divisibility by the indicated product of powered factors. Over the rationals the codimension is d Σ sₚ by coprimality and the length hypothesis. This equals the number of rational functionals, hence their matrix has full row rank over the rationals and over the reals.

At L ≤ C/T³, T = log d / log log d, r ∼ AT, N ∼ K d r² log d, and cT ≤ p ≤ 2cT, the bound is

$$
\|v_{plj}\|_2\le d^{-A+2KcCA^2+5/2+l+o(1)}
$$

for fixed l. Given B > 0 and a fixed number of layers sₚ = s, first choose A > B+s+3, then c sufficiently small. Every norm is o(d⁻ᴮ⁻¹ᐟ²) with a fixed power saving. Thus integral Q of coefficient maximum at most dᴮ pairs to integers of modulus below one and obeys every claimed divisibility. At the same time, the explicit near-integral recurrences needed on the dual side have been constructed.
