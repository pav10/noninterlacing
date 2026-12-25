# Salem campaign · Local finiteness under arbitrary padding and an explicit repair

**Result.** For a fixed Salem number of degree at least six, even unrestricted cyclotomic padding gives only finitely many distinct strict cyclotomic interlacing witnesses on every exponent interval [ε,1] with ε > 0. In particular, if witnesses exist arbitrarily close to 1, a single one works on a whole neighborhood ending at 1. No effective bound on the padding degree is asserted.

# Hypotheses and notation

Let s have degree 2n with n ≥ 3. Let fₓ be monic with roots sˣ+s⁻ˣ and 2 cos(xθᵢ) for the n−1 ordinary conjugate angles 0 < θ₁ < ⋯ < θ_{n−1} < π. We use 0 < x ≤ 1. A witness consists of monic integer polynomials C,G with all roots in [−2,2], with G strictly interlacing fₓ C, one root in each internal gap. All these roots are simple within each polynomial and the two sides are disjoint. This includes C = 1. Kronecker’s theorem identifies the roots of C,G with cyclotomic traces.

# 1. Passing to a limiting measure

Suppose infinitely many distinct pairs work, and pass to a subsequence with xⱼ → x ∈ [ε,1]. By partial fractions,

$$
H_j(T)=\frac{G_j(T)}{C_j(T)f_{x_j}(T)}=\int\frac{d\nu_j(t)}{T-t}.
$$

Strict interlacing gives positive residues by the signs at the poles, and monicity gives total mass one at infinity. Pass to a weak limit ν on the compact interval [−2,s+s⁻¹]. Write H for its Cauchy transform. Put ρⱼ = f_{xⱼ}νⱼ and ρ = fₓν. These signed measures are supported in [−2,2] since the exterior pole is killed. They converge weakly, with bounded total variation. Polynomial division gives

$$
h_j(T)=G_j(T)/C_j(T)=P_j(T)+\int\frac{d\rho_j(t)}{T-t},\qquad P_j(T)=\int\frac{f_{x_j}(T)-f_{x_j}(t)}{T-t}\,d\nu_j(t).
$$

The Pⱼ converge coefficientwise to a monic polynomial P of degree n−1. Every Laurent coefficient of hⱼ at infinity is integral by monic division. Thus every fixed moment of ρⱼ is an integer converging to the corresponding moment of ρ and is eventually equal to it. The hⱼ converge locally uniformly off [−2,2] to h = P + the Cauchy transform of ρ.

# 2. Structure of the limit

Lift ρ symmetrically to the unit circle via t = z+z⁻¹, dividing equally between conjugate points. Twice that lift has integer Fourier coefficients, since these are the integrals of Cₖ(t) with Cₖ(z+z⁻¹) = zᵏ+z⁻ᵏ, including C₀ = 2. They are bounded and hence finite-valued.

By Cohen’s idempotent theorem the sequence is periodic apart from finitely many indices. Indeed each level indicator is a polynomial in the coefficients by finite interpolation, hence is the Fourier transform of an idempotent measure by convolution. The coset ring of ℤ consists of periodic sets modified on finite sets. The periodic part is the transform of a finite sum of torsion atoms by finite Fourier inversion. The finitely supported correction is the transform of a trigonometric polynomial density. Both parts are symmetric, since reflection preserves the original sequence and the decomposition is unique. Projecting back gives

$$
d\rho=d\rho_{\rm at}+A(t)\frac{dt}{\pi\sqrt{4-t^2}},
$$

where the atomic support consists of finitely many torsion traces and A is a real polynomial.

# 3. Excluding the continuous density

This step matters. Integer moments alone do not prevent an arcsine component.

Put J(w) = w+w⁻¹. For 0 < |w| < 1 the Cauchy transform of the arcsine probability at J(w) is w/(1−w²), by the geometric series on the circle. Dividing A(t) by t−T therefore gives

