# Salem campaign · 15e · Integer multiples with prescribed coefficients at both ends

**Prescribing ends of a short integral multiple.** This is an unconditional application of the common-recurrence theorem [15a](15a-a-common-recurrence-for-all-small-dual-vectors.md). Its input is just a Toeplitz volume bound. It does not assume a pre-existing thin generating family of short multiples.

# 1. Statement

Let P be monic integral of degree m with constant term ±1. Take t ≥ 4 free positions and a total of l ≥ 0 further free positions, split in any way between the two ends. Use b(P,t) and L(P,t) as in [15a](15a-a-common-recurrence-for-all-small-dual-vectors.md). Suppose

$$
\beta=b(P,t)/t\le1/8.
$$

For any prescribed list v of l integer coefficients at these two ends in width m+t+l, there is an integral multiple Q of P in this width realizing v, with

$$
\|Q\|_2^2\le e^{2\beta l}\|v\|_2^2+\tfrac14 e^4 t^2.\tag{1}
$$

One additional factor G of degree g ≤ b(P,t), monic integral with constant ±1, works simultaneously for all the prescribed lists, in the sense that all the realizations in (1) can be taken divisible by PG. There are also t−g independent multiples of PG of degree below m+t with Euclidean norms ≤ e²t. If β ≤ 1/8 then G is reciprocal up to sign.

# 2. Choosing the extra factor

Among primitive nonzero integer polynomials G of assigned degree 0 ≤ g ≤ t, including the constant one at assigned degree zero, minimize

$$
b(PG,t-g)+g.
$$

A minimum exists. Indeed each b is the logarithm of the square root of a positive integer, by the integral Gram matrix. At the minimum g ≤ b(P,t) ≤ t/8. There are no artificial zeros at either endpoint, since removing them and reducing the assigned degree by one would raise b by at most b(PG,t−g)/(t−g) ≤ 2β < 1, by concavity.

In fact b(PG,t−g)/(t−g) ≤ β directly from b(PG,t−g) ≤ βt−g. Every Gram–Schmidt length is at least M(PG), since it is the coefficient norm of PG times a monic real polynomial. Thus log M(G) ≤ β−log M(P) ≤ 1/8. Both the first and last coefficients have absolute value below two and are nonzero, so taking the sign to make G monic gives a unit constant term. By Smyth's lower bound for a nonreciprocal irreducible polynomial other than X, every factor of G is reciprocal up to sign, since exp(1/8) is below the plastic number.

Write a = t−g. For any primitive J of assigned degree j ≤ a, the assigned product GJ is primitive by Gauss's lemma. Minimality shows

$$
b(PG,a)-b(PGJ,a-j)\le j.
$$

Consequently [15a, §4](15a-a-common-recurrence-for-all-small-dual-vectors.md) gives shortest dual length at least exp(−2) for L(PG,a). Banaszczyk's Euclidean transference bounds give last successive minimum ≤ e²a and Euclidean covering radius ≤ e²a/2, as claimed for independent multiples and as needed below.

# 3. Simultaneous endpoint prescription

In the lattice L(PG,a+l), let π extract the prescribed l coordinates. Its image is ℤˡ by triangular solution for the two ends of the multiplier, since PG has two unit ends. Its kernel on the lattice is precisely L(PG,a) shifted by the number of prescribed low positions. This is also the full lattice in the kernel relative to the given lattice. For l > 0 the nonzero singular values of π on the real shift span have product

$$
\exp(b(PG,a)-b(PG,a+l))\ge\exp(-\beta l).
$$

Indeed, project a lattice basis extending a kernel basis orthogonally off the kernel. The projected volume is exp(b(PG,a+l)−b(PG,a)), and its image is a basis of ℤˡ of volume one. Concavity and the average bound imply the inequality. Since π is a contraction, every nonzero singular value is at least the product. The real least-norm preimage of v therefore has norm at most exp(βl)‖v‖₂.

Choose any integral preimage of v. Its difference from the least-norm one lies in the real kernel. Subtract a kernel lattice element within the covering radius of this difference. Orthogonality and the covering bound give (1). For l = 0 the zero vector suffices.

# 4. Consequence for Salem polynomials

Let P = Fʳ for a degree-d Salem polynomial F with L = log λ ≍ (log log d / log d)³ and r ≍ log d / log log d. Take t ∼ K d r² log d with any fixed K > 4. Then [15a, §5](15a-a-common-recurrence-for-all-small-dual-vectors.md) gives β ≤ 1/(2K)+o(1). Thus g ≤ (1/2+o(1)) dr² log d and log M(G) ≤ 1/(2K)+o(1).

In particular one may prescribe both unit end coefficients and O(log d) adjacent coefficients. For example any l ≤ 4 log t with entries in {0,1,−1} is allowed with norm O(t) in (1), since β ≤ 1/8. This produces monic multiples with either choice of unit constant and prescribed gaps under full coefficient integrality. It gives no small alphabet bound on the intervening coefficients. Their permitted size is too large for the earlier ternary criterion.
