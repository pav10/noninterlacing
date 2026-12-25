# Salem campaign · Batch 1b · Real-root pulses, sample deletion and integer rounding

**Question tested.** Can the two real roots of a Salem polynomial be glued to make a cheap periodic character, perhaps after rounding the integer recurrence errors? This page records the exact failure of local gluing, a quantitative bound that tolerates arbitrary deleted samples, and the limitation introduced by reduction modulo one. No uniform exclusion of Salem numbers follows.

Let F be a Salem minimal polynomial of degree d, with real roots λ > 1, ρ = 1/λ, and d−2 ordinary roots of modulus one. Write L = log λ, S for the forward cyclic shift on N entries, and

$$
t=\lambda+\rho,\qquad B=X^2-tX+1,\qquad H=F/B.
$$

A real lift Y represents a periodic character if F(S)Y is integral. Write y for its reduction modulo one. Since no root of F is a root of unity, F(S) is invertible over the reals. The action Δ(y) is the sum of 1−cos(2πyⱼ) over the period.

# B1. The local pulse and exact obstruction

For N ≥ d define the periodized real pulse

$$
P_j=\sum_{m\in\mathbb Z}\rho^{|j+mN|}=\frac{\rho^j+\rho^{N-j}}{1-\rho^N}\quad(0\le j<N).
$$

On the line the second-order recurrence for ρ to the absolute index vanishes except at starting index −1, where the value is 2ρ−t. Periodization gives

$$
B(S)P=-(\lambda-\rho)S e_0,\qquad F(S)P=-(\lambda-\rho)S H(S)e_0.
$$

If L tends to zero and NL ≥ 1, then ‖P‖₂² = O(1/L) by summing the geometric squares in the displayed formula and using (a+b)² ≤ 2(a²+b²). For any fixed nonzero bounded amplitude, the cost is therefore O(1/L). A bounded pulse with a fixed sufficiently small positive amplitude is nonconstant modulo one, since the coordinate at zero is strictly largest and the range can be kept below one.

**Lemma.** If F(S)Y is integral and B(S)Y vanishes on d−2 consecutive sites, then Y is integral.

Identify vectors with polynomials by sending eⱼ to X⁻ʲ modulo Xᴺ−1, so that S acts by multiplication by X. Rotate the support of B(S)Y to lift it to a real polynomial G of degree at most N−d+1. Then HG has degree at most N−1 and integral coefficients, since reduction modulo Xᴺ−1 gives the rotated F(S)Y. Choose any ordinary root α of F. It is a root of H, and has minimal polynomial F over the rationals. Thus HG = FQ with Q integral by monic division, including the zero case. Invertibility of F(S) gives the rotated Y equal to Q in the cyclic ring. This proves the lemma.

Consequently any real superposition of pulses and any repairs leaving such a gap in the second-order source give only the zero class if they meet integrality. The second-order source is distinct from the integral error F(S)Y.

**Boundary counterexample.** The one-sided word aρʲ for 0 ≤ j < M and fixed 0 < a < 1/2 satisfies every internal real F recurrence for arbitrary M. Its action is at most 2π²a²/(1−ρ²) = O(1/L). Nonzero finite-window homogeneity alone cannot give a periodic-action lower bound.

# B2. Lower bound with arbitrary erased samples

Let y be any nonzero N-periodic torus solution of F(S)y = 0. Take a real lift u of a segment of M ≤ N consecutive entries, satisfying the ordinary recurrence F(S)u = 0 for each starting index 0 through M−d−1 within the segment. Suppose M ≥ 2d−1. Set

$$
Q=\left\lfloor\frac{M-d+1}{d}\right\rfloor.
$$

Delete an arbitrary set D of w sample positions in the segment. Retain the block indices k = 0,…,Q−1 for which [kd,kd+2d−2] avoids D. Let J be the retained set, q its size, and s its largest minus smallest element when q > 0. Then q ≥ Q−2w and, if q > 0,

$$
\boxed{\quad\sum_{j\notin D}|u_j|^2\ \ge\ 2^{-2(d-2)/d} q^{1-2/d}\exp\left(-\frac{2L}{d}(N-ds)\right).\quad}
$$

The sum is over the segment. No primality or coefficient-height condition is needed.

## Proof

Let A be the integral companion matrix advancing a column of d consecutive values. It is unimodular since F has constant coefficient one. With v = (u₀,…,u_{d−1})ᵀ, periodicity modulo one gives b = (Aᴺ−I)v integral. This uses only the torus recurrence outside the segment. The state v cannot be zero, since d consecutive zero entries modulo one would propagate in both directions. The matrix Aᴺ−I is invertible, so b is nonzero.

The vectors b,Ab,…,Aᵈ⁻¹b are independent over the rationals. Otherwise a nonzero polynomial of degree below d annihilates b, and Bézout with the irreducible F gives b = 0. For the square matrix C with columns v,Av,…,Aᵈ⁻¹v, take determinants to get

$$
|\det C|\ge|\det(A^N-I)|^{-1}\ge 2^{-(d-2)}e^{-NL}.
$$

The first estimate uses that the independent integral columns (Aᴺ−I)C have nonzero integer determinant. The second uses |(λᴺ−1)(ρᴺ−1)| ≤ λᴺ and at most two per ordinary factor.

Stack Aᵏᵈ C vertically over k in J into a matrix W. Its entries in each block are u at indices kd+i+j, with 0 ≤ i,j < d. These indices are inside the segment by the definition of Q. A particular sample can meet at most two of the candidate blocks, so q ≥ Q−2w. For each fixed i, the intervals traced as j varies are disjoint between blocks. Thus