$$
h(J(w))=R(J(w))+A(J(w))\frac{w}{1-w^2},
$$

where R is rational with possible finite poles only at torsion traces. Thus D(w) = w^{n−1} h(J(w)) is rational and analytic on the open disk, including D(0) = 1. Its possible finite poles are roots of unity. The functions Dⱼ defined analogously using hⱼ are zero-free there and converge locally uniformly, including at zero by the maximum principle on a smaller disk. Hurwitz gives zero-freeness of D. Also D has integer Taylor coefficients since each Dⱼ does by monic division and the coefficients converge.

Multiply D by a product of cyclotomic polynomials with constant term normalized to 1 clearing the poles. The result is a polynomial with integral coefficients, constant 1 and no roots inside the disk. Its reversal is monic integral with roots in the closed disk. By Kronecker all its roots are roots of unity. Thus h(J(w)) is a monomial times a quotient of cyclotomic polynomials. In particular, for some integer l and sign σ,

$$
h(J(1/w))_{\rm cont}=\sigma w^l h(J(w))_{\rm cont}.
$$

Here the subscript denotes evaluation of the rational continuation of the disk formula in the variable w, including outside the disk. Equivalently, for B(w) = R(J(w)) + A(J(w))w/(1−w²), one has B(1/w) = σwˡ B(w).

There is at least one ordinary node t₀ = 2 cos(xθᵢ) which is not a torsion trace. Otherwise xθ₁ and xθ₂ would both be rational multiples of π and θ₁/θ₂ rational. This would give a multiplicative relation between two distinct noninverse conjugates. Moving the first to s by a Galois automorphism and taking absolute values rules it out.

At this simple zero t₀ of fₓ we must have A(t₀) = 0. Otherwise the density of ρ would have constant nonzero sign around it while fₓ changes sign and ν is positive. At w₀ = exp(ixθᵢ), B is finite and nonzero since all its nonzero finite zeros and poles are torsion. The disk formula now gives B(1/w₀) = B(w₀). Therefore σw₀ˡ = 1, forcing l = 0 and σ = 1. Subtracting the two rational expressions B(w) and B(1/w) gives A identically zero.

# 4. From finite limiting support to finite padding

Let Q be a nonzero real polynomial vanishing on the finite support of ρ, with Q = 1 if ρ vanishes. The moments of ρⱼ through degree 2 deg Q + n agree exactly with those of ρ for all sufficiently large j. Thus

$$
\int Q^2 f_{x_j}^2\,d\nu_j=\int Q^2 f_{x_j}\,d\rho_j=\int Q^2 f_{x_j}\,d\rho=0.
$$

Each root of Cⱼ carries strictly positive mass for νⱼ and is disjoint from the roots of f_{xⱼ}. Hence every root of Cⱼ is a root of Q. This bounds the degrees of Cⱼ and Gⱼ. Monic integral polynomials of bounded degree and bounded roots form a finite set, contradicting distinctness.

# 5. Endpoint consequence

Each fixed pair works on an interval, possibly empty. The roots of G divide the real line into slots each containing exactly one root of fₓ C. The fixed roots of C occupy fixed slots, and the remaining moving labels have fixed order and move monotonically. All inequalities are strict. At x = 1 no ordinary Salem node is torsion, so it cannot collide with a root of G or C. The exterior node exceeds 2. Local finiteness now gives a left neighborhood of 1 on which the witness set is constant, possibly empty. Therefore witnesses arbitrarily close to 1 suffice, even with no imposed bound on their padding.

# 6. A small Salem example where padding bridges a genuine gap

Let f = 1 + C₇ − C₄ − C₃, so

$$
f(T)=T^7-7T^5-T^4+13T^3+4T^2-4T-1.
$$

Its reduction modulo 2 is irreducible. It has no roots in the prime field, at a primitive cube root z it equals z², and at any element z of degree three it equals z³(z²+z+1) since z⁷ = 1. This excludes every possible factor of degree ≤ 3. The six ordinary normalized angles uᵢ = θᵢ/π lie in the open intervals (j/100000,(j+1)/100000) for

