# Salem campaign · 15a · A common recurrence for all small dual vectors

**Result.** This gives an inverse theorem for short dual vectors of a polynomial lattice. At a sufficiently small radius every such vector comes from a common rational recurrence. The recurrence forces a decrease of an explicit Toeplitz determinant. Conversely any such determinant decrease constructs a short dual vector. This is independent of the Salem signature.

# 1. Normalizations

Let P ∈ ℤ[X] be nonzero of degree m. Use n ≥ 2 free coefficients. Write L(P,n) for the rank-n lattice of coefficient vectors of PQ with Q integral of degree < n, in Euclidean coefficient norm. Write

$$
b(P,n)=\log\operatorname{covol}L(P,n)
=\frac12\log\det\left(\int_{\mathbb T}|P|^2 z^{i-j}dm\right)_{0\le i,j<n},\qquad b(P,0)=0.
$$

The ambient dimension is m+n. The sequence b(P,j) is nonnegative and concave in j, and nondecreasing. Indeed the volume ratio on adjoining XʲP equals its distance from the previous columns. This distance is at least the modulus of the leading coefficient, and cannot increase when j increases, by shifting an approximant. All volumes are intrinsic in the indicated real spans.

The dual is taken inside the real span. A vector w in the dual corresponds bijectively to the integral sequence

$$
y_i=\langle w,X^iP\rangle,\quad 0\le i<n.
$$

Restricting y to any consecutive t entries gives a dual vector for L(P,t) of norm at most ‖w‖. Indeed the corresponding functional is restricted to an isometrically shifted subspace. Conversely any integer sequence of this length is a dual functional, by using the indicated columns as a basis.

For 1 ≤ j ≤ n and a primitive integral polynomial J of degree ≤ j, regard J as a list of j+1 coefficients including possible zeros at both ends. Call j the assigned degree. At prescribed j define

$$
\Delta(P,n;J,j)=b(P,n)-b(PJ,n-j).
$$

**Volume identity.** The rank-j dual sublattice annihilating L(PJ,n−j) has log covolume −Δ(P,n;J,j). To prove this, the included primal sublattice is primitive. In free coefficients it consists of multiples JQ with deg Q < n−j. This is saturated by Gauss's lemma, including when the assigned degree exceeds the true one. Extend a basis to a basis of the whole lattice. Orthogonal projection away from the sublattice sends the extra basis columns to a lattice of volume exp(Δ), by the usual volume product. Its dual is the stated annihilator.

In particular if μ is the first Euclidean minimum of the dual then Minkowski applied to this rank-j lattice gives

$$
\mu\le \sqrt{j}\exp(-\Delta(P,n;J,j)/j).\tag{1}
$$

Here the elementary cube version of Minkowski suffices.

# 2. The common annihilator

Let b = b(P,n), T > 0, and consider every dual vector of norm at most exp(−T), with its sequence y. Suppose at least one is nonzero and

$$
R=\lfloor b/T\rfloor<\lfloor(n+1)/2\rfloor.
$$

Then there is a single primitive integral G of assigned degree g, 1 ≤ g ≤ R, such that all these y satisfy

$$
\sum_{i=0}^g G_i y_{i+l}=0\quad(0\le l<n-g).\tag{2}
$$

Moreover the windows of length t = floor((n+1)/2) of all these y together span exactly the annihilator of the shifts of G in t positions. Its dimension is g.

**Proof of the rank bound.** Let h be the dimension of the span of all windows at length t. They are short dual vectors for L(P,t). In a dual lattice with log covolume −b(P,t), the volume of any h independent vectors is at least exp(−b(P,t)). Indeed their saturation is the dual annihilator of its complementary primal kernel, whose volume is at least one since the primal vectors have integer coordinates. The same basis and projection argument as in §1 proves this, with the volume of the zero lattice taken to be one. Thus hT ≤ b(P,t) ≤ b by Hadamard. In particular 1 ≤ h ≤ R < t.

**Proof of the common recurrence.** Use binary homogeneous forms over the rationals. Identify each list of length s+1 with a degree-s binary form by using the ordered monomials XⁱZˢ⁻ⁱ. Each y gives a linear functional on the degree n−1 forms. Let Iₛ be the forms U of degree s such that every y vanishes on U times every form of degree n−1−s. Thus Iₛ is the annihilator of the length s+1 windows. Multiplication preserves the conditions through degree n−1.

