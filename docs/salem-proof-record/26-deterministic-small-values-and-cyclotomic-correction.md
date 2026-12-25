# Salem campaign · 26 · Deterministic small values and cyclotomic correction

**Stopping result.** With Euclidean normalization, the averaged analogue of [Lemma 6.2](https://arxiv.org/pdf/2306.07156) is equivalent to finding a bounded-length cyclotomic multiple. Cellwise control implies this extraction.

# 1. Normalization

Let F be a Salem minimal polynomial with root 1 < s ≤ S. Put L = log s, Q = FC for a cyclotomic product C, A = ‖Q‖₂ on the circle with probability measure, R = Q/A and e(x) = exp(2πix). Model the paper’s transform by

$$
H_k(t)=\frac{2\pi i R(e((k+t)/N))}{e(t)-1},\quad 0<t<1,\quad 0\le k<N.
$$

Use uniform t and k for any integer N ≥ 1. Write T(Y,ε) for the integral of log⁻|Y| over |Y| ≤ ε, where log⁻ x = max(0,−log x).

**Forward implication.** If T(H,ε₀) ≤ B for one fixed 0 < ε₀ < 1, the integral of log⁻|H| is at most B + log(1/ε₀). Jensen gives mean log|Q| = L and mean log|e(t)−1| = 0. Thus by integrality and Parseval

$$
\log A\le L+\log(2\pi)+B+\log(1/\varepsilon_0),\qquad \sum_j|q_j|\le\sum_j|q_j|^2=A^2.
$$

For R alone drop log(2π). Signed cyclotomic corrections of finite Euclidean norm reduce to polynomials since any remaining pole on the circle makes the squared integral infinite.

**Converse on average.** Suppose coefficient length is at most K ≥ 2. Then R has m ≤ K terms and supremum at least one. Turán–Nazarov bounds the supremum on a period by the supremum on a positive-measure subset E times (C/measure(E)) to the power m−1 for purely imaginary frequencies. Taking E to be the ε-sublevel set gives measure at most C ε^a for a = 1/(K−1) and 0 < ε < 1. A monomial is immediate. Integrating this distribution bound gives

$$
T(R,\varepsilon)\le C\varepsilon^a(\log(1/\varepsilon)+1/a).
$$

Since |H| ≥ π|R| at corresponding points, a power estimate follows on average for H too. No cellwise converse is claimed.

# 2. Signed corrections at absolute scale

Allow signed cyclotomic products and replace A by any scale ≥ 1. For u = log|Q|, [12a](12a-logarithmic-variation-under-powering-and-cyclotomic-quotients.md) gives along any hypothetical sequence L → 0

$$
\int u^-=\frac{\|u\|_1-L}{2}\ge (1/(16\pi)-o(1))\log(1/L).
$$

Pointwise log⁻|H| ≥ u⁻ − log(2π/|e(t)−1|). Integration loses only log(2π) and truncation loses at most log(1/ε₀) more. Thus a fixed-cutoff bound would already imply a uniform gap.

# 3. Finite torsion samples and root gaps

Fix F, finitely many roots of unity and a coefficient prefix length. Choose N larger than that length and divisible by all sample orders. For primes P tending to infinity set

$$
C_P(z)=\prod_{P/2<p\le P,\ p\ {\rm prime}}\Phi_{3p}(z^N),\qquad m=\pi(P)-\pi(P/2).
$$

For large P these are squarefree cyclotomic products. The roots are simple and their Nth powers distinguish the different factors. Each sampled value is 1 since Φ₃ₚ(1) = 1. The constant coefficient is 1 and degrees 1 through N−1 vanish. Reciprocity preserves the leading prefix of F as well.

Choose z₀ with z₀ᴺ = −1, so F(z₀) ≠ 0. Write z = z₀ exp(iu), v = Nu/2 and w = π/(3NP). The quotient formula for Φ₃ₚ gives

$$
|\Phi_{3p}(z^N)|=\left|\frac{\cos(3pv)\cos v}{\cos(pv)\cos(3v)}\right|.
$$

The gap about z₀ has endpoints u = ±w for large P by the factor p = P and absence of nearby zeros of F. On w/2 ≤ |u| ≤ 3w/4 one has π/24 ≤ |pv| ≤ π/8. The first cosine ratio is 1−4 sin²(pv), bounded strictly below one, and the remaining ratio is 1+O(P⁻²). Thus every factor is at most a fixed ρ < 1. The product has modulus at most 2|F(z₀)|ρ^m on a quarter of the gap, while its central modulus is |F(z₀)|. This violates every uniform positive-power tail bound even relative to the gap maximum. Globally the set has probability 1/(12NP), whereas m is asymptotic to P/(2 log P) by the prime number theorem. Hence absolute-scale global power bounds fail for arbitrary padding too. A fixed grid transform cannot repair this example if its grid is among the samples, since z₀ lies off that grid.

# 4. Grids resolving the degree

For D = deg Q, N ≥ D and |ω| = 1, factorization gives

$$
\prod_{z^N=\omega}|Q(z)|=\prod_{Q(\alpha)=0}|\alpha^N-\omega|\le 2^D s^N.
$$

An average log⁻|Q/A| at most B on this grid therefore forces A ≤ 2s exp(B). A nonzero integral resultant on the unrotated grid only guarantees a normalized geometric mean at least 1/A. Section 3 uses grids smaller than the eventual degree.

**Scope.** Existence of a suitable correction remains open. The tests do not supply the required arithmetic selection.
