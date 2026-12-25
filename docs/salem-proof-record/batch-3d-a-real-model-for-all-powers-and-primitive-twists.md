# Salem campaign · Batch 3d · A real model for all powers and primitive twists

**Result.** Full numerical inequalities for all positive powers and primitive twists can coexist with the required small cross-resultants and exact Newton identities through any fixed power of the degree below 1/2. This statement concerns real polynomials. It gives no algebraic counterexample to either conjecture.

# 1. Precise statement

Take 0 < ε < 1/2. For all sufficiently large even d put

$$
H=\log d,\quad h=\log H,\quad L=C(h/H)^3,\quad J=\lfloor d^{1/2-\epsilon}\rfloor .
$$

An absolute constant C can be chosen so that there is a real monic reciprocal polynomial F of degree d with the two roots exp(±L) and d−2 simple nonreal roots of modulus one. Its leading and trailing coefficients through offset J are integers. The polynomial itself is nonintegral. No quotient of distinct roots is torsion.

Let Fᵣ denote the monic polynomial of rth powers. Define

$$
P_{rs}=\begin{cases}\log|\operatorname{Res}(F_r,F_s)|&r\ne s,\\ \log|\operatorname{disc} F_r|&r=s,\end{cases}\qquad T_m(r,s)=\sum_{a\mid m}\mu(m/a)P_{ar,as}.
$$

All the following inequalities hold simultaneously for every positive integer r,s,m and prime p. The variables i,j in the last two statements are positive integers.

$$
P_{rs}\ge0,\quad T_m(r,s)\ge0,\quad\log|\operatorname{Res}(F,\Phi_m)|\ge0,
$$

$$
P_{sp^i,s}\ge d(1+v_p(s))\log p,\qquad T_{p^j}(sp^i,s)\ge d\log p.
$$

For r ≠ s, the twist is the sum of log distances over all ordered pairs of powered roots with the second root rotated by every primitive mth root of unity. This follows by factoring a difference of powers and applying Möbius inversion. On the diagonal this interpretation omits coinciding original labels. For m > 1 putting them back adds d log Φₘ(1) ≥ 0 because the product of root moduli is one. Resultants of Fᵣ against every cyclotomic polynomial also have modulus at least one, since Φₘ(Xʳ) is a product of cyclotomic polynomials.

For each fixed K ≥ 1 and every pair of distinct primes p,q in [KH²/h,2KH²/h],

$$
d(p+q)L-P_{pq}\gg dh^2/H .
$$

Thus the loss in [3a](batch-3a-what-distinct-prime-powers-must-contribute.md) can hold even pointwise. The examples assert numerical lower bounds only. They do not have the full integer divisibilities of algebraic conjugate sets.

