# Salem campaign · Batch 5c · Sharp jumps with near-shift or modular constraints

**Two tests of which arithmetic assumptions matter.** Put H = log d, h = log H, g = (h/H)³, m = d² and W = mg. Throughout Z denotes the sum of q to the power R = ‖x‖² on the indicated kernel and θ denotes the corresponding sum on ℤ. The first example has exact consecutive unimodularity. The second keeps all but one equation under a shift and shows that zeros can approach the positive axis at angle of order 1/W. Both tests are at q asymptotic to g/2. Neither is an algebraic-unit counterexample.

# 1. Every consecutive set of d columns is a lattice basis

Let f = 100d log m = o(W), D = m². Define q₋,q₊ by log θ(q₋) = g and log θ(q₊) = g+2f/m. These exist uniquely by monotonicity and both are asymptotic to g/2 by log θ(q) = 2q+O(q²).

Write v₀ = e₁, v₁ = e₂, vᵢ₊₂ = Dvᵢ₊₁+vᵢ in ℤᵈ. Construct a d by m matrix A in d blocks. Block r, starting at column rd+1 for r from 0 to d−1, consists of

$$
v_{2r},\ v_{2r+1},\ e_3+b_{rd+3}e_1,\ \ldots,\ e_d+b_{rd+d}e_1 .
$$

Take the bⱼ independent integers uniform from 0 through ⌈exp(jg+f)⌉. Every consecutive d columns contain two consecutive v’s with determinant ±1 in their first two coordinates, and exactly one column for each remaining coordinate. This proves unimodularity. The integer kernel is saturated of rank m−d.

**Upper estimates.** Relations supported on the v’s correspond exactly to polynomial multiples of X²−DX−1 by the recurrence and independence of the first two vectors. Their coefficient norm is at least D−2 if nonzero, by the reverse triangle inequality on the three shifts of a nonzero integer cofactor. Their total nonzero weight at q₊ is at most

$$
q_+^{(D-2)^2/2}\theta(\sqrt{q_+})^{2d}=o(1).
$$

For any other fixed vector x let j be the last position of a nonzero digit on a random column. Conditioning on the remaining random parameters gives Pr(Ax = 0) ≤ exp(−jg−f), since the first row determines bⱼ. There are at most j+2d available sites. Summing the Gaussian weights at q₋ bounds the total expected weight of these relations by m exp(−f+2dg) = o(1). At q₊ the part with j < m/4 is at most m exp(−f/2+2d(g+2f/m)) = o(1).

For j ≥ m/4 the expected weight restricted to 0 < R < W/32 is at most

$$
e^{-W/4-f}10^{W/32}\theta(q_+/10)^m=o(1),
$$

since m log θ(q₊/10) ∼ W/10, and the bound on Pr(Ax = 0) already applies to every vector in this range with no sum over its last index necessary. Markov gives a realization with Z(q₋) = 1+o(1) and nonzero weight below W/32 at q₊ equal to o(1).

**Lower estimate.** For independent Gaussian integer coordinates at q₊, the characteristic functions are nonnegative by θ(q₊) < 2, making zero a largest atom of the image by Fourier inversion. With probability at least 1/2 the coefficient ℓ¹ norm is at most m by its first moment. The number of images on this set is at most exp(W+f+10d log m). Indeed the first row entries are bounded by 3 exp(W+f), the second by (D+1)²ᵈ, and the rest by one. Counting integer coordinate possibilities proves the estimate, with the same argument giving exp(kg+O(d log m)) for a prefix of k positions under the same norm bound. Hence

$$
Z(q_+)\ge \tfrac12\theta(q_+)^m e^{-W-f-10d\log m}>2.
$$

At a crossing q₀ between q₋ and q₊ with Z(q₀) = 2, half the probability is at the origin and 1/2−o(1) is at R ≥ W/32. This gives variance at least a constant times W². An upper bound O(W²) throughout [g/4,g] follows by integrating the tail bound Pr(R ≥ t) ≤ 2⁻ᵗ θ(2q)ᵐ, using the trivial bound one for t ≤ CW. All the parity addition identities apply. Exact shift closure fails since shifting the relation v₂−Dv₁−v₀ by one position introduces a nonzero third coordinate. This construction is from the parity-coset assignment.

