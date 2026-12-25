# Salem campaign · 13 · What binomial convolution can exclude

**Completed report · 22 December 2026.** The mechanism was to multiply all coefficients by a specially chosen sequence preserving integrality while controlling Mahler measure. We found obstructions for several large classes of choices. Neither Salem minimality nor an unrestricted improvement over Dobrowolski is proved.

# Intended contradiction

Let P be a Salem polynomial times a cyclotomic product, of degree N and Mahler measure λ. Write G for a monic multiplier with coefficients Gⱼ and put

$$
Q(X)=P\star G=\sum_{j=0}^N\frac{P_jG_j}{\binom Nj}X^j.
$$

The de Bruijn–Springer inequality yields M(Q) ≤ λ M(G). If M(G) < θ/λ for θ the plastic number and Q is integral, a nonreciprocal irreducible factor other than X would contradict Smyth's theorem. The question is whether one can produce such a multiplier from the actual coefficients, or force a smaller noncyclotomic reciprocal output.

# Findings

**[13a. An antisymmetric bound](13a-an-antisymmetric-bound-for-binomial-convolution.md)**

On the interval from the square root of Lehmer's number to Lehmer's number, a real multiplier with nonzero constant term under this measure threshold forces the integral output to be reciprocal up to sign. The direct proof uses a bound for the Mahler measure of the difference between a polynomial and its signed reverse. No assumptions on coefficient gaps or cyclotomic padding enter this result.

**[13b. A bound from the support](13b-a-support-bound-for-multipliers-with-zero-constant.md)**

If the integral output has first occupied index t, then

$$
1\le |Q_t|\le M(G)|P_t|\prod_{\substack{0\le j<t\\P_j\ne0}}\frac{t-j}{N-j}.
$$

The proof alternates normalized differentiation and removal of zero roots. For unpadded inputs it excludes every nontrivial output from zero-constant bounded-measure multipliers under the prefix density hypothesis in the note. In particular, if the coefficient of X is nonzero, any fixed density above 1/2 on all prefixes through a sufficiently high fixed power of the degree suffices.

**[13c. High multiplicity padding](13c-denominators-for-high-multiplicity-at-one-point.md)**

For P and G both containing large powers of 1+X, an integral falling-factorial basis gives simultaneous divisibility conditions at vanishing endpoints. These eliminate many choices of the padding degree.

**[13d. Substitution and separated blocks](13d-exact-projection-of-substitutions-and-block-separation.md)**

For P = F(Xᵐ), any integral output and its Mahler bound descend to a convolution in the original degree. For extra cyclotomic padding of degree b below m the monic leading block K satisfies log M(K) ≤ (M(G)−1)b/N. Under the stated coefficient height hypotheses the whole convolution separates as well.

**[13e. Coefficient gaps and the house](13e-gaps-in-the-support-and-strict-contraction-of-the-house.md)**

For a monic multiplier with roots in the closed unit disk other than (X±1)ᴺ, all roots of the output have modulus strictly less than λ. Under explicit size hypotheses, coefficient bounds with padding also exclude a zero-constant multiplier starting at an occupied interior position. A counterexample shows why the position matters.

# Decision

Close this route for now. The desired nonreciprocal output is blocked for a nonzero constant term on the indicated interval. In the other cases we have no general guarantee of a noncyclotomic output with exactly one exterior root, even when the house strictly decreases. The support bound and the counterexample specify what can be concluded for gapped polynomials.

**Related work for the previous report.** See [Kolpakov's approximation argument on growing powers](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/fourier-approximation-on-one-logarithmic-interval-of-growing-powers.md) for related oscillatory estimates. [12a](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md) treats Möbius-weighted primitive traces. No claim of priority is intended.
