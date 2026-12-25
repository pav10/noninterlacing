# Salem campaign · 16b · Polylogarithmic coefficient bounds by reverse Minkowski

**Consequence for integral polynomial approximation.** The all-sublattice estimate in [16a](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md) replaces a power of dimension by a power of its logarithm in the bound for the maximum coefficient. It applies to every translate of the relevant lattice.

# 1. A covering lemma in the ambient coordinates

Let Λ be a lattice of rank a in ℝᴺ, V its real span. Assume every positive-rank sublattice W of its intrinsic dual has

$$
\operatorname{covol}W\ge\exp(-s\,\operatorname{rank}W).
$$

Then every x ∈ V is within maximum-coordinate distance

$$
C e^s\log(2a)\sqrt{\log(2N)}\tag{1}
$$

of a vector of Λ. Here and below C can be an absolute constant. This bounds the maximum ambient coordinate, not the Euclidean covering radius.

**Proof.** We use the Gaussian form of the reverse Minkowski theorem of Regev and Stephens-Davidowitz, [A Reverse Minkowski Theorem](https://arxiv.org/abs/1611.05979). In the normalization needed here a rank-a lattice with all sublattices of covolume at least one has sum of exp(−πu²‖y‖²) over its nonzero vectors at most 1/2 for u ≥ C₀ log(2a). Apply it to exp(s) times the intrinsic dual. With σ = C₀ exp(s) log(2a), Poisson summation in V shows that for every translate Λ+v inside V,

$$
\frac{\sigma^a}{2\operatorname{covol}\Lambda}
\le \sum_{w\in\Lambda+v}\exp(-\pi\|w\|^2/\sigma^2)
\le\frac{3\sigma^a}{2\operatorname{covol}\Lambda}.
$$

Give w on Λ−x probability proportional to the displayed Gaussian weight. If e is the orthogonal projection of a standard coordinate vector onto V, its length is ≤ 1. Completing the square and comparing translated Gaussian sums gives

$$
\mathbb E\exp(t\langle w,e\rangle)\le3\exp(t^2\sigma^2/(4\pi)).
$$

Optimizing t on the two sides yields probability at most 6 exp(−πu²) of exceeding σu in absolute value. A union bound over N coordinates proves (1).

# 2. Arbitrary integral input and a common factor

Let P be a nonzero integral polynomial of degree m. Choose t ≥ 2 free multiplier positions and put β = b(P,t)/t as in [16a](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md). For any T > β minimize

$$
b(PG,t-g)+Tg
$$

over primitive integral G of assigned degree 0 ≤ g ≤ t. Then a = t−g ≥ 1. Put A = PG. From 16a,

$$
g\le b(P,t)/T,\quad b(A,a)/a\le\beta,\quad s(A,a)\le 2T.
$$

Here G has both end coefficients nonzero. If an end were zero, drop it, shifting out a monomial if necessary. By concavity, increasing the free length by one costs at most b(A,a)/a ≤ β, smaller than the saving T. Thus the assigned and true degrees agree.

By (1) the lattice L(A,a) has maximum-coordinate covering radius in its span at most

$$
R=C e^{2T}\log(2a)\sqrt{\log(2(m+t))}.\tag{2}
$$

It is therefore generated over the integers by its vectors of maximum coefficient at most 2R. Join zero to an arbitrary lattice point by a segment in the span, subdivide in maximum norm at mesh η and approximate each node within R by a lattice point, retaining the endpoints. The consecutive differences sum to the endpoint and have maximum norm ≤ 2R+η. Take η small enough that no integer lies in (2R,2R+η].

Consequently any polynomial dividing every such small integral multiple of P in the given width must divide PG. Conversely the greatest common divisor of the small vectors within L(A,a) is exactly PG up to sign, since they generate a lattice containing PG itself.

# 3. Integer coefficients prescribed at both ends

Assume additionally that P is monic with unit constant and β < log 2. Every successive Gram–Schmidt length of the A shifts is at least M(A), being the norm of A times a real monic polynomial. Thus log M(G) ≤ β−log M(P). Choose the sign of G to make A monic. Both ends are units since the modulus of each is bounded by M(A) < 2.

For any l ≥ 1 and any integer list v of l coefficients divided between the two ends of width m+t+l, there exists an integral Q divisible by A realizing v with

$$
\boxed{\qquad \|Q\|_{\rm coeff,\infty}
\le e^{\beta l}\|v\|_2+R.\qquad}\tag{3}
$$

Indeed, the real least-norm lift has Euclidean norm at most exp(βl)‖v‖₂ by the singular-value proof in [15e, §3](15e-integer-multiples-with-prescribed-coefficients-at-both-ends.md). There is also some integral lift by triangular solution using the two unit ends. The differences of integral solutions form a shifted copy of L(A,a). Subtract from an integral lift a vector in that kernel approximating its difference from the real lift by (2). More generally, **every** compatible real lift is rounded in maximum norm with error at most R. For nonunit ends this last assertion still holds for lists admitting an integral lift when A has nonzero end coefficients.

# 4. Salem application

Let F have degree d and Salem root exp L. Let H = log d, h = log H. Assume L = O((h/H)³), r ≍ H/h, and fix K > 1. Apply the theorem to P = Fʳ with

$$
t\sim Kdr^2 H,\qquad T=1.
$$

The volume bound in [15a, §5](15a-a-common-recurrence-for-all-small-dual-vectors.md) gives β ≤ 1/(2K)+o(1), so all the hypotheses hold. Thus with an additional monic factor G with unit constant and log M(G) ≤ 1/(2K)+o(1), the entire integral lattice of multiples of FʳG in width rd+t is generated by vectors with

$$
\|Q\|_{\rm coeff,\infty}\ll H^{3/2}.
$$

Its rank is at least (1−1/(2K)−o(1))t. This is an integral generation assertion, not just a dimension count. For any fixed l = O(h), any prescribed l entries of size at most a fixed power of H, split at the two ends, are attainable in the enlarged width with all coefficients bounded by a fixed power of H. In particular the two extreme coefficients may be chosen independently in {1,−1}.

The output retains the extra factor G. This matters for any attempted use of forced powered factors. The theorem does not give arbitrary coefficient classes in the unpadded lattice.
