# Salem campaign · 17 · Relative units, lattice slopes and scalar theta tests

**Completed report · 22 December 2026.** The batch tested whether an isolated set of short relative units, plus modular inversion or stability of lattice volumes, can force a lower bound on the translation length. We proved two uniform estimates and constructed a countermodel for the scalar theta inference. The Dobrowolski scale remains unrestricted by these results.

# Results and checks

[17a. Sharp gap and theta variation](17a-the-sharp-relative-unit-gap-and-a-theta-variation.md). For Salem degree d ≥ 56 and either the full ring of integers or ℤ[λ], use the standard embedding metric with the two real coordinates scaled by exp(t) and exp(−t). All nonzero elements with squared length below 3d/2 are relative units. With ε the primitive positive generator and ℓ = log ε, their possible squared lengths are

$$
d+4\sinh^2(t+j\ell),\qquad j\in\mathbb Z.
$$

The constant 3/2 is sharp in unbounded degree for full rings. We classify all vectors below 1.5175d. The Gaussian sum at parameter one has an exponentially isolated main term from the relative units. A volume-preserving transverse deformation rules out a stationary point anywhere on this family of metrics for λ ≤ 2 in sufficiently large degree.

[17b. A simultaneous determinant for lattice slopes](17b-a-simultaneous-determinant-bounds-the-full-spread-of-lattice-slopes.md). If α generates a number field and is a nonzero algebraic integer, in every full lattice preserved by multiplication by α, with arbitrary embedding weights, the full spread of logarithmic covolume slopes is at most log M(α). In particular every rank-r sublattice W in a rank-d such Λ satisfies

$$
\log\operatorname{covol}W\ge\frac rd\log\operatorname{covol}\Lambda-\frac{r(d-r)}d\log M(\alpha).
$$

The stronger flag inequality bounds all crossings simultaneously. Its one integral determinant has absolute value one for M(α) < 2. These are relative estimates. In the Salem order the scale of the mean still depends on the root discriminant.

[17c. Countermodel for the theta inference](17c-the-scalar-theta-identities-admit-periods-below-the-target-scale.md). A positive average of Lorentzian theta functions has exact scalar inversion, the indicated isolated contribution, even integral quadratic values and integral primal multiplicities up to a growing range, with period of order (log d)³/d. This rules out the specified collection of scalar tests. It leaves the relations of addition within a single field available for other arguments.

# Decision and sources

The theta route is closed for those scalar constraints. Reopen only with genuinely additional arithmetic information. The simultaneous determinant supplies such information for lattice flags, though a direct consequence for log λ is still missing. The three proofs are credited respectively to the digits, joint and intersections assignments, with checks and additions in review.

**Related work for the previous batch.** [Kolpakov, The first slope on an arbitrary set of active positions](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-21/the-first-slope-on-an-arbitrary-set-of-active-positions.md), section “Shifting the minimizing lattice”, uses quotient bounds and sums of shifted images for a primal problem. This is closely related to the lattice step of [16a](16a-all-dual-sublattice-volumes-from-polynomial-determinants.md) for dual windows. The campaign records proofs without claiming priority.
