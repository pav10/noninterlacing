# Salem campaign · Batch 5d · Deletion, covariance and the full interval

**Exact covariance identities from deleting positions.** This note gives a positive estimate on nested intervals, together with the reason its sum does not bound the full variance. The test came from the overlapping-shift assignment.

For any finite set A of positions use the lattice Kₐ of integer relations supported there, padding with zeros, and the law with weights q to the power ‖x‖² for 0 < q ≤ 1/2. Write Rᵢ = Xᵢ², Nᵢ for the indicator of Xᵢ ≠ 0, R and N for the respective totals, and

$$
C_{ij}(A)=\operatorname{Cov}_A(R_i,N_j),\qquad p_j(A)=\Pr_A(X_j=0).
$$

# 1. Deleting a site

For j in A, conditioning on Xⱼ = 0 gives the exact equality

$$
C_{ij}(A)=p_j(A)\left(\mathbb E_A R_i-\mathbb E_{A\setminus\{j\}} R_i\right)\ge0.\tag{1}
$$

For the sign take independent copies X,Y. Put U = X+Y and V = X−Y. Given their common class r modulo 2Kₐ these have the same independent law on that class at activity √q, by the bijection proved in [5a](batch-5a-a-necessary-variance-jump-and-its-parity-formula.md). Since Yⱼ = 0 is equivalent to Uⱼ = Vⱼ,

$$
C_{ij}(A)=\mathbb E[(X_i^2-Y_i^2)1_{\{Y_j=0\}}]=\mathbb E_r\sum_{k\in\mathbb Z}\left(\mathbb E[U_i1_{\{U_j=k\}}\mid r]\right)^2 .
$$

For one coordinate each nonempty slice Xᵢ = k, after removing that coordinate, is a translate of the lattice for the zero slice. Its Gaussian sum is bounded by the centered sum, by decomposing the translation along the span and its orthogonal complement and applying Poisson summation in the span. Indeed the dual Gaussian terms are nonnegative and acquire only phases. Dividing by a denominator at least the centered sum gives Pr(Xᵢ = k) ≤ q to the power k². Thus uniformly

$$
\mathbb E_A R_i=O(q),\qquad \mathbb E_A(R_i-N_i)=O(q^4).\tag{2}
$$

# 2. Intervals, chains and thinning

For each i, (1) telescopes as j increases,

$$
\sum_{j=i}^{m-1}\frac{C_{ij}([i,j])}{p_j([i,j])}=\mathbb E_{[i,m-1]}R_i=O(q).
$$

Using positivity and summing over i gives a total O(mq) for the endpoint covariances on all the indicated intervals. The same telescoping holds along any chain that adds one site at a time, keeping i as a fixed test coordinate.

Let Aᵤ retain each of m coordinates independently with probability u. Write a(u) for the mean over that choice of the inner mean of R. Differentiating the finite product measure, one obtains the sum over j of the expected difference of the means with j present and absent. This is equivalent to

$$
u a'(u)=\mathbb E_u\sum_{i,j\in A_u}\frac{C_{ij}(A_u)}{p_j(A_u)} .
$$

Apply (1), integrate, and use (2) to get

$$
\int_0^1\mathbb E_u\operatorname{Cov}_{A_u}(R,N)\,\frac{du}u\le a(1)=O(mq).
$$

# 3. What the jump forces

Under the hypotheses of 5a, the mean of N differs from that of R by O(mq⁴). Consequently the normalized mean of N has the same limits on both sides of q = L/2. Its derivative in log q is Cov(R,N). The secant argument in 5a therefore also forces this mixed covariance divided by mq to diverge somewhere with 2q/L → 1. This is a sum on the single full interval. In the chain bound, the pair i,j is tested on its own interval, and the thinning bound averages over different sets. Neither gives the required full-set bound.

There is an exact illustration of that distinction. On the saturated sliding kernels of [5c, Section 2](batch-5c-sharp-jumps-with-near-shift-or-modular-constraints.md) the mixed covariance at the crossing is asymptotic to W²/4, while the two bounds above are O(W). Indeed (2) gives E(R−N) = o(W), and R/W has bounded moments of every fixed order there. Since 0 ≤ R−N ≤ R, truncating first at R/W ≤ B and then sending B to infinity shows E[(R−N)²] = o(W²). Cauchy–Schwarz and the variance formula of 5c prove the mixed assertion. Thus in general the desired comparison is false, even allowing just the one shift defect described in that example.
