# Salem campaign · Batch 5a · A necessary variance jump and its parity formula

**A fluctuation forced by a near-Dobrowolski sequence.** The input on critical pressure is [A. Kolpakov, The full limiting pressure for arbitrary contracting conjugates, equation (1)](https://github.com/sashakolpakov/lehmer/blob/main/notes/2026-12-19/the-full-limiting-pressure-for-arbitrary-contracting-conjugates.md). In the Salem case the comparison in 4c also gives the needed critical estimate by taking its fixed c down to one.

# 1. Setup

Let α be a nontorsion algebraic unit of degree d, with L = log M(α) → 0. Take m with d log(6m) = o(mL), for example m = d² by Dobrowolski. Set

$$
K=\left\{x\in\mathbb Z^m:\sum_{i=0}^{m-1}x_i\alpha^i=0\right\},\quad Z_K(q)=\sum_{x\in K}q^{\|x\|^2},\quad \mu_q(x)=q^{\|x\|^2}/Z_K(q),\quad 0<q<1.
$$

All norms are Euclidean. Write R = ‖X‖² for X distributed according to μ. We prove

$$
\frac{\log Z_K(cL/2)}{mL}\to(c-1)_+,\qquad \max_{L/4\le q\le L}\frac{\operatorname{Var}_{\mu_q}R}{mL}\to\infty .\tag{1}
$$

The second assertion is the test. A uniform bound on that maximum for all algebraic units in every fixed Dobrowolski-size window would imply the unrestricted asymptotic improvement. Indeed the negation of the desired improvement gives a sequence with L ≤ C(log log d/log d)³ for a fixed C and unbounded d. Nonunits have measure at least 2 and hence do not intervene. The variance bound would contradict (1).

# 2. Pressure and its derivative

Let χ be a Haar random character of the additive group ℤ[α], with θⱼ its angle at αʲ. Orthogonality writes Z as the integral of the product of the unnormalized series Σ q to the power k² times exp(ikθⱼ), summed over integers k at each site. At q = cL/2, c > 0 fixed, the log of each factor is cL cos θⱼ + O꜀(L²) uniformly. At c = 1 the log integral of the exponential of L times the sum of the cosines is o(mL) by the cited estimate. The finite-width upper bound follows from superadditivity of log integrals, since the nonnegative Fourier coefficients retain at least the terms returning on each subinterval. This proves the upper bound at c = 1. For c < 1 use positivity of the coefficients of Z and for c > 1 bound the additional exponent by (c−1)mL+O꜀(mL²).

For a lower bound keep only the ternary terms in Z. These give the integral of the product of 1+cL cos θⱼ. After dividing by (1+cL)ᵐ this is the collision probability of two independent Bernoulli readings with digit parameter u satisfying 2u(1−u) = cL/(1+cL). Each reading has at most exp(mL+O(d log(6m))) possible values by the norm and embedding box argument of [4a, Section 1](batch-4a-exact-returns-and-prescribed-sparse-ternary-multiples.md). Cauchy–Schwarz and the empty word prove the lower bound in (1).

Put q = L exp(s)/2 and Φ(s) = log Z(q)/(mL). Differentiating the absolutely locally convergent series gives

$$
\Phi'(s)=\frac{\mathbb E R}{mL},\qquad \Phi''(s)=\frac{\operatorname{Var}R}{mL}.
$$

Convexity and the limit in (1) imply Φ′ tends to zero at each fixed s < 0 and to exp(s) at s > 0, by bounding derivatives between two secants and sending their lengths to zero. Thus for fixed small η > 0 the supremum of Φ″ on [−η,η] is at least (exp(η)−o(1))/(2η). Let η decrease to zero. This proves (1), and the large variances can be selected with 2q/L → 1.

# 3. Exact duplication

For independent X,Y drawn from μ take U = X+Y and V = X−Y. The image is exactly the set of pairs in K² lying in the same class r modulo 2K, since their half-sum and half-difference then lie in K. Their joint weights factor as

$$
q^{\|X\|^2+\|Y\|^2}=(\sqrt q)^{\|U\|^2}(\sqrt q)^{\|V\|^2}.
$$

Thus conditionally on r they are independent, with the same centered law on that class at activity √q. The class weight is proportional to the square of its partition sum. Write Cᵣ for the second moment matrix of this law. Since ‖X‖²−‖Y‖² is the dot product of U and V, independence gives

$$
2\operatorname{Var}R=\mathbb E_r\operatorname{tr}(C_r^2),\quad 2\mathbb E R=\mathbb E_r\operatorname{tr} C_r,\quad 2\operatorname{Cov}(X_i^2,X_j^2)=\mathbb E_r(C_r)_{ij}^2.
$$

The last identity uses UᵢVᵢ = Xᵢ²−Yᵢ². In particular these covariances are nonnegative.

For the exact kernel and small q, each marginal probability of Xᵢ = k is at most q to the power k². Indeed the remaining unconditioned weights have nonnegative characteristic function, so the coefficient sum for any target is bounded by the coefficient sum for target zero, itself at most Z. This follows by Fourier inversion since the one-site series is at least 1−2Σ over k ≥ 1 of q to the power k², positive for small q. Consequently the sum of fourth moments is O(mq). At the variances in (1), the off-diagonal terms alone therefore contribute more than every fixed multiple of mq. No bound keeping their sum at O(mq) has been proved in the required class.

**Status.** The variance criterion distinguishes a necessary phenomenon under failure. Because m = d² is much larger than the rank d, purely local constraints cannot control the sum by the diagonal estimate. See the separate test of a proposed uniform bound on more general power-basis kernels.
