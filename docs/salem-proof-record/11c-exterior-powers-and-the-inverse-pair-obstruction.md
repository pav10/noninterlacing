# Salem campaign · 11c · Exterior powers and the inverse-pair obstruction

**Result.** Replacing tuples by unordered subsets saves dimension. The exterior-power comparison below still cannot improve the order of Dobrowolski's inequality. For reciprocal polynomials the elementary estimate gives no positive comparison at any fixed positive multiple of that order, uniformly over all subset sizes at least two.

# 1. The exterior determinant

Let F be monic integral with distinct nonzero roots, of degree d, with distinct roots also after powering by each prime in a finite set. Let Fₚ be the polynomial on the powered roots. Write H = log d, h = log H, T = H/h, L = log M(F). For an integral monic G of degree m ≤ N, let U(G) be the rank m lattice of coefficient functionals of the remainder modulo G on polynomials of degree below N. It is primitive by the identity on the first m monomials. Write W(G) for its Euclidean covolume.

For integer 2 ≤ k ≤ d put

$$
M=\binom dk,\qquad b=\binom{d-1}{k-1},\qquad R=\lfloor(N-1)/d\rfloor.
$$

Take N ≥ d. The basis of polynomials XˡFⁱ, 0 ≤ l < d, id+l < N, is integral unitriangular. Call i its layer and use the corresponding dual basis of functionals. Layers i below R have d entries, layer R has between 1 and d. The prefix of layers i < j spans U(Fʲ) for j ≤ R.

In the k-th exterior power of the dual, use as central rows all basis wedges whose layer sum is less than a positive integer t. Denote their span over the integers by J. Use as additional rows integral bases of the exterior powers of U(Fₚ), one block per prime. Assume all these rows are independent. Thus q = t/k ≤ R when any prime is present.

**Divisibility.** Each additional row lies in J plus pᵗ times the ambient lattice. Indeed the individual coordinate of a remainder functional at XˡFⁱ is divisible by pⁱ, by F ≡ Fₚ modulo p. Taking minors multiplies these powers. Hence the combined covolume is at least the product of p to power tM over the primes, by subtracting combinations of central rows and using the integral minors of the remaining independent rows.

**Archimedean cost.** Let cᵢ be the number of central basis wedges containing a specified label in layer i. This is independent of that label and decreases weakly with i, by exchange. Then

$$
\log\operatorname{covol}J=\sum_{j=1}^R(c_{j-1}-c_j)\log W(F^j).
$$

Indeed orthogonalize in order of increasing layer. Each replacement in a wedge adds only lower layer sums or lexicographically earlier wedges of the same sum. The volume is the product of the orthogonalized lengths with exponents cᵢ. The full product is one, so the prefix products telescope as claimed. Each additional block has covolume W(Fₚ)ᵇ since each singular value occurs b times in the product of k-fold singular values.

We use the ordinary estimates

$$
\log W(F^j)\le \tfrac12 dj^2\log N+jNL,\qquad
\log W(F_p)\le \tfrac12 d\log N+NpL.
$$

For the first, Hasse evaluations of orders 0 through j−1 at each root span the same row space as the remainders. Their initial square minor is the confluent Vandermonde, of absolute determinant equal to the absolute discriminant of F raised to j²/2. This follows also by evaluating on XˡFⁱ for i < j, where the diagonal factors are ordinary Vandermonde matrices weighted by the i-th powers of F′. Thus the remainder volume is at most the product of evaluation row norms. Order i costs at most √N times Nⁱ times max(1,|α|)ᴺ. Summing yields the claim, and the second estimate uses j = 1 for Fₚ.

Define

$$
B=b^{-1}\sum_{j=1}^R j^2(c_{j-1}-c_j).
$$

Writing s for the number of primes, the relaxed comparison after dividing by db, dropping the central radial cost only when testing the strongest possible lower bound, and using log N ≥ H, has the following necessary condition for the standard argument to give a lower bound greater than a trial value x > 0.

$$
q\sum_p\log p>\tfrac12(s+B)H+(N/d)x\sum_p p.\tag{1}
$$

In fact volume submultiplicativity bounds the combined volume by the product of the block volumes. The full comparison includes the nonnegative central term proportional to x and log N in place of H, so failure of (1) excludes a lower bound greater than x by these estimates.

# 2. A lower bound on the derivative cost

Let bᵤ count k-subsets of the N labels with sum of layers u. The complement of J has dimension Σ over u ≥ t of bᵤ, hence this sum is at least sM. For q ≥ 1 we claim

$$
B\ge\frac9{64}q^2\frac{b_t}{M}.\tag{2}
$$

Denote layer sizes by mⱼ and occupancies of a subset I by nⱼ. For j ≥ 1 the difference cⱼ₋₁−cⱼ counts the (k−1)-subsets avoiding a chosen pair of labels in layers j−1 and j, with layer sum t−j. Indeed replacing the first label by the second crosses the cutoff precisely then. Averaging over the two specified labels gives

