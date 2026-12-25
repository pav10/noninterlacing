# Salem campaign · 17a · The sharp relative-unit gap and a theta variation

**Scope.** Fix a Salem number λ of degree d = 2m ≥ 56. Put K = ℚ(λ), τ(λ) = λ⁻¹, k = K^τ and let O be either ℤ[λ] or the full ring of integers. The two real coordinates of x are x₊, x₋. Choose one embedding σⱼ from each nonreal pair. Define

$$
E_t(x)=e^{2t}x_+^2+e^{-2t}x_-^2+2\sum_{j=1}^{m-1}|\sigma_j x|^2,\qquad q(x)=\operatorname{Tr}_{K/\mathbb Q}(x\tau x).
$$

Every nonzero x in O has Eₜ ≥ d. Unless xτx = 1 it has Eₜ ≥ 3d/2. We classify the next exceptional vectors and give the theta estimate below. The natural metric is never stationary under all determinant-preserving changes of the embedding lengths in sufficiently large degree with λ ≤ 2.

# A trace estimate

Let y be a nonzero algebraic integer in a totally real field of degree m ≥ 28. At most one of the m embeddings may take y to a negative number. Then the mean of the absolute conjugates, counted with field multiplicities, is at least 1.5175 with the following exceptions. At y = 1 the mean is 1. At a root of y² − 3y + 1 = 0 the mean is 1.5.

**Proof.** Set a = (3 − √5)/2, b = (3 + √5)/2 and use natural logarithms. Off the five singularities put

$$
g(x)=|x|-.92\log|x|-.58\log|x-1|-.16\log|x-2|-.13\log|x^2-3x+1|.
$$

On each interval of definition g is strictly convex, by factoring the last polynomial. The entries in each row give the point v, a lower bound for g(v), a lower bound for g′(v) and an upper bound for g′(v), in order of the six intervals.

$$
\begin{array}{r|rrr}-1.5&.128&-.009&-.008\\ .28&1.740&-.060&-.050\\ .55&1.639&.010&.020\\1.64&1.579&.006&.008\\2.31&1.635&-.005&-.001\\3.15&1.577&.007&.009\end{array}
$$

These rational inequalities follow by substitution using

$$
g'(v)=\operatorname{sgn}v-\frac{.92}v-\frac{.58}{v-1}-\frac{.16}{v-2}-\frac{.13(2v-3)}{v^2-3v+1},
$$

$$
\left|\log u-2\sum_{j=0}^{39}\frac{w^{2j+1}}{2j+1}\right|\le\frac{2|w|^{81}}{81(1-w^2)},\qquad w=(u-1)/(u+1),\quad u>0.
$$

Bound the tangent line at the endpoint in the direction where it decreases, using .381 < a < .383 and 2.617 < b < 2.619. This gives g ≥ .10 on the negative half-line and g ≥ 1.57 on the positive half-line. If y avoids the singularities then the sum over all embeddings of each logarithm in g is nonnegative, by the norm of a nonzero algebraic integer. Hence the required mean is at least 1.57 − 1.47/m ≥ 1.5175. The possible singularities for y are 1, 2 and the conjugate quadratic pair. Direct averaging finishes the proof.

# Classification and sharpness

For x nonzero in O apply the estimate to y = xτx in k. The nonexceptional embeddings of y are positive since they are |σⱼx|². The other embedding has value x₊x₋. Arithmetic-geometric mean gives

$$
E_t(x)\ \ge\ 2\sum_{\sigma:k\hookrightarrow\mathbb R}|\sigma y|.
$$

At y = 1, x is a relative unit in O since τ preserves O. For y² − 3y + 1 = 0 one has (y − 1)² = y and y⁻¹ = 3 − y in O. Thus x = (y − 1)u where u is a relative unit. In both cases the converse follows by multiplication. Apart from these at most three cosets, all nonzero vectors have Eₜ ≥ 1.5175d.

The factor 3/2 is attained for full rings of integers of arbitrarily large degree. Take any totally real k of large degree containing √5, for instance the maximal real subfield of a cyclotomic field of conductor a growing power of 5. There is an integral z ∈ k with a distinguished embedding > 2 and all other embeddings in (−2,2). Indeed the symmetric box of widths 2B, 2, …, 2 in the embedding lattice contains a nonzero integer for B large by Minkowski. Its first absolute coordinate is ≥ 1. Use widths 1 instead of 2 at the other coordinates to make the first absolute coordinate ≥ 2^{m−1} by the norm, and change sign if needed. The unique exceptional embedding forces ℚ(z) = k. The polynomial X² − zX + 1 is irreducible over k by its negative discriminant at the ordinary embeddings. Its larger real root generates a Salem field with fixed field k. The integral x = (1 + √5)/2 has xτx = (3 + √5)/2. Equality holds at t = 0.

# Exact first range

The relative units with positive first coordinate have logarithms forming a nonzero discrete subgroup ℓℤ of ℝ. Indeed λ belongs to the group and a bounded log interval bounds both real coordinates, with all other moduli equal to one. The lattice has finitely many such points. Write ε for the positive generator greater than one. Some power is λ, so ℚ(ε) = K, and ε is Salem. All relative units are ±εʲ with j integral and

$$
E_t(\pm\varepsilon^j)=d+4\sinh^2(t+j\ell).
$$

At a cutoff d + R with 0 ≤ R < d/2 the exact count of nonzero vectors is twice the number of j satisfying |t + jℓ| ≤ arsinh(√R/2).

# Theta estimate and variation

Write Θ(t) = Σₓ exp(−π Eₜ(x)). Uniformly in t,

$$
\Theta(t)=1+2e^{-\pi d}\sum_{j\in\mathbb Z} e^{-4\pi\sinh^2(t+j\ell)}+O(e^{-(\pi+.32)d}).
$$

Indeed balls of radius √d/2 about the scaled lattice points have disjoint interiors. Volume comparison bounds the count through squared length ud by (1 + 2√u)^d. For fixed integer r ≥ 0 the sum outside zero and the relative units, weighted additionally by (1 + Eₜ)^r, is bounded by

$$
\sum_{j\ge0}(2+1.5d+j)^r e^{-\pi(1.5d+j)}\left(1+2\sqrt{1.5+(j+1)/d}\right)^d.
$$

The derivative of log(1 + 2√u) is below .24 for u ≥ 1.5. Since 1.5π − log(1 + 2√1.5) > π + .32, the sum is Oᵣ(dʳ exp(−(π + .32)d)).

Now scale the real contribution to the energy by exp(v), and the nonreal contribution by exp(−v/(m−1)). This preserves lattice covolume. For the associated Θ(t,v), if λ ≤ 2 and d is sufficiently large, then

$$
\partial_v\Theta(t,0)\le-c\ell^{-1}e^{-\pi d}\qquad(t\in\mathbb R)
$$

for an absolute c > 0. The energy derivative on εʲ is 4 sinh²(t + jℓ), so every relative unit contributes nonpositively. At least 1/(2ℓ) of the points t + jℓ lie in [1/4,5/4], since ℓ ≤ log 2. On this interval 4 sinh² u exp(−4π sinh² u) has a positive absolute minimum. The r = 1 estimate absorbs the other derivatives since the absolute energy derivative is bounded by Eₜ. Termwise differentiation follows from Gaussian domination locally in v. This excludes a theta maximum at any of these metrics under the full space of embedding scalings.

**Limit.** The main term allows growth proportional to 1/ℓ. Controlling it from above by a bound of smaller order is a separate issue. Proofs developed in the digits assignment, with the sharpness family added in review.
