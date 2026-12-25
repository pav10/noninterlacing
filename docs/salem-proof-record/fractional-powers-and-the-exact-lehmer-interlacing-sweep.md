# Salem campaign · Fractional powers and the exact Lehmer interlacing sweep

**Result.** We can determine the entire unpadded cyclotomic interlacing range for Lehmer’s principal-angle deformation. The deformation cannot give an integral trace polynomial anywhere strictly below exponent one in the target Salem range. This remains true for imprimitive inputs. The results give no unrestricted lower bound on Salem numbers.

# Convention

Write s > 1 for a Salem number of degree 2n and take ordinary angles 0 < θ₁ < ⋯ < θ_{n−1} < π, one for each nonreal pair. The monic real polynomial fₓ has roots sˣ + s⁻ˣ and 2 cos(xθᵢ). Throughout 0 < x ≤ 1. A strict unpadded cyclotomic interlacer is a monic integer polynomial of degree n−1 with roots in [−2,2], precisely one in each internal gap. Such roots are traces of roots of unity by applying Kronecker to its reciprocal lift. We distinguish integrality of that interlacer from integrality of fₓ.

# 1. The exact sweep for Lehmer’s number

Put uᵢ = θᵢ/π. For the Salem number whose trace polynomial is

$$
f(T)=T^5+T^4-5T^3-5T^2+4T+3,
$$

the set of exponents admitting a strict unpadded cyclotomic interlacer is exactly

$$
\boxed{\left(\frac{3}{5u_4},1\right]}\qquad\text{with lower endpoint about }0.6725.
$$

If the endpoint +2 is forbidden, delete exactly one further exponent, 3/(5u₃), about 0.787.

**Necessity.** The four ordered interlacer angles divided by π must satisfy

$$
0\le v_1<xu_1<v_2<xu_2<v_3<xu_3<v_4<xu_4.
$$

Every conductor q > 2 occurring in an integral interlacer brings its complete orbit of primitive trace angles. The greatest normalized angle of that orbit is

$$
\begin{cases}1-1/q&q\text{ odd},\\1-2/q&4\mid q,\\1-4/q&q\equiv2\pmod4.\end{cases}
$$

Indeed the largest coprime numerator below q/2 is respectively (q−1)/2, q/2−1 or q/2−2. Only conductors 1, 4 and 6 have greatest angle strictly below 3/5, contributing just three distinct roots altogether. Thus v₄ ≥ 3/5. Equality with xu₄ is forbidden.

**Sufficiency.** The following rows give the full list of normalized angles for each witness, the conductors and a certified subinterval where it works. Write Ψ_q for the minimal polynomial of 2 cos(2π/q). Each witness is the product of the listed Ψ_q.

$$
\begin{array}{c|c|c}
(v_1,v_2,v_3,v_4)&q&x\\ \hline
(1/5,1/3,1/2,3/5)&10,6,4&(3/(5u_4),.76]\\
(0,1/3,1/2,2/3)&1,6,4,3&[.76,.81]\\
(1/5,1/3,3/5,2/3)&10,6,3&[.81,.873]\\
(1/9,1/3,5/9,7/9)&18,6&[.873,.92]\\
(1/5,2/5,3/5,4/5)&10,5&[.92,1]
\end{array}
$$

Here all decimals in the interval checks are rational. Direct substitution at the endpoints gives opposite signs for f on each of (.913,.914), (−.585,−.584), (−1.469,−1.468), (−1.887,−1.886), in decreasing order of trace. The fifth root exceeds 2 since f(2) = −1. Monotonicity of cosine gives

$$
.348<u_1<.350,\quad .594<u_2<.595,\quad .762<u_3<.763,\quad .892<u_4<.893.
$$

For example these inequalities can be checked at the listed rational angle bounds by the cosine polynomial through degree 18 with error at most π²⁰/20! and 3.1415926 < π < 3.1415927. Substitution in the strict chain at each interval endpoint proves the table, using xu₄ > 3/5 at the open left end. The inequalities are affine in x. Consecutive witnesses both work at their displayed common endpoint and hence overlap on a neighborhood.

The first row actually works up to but excluding x₀ = 3/(5u₃), and the third row works from just above x₀ through .873, by the same chain. At x₀ the orbit of conductor 10 collides with the third moving angle. Also x₀u₄ < 5/7. By the greatest-angle formula the only available conductors are 1, 3, 4, 6 and 10. Excluding 10 leaves exactly the second row, which uses +2. This proves the assertion for the convention without +2.

Moving downwards from 1, the fifth row, the familiar T⁴ − 3T² + 1, first fails at x = 4/(5u₄), by collision at its largest angle. The fourth row already works there. Moving past a given witness’s first obstruction does not decide whether another witness exists.

# 2. Arithmetic rigidity for the principal motion

**Claim.** For 1 < s ≤ Lehmer’s number, fₓ does not belong to ℚ[T] for any 0 < x < 1. Multiplication by nonzero rational polynomial padding cannot change this, by polynomial division.

