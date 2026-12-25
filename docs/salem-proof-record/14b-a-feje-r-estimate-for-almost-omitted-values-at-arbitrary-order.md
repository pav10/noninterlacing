# Salem campaign · 14b · A Fejér estimate for almost omitted values at arbitrary order

**An estimate at an arbitrary first changed coefficient.** This strengthens the one-exception calculation in the rational-substitution assignment. No condition on the number, arguments, or multiplicities of the exceptional points is needed. Counting them with their total Jensen mass eliminates a possible exponential loss in the order of the first coefficient.

# Lemma 1. A bounded disk function

Let U be holomorphic on D with |U| ≤ 1, and write U = u + c zʳ + O(zʳ⁺¹) where 0 < |u| ≤ 1 and r ≥ 1. Set

$$
M=\sum_{U(a)=0,\ |a|<1}\log(1/|a|),\qquad
A=\log(1/|u|)-M.
$$

Zeros are counted with multiplicity. Then A ≥ 0 and

$$
|c|\le e^{-A}\left(1-e^{-2M}+2A\right).
$$

**Proof.** Jensen gives M ≤ log(1/|u|). Let B be the Blaschke product of the zeros, with B(0) = exp(−M). The quotient V = U/B is holomorphic, nonvanishing and bounded by one. These facts follow also by dividing by finite products first and passing to the locally converging Blaschke product. Let K = −log V, whose real part is nonnegative with constant real part A. By Herglotz representation,

$$
[z^j]K=2\int_{\mathbb T}\bar\zeta^j\,d\nu(\zeta)\quad (j\ge1),
\qquad \nu\ge0,\quad \nu(\mathbb T)=A.
$$

The identity U′/V = B′−BK′ gives, at degree r−1 and after division by r,

$$
\frac{c}{V(0)}=B_r-2\int_{\mathbb T}\bar\zeta^r
\left(\sum_{k=0}^{r-1}(1-k/r)B_k\zeta^k\right)d\nu(\zeta).
$$

The sum in parentheses is a Fejér mean of B, hence has modulus at most one by positivity and unit mass of the kernel, first on smaller circles and then by a limit. Wiener’s coefficient inequality gives |Bᵣ| ≤ 1−|B(0)|² by averaging over r-th roots and applying Schwarz–Pick. Since |V(0)| = exp(−A), the claimed bound follows.

# Lemma 2. Consequence for a target near the base value

If g maps D to D and g = c zʳ + O(zʳ⁺¹), let 0 < |w| ≤ 1/2 and suppose the preimages of w have total Jensen mass at most C. Apply Lemma 1 to (w−g)/(1−w̄g) to obtain

$$
|c|\le \frac{|w|e^C}{1-|w|^2}\left(1+2\log(1/|w|)\right).
$$

In particular for |c| bounded below, any sufficiently small w has preimage mass at least log(1/|w|)−log(1+2 log(1/|w|))−O(1). All constants are independent of the order r.

# Lemma 3. Removing a finite collection of points

For a finite subset S of the punctured disk, there is a univalent map ϕ of D into D avoiding S, fixing zero with positive derivative, and satisfying

$$
-\log\phi'(0)\le\frac14\sum_{a\in S}\big(\log(1/|a|)\big)^2.
$$

**Proof.** For a single positive a = exp(−u) use D with the radial slit [a,1) removed. The map z/(1+z)² sends D onto the plane slit along [1/4,∞), and the further slit changes the endpoint to a/(1+a)². Scaling and inverting therefore give derivative 4a/(1+a)² = cosh⁻²(u/2) at zero. Use 2 log cosh(u/2) ≤ u²/4 and rotate for other arguments.

For several points, start with the identity. If a new point is in the current image, remove its unique preimage by a radial slit and precompose by the preceding map for that slit. The preimage has modulus at least that of the given point by Schwarz's lemma. Derivatives multiply, proving the bound.

The same Schwarz argument shows that the Jensen mass of the preimages of any target under a meromorphic function cannot increase on precomposition by ϕ, since it is univalent and fixes zero.

**Use in the next theorem.** A bounded total mass for all exceptional values allows the use of Lemma 2 at the closest level, even if that level is the only one with large mass. To omit a fixed finite grid of well-chosen levels exactly, Lemma 3 instead costs only the sum of squares of the individual logarithmic radii.
