# Salem campaign · 14 · Rational substitutions and a linear lower bound for full products

**Completed report · 22 December 2026.** The main result rules out a class of arithmetic descents even after dividing out arbitrary integer content. We also obtain a linear lower bound on the logarithmic Mahler measure of nontrivial full substitutions in a large degree range. Neither unrestricted objective is proved.

# Main theorem

Fix an upper bound Λ on λ. Let f be the trace polynomial of a degree 2n Salem number λ, with conjugates tᵢ of λ+λ⁻¹. Let h = P/Q be any nonconstant rational function over the rationals in lowest terms, of degree k, with degree-k coefficients a,b. Assume the monic polynomial

$$
A(X)=\prod_{i=1}^n\frac{P(X)-t_i Q(X)}{a-t_i b}
$$

has integer coefficients. Let M be the logarithmic Mahler measure of zⁿᵏ A(z+1/z). Write Cₖ(z+1/z)=zᵏ+z⁻ᵏ. For all sufficiently large n, either h = ±Cₖ or both of the following hold with an ε > 0 depending only on Λ,

$$
M\ge\varepsilon\,n/\sqrt{k},\qquad M+\log(2k)\ge\varepsilon\, n.
$$

There is a separate conclusion with no degree restriction. If all but o(n) ordinary target levels have every preimage in [−2,2] and M = o(n), only the signed Chebyshev case occurs eventually. In particular, exactly one exterior reciprocal pair with bounded Mahler measure requires k = 1 and retains the original magnitude.

The full product in A is essential. There is no conclusion here for an arbitrarily selected factor, or for an input presented by the identity substitution.

# Proofs

**[14a. Omission of finitely many levels](14a-rigidity-from-finitely-many-omitted-trace-levels.md)**

A meromorphic function H on the disk with a pole at zero, with 1/H integral as a Taylor series, which omits a sufficiently dense finite subset of [−2,2], equals ±(zʳ+z⁻ʳ). A normalized universal cover and a first integral coefficient comparison remove the need to omit intervals.

**[14b. Almost omitted values](14b-a-feje-r-estimate-for-almost-omitted-values-at-arbitrary-order.md)**

If U maps the disk into the disk and starts at u ≠ 0 with first changed coefficient c at arbitrary order, let M₀ count the zeros with weights log(1/|z|) and put A₀ = log(1/|u|)−M₀. Then

$$
|c|\le e^{-A_0}(1-e^{-2M_0}+2A_0).
$$

This follows from the derivative identity for the Blaschke product times the zero-free factor. A Fejér mean controls every order by the same bound.

**[14c. Full rational substitutions](14c-a-degree-uniform-rigidity-theorem-for-full-rational-pullbacks.md)**

The proof works with coefficients of the individual monic factors as algebraic integers. Their discriminant gives a lower bound for the first changed coefficient that contradicts the conformal derivative bound, including when the base value tends to infinity.

**[14d. Linear measure bound](14d-a-linear-mahler-bound-for-full-pullbacks-of-subexponential-degree.md)**

The second inequality comes from comparing the discrete logarithmic potential of the targets with its arcsine limit, paying for one nearest target using logarithmic derivatives. A normalization by an analytic function of prescribed boundary modulus then yields two bounded functions. The proof uses power sums of a quadratic to detect the first integral mismatch at any order.

# Direct tests on the original polynomial

**[14e. Logarithmic derivatives](14e-surjectivity-and-other-obstructions-for-logarithmic-derivatives.md)**

For a Salem polynomial with any cyclotomic padding, degree N and L = log λ, the logarithmic derivative zP′/P maps the open disk onto the sphere whenever N−2 > 4/(cosh L−1). This holds eventually at the scale of interest. The note proves further obstructions for specified additive and multiplicative changes.

**[14f. Cyclic covers](14f-uniform-cancellation-and-algebraic-fibers-of-cyclic-covers.md)**

Whole algebraic fibers of integral cyclic roots have a uniform lower bound on logarithmic measure when the first nonconstant term lies in the specified range. Interior branch points prevent attributing this measure to a single branch.

# Decision and attribution

The rational-substitution assignment supplied the finite-base argument in the unit-leading case. The team lead developed the finite-level lemma, Fejér estimate, removal of the content restriction, and the quantitative extensions. The logarithmic-derivative and cyclic-cover assignments supplied the direct tests, with the latter also contributing the cancellation estimate used in 14d.

Close the full-substitution mechanism. Any attempt to apply the theorem by substituting a new map would need a separate structural theorem on the entire factorization. The results have been checked by derivation in this campaign and have not undergone external review.