Trace degree n is at least three. Otherwise n = 2 and the nonzero integer |f₁(2)| is less than 4(s+s⁻¹−2) < 1.

**Irrational x.** The numbers log s, iθ₁, iθ₂ are linearly independent over ℚ. Clear denominators and exponentiate. For each selected conjugate move it to s by an automorphism of the normal closure. The remaining selected conjugates have modulus one, since no two are reciprocal. Absolute values force each exponent to be zero. The Six Exponentials Theorem applied to these three numbers and the pair 1,x forces at least one of sˣ, exp(ixθ₁), exp(ixθ₂) to be transcendental. Algebraicity of its trace would make it algebraic by the quadratic equation, which is impossible. In fact the same argument works with any three distinct node labels.

**Rational x = a/b in lowest terms, b ≥ 2.** Put β = s^{1/b}. If fₓ were rational, its reciprocal lift would contain all conjugates of βᵃ. For an embedding sending s to α, the image of βᵃ is the principal a/b power of some conjugate γ of s. Taking b-th powers gives αᵃ = γᵃ. Distinct conjugates of s have distinct positive integral powers, since moving one to s would otherwise give another conjugate of modulus s. Thus γ = α. The image of β is exactly the principal b-th root of α by coprimality of a and b.

Now u = β+β⁻¹ is an algebraic integer. All images arising from ordinary conjugates are strictly between 0 and 2, since their arguments were divided by b. The exterior value lies strictly between 2 and 1+√2, since β ≤ √s and s ≤ 1.177. Every image of u(u−2) thus has absolute value at most one, with strict inequality at the exterior value. Its nonzero integer norm has absolute value below one, a contradiction.

This concerns the particular branches in the sweep. When s is an integral power of another Salem number, the actual conjugates of a Salem root can use different branches. For arbitrary real x the claim also does not prohibit a smaller Salem value sˣ with unrelated conjugates.

# 3. How long can one witness persist?

For unpadded interlacing let δ = 1−xθ_{n−1}/π. All angles of the interlacer are strictly below (1−δ)π. By the greatest-angle formula each conductor q > 2 must satisfy q < 4/δ. The conductor 2 is impossible. With φ denoting Euler’s totient,

$$
n-1\le1+\frac12\sum_{3\le q<4/\delta}\varphi(q).
$$

In particular 1−x = O(n^{-1/2}). This does not require a bound on s.

Now allow a fixed monic cyclotomic trace product C as padding. Let a fixed G strictly interlace fₓ C and fᵧ C at 0 < x < y ≤ 1. Every interval cut out by the roots of G, including the two end intervals, must contain exactly one root of the padded polynomial. Those occupied by C are fixed. All others receive the moving labels in their fixed order. Since each label moves monotonically, every intermediate exponent works too. Consecutive ordinary labels must stay separated by a root of G, giving

$$
\frac yx<\min_{1\le i<n-1}\frac{\theta_{i+1}}{\theta_i}\qquad(n\ge3).
$$

For bounded s and n tending to infinity, Bilu’s theorem applied to s, of height log s/(2n), gives (ε+o(1))n ordinary angles in [(1−ε)π,π] for fixed 0 < ε < 1. Multiplying consecutive inequalities in this interval gives limsup n log(y/x) ≤ −log(1−ε)/ε. Letting ε tend to zero proves

$$
\log(y/x)\le(1+o(1))/n.
$$

The bound does not depend on the amount of fixed padding. It does not bound the total range covered by switching witnesses.

# 4. A cover can disappear arbitrarily close to one

For integers M ≥ 9 let f(T) = T³−2MT²−MT−1. The signs at −1/2, −1/4, 0 and 2 are respectively negative, positive, negative and negative. Hence the three roots satisfy −1/2 < a < −1/4 < b < 0 < 2 < c. Neither 1 nor −1 is a root, so f is irreducible. Its lift is irreducible since c²−4 has a negative conjugate and cannot be a square in the totally real trace field. It gives a Salem number.

At x = 1 a quadratic cyclotomic interlacer would have roots u in (a,b) and v in (b,2]. Thus |uv| < 1 and integrality forces v = 0. But u+v is then not an integer. Put α = arccos(a/2), β = arccos(b/2). Throughout π/(2α) < x < π/(2β) the moved ordinary nodes straddle zero, so T(T−2) works, as does T(T−1) sufficiently close to the upper endpoint. Since b tends to zero by dividing the equation by M and using its root interval, the upper endpoints tend to one. This gives rational successful exponents arbitrarily close to one with no unpadded cyclotomic cover at one. These exterior values grow without bound.

**Decision.** The exact Lehmer sweep separates a change of witness from a genuine obstruction. Direct arithmetic descent fails for this motion, and no theorem forces a chain of overlapping covers to reach one on an unknown small input. The arithmetic, cover and sweep assignments supplied the rigidity argument, cubic family and persistence estimates. The exact Lehmer intervals and limiting persistence estimate were completed in review.