$$
c_{j-1}-c_j=\sum_{I:\,\operatorname{sum} I=t}
\frac{n_j(I)}{m_j}\left(1-\frac{n_{j-1}(I)}{d}\right).
$$

For any such I the adjacent products sum to at most k²/4 by separating even and odd layers, and

$$
\sum_{j\ge1}(2j-1)n_j n_{j-1}
=\sum_{j\ge0}j n_j(n_{j-1}+n_{j+1})\le kt,
$$

taking absent layers as zero. Thus the sum of j nⱼ(1−nⱼ₋₁/d) is at least t−kt/(2d)−k²/(8d) ≥ 3t/8. Cauchy gives a lower bound 9t²/(64k) when j is replaced by j². Use mⱼ ≤ d and db = kM to obtain (2).

# 3. The distribution of layer sums

Assume q → ∞ and put μ = R−q. We have the following alternatives with absolute implicit constants.

$$
\begin{array}{ll}
\mu\ge R/16:& B\gg q^3,\qquad B\gg q^4\text{ if }k\ge3,\\
\mu<R/16:& B\gg q s.
\end{array}\tag{3}
$$

In the first case choose k distinct residues l among the d possible residues in XˡFⁱ. In the complete layers each residue independently accepts every index 0 through R−1. In increasing residue order assign the first k−2 indices a fixed mix of floor and ceiling of q so their sum differs from (k−2)q by at most one. The last two indices have at least a constant times q choices giving the required total, since q and R−1−q are both bounded below by a constant times q. For k ≥ 3 instead leave three indices free. The first two of these can vary in a sufficiently small fixed proportional neighborhood of q and the third then lies in the permitted range. This gives bₜ at least a constant times Mq or Mq² respectively. Now use (2).

For the second case, bᵤ is nonincreasing beyond kR/2. Here is a proof including a partial last layer. Each residue gives one string of layers 0 through l′ with l′ equal to R or R−1. On its orthonormal basis let

$$
E e_i=\sqrt{(i+1)(l'-i)}\,e_{i+1},\qquad D=E^*.
$$

Use zero at the end of the string. Direct computation gives [E,D]eᵢ = (2i−l′)eᵢ. Extend both as derivations to the exterior power, retaining adjointness. On the subspace of sum u and fixed numbers of entries per string, the commutator is scalar with eigenvalue 2u minus the sum of the string lengths l′ counted with these numbers. It is positive for u > kR/2. Since its quadratic form is the squared norm of D minus the squared norm of E, D is injective there and lowers the sum by one. This proves the monotonicity.

Let J₀ = ceil(4(μ+1)), at most R/2 for large R. In a subset of sum at least t+J₀ the sum of deficits from layer R is at most kμ. At least 7k/8 entries therefore have layer at least J₀. Each such entry can be moved down between 1 and J₀ layers to any vacant label, with at least J₀d−k ≥ 3J₀d/4 choices. The result has sum at least t. From each possible result there are at most dkμ inverse moves, by summing the available upward distances times d. Counting edges shows that at most half of all subsets of sum at least t have sum at least t+J₀. By monotonicity

$$
sM\le\sum_{u\ge t}b_u\le2J_0 b_t.
$$

Since J₀ = O(q), this proves the second case of (3).

# 4. The ceiling

Test (1) with x = c T⁻³ for any fixed c > 0. Remove primes for which q log p ≤ (N/d)xp, retaining the strict inequality if it held and preserving independence. Since q ≤ R < N/d, all primes left satisfy p ≤ H⁴ for large d. At least one remains, so (1) gives q ≫ T. The second case of (3) is now impossible since log p ≤ 4h. In the first case (1) gives

$$
s\gg q^2 T,\qquad s\gg q^3T\quad(k\ge3).
$$

The prime number theorem gives Σ p ≫ s² log s. Thus (1) and N/d > q imply x ≪ 1/s ≪ T⁻³, with an absolute constant independent of the fixed c once d is sufficiently large. For k ≥ 3 the stronger estimate is x ≪ T⁻⁴, impossible for every fixed c.

For k = 2 and reciprocal F with no roots ±1, each powered grid supplies d/2 independent vectors

$$
v(z)\wedge v(z^{-1}),\qquad v(z)=(1,z,\ldots,z^{N-1}).
$$

Here z ranges over one member of each inverse pair. The vectors are part of an exterior basis of the complexified child space. Entries are differences of powers depending only on the column index difference. The vectors from all primes therefore occupy a single space of dimension at most N−1. Independence forces N > sd/2. Returning to (1) gives x ≪ q/s² ≪ T⁻⁵, again impossible.

**Scope.** This rules out the ordinary volume comparison for whole exterior blocks with the indicated total layer cutoff. The stronger reciprocal conclusion uses the inverse pairs and applies to Salem polynomials. Other subspaces, actual discriminant savings and arithmetic divisibility beyond the coordinatewise congruence are outside the estimate. The subset assignment developed the exterior construction, counting argument and inverse-pair obstruction.
