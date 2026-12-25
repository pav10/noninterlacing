# Salem campaign · 10b · Exact Walsh moment rates of the signing set

**A test of hidden parity constraints among exact signings.** Use the [Salem signing theorem and its notation](10a-the-signing-threshold-for-salem-powers.md). Assume c ≥ 1/log 2, m = nL, d log(6n) = o(m), and sample S under Q, the support law conditioned on a fair signing returning exactly. Put k = |S|, u = c log 2, and C equal to the set of all returning signings on S. Set

$$
\widehat\mu(U)=|C|^{-1}\sum_{x\in C}\prod_{i\in U}x_i,\qquad M_r=\sum_{U\subseteq S}|\widehat\mu(U)|^r.
$$

For every fixed even integer r ≥ 6 the following convergence holds in Q-probability.

$$
\frac{\log M_r}m\longrightarrow \max\{0,r/2-(r/2-1)u\}. \tag{1}
$$

The fourth moment has an additional term.

$$
\frac{\log M_4}m\longrightarrow \max\{0,2-u,1-c\log(4/3)\}. \tag{2}
$$

Both estimates hold uniformly for all subfamilies C′ of C with |C′| ≥ |C| exp(−o(m)), meaning that the loss can be any prescribed o(m) in the logarithm. All tails at fixed tolerance are exponentially small. In particular if c > 1/log 2, every such subfamily has affine span of codimension o(k) in the Boolean cube. This is a restriction even on constraints chosen after seeing S.

# 1. Block estimate for vector labels

Take a fixed finite distribution π on nonzero vectors in ℤʳ. At each occupied position i independently draw vᵢ with law π, and let H(S) be the probability of the vector equation Σ vᵢλⁱ = 0. Suppose π is symmetric. Put ρ_s equal to the maximum π-mass of a real linear subspace of dimension s, including ρ₀ = 0. With the convention −log 0 = infinity, define

$$
D_\pi(c)=\min_{0\le s\le r}\left(s-c\log\rho_s\right).
$$

For every ε > 0, outside Q-probability exp(−Ω(m)),

$$
H(S)\le\exp((-D_\pi(c)+\epsilon)m). \tag{3}
$$

Indeed orthogonality expresses H as an integral over r independent characters with occupied-site factors Σ π(v)χ_v(λⁱ) of modulus at most one. Use the blocks and regularity event G in Sections 1–3 of 10a. Given counts, the conditional average of the product on a regular block with count kⱼ is bounded in modulus by

$$
\left|\sum_v\pi(v)u_{j,v}\right|^{k_j}+k_j(k_j-1)/b.
$$

If the vectors with |u| ≥ δ have rank s, the mean inside the absolute value is at most min(1,ρ_s+δ). Apply (4) of 10a to the active pattern in all blocks, and sum over at most 2 raised to |supp π|J patterns. Use the same parameter order as in 10a. The finite list makes the loss arbitrarily small. This gives E[1_G H] ≤ exp((−D_π(c)+ε/3)m) under the original support law. Markov gives the required exponential tail there on G. Under Q, the density on the event f ≤ exp((−1+ε/4)m) is at most exp((ε/4+o(1))m) by (5) of 10a. The complementary event and failure of G have exponentially small Q-probability by that theorem. This proves (3).

# 2. Sections of the even sign cube

Let π be uniform on the 2 raised to r−1 sign vectors with product one. Any s-dimensional subspace has at most 2ˢ sign vectors by injection onto s independent coordinates. Thus ρ_s ≤ 2 raised to 1+s−r. For even r ≥ 6 and r/2 < s < r the stronger estimate is

$$
\rho_s\le 2^{-(r-s)(r-2)/r}. \tag{4}
$$

Write h = r−s. Express the subspace as a graph (x,Ax) over s coordinates. Let p be the fraction of the free sign assignments x with Ax a sign vector and the product of all coordinates one. The desired inequality is p ≤ 2 raised to 2h/r−1, since the contributing mass is 2 to the power 1−h times p. We can assume p > 1/2.

In each coordinate direction some edge has both ends in the successful assignments, since otherwise at most half the cube succeeds. Taking differences shows every matrix entry lies in {0,1,−1}. In the chosen edge direction, the number of flipped dependent signs equals the number of nonzero entries in that column. Product parity makes this number odd.