$$
\|W\|_F^2\le d\sum_{j\notin D}|u_j|^2.
$$

Unitarily triangularize A over the complex numbers. For the stack of powers Aᵏᵈ alone the Gram determinant is unchanged by the corresponding unitary factors on the left of every block and on the right of the stack. In the triangular form, choose for each row index from 1 to d one copy from any retained block. The resulting minor, after ordering by row index, is triangular with diagonal entries the corresponding eigenvalues to the chosen powers. Sum their squared moduli over these choices, a subset of the Cauchy–Binet sum. Restoring C gives

$$
\det(W^*W)\ \ge\ |\det C|^2\prod_{F(\alpha)=0}\sum_{k\in J}|\alpha|^{2kd}\ \ge\ |\det C|^2 q^{d-2}\lambda^{2ds}.
$$

The two real factors use the latest and earliest retained blocks. Apply the arithmetic–geometric mean inequality to the d eigenvalues of W*W and use the Frobenius estimate. This proves B2.

## Consequences for rounding the pulse

If the integral errors F(S)Y lie in one run of b ≥ d sites, rotate so the first N−b starting sites have zero error and take M = N−b+d. If b ≤ d use M = N. With no deleted samples s = Q−1. For b ≥ d this gives N−ds ≤ b+2d. Consequently, when L tends to zero and d log(6N) ≤ NL², a principal lift with errors in a run of length at most c d log(1/L)/L, for any fixed 0 < c < 1/2, has squared norm growing faster than log(1/L)/L, unless the orbit is zero.

Indeed d tends to infinity by finiteness of fixed-degree integral polynomials with bounded roots. Here b/N tends to zero, Q is comparable to N/d, and B2 is at least a constant times L to the power −2+4/d+2c. Dividing by log(1/L)/L tends to infinity. On principal representatives Δ ≥ 8‖Y‖₂² by the sine chord bound. The single-interval exclusion overlaps [Integer carries in a short periodic orbit](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/integer-carries-in-a-short-periodic-orbit.md), which also treats separated clusters. The deletion estimate here works directly on the samples of a real lift.

The ordinary integer rounding of F(S)(aP) which leaves zeros fixed has support in a run of at most d−1 sites, by B1. Invert F(S) on this rounded vector to produce Y. If the class is nonzero and the principal action is O(log(1/L)/L), then at least a constant times log(1/L)/L sites must change by a nonzero integer on principal reduction.

To prove this claim, take M = N and delete exactly those w sites which change. Suppose w ≤ log(1/L)/(16L). Then q ≥ Q−2w is comparable to N/d, and s ≥ q−1 gives N−ds ≤ d(2w+3). For d ≥ 8 the lower bound in B2 on unchanged sites is at least a fixed positive multiple of

$$
L^{-3/2}\exp(-4wL-6L)\ \gg\ L^{-5/4}.
$$

The unchanged entries are already principal. Their cost contradicts the assumed action. This conclusion about the number of changes uses no pressure comparison.

## Why a large real norm alone cannot settle the torus question

Every periodic torus solution has an ordinary recurrence lift on all N samples if N ≥ d. Choose any real representatives for the first d entries and propagate using the real recurrence. Their reductions agree with the prescribed ones by forward uniqueness. The remaining recurrence errors are confined to the last d starting sites.

Moreover, choose an integral initial state h for which every first coordinate of Aʲh, 0 ≤ j < N, is nonzero. Each condition excludes one proper hyperplane since A is invertible. For example take h = (1,m,…,mᵈ⁻¹)ᵀ and avoid the finitely many integer roots of the resulting nonzero polynomials. Adding any integer multiple of this homogeneous integral solution leaves the same torus orbit. All N absolute entries can thereby be made arbitrarily large simultaneously, with the same d-site error constraint and exactly the same action. In particular a bound on the real norm does not transfer to a bound on the reduced norm without controlling changes of representative.

# B3. An elementary test for global corrections

For prime N and a nonconstant character y, every lift Y satisfies

$$
\|(1-S)Y\|_2\ \ge\ \sqrt{\frac{N-1}{N}}\exp\left(-\frac{NL+(d-2)\log2}{N-1}\right).
$$

Indeed z = (1−S)F(S)Y is an integral vector of sum zero. It is nonzero since F(S) is invertible and Y nonconstant. Its Fourier product at the nontrivial frequencies has modulus at least one by irreducibility of the prime cyclotomic polynomial. Divide by the Fourier product for F(S), at most 2ᵈ⁻² exp(NL) by multiplying over the roots, then apply arithmetic–geometric mean to squared magnitudes and Parseval.

For the pulse, direct subtraction of the formula in B1 gives, by (x−y)² ≤ x²+y² for x,y ≥ 0,

$$
\|(1-S)P\|_2^2\le 2\frac{1-\rho}{1+\rho}\frac{1+\rho^N}{1-\rho^N}=O(L)\qquad(NL\ge1).
$$

Thus for Y = aP+R, with |a| bounded, d log(6N) ≤ NL² and L tending to zero, the norm of R is at least 1/2−o(1), since the operator norm of 1−S is at most two. This elementary check rules out a vanishing Euclidean repair, but is weaker than the pressure argument at the target scale.

**Scope and attribution.** The pulse, companion matrix and erased-sample tests were developed in the gluing, cyclic rounding and unit-mode checks. The pulse gradient test came from the distributed-correction check. The arguments above use one common shift convention. The full logarithmic obstruction for controlled Fourier corrections is in [Theorem A](batch-1a-periodic-salem-characters-after-removing-fourier-modes.md).
