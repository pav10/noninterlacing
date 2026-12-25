# Salem recovery 2 · The finite-padding cutoff

**Complete reduction given a quantitative coset bound.** This is the effective part of [Batch 1](salem-recovery-1-fixed-salem-weights-and-mass-two-splitting.md). No numerical cutoff or enumeration was obtained. Fix F, H and integral mass t as there. Take any valid upper bound S for the number of signed cosets in Lemma 2, using t times the coefficient length of H as a Fourier norm bound if desired.

# Lemma 1. Finite version of sparse division

For a fixed length limit k one can obtain δ > 0, R₀ and K with the following property. For R ≥ R₀ let C be a Laurent polynomial given by at most k signed monomials. Suppose at all but a fraction δ of R-th roots, C(ζ) is within δ of the ray H(ζ)[0,∞). Then on those R-th roots taken as a whole, C = H D with D an integral Laurent polynomial of coefficient length at most K and D(ζ) ≥ 0 everywhere.

**Proof.** Fix the number and signs of the terms. As in Batch 1 use a torus with coordinate z and one coordinate per term. The finite image of the R-th roots is a subgroup. Start a tree with the whole torus. Each node is a closed subgroup G specified by finitely many trivial characters and containing the finite image under consideration. Integer row reduction describes its character group. There are three cases.

**Finite projection.** If z has finite order on G, then R is at most that order. Record this upper bound and stop the branch.

**Exact sign.** Otherwise z maps onto the circle. If C is real and H C ≥ 0 throughout G, the fiber argument of Batch 1, Lemma 4 gives integral division and positivity on G. Record the length of the quotient after lifting its characters. These tests are decidable by real quantifier elimination on the real and imaginary coordinates of the torus. Grouping by cosets and monic Laurent division determine the quotient.

**Violation.** If C is nonreal somewhere, the test P = (Im C)² has strictly positive Haar mean on G. Otherwise a sign violation gives a test

$$
P=-H(z)\operatorname{Re}(C)\,|W|^2,\qquad \int_G P>0.
$$

Indeed choose a nonzero continuous bump supported where the first two factors have positive product and approximate it uniformly by a trigonometric polynomial W. Rational complex coefficients suffice. One can enumerate such W, integrating each by keeping just the characters trivial on G.

On a finite image satisfying the approximate sign hypothesis, the first test has mean at most δ² + δk². For the second, on the good portion its value is at most δ times the sup norm of H times the squared sup norm of W. On the exceptional portion use k in place of δ. Coefficient lengths bound these sup norms. Choose δ small enough that the finite mean is strictly below the recorded positive mean.

Thus at least one Fourier character occurring in P, nontrivial on G, becomes trivial on the finite image. Branch by intersecting G with the kernel of each such character. The branching is finite and every branch strictly enlarges the relation lattice in a fixed finitely generated free abelian group. The ascending chain condition excludes infinite paths. A finitely branching tree without an infinite path is finite. Taking the smallest positive tolerance, the largest length bound and a cutoff exceeding all finite projection orders across all trees proves the lemma.

# Lemma 2. A finite separation of the orders

Begin with A ≥ 2. Choose B > A² as below. Repeat with the next A equal to the preceding B. Among S² + S + 1 successive disjoint intervals (A,B] one misses every order qᵢ and every ordered index qᵢ/gcd(qᵢ,qⱼ), since there are at most S² + S numbers.

In such an interval all large orders exceed B. On them group indices when both ordered indices are at most A. Transitivity follows from the product bound and the empty interval. For a group of least common multiple R, one has R/qᵢ ≤ Aˢ, by bounding the least common multiple of the other orders after dividing out their common factors with qᵢ. Thus its polynomial in Batch 1 has length at most S Aˢ.

Use Lemma 1 with this length, choosing B larger than R₀. Fix one index i in the group. For an outsider j with qᵢ/gcd(qᵢ,qⱼ) > B, at most a fraction 1/B of the R-th roots lies in its support. In the other case the forward index is at most A and the reverse index exceeds B, since otherwise j belongs to the group or qᵢ ≤ A². Thus R/qⱼ ≤ Aˢ⁺¹/B. Taking S/B and S Aˢ⁺¹/B below δ verifies both tolerance conditions. Each resulting positive measure has individual masses at most K/B.

For the bounded orders, all sums of at most S signed coset coefficients with q ≤ A divided at their torsion points by H belong to a finite computable list. Let η be the smallest positive distance of a list value from the nonnegative real ray, or one if there is none. Take B also large enough that S K/B < η. The residual masses must lie on the ray since adding the large groups gives the original nonnegative masses. This completes the choice of B using only A, S and F.

# Corollary. Finite decision at fixed input

Use the largest threshold obtained, enlarged to at least four. By the two lemmas and the mass argument in Batch 1, at mass two any witness can be replaced by one using orders up to this bound. Enumerate these nodes together with the F-roots. For a list of length l enumerate integral moments of indices 0 through l−1 bounded in absolute value by 2λʲ with initial term two. Invert the Vandermonde system and test positivity on F, nonnegativity on the other nodes and reciprocal symmetry. The node list is closed under conjugacy and its monic polynomial is integral with unit constant term. Its recurrence propagates integrality in both directions. Batch 1 converts exactly these solutions to strict monic trace interlacers after removing zero weights.

This is a finite reduction in terms of S. The recovered work did not evaluate a Green–Sanders constant, give a practical size estimate, or find a bound independent of F.
