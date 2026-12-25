# Salem campaign · 16c · A collective endpoint gap bound and its one-sided limit

**Endpoint limit for the attempted application.** The rounding theorem [16b](16b-polylogarithmic-coefficient-bounds-by-reverse-minkowski.md) preserves feasible endpoint prescriptions. In the Salem setting the real zeros forced by arithmetic significantly constrain the lengths of gaps. We give a bound using all the positive reciprocal zeros together, then a one-sided analytic construction showing its order is sharp for just these constraints.

# 1. A coefficient inequality

Let X(z) = Σ xⱼzʲ have bounded coefficients, x₀ ≠ 0 and x₁ = ⋯ = xₖ₋₁ = 0. Assume it vanishes at ρᵢ = exp(−Lᵢ) for 1 ≤ i ≤ m, counting multiplicities, with 0 < Lᵢ ≤ 1. Define

$$
\mu=\sum_i L_i,\quad L_*=\min_i L_i,\quad
B(z)=\prod_i\frac{\rho_i-z}{1-\rho_i z}=\sum_{j\ge0} b_jz^j,\quad D=\sum_j|b_j|.
$$

Then

$$
D\ll 1+\sqrt{m\log(2m/L_*)},\qquad
\frac{\sup_j|x_j|}{|x_0|}D\ge [z^j]B^{-1}\quad(0\le j<k).\tag{1}
$$

**Proof.** Integrate the boundary derivative of the argument of the finite Blaschke product to get Σ j|bⱼ|² = m. This derivative is a sum of m Poisson kernels whose squared integrals are individually O(1/L_*). Thus Σ j²|bⱼ|² ≪ m²/L_*. For indices 1 through m/L_* use Cauchy–Schwarz with the first sum and the harmonic series. On the tail use the second sum and the sum of inverse squares, giving the claimed bound.

For a single factor Bρ = (ρ−z)/(1−ρz), if X(ρ)=0, the j-th coefficient of X/Bρ equals ρ xⱼ−(1−ρ²)Σₗ≥₁ ρˡ⁻¹ xⱼ₊ₗ by direct multiplication. The series is absolutely convergent and again gives bounded coefficients. Iterating proves that the j-th coefficient of X/B is Σₗ≥₀ bₗxⱼ₊ₗ. For j < k it also equals x₀ times the j-th coefficient of 1/B. These latter coefficients are nonnegative by the expansion

$$
1/B=e^\mu\prod_i\left(1+(1-e^{-2L_i})\sum_{j\ge1}e^{jL_i}z^j\right).
$$

This proves (1) and also, for 1 ≤ u ≤ min(m,j),

$$
[z^j]B^{-1}\ge e^\mu\binom mu\binom{j-1}{u-1}(1-e^{-2L_*})^u.\tag{2}
$$

# 2. Application at the forced prime levels

Let F be the degree-d Salem polynomial of λ = exp L. Put H = log d, h = log H and T = H/h. Suppose L ≍ T⁻³, r ∼ AT with A > 1 fixed and N ∼ Kdr²H for K > 0 fixed. Let X be a nonzero integral polynomial of degree ≤ N divisible by Fʳ and with maximum coefficient ≤ Hᶜ for fixed c > 0. Remove any initial power of z and denote the next occupied index after the constant by k. Then

$$
k\ll H h^2.\tag{3}
$$

The same holds for the reverse. Constants may depend on the fixed parameters.

**Proof.** For any prime p, F(λᵖ) is divisible by p in ℤ[λ] by Frobenius. Unless X(λᵖ)=0, its norm has modulus at least pʳᵈ. Bounding on every conjugate gives

$$
r\log p\le \log(N+1)+c h+NpL/d.
$$

For primes c₀T ≤ p ≤ 2c₀T, the left side is (A+o(1))H. The right side is at most (1+2c₀KA²C+o(1))H if LT³ ≤ C. Fix c₀ sufficiently small that this is impossible. Thus X vanishes also at the reciprocal roots exp(−pL). These m distinct zeros give

$$
m\asymp T/h,\quad L_*\asymp T^{-2},\quad
\mu\asymp 1/H,\quad\log D=O(h).
$$

A single zero gives 1 ≤ Hᶜ exp(−kLᵢ)/(1−exp(−Lᵢ)), so k ≪ T²h and log(2k) = O(h). Put j = k−1 and τ = 1−exp(−2L_*). For

$$
u=\left\lfloor\min\left(m,j,\tfrac12\sqrt{mj\tau}\right)\right\rfloor
$$

positive, the binomial product in (2) times τᵘ is at least

$$
\frac uj\left(\frac{mj\tau}{u^2}\right)^u\ge\frac uj 4^u.
$$

Since |x₀| ≥ 1, (1) and (2) give u = O(h). As m/h tends to infinity, either j = O(h) or mjτ = O(h²), including the case u = 0. Now mτ ≍ 1/H proves (3). Reversal preserves the reciprocal factors.

# 3. Why one-sided integral rounding stops here

For these positive zeros, optionally including the original r copies of exp(−L), we have μ = O(1/H), maximum Lᵢ = O(T⁻²), and log D = O(h). Given any fixed C₂ > 0 and k ≤ C₂ Hh², there exists an analytic series on the disk with coefficients in ℤ of size H to a bounded power depending on C₂ and the fixed parameters, starting with one followed by at least k−1 zeros, and vanishing at the prescribed points with their multiplicities.

**Proof.** Write X = B Σ aⱼzʲ. For j < k use aⱼ = [zʲ]1/B. The expansion above, the elementary symmetric sum bound (2μ)ᵘ/u! and the number of compositions of j into u positive terms give

$$
[z^j]B^{-1}\le e^{\mu+j\max L_i}
\sum_{u\ge0}\frac{(2\mu j)^u}{(u!)^2}
\le e^{\mu+j\max L_i+2\sqrt{2\mu j}}.
$$

For j ≥ k choose aⱼ to make b₀aⱼ + Σₗ₌₁ʲ bₗaⱼ₋ₗ the nearest integer to the sum over l ≥ 1. Then |aⱼ| ≤ exp(μ)/2. The bound for the prefix is exp(O(h)), so the convolution has bounded integral coefficients of size at most exp(O(h))D, as required.

**Scope.** This construction concerns a one-sided infinite series. It omits the finite termination requirement and the ordinary conjugates. It prevents improving the order of (3) by using only the stated positive zeros and a polynomial bound in H on the coefficients, with arbitrary fixed exponent. No contradiction follows with the shorter guaranteed prescriptions in [16b](16b-polylogarithmic-coefficient-bounds-by-reverse-minkowski.md).