**Relation to the record.** [Archive message 511](https://github.com/pav10/noninterlacing/tree/b70a88aac99ca086dda83e69c4bea74fadafcbab/docs/salem-chat-archive) proposed the untwisted obstruction and indicated further extensions. We give a proof including the simultaneous primitive twists, all ordinary cyclotomic resultants, and a high band of prescribed moments entirely above the square root of the degree. The angular assignment supplied the covariance and sampling method. The simultaneous rounding and small displacement below allow the full stated prefix. There is no claim of priority.

# 2. A positive covariance on a high interval

We may decrease ε and assume ε < 1/100 throughout the construction. Set

$$
B=12,\quad Y=H^B,\quad Z=H^3,\quad W=d^{0.56},\quad M=\lfloor d^{0.60}\rfloor,\quad T=\log(M/W),\quad A=A_0=1/4.
$$

Let q always denote a prime in prime-indexed products. Write j_q = ⌊log Y/log q⌋. Choose

$$
a=\frac{12B h}{A H},\qquad t=\frac{60B h}{A H},\qquad U_q(x)=\sum_{j=1}^{j_q}\cos(jx).
$$

On a product of circles with normalized Haar measure, one coordinate x_q for each prime up to M, split the primes up to Z into three groups

$$
I_1=\{q\le\beta H\},\quad I_2=\{\beta H<q<\gamma H^2/h\},\quad I_3=\{\gamma H^2/h\le q\le Z\}.
$$

Here β,γ are fixed sufficiently small positive constants, less than one. Use the equal mixture of the following three probability densities. Each density leaves all coordinates it does not mention independent and uniform.

$$
1-2a\sum_{q\in I_1}U_q(x_q),\qquad 1-\operatorname{Im}\prod_{q\in I_2} f_q(x_q),\qquad \prod_{q\in I_3}(1-2a U_q(x_q)).
$$

The function f_q is exp(it U_q) times a unit scalar making its integral positive real. The first density is at least 1/2 for small β. Indeed the sum of j_q over q ≤ √H is O(√H h), and that over √H < q ≤ βH is O(BβH/h) by the prime number theorem. In groups two and three j_q is bounded in terms of B. The last density is therefore positive. The middle one is nonnegative, integrates to one and has the stated normalization since the integral of each unadjusted exponential is 1+O(t²).

Use this mixture to form the real matrix

$$
K(n,l)=\mathbb E\cos\!\left(\sum_{q\le M}(v_q(n)-v_q(l))x_q\right),\qquad 1\le n,l\le M.
$$

It depends only on the ratio, and K ≥ I/6 in the positive semidefinite order. This follows by using the first density’s uniform lower bound and orthogonality of distinct integer characters. Write K(r,s) also for the value at a reduced ratio.

**Lemma 1.** If the reduced ratio is a power, positive or negative, of one prime q ≤ Z and the absolute exponent is at most j_q, then

$$
K(r,s)\le-\frac{2Bh}{AH}.
$$

If at least two primes occur, a nonzero coefficient requires all of them to be in group two or all in group three. In group two its size is O(t³), and in group three it is O(a²). In particular K(p,q) = a²/3 for distinct primes in group three.

For the first and third densities this is direct expansion. In the middle group, the zero Fourier coefficient of f_q is 1−O(t²). The product of these coefficients is at least 3/4 since the group has O(γ H²/h²) members. For 1 ≤ |j| ≤ j_q the jth coefficient is it/2+O(t²) by Taylor expansion and evenness. All other nonzero harmonics are O(t²). The imaginary part of a product with one active prescribed harmonic is at least t/4, after including the inactive factors. With two active harmonics the possible order-t² term is real. With three or more the whole product is O(t³). These facts give the bounds after the mixture weight 1/3.

For n let n₀ be its factor supported on primes at most Y, including full multiplicities. Add a symmetric matrix E with zero diagonal to K. For a reduced ratio q to a nonzero signed power of absolute exponent at most j_q, with q ≤ Z and both n₀,l₀ at most exp(h³), put

$$
E(n,l)=-\frac{2\log q}{AH}\min(v_q(n),v_q(l)).
$$

All other entries are zero. Each absolute row sum is O(h⁴/H) since there are at most 2j_q possible neighbors per contributing prime and Σ v_q(n) log q ≤ h³ for the retained smooth part. Thus K+E is positive definite for large d. This correction ensures that the twist at a power of the very same prime retains its logarithmic gain.

Take centered real Gaussian variables Sₙ on W < n ≤ M with covariance

$$
\mathbb E S_n S_l=\frac{AdH}{T}(K(n,l)+E(n,l))+\mathbf1_{n=l}\frac dT(A_0T-\log n_0)_+.
$$

Elsewhere set Sₙ = 0. For finite real sequences v define

$$
Q_{rs}(v)=\sum_{k\ge1}v_{rk}v_{sk}/k,\qquad c_{rs}=1-\frac{|\log(r/s)|}{T}.
$$

**Lemma 2.** One can choose these variables with the following simultaneous estimates for r,s ≤ Y. For r ≠ s,

$$
Q_{rs}(S)=AdH c_{rs}K(r,s)-2d c_{rs}\log q\left(v_q(\min(r,s))+\frac1{q-1}\right)+O(dH^{-10}).
$$

The entire second term is included only when the larger index divided by the smaller is a positive power of a prime q ≤ Z. On the diagonal,

$$
Q_{rr}(S)=AdH+d\left(A_0T-\log r-\sum_{q\le Y}\frac{\log q}{q-1}\right)+O(dH^{-10}).
$$

In addition, with bounds valid as d tends to infinity,

$$
\max_n|S_n|\ll\sqrt d H,\qquad \sup_\theta\left|\sum_n S_n\cos(n\theta)\right|\le d^{0.80+o(1)},\qquad \left|\sum_{k\ge1}S_{rk}/k\right|\le d^{0.22+o(1)}\sqrt r\quad(r\ge1).
$$

**Expectation.** The active k lie between W/min(r,s) and M/max(r,s), with lower boundary excluded. Their harmonic sum is Tcᵣₛ + O(Y/W). Averaging v_q(k) with these weights gives Tcᵣₛ/(q−1)+O(HY/W) as an unnormalized sum. Indeed sum over the divisibilities by qʲ. Up to the lower boundary the error in each inner harmonic sum is O(Y/W). Beyond that boundary the sum of the actual and predicted tails is O(HY/W). Summing with weights log q for q ≤ Y gives a negligible error.

For u = 1/log Y,

$$
\sum_{k\le M}\frac{(k_0)^u}{k}\le(1+\log M)\prod_{q\le Y}(1-q^{u-1})^{-1}\le\exp(O(h)).
$$

For the last bound use qᵘ ≤ e, treat the first few primes separately and sum reciprocals. Hence excluding smooth parts larger than exp(h³)/Y loses at most exp(−Ω(h²)) in harmonic mass. This absorbs all factors of fixed polynomial size in H. The positive-part truncation on the diagonal has an even smaller loss because A₀T grows proportionally to H. These computations give the asserted expectations.

**Concentration of quadratic expressions.** The covariance is O(d) in every entry and vanishes when the factors supported on primes larger than Y differ. Wick’s formula bounds the variance of each Q by a constant times

$$
d^2\sum_{\substack{k,l>W/Y\\ k/k_0=l/l_0}}\frac1{kl}
\le d^2(Y/W)^u\sum_{b\ge1} b^{-2+u}\prod_{q\le Y}\frac1{(1-q^{-1+u})(1-q^{-1})}
\le d^2\exp(-\Omega(H/h)).
$$

For the inequality write k = bk₀ and l = bl₀ and insert (kY/W)ᵘ ≥ 1. Chebyshev’s inequality and a union bound over the at most Y² pairs prove the simultaneous errors with probability tending to one.

**Concentration of the linear expressions.** For the reduced ratio n/l = a′/b′ the absolute covariance divided by d is at most a constant times

$$
D(a',b')=w(a')w(b')+\mathbf1_{\{a'/b'=q^{\pm j},\ q^j\le Y\}},\qquad w(a')=\mathbf1_{\{a'\ {\rm supported\ on\ primes}\le Z\}}(C_1h/H)^{\omega(a')}.
$$

Here ω counts distinct prime factors. The product bound follows from the one-coordinate estimates in Lemma 1, using O(t) per active coordinate in group two, with C₁ large. The extra indicator covers E. The resulting sum satisfies

$$
\sum_{\substack{a',b'\ge1\\\gcd(a',b')=1}}\frac{D(a',b')}{\max(a',b')}\le\prod_{q\le Z}\left(1+\frac{C_1h}{H(\sqrt q-1)}\right)^2+O(\log Y)=d^{o(1)}.
$$

The logarithm of the product is O(h√H) by summing even over all integers through Z. The ratio here is reduced, so the extra indicator contributes only pairs (1,qʲ) and (qʲ,1), of total cost at most twice the harmonic sum through Y.

Writing n = ga′ and l = gb′ now bounds the variance at a point of the cosine sum by dM times d to a vanishing power. For the potential at r, write k = ga′ and l = gb′ in its variance. Both rk and rl must exceed W, so

$$
\sum_{g>W/(r\min(a',b'))}\frac1{g^2a'b'}\ll\frac r{W\max(a',b')}.
$$

This gives variance at most (dr/W) times d to a vanishing power. Gaussian tails and a union bound over r ≤ M, the coordinates, and a mesh of width d⁻⁴ for θ give the three bounds. Interpolation between mesh points uses the derivative bound M² max|Sₙ|. The potentials vanish for r > M. This proves Lemma 2.

# 3. Biasing cyclotomic products and imposing exact low moments

Set

$$
X=\lfloor d^{1/2-\epsilon/4}\rfloor,\quad \kappa=1/4-\epsilon/4,\quad B_r=-\mathbf1_{r\le X}\,d^\kappa\sqrt r,\qquad U_n=\sum_{j\ge1}\mu(j)B_{nj}/j.
$$

Möbius inversion gives Σₖ Uᵣₖ/k = Bᵣ. Also |Uₙ| ≤ twice d to the power κ times √X by summing j to the power −1/2. In particular

$$
\max|U_n|\ll d^{1/2-3\epsilon/8},\qquad \sum |U_n|\ll d^{1-5\epsilon/8} .
$$

For each n ≤ J choose a power sum Tₙ in the integer residue class modulo n prescribed by Newton’s identities from the preceding choices. Round the target exp(nL)+exp(−nL)+Uₙ to the two neighboring points of the class with probabilities making the error Eₙ have conditional mean zero. Thus |Eₙ| ≤ n. Set Eₙ = 0 for larger n. This use of Eₙ as a scalar differs from the earlier matrix E(n,l).

For fixed r the successive nonzero terms Eᵣₖ/k are martingale differences bounded by r. The bounded-difference inequality for martingales and a union bound over r ≤ J give a choice with

$$
\left|\sum_k E_{rk}/k\right|\ll H\sqrt{rJ}\qquad(r\ge1).
$$

Set vₙ = Sₙ+Uₙ+Eₙ. The two added terms have squared norm with weights 1/k along any progression rk bounded by

$$
\sum_k (U_{rk}+E_{rk})^2/k\ll H(d^{1-3\epsilon/4}+J^2).
$$

By Cauchy–Schwarz all conclusions of Lemma 2 about Q persist for v with the same order of error. In addition

$$
\max |v_n|\ll\sqrt d H,\qquad \sup_\theta\left|\sum_n v_n\cos n\theta\right|\ll d^{1-c},\qquad \sum_k v_{rk}/k=B_r+O(d^{\kappa-c}\sqrt r).
$$

Here and below c is some positive constant depending on ε which may be decreased at finitely many steps. We used Σ |Eₙ| ≤ J² and 1/4−ε/2 < κ.

# 4. Sampling with exact first J moments

Write b = (d−2)/2. On [0,π] use the probability density

$$
\frac{d\nu}{d\theta}=\frac1\pi\left(1+\frac1b\sum_n v_n\cos n\theta\right).
$$

It is uniformly (1+O(d⁻ᶜ))/π and 2b times its nth cosine moment is vₙ. Divide into b intervals of equal probability and choose θᵢ independently with the conditional law in the ith interval. Every interval has length comparable with 1/b. The deviation of a sum of one sample per interval from b times the integral of a function is at most its total variation. For n ≤ J, independence and oscillation O(n/b) in one interval give, by Hoeffding’s inequality and a union bound, simultaneously with probability tending to one,

$$
\left|2\sum_i\cos(n\theta_i)-v_n\right|\le C_2 H n/\sqrt d .
$$

We adjust every angle, using the same coefficients for all bins. Put

$$
\phi_i=\theta_i-\sum_{j\le J}a_j\sin(j\theta_i),\qquad G_n(a)=\frac{2\sum_i\cos(n\phi_i)-v_n}{bn}\quad(n\le J).
$$

**Lemma 3.** On this event G(a) = 0 has a solution with

$$
\|a\|_\infty\ll H d^{-3/2},\qquad \max_i|\phi_i-\theta_i|\le \delta=C_3 H d^{-1-\epsilon}.
$$

Its corrected angles are strictly ordered and inside (0,π) almost surely. They can simultaneously be taken to satisfy, with dist denoting distance to 2π times the integers,

$$
\operatorname{dist}(r\phi_i)\ge d^{-16}r^{-4},\quad \operatorname{dist}(r\phi_i\pm s\phi_j)\ge d^{-16}(r+s)^{-4}
$$

for all r,s ≥ 1, omitting identities. The next ordinary cosine sum, plus the two real contributions, may be required to be nonintegral.

**Proof.** At zero the Jacobian has entries (2/b)Σᵢ sin(nθᵢ)sin(jθᵢ). By the product-to-sum identity the deviation from the identity is O(max|vₗ|/b+J/b) in each entry, using the total variation bound for the sampling error. Thus its maximum absolute row sum after subtracting the identity is o(1), since J√d H/b tends to zero. On the ball of radius C₄ H d to the power −3/2 in maximum norm the change of the Jacobian in that row norm is O(J²δ) = o(1). Since the initial residual is O(H d to the power −3/2), the map a ↦ a−G(a) is a contraction of the ball into itself for a sufficiently large C₄ and corresponding C₃. The angle map with the solved coefficients held fixed has derivative 1+O(J²H d to the power −3/2), and fixes both endpoints. This proves the first assertions.

Implicit differentiation gives

$$
\partial_{\theta_j}\phi_i=\mathbf1_{i=j}(1+O(J^2 H d^{-3/2}))+O(J/b).
$$

Indeed the partial derivative of G at fixed a has maximum norm O(1/b) in any one sample, and the inverse Jacobian has bounded row norm. Conditional on the other samples, if the good event occurs anywhere in the remaining bin, its inequalities hold with twice the constant everywhere there, since changing a single sample changes the nth sum by O(n/b). The contraction and derivative bounds are uniform on this enlarged event.

For distinct indices differentiate the stated phase in the variable with the larger multiplier. The derivative has fixed sign and magnitude comparable with that multiplier. For identical indices use the nonzero sum or difference as multiplier. On a bin of length O(1/b) a phase of derivative comparable with R meets O(1+R/b) periods. The conditional density is O(b), so the probability of distance below η on the good event is O((1+b/R)η). The bounds in the lemma follow with probability tending to one by summing over all indices and positive integers.

Finally the map from the original angles to angles satisfying the first J equations has differential onto the tangent space of those equations. Indeed the derivative at fixed a is an invertible diagonal map. Solving for a subtracts the component in the J correcting directions, which are transverse by the invertible Jacobian. The first J+1 moment gradients at the final angles are independent, since sin(nφ)/sin φ is a polynomial of degree n−1 in cos φ with nonzero leading coefficient and there are b > J distinct cosines. The next moment therefore has nonzero derivative on the original sample domain. Each integer level set has Lebesgue measure zero by the implicit function theorem. Countably many such sets remain null. This proves Lemma 3.

# 5. Accuracy of the logarithmic sums

Write f(x) = −log|1−exp(ix)| and f* = min(f,32H). We detail the error bounds because unrestricted logarithmic tails and the diagonal discriminants affect the signs of the inequalities.

For r+s ≤ d² the separation in Lemma 3 allows f* in place of f on all final angles, except at omitted identities, since the argument distances are at least a constant times d to the power −24. The same holds for single phases through d². For a variable of bounded density modulo 2π, clipping changes the integral by O(d⁻³²). The clipped function has magnitude O(H). Every nonzero integer multiple of an angle drawn from ν has bounded density modulo 2π, by splitting into periods. The same is true of a sum or difference involving an independent angle of that law.

**Displacement bound.** For a displacement at most ρ the maximum oscillation of f* around its argument is bounded by O(H) within 2ρ of the singularity and by O(ρ/dist) elsewhere. Its mean under a bounded density is O(H min(ρ,1)) for the displacements ρ ≥ δ used here. Take ρ = (r+s)δ. Conditional on the ith sample, sum the oscillations at rθᵢ±sθⱼ over j ≠ i. These terms are independent, lie between zero and O(H), and have total mean at most O(bH min(ρ,1)), because all the conditional bin laws sum to bν. Bernstein’s inequality, using the bound O(H) times the mean for the variance, gives an upper bound

$$
O(bH\min(\rho,1)+H^2)
$$

simultaneously for all i,r,s in the stated range with probability tending to one. The constant in front of H² can be chosen to beat the polynomial number of tests. For single phases rθᵢ the identical estimate holds for the sum over i with ρ = rδ. The case i = j of a pair reduces to a single phase. Consequently the change on moving to the corrected sample is bounded for the full double sums and single sums respectively by

$$
O(d^2 H(r+s)\delta+dH^2),\qquad O(dH r\delta+H^2).
$$

For r,s ≤ Y the dH² term in the double bound can be removed at the required precision. Indeed the expected total oscillation over unequal indices is O(d²H(r+s)δ) by summing the independent bin laws. For equal indices the expectation is O(dH(r+s)δ) away from identities. Markov’s inequality and a union bound over the polynomial in H number of choices give error O(d to the power 1−c). All these estimates precede the correction and so require no independence of the final angles.

**Single sums.** For r ≤ d² the mean of 2Σ f*(rθᵢ) is Σₖ vᵣₖ/k up to O(d⁻³¹), by the cosine series of f integrated against the finite cosine density. Its variance is O(r H²). For r ≤ b, use two independent samples in each bin. Their arguments differ by O(r/b). Averaged over the bins, the squared difference is O((r/b)H²) from the oscillation bound, by integrating the inverse squared distance outside the near arc. For r > b use the boundedness of f*. Bernstein’s inequality and a union bound over r now give simultaneous errors O(√r H²). Including the displacement, put

$$
C_r=2\sum_i f(r\phi_i)=B_r+O(d^{\kappa-c}\sqrt r+dH r\delta+H^2)\qquad(1\le r\le d^2).\tag{1}
$$

**Pair sums.** Define the kernel

$$
K_{rs}(\theta,\psi)=2 f^*(r\theta-s\psi)+2 f^*(r\theta+s\psi).
$$

Let Vᵣₛ be its sum over ordered sample pairs θᵢ,θⱼ. For r = s omit the first term when i = j. With this convention the negative of the corresponding corrected sum is the contribution of the ordinary roots to Pᵣₛ. Integrating the complete kernel against bν in both variables gives Qᵣₛ(v)+O(d⁻³⁰), by the cosine series and the clipping estimate. All terms except those in matching bins already have this sampling law after summation.

For r,s ≤ Y, replacing the second independent point in the same bin by the first changes the arguments by at most ρ = O(Y/b). If r±s ≠ 0, the resulting argument has bounded density averaged over bins. The oscillation bound gives a total error O(YH) over the b bins. For the omitted diagonal difference term when r = s, the independent same-bin mean of f*(r(θ−ψ)) is

$$
\log(b/r)-\log\pi+3/2+O(d^{-c}).
$$

Indeed each bin has length π(1+O(d⁻ᶜ))/b and the conditional density rescaled to [0,1] is 1+O(d⁻ᶜ). The integral of −log|x−y| on the unit square is 3/2. Replacing the chord by the angle costs O((Y/b)²), and clipping costs O(b d⁻³²) using the conditional density bound. Thus

$$
\mathbb E V_{rs}=Q_{rs}(v)-\mathbf1_{r=s}\,2b\big(\log(b/r)-\log\pi+3/2\big)+O(d^{1-c})\quad(r,s\le Y).\tag{2}
$$

We verify concentration at this precision. For each unordered pair of distinct bins combine the two ordered kernels. Subtract the expectation and the two centered conditional expectations given each variable. The remainder has conditional mean zero in either variable. Different pair remainders are uncorrelated by independence or by conditioning on their common variable. Their summed variance is bounded by the sum of the variances before these subtractions, by orthogonal projection. Compare each kernel with a copy sampled independently in the same two bins. For r,s ≤ Y the displacement is O(Y/b). The average over all independent bin pairs has bounded density in the argument. Integrating the squared oscillation as for single sums bounds the total variance of the remainders by O(bYH²).

The combined one-variable projection at bin i is the centered version of

$$
b\int\big(K_{rs}(\theta,\psi)+K_{rs}(\psi,\theta)\big)d\nu(\psi)
$$

minus the same-bin contribution, which is O(H). Removing clipping inside this integral costs O(b d⁻³²) uniformly in θ. By Fourier expansion the resulting trigonometric polynomial has derivative O(YM max|vₙ|), since the coefficient 1/k is canceled by differentiation. Thus its variation in a bin is at most O(YM max|vₙ|/b). The diagonal terms have size O(H). The total variance of the independent one-variable terms including the diagonal is

$$
\ll b(H+YM\max|v_n|/b)^2\le d^{1.20+o(1)} .
$$

Chebyshev’s inequality gives simultaneous fluctuations at most d to the power 0.8 for all pairs through Y. With the displacement bounds, (2) holds for the corrected pair sums themselves with an error O(d to the power 1−c).

For r+s ≤ d² we also need a coarser uniform bound. The complete integral is O(dH³) by max|vₙ| ≪ √d H. Matching-bin effects cost O(dH). The full one-variable integrals above have magnitude O(√d H²) by the same series with harmonic weights. Hoeffding’s inequality gives fluctuations O(dH³) for their sum, including the bounded diagonal and omitted-bin terms, uniformly with probability tending to one. For the centered two-variable remainder R, each kernel is bounded by O(H). In the expansion of the 2jth moment of R any term in which an index appears only once vanishes by conditioning. Hence at most 2j distinct indices occur. There are at most (2j) to the power 4j+1 times b to the power 2j choices by assigning at most 2j labels to the 4j endpoint positions and choosing sample indices. Therefore

$$
(\mathbb E |R|^{2j})^{1/(2j)}\ll j^2 b H .
$$

Take j = ⌈H⌉ and apply Markov’s inequality at a sufficiently large constant times dH³, allowing a union bound over d⁴ pairs. After displacement the absolute corrected pair sum is thus

$$
O(dH^3+d^2 H(r+s)\delta)\qquad(r+s\le d^2).\tag{3}
$$

All stated events occur simultaneously with positive probability. Fix a sample meeting them.

# 6. Checking the resultants

Take the ordinary roots exp(±iφⱼ) and the two real roots exp(±L). The polynomial with these roots satisfies the required exact Newton identities through J by construction, and thus has integral coefficients through J by the chosen residue classes. Reciprocity supplies the trailing coefficients. The nonintegral next power sum rules out an integral polynomial. The separation estimates rule out all torsion quotients among distinct roots.

**Cyclotomic products.** For positive r,

$$
\log|\operatorname{Res}(F,X^r-1)|=rL+2\log(1-e^{-rL})-C_r.
$$

Invert by Möbius to obtain the log resultant against Φₘ. The leading term is φ(m)L. The middle term contributes O(τ(m)h) in absolute value, with τ the number of divisors. For m ≤ X the contribution from the negative of the bias in (1) is

$$
d^\kappa\sqrt m\prod_{q\mid m}(1-q^{-1/2})\ge d^{\kappa-o(1)}\sqrt m .
$$

The product estimate follows by bounding its reciprocal by a fixed constant per distinct prime, using the elementary divisor bound τ(m) = m to a vanishing power. For m ≤ X the errors from (1) are smaller by a power of d. In particular dHδ√X ≪ H² d to the power 1/4−9ε/8, smaller than d to the power κ.

For X < m ≤ d² the truncated bias contributes at most τ(m) times d to the power κ times √X. This and the other errors are o(φ(m)L), since

$$
d^\kappa/\sqrt X\ll d^{-\epsilon/8},\qquad dH\delta\ll H^2d^{-\epsilon},\qquad \phi(m)\ge m/\tau(m).
$$

For m > d² the angle separation alone bounds all nonleading terms after inversion by O(dτ(m) log(dm)), also o(φ(m)L). Thus all the cyclotomic inequalities hold.

**The two real roots.** Write Aᵣₛ = d(r+s)−2min(r,s). The four ordered real-real comparisons off the diagonal contribute 2max(r,s)L+O(h), by taking out the larger modulus in each difference. On the diagonal the two unequal real comparisons give 2rL+O(h). A real pair at exponent r against one ordinary root exp(iθ) at exponent s contributes

$$
rL-2\sum_{k\ge1}e^{-rkL}\cos(sk\theta)/k .
$$

For r,s ≤ Y the error after summation over the ordinary roots is O(√d H log(2/L)+Y/L). In fact their kth moment differs from vₖ by O(k) by the total variation bound on the preliminary sample and displacement O(bkδ). Sum the geometric series and its logarithmic integral. For all r,s the corresponding error is O(dh) simply by absolute values. Combining both mixed directions with the real-real term therefore gives AᵣₛL with these errors.

**Small indices.** For r,s ≤ Y with r ≠ s equation (2) and Lemma 2 give

$$
P_{rs}=A_{rs}L-AdHc_{rs}K(r,s)+2dc_{rs}\log q\left(v_q(\min(r,s))+\frac1{q-1}\right)+O(dH^{-9}).
$$

The valuation term has exactly the convention of Lemma 2. On the diagonal,

$$
P_{rr}=A_{rr}L+C_d+O(dH^{-9}),\qquad C_d=(1-A)dH-A_0dT+o(dH)>0 .
$$

Here C_d is independent of r. Explicitly it is

$$
2b(\log b-\log\pi+3/2)-AdH-dA_0T+d\sum_{q\le Y}\frac{\log q}{q-1}.
$$

Indeed the d log r term from the diagonal covariance cancels the −2b log r from the matching bins up to 2 log r, absorbed in the error. This cancellation is needed for simultaneous twists.

If the ratio is a prime power with q ≤ Z, Lemma 1 gives a lower bound (2−o(1))dBh for the negative covariance term. This exceeds d(1+v_q(s)) log q when r = s qⁱ, since the latter is at most d log Y. For q > Z the leading term alone dominates because qL ≥ Ch³ and the covariance vanishes.

For a ratio with at least two active primes, a positive covariance in group two costs at most O(dh³/H²). At least one index is ≥ βH, so the leading term absorbs it for C sufficiently large. In group three the cost is O(dh²/H) and one index is ≥ γH²/h. The same choice, enlarged once, suffices. For zero covariance the leading term exceeds the error. For distinct primes in [KH²/h,2KH²/h] with K fixed at least one, group three applies for large d. Lemma 1 gives the asserted pointwise deficit, since cᵣₛ tends to one and the valuation term is absent.

For m > 1 and m max(r,s) ≤ Y apply Möbius inversion to the small-index formulas. The leading term becomes φ(m)AᵣₛL. The constant diagonal term and the ratio-only terms cancel, including cᵣₛ which is unchanged by common dilation. In the valuation term use

$$
\sum_{a\mid m}\mu(m/a)v_q(a)=\mathbf1_{\{m=q^j,\ j\ge1\}},
$$

which follows by writing the valuation as a sum of divisibility indicators. Thus the extra term is either zero or 2dcᵣₛ log q. This gives both twist inequalities, since τ(m) times the error is o(dL). If the prime in the ratio exceeds Z the leading term alone suffices.

**All larger indices.** Put N = m(r+s) > Y. When N ≤ d² the error in replacing Tₘ by its leading term φ(m)AᵣₛL is, by (3) and the real-root estimates,

$$
O\big(\tau(m)(dH^3+d^2HN\delta)\big).
$$

This is smaller than the leading term by a factor tending to zero. Indeed Aᵣₛ ≥ (d−1)(r+s), φ(m) ≥ m/τ(m), and τ(m) ≤ N to a vanishing power. For the first error use N > H¹², and for the second use N ≤ d² and dHδ ≪ H²d⁻ᵋ. When N > d², separation alone bounds the total error by O(τ(m)d² log(dN)), again negligible compared with the leading term. In both ranges the leading term also dominates d log N. This proves all remaining prime-power and twist inequalities, including m = 1 for the raw expressions.

**Conclusion.** The inequalities hold on a single nonintegral configuration at each large even degree. Consequently these numerical tests, even together with every coefficient identity in the stated initial and terminal segments, cannot by themselves give an unrestricted asymptotic improvement. The missing arithmetic includes integrality of the middle coefficients and exact divisibility information, which were never assumed for this example.
