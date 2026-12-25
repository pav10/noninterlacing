# Salem campaign · Batch 4b · Exact edge law for Salem relations

**A local limit for exact algebraic cancellations at the edge.** This proof uses neither a conjectural Salem gap nor an asymptotic pressure theorem. It works if a sequence of Salem numbers λ tending to one exists. Neither existence nor nonexistence of such a sequence is concluded.

# 1. Statement

Let λ be a Salem number of degree d, L = log λ, with L → 0, and let n be integral with d log(6n) = o(nL). Fix c > 1. Put t = cL. At each position take an independent difference Xⱼ of two Poisson variables of mean t/2 each. Set

$$
Y_n=\sum_{j=1}^n X_j\lambda^{-j},\qquad f_n(w)=\frac{\Pr(Y_n=w)}{\Pr(Y_n=0)}\quad (w\in\mathbb Z[\lambda]).
$$

For every fixed T,R, uniformly over signed sums of at most R terms λᵏ with 0 ≤ k ≤ T/L, allowing repeats, we have

$$
f_n(w)=F_c(w)+o(1),\qquad F_c(y)=\frac{\int_{\mathbb R}\cos(xy)e^{-cA(x)}\,dx}{\int_{\mathbb R}e^{-cA(x)}\,dx},\qquad A(x)=\int_0^1\frac{1-\cos(xu)}u\,du.\tag{1}
$$

On the right use only the real value of w. On the left this is exact equality of algebraic integers. The estimate is additive in the ratio. In fact F꜀ is strictly positive on the real axis, so the estimate is also relative on each fixed compact interval of targets.

In particular F꜀(0) = 1 and F꜀(1) = 1−1/c. Thus the loss in insisting on a leading term even when no further position is prescribed is nonvanishing. If a single leading term is separated by k omitted positions, with kL → u ≥ 0 fixed, the limiting ratio is F꜀(exp u), still positive.

# 2. Torus identities and the cost of a new interval

Let χ be a Haar random character of the additive group Γ = ℤ[λ]. This is a d-dimensional torus. Negative powers belong to Γ because λ is a unit. Put a(z) = 1−Re z on the unit circle. Use the notation

$$
G_n(\chi)=\exp\left(-t\sum_{j=1}^n a(\chi(\lambda^{-j}))\right),\quad Z_n=\int G_n,\quad d\nu_n=G_n\,d\chi/Z_n.
$$

Poisson characteristic functions and orthogonality give Zₙ = Pr(Yₙ = 0) and fₙ(w) = E under νₙ of Re χ(w). In particular all these means lie in [0,1].

The sequence Zₙ is log convex, with Z₀ = 1. Indeed the log cost of adding a new position is the integral from 0 to t of the mean of its phase defect a when its coupling is the variable of integration. Increasing any earlier coupling decreases that mean. To verify this, the covariance of any two cosines under nonnegative cosine interactions is nonnegative. Take two copies and write their angles as x+y and x−y. This map preserves product Haar probability by surjectivity. Each cosine difference is −2 sin u(x) sin u(y), while the doubled density is a product of exp(2b cos v(x) cos v(y)) with b ≥ 0. Taylor expansion in the two-copy formula for covariance gives a sum of squares. Translate the positions by a power of the unit to keep the added position fixed. This proves log convexity.

For a lower bound on Zₙ, condition the two Poisson totals to equal ⌊nt/2⌋. This event has probability at least exp(−O(log(6n))) by Stirling. Given the totals, the two readings are independent identically distributed sums. Each has at most exp(nL+O(d log(6n))) possible values. Indeed each embedding at z lies in the disk of radius n max(1,|z|⁻¹)ⁿ. Use real boxes of side 1/3 and two real coordinates per complex pair. Two distinct readings in the same box would have a nonzero algebraic integer difference of absolute norm less than one. The reciprocal Mahler measure equals exp L. Counting boxes proves the bound, and Cauchy–Schwarz now gives

$$
Z_n\ge e^{-nL-O(d\log(6n))}.
$$

For m ≥ 1 and independent copies of the digits in a new block define W = Σ from k = 0 to m−1 of X′ₖ λᵏ. By symmetry, translation invariance and log convexity,

$$
\mathbb E_W f_n(W)=Z_{n+m}/Z_n\ge Z_n^{m/n}.\tag{2}
$$

In particular the lower limit is at least exp(−s) if mL → s > 0.

# 3. Comparing with the real direction

For ε > 0 define the real integral

$$
f_{n,\epsilon}(w)=\frac{\int_{\mathbb R}\cos(xw)\exp[-\epsilon x^2-t\sum_{j=1}^n(1-\cos(x\lambda^{-j}))]\,dx}{\int_{\mathbb R}\exp[-\epsilon x^2-t\sum_{j=1}^n(1-\cos(x\lambda^{-j}))]\,dx}.
$$