Put C_j = 2⁻ʲ binom(j,⌊j/2⌋). Take independent uniform signs ξ in h dimensions. For a successful x the probability that ξ·Ax is zero for h even, or one for h odd, is C_h. For fixed ξ each coefficient of ξA is an odd nonzero integer. The corresponding probability for random x is at most C_s. To see this, absorb the signs of the coefficients and regard x as a subset. Subsets giving one weighted sum with strictly positive weights form an antichain. A random maximal chain visits at most one member, and a subset of size j is visited with probability 1/binom(s,j), proving the bound. Consequently p ≤ C_s/C_h.

For completeness put l = (s−h)/2 and R = r/2 = h+l. The ratios C_(j+2)/C_j are (j+1)/(j+2) for even j and (j+2)/(j+3) for odd j. Hence

$$
\log(C_h/C_s)\ge \sum_{i=1}^l\frac1{h+2i+1}\ge\frac l{R+2}\ge\frac{l\log2}{R}\qquad(R\ge5).
$$

The middle bound is Jensen. For R = 3 the possible ratios C_s/C_h for h = 1,2 are 5/8 and 3/4. For R = 4 and h = 1,2,3 they are 35/64, 5/8, 5/6. Each is at most 2 to the power −l/R by raising to power R. This proves (4). For r = 4 and h = 1 the same argument gives p ≤ 3/4. In that case the hyperplane equation x₁+x₂ = x₃+x₄ gives six of the eight possible assignments, attaining mass 3/4.

# 3. Moment upper bounds

By Walsh orthogonality M_r is 2ᵏ times the probability that r independent uniform members of C have coordinatewise product one. Equivalently

$$
M_r=H(S)/f(S)^r
$$

for the even sign distribution above. The signing theorem gives log f = −m+o(m) and k = cm+o(m) with the stated tail convention. For s ≤ r/2 the bound from (3) on log M_r divided by m is at most

$$
r-s-u(r-s-1),
$$

maximized at s = r/2 since u ≥ 1. For s ≥ r/2 and r ≥ 6 equation (4) bounds it by (r−s)(1−u(r−2)/r), whose maximum is at r/2 or r. For r = 4 use the 3/4 bound at s = 3. These give all claimed upper bounds. Restriction to a subfamily increases the normalized nonnegative tuple count by at most (|C|/|C′|)ʳ.

# 4. Matching lower bounds

The empty Walsh coordinate contributes one. Parseval gives M₂ = 2ᵏ/|C|. Power means over all 2ᵏ coefficients give

$$
M_r\ge 2^{k(1-r/2)}M_2^{r/2}.
$$

These prove all lower bounds except the third term in (2), which is needed only if c log(3/2) ≥ 1. Take the distribution on 0,1,−1 with probabilities 2/3,1/6,1/6. In (3) the same proof works with an atom at zero by including it in the subspace of active labels at every block. The zero vector has mean one identically. Thus ρ₀ = 2/3, ρ₁ = 1 and D_π(c) = 1. It follows with the same exponential tails that

$$
\sum_{z\in\{0,\pm1\}^S:\,\sum z_i\lambda^i=0}4^{-|\operatorname{supp} z|}\le(3/2)^k\exp(-m+o(m)). \tag{5}
$$

Let N_z count ordered pairs in C′ with (x−y)/2 = z. With t = 1/2,

$$
\sum_z N_z t^{|\operatorname{supp}z|}\ge |C'|^2 ((1+t)/2)^k.
$$

Indeed each factor t on disagreement and one on agreement equals (1+t)/2 + ((1−t)/2)xᵢyᵢ. Every term after expansion has a nonnegative coefficient and averages to a square. The empty term gives the bound. The resulting z returns. Two pairs with the same difference also give a parity tuple, since on each coordinate they either both agree or both disagree.

Using differences, Cauchy–Schwarz and (5) give

$$
M_4(C')\ge\frac{2^k\sum_z N_z^2}{|C'|^4}\ge(3/4)^k\exp(m-o(m)).
$$

This proves (2). For c > 1/log 2 take even r sufficiently large that the maximum in (1) is zero. If a subfamily has affine codimension a over the field with two elements, mapping a sign to its bit, then the 2ᵃ characters on the orthogonal space have modulus one on average. Hence a log 2 ≤ log M_r = o(m), as asserted.

**Limit.** These results show that a large fixed number of adaptive parity constraints proportional to k cannot hold. Ordinary congruence constraints of codimension O(d) are much smaller than k here. No proof that Salem arithmetic forces proportional codimension has been found. The high even moment test was proposed by the signing-code assignment. The subspace bound and the ordinary-difference lower estimate supply the sharp exponents.
