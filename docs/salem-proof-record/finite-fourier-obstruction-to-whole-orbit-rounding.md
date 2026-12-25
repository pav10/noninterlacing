# Salem campaign · Finite Fourier obstruction to whole-orbit rounding

**Decision.** The proposed small-error construction would itself imply a uniform Salem gap. Even the finite set of necessary integer congruences below forces a larger error along any hypothetical sequence tending to one.

# Finite-frequency test

Write L = log s, U = log(1/L), M = ⌊3U/(2L)⌋, with L tending to zero. Let ν count the ordinary conjugates of a Salem number on the circle in turns and let vₖ be its Fourier coefficients. Allow arbitrary real bₖ for k ≤ M subject only to the Dold congruences

$$
\frac1m\sum_{j\mid m}\mu(j)b_{m/j}\in\mathbb Z\qquad(1\le m\le M).
$$

Signed whole cyclotomic orbits satisfy these by the integer Euler product argument in the [previous proof](exact-node-matching-and-a-quantitative-obstruction-between-nodes.md). The full Salem power sums vₖ + 2 cosh(kL) do as well. Thus for aₖ = (bₖ − vₖ)/k one has

$$
w_m=\sum_{j\mid m}\mu(j)a_{m/j}/j\equiv r_m=\frac1m\sum_{j\mid m}\mu(j)2\cosh(mL/j)\pmod{\mathbb Z}.
$$

On I = [5U/(4L),3U/(2L)] subtract 2 inside the Möbius sum. For j ≥ 2 the cosh series gives 2cosh(v/j) − 2 ≤ 4 exp(v/2)/j² for v ≥ 0. Thus uniformly for integers m in I,

$$
r_m=h(m)+O(L^{1/4}/U),\qquad h(t)=e^{Lt}/t.
$$

Indeed the error is O((1+exp(mL/2))/m). On I the increasing function h runs from 4L⁻¹ᐟ⁴/(5U) to 2L⁻¹ᐟ²/(3U), with h′(t) = (L−1/t)h(t). For each integer k with [k,k+1] in that range the preimage of [k+1/3,k+2/3] has length at least 1/(3L(k+1)), tending uniformly to infinity. It therefore contains ≫ 1/(Lk) integers. The sum of 1/k over these k is asymptotic to U/4 by the endpoint ratio. Thus ≫ U/L indices m have |wₘ| ≥ 1/4 for sufficiently small L.

But Cauchy–Schwarz gives

$$
\sum_{m\le M}|w_m|\le\sum_{j\le M}\frac1j\sum_{k\le M/j}|a_k|\le\sqrt M\,\|a\|_{2,[1,M]}\sum_{j\ge1}j^{-3/2}.
$$

Consequently Σ_{k≤M}|aₖ|² ≫ M. This order is sharp for the relaxed problem. At each m, after fixing earlier entries the congruence specifies bₘ modulo m, so one can choose |bₘ−vₘ| ≤ m/2. This observation only concerns the finite prefix.

# Discrepancy consequence

For a signed whole-orbit correction of the prescribed degree, take bₖ to be its lifted Fourier coefficients. The odd cumulative discrepancy E from the previous proof satisfies Σ_{k≥1}|aₖ|² = 2π²‖E‖₂² by Parseval. Hence

$$
\|E\|_2\gg\sqrt{\frac{\log(1/L)}{L}}.
$$

The proof is elementary. The [earlier variance estimate](12c-logarithmic-variance-from-a-growing-interval-of-primitive-traces.md) gives stronger growth on a longer interval. The present calculation locates the obstruction already on a shorter prefix. No independent upper bound or unrestricted Salem gap is obtained. The prefix assignment supplied the argument and the audit assignment independently checked the earlier estimate.