# 2. A sliding convolution with a single lost equation

Choose a prime p between exp W and 2 exp W. For a uniform nonzero residue a modulo p put

$$
D_a=\left\{x:\sum_{i=0}^{m-1}x_i a^i=0\bmod p\right\}.
$$

Choose balanced integer lifts bᵢ of aⁱ through index m+d−2, increasing b at index d−1 by 3dp. Form Aⱼᵢ = bᵢ₊ⱼ with 0 ≤ j < d and 0 ≤ i < m. Put K = ker over the integers of A. The first d columns after reversal are strictly diagonally dominant, so K is saturated of rank m−d, and K lies in Dₐ by reduction of the first row.

Shifting one step right a vector in K with last coordinate zero preserves the first d−1 equations. The last can be made genuinely independent by choosing the final lift b at index m+d−2 either unchanged or increased by p. On the first m−1 columns the old d rows are independent, and the first d entries determine any combination that could give the new row. Hence at most one of the two choices is dependent. An independent last equation fails on some rational null vector and, after clearing denominators, on an integer one. The congruence kernel Dₐ instead has complete shift closure, but has finite index and is unsaturated.

**Upper bound.** Every vector not identically zero modulo p gives a nonzero polynomial of degree less than m. It vanishes at the random a with probability at most m/(p−1). Thus

$$
\mathbb E_a(Z_{D_a}(q)-1)\le \frac{m}{p-1}\theta(q)^m+\theta(q^{p^2})^m-1\le\exp(2mq-W+o(W))
$$

uniformly for q in [g/4,g]. Apply Markov with multiplier W² on an equally spaced grid of ⌈W⌉+1 values. The union bound and monotonicity between grid values give a single a with this exponential upper bound throughout, since 2m times the grid step is O(1). It applies also to K.

**Lower bound.** With independent binary words of Bernoulli parameter u satisfying u(1−u)=q/(1+2q), the collision probability of the two A-images is at most the partition sum on K divided by (1+2q)ᵐ. The image of the binary cube is in a box of radius Cmdp and reduces modulo p to a line. Each of at most p residues has at most (C′md)ᵈ lifts there. Cauchy–Schwarz and d log(md) = o(W) imply

$$
Z_{D_a}(q)\ge Z_K(q)\ge\exp(2mq-W-o(W)).
$$

**Variance and the complex zeros.** In either kernel take the unique crossing q₀ with Z(q₀) = 2. The bounds give q₀ ∼ g/2 by evaluating them on either side of g/2 at fixed small relative offsets. For every sufficiently small fixed real t,

$$
\log\mathbb E(e^{tR}\mid X\ne0)=\log(Z(q_0 e^t)-1)\le W(e^t-1+o(1)).
$$

Positive and negative t give exponential concentration of R/W at one conditional on a nonzero vector, by exponential Markov. For clarity, for every fixed C and either kernel, the conditional variables exp(CR/W) are uniformly integrable. Indeed for any fixed sufficiently small t > 0 and large W, the expectation on R > BW is bounded by exp(W(eᵗ−1+o(1)−tB/2)) by the last estimate.

Thus the unconditional law of R/W converges in moments to two equal atoms at zero and one. Also

$$
\operatorname{Var}_{q_0}R\sim W^2/4,\qquad Z(q_0 e^{z/W})\longrightarrow1+e^z
$$

locally uniformly in complex z. Uniformity follows by splitting off the exponentially small tails just bounded and using uniform continuity on the remaining bounded range of R/W. The series are analytic throughout each fixed compact disk for large W. Rouché’s theorem on small circles around iπ now gives a zero at q₀ exp((iπ+o(1))/W). This sliding construction came from the zero-free sector assignment.

**Decision.** Neither consecutive unimodularity nor preservation of all but one shift equation, even with saturation, suffices. The exact congruence example handles the distinct case of full shift closure without saturation. These are counterexamples to enlargements of the class. They do not prove that the same variance is possible or impossible for a nontorsion irreducible polynomial.