Since Iₜ₋₁ is nonzero, choose G in the least degree g with I_g nonzero and clear denominators primitively. There is no nonzero constant in the annihilator. For every s with g ≤ s ≤ n−g, Iₛ consists exactly of multiples of G. In fact, let U be a nonzero member and let D be the greatest common divisor of G and U, of degree e. If e < g, then G/D and U/D are coprime forms of degrees a = g−e, c = s−e. They generate every form of degree at least a+c−1. At degree a+c−1 this follows from counting the dimensions of the two spaces of multiples, whose intersection is zero by coprimality. The higher degrees follow by multiplication. Since n−1−e ≥ a+c−1, every form of degree n−1 divisible by D lies in the ideal of G and U. Hence D belongs to Iₑ, contrary to minimality.

It follows that h = g and that all the windows of any length k between g and n−g+1 span exactly the g-dimensional space annihilating the shifted copies of G in those coordinates. For k = g use minimality. This proves (2), with no prohibition of endpoint zeros.

# 3. Determinant necessity

Take k = n−g+1. In L(P,k) the length-k windows span the dual annihilator of L(PG,k−g). They contain g independent vectors of length ≤ exp(−T). Therefore

$$
b(P,k)-b(PG,k-g)\ge gT.
$$

More generally, for every primitive homogeneous divisor J of G of assigned degree j < g, restrict the same functionals to L(PJ,k−j). Restriction still has norm at most exp(−T), and the restricted windows span the annihilator of L(PG,k−g) there. Indeed restriction is surjective on the real annihilators by extension of a linear functional. Consequently the volume identity yields

$$
b(PJ,k-j)-b(PG,k-g)\ge(g-j)T.\tag{3}
$$

By concavity and b(PG,k−g) ≤ b,

$$
b(PG,n-g)-b(PG,k-g)\le \frac{g-1}{n-2g+1}\, b.
$$

In particular we obtain the full-length bound

$$
\frac{\Delta(P,n;G,g)}{g}\ \ge\ T-\frac b{n-2g+1}.\tag{4}
$$

This bound on the average uses J = 1. For an individual divisor (3) gives the stronger diagnosis at the shortened length.

If T > 4b/n then g < n/4, and G has nonzero first and last coefficients. Indeed, if X or Z divides G put J = G/X or G/Z in homogeneous notation. Then b(PJ,k−j)−b(PG,k−g) is just the last increment of b(PG,·) up to length k−g+1, because multiplication by a monomial shifts without changing lengths. This is at most b/(k−g) < T, contradicting (3). Thus the recurrence has no free end terms in this range.

# 4. Comparison with the shortest dual vector

Set

$$
\mathcal D=\sup_{1\le j\le n,\ J\ {\rm primitive},\ \deg J\le j}
\Delta(P,n;J,j)/j.
$$

This is finite and at least b/n, by taking j = n. From (1) and (4),

$$
\mathcal D-\tfrac12\log n\le\log(1/\mu)
\le\max\{4b/n,\ \mathcal D+2b/n\}.
$$

For the upper bound, if T = log(1/μ) > 4b/n, use the shortest vector and §2. Then g < n/4 and the error in (4) is at most 2b/n. This characterization uses all primitive integer polynomial factors, including products. Restricting the supremum to prime powers of the original roots is not justified.

# 5. Scope at small Salem inputs

If P = Fʳ for a monic Salem F of degree d, L = log λ, and N = n+rd, then

$$
b(P,n)\le rNL+\frac{dr^2}2\log N-\frac{r^2}2\log|\operatorname{disc}F|.
$$

For completeness, form the matrix on N columns of Hasse derivatives of order 0 through r−1 at every root of F. Its square minor in the first rd columns has modulus |disc F| to power r²/2 by the confluent Vandermonde identity. Append the shifted P columns to the first rd standard vectors. They form a unimodular square matrix by monicity. Orthogonally project the first rd vectors off the shifted columns. Their projected volume is exp(−b(P,n)), and on this orthogonal space the derivative matrix has volume expansion equal to its row volume since its kernel is precisely the shift span. Therefore the row volume divided by the absolute first minor is exp(b(P,n)). The same volume computation is valid after complexification with the Hermitian metric. Hadamard on the derivative rows with norms at most N to power i+1/2 times max(1,|α|)ᴺ for derivative order i proves the estimate.

At L comparable to (log log d / log d)³, r comparable to log d / log log d and N comparable to dr² log d, we have b/n = O(1). Thus any polynomially small dual vectors share one primitive genuine recurrence of degree O(dr²), and (4) loses only a bounded additive term. The next notes show why low-order recurrences coming from powered roots alone are consistent with these tests.

**Decision.** This gives a structural restriction on all short dual vectors without a guessed list of factors. It does not rule out the determinant drops in (3).
