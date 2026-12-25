# Salem campaign · 11 · Short integral multiples and multivariate Frobenius tests

**Completed report · 22 December 2026. Neither unrestricted objective is proved.** The main positive result is a lower bound on integral multiples down to multiplicity one. The grid and exterior calculations identify why the new determinant choices do not improve the asymptotic order with the indicated sources of divisibility.

# Strongest positive result

[11b. Integral multiples down to multiplicity one](11b-integral-multiples-down-to-multiplicity-one.md)

Let F be a Salem minimal polynomial of degree d, let H = log d, h = log H and T = H/h. Suppose L = log M(F) is between fixed positive multiples of T⁻³ along a sequence of increasing degrees. For fixed A > 0 and every nonzero integral multiple Q of F of degree at most A d T,

$$
\log\|Q\|_2\ge (2-o(1))h.
$$

Here the norm is Euclidean on the coefficients. In particular a signed multiple with digits in {−1,0,1} in this range requires at least H to power 4−o(1) nonzero coefficients. The proof compares with the [earlier real multiple](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md) of bounded norm and constant term one. The older integral lower bound required multiplicity at least T.

For multiplicity r and degree at most A d r T the log norm is at least a constant times rh. For rational integral coefficients and r = o(T) the bound is (2−o(1))rh. The first statement extends to algebraic integer coefficients with average log norm and average multiplicity, over arbitrary coefficient fields. The note also treats larger degrees and general irreducible inputs with distinct powered roots in the prime interval.

The main step is a logarithmic sampling inequality. Fold the full collection of powered roots into the disk, use the discriminant of the squarefree product to bound the squared integral of a smoothed density, and apply Jensen's inequality to the sampled polynomial. This makes the sampling loss o(h) in the first-multiplicity test. The lower estimate on sampled values comes from Frobenius and survives other powered factors by taking Hasse derivatives. No argument has forced an integral multiple violating the new estimate.

# Tests of the multivariate mechanism

**[11a. Simultaneous grids of conjugates](11a-simultaneous-interpolation-on-conjugate-grids.md)**

For arbitrary dimension, all subsets of coordinates powered by a given prime, arbitrary derivative sets closed under decrease, and all independent monomial selections, the standard comparison with normalized local index data gives at most O(T⁻³). If at least two coordinates change in every powered grid it gives at most O(T to power −7/2). The cost of overlapping derivative requirements is included.

**[11c. Exterior powers](11c-exterior-powers-and-the-inverse-pair-obstruction.md)**

For whole exterior blocks on k-subsets with a total derivative layer cutoff, k ≥ 2, the elementary volume comparison cannot yield a bound larger than any fixed positive multiple of T⁻³ for Salem inputs at sufficiently large d. For k = 2 every prime contributes d/2 inverse-pair rows to a common space of dimension at most N−1 for N coefficient positions. For larger subsets the distribution of layer sums forces the loss.

**[11d. Prime powers and mixed labels](11d-formal-prime-power-grids-with-mixed-labels.md)**

A formal local model allows arbitrary depths when the number of different primes dividing a single tuple of exponents is bounded. The grid comparison still gives at most O(T⁻³). This bound concerns only divisibility forced by the specified collision model on arbitrary polynomial columns.

**[11e. Partial diagonals](11e-partial-diagonals-and-ramified-frobenius-labels.md)**

At a place above p, one can allocate one unit of guaranteed Frobenius valuation per root so that at most 8p units in total use equal or inverse labels, including with ramification. Under three pair orbits, the full norm contributions of specified linear factors in sections reduce to three scalar tests. This controls only those factors.

# Decision

The tests leave open extra divisibility in special minors and arithmetic information beyond the generic local collisions. The new norm estimate concerns hypothetical sequences of inputs. It is neither an exclusion of all such inputs nor a construction of a Salem number below Lehmer's. The arguments were checked by derivation, without computational experiments or external review.