$$
j=16227,\ 40655,\ 53773,\ 62130,\ 74604,\ 95585.
$$

These bounds follow by opposite signs of 1+2cos(7πu)−2cos(4πu)−2cos(3πu) at each pair of endpoints. For a rational certificate reduce the arguments modulo 2π to [−π,π], use 3.14159265358979 < π < 3.14159265358980 and the cosine Taylor polynomial through degree 22 with error at most π²⁴/24!. The seventh trace root is s+s⁻¹ with 1.2 < s < 1.2001 by direct substitution and a sign change. The quadratic lift is irreducible since the discriminant T²−4 has negative conjugates at the ordinary nodes and hence is not a square in the trace field. Thus s is a degree-14 Salem number of measure about 1.20002652.

At x = .78 an unpadded cover is given by conductors 1,4,6,14. Its ordered angles divided by π are 0,1/7,1/3,3/7,1/2,5/7, alternating with the six xuᵢ, starting with 0.

At x = .80 every permissible orbit must have greatest normalized angle below .80u₆ < .765. For conductor q > 2 this greatest angle is 1−1/q for odd q, 1−2/q for q divisible by four, and 1−4/q otherwise, by taking the largest coprime numerator below q/2. Thus only conductors 1,3,4,6,8,10,14 are possible. No angle in these orbits belongs to the required gap (.80u₃,.80u₄), which lies strictly inside (3/7,1/2). The same remains true in an open neighborhood. Yet x = 1 has an unpadded cover, for instance conductors 1,3,4,7. The successful unpadded set is therefore disconnected.

**Repair.** Write Ψ_q for the minimal polynomial of 2 cos(2π/q). In the following rows G is the product of the listed Ψ_q. The first four use C = T+2 and the last C = 1.

$$
\begin{array}{c|l}
x&\text{conductors of }G\\ \hline
[.78,.8045]&1,3,4,6,9\\
[.8045,.81]&6,10,30\\
[.81,.91]&4,8,24\\
[.91,.95]&3,5,15\\
[.95,1]&1,3,4,7
\end{array}
$$

For exact verification the ordered angle lists in the first four rows are

$$
\begin{array}{l}
0,\ 2/9,\ 1/3,\ 4/9,\ 1/2,\ 2/3,\ 8/9\\
1/15,\ 1/5,\ 1/3,\ 7/15,\ 3/5,\ 11/15,\ 13/15\\
1/12,\ 1/4,\ 5/12,\ 1/2,\ 7/12,\ 3/4,\ 11/12\\
2/15,\ 4/15,\ 2/5,\ 8/15,\ 2/3,\ 4/5,\ 14/15.
\end{array}
$$

The last row is 0, 2/7, 1/2, 4/7, 2/3, 6/7. Substituting the uᵢ bounds above gives vᵢ < xuᵢ < vᵢ₊₁ for i = 1,…,6 in each padded row, with v₇ < 1. In the last row the final inequality is simply v₆ < xu₆. Each comparison is affine so checking both endpoints suffices. Strictness gives an overlap neighborhood at each switch.

**Scope and decision.** This example exceeds Lehmer’s number. It establishes failure of unpadded continuation for an input below 1.201 and supplies a repair for that input. It does not establish that all interior obstructions can be repaired. The finiteness theorem reduces failure of padded continuation on a compact positive interval to actual uncovered exponents, including possible isolated points. It supplies neither the initial witnesses nor a mechanism for filling all gaps in the target range.

The two independent assignments supplied the limiting-measure approach and the moment stabilization step. Review supplied the rational inversion argument excluding continuous density at every positive exponent, and the explicit example. See also the [previous Lehmer sweep](fractional-powers-and-the-exact-lehmer-interlacing-sweep.md).
