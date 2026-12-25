# Salem campaign · 16 · Polylogarithmic generators and a common-divisor transition

**Completed report · 22 December 2026.** This batch establishes an all-sublattice bound and an integral generation result with polylogarithmic coefficient size. It uses the original integer polynomial. The results leave a gap between the two widths below and give no unrestricted improvement over Dobrowolski yet.

# 1. What the new result gives for Salem numbers

Let F be a degree-d Salem polynomial and put H = log d, h = log H, g = (h/H)³. Assume log λ ≍ g and r ∼ A H/h with A > 1 fixed. Use a sufficiently large fixed multiple of H³ᐟ² as the coefficient height cutoff.

**In width asymptotic to Kdr²H for fixed K > 1,** there is a monic G with constant ±1 and log M(G) ≤ 1/(2K)+o(1) such that every integral multiple of FʳG within the width is an integral linear combination of multiples satisfying the height cutoff. This lattice has rank at least a proportion 1−1/(2K)−o(1) of the width. In two further positions both unit endpoints can be prescribed independently. Every small multiple of Fʳ in this width necessarily contains all Fₚ for primes in a certain fixed multiple interval of H/h, by the norm argument. Therefore those Fₚ divide G.

**In width asymptotic to Kdr²H/g for fixed K > 2,** the same generation statement holds with G a cyclotomic product and rank a proportion 1−o(1) of the width. The common divisor of all the small multiples of Fʳ has exactly Fʳ as its noncyclotomic part, with no extra multiplicity. This concerns the gcd, not each individual multiple.

**Endpoint check.** A multiple in the first range with height bounded by any fixed power of H has gaps at either end of length at most O(Hh²), after trimming zero ends. The positive roots forced by the congruences give this bound collectively. The proved guarantees on chosen endpoints are shorter.

# 2. Why every sublattice can be controlled

For a nonzero integral P, let L(P,n) be its coefficient lattice of multiples with n free multiplier coefficients. Write b(P,n) for its log covolume, s(P,n) for the maximum of minus log covolume per rank over all nonzero dual sublattices, and

$$
D(P,n)=\sup_{\substack{1\le j\le n,\ J\ {\rm primitive}\\\deg J\le j}}
\frac{b(P,n)-b(PJ,n-j)}{j}.
$$

Then D ≤ s ≤ 2D. A sublattice achieving s controls all its quotients by their volumes. This control persists under restriction to consecutive windows and taking the joint span. Thus the common recurrence theorem applies to an entire sublattice with no loss depending on its dimension. A second proof uses shifts and intersections on the primal side.

A cofactor chosen by minimizing b(PG,n−deg G) plus a linear penalty in the added degree bounds D for the extended polynomial. The Gaussian reverse Minkowski theorem of Regev and Stephens-Davidowitz then yields covering in the maximum coefficient norm by a polylogarithmic radius when the penalty is bounded.

# 3. Complete derivations

[16a. All dual volumes via polynomial tests](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md) and [16d. Independent proof by shifts and intersections](16d-a-two-sided-shift-proof-for-arbitrary-rational-subspaces.md)

[16b. Rounding, generation over the integers and both ends](16b-polylogarithmic-coefficient-bounds-by-reverse-minkowski.md)

[16c. Gap bound and integral one-sided construction](16c-a-collective-endpoint-gap-bound-and-its-one-sided-limit.md)

[16e. Upper width for common noncyclotomic divisors](16e-a-width-with-only-cyclotomic-extra-common-divisors.md)

**Decision.** The proposed stability step is proved. The smaller-width lattice includes an extra cofactor whose compulsory positive zeros obstruct unrestricted endpoint prescriptions. The larger-width conclusion no longer overlaps the prime-forcing inequality. No conclusion on existence or nonexistence of a Salem sequence at this scale is inferred.
