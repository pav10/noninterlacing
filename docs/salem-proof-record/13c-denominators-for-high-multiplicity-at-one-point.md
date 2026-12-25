# Salem campaign · 13c · Denominators for high multiplicity at one point

**Setup.** Consider two monic inputs for the binomial convolution of [13a](13a-an-antisymmetric-bound-for-binomial-convolution.md),

$$
P=(1+X)^{N-D}A,\qquad G=(1+X)^{N-k}H,\qquad D+k\le N,
$$

where A is monic integral of degree D ≥ 1, H is real monic of degree k, and A(−1) ≠ 0. Other factors can be included in A. Assume Q = P ⋆ G is integral. The following restrictions allow arbitrary k in the indicated range.

# 1. Falling factorials

Write (x)ⱼ for the falling factorial, including (x)₀ = 1. For B of degree b ≤ N write

$$
B(X)=\sum_{j=0}^b b_j X^j(1+X)^{b-j},\qquad
\mathcal B(x)=\sum_{j=0}^b b_j\frac{(x)_j}{(N)_j},\qquad
\overline B(x)=(N)_b\,\mathcal B(x).
$$

The first basis is integral unitriangular. If B is integral, so are all bⱼ and the polynomial with the overline. By taking coefficients of each basis term,

$$
[X^i](1+X)^{N-b}B=\binom Ni\mathcal B(i).
$$

In particular

$$
\mathcal B(0)=B(0),\qquad \mathcal B(N)=[X^b]B,\qquad
[x^b]\overline B=(-1)^bB(-1).
$$

Apply this construction with the same N throughout. The normalized coefficients of Q are evaluations of the product of two polynomials of total degree at most D+k. Expanding that product in the falling factorials gives a monic W of degree D+k with

$$
Q=(1+X)^{N-D-k}W,\qquad
\mathcal W(x)=\mathcal A(x)\mathcal H(x).
$$

Monicity follows at x = N. Monic division shows W is integral, so

$$
\overline W=(N-D)_k\,\overline A\,\mathcal H.
$$

Let g denote the positive content of the integral polynomial with overline A. It divides A(−1) by the leading coefficient and (N) with index D by evaluation at N. Divide the last identity by the primitive polynomial with coefficients those of overline A divided by g. The quotient has rational coefficients by polynomial division and is integral by Gauss's lemma. Thus

$$
T(x)=g(N-D)_k\,\mathcal H(x)\in\mathbb Z[x],\qquad
T(N)=g(N-D)_k.\tag{1}
$$

# 2. Denominators when the constant term vanishes

If H vanishes to order r ≥ 1 at zero, the normalized polynomial in (1) vanishes at the integers 0 through r−1. The monic polynomial (x)ᵣ divides T integrally. Consequently

$$
(N)_r\mid g(N-D)_k,\qquad
N\mid gD(D+1)\cdots(D+k-1).\tag{2}
$$

The second divisibility follows by reduction modulo N. If N has any prime factor greater than D+k−1 and not dividing A(−1), a vanishing constant is therefore impossible.

If additionally Pᵣ ≠ 0 and M(P)M(G) < 2, the first nonzero coefficient of Q is Qᵣ and has absolute value one by (1) of [13a](13a-an-antisymmetric-bound-for-binomial-convolution.md) and integrality. Then the value of the normalized H polynomial at r equals ±1/Pᵣ. Since T(r) is divisible by r!, and the first nonzero coefficient of G has absolute value at most M(G),

$$
r!|P_r|\ \mid\ g(N-D)_k,\qquad
|P_r|/\binom Nr\ge 1/M(G).
$$

The first test in (2) does not require Pᵣ ≠ 0.

# 3. Depth

If H(−1) ≠ 0, the leading coefficient of T is the nonzero integer

$$
(-1)^k g H(-1)(N-D)_k/(N)_k.
$$

The bound |H(−1)| ≤ 2ᵏ M(H) from the roots and M(H) = M(G) yield

$$
1\le g M(G) 2^k\frac{\binom{N-D}{k}}{\binom Nk}
\le gM(G)[2(1-D/N)]^k.
$$

In particular for D ≥ (1/2+δ)N with fixed 0 < δ < 1/2, one has k ≤ log(gM(G))/[−log(1−2δ)]. This is an arithmetic obstruction for common high multiplicity at the specified point. It does not give a bound for an unrestricted complex multiplier or arbitrary cyclotomic padding. The nonlinear-multiplier assignment supplied the calculation.
