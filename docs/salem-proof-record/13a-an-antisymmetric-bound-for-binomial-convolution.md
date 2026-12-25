# Salem campaign · 13a · An antisymmetric bound for binomial convolution

**Question.** Can a coefficientwise product with a carefully chosen real multiplier give a nonreciprocal integral polynomial of small Mahler measure? For every nonzero constant term, and all cyclotomic padding, the binomial normalization itself preserves reciprocal symmetry under the bound below. This obstruction allows zeros anywhere in the coefficient list.

# 1. Convolution and its Mahler bound

Use M for multiplicative Mahler measure, setting M(0) = 0. In nominal degree N write

$$
P\star G=\sum_{j=0}^N\frac{P_j G_j}{\binom Nj}X^j,\qquad
P^*(X)=X^N P(1/X).
$$

The de Bruijn–Springer inequality is

$$
M(P\star G)\le M(P)M(G).\tag{1}
$$

One proof uses the classical Grace–Szegő convolution theorem in the closed disk. For monic inputs with all roots in the disk the output also has all roots in the disk, so (1) holds in that case. For completeness the disk case follows directly from the Grace–Walsh–Szegő coincidence theorem. For fixed |z| > 1 the value of the convolution at z is symmetric multi-affine in the N roots of the monic second input. A zero with all these roots in the disk would give a zero with a common value a in the disk. But for second input (X−a)ᴺ the value is (−a)ᴺP(−z/a), nonzero, with value zᴺ at a = 0.

To extend this, write each exterior factor X−a in the inputs as −a times (1−X/a) and extract the scalars. For each such factor the output of the normalized product is affine in the parameter 1/a. The logarithmic Mahler measure is subharmonic separately in each parameter, by the circle integral of log absolute value, so its maximum occurs when all parameters lie on the unit circle. Equivalently apply the submean inequality for each scalar value on the circle and integrate, using truncation of log below and passage to the limit to handle zeros. On that boundary all input roots are in the disk and the leading scalars have modulus one. Reinstating the scalars proves (1), with arbitrary nominal degrees by continuity of Mahler measure for bounded degree.

# 2. A norm inequality for the antisymmetric part

Let G be real monic with constant term s = ±1. Then

$$
M(G-sG^*)\le2\big(M(G)-M(G)^{-1}\big).\tag{2}
$$

Indeed G/(sG*) is the quotient U/V of two finite Blaschke products. The inside roots of G give U, and the reciprocal conjugates of the outside roots give V. Unit-circle roots cancel. Since |G(0)| = 1 and the quotient is one at zero, we can normalize U(0) = V(0) = a = 1/M(G). If a = 1 all roots are on the circle and (2) is immediate. Otherwise set

$$
S=\frac{U-a}{1-aU},\qquad T=\frac{V-a}{1-aV}.
$$

These functions are bounded by one and vanish at zero. We have

$$
U-V=(1-a^2)\frac{S-T}{(1+aS)(1+aT)}.
$$

The two denominator factors have logarithmic circle means zero by Jensen, since they do not vanish on the closed disk and have value one at zero. The numerator difference has modulus at most two. Hence the geometric mean of |U−V| is at most 2(1−a²). On the circle |G−sG*| = |G| |U−V|. This proves (2).

# 3. Consequence for the powered interval

Let P be a real monic reciprocal or antireciprocal polynomial of degree N, with P(0) = ε = ±1. Let G be real monic of degree N, G(0) nonzero, with M(G) < 2. Assume Q = P ⋆ G is integral. If

$$
2 M(P)\big(M(G)-M(G)^{-1}\big)<1,
$$

then Q is reciprocal up to sign. In fact G(0) is integral by the constant coefficient of Q and hence is s = ±1. Reversal gives

$$
Q-\epsilon sQ^*=P\star(G-sG^*).
$$

Equations (1) and (2) give Mahler measure below one on the right, and the left side is integral. It must vanish.

In particular, take P equal to a Salem polynomial with any monic cyclotomic padding, λ = M(P) between the square root of Lehmer's number and Lehmer's number, and θ the plastic number. For M(G) < θ/λ the left side of the condition is less than

$$
2(\theta-\lambda^2/\theta)<2(1.325-1.17/1.325)<1.
$$

Here θ < 1.325 follows by substitution in X³−X−1, and Lehmer's number is greater than 1.17 by the negative value of its defining monic polynomial X¹⁰+X⁹−X⁷−X⁶−X⁵−X⁴−X³+X+1 there. This is the relevant interval because the first repeated squaring of a smaller Salem number to reach the lower endpoint remains below the upper endpoint. Positive powers remain Salem of the same degree, as any collision of conjugates would transport to a collision involving the unique expanding one.

Thus the elementary antisymmetric argument forces reciprocal output before invoking Smyth's lower bound. A nonreciprocal irreducible factor with nonzero constant in such an output would require its distinct reciprocal partner, costing at least θ² by Smyth. The bound (1) is below θ. This leaves the construction of a strictly smaller reciprocal output open.

If every normalized coefficient Gⱼ divided by the corresponding binomial coefficient is an integer and G(0) is zero, then G = Xᴺ for M(G) < 2. Indeed the lowest nonzero coefficient of G has magnitude at most M(G) by removing a monomial and using Jensen. At an internal index its magnitude would be at least N. Thus this integral choice is also exhausted.

**Attribution.** The full antisymmetric estimate and its use with coefficient gaps were developed in the nonlinear-multiplier assignment.