For each fixed λ,n,w, this increases weakly with ε and tends to fₙ(w) as ε decreases to zero. For the limit expand the finite product as the characteristic function of Yₙ. Normalized Gaussian integration multiplies frequency b by exp(−b²/(4ε)). Dominated convergence retains precisely the exact zero frequencies. For monotonicity differentiate the ratio. Its derivative is minus the covariance of cos(xw) and x² under the displayed probability. In the two-copy formula put the real variables equal to u+v and u−v. Their cosine difference is −2 sin(uw) sin(vw) and the difference of squares is 4uv. The Gaussian factor separates and the doubled interactions have the nonnegative Taylor expansion used above. Including the minus sign from differentiation gives a sum of squares. Absolute convergence follows from the Gaussian factors and fixed finite interaction sum.

For each fixed x,

$$
L\sum_{j=1}^n(1-\cos(xe^{-jL}))\ \longrightarrow\ \int_0^\infty(1-\cos(xe^{-u}))\,du=A(x).
$$

This is a Riemann sum with a quadratically decaying tail, since nL → ∞. For fixed ε the unnormalized densities converge in L¹ by Gaussian domination. The limiting density without the Gaussian is integrable because A(x) = log |x|+O(1) for |x| ≥ 1, by substitution and integration by parts on the cosine tail. Here c > 1 is essential. Taking ε down to zero after the sequence, both normalized L¹ comparisons hold uniformly in the test frequency w. We have proved

$$
\sup_{w\in\Gamma}(f_n(w)-F_c(w))_+=o(1).\tag{3}
$$

# 4. Saturation on random configurations

Take m = ⌊s/L⌋, with s > T+2 fixed. From the formula for W,

$$
\mathbb E_W F_c(W)=\frac{\int_{\mathbb R}e^{-cA(x)}\exp[-cL\sum_{k=0}^{m-1}(1-\cos(xe^{kL}))]\,dx}{\int_{\mathbb R}e^{-cA(x)}\,dx}\ \longrightarrow\ \frac{\int_{\mathbb R}e^{-cA(e^s x)}\,dx}{\int_{\mathbb R}e^{-cA(x)}\,dx}=e^{-s} .
$$

Indeed the second exponent in the numerator tends to −c(A(exp(s)x)−A(x)), and the original integrable weight dominates. Equations (2) and (3) therefore imply

$$
\mathbb E_W |f_n(W)-F_c(W)|=o(1).\tag{4}
$$

Condition on exactly r signed Poisson marks and any given ordered signs. For each fixed r this has probability bounded away from zero as mt → cs. The r positions are independent uniform indices in [0,m). Thus (4) holds in mean absolute value for every fixed sign pattern under independent uniform positions, even conditioned to any box of positions occupying a fixed positive fraction of the full product.

# 5. From almost every tuple to every tuple

Use the distance

$$
D_n(i,j)=\|\chi(\lambda^i)-\chi(\lambda^j)\|_{L^2(\nu_n)}=\sqrt{2(1-f_n(\lambda^i-\lambda^j))}.
$$

First observe the uniform bound

$$
|f_n(\lambda^a w)-f_n(w)|\le 4|a|t\qquad (a\in\mathbb Z).\tag{5}
$$

For one shift, use the Haar automorphism induced by multiplication by λ. It replaces one interval of n couplings by its translate, removing one cosine and adding one. Each change of expectation is at most 2t by differentiation and boundedness of cosines. Iterate.

We claim Dₙ(i,j) → 0 whenever 0 ≤ i,j ≤ (T+1)/L and L|i−j| → 0, uniformly in the sense of arbitrary such sequences. Fix small δ > 0. For large n, take a and b independently uniform from 0 to ⌊δ/L⌋. By (4) with opposite signs at the two positions, both

$$
\mathbb E_{a,b}D_n(i+a,i+b)^2,\qquad \mathbb E_{a,b}D_n(j+a,i+b)^2
$$

are bounded by twice the supremum of 1−F꜀(y) on |y| ≤ Cₛδ, plus o(1) at fixed δ. Indeed in each case the two independently sampled intervals have relative lengths bounded below and the corresponding real powers differ by Oₛ(δ). By the triangle inequality through i+b this controls the mean square of Dₙ(i+a,j+a) up to an absolute factor. By (5) that square differs from Dₙ(i,j)² by O(cδ). Let δ decrease to zero and use continuity of F꜀ at zero. This proves the claim.

Given any prescribed tuple with exponents through T/L, move each exponent independently forward by a uniform number from 0 to ⌊δ/L⌋. By (4) the mean discrepancy for the perturbed tuple tends to zero at fixed δ. The real argument changes by Oₛ(Rδ). The change in fₙ is at most the sum of the corresponding distances Dₙ, by telescoping the product of unit characters and Cauchy–Schwarz. The claim shows the upper limit of this error tends to zero with δ, since failure would give a sequence with L|i−j| → 0. This proves (1).

