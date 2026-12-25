# Salem campaign · 17c · The scalar theta identities admit periods below the target scale

**Claim tested.** Does scalar Poisson inversion, with periodicity, positivity, even integral quadratic grading, an exact isolated relative-unit contribution and log discriminant O(d), exclude a period much smaller than the Dobrowolski scale? A positive average of lattice theta functions satisfies all these requirements for periods of order (log d)³/d. This is a counterexample to the indicated tests alone. It does not represent a Salem field or a single lattice with that translation.

# The scalar relation

Use the energy Eₜ and quadratic form q in [17a](17a-the-sharp-relative-unit-gap-and-a-theta-variation.md). There q is even integral because it equals twice the trace from the fixed field of xτx. The associated bilinear form B has signature (d−1,1) and in orthonormal energy coordinates is represented by an orthogonal reflection J. Indeed in the two distinguished coordinates q is twice their product and it agrees with the energy elsewhere. For any such lattice define

$$
\Theta_t(s,u)=\sum_{x\in\Lambda}e^{-\pi s E_t(x)+\pi i u q(x)},\qquad s>0,\quad u\in\mathbb R.
$$

With D the absolute determinant of B on Λ and the superscript ∨ denoting the B-dual lattice, the scalar identity is

$$
\Theta_t(s,u)=\frac{(s-iu)^{-(d-1)/2}(s+iu)^{-1/2}}{\sqrt D}\,
\Theta_t^\vee\!\left(\frac{s}{s^2+u^2},\frac{-u}{s^2+u^2}\right).
$$

This follows by Gaussian Poisson summation. The energy covolume is √D, the Euclidean dual is J times the B-dual, and (sI − iuJ)⁻¹ = (sI + iuJ)/(s² + u²). The powers use the branch positive at u = 0.

# Auxiliary lattice

Take sufficiently large even d and set

$$
A=\mathbb Z[(1+\sqrt5)/2],\qquad \eta=(3+\sqrt5)/2,\qquad L_0=\log\eta.
$$

Choose a prime R of order d/(log d)³ by Bertrand's postulate. Put M = ⌈10 log d / L₀⌉ and b = (ηᴹ − η⁻ᴹ)/√5. This is an integer of order d¹⁰ by writing ηᴹ in the integral basis of A. The order h of η modulo signs in (A/bA)ˣ is at most 2M since η²ᴹ − 1 = b√5 ηᴹ. Put B₀ = d − 2 − hR, positive since hR = O(d/(log d)²).

There is a sublattice P of ℤ^{B₀} of index exp(O(d)) and squared minimum at least d. Choose a prime p ∈ [2√d,4√d] and impose ⌈4d/log p⌉ independent uniformly sampled linear equations modulo p, allowing any realized ranks. The number of integer vectors of squared norm below d is at most

$$
e^{d}\left(\sum_{j\in\mathbb Z}e^{-j^2}\right)^{B_0}<e^{2d}.
$$

Each such nonzero vector remains nonzero modulo p and survives with probability at most exp(−4d). The union bound gives existence and the number of equations bounds the index.

For integer labels vᵢⱼ with 0 ≤ i < h and 1 ≤ j ≤ R, take

$$
\Lambda=\left\{(a,v,w)\in A\oplus\mathbb Z^{hR}\oplus P:\ a\equiv\sum_{i,j} v_{ij} \eta^i\pmod{bA}\right\}.
$$

With a′ denoting quadratic conjugation, use

$$
q=2aa'+(d-2)\|v\|^2+2\|w\|^2,\qquad
E_t=e^{2t}a^2+e^{-2t}(a')^2+(d-2)\|v\|^2+2\|w\|^2.
$$

The form is even integral, has the required signature and reflection property, and

$$
D=5b^4(d-2)^{hR}2^{B_0}[\mathbb Z^{B_0}:P]^2,\qquad \log D=O(d).
$$

Indeed the two-dimensional norm block has absolute determinant 5, and the congruence has index b². Multiplying a by the unit η and shifting i cyclically, with the sign of ηʰ modulo b at the wrap, preserves Λ and q while shifting t by L₀. Thus both primal and dual theta functions have period L₀ in t.

# The isolated contribution

A vector with w nonzero has Eₜ ≥ 2d. If ‖v‖² ≥ 2 one has Eₜ ≥ 2(d−2). For zero labels and nonzero a one has a ∈ bA, hence Eₜ ≥ 2b². If ‖v‖² = 1 then a ≡ ±ηⁱ modulo bA, so aa′ ≡ 1 modulo b. Unless aa′ = 1, its absolute value is at least b−1.

The norm-one elements are exactly ±ηᵏ for k integral. Any norm-one element with first coordinate > 1 has integer trace ≥ 3, and η realizes 3, so division by powers of η proves the assertion. For each such signed power exactly one choice of i and label sign is permitted, by the definition of h and b > 2. There are R choices for j. Taking w zero gives q = d and the contribution

$$
2R\exp(-\pi sd+\pi iud)\sum_{k\in\mathbb Z}\exp\big(-4\pi s\sinh^2(t+kL_0)\big).
$$

All other nonzero vectors have energy at least 2(d−2).

# Average

Set ℓ = L₀/R and use

$$
\Xi_t(s,u)=\frac1R\sum_{j=0}^{R-1}\Theta^\Lambda_{t+j\ell}(s,u)
$$

and the corresponding dual average. This has constant term one, positive multiplicities, period ℓ in t, even integral q on the primal side, and the exact scalar inversion above. The isolated contribution becomes

$$
2\exp(-\pi sd+\pi iud)\sum_{n\in\mathbb Z}\exp\big(-4\pi s\sinh^2(t+n\ell)\big).
$$

The remaining nonzero contributions have energy at least 2(d−2). In fact primal multiplicities are integers through all energies below min(R(d−2),2b²). Cyclic permutation of the R replicas in all rows preserves Λ and both forms. As R is prime every orbit has size R unless v is constant in the replica index. A nonzero fixed v costs at least R(d−2). For vanishing v, nonzero a costs at least 2b², while a = 0 gives a term independent of t. This proves the integrality assertion.

The period ℓ is of order (log d)³/d, hence little-o of (log log d/log d)³. Global integrality of both primal and dual multiplicities and the additive relations among distinct short vectors of a single field have not been imposed. The construction is due to the intersections assignment.