# 6. Positivity and the one-mark value

The function exp(−cA(x)) is the characteristic function of the sum of fair signed marks of magnitude exp(−u), with positions on u ≥ 0 from a Poisson process of intensity c. The sum converges absolutely almost surely by finite expectation of the sum of magnitudes. This characteristic function follows by first truncating to a finite interval. It is integrable, so its law has a continuous density p and F꜀(y) = p(y)/p(0), with p(0) strictly positive by the integral.

In fact p(y) is positive everywhere. On the interval 0 ≤ u ≤ log 2, the event of exactly k positive and k negative marks has positive probability. Conditional on it their signed sum has a continuous density positive on (−k/2,k/2) for k ≥ 1, by convolution of densities positive in the interiors of the two opposite intervals. The independent remaining tail has positive probability of lying in some fixed bounded interval. Choose k large enough that y minus every point of that interval belongs to (−k/2,k/2). Convolution gives a continuous density contribution strictly positive at y. Continuity upgrades the inequality between densities from almost everywhere to everywhere.

Finally integrate the derivative of x exp(−cA(x)) on the line. Boundary terms vanish since c > 1, and x A′(x) = 1−cos x. Rearrangement gives F꜀(1) = 1−1/c.

# 7. A deterministic consequence for the phases

Let χ₀ be any character on Γ with

$$
L\sum_{j=1}^n(1-\operatorname{Re}\chi_0(\lambda^{-j}))\le B
$$

for fixed B. For fixed T > 0, on the whole next interval 0 ≤ k ≤ T/L the values χ₀(λᵏ) are uniformly within o(1) of exp(i b λᵏ) for some real b bounded in terms of B,T. The uniform conclusion uses the following argument and does not infer a maximum from convergence of fixed-dimensional distributions alone.

Let μ be the law νₙ translated by χ₀. Symmetry gives

$$
D_{\rm KL}(\mu\Vert\nu_n)=t\sum_{j=1}^n f_n(\lambda^{-j})\big(1-\operatorname{Re}\chi_0(\lambda^{-j})\big)\le cB .
$$

For any event E, applying the log sum inequality to E and its complement yields

$$
\mu(E)\log(1/\nu_n(E))\le cB+\log 2.\tag{6}
$$

Hence events of vanishing probability still have vanishing probability after translation. For indices with L|i−j| → 0, the phase ratio χ(λⁱ)/χ(λʲ) tends to one in probability by Section 5. It does so under μ as well. Since the latter ratio has the original distribution multiplied by the deterministic ratio for χ₀, this forces χ₀(λⁱ)/χ₀(λʲ) → 1. This holds for every sequence of nearby indices, so the deterministic words are uniformly equicontinuous at the rescaled mesh in the limit. Linear interpolation with constant extension at the last fraction of a mesh gives subsequential uniform limits in the circle.

For fixed u₁,…,uᵣ in [0,T], (1) applied to all integral combinations, including repetitions, proves convergence in law under νₙ of the phases at kⱼ = ⌊uⱼ/L⌋ to

$$
\left(\exp(iX e^{u_j})\right)_{j=1}^r,\qquad X\text{ of density }\frac{e^{-cA(x)}}{\int e^{-cA(v)}\,dv} .
$$

This follows by trigonometric polynomial approximation on a finite torus. Choose M so large that the tail probability for |X| > M is less than exp(−8(cB+1)). For every fixed finite set of times and every open neighborhood of the compact curve given by |X| ≤ M, the probability of missing that neighborhood is eventually less than exp(−6(cB+1)). By (6), the probability of missing it under μ is less than 1/4 as well. Some χ and χ₀χ therefore both lie in that neighborhood. Taking shrinking neighborhoods along subsequences shows that every uniform limit of the deterministic words on any such finite set of times is given there by exp(i b exp u) for one |b| ≤ 2M. Compactness in b, using increasing finite subsets of a countable dense set and continuity, gives a single b for the entire limit. This proves the claimed uniform approximation by contradiction. Fixing c, for example c = 2, leaves the asserted dependence.

As a consequence, on an interval of n positions with the same energy bound, all phases at distance at least εn from both ends tend uniformly to one for any fixed ε > 0. Otherwise take a violating position, a following interval of length ⌊1/L⌋ and use the assertion on both sides with linear-length past and future. The reversed direction is legitimate since λ ↦ λ⁻¹ is an automorphism of the Salem field preserving Γ. Subsequence limits on that short interval would be simultaneously exp(i b exp u) and exp(i b′ exp(1−u)). Their exponents differ by a constant in 2πℤ, and differentiation forces both coefficients to vanish. This contradicts the violating position.

**Limit.** The above analysis does not show that a forbidden character or a contradictory leading pattern must exist. In fact every fixed finite real target in (1) has positive limiting ratio. No uniformity for a growing number of marks or for growing T has been assumed.
