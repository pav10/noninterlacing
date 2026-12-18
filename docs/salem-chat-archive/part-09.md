# Noninterlacing Codex chat: messages 520–540

[Archive index](README.md)

## 520 · Assistant

We have obtained two substantial results from this round.

1. **The multiplicity amplification can be proved rigorously**, including simultaneous amplification at different powers and the exact common-divisor construction.
2. **The higher \(2\)-adic investigation reveals a much stronger obstruction than anticipated.** We can solve the simultaneous congruences to precision proportional to the period length. If the preperiod is allowed to vary, we can solve them to arbitrarily high precision while keeping the period fixed.

The second result changes my assessment of the proposed proof strategy. There is still an opportunity to exploit the interaction between the archimedean and \(2\)-adic constraints, but increasingly high \(2\)-adic precision alone will not suffice.

I will give the proofs.

---

# 1. The multiplicity amplification theorem

Let \(\lambda\) be a Salem number of degree \(n\), let \(L=\log\lambda\), and denote by \(F_k\) the minimal polynomial of \(\lambda^k\).

Let \(r_1,\ldots,r_K\) be nonnegative integers, not all zero, and put

\[
G(X)=\prod_{k=1}^{K}F_k(X)^{r_k}.
\]

## Theorem 120

There is an absolute constant \(c>0\), for which one can take \(c=10^{-3}\), such that

\[
\boxed{L\sum_{k=1}^{K}kr_k<c}
\tag{120}
\]

implies the existence of two integral polynomials \(Q_1,Q_2\) satisfying

\[
\boxed{\gcd(Q_1,Q_2)=G}
\tag{121}
\]

and having the following additional properties:

- Their coefficients have absolute value at most two.
- Their constant coefficients are \(\pm1\).
- Each has a representation
  \[
  Q_i(z)=(1-z^{P_i})U_i(z),
  \]
  where
  \[
  U_i(z)=\sum_{j\geq0}u_{i,j}z^j,
  \qquad u_{i,j}\in\{-1,1\}
  \]
  is eventually periodic with period \(P_i\).

In particular, taking \(K=1\) gives the promised amplification

\[
\boxed{
F^{\,\lfloor c/(2L)\rfloor}
=\gcd(Q_1,Q_2).
}
\tag{122}
\]

Thus a hypothetical sequence of Salem numbers tending to one would produce **arbitrarily large multiplicities of noncyclotomic irreducible factors in the exact gcd of two height-two polynomials**.

The proof below addresses the previously missing repeated-root argument.

## 2. Interpolation with prescribed multiplicities

We first construct a real polynomial

\[
H(z)=1-\sum_{j=1}^{m}h_jz^j
\]

with

\[
H^{(\ell)}(e^{-kL})=0
\qquad (0\leq\ell<r_k)
\]

and

\[
\sum_{j=1}^{m}|h_j|\leq1.02.
\tag{123}
\]

Let

\[
W=\sum_k kr_k.
\]

Consider the exponential-polynomial space

\[
\mathcal V=
\operatorname{span}_{\mathbb R}
\{t^\ell e^{-kt}:0\leq\ell<r_k\}.
\]

Newman's inequality for Müntz polynomials, extended to repeated exponents by taking limits of distinct exponents, gives

\[
\|v'\|_{\infty,[0,\infty)}
\leq 11W\|v\|_{\infty,[0,\infty)}
\qquad(v\in\mathcal V).
\]

The repeated-exponent extension follows from taking divided differences of \(e^{-at}\) in the parameter \(a\); both the functions and their derivatives converge uniformly because all the exponents are positive.

Sampling at \(L,2L,3L,\ldots\) therefore gives

\[
\|v\|_\infty
\leq
\sup_{j\geq1}|v(jL)|
+11WL\|v\|_\infty.
\]

Under (120),

\[
|v(0)|
\leq
\frac1{1-11WL}
\sup_{j\geq1}|v(jL)|
<1.02\sup_{j\geq1}|v(jL)|.
\]

Finite-dimensional duality, using strict slack to truncate the sampling grid, produces real coefficients \(h_j\) with

\[
v(0)=\sum_{j=1}^{m}h_jv(jL),
\qquad
\sum_j|h_j|\leq1.02.
\]

Applying this to the basis of \(\mathcal V\) proves (123).

We can perturb within these constraints to ensure that the prescribed multiplicities are exact and that \(H\) is nonzero at every unimodular conjugate under consideration.

Indeed, the perturbation

\[
\epsilon z\prod_k(z-e^{-kL})^{r_k}
\]

preserves all the desired interpolation conditions.

---

# 3. The rounding lemma with arbitrary initial history

Write

\[
a=H*b,
\]

where \(b\) is an auxiliary real sequence of absolute value at most \(0.004\).

We construct signs \(u_j\in\{-1,1\}\) through

\[
e_j=\sum_{\ell=1}^{m}h_\ell e_{j-\ell}+a_j-u_j.
\]

In generating-function form,

\[
U(z)=H(z)(B(z)-E(z)).
\tag{124}
\]

Consequently, bounded errors automatically enforce all the desired multiplicities at the expanding real coordinates.

The essential point is that we can prescribe the expected signs over long blocks while maintaining uniformly bounded errors.

### Lemma 121

Starting from any realized error history bounded by \(3.5\), there is an initialization interval of length \(O(m)\), followed by an arbitrarily long controlled interval, such that

\[
|e_j|\leq4.5
\]

throughout, and on the controlled interval

\[
\mathbb E e_j=0,\qquad
\mathbb E e_j^2\leq4,\qquad
\mathbb E u_j=a_j.
\]

The final \(m\) errors are bounded by \(3.5\).

### Proof

Let

\[
Z=\sum_\ell h_\ell e_{j-\ell}.
\]

When the preceding errors are centered, bounded by \(3.5\), and have second moment at most four, we have

\[
|Z|\leq3.57,\qquad
\|Z\|_2\leq2.04.
\]

Choose \(u=1\) on the upper \((1+a_j)/2\) quantile of \(Z\), splitting atoms if necessary, and \(u=-1\) elsewhere.

Then

\[
\mathbb E u=a_j.
\]

The quantile assignment maximizes \(\mathbb E Zu\) subject to this prescribed mean. Comparing with the admissible conditional mean

\[
a_j+\frac{0.9}{3.57}Z
\]

gives

\[
\mathbb E e_j^2
\leq
1+\left(1-\frac{1.8}{3.57}\right)(2.04)^2<4.
\]

Cantelli's inequality bounds the relevant quantile threshold by

\[
2.04\sqrt{\frac{1.1}{0.9}},
\]

which ensures \(|e_j|\leq3.5\).

For initialization, take zero signal and round deterministically towards the nearest sign. After \(4m\) steps the last \(m\) errors are bounded by one.

Next choose the sign expectation equal to \(\mathbb EZ\), clipped to \([-0.1,0.1]\). Apply the preceding centered estimates to \(Z-\mathbb EZ\).

If the largest preceding error mean has absolute value \(M\leq1\), the next mean has absolute value at most

\[
\max(0,1.02M-0.1).
\]

After each \(m\) steps this decreases by at least \(0.08\) until it vanishes. The centered support bound allows absolute errors up to \(4.5\) during this transient.

After at most \(20m\) additional steps, the history is centered and the controlled procedure applies. \(\square\)

---

# 4. Controlling the repeated unimodular roots

This is the main new proof.

Previously, for simple roots, we had rotations in the complex embeddings. Repeated roots introduce polynomial growth and prevent that argument from applying directly.

We instead work in the ring

\[
\mathcal A=\mathbb Z[X]/(G).
\]

The state evolves by

\[
s_{j+1}=Xs_j+u_{j+1}.
\tag{125}
\]

Over \(\mathbb C\), each root \(\zeta\) of multiplicity \(r\) gives a component

\[
\mathbb C[\varepsilon]/(\varepsilon^r)
\]

on which multiplication by \(X\) acts as

\[
A_\zeta=\zeta(1+\varepsilon).
\]

For each unimodular conjugate pair, retain one complex component and identify it with its real coordinates.

## 4.1. Rescaling the derivative coordinates

For a block length \(N\), introduce the diagonal transformation

\[
D_N=\operatorname{diag}
(1,N^{-1},N^{-2},\ldots,N^{-(r-1)})
\]

on each repeated-root component.

Let \(A\) denote the direct sum of the neutral operators, and put

\[
v_j=D_NA^{-j}\mathbf1.
\]

In the coordinate corresponding to derivative order \(\ell\),

\[
(v_j)_{\zeta,\ell}
=
\zeta^{-j}N^{-\ell}\binom{-j}{\ell}.
\]

Uniformly for \(1\leq j\leq N\),

\[
(v_j)_{\zeta,\ell}
=
\zeta^{-j}
\left(
\frac{(-j/N)^\ell}{\ell!}
+O_r(N^{-1})
\right).
\]

Therefore

\[
\sup_{j\leq N}\|v_j\|\leq C_G
\]

and

\[
\|D_NA^ND_N^{-1}\|\leq C_G.
\tag{126}
\]

The constants depend on the fixed polynomial \(G\). No uniformity in its degree or multiplicities is needed for this existence argument.

## 4.2. The controllability matrix

Define the filtered vectors

\[
w_j=v_j-\sum_{\ell=1}^{m}h_\ell v_{j+\ell}.
\]

The leading terms of these coordinates are the preceding polynomial exponentials multiplied by \(H(\zeta^{-1})\), which is nonzero.

It follows that

\[
\boxed{
\frac1N\sum_{j=1}^{N-m}w_jw_j^{\mathsf T}
\longrightarrow M_G,
\qquad M_G>0.
}
\tag{127}
\]

Here the complex components are understood in real coordinates.

To verify positive definiteness, frequencies belonging to different conjugate pairs become orthogonal by exponential summation. Within one repeated-root component the limiting quadratic form is, up to invertible changes of coordinates, of the form

\[
\int_0^1
\left|\sum_{\ell=0}^{r-1}c_\ell t^\ell\right|^2\,dt.
\]

This vanishes only when every \(c_\ell\) is zero.

Thus the repeated roots introduce no loss of rank.

## 4.3. Repeated short blocks and rounding errors

Partition the long interval of length \(N\) into blocks of fixed length \(B\gg m\).

Reserve the initialization portion of each block, and require \(b_j=0\) on the final \(m\) positions of each block.

The fraction of deleted control variables is \(O(m/B)\). Since the \(w_j\) are uniformly bounded, choosing \(B\) large enough preserves the positive lower eigenvalue in (127).

For any target vector \(t\) satisfying

\[
\|t\|\leq c_G N,
\]

we can consequently choose coefficients

\[
b_j=
w_j^{\mathsf T}
\left(\sum_iw_iw_i^{\mathsf T}\right)^{-1}t
\]

on the retained positions, with

\[
|b_j|\leq0.004,
\qquad
\sum_j b_jw_j=t.
\]

Now apply Lemma 121 conditionally in each short block.

The error between the actual neutral increment and its prescribed mean, restricted to the controlled portions, is a sum of martingale differences of norms \(O_G(B)\).

Its expected squared norm is therefore

\[
O_G(NB).
\]

The initialization portions contribute at most

\[
O_G(mN/B)
\]

deterministically.

Some realization consequently has total increment error at most

\[
\boxed{
C_G\left(\sqrt{NB}+\frac{mN}{B}\right).
}
\tag{128}
\]

For a neutral state \(s\) with

\[
\|D_Ns\|\leq c_G N,
\]

choose the target \(t=-D_Ns\).

By (126) and (128), at the end of the long block the scaled state has norm at most

\[
C'_G\left(\sqrt{NB}+\frac{mN}{B}\right).
\]

Choose \(B\) sufficiently large and then \(N\) sufficiently large, with \(B\mid N\). This quantity is at most \(c_GN\).

The same procedure can therefore be iterated indefinitely.

This proves boundedness of every neutral derivative coordinate.

---

# 5. Arithmetic closure and exact multiplicity

The expanding components are bounded by (124). More explicitly, at an expanding Jordan component \(A\),

\[
s_N=-\sum_{\ell\geq1}A^{-\ell}u_{N+\ell}.
\]

This follows because the required derivative vanishings make the infinite series zero in the corresponding truncated polynomial ring. The sum converges absolutely even with the Jordan polynomial factors.

The contracting components are automatically bounded.

We have thus produced a bounded trajectory of states (125) in the full arithmetic lattice \(\mathcal A\).

Two states coincide. Repeating the intervening sign block produces an eventually periodic sign series, and the associated cleared polynomial satisfies

\[
G\mid Q.
\]

### Exact common multiplicity

Take a first such polynomial \(Q_1\).

For the second polynomial, choose the interpolation polynomial \(H\) with exactly the required multiplicities and avoiding the finitely many unwanted interior roots of \(Q_1\).

At a designated point \(w=e^{-kL}\), compare two controlled continuations whose prescribed auxiliary signals differ by a single impulse at position \(j\).

Their expected \(r_k\)-th derivatives differ, in the infinite-block limit, by

\[
\delta w^jH^{(r_k)}(w)\ne0.
\]

The omitted tail is bounded by

\[
O_{r_k,w}(M^{r_k}|w|^M),
\]

which tends to zero as the continuation length \(M\) grows.

Hence one finite continuation guarantees that the zero has precisely the desired multiplicity, regardless of the subsequent continuation.

The identical argument with derivative order zero excludes unwanted interior roots.

For unwanted cyclotomic factors, append the rational residue-class counters from the preceding synchronization theorem. Their frequencies are distinct from the Salem frequencies, so the positive-definite Gram argument remains valid. Prescribe sufficiently small rational residue-class means with nonzero Fourier transform at the finitely many unwanted roots of unity.

The repeated state then excludes all those cyclotomic factors.

Finally, every additional noncyclotomic factor of \(Q_1\) has an interior root by applying Kronecker's theorem to its reversal, since \(Q_1(0)=\pm1\).

Therefore

\[
\boxed{\gcd(Q_1,Q_2)=G.}
\]

This completes the multiplicity proof. \(\square\)

I regard this as the most significant positive result of the present investigation.

---

# 6. The multiplicity scale is optimal

There is a matching upper bound.

For a normalized sign series

\[
U(z)=\sum_{j\geq0}u_jz^j,\qquad u_j=\pm1,
\]

Jensen's formula on the disk centered at \(1/4\) with radius \(3/4\) gives

\[
\sum_{\substack{U(x)=0\\1/2<x<1}}(1-x)\leq C
\]

with zeros counted according to multiplicity.

Indeed, \(|U(1/4)|\geq2/3\), while the boundary logarithmic majorant

\[
\log\frac1{1-|z|}
\]

is integrable even at the tangency point \(1\).

Applying this to the prescribed roots gives

\[
\sum_k r_k(1-e^{-kL})\leq C.
\]

Since a sign series cannot vanish in \((0,1/2)\),

\[
1-e^{-kL}\geq\frac{kL}{2}
\]

for every designated root.

Consequently,

\[
\boxed{
L\sum_k kr_k\leq C'.
}
\tag{129}
\]

Together, (120) and (129) establish the correct order of magnitude of the admissible multiplicity profiles.

| Prescribed factors | Achievable scale | Universal upper scale |
|---|---:|---:|
| \(F_1^r\) | \(r\gg L^{-1}\) | \(r\ll L^{-1}\) |
| \(F_1\cdots F_K\) | \(K\gg L^{-1/2}\) | \(K\ll L^{-1/2}\) |
| \((F_1\cdots F_K)^r\) | \(rK^2\gg L^{-1}\) | \(rK^2\ll L^{-1}\) |
| General profile | \(\sum kr_k\asymp L^{-1}\) attainable | \(\sum kr_k\ll L^{-1}\) |

In particular, the possibility of increasing the multiplicities further is exhausted up to absolute constants.

# 7. Exact simultaneous constraints modulo two

We now turn to the arithmetic of the period.

Write the eventually periodic representation as

\[
Q(z)=(1-z^P)A_T(z)+z^TB_P(z),
\]

where the coefficients of both \(A_T\) and \(B_P\) are signs, with respective lengths \(T\) and \(P\).

Modulo two, all signs coincide, giving

\[
\boxed{
Q(z)\equiv1+z+\cdots+z^{P-1}\pmod2.
}
\]

Factor

\[
\overline G(z)=
(z-1)^{m_1}\prod_{i=1}^{s}\phi_i(z)^{m_i}
\]

over \(\mathbb F_2\), with the \(\phi_i\) distinct from \(z-1\). Write \(o_i\) for the multiplicative order of a root of \(\phi_i\).

If

\[
P=2^vP_{\rm odd},
\]

then

\[
z^P-1=(z^{P_{\rm odd}}-1)^{2^v}
\]

in characteristic two, and \(z^{P_{\rm odd}}-1\) is squarefree.

Thus the exact necessary and sufficient condition for the polynomial congruence modulo two is

\[
\boxed{
\begin{aligned}
o_i&\mid P_{\rm odd}\quad\text{for every }i,\\
m_i&\leq2^v\quad\text{for every }i,\\
m_1&\leq2^v-1.
\end{aligned}
}
\tag{130}
\]

This incorporates collisions between reductions of different \(F_k\), including those caused by Frobenius.

For instance,

\[
\overline F_{2k}=\overline F_k.
\]

Hence the multiplicities along a doubling chain add.

Taking the profile

\[
G=F_1^{r_0}F_2^{r_1}\cdots F_{2^t}^{r_t}
\]

forces

\[
2^{v_2(P)}
\geq
\left(\sum_{j=0}^t r_j\right)
\max_{\phi\mid\overline F_1}
v_\phi(\overline F_1),
\]

with the additional endpoint correction when \(\phi=z-1\).

The single-factor multiplicity construction already forces

\[
2^{v_2(P)}\gg L^{-1}.
\]

At first sight one might hope that lifting these congruences through successive powers of two makes the accumulated divisibility impossible.

The next result shows why this encounters a fundamental difficulty.

---

# 8. A higher \(2\)-adic lifting theorem

Let

\[
\mathcal O_G=\mathbb Z[z]/(G),\qquad D=\deg G.
\]

The class of \(z\) is a unit.

Define

\[
\mathcal D_N=
\left\{
\sum_{j=0}^{N-1}d_jz^j:
d_j\in\{0,1\}
\right\}\subset\mathcal O_G.
\]

The following result is stronger than the original finite CRT argument.

## Theorem 122 — Linear precision in the period

For each fixed amplified polynomial \(G\) satisfying (120), there is a constant \(c_G>0\) such that, for every sufficiently large \(N\),

\[
\boxed{
\mathcal D_N\bmod e\mathcal O_G
=\mathcal O_G/e\mathcal O_G
\qquad
\text{whenever }\log e\leq c_GN.
}
\tag{131}
\]

In words, binary polynomials of length \(N\) represent every residue class modulo any integer of sufficiently small exponential size.

This includes composite moduli, arbitrarily many prime factors, repeated Salem factors and simultaneous digit congruences.

Here \(c_G\) depends on the entire polynomial \(G\).

### Proof

Put

\[
h=\log M(G)=L\sum_k kr_k.
\]

We first show that there are at least

\[
c'_G e^{hN}
\]

distinct signed polynomial values of length \(N\) whose contracting and neutral coordinates are bounded independently of \(N\).

The construction in Sections 2–5 allows a small arbitrary finite initial signal before the filtered portion of the sequence. In (124), this amounts to adding a fixed finite polynomial \(C\),

\[
U=C+H(B-E).
\]

Choose \(C\) from a sufficiently small fixed coefficient cube. These finite coefficients can prescribe an open set in the expanding derivative coordinates by ordinary confluent Vandermonde interpolation.

The subsequent neutral steering keeps all neutral states bounded uniformly over that initial cube.

The normalized expanding coordinates of the finite sums then approximate the prescribed expanding targets. The approximation boxes have volume

\[
O_G(e^{-hN}),
\]

since the expanding operator has determinant \(M(G)\). The possible polynomial growth in individual Jordan coordinates leaves this determinant unchanged.

Covering the fixed open set therefore requires at least \(c'_Ge^{hN}\) distinct values.

Passing from signed to binary coefficients preserves this estimate up to constants, since subtracting the all-ones vector and dividing by two is injective. The neutral coordinates of the all-ones vector can grow polynomially for repeated roots, but the differences between the binary values still have uniformly bounded neutral coordinates.

#### Packing a residue class

Consider two selected values whose difference lies in \(e\mathcal O_G\).

If they differ, choose a factor \(F_k\) and the first derivative coordinate \(j<r_k\) at which their difference is nonzero.

The corresponding Hasse derivative at \(\lambda^k\) is a nonzero algebraic integer divisible by \(e\). Its absolute norm is therefore at least

\[
e^n.
\]

All its nonexpanding conjugates are bounded by constants depending on \(G\).

Thus its expanding coordinate has magnitude at least

\[
c_G'e^n.
\]

In normalized expanding coordinates, the first nonzero derivative difference has magnitude at least

\[
c_G'e^n\lambda^{-kN},
\]

because all earlier derivative differences vanish.

Partitioning each expanding coordinate accordingly bounds the number of selected values in a single residue class by

\[
C_G \frac{e^{hN}}{e^D},
\]

provided \(n\log e\) is sufficiently smaller than \(NL\).

Consequently, for some \(\delta_G>0\),

\[
|\mathcal D_N\bmod e\mathcal O_G|
\geq\delta_G e^D.
\]

#### From positive density to complete coverage

Let

\[
B=\mathcal O_G/e\mathcal O_G.
\]

Concatenating \(s\) binary blocks corresponds to taking the sumset

\[
\mathcal D_N+z^N\mathcal D_N+\cdots+
z^{(s-1)N}\mathcal D_N
\]

in \(B\).

Each summand has density at least \(\delta_G\). Each contains zero and a generating set for the additive group of \(B\), since \(N\geq D\) and \(z\) is a unit.

Suppose the sumset has proper stabilizer \(J\). By Kneser's theorem,

\[
|\text{sumset}|
\geq
|J|+\sum_i\bigl(|z^{iN}\mathcal D_N+J|-|J|\bigr).
\]

Every summand meets at least two \(J\)-cosets, so each term in parentheses is at least

\[
\frac12\delta_G|B|.
\]

Taking \(s>2/\delta_G\) forces complete coverage.

Absorb this fixed number of blocks into the constant \(c_G\). \(\square\)

This is the main new arithmetic observation of the round.

## 9. Consequence for higher \(2\)-adic tests

Suppose \(P\) satisfies (130), and let \(A_T\) be any prescribed signed prefix.

Write the period word as

\[
B_P(z)=S_P(z)-2D_P(z),
\qquad S_P(z)=1+\cdots+z^{P-1}.
\]

We want

\[
(1-z^P)A_T+z^TB_P\equiv0
\pmod{2^a\mathcal O_G}.
\]

Equivalently,

\[
D_P\equiv
\frac{S_P+z^{-T}(1-z^P)A_T}{2}
\pmod{2^{a-1}\mathcal O_G}.
\]

Condition (130) makes the right-hand side integral in \(\mathcal O_G\).

Theorem 122 therefore gives the following.

### Corollary 123

For every fixed \(G\) satisfying (120), every sufficiently large mod-two-compatible period \(P\), and every prescribed finite signed prefix, the period digits can be chosen so that

\[
\boxed{
G\mid Q\pmod{2^a}
\quad\text{for every }a\leq c'_GP.
}
\tag{132}
\]

The same word realizes all these congruences simultaneously.

Thus the mod-two condition already captures all period obstructions detectable at these higher precisions.

This is why a straightforward \(2\)-adic iteration cannot give the desired contradiction.

---

# 10. Allowing a free preperiod makes the obstruction stronger

There is an additional result that surprised me.

For fixed \(G\) and a sufficiently large compatible period \(P\), one can solve the congruence to **arbitrarily high precision**, without enlarging \(P\), by allowing a longer preperiod.

Indeed, multiplication by \(1-z^P\) has nonzero determinant on \(\mathcal O_G\), since \(G\) has no roots of unity.

Let

\[
b=v_2\left(
\left|\operatorname{Res}(G,z^P-1)\right|
\right).
\]

The usual local lifting-the-exponent estimate at the finitely many \(2\)-adic places gives

\[
b=O_G(\log P).
\]

Since the adjugate matrix is integral,

\[
2^b\mathcal O_G
\subseteq
(1-z^P)\mathcal O_G+
2^{a-1}\mathcal O_G
\]

when \(b\leq a-1\), with the evident modification otherwise.

Write the prefix and period using binary polynomials \(D_T,D_P\). The required congruence becomes

\[
(1-z^P)D_T+z^TD_P
\equiv\frac{S_P}{2}
\pmod{2^{a-1}\mathcal O_G}.
\]

First choose the period polynomial \(D_P\) so that

\[
D_P\equiv z^{-T}\frac{S_P}{2}
\pmod{2^{\min(b,a-1)}\mathcal O_G}.
\]

This only requires precision \(O_G(\log P)\), which is available from the preceding theorem.

The remaining target now belongs to the image of multiplication by \(1-z^P\). Solve for \(D_T\) using Theorem 122 with \(T=O_G(a+1)\), allowing a sufficiently large constant.

We have proved the following statement.

\[
\boxed{
\begin{gathered}
P\text{ sufficiently large and satisfying (130)}\\
\Longrightarrow\\
\forall a\geq1\quad
\exists T=O_G(a+1),\quad
\exists Q_{T,P}:\quad G\mid Q_{T,P}\pmod{2^a}.
\end{gathered}
}
\tag{133}
\]

One must be careful about the quantifiers. The polynomials may change as \(a\) increases. This does not give a single polynomial divisible by \(G\) over the integers at every prescribed period.

---

# 11. Where the \(2\)-adic information becomes decisive

There is an exact complementary upper threshold on the required precision.

Suppose \(Q\) has height at most two and degree \(N\). Suppose also that

\[
G\mid Q\pmod{2^a}.
\]

For a prescribed \(F_k^{r_k}\), consider the Hasse derivative

\[
Q^{[j]}(X)=\sum_{\ell\geq j}
\binom{\ell}{j}q_\ell X^{\ell-j},
\qquad 0\leq j<r_k.
\]

We have

\[
Q^{[j]}(\lambda^k)\in
2^a\mathbb Z[\lambda^k].
\]

Unless this algebraic integer vanishes, its norm is at least

\[
2^{an}.
\]

On the other hand, the Salem signature gives

\[
\left|N\bigl(Q^{[j]}(\lambda^k)\bigr)\right|
\leq
2^n(N+1)^{n(j+1)}e^{kLN}.
\]

Thus the strict inequality

\[
\boxed{
a\log2>
\frac{kLN}{n}
+(j+1)\log(N+1)+\log2
}
\tag{134}
\]

forces

\[
Q^{[j]}(\lambda^k)=0.
\]

Taking the maximum over the prescribed factors and derivatives yields exact characteristic-zero divisibility.

For a fixed prefix, \(N=T+P-1\), so the asymptotic threshold is

\[
a_{\rm exact}
\sim
\frac{k_{\max}L}{n\log2}P
\]

as \(P\to\infty\), with \(G\) fixed.

The two results can now be compared directly.

| Precision regime | Consequence |
|---|---|
| Modulo \(2\) | Exact order and multiplicity restrictions (130) |
| \(a\leq c_GP\) | Every compatible sufficiently large period can be lifted |
| \(a>\frac{k_{\max}L}{n\log2}P+O_G(\log P)\) for fixed prefix | Divisibility is necessarily exact |
| Arbitrary \(a\), free preperiod | Congruences remain solvable with \(T=O_G(a+1)\) |

This identifies the relevant quantitative problem. It concerns a linear precision threshold, with constants that depend very sensitively on the arithmetic of \(G\).

---

# 12. What remains for the unrestricted Salem gap

We now have a substantially different formulation of the problem.

Suppose \(\lambda\to1\), and take

\[
r=\left\lfloor\frac{c}{2L}\right\rfloor.
\]

Then the multiplicity theorem gives two polynomials \(Q_1,Q_2\) satisfying

\[
\gcd(Q_1,Q_2)=F^r.
\]

They simultaneously have

- coefficient height at most two;
- an initial block of consecutive signs;
- even coefficients thereafter;
- a noncyclotomic common divisor of arbitrarily large multiplicity;
- exactly one distinct exterior common root;
- no common extraneous factors.

Moreover,

\[
M(F^r)=e^{rL}\leq e^{c/2}.
\]

Thus these highly repeated common factors have Mahler measure arbitrarily close to one if we choose a smaller absolute amplification constant.

The original ambition of exploiting higher \(2\)-adic congruences was reasonable. What we have discovered is that there is considerable flexibility in the binary digits, sufficient to satisfy all the congruence conditions through a positive linear fraction of the available precision.

**The remaining opportunity is to exploit exact simultaneous multiplicity, especially across two different period representations.**

In particular, I would investigate the following question.

> Is there an absolute bound on the multiplicity of a noncyclotomic irreducible factor of Salem signature in the gcd of two normalized eventually periodic sign numerators, when their remaining factors are relatively prime?

A positive answer would immediately give the unrestricted Salem gap by Theorem 120.

This formulation alone is not progress towards proving that bound. The potentially useful new input is the combination of exact multiplicity amplification with the arithmetic transition (134). We need to exploit information that cannot be reproduced by the finite lifts of Theorem 122.

One possibility is to work directly with the integral Hasse-derivative relations at every unimodular conjugate,

\[
\sum_{\ell=0}^{N}
q_\ell\binom{\ell}{j}\zeta^{\ell-j}=0,
\qquad 0\leq j<r.
\]

These constitute simultaneous exact high-order Fourier cancellations at \(n-2\) distinct frequencies, together with the corresponding exponentially weighted cancellations at \(\lambda\) and \(\lambda^{-1}\). The \(2\)-adic constraints control the same coefficients through binomial coefficients and their carries.

A successful argument would have to combine these two structures before allowing the period length to grow.

---

**My assessment:** the multiplicity amplification is now supported by a complete mathematical argument, including the Jordan-block issue. The linear-precision lifting theorem is a new research proof that deserves independent verification. Together, they establish both the power and the limitation of the proposed approach.

The unrestricted Salem gap remains open. I would carry forward the exact high-multiplicity common-divisor problem and discontinue attempts to derive a contradiction merely by increasing the modulus while permitting unrestricted digit lengths.

The cloud workspace remains unavailable, so these proofs have not been added to the repository.

---

## 521 · User

Continue with the multi-agent approach. Let us try to bound the multiplicity of the common Salem factor by combining the exact Hasse-derivative relations at all conjugates with the 2-adic constraints and close the unrestricted Salem gap.

---

## 522 · Assistant

I’ll split the attack between the Hasse derivatives, the \(2\)-adic constraints, and the interaction between two exact multiples. I’ll also check whether the previous construction already forces cancellations that make some of those tests redundant.

---

## 523 · Assistant

The new argument locates a sharp threshold. Below it, signed period words can pass the simultaneous \(2\)-adic tests while missing even the first Salem zero. Above it, the norm forces exact vanishing. I also found a version for differences of sign words where every lower derivative vanishes exactly and only the final derivative fails.

---

## 524 · Assistant

We have reached a substantially stronger result concerning the interaction between the Hasse derivatives and the \(2\)-adic constraints.

**The precision threshold obtained from the algebraic norm is essentially sharp.** This remains true when every lower-order Hasse derivative vanishes exactly, when the neutral conjugate coordinates are bounded, and when we impose the signed coefficient structure.

This is disappointing for the proposed route to the Salem gap, but it answers a fundamental question about the method. We can now distinguish the arithmetic information supplied by higher congruences from the information required to force actual divisibility.

The multi-agent investigation also produced a stronger amplification result involving finite ternary polynomials, without using eventually periodic denominators.

# 1. The sharp Hasse–\(2\)-adic transition

Let \(F\) be the minimal polynomial of a Salem number \(\lambda\), of degree \(n\), and put

\[
L=\log\lambda.
\]

Fix a positive integer \(r\) satisfying

\[
rL<c_0
\]

for a sufficiently small absolute constant, say \(c_0=10^{-4}\).

Write

\[
G=F^r.
\]

Recall that the Hasse derivatives are

\[
Q^{[j]}(X)=\sum_{\ell\geq j}
\binom{\ell}{j}q_\ell X^{\ell-j}.
\]

The exact condition \(F^r\mid Q\) is equivalent to

\[
Q^{[j]}(\alpha)=0
\]

at every conjugate \(\alpha\) of \(\lambda\), for every \(0\leq j<r\).

We want to know whether combining some of these exact identities with high-order \(2\)-adic divisibility forces the remaining identities.

The following result gives a nearly complete answer.

## Theorem 124 — Sharpness of the arithmetic transition

For every sufficiently large \(N\), there is a nonzero polynomial

\[
D_N\in\{-1,0,1\}[X],\qquad \deg D_N<N,
\]

such that

\[
\boxed{
F^{r-1}\mid D_N,\qquad
F^r\nmid D_N,
}
\tag{124}
\]

but

\[
\boxed{
F^r\mid D_N\pmod{2^{a_N}},
\qquad
a_N=\frac{LN}{n\log2}-O_{F,r}(1).
}
\tag{125}
\]

The polynomials can additionally be chosen with uniformly bounded highest relevant derivative coordinates at every nonexpanding conjugate:

\[
\boxed{
|D_N^{[r-1]}(\alpha)|\leq C_{F,r}
\qquad(|\alpha|\leq1,\ F(\alpha)=0).
}
\tag{126}
\]

Conversely, under these bounded-coordinate conditions, exact divisibility is forced at

\[
\boxed{
a>\frac{LN}{n\log2}+O_{F,r}(1)
}
\tag{127}
\]

when the expanding coordinate is normalized as in the construction below.

Without that extra normalization, the elementary norm bound gives an additional \(O_{F,r}(\log N)\) term.

Thus, even when **all but the last Hasse-derivative relations hold exactly**, the remaining relation can fail through essentially the entire range permitted by the algebraic norm.

## 2. Proof

The relevant arithmetic lattice is

\[
\mathcal A_r=\mathbb Z[X]/(F^r).
\]

Its rank is \(nr\).

Use the expanding, contracting and neutral derivative coordinates supplied by the decomposition over \(\mathbb C\). At the expanding root, the multiplication operator is

\[
A_+=\lambda(1+\varepsilon)
\quad\text{in}\quad
\mathbb R[\varepsilon]/(\varepsilon^r).
\]

### Step 1. Produce exponentially many controlled states

The multiplicity construction from the preceding investigation gives a useful strengthening.

There are at least

\[
c_{F,r}\exp(rLN)
\tag{128}
\]

distinct signed-polynomial states of length \(N\) in \(\mathcal A_r\) such that:

- all nonexpanding derivative coordinates are bounded by a fixed constant;
- the expanding coordinates, after applying \(A_+^{-N}\), belong to a fixed bounded set.

To see the cardinality lower bound, allow a small arbitrary initial real signal in the filter construction. Its first \(r\) coefficients prescribe an open set of expanding derivative coordinates through confluent Vandermonde interpolation.

The subsequent rounding and neutral steering preserve those prescribed expanding targets.

The normalized tail uncertainty has volume

\[
O_{F,r}\bigl(\det A_+^{-N}\bigr)
=
O_{F,r}(e^{-rLN}).
\]

Covering an open set of fixed positive volume requires at least the number of states in (128).

This argument uses the full repeated-root construction, including the neutral Jordan coordinates.

### Step 2. Count the states modulo \(F^{r-1}\)

Project these states to

\[
\mathcal A_{r-1}=\mathbb Z[X]/(F^{r-1}).
\]

Their images lie in a bounded nonexpanding region and an expanding region whose volume is

\[
O_{F,r}(e^{(r-1)LN}).
\]

The number of lattice points is bounded by the same order. For the expanding block this follows by adjoining a fixed fundamental domain to the expanding parallelepiped, since the least singular value of the expanding operator tends to infinity.

Consequently, some fiber of the projection contains at least

\[
c'_{F,r}e^{LN}
\tag{129}
\]

distinct states.

Every pair of states in that fiber has exactly matching Hasse derivatives of orders

\[
0,1,\ldots,r-2
\]

at all the Salem conjugates.

This is the crucial use of the exact derivative relations.

### Step 3. Impose the final \(2\)-adic congruence

The kernel of the projection is

\[
(F^{r-1})/(F^r)\simeq\mathbb Z[X]/(F).
\]

It has rank \(n\), independently of \(r\).

Choose one state in the fiber as the origin and use these kernel coordinates.

Modulo \(2^{a+1}\), there are at most

\[
2^{n(a+1)}
\]

possible kernel-coordinate classes.

Whenever

\[
2^{n(a+1)}<c'_{F,r}e^{LN},
\]

two distinct states in the fiber agree modulo \(2^{a+1}\).

Let their signed-polynomial representatives be \(U\) and \(V\), and put

\[
D_N=\frac{U-V}{2}.
\]

Then the coefficients of \(D_N\) are ternary.

Because the two original states are distinct modulo \(F^r\), but coincide modulo \(F^{r-1}\),

\[
F^{r-1}\mid D_N,\qquad F^r\nmid D_N.
\]

Their modular agreement gives

\[
F^r\mid D_N\pmod{2^a}.
\]

Taking the largest permissible \(a\) proves (125).

Their nonexpanding derivative coordinates remain bounded, establishing (126).

### Step 4. The converse

Write

\[
D_N=F^{r-1}B_N.
\]

At a conjugate \(\alpha\),

\[
D_N^{[r-1]}(\alpha)=F'(\alpha)^{r-1}B_N(\alpha).
\]

The congruence modulo \(2^a\) implies

\[
B_N(\lambda)\in2^a\mathbb Z[\lambda].
\]

Unless \(F\mid B_N\), its norm is a nonzero integer divisible by \(2^{an}\).

The controlled nonexpanding coordinates give

\[
|B_N(\alpha)|\leq C_{F,r}
\]

there.

At the expanding embedding, because all lower coordinates of the difference vanish, the triangular Jordan terms disappear. The normalized expanding-coordinate bound gives

\[
|B_N(\lambda)|\leq C_{F,r}e^{LN}.
\]

Therefore

\[
2^{an}\leq C'_{F,r}e^{LN}.
\]

Equivalently,

\[
a\leq \frac{LN}{n\log2}+O_{F,r}(1).
\]

This proves the claimed transition. \(\square\)

---

# 3. Why increasing multiplicity does not improve the threshold

I consider this the central finding of the investigation.

Initially, the hope was that \(r\) exact derivative conditions at \(n\) conjugates would give \(nr\) independent arithmetic constraints, while there is only one expanding conjugate.

The expanding conjugate, however, acquires an \(r\)-dimensional Jordan component.

Its determinant over \(N\) steps is

\[
\det A_+^N=e^{rLN}.
\]

The arithmetic lattice has rank \(nr\), giving

\[
2^{anr}
\]

residue classes.

The two quantities balance when

\[
2^{anr}\asymp e^{rLN},
\]

which is equivalent to

\[
\boxed{a\asymp\frac{LN}{n\log2}.}
\]

The factor \(r\) cancels exactly.

The same cancellation holds if we first impose \(r-1\) derivative relations in characteristic zero and only then impose the final congruence.

| Arithmetic object | Expanding volume | Modular classes |
|---|---:|---:|
| \(F\) | \(e^{LN}\) | \(2^{an}\) |
| \(F^r\) | \(e^{rLN}\) | \(2^{anr}\) |
| Final derivative after \(F^{r-1}\) is exact | \(e^{LN}\) | \(2^{an}\) |

This explains why multiplicity amplification alone has failed to yield a contradiction.

It also shows that the obstruction is present even after exploiting the special Salem signature, the exact lower-order derivative identities, integrality, and the full collection of conjugates.

---

# 4. Returning to the original signed coefficient problem

There is a possible criticism of Theorem 124. Taking the difference of two signed words produces ternary coefficients, thereby weakening the original parity restrictions.

We investigated that issue separately.

A stronger construction is available.

## Proposition 125 — Signed false positives at the same scale

For \(rL\) sufficiently small, there are eventually periodic sign numerators \(Q_N\), of degree at most \(N+O_{F,r}(1)\), satisfying

\[
F^r\mid Q_N\pmod{2^{a_N}},
\]

where

\[
a_N=\frac{LN}{n\log2}-O_{F,r}(1),
\]

but

\[
F^r\nmid Q_N.
\]

The construction uses interleaved sign sequences.

### Construction

Take two streams at base \(\lambda^2\), and form

\[
U(z)=U_0(z^2)+zU_1(z^2).
\]

Choose a small arbitrary polynomial \(C_0\) prescribing the expanding derivative coordinates of the first stream.

At \(y=\lambda^{-2}\), choose \(C_1\) by finite Hermite interpolation to satisfy

\[
C_1(y)\equiv-y^{-1/2}C_0(y)
\pmod{(y-\lambda^{-2})^r}.
\]

Thus

\[
C_0(z^2)+zC_1(z^2)
\]

vanishes to order \(r\) at \(z=\lambda^{-1}\).

The initial coefficient cube for \(C_0\) can be chosen sufficiently small that both streams admit the rounding construction.

Run the filters independently on the two streams. Their expanding coordinates realize the prescribed jets. Their neutral coordinates can be maintained in uniformly bounded regions.

The combined stream consequently has bounded expanding, contracting and neutral coordinates, including all derivative orders.

As \(C_0\) varies, the first-stream prefixes provide at least

\[
c_{F,r}e^{rLN}
\]

distinct states modulo \(F_2^r\).

Choose two such first-stream prefixes agreeing modulo \(2^a\), but distinct in characteristic zero. Complete the first interleaved stream to an exact eventually periodic sign multiple, and replace only its first-stream prefix by the second prefix.

The numerator changes by a polynomial of the form

\[
(1-z^P)\bigl(V(z^2)-U_0^{\mathrm{pref}}(z^2)\bigr).
\]

The modular divisibility survives. Exact divisibility fails because substitution \(y=z^2\) preserves the local multiplicities at the designated roots, and \(1-z^P\) is nonzero there.

The bounded-state construction permits completion with additional length bounded in terms of \(F,r\).

This establishes the signed version of the obstruction. The constants are nonuniform in the Salem polynomial and the multiplicity.

---

# 5. A stronger theorem about simultaneous periods

We also obtained an improvement on the earlier linear-precision covering theorem.

The earlier bound had an unspecified constant \(c_G\). The new investigation identifies the principal constant.

Let

\[
\mathcal A=\mathbb Z[X]/(F^r).
\]

For \(e\geq2\), consider the binary residue set

\[
\mathcal D_N(e)=
\left\{
\sum_{j=0}^{N-1}d_jX^j:
d_j\in\{0,1\}
\right\}
\pmod{e\mathcal A}.
\]

The proposed strengthened theorem is

\[
\boxed{
\log e\leq\frac{LN}{n}-C_{F,r}
\quad\Longrightarrow\quad
\mathcal D_N(e)=\mathcal A/e\mathcal A.
}
\tag{130}
\]

Here again \(rL\) must be sufficiently small.

The proof uses an additional feature of Salem polynomials that is absent from hyperbolic algebraic systems.

## The key lemma — absence of square-summable carries

Suppose \(x_j\in[-1/2,1/2]\), indexed by \(\mathbb Z\), satisfies

\[
\sum_{j\in\mathbb Z}|x_j|^2<\infty
\]

and

\[
G(S)x\in\mathbb Z^{\mathbb Z},
\]

where \(S\) is the shift operator and \(G=F^r\).

Then

\[
\boxed{x_j=0\quad\text{for all }j.}
\]

**Proof.**

Since \(G(S)x\) is an integral square-summable sequence, it has finite support. Its Fourier transform is therefore a Laurent polynomial \(A\) with integral coefficients.

On the unit circle,

\[
\widehat x(z)=\frac{A(z)}{G(z)}
\]

up to the harmless choice of shift orientation.

Because \(\widehat x\in L^2\), the numerator must vanish at every unimodular root of \(F\) with multiplicity at least \(r\).

Irreducibility forces

\[
F^r\mid A.
\]

Since \(G\) is monic with unit constant coefficient, the quotient is an integral Laurent polynomial.

Thus all \(x_j\) are integers.

The centered bound forces \(x_j=0\). \(\square\)

This lemma is a particularly clean use of the Salem signature.

## Application to modular Fourier analysis

An additive character \(\chi\) of \(\mathcal A/e\mathcal A\) has centered phase representatives

\[
\chi(X^j)=\exp(2\pi i b_j/e),
\qquad |b_j|\leq e/2.
\]

Their recurrence satisfies

\[
G(S)b\equiv0\pmod e.
\]

The Fourier transform of a random binary word contains the product

\[
\prod_{j=0}^{N-1}
\frac{1+\chi(X^j)}2.
\]

If the absolute value of this product is bounded away from zero, then

\[
\sum_{j=0}^{N-1}\left(\frac{b_j}{e}\right)^2
=O(1).
\]

Define the integral carries

\[
c_j=\frac{G(S)b_j}{e}.
\]

Only boundedly many \(c_j\) can be nonzero.

More importantly, none of those nonzero carries can move arbitrarily far from both ends of the interval. Otherwise, translating around such a carry and passing to a limit produces a nonzero square-summable centered sequence forbidden by the preceding lemma.

Hence the middle of the phase sequence satisfies an exact integral recurrence over an interval of length

\[
N-O_{F,r}(1).
\]

Apply a suitable power of \(F(S)\) to isolate a nonzero simple Salem recurrence.

The algebraic norm then implies

\[
\lambda^{N-O_{F,r}(1)}
\leq C_{F,r}e^n.
\]

Therefore nontrivial Fourier coefficients must become small when

\[
LN-n\log e\longrightarrow+\infty.
\]

Combining this Fourier decay with the positive-density packing result from the preceding investigation, using three interleaved binary streams, gives the covering assertion (130).

The interleaving is important. Two streams supply distributions with bounded Fourier \(L^2\) norms, and the third supplies the small Fourier supremum. The subgroup-index issue arising from \(\mathbb Z[\lambda^3]\subseteq\mathbb Z[\lambda]\) can be handled by a fixed additional prefix, since the index is finite.

I regard this strengthened covering theorem as a research proof requiring further independent verification, particularly the uniform Fourier-decay and finite-index steps.

Its significance is that even the coefficient parity and the simultaneous period constraints appear compatible with essentially the entire subcritical range of precision.

---

# 6. A positive advance — finite ternary multiples with exact gcd

There is another result from this investigation that I think is worth developing independently of the \(2\)-adic approach.

Previously we obtained two eventually periodic sign numerators of height two with exact gcd \(F^r\).

We can improve the coefficient bound and eliminate the periodic denominators.

## Theorem 126 — Finite ternary amplification

Under the preceding small-weight hypothesis, there exist finite polynomials

\[
A,B\in\{-1,0,1\}[X]
\]

such that

\[
\boxed{\gcd(A,B)=F^r.}
\tag{131}
\]

The argument extends to the simultaneous product

\[
G=\prod_kF_k^{r_k}.
\]

### Proof idea

The controlled trajectories constructed for the multiplication operator on \(\mathbb Z[X]/G\) remain in a finite set of arithmetic states.

Suppose that every finite ternary multiple of \(G\) were also divisible by an unwanted irreducible factor \(H\).

If two finite sign words give the same \(G\)-state at the same time, their difference divided by two is a ternary multiple of \(G\). The two words must therefore also agree modulo \(H\).

We now distinguish three possibilities.

**An unwanted noncyclotomic factor.** Choose an interior conjugate \(w\) of \(H\). By inserting small auxiliary control impulses after initialization, one can produce arbitrarily many infinite sign trajectories having different evaluations at \(w\), while keeping all their \(G\)-states in the same fixed bounded region.

Their sufficiently long prefixes then have different evaluations at \(w\).

There are only finitely many possible \(G\)-states, contradicting the assumed implication between the two kinds of collisions.

**An excess multiplicity.** Apply the same construction to the first unwanted derivative at the designated interior root. The lower derivative coordinates already vanish exactly, so translating the control impulse preserves the nonzero derivative separation.

**An unwanted cyclotomic factor.** Append a bounded discrepancy coordinate at the corresponding torsion frequency. By prescribing different small Fourier means at this frequency, one produces arbitrarily many distinct prefix Fourier values while maintaining uniformly bounded genuine Salem states.

Again, finite-state pigeonholing produces a ternary collision that excludes the unwanted factor.

It follows that the gcd of all finite ternary multiples is precisely \(G\).

To reduce this to two polynomials, fix one nonzero ternary multiple \(A\). For each unwanted irreducible factor or excess multiplicity of \(A\), choose a witnessing ternary multiple.

Concatenate sufficiently separated shifted copies of these witnesses. Their supports are disjoint, preserving the ternary coefficient restriction. Choose the shifts and numbers of copies to avoid cancellation at each of the finitely many unwanted evaluations.

The resulting polynomial \(B\) has exactly the desired gcd with \(A\). \(\square\)

## 7. The ternary polynomials can be almost Littlewood polynomials

There is an additional quantitative consequence.

Put

\[
h=\log M(G)=L\sum_k kr_k.
\]

The number of distinct algebraic states generated by binary words of length \(N\) is at most

\[
\exp(hN+O_G(\log N)).
\]

Indeed, the expanding derivative-coordinate volume contributes \(e^{hN}\), the neutral derivative coordinates contribute a polynomial in \(N\), and the contracting coordinates remain bounded.

Among the \(2^N\) binary words, some fiber therefore contains at least

\[
\exp\left((\log2-h)N-O_G(\log N)\right)
\]

words.

A standard Hamming-distance concentration argument gives two words in this fiber differing at least at

\[
\left(1-\sqrt{2h}-o(1)\right)N
\]

positions.

For completeness, write \(A\) for the fiber and \(D(X)\) for the Hamming distance of a uniformly random binary word \(X\) to \(A\). Bounded differences gives

\[
\Pr(D=0)\leq
\exp\left(-\frac{2(\mathbb ED)^2}{N}\right).
\]

Thus

\[
\mathbb ED\leq N\sqrt{\frac h2}+o(N).
\]

Choose a word \(x\) for which

\[
D(x)+D(1-x)\leq2\mathbb ED.
\]

Nearest points in \(A\) to these complementary words have the asserted separation.

Their difference is a ternary polynomial divisible by \(G\).

Combining with the finite witness construction above gives two polynomials with exact gcd \(G\) and nonzero coefficient densities arbitrarily close to

\[
\boxed{1-\sqrt{2\log M(G)}.}
\tag{132}
\]

In particular, choosing

\[
r=\left\lfloor L^{-1/2}\right\rfloor
\]

gives

\[
r\longrightarrow\infty,\qquad
rL\longrightarrow0.
\]

A hypothetical sequence of Salem numbers tending to one would therefore force pairs of finite ternary polynomials whose common divisor is

\[
F^{\,\lfloor L^{-1/2}\rfloor},
\]

while the proportion of zero coefficients tends to zero.

This is stronger than the original height-two amplification in terms of coefficient density.

---

# 8. The remaining opportunity for a proof

We can now summarize what the unrestricted Salem gap would have to overcome.

| Proposed obstruction | Outcome |
|---|---|
| High multiplicity at all Salem conjugates | Compatible with the sign-series construction |
| Exact vanishing of every lower Hasse derivative | Compatible with near-critical modular false positives |
| Bounded nonexpanding derivative coordinates | Compatible with those same false positives |
| Simultaneous high \(2\)-adic precision | Compatible up to the norm threshold |
| Exact common noncyclotomic divisor | Achievable with two finite ternary multiples |
| Asymptotically full nonzero coefficient density | Also achievable when \(rL\to0\) |
| Uniform control of the arithmetic constants as \(F,r\) vary | Open |

The last row is especially important.

Every construction above allows constants depending on the entire Salem polynomial and the amplification multiplicity.

For a fixed \(F\), these constants are harmless. Along a hypothetical sequence approaching one, they may become enormous.

The opportunity I see now is to make the growth of those constants interact with the saturation of the Hasse norm bound.

At the final nonvanishing Hasse derivative, write

\[
D=F^{r-1}B.
\]

Then we have the exact identity

\[
\boxed{
\prod_{F(\alpha)=0}
|D^{[r-1]}(\alpha)|
=
|\operatorname{disc}F|^{r-1}
|\operatorname{Res}(F,B)|.
}
\tag{133}
\]

If the final derivative also vanishes modulo \(2^a\), this implies

\[
\prod_{F(\alpha)=0}
|D^{[r-1]}(\alpha)|
\geq
|\operatorname{disc}F|^{r-1}2^{an}.
\]

The discriminant term disappears into the fixed-polynomial constants of Theorem 124. It cannot safely be discarded when \(r\to\infty\).

This gives a concrete reason to return to the original discriminant question in the repository.

A hypothetical small Salem sequence has to accommodate simultaneously

\[
r\asymp L^{-1},
\]

large derivative multiplicities, the powers of the discriminant in (133), and the volume of the neutral derivative-coordinate lattice.

The relevant lattice is now the nonreduced order

\[
\mathbb Z[X]/(F^r),
\]

whose confluent Vandermonde determinant involves

\[
|\operatorname{disc}F|^{r^2/2}
\]

when Hasse derivative coordinates are used.

That quadratic dependence on \(r\) is the arithmetic feature I would prioritize next. The basic entropy argument only detects a linear dependence on \(r\).

---

## Conclusion

We have not closed the unrestricted Salem gap.

We have, however, answered the specific question of whether higher \(2\)-adic information automatically becomes more powerful under multiplicity amplification. The answer is negative at the level of the leading precision threshold. The expanding volume and the modular lattice rank grow at exactly matching rates.

The next serious attack should exploit the **quadratic multiplicity dependence of the confluent discriminant**, retaining uniform control of the lattice constants as the Salem degree and the multiplicity grow simultaneously.

I would concentrate the next multi-agent investigation there, with particular attention to whether (133) can force a contradiction for sufficiently short, high-density ternary multiples.

The results above remain research proofs. The strengthened covering theorem and the quantitative finite-multiple construction merit additional independent auditing before publication. The cloud workspace remains unavailable, so I have not been able to incorporate them into the repository.

---

## 525 · User

Continue with the multi-agent approach. Let us try to exploit the quadratic dependence on multiplicity of the confluent discriminant and see whether (133) can force a contradiction for short, high-density ternary multiples.

---

## 526 · Assistant

I’ll have independent agents check the determinant, the shortest lengths we can guarantee, and the derivative bounds for dense ternary polynomials. I’ll compare them at the same degree and multiplicity to see whether there’s a contradiction.

---

## 527 · Assistant

The determinant calculation revealed an exact cancellation. The same discriminant power appears in the volume of the coefficient lattice and in the derivative determinant. I also found a way to bound how short a ternary multiple can be, using all the unimodular zeros at once. I’m checking the constants against (133).

---

## 528 · Assistant

We have found an important structural fact about the quadratic discriminant amplification. It changes my assessment of this approach.

**The factor \(|\operatorname{disc} F|^{r^2/2}\) cancels exactly in the joint Hasse-derivative geometry.** This is an algebraic identity, independent of any asymptotic estimates.

We also obtained a new lower bound on the length of ternary polynomials containing highly repeated Salem factors, and a theorem showing that the joint derivative inequalities can be satisfied by polynomials with almost all their coefficients equal to \(\pm1\).

Together, these results explain precisely why the anticipated quadratic amplification does not automatically produce a contradiction.

There remains an arithmetic distinction that the analysis does not resolve.

# 1. The setting

Let \(F\) be the minimal polynomial of a Salem number \(\lambda\), and put

\[
n=\deg F,\qquad L=\log\lambda,\qquad D=|\operatorname{disc}F|.
\]

Suppose that

\[
Q(X)=F(X)^r B(X),\qquad \deg Q<N,
\]

where \(Q\) is a nonzero ternary polynomial and \(F\nmid B\).

We have the exact identity from the previous investigation,

\[
\boxed{
\prod_{F(\alpha)=0}
|Q^{[r]}(\alpha)|
=D^r|\operatorname{Res}(F,B)|.
}
\tag{133}
\]

In particular,

\[
\prod_\alpha |Q^{[r]}(\alpha)|\geq D^r.
\]

If additionally

\[
F^{r+1}\mid Q\pmod{2^a},
\]

then

\[
\boxed{
\prod_\alpha |Q^{[r]}(\alpha)|
\geq D^r2^{an}.
}
\tag{134}
\]

The strategy was to exploit the quadratic dependence on \(r\) of the confluent Vandermonde determinant, alongside the bounded coefficients and high density of \(Q\).

We can now analyze this strategy rather precisely.

---

# 2. Exact cancellation of the confluent discriminant

This is the most important result of the investigation.

For \(s\geq1\), let \(V_s\) denote the \(ns\times N\) confluent Vandermonde matrix whose rows are the evaluations

\[
Q\longmapsto Q^{[j]}(\alpha),
\qquad F(\alpha)=0,\quad 0\leq j<s.
\]

Its entries are

\[
(V_s)_{(\alpha,j),k}
=\binom{k}{j}\alpha^{k-j}.
\]

Let \(U_s\) be the coefficient matrix of the polynomials

\[
F^s,\ XF^s,\ \ldots,\ X^{N-ns-1}F^s.
\]

Thus \(U_s\) has \(N\) rows and \(N-ns\) columns, and

\[
\ker V_s=\operatorname{im}U_s.
\]

Define

\[
T_s=\det(U_s^*U_s).
\]

Equivalently, \(T_s\) is the Toeplitz determinant of order \(N-ns\) with symbol \(|F(e^{it})|^{2s}\).

## Theorem 135 — Exact confluent determinant factorization

For every \(N\geq ns\),

\[
\boxed{
\det(V_sV_s^*)=D^{s^2}T_s.
}
\tag{135}
\]

### Proof

The rows of \(V_s\) annihilate the columns of \(U_s\).

Consequently, their complementary maximal minors are proportional, up to alternating signs.

The determinant of the first \(ns\) columns of \(V_s\) is the ordinary confluent Vandermonde determinant,

\[
\left|
\det V_s[:,0,\ldots,ns-1]
\right|
=D^{s^2/2}.
\]

The complementary minor of \(U_s\) is triangular with diagonal entries one, because \(F\) is monic.

It follows that for every subset \(I\) of \(ns\) columns,

\[
|\det V_s[:,I]|
=
D^{s^2/2}|\det U_s[I^c,:]|.
\]

Applying Cauchy–Binet gives

\[
\begin{aligned}
\det(V_sV_s^*)
&=\sum_{|I|=ns}|\det V_s[:,I]|^2\\
&=D^{s^2}\sum_{|I|=ns}|\det U_s[I^c,:]|^2\\
&=D^{s^2}\det(U_s^*U_s).
\end{aligned}
\]

This proves the identity. \(\square\)

## 3. What happens when we impose the lower derivative identities?

Let \(E_r\) denote the matrix of the order-\(r\) Hasse derivatives, so

\[
V_{r+1}=
\begin{pmatrix}
V_r\\
E_r
\end{pmatrix}.
\]

Let \(\Pi_r\) be the orthogonal projection onto \(\ker V_r\).

The Gram matrix of the remaining derivative constraints, after imposing all the lower-order vanishings, is

\[
K_r=E_r\Pi_r E_r^*.
\]

By the Schur-complement formula and (135),

\[
\det K_r
=
\frac{\det(V_{r+1}V_{r+1}^*)}
{\det(V_rV_r^*)}.
\]

Therefore

\[
\boxed{
\det K_r=D^{2r+1}\frac{T_{r+1}}{T_r}.
}
\tag{136}
\]

This is an exact identity.

The derivative volume has the factor

\[
D^{r+1/2},
\]

whereas the arithmetic lower bound in (133) has the factor

\[
D^r.
\]

After division, the apparent multiplicity advantage disappears and leaves

\[
\boxed{
D^{1/2}\sqrt{\frac{T_{r+1}}{T_r}}.
}
\tag{137}
\]

In particular, the quadratic exponent in the original determinant has been absorbed into the geometry of the kernel lattice.

This is the obstruction we were missing.

---

# 4. A lower bound for the remaining Toeplitz determinant ratio

The next question is whether

\[
\frac{T_{r+1}}{T_r}
\]

could be sufficiently small to rescue the argument.

One of the agents found a particularly clean answer.

## Theorem 138

Whenever

\[
N\geq n(2r+1),
\]

we have

\[
\boxed{
\frac{T_{r+1}}{T_r}
\geq
\exp\left(2L\bigl(N-(2r+1)n\bigr)\right)
\geq1.
}
\tag{138}
\]

### Proof

Write

\[
f(h,t)=\log\det T_h(|F|^{2t}),
\]

where \(T_h\) denotes the Toeplitz matrix of order \(h\).

We use three standard properties.

**First**, \(f(h,t)\) is convex in \(t\), by the integral representation of Toeplitz determinants and Hölder's inequality.

Since \(f(h,0)=0\),

\[
f(h,r+1)\geq\frac{r+1}{r}f(h,r).
\]

**Second**, \(f(h,t)\) is concave in the integer variable \(h\).

Indeed, consecutive determinant ratios are the minimum weighted squared norms of monic polynomials of successive degrees. Multiplication by \(z\) preserves the boundary norm, so these minimum norms are nonincreasing.

Since \(f(0,t)=0\),

\[
f(h-n,r)\geq\frac{h-n}{h}f(h,r).
\]

**Third**, Jensen's inequality gives

\[
f(h,r)\geq2hrL.
\]

Now take \(h=N-nr\). Combining the first two inequalities,

\[
\begin{aligned}
\log T_{r+1}-\log T_r
&=f(h-n,r+1)-f(h,r)\\
&\geq
\left(
\frac{r+1}{r}\frac{h-n}{h}-1
\right)f(h,r)\\
&=
\frac{N-(2r+1)n}{rh}f(h,r).
\end{aligned}
\]

The last coefficient is nonnegative under our length hypothesis.

Using the third inequality proves (138). \(\square\)

Thus the Toeplitz correction actually works against the hoped-for contradiction over the entire range \(N\geq n(2r+1)\).

This suggests concentrating on exceptionally short multiples.

We therefore investigated how short they can be.

---

# 5. A universal lower bound for the length of a repeated Salem multiple

The following argument is independent of the discriminant.

Let

\[
Q(z)=\sum_{j=0}^{N-1}q_jz^j,
\qquad q_j\in\{-1,0,1\},
\]

and let

\[
W=\sum_j|q_j|^2
\]

be the number of nonzero coefficients.

Suppose \(F^r\mid Q\).

The polynomial has \(n-2\) distinct unimodular zeros, each of multiplicity at least \(r\).

## Theorem 139 — Multiplicity versus length

There is an absolute constant \(C\) such that

\[
\boxed{
(N-1)\log(CWr)
\geq
\frac{4}{\pi e}(n-2)r^2.
}
\tag{139}
\]

In particular,

\[
\boxed{
N\log N\gg nr^2.
}
\tag{140}
\]

This is stronger than the elementary degree restriction \(N\geq nr+1\) whenever \(r\) grows sufficiently rapidly.

### Proof

Set

\[
\sigma=\frac{N-1}{2},
\qquad q(t)=e^{-i\sigma t}Q(e^{it}).
\]

The frequencies of \(q\) have absolute value at most \(\sigma\).

Parseval gives

\[
\int_{\mathbb T}|q^{(j)}(t)|^2\,dm(t)
\leq \sigma^{2j}W.
\]

Define the derivative envelope

\[
M(t)^2=
|q(t)|^2+
\sum_{h\geq1}
\frac{|q^{(rh)}(t)|^2}{h^2\sigma^{2rh}}.
\]

Then

\[
\int M^2\,dm\leq C_1W.
\]

By Cauchy–Schwarz and Parseval applied to the derivatives of the summands,

\[
\int |(M^2)'|\,dm\leq C_2\sigma W.
\]

Hence, writing

\[
M_\delta(t)=\sup_{|u-t|\leq\delta}M(u),
\]

we obtain

\[
\int M_\delta^2\,dm
\leq C_3(1+\sigma\delta)W.
\]

Take

\[
\delta=\frac{r}{e\sigma}.
\]

For each \(t\), let \(\theta_1,\ldots,\theta_h\) be the arguments of the unimodular zeros within angular distance \(\delta\) of \(t\).

Repeated-node interpolation, using the \(r\)-fold vanishing at each of these points, gives

\[
|q(t)|
\leq
\frac{\sup_{|u-t|\leq\delta}|q^{(rh)}(u)|}{(rh)!}
\prod_{i=1}^{h}|t-\theta_i|^r.
\]

The definition of \(M_\delta\) and the factorial lower bound give

\[
|q(t)|
\leq
M_\delta(t)
\prod_{i=1}^{h}
\left(\frac{|t-\theta_i|}{\delta}\right)^r.
\]

Here the remaining factor \(h^{1-rh}\) is at most one.

This estimate automatically accounts for overlapping neighborhoods of the roots.

Integrating logarithms yields

\[
\log M(Q)
\leq
\int\log M_\delta\,dm
-\frac{(n-2)r\delta}{\pi}.
\]

Since \(Q\) is a nonzero integer polynomial,

\[
\log M(Q)\geq0.
\]

Finally,

\[
\int\log M_\delta\,dm
\leq
\frac12\log(CWr).
\]

Substitution of \(\delta\) proves (139). \(\square\)

### Consequence for our amplification

Taking

\[
r\asymp\frac1L
\]

gives

\[
\boxed{
N\gg\frac{n}{L^2\log N}.
}
\tag{141}
\]

Thus any construction producing very high multiplicity must pay a substantial length cost, independently of its arithmetic structure.

This is relevant because the derivative estimates in (133) become progressively weaker as the length increases.

---

# 6. The strongest direct derivative estimate

We can improve the naive estimate on \(Q^{[r]}\) by exploiting all lower derivative cancellations.

Since \(F^r\mid Q\),

\[
\sum_{j=0}^{N-1}q_j\alpha^jp(j)=0
\]

for every polynomial \(p\) of degree less than \(r\), and every conjugate \(\alpha\) of \(\lambda\).

Consequently, the monomial \(j^r\) can be replaced by any monic polynomial of degree \(r\).

Using the rescaled Chebyshev polynomial on \([0,N-1]\) gives

\[
\left|\alpha^r Q^{[r]}(\alpha)\right|
\leq
\frac{2W}{r!}
\left(\frac{N-1}{4}\right)^r
\max(1,|\alpha|)^{N-1}.
\]

Taking the product over all conjugates and applying (133),

\[
D^r
\leq
\left[
\frac{2W}{r!}
\left(\frac{N-1}{4}\right)^r
\right]^n
e^{(N-1)L}.
\]

Thus

\[
\boxed{
D^{1/n}
\leq
\frac{N-1}{4(r!)^{1/r}}
(2W)^{1/r}
\exp\left(\frac{(N-1)L}{nr}\right).
}
\tag{142}
\]

By Stirling,

\[
D^{1/n}
\leq
(1+o(1))
\frac{eN}{4r}
(2W)^{1/r}
\exp\left(\frac{NL}{nr}\right).
\]

This gains a factor of order \(4^r\) per embedding over a straightforward derivative estimate.

Nevertheless, the length condition obstructs the intended contradiction.

For comparison, Hadamard gives

\[
D^{1/n}\leq n e^{2L(1-1/n)}.
\]

To improve substantially on this through (142), we would require lengths approximately

\[
N\lesssim\frac4e nr,
\]

up to the other factors.

But when \(r\gg\log N\), Theorem 139 requires

\[
N\gg\frac{nr^2}{\log N}\gg nr.
\]

In the opposite regime \(r\ll\log N\), a high-density polynomial has the large factor

\[
W^{1/r}\longrightarrow\infty.
\]

In fact, writing \(y=N/(nr)\geq1\), Theorem 139 implies approximately

\[
\frac{\log W}{r}
\geq
\frac{4}{\pi e y}-o(1)
\]

in the growing-multiplicity, high-density regime.

The numerical ceiling supplied by (142), divided by \(n\), is therefore at least

\[
\frac e4 y\exp\left(\frac4{\pi e y}\right)-o(1).
\]

The minimum over \(y\geq1\) occurs at \(y=1\), where the value is approximately

\[
\frac e4e^{4/(\pi e)}
\approx1.085.
\]

This remains above the degree-scale Hadamard bound even as \(L\to0\).

**Consequently, the direct Chebyshev derivative estimate cannot force a contradiction even at the shortest lengths permitted by this independent multiplicity estimate.**

---

# 7. A substantially stronger obstruction using almost-sign polynomials

The preceding discussion might leave hope that more careful joint optimization of the derivatives could recover the missing factor.

We obtained a theorem addressing this possibility.

## Theorem 143 — A bounded-coefficient real relaxation

For every sufficiently high-degree Salem polynomial \(F\), every \(r\geq1\), and every

\[
N\geq (2r+1)n,
\]

there exists a real polynomial

\[
Q(z)=\sum_{j=0}^{N-1}q_jz^j
\]

such that

\[
\begin{aligned}
|q_j|&\leq1,\\
F^r&\mid Q\quad\text{in }\mathbb R[z],\\
\#\{j:|q_j|=1\}&\geq N-(r+1)n,
\end{aligned}
\]

and

\[
\boxed{
\prod_{\alpha}|Q^{[r]}(\alpha)|
\geq
D^{r+1/2}
\exp\left(
L(N-(2r+1)n)-(1+\gamma_{\mathrm E})n
\right),
}
\tag{143}
\]

where \(\gamma_{\mathrm E}\) is Euler's constant.

The polynomial can therefore have the exact lower-order Hasse cancellations, a high proportion of coefficients equal to signs, and a derivative product exceeding the arithmetic threshold in (133).

The exceptional coefficients are real numbers in \([-1,1]\).

### Proof

Let \(E\) be the real \(n\)-dimensional row space of the order-\(r\) derivative map projected onto \(\ker V_r\), splitting complex evaluations into real and imaginary parts.

Vaaler's central section theorem gives

\[
\operatorname{vol}_n(E\cap[-1,1]^N)\geq2^n.
\]

The derivative evaluation map sends this section into a symmetric convex body \(K\subset\mathbb R^n\).

By (136),

\[
\operatorname{vol}(K)
\geq
2^n2^{-(n-2)/2}
D^{r+1/2}\sqrt{\frac{T_{r+1}}{T_r}}.
\]

The power of two comes from the conversion of conjugate complex evaluations into real coordinates.

Let \(Y\) be uniform on \(K\).

Each marginal \(Y_i\) is symmetric and log-concave. The standard one-dimensional log-concave moment comparison and the entropy bound by the Laplace distribution give

\[
\mathbb E\log|Y_i|
\geq h(Y_i)-\log2-1-\gamma_{\mathrm E}.
\]

By entropy subadditivity,

\[
\sum_i h(Y_i)\geq h(Y)=\log\operatorname{vol}(K).
\]

For a complex conjugate pair,

\[
|u+iv|^2\geq2|uv|.
\]

Combining these inequalities shows that some point of \(K\) has derivative product at least

\[
D^{r+1/2}
\sqrt{\frac{T_{r+1}}{T_r}}
e^{-(1+\gamma_{\mathrm E})n}.
\]

Apply Theorem 138.

Finally, fix the derivative coordinates through order \(r\) and take a vertex of the corresponding affine section of the coefficient cube. At most \((r+1)n\) coefficient coordinates can remain strictly between \(-1\) and \(1\).

This proves the assertion. \(\square\)

## Why the discriminant lower bound now matters

Recall our earlier discussions about low-discriminant totally real fields.

If \(f\) is the trace polynomial of \(\lambda\), then

\[
D=|\operatorname{disc} F|
=
|\operatorname{disc}f|^2|f(2)f(-2)|.
\]

The trace field is totally real of degree \(n/2\).

The unconditional asymptotic Odlyzko lower bound therefore implies

\[
D^{1/n}\geq60-o(1).
\]

On the other hand,

\[
e^{2(1+\gamma_{\mathrm E})}\approx23.44.
\]

Thus for sufficiently large degrees,

\[
D^{1/2}e^{-(1+\gamma_{\mathrm E})n}>1.
\]

Consequently the real polynomial in Theorem 143 satisfies

\[
\boxed{
\prod_\alpha |Q^{[r]}(\alpha)|>D^r.
}
\]

Moreover, when \(rL\) is sufficiently small, the surplus is large enough to meet even the numerical higher-congruence threshold

\[
D^r2^{an}
\]

through the principal range \(an\log2\leq LN\).

This is a strong obstruction. It uses the actual Salem conjugates and their exact joint derivative relations.

It does **not** satisfy the required integrality of all the coefficient coordinates, or the actual \(2\)-adic congruences. That distinction remains decisive.

---

# 8. Uniform construction of short ternary multiples

The same investigation provided an improved upper bound on the lengths of ternary multiples, retaining the discriminant explicitly.

Let \(Y\) be the residue modulo \(F^r\) of a random binary polynomial of length \(N\).

An entropy argument using a uniform fundamental cell of the residue lattice gives

\[
\boxed{
H(Y)\leq
\frac{nr}{2}\log\frac{2\pi e}{3}
+\frac12\log T_r.
}
\tag{144}
\]

Here \(H(Y)\) denotes Shannon entropy in natural logarithms.

Indeed, adding an independent uniform vector in a fundamental parallelepiped converts discrete entropy into differential entropy. The covariance of the resulting random vector is bounded by the covariance of the images of the coefficient cube. The Gaussian maximum-entropy inequality then applies.

The explicit discriminant contribution cancels by (135).

Alternatively, estimating the confluent rows directly using orthogonalized polynomials on the coefficient indices gives

\[
\boxed{
H(Y)
\leq
rNL+
\frac{nr^2}{2}\log\left(\frac{N}{D^{1/n}}\right)
-
n\sum_{j=0}^{r-1}\log(4^j j!)
+O(nr).
}
\tag{145}
\]

Asymptotically this becomes

\[
H(Y)\leq
rNL+
\frac{nr^2}{2}
\left[
\log\left(\frac{N}{rD^{1/n}}\right)
+\frac32-\log4
\right]
+O(nr\log r).
\]

Whenever this upper bound is less than \(N\log2\), two distinct binary polynomials have the same residue. Their difference gives a nonzero ternary multiple of \(F^r\).

The same entropy bound combined with the previous Hamming-distance argument gives nonzero coefficient density at least

\[
1-\sqrt{\frac{2H(Y)}N}.
\]

In the near-maximal discriminant regime

\[
D^{1/n}\asymp n,
\]

and for sufficiently small \(rL\), the construction permits length

\[
\boxed{
N=O(nr^2\log(2r)).
}
\tag{146}
\]

For arbitrary discriminant the coarser uniform bound is

\[
N=O(nr^2\log(2nr)).
\]

Compare these with the lower bound

\[
N\gg\frac{nr^2}{\log N}.
\]

We have therefore localized the necessary length of repeated ternary multiples to a quadratic dependence on the multiplicity, up to logarithmic factors.

A particularly interesting consequence is that the earlier multiplicity construction, which did not provide good uniform periods, has an independent finite-polynomial counterpart on a much smaller length scale.

---

# 9. What this tells us about the unrestricted Salem gap

The investigation has changed the situation in a fairly definitive way.

| Proposed mechanism | Result |
|---|---|
| Quadratic confluent discriminant amplification | Exact cancellation in (135)–(137) |
| Small Toeplitz determinant correction | Opposite inequality for \(N\geq(2r+1)n\) |
| Exceptionally short ternary multiples | \(N\log N\gg nr^2\) |
| Direct optimized Chebyshev derivative estimate | Insufficient even at the length threshold |
| Joint Hasse constraints with bounded real coefficients | Explicit real relaxation meeting the numerical threshold |
| Uniform construction of finite ternary multiples | Length \(O(nr^2\log(2nr))\) |
| Integrality of every remaining coefficient | Still an essential arithmetic condition |

The decisive remaining object is now extremely concrete.

In Theorem 143 we found a polynomial with at most

\[
(r+1)n
\]

fractional coefficients. All the others are exactly \(\pm1\).

The polynomial lies in the correct Hasse kernel and has sufficient derivative product.

An actual integer polynomial must satisfy an additional condition. Its cofactor vector must lie in the exact lattice

\[
\mathbb Z[X]_{<N-nr}.
\]

Writing

\[
Q=F^rB,
\]

the problem becomes one about the lattice of integral \(B\) satisfying

\[
\boxed{
\|F^rB\|_{\mathrm{coeff},\infty}\leq1.
}
\]

The associated quadratic form is

\[
\boxed{
\mathcal Q_r(B)=
\int_{\mathbb T}
|F(z)|^{2r}|B(z)|^2\,dm(z).
}
\tag{147}
\]

Its Gram matrix is exactly the Toeplitz matrix appearing in Theorem 135.

What we have learned is that its determinant does not supply the desired contradiction. The distribution of its successive minima and the arithmetic structure of its shortest vectors could still do so.

In particular, I would investigate whether a high-density short vector in this lattice forces a factor of \(B\) shared by **all** short vectors, with the factor arising from a specific arithmetic obstruction rather than from the determinant.

The earlier exact-gcd result guarantees that no such common factor persists at unrestricted length. It says considerably less about the shortest relevant length range.

That creates a genuine distinction between short multiples and arbitrary multiples which we have not exhausted.

---

**My assessment:** the quadratic discriminant route does not close the unrestricted Salem gap. The exact cancellation explains why. The most useful gains from this round are the confluent determinant identity, the independent quadratic length obstruction, and the bounded-coefficient real relaxation.

I would continue with the arithmetic of short Toeplitz-lattice vectors and simultaneous short cofactors, concentrating on the range

\[
\frac{nr^2}{\log N}\lesssim N
\lesssim nr^2\log(2nr).
\]

That is where the remaining integrality question is concentrated.

These are research derivations. In particular, Theorems 139 and 143 and the uniform entropy estimates should receive an independent detailed audit before being treated as publication-ready results. The cloud workspace remains unavailable, so I have not been able to save or computationally verify the write-up in the repository.

---

## 529 · User

Continue with the multi-agent approach. Let us try to exploit the arithmetic of short Toeplitz-lattice vectors and see whether all sufficiently short cofactors must share a common factor, towards closing the unrestricted Salem gap.

---

## 530 · Assistant

I’ll split the work between proving a common-factor theorem, constructing short multiples that evade it, and checking whether the length ranges overlap. The key test is whether a forced factor persists at lengths where we can guarantee a nonzero ternary multiple.

---

## 531 · Assistant

The agents found a way to bound the combined Mahler measure of every forced noncyclotomic cofactor, even when the degree is unknown. A separate resultant test forces cyclotomic factors in some cases. I’ll check where these conclusions apply to high-density multiples and where they leave a gap.

---

## 532 · Assistant

We have finally obtained a **positive common-factor theorem for short ternary multiples**. This is the first result in this direction that forces additional noncyclotomic factors throughout a length range where we can independently guarantee the existence of high-density multiples.

We also obtained a complementary theorem bounding the total Mahler measure of all the forced factors, and a discriminant-sensitive version of Dobrowolski's bound.

The combination gives a reasonably precise picture of what happens to the short vectors of the Toeplitz lattice as their allowed length increases.

It does not yet prove the unrestricted Salem gap, but I think this is progress worth pursuing.

# 1. The main result — unavoidable noncyclotomic cofactors

Let \(F\) be a Salem polynomial of degree \(n\), with Salem number \(\lambda\). Write

\[
L=\log\lambda,\qquad H=\log n,
\qquad D=|\operatorname{disc}F|.
\]

As previously, let \(F_p\) denote the minimal polynomial of \(\lambda^p\).

Define

\[
\mathcal T_r(N)=
\left\{
Q\in\mathbb Z[X]:
\deg Q<N,\quad
\|Q\|_{\mathrm{coeff},\infty}\leq1,\quad
F^r\mid Q
\right\}.
\]

Whenever this set contains a nonzero polynomial, define the common cofactor

\[
\mathcal C_r(N)=
\gcd_{0\ne Q\in\mathcal T_r(N)}
\frac{Q}{F^r}.
\]

Our question is whether \(\mathcal C_r(N)\) must be nonconstant for sufficiently short multiples.

The answer is **yes**, in a significant asymptotic range.

## Theorem 148 — Forced Salem power factors

Suppose along a hypothetical sequence of Salem numbers that

\[
\boxed{L(\log n)^2\longrightarrow0.}
\]

Put

\[
U=\frac1{LH^2},
\qquad
r=\left\lceil\frac{4H}{\log U}\right\rceil,
\qquad
N=\left\lceil C_0nr^2H\right\rceil,
\]

where \(C_0\) is a sufficiently large fixed constant.

Then:

1. There exist nonzero ternary multiples of \(F^r\) of length at most \(N\).
2. Their nonzero coefficient density can be made arbitrarily close to one by choosing \(C_0\) sufficiently large.
3. For some constant \(c>0\) depending only on \(C_0\), **every such multiple** satisfies

\[
\boxed{
F^r
\prod_{\substack{p\ \mathrm{prime}\\
cU(\log U)^2/2\leq p\leq cU(\log U)^2}}
F_p^2
\mid Q.
}
\tag{148}
\]

In particular,

\[
\boxed{
\deg\mathcal C_r(N)\gg nU\log U.
}
\tag{149}
\]

These are genuine additional Salem factors.

They are distinct from \(F\), pairwise distinct, and occur with multiplicity at least two.

The hypothesis includes the hypothetical regime

\[
L\asymp
\left(\frac{\log\log n}{\log n}\right)^3
\]

where classical Dobrowolski estimates are expected to encounter their greatest difficulty.

---

# 2. Proof of the common-factor theorem

The proof brings together the arithmetic of the Toeplitz lattice and the Frobenius congruences.

## Step 1. Existence of short high-density vectors

Consider binary polynomials

\[
A(X)=\sum_{j=0}^{N-1}a_jX^j,
\qquad a_j\in\{0,1\}.
\]

Let \(Y\) denote the random residue of such a polynomial modulo \(F^r\), with independent uniform digits.

The confluent entropy estimate established in the previous investigation gives

\[
H(Y)
\leq
rNL+
\frac{nr^2}{2}\log\left(\frac{N}{D^{1/n}}\right)
-
n\sum_{j=0}^{r-1}\log(4^j j!)
+O(nr).
\tag{150}
\]

The coarser estimate suffices here:

\[
H(Y)\leq rNL+O(nr^2\log N).
\]

Voutier's bound ensures that \(U\) grows at most polynomially in \(H\), so

\[
\log N=(1+o(1))H.
\]

Furthermore,

\[
rL=O\left(\frac1{HU\log U}\right)=o(1).
\]

Consequently,

\[
\frac{H(Y)}N\leq O(C_0^{-1})+o(1).
\]

For \(C_0\) sufficiently large, two distinct binary polynomials have the same residue modulo \(F^r\).

Their difference is a ternary multiple \(Q\).

The Hamming-concentration argument previously established gives a choice satisfying

\[
\frac{\#\{j:q_j\ne0\}}N
\geq
1-\sqrt{\frac{2H(Y)}N}.
\]

Thus high-density multiples exist at precisely the scale under consideration.

This step is important. We are about to prove a common-factor restriction on a family known to be nonempty.

## Step 2. Frobenius divisibility at a powered conjugate

For every prime \(p\),

\[
F(\lambda^p)\equiv F(\lambda)^p\equiv0
\pmod{p\mathcal O_K},
\]

where \(K=\mathbb Q(\lambda)\).

Therefore, if

\[
Q=F^rB,
\]

then for every \(0\leq j<r\),

\[
\boxed{
Q^{[j]}(\lambda^p)
\in p^{r-j}\mathcal O_K.
}
\tag{151}
\]

This uses the product rule for Hasse derivatives. At least \(r-j\) undifferentiated copies of \(F\) remain in each term.

Whenever the derivative does not vanish,

\[
\left|N_{K/\mathbb Q}
\bigl(Q^{[j]}(\lambda^p)\bigr)\right|
\geq p^{n(r-j)}.
\]

But the Salem signature and the ternary coefficient bound give

\[
\left|N_{K/\mathbb Q}
\bigl(Q^{[j]}(\lambda^p)\bigr)\right|
\leq
N^{n(j+1)}e^{pNL}.
\]

We conclude that

\[
\boxed{
(r-j)\log p>
(j+1)\log N+\frac{pNL}{n}
\quad\Longrightarrow\quad
Q^{[j]}(\lambda^p)=0.
}
\tag{152}
\]

## Step 3. Force the same additional factors for every vector

Take

\[
p\asymp cU(\log U)^2.
\]

Uniformly throughout the stated prime interval,

\[
r\log p=(4+o(1))H.
\]

On the other hand,

\[
\begin{aligned}
\frac{pNL}{n}
&\leq (C_0+o(1))pr^2HL\\
&\leq (16cC_0+o(1))H.
\end{aligned}
\]

Choose \(c\) sufficiently small that

\[
\frac{pNL}{n}\leq H.
\]

For both \(j=0\) and \(j=1\), we have

\[
(r-j)\log p
>
(j+1)\log N+\frac{pNL}{n}.
\]

Consequently,

\[
Q(\lambda^p)=Q'(\lambda^p)=0.
\]

Hence

\[
F_p^2\mid Q.
\]

All arguments used here are independent of the particular ternary multiple \(Q\).

Finally, the prime number theorem gives

\[
\#\{p\text{ in the interval}\}\gg U\log U.
\]

Every \(F_p\) has degree \(n\), which proves (148) and (149). \(\square\)

---

# 3. What this means at the Dobrowolski scale

Put

\[
h=\log\log n.
\]

Suppose, for illustration, that

\[
L\asymp\frac{h^3}{H^3}.
\]

Then our parameters satisfy

\[
U\asymp\frac{H}{h^3},
\qquad
r\asymp\frac Hh,
\qquad
N\asymp\frac{nH^3}{h^2}.
\]

We obtain the following orders of magnitude.

| Quantity | Asymptotic order |
|---|---:|
| Original multiplicity \(r\) | \(H/h\) |
| Length guaranteeing dense multiples | \(nH^3/h^2\) |
| Size of forced primes | \(H/h\) |
| Number of forced Salem factors | \(H/h^2\) |
| Degree of forced additional cofactor | \(nH/h^2\) |
| Logarithmic Mahler measure of forced additional cofactor | \(1/H\) |

In particular,

\[
\log M(\mathcal C_r(N))
\gg \frac1{\log n}.
\]

Yet

\[
\log M(F^r)
=rL
\asymp\frac{h^2}{H^2}.
\]

Therefore

\[
\boxed{
\frac{\log M(\mathcal C_r(N))}
{\log M(F^r)}
\gg\frac{H}{h^2}\longrightarrow\infty.
}
\tag{153}
\]

This is an interesting amplification phenomenon.

The original multiplicity constraint forces short ternary multiples to contain additional noncyclotomic factors whose combined logarithmic Mahler measure is asymptotically much larger than that of the prescribed factor.

The question is whether we can iterate this effect.

---

# 4. A complementary upper bound on all common cofactors

The second independent investigation produced an entropy theorem that applies to the entire common divisor, including factors that we have not identified.

This is particularly useful because it does not depend on knowing their degrees or signatures.

## Theorem 154 — Common-divisor entropy inequality

Let \(G\) be a monic integral polynomial dividing every prescribed binary collision, and let \(P\) denote the actual gcd of all nonzero ternary polynomials of degree less than \(N\) divisible by \(G\).

Define

\[
h_P=\log M(P),
\qquad
\eta_N(G)=\frac{H(Y_G)}N,
\]

where \(Y_G\) is the residue of a uniformly random binary polynomial modulo \(G\).

Then

\[
\boxed{
\eta_N(G)
\geq
\psi(1-e^{-2h_P}),
}
\tag{154}
\]

where

\[
\psi(t)=
\frac12\left[
(1+\sqrt t)\log(1+\sqrt t)
+(1-\sqrt t)\log(1-\sqrt t)
\right].
\]

In particular, when \(\eta_N(G)\to0\),

\[
\boxed{
\log M(P)
\leq
\eta_N(G)+O(\eta_N(G)^2).
}
\tag{155}
\]

A refinement of the proof improves the quadratic error to a cubic error.

### Proof

Two binary polynomials of length \(N\) have the same residue modulo \(G\) if and only if their difference is a ternary multiple of \(G\).

By the definition of \(P\), this is equivalent to their having the same residue modulo \(P\).

Thus the binary residue partitions for \(G\) and \(P\) coincide exactly.

Consider the contracting linear map \(A\) whose eigenvalues are the reciprocals of the exterior roots of \(P\), including Jordan multiplicities, represented in real coordinates.

Choose a cyclic vector \(v\).

Let

\[
X_N=\sum_{j=0}^{N-1}\xi_jA^jv,
\]

where the \(\xi_j\) are independent uniform signs.

Since the common divisor is reciprocal, up to sign, \(X_N\) is determined by the binary residue modulo \(P\).

Define the infinite controllability matrix

\[
C=\sum_{j\geq0}A^jvv^{\mathsf T}(A^{\mathsf T})^j.
\]

This converges and is positive definite.

Moreover,

\[
C-vv^{\mathsf T}=ACA^{\mathsf T}.
\]

The matrix determinant lemma gives

\[
1-v^{\mathsf T}C^{-1}v
=(\det A)^2=e^{-2h_P}.
\]

Hence

\[
v^{\mathsf T}C^{-1}v=1-e^{-2h_P}.
\]

The optimal linear predictor of \(\xi_0\) from \(X_N\) therefore has squared correlation at least \(1-e^{-2h_P}\).

Let

\[
m=\mathbb E(\xi_0\mid X_N).
\]

Then

\[
\mathbb E m^2\geq1-e^{-2h_P}.
\]

The binary mutual information is

\[
I(\xi_0;X_N)=\mathbb E\psi(m^2).
\]

The function \(\psi\) is increasing and convex, so

\[
I(\xi_0;X_N)\geq\psi(1-e^{-2h_P}).
\]

Apply the chain rule, conditioning successively on the preceding digits. The remaining digit sums are shorter versions of the same construction, for which the same lower bound holds.

Thus

\[
H(Y_G)\geq H(X_N)
\geq N\psi(1-e^{-2h_P}).
\]

This proves (154). \(\square\)

### The cubic improvement

The other agent found a useful refinement using a variational form of mutual information.

Put

\[
\ell=1-e^{-2h_P},
\qquad
Z=v^{\mathsf T}C^{-1}X_\infty.
\]

Writing

\[
Z=\sum_j c_j\xi_j,
\]

we have

\[
\sum_jc_j^2=\ell,
\qquad
|c_j|\leq\ell.
\]

Consequently,

\[
\mathbb EZ^4
=
3\ell^2-2\sum_jc_j^4
\geq3\ell^2-2\ell^3,
\]

and

\[
\mathbb EZ^6\leq15\ell^3.
\]

Using

\[
I(\xi_0;X_\infty)
\geq\mathbb E[\xi_0Z-\log\cosh Z]
\]

and the Taylor bound for \(\log\cosh\), this gives

\[
I(\xi_0;X_\infty)
\geq\frac{\ell}{2}+\frac{\ell^2}{4}-O(\ell^3)
=h_P-O(h_P^3).
\]

Data processing gives the corresponding finite-length inequality.

Therefore

\[
\boxed{
h_P\leq\eta_N(G)+O(\eta_N(G)^3).
}
\tag{156}
\]

This is a particularly useful estimate because the leading constant is one.

---

# 5. The common factors must eventually disappear

Apply (156) to \(G=F^r\).

Using the Toeplitz entropy upper bound, we obtain

\[
\eta_N(F^r)
\leq
rL+
O\left(\frac{nr^2\log N}{N}\right).
\]

Whenever the right-hand side is sufficiently small,

\[
\boxed{
\log M(\mathcal C_r(N))
\ll
(rL)^3+
\frac{nr^2\log N}{N}.
}
\tag{157}
\]

This is a uniform bound on the **combined** Mahler measure of all additional common factors.

It is much stronger than a bound on any single possible factor.

Now Voutier's theorem implies that every additional noncyclotomic irreducible factor of degree at most \(N\) has logarithmic Mahler measure at least

\[
c\left(\frac{\log\log N}{\log N}\right)^3
\]

for an absolute \(c>0\).

Consequently, if

\[
\boxed{
(rL)^3+
\frac{nr^2\log N}{N}
=o\left(
\left(\frac{\log\log N}{\log N}\right)^3
\right),
}
\tag{158}
\]

then \(\mathcal C_r(N)\) is cyclotomic.

This gives a rigorous mechanism by which the noncyclotomic common factors disappear as we increase the allowed length.

## Comparison at the Dobrowolski scale

Continue to take

\[
L\asymp\frac{h^3}{H^3},
\qquad
r\asymp\frac Hh.
\]

Theorem 148 forces additional Salem factors at length

\[
N_{\rm short}\asymp\frac{nH^3}{h^2}.
\]

On the other hand, (158) eliminates every additional noncyclotomic common factor once

\[
N_{\rm long}\gg
\frac{nH^6}{h^5},
\]

where the implicit multiplier may be taken sufficiently large using explicit constants.

Thus the same Toeplitz lattice displays two genuinely different regimes.

| Allowed length | Common noncyclotomic cofactor |
|---|---|
| \(C_0nH^3/h^2\) | Necessarily contains many squared Salem power factors |
| Intermediate lengths | Transition not yet understood |
| Sufficiently large multiple of \(nH^6/h^5\) | No additional noncyclotomic factor |

The common-factor theorem is therefore a real arithmetic phenomenon involving short vectors. It cannot persist indefinitely.

For high-density subfamilies, an additional observation is useful. If all sufficiently long dense witnesses share a factor, then whenever there is room to append an arbitrary shorter witness on disjoint coefficient support while retaining the density threshold, subtracting the original dense witness forces that factor to divide the shorter witness too. This transfers the exclusion result to dense families with a fixed amount of length slack.

---

# 6. Can we bootstrap the forced factors?

The natural next step is to use the factors already established in (148) to force further divisibility.

This leads to an arithmetic system of inequalities.

For a ternary polynomial \(Q\), define

\[
t_a=\operatorname{ord}_{F_a}Q,
\qquad
D_a=|\operatorname{disc}F_a|.
\]

At the first nonvanishing Hasse derivative at \(\lambda^a\),

\[
Q^{[t_a]}(\lambda^a)
=
F_a'(\lambda^a)^{t_a}
\prod_{b\ne a}F_b(\lambda^a)^{t_b}
B(\lambda^a),
\]

where \(B\) collects the remaining factors.

Taking norms gives

\[
\boxed{
(t_a+1)\log N+\frac{aNL}{n}
\geq
\frac{t_a}{n}\log D_a
+
\sum_{b\ne a}
\frac{t_b}{n}
\log|\operatorname{Res}(F_a,F_b)|.
}
\tag{159}
\]

In particular, the Frobenius terms imply

\[
(t_a+1)\log N+\frac{aNL}{n}
\geq
\frac{t_a}{n}\log D_a+
\sum_{p,j\geq1}t_{ap^j}\log p
+
\sum_{\substack{p^j\mid a\\ j\geq1}}
t_{a/p^j}\log p.
\]

These inequalities hold simultaneously at every power.

The problem can therefore be formulated as finding the smallest nonnegative integer multiplicity profile satisfying (159), subject to \(t_1\geq r\).

The arithmetic closure process must also obey

\[
n\sum_a t_a\leq N
\]

and, from the fractional-Laplacian multiplicity estimate obtained in the previous investigation,

\[
\boxed{
(n-2)\sum_a t_a^2
\leq
N\left(\log N-2L\sum_a at_a\right)
+O\left(n\sum_a t_a\right).
}
\tag{160}
\]

These are stronger than simply counting the degrees of the forced factors.

Unfortunately, using the presently available lower bounds on the cross-resultants, I have not been able to make the closure process violate (160).

The feedback is significant but remains too small at the critical scale.

---

# 7. A further gain — a discriminant-sensitive Dobrowolski inequality

The common-factor investigation also led us back to the original discriminant question in a useful way.

Define the discriminant deficit

\[
\mathcal A=
\max\left(
10,\,
\log n-\frac1n\log D
\right).
\]

One agent derived the following inequality by retaining the discriminants throughout the confluent Vandermonde argument.

## Theorem 161

For Salem polynomials,

\[
\boxed{
L\gg
\left(\frac{\log\mathcal A}{\mathcal A}\right)^3.
}
\tag{161}
\]

More precisely, as \(\mathcal A\to\infty\), the indicated choice of parameters gives

\[
L\geq
(2-o(1))
\left(\frac{\log\mathcal A}{\mathcal A}\right)^3.
\tag{162}
\]

I have not checked whether this discriminant-sensitive formulation already occurs in the literature.

### Proof

Take the polynomial

\[
F^r\prod_{p\leq x}F_p,
\]

and write \(s=\pi(x)\).

Its confluent Vandermonde determinant has size \(n(r+s)\).

The field orders satisfy

\[
\mathbb Z[\lambda^p]\subseteq\mathbb Z[\lambda]
\]

and have equal rank. Hence

\[
D_p\geq D.
\]

Combining these discriminants with Frobenius divisibility in the determinant lower bound, and using Hadamard for the upper bound, yields

\[
r\vartheta(x)
\leq
\frac{r^2+s}{2}
\left(\mathcal A+\log(r+s)\right)
+
(r+s)\left(r+\sum_{p\leq x}p\right)L,
\]

where

\[
\vartheta(x)=\sum_{p\leq x}\log p.
\]

Choose

\[
x=\frac{\mathcal A^2}{\log\mathcal A},
\qquad
r=\left\lceil\sqrt{2s}\right\rceil.
\]

The prime number theorem gives

\[
s\sim\frac{\mathcal A^2}
{2(\log\mathcal A)^2},
\qquad
r\sim\frac{\mathcal A}{\log\mathcal A}.
\]

After division by \(s\), the left side is asymptotic to \(2\mathcal A\), while the first term on the right is asymptotic to \(3\mathcal A/2\).

The coefficient of \(L\) is asymptotic to

\[
\frac{\mathcal A^4}{4(\log\mathcal A)^3}.
\]

Rearranging gives (162).

For bounded \(\mathcal A\), one instead chooses sufficiently large fixed parameters to obtain a positive absolute lower bound. \(\square\)

## Why this matters

This gives an actual asymptotic improvement over the usual degree-based bound whenever

\[
\log n-\frac{\log D}{n}=o(\log n).
\]

For example:

| Hypothesis on the polynomial root discriminant | Resulting lower bound for \(L\) |
|---|---|
| \(D^{1/n}\geq cn\) | Absolute positive constant |
| \(D^{1/n}\geq n/(\log n)^C\) | \(\gg(\log\log\log n/\log\log n)^3\) |
| \(D^{1/n}\geq n\exp(-\sqrt{\log n})\) | \(\gg(\log\log n)^3/(\log n)^{3/2}\) |
| \(D^{1/n}\geq n^\delta\), fixed \(\delta<1\) | Classical asymptotic order |

Conversely, every hypothetical sequence tending to one must satisfy

\[
\boxed{
D^{1/n}
\leq
n\exp\left(
-cL^{-1/3}\log(1/L)
\right)
}
\tag{163}
\]

for some absolute \(c>0\).

In particular,

\[
\frac{D^{1/n}}n\longrightarrow0.
\]

This is directly relevant to both of the original aims of the repository.

---

# 8. Where I think we should go next

The strongest new result is the combination of (148) and (157):

\[
\underbrace{
L\sum_{p\in\mathcal P}2p
}_{\text{forced cofactor mass}}
\leq
\log M(\mathcal C_r(N))
\ll
\underbrace{
(rL)^3+\frac{nr^2\log N}{N}
}_{\text{entropy allowance}}.
\]

For an unrestricted improvement, we need to narrow the gap between the two sides.

The most promising opportunity I see is **to recover the finite-length entropy contribution from the lower bound**, rather than bounding the entropy below only by the asymptotic Mahler measure.

The finite controllability matrix is

\[
C_N=\sum_{j=0}^{N-1}A^jvv^{\mathsf T}(A^{\mathsf T})^j.
\]

Unlike the infinite matrix used in Theorem 154, the finite matrix retains the information about all the neutral modes and their derivative multiplicities.

Its determinant increments are connected to the same Toeplitz determinants that occur in the entropy upper bound.

If those finite-length contributions could be matched on the two sides, the offending term

\[
\frac{nr^2\log N}{N}
\]

might cancel substantially. That would leave much less room for the forced additional Salem factors.

At the Dobrowolski scale, the difference is dramatic:

\[
\log M(\mathcal C_r(N))\gg\frac1H
\]

from the common-factor theorem, whereas

\[
(rL)^3\asymp\frac{h^6}{H^6}.
\]

A sufficiently accurate entropy comparison would make these incompatible.

Of course, Theorem 148 itself shows that a universal cancellation of the finite-length contribution is impossible in the hypothetical small-\(L\) regime unless that regime is already empty. Establishing such cancellation requires an independent argument, presumably exploiting the arithmetic of the full saturated Toeplitz lattice.

---

## Assessment

We have not proved the unrestricted Salem gap.

However, we now have a concrete answer to the question about short cofactors:

- **Short high-density ternary multiples can be forced to share many additional Salem factors**, with explicit multiplicities.
- The total Mahler measure of the additional common factors admits an entropy upper bound.
- Sufficiently long multiples cannot continue sharing those noncyclotomic factors.
- The discriminant-sensitive determinant argument improves Dobrowolski asymptotically in the large-polynomial-discriminant regime.

I would concentrate the next multi-agent attack on the finite-length entropy comparison and the arithmetic closure inequalities (159)–(160). They are the two directions that could potentially turn the common-factor theorem into a contradiction.

These are research derivations rather than publication-certified results. The entropy refinement, the asymptotic constant in (162), and the uniformity of the preceding Toeplitz estimates deserve independent checking. The cloud workspace remains inaccessible, so the results have not been committed to the repository.

---

## 533 · User

Continue with the multi-agent approach. Let us try to exploit the finite-length entropy comparison and the arithmetic closure inequalities (159)–(160) to turn the common-factor theorem into a contradiction and close the unrestricted Salem gap.

---

## 534 · Assistant

I’ll split the attack between the finite entropy calculation, the multiplicity inequalities, and an independent search for a counterexample to the proposed cancellation. I’ll check whether the estimates contradict each other at the same length and multiplicity.

---

## 535 · Assistant

We have found a fairly decisive answer concerning the proposed finite-length entropy comparison.

**The arithmetic closure inequalities (159)–(160) cannot, by themselves, produce the anticipated contradiction in the short-multiple regime.** There is an exact determinant identity that prevents the forced factors from accumulating sufficiently quickly.

The encouraging part is that we can now prove this for the actual Salem conjugates and actual resultants, without resorting to artificial configurations of points on the circle.

The multi-agent investigation also identified a separate obstruction to the proposed entropy cancellation and a stronger way to bound the total Mahler measure of the surviving cofactors.

I will explain these results and where they leave the unrestricted problem.

# 1. The central result — arithmetic closure has a determinant bound

Recall the notation

\[
L=\log\lambda,\qquad n=\deg F,
\]

and let \(F_a\) denote the minimal polynomial of \(\lambda^a\).

For a finitely supported nonnegative integral multiplicity profile \(\mathbf t=(t_a)\), write

\[
P_{\mathbf t}(X)=\prod_a F_a(X)^{t_a}.
\]

Define

\[
q=\sum_a t_a,\qquad
S=\sum_a t_a^2,\qquad
b=\sum_a at_a.
\]

Thus

\[
\deg P_{\mathbf t}=nq,\qquad
\log M(P_{\mathbf t})=Lb.
\]

For each \(a\), put

\[
d_a=\frac1n\log|\operatorname{disc}F_a|,
\]

and for distinct \(a,b\), put

\[
w_{ab}=\frac1n
\log|\operatorname{Res}(F_a,F_b)|.
\]

Our previous arithmetic closure inequality was

\[
(t_a+1)\log N+\frac{aNL}{n}
\geq
t_ad_a+\sum_{b\ne a}w_{ab}t_b.
\tag{159}
\]

Whenever this inequality fails, every ternary polynomial of length \(N\) divisible by \(P_{\mathbf t}\) must contain another copy of \(F_a\).

We had hoped that repeatedly performing these forced additions would eventually contradict the degree bound or the quadratic multiplicity inequality.

There is an exact obstruction.

## Theorem 164 — Determinant bound for arithmetic closure

Put \(m=N/n\) and define

\[
\boxed{
\Phi_N(\mathbf t)=
\frac12\sum_a(\log N-d_a)t_a^2
+
mL\sum_a at_a
-
\sum_{a<b}w_{ab}t_at_b.
}
\tag{164}
\]

Then the following statements hold.

**First**, whenever \(q\leq m\),

\[
\boxed{
\Phi_N(\mathbf t)
\geq
\frac S2\log\frac mq
+
(m-q)Lb.
}
\tag{165}
\]

In particular, \(\Phi_N(\mathbf t)\geq0\).

**Second**, every forced multiplicity increment arising from (159) decreases this quantity by at least

\[
\boxed{\frac12\log N.}
\tag{166}
\]

These statements hold with the actual discriminants and resultants. We need no estimates for the distribution of primes or conjectural assumptions about Salem numbers.

### Proof of the first assertion

Consider the square confluent Vandermonde matrix consisting of Hasse evaluations at the roots of \(P_{\mathbf t}\), with columns corresponding to

\[
1,X,\ldots,X^{nq-1}.
\]

Its determinant has absolute value

\[
\prod_a
|\operatorname{disc}F_a|^{t_a^2/2}
\prod_{a<b}
|\operatorname{Res}(F_a,F_b)|^{t_at_b}.
\]

At a root \(\alpha\) of \(F_a\), the order-\(j\) Hasse row has Euclidean norm at most

\[
(nq)^{j+1/2}
\max(1,|\alpha|)^{nq}.
\]

Since \(F_a\) has exactly one exterior conjugate, of modulus \(\lambda^a\), Hadamard gives

\[
\frac12\sum_a d_at_a^2
+
\sum_{a<b}w_{ab}t_at_b
\leq
\frac12S\log(nq)+qLb.
\]

Subtract this from

\[
\frac12S\log N+mLb.
\]

The result is precisely (165). \(\square\)

### Proof of the second assertion

If \(\mathbf e_a\) increments the multiplicity at \(a\), then

\[
\begin{aligned}
\Phi_N(\mathbf t+\mathbf e_a)-\Phi_N(\mathbf t)
={}&
\left(t_a+\frac12\right)(\log N-d_a)\\
&+maL-\sum_{b\ne a}w_{ab}t_b.
\end{aligned}
\]

The forcing condition is

\[
t_ad_a+\sum_{b\ne a}w_{ab}t_b
>
(t_a+1)\log N+maL.
\]

Substitution gives

\[
\Phi_N(\mathbf t+\mathbf e_a)-\Phi_N(\mathbf t)
<
-\frac12(\log N+d_a).
\]

Since \(d_a\geq0\), this proves (166). \(\square\)

---

# 2. Why this prevents the proposed contradiction

Suppose we start with

\[
P_{\mathbf t_0}=F^r.
\]

Then

\[
\Phi_N(\mathbf t_0)=
\frac{r^2}{2}\left(\log N-\frac{\log D}{n}\right)
+mLr.
\]

This is closely related to our finite-length entropy upper bound.

In the regime where the short ternary multiples are guaranteed to exist,

\[
N=C_0nr^2\log N,
\qquad rL\ll1,
\]

we have

\[
\frac{\Phi_N(\mathbf t_0)}m
\leq
\frac1{2C_0}+rL.
\]

In particular,

\[
\Phi_N(\mathbf t_0)=O(m).
\]

Every arithmetic closure step costs at least \(\frac12\log N\). Therefore the number of additional factors that can be forced is bounded by

\[
\boxed{
q-r\leq
\frac{2\Phi_N(\mathbf t_0)}{\log N}.
}
\tag{167}
\]

For the stated regime, this gives

\[
q=O\left(\frac m{\log N}\right).
\]

The closure process cannot approach the degree limit \(q=m\).

More importantly, applying (165),

\[
\frac S2\log\frac mq
\leq
\Phi_N(\mathbf t_0).
\]

As \(m/q\gg\log N\), we obtain

\[
\boxed{
S=O\left(\frac{m}{\log\log N}\right).
}
\tag{168}
\]

The intended quadratic multiplicity contradiction was

\[
(n-2)S
\leq
N\bigl(\log N-2Lb\bigr)+O(nq).
\tag{160}
\]

But the same determinant argument gives

\[
Lb\leq
\frac{\Phi_N(\mathbf t_0)}{m-q}=O(1).
\]

Consequently,

\[
(n-2)S
=
O\left(\frac N{\log\log N}\right),
\]

whereas the right-hand side of (160) is asymptotic to \(N\log N\).

There is an enormous amount of slack.

### Consequence

Even if we knew every cross-resultant exactly, applying (159) repeatedly would be insufficient to contradict (160) in this regime.

This is stronger than observing that our estimates for the resultants were too weak. The obstruction comes from the compatibility of the actual determinant with the forcing inequalities.

# 3. The second obstruction — finite-length entropy cannot cancel as proposed

The other half of our strategy was to recover the finite-length corrections in the entropy lower bound.

There is a useful exact formula here.

Let \(G\) be a monic polynomial of degree \(d\), and define

\[
T_G(N)=
\det T_{N-d}(|G|^2),
\]

with the convention \(T_G(d)=1\).

Write

\[
B_G(N)=\frac12\log T_G(N).
\]

Let \(V_G(N)\) denote the confluent evaluation matrix for the roots of \(G\), with all prescribed derivative orders.

The orthogonal projection onto its row space has a diagonal entry corresponding to the first coefficient. Denote it by \(\ell_G(N)\).

The matrix determinant lemma gives

\[
\boxed{
1-\ell_G(N)=
\frac{T_G(N-1)}{T_G(N)}.
}
\tag{169}
\]

Here we use the fact that the product of the root moduli is one, as holds for our Salem products.

Thus the determinant increment equals

\[
\boxed{
B_G(N)-B_G(N-1)
=-\frac12\log(1-\ell_G(N)).
}
\tag{170}
\]

This is precisely the finite analogue of the entropy argument based on the infinite controllability matrix.

## The binary information obstruction

For a uniform binary digit, the maximum information contribution is \(\log2\).

However, the determinant increment

\[
-\frac12\log(1-\ell_G(N))
\]

can be arbitrarily large.

Therefore no per-digit entropy estimate can simply identify these two quantities.

The optimistic determinant-based lower estimate would be

\[
\sum_{j=1}^{N}
\min\left\{
\log2,\,
B_G(j)-B_G(j-1)
\right\},
\]

with the first \(d\) independent digits treated separately.

The true linear-prediction lower bound is weaker still.

The question is how much information is lost by this truncation.

An agent derived an explicit lower bound on that loss for genuine Salem polynomials.

---

# 4. A new discriminant identity measuring the lost entropy

## Theorem 171 — Power-stride determinant inequality

For every positive integer \(a\),

\[
\boxed{
T_{F^r}(anr)
\geq
a^{nr(r-1)}
\left(
\frac{|\operatorname{disc}F_a|}
{|\operatorname{disc}F|}
\right)^{r^2}.
}
\tag{171}
\]

Since

\[
\mathbb Z[\lambda^a]\subseteq\mathbb Z[\lambda],
\]

we have

\[
|\operatorname{disc}F_a|\geq|\operatorname{disc}F|.
\]

Consequently,

\[
\boxed{
\log T_{F^r}(anr)
\geq nr(r-1)\log a.
}
\tag{172}
\]

### Proof

Consider the confluent Vandermonde matrix of length \(anr\).

In the Cauchy–Binet expansion of its Gram determinant, keep only the minor corresponding to the columns

\[
0,a,2a,\ldots,(nr-1)a.
\]

These columns are equivalent to evaluating polynomials in \(X^a\) at the conjugates of \(\lambda\).

The Hasse chain rule gives a triangular transformation on the derivative coordinates. Its determinant contributes

\[
\prod_{F(\alpha)=0}
\prod_{j=0}^{r-1}(a\alpha^{a-1})^j.
\]

Its absolute value is

\[
a^{nr(r-1)/2},
\]

since the product of the moduli of the conjugates is one.

The remaining determinant is the confluent Vandermonde determinant at the roots of \(F_a\), whose absolute value is

\[
|\operatorname{disc}F_a|^{r^2/2}.
\]

Squaring this minor and dividing by the original discriminant contribution proves (171). \(\square\)

## 5. The unavoidable loss is larger than the expected gain

Take \(a=r\).

Then

\[
B_{F^r}(nr^2)
\geq
\frac12nr(r-1)\log r.
\]

But the entropy of \(nr^2\) binary digits is at most

\[
nr^2\log2.
\]

Thus any procedure that recovers the determinant contribution one binary digit at a time necessarily loses at least

\[
\boxed{
\frac12nr(r-1)\log r-nr^2\log2.
}
\tag{173}
\]

For growing \(r\), this is of order

\[
nr^2\log r.
\]

Recall the parameters used in the common-factor theorem:

\[
H=\log n,\qquad h=\log\log n,
\]

\[
L\asymp\frac{h^3}{H^3},
\qquad
r\asymp\frac Hh,
\qquad
N\asymp nr^2H.
\]

The forced additional Salem factors contributed

\[
\log M(\mathcal C_r(N))\gg\frac1H.
\]

Their total entropy-scale contribution is therefore of order at least

\[
N\frac1H\asymp nr^2.
\]

The unavoidable loss in (173) is on the larger scale

\[
nr^2\log r.
\]

This defeats the specific cancellation we were hoping for.

It does not prove that the actual binary entropy has such a loss at every subsequent stage. It proves that the finite-leverage method, even with optimistically improved information estimates, cannot recover the proposed determinant contribution without further input.

---

# 6. The forced factors actually reduce the finite entropy ceiling

There is another structural phenomenon which is particularly important.

Let \(G\) and \(J\) be coprime monic polynomials and assume

\[
\deg(GJ)\leq N.
\]

Stacking their confluent evaluation matrices and applying the determinant inequality for positive semidefinite block matrices gives

\[
\boxed{
T_{GJ}(N)
\leq
\frac{T_G(N)T_J(N)}
{|\operatorname{Res}(G,J)|^2}.
}
\tag{174}
\]

Equivalently,

\[
B_{GJ}(N)-B_G(N)
\leq
B_J(N)-\log|\operatorname{Res}(G,J)|.
\]

Now take

\[
G=F^r,\qquad J=F_p.
\]

Frobenius gives

\[
|\operatorname{Res}(G,F_p)|\geq p^{nr}.
\]

Hadamard gives

\[
B_{F_p}(N)
\leq
pNL+\frac n2\log N-\frac12\log D_p.
\]

Therefore

\[
\boxed{
B_{F^rF_p}(N)-B_{F^r}(N)
\leq
pNL+\frac n2\log N
-\frac12\log D_p
-nr\log p.
}
\tag{175}
\]

Recall that our exact common-factor condition was

\[
r\log p>\log N+\frac{pNL}{n}.
\]

Substituting it into (175) gives

\[
\boxed{
B_{F^rF_p}(N)-B_{F^r}(N)
<
-\frac n2\log N-\frac12\log D_p.
}
\tag{176}
\]

This is the opposite of the behavior we originally wanted.

The forced factor increases the asymptotic Mahler measure, but it decreases the finite-length determinant ceiling.

The explanation is arithmetic. Conditional on the residue modulo \(F^r\), the possible residues modulo \(F_p\) lie in one coset of an ideal whose index is

\[
|\operatorname{Res}(F^r,F_p)|.
\]

The same large resultant that forces the extra divisibility also reduces the number of independent states available for the extra factor.

Consequently, a lower entropy comparison that simply adds the new expanding entropy without accounting for this index cannot be correct.

---

# 7. A further improvement — bounding the total common cofactor without the cubic loss

There is also a positive development from a separate agent.

Recall the earlier estimate

\[
\log M(\mathcal C_r(N))
\ll
(rL)^3+\frac{nr^2\log N}{N}.
\]

The cubic error was a serious issue when \(rL\) was not tending rapidly to zero.

We developed a different argument, using disjoint positions in binary words, that can remove this error.

## Proposed theorem 177

Suppose \(rL<10^{-3}\). For sufficiently large \(N\), the common divisor of the ternary multiples of \(F^r\) satisfies

\[
\boxed{
\log M(\mathcal C_r(N))
\ll
\frac{nr^2\log N\log\log N}{N}.
}
\tag{177}
\]

The simpler deterministic version of the argument gives \(\log^2N\) in place of \(\log N\log\log N\).

This is a research proof requiring further verification. The principal new observation is as follows.

### Disjoint binary supports

Partition the coefficient positions into three residue classes modulo three.

Suppose two binary polynomials \(A_1,A_2\) are supported in one collection of positions and \(B_1,B_2\) are supported in a disjoint collection.

Then

\[
A_1-B_1-A_2+B_2
\]

is ternary.

Consequently,

\[
A_1-B_1\equiv A_2-B_2\pmod{F^r}
\]

implies

\[
A_1-B_1\equiv A_2-B_2
\pmod{F^r\mathcal C_r(N)}.
\]

The small-filter interpolation argument from the multiplicity theorem lets us approximate the expanding coordinates on one collection of positions using the other collection.

The residual neutral derivative coordinates require only

\[
\exp(O(nr^2\log N))
\]

possible arithmetic boxes.

Thus one can transfer binary representations between disjoint supports at that multiplicative counting cost.

### Enlarging the coefficient alphabet

By successively applying the disjoint-support transfer to the binary operations

\[
x\longmapsto 2x+b,
\]

where \(b\) is a binary word, one can encode a larger coefficient alphabet at a cost logarithmic in its size.

On the other side, a sufficiently large alphabet realizes the complete expanding volume associated with the common divisor. A Blaschke-product filter gives this realization, with random dithering reducing the necessary alphabet size.

Comparing the upper and lower cardinalities gives (177).

The important point is that the expanding contribution of the original factor \(F^r\) cancels without requiring the small-entropy Taylor expansion of the earlier argument.

## Consequence

If this estimate is confirmed with the indicated uniformity, Voutier's bound excludes all additional noncyclotomic factors once

\[
\boxed{
N\gg nr^2
\frac{\log^4(nr)}{(\log\log(nr))^2}.
}
\tag{178}
\]

Unlike the earlier exclusion argument, this does not need an additional hypothesis that \((rL)^3\) is negligible compared with the Voutier lower bound.

It strengthens our understanding of the disappearance of the common factors as the permitted length increases.

It still does not make the forced-factor and exclusion ranges overlap.

---

# 8. What has been ruled out?

We can now distinguish several different mechanisms.

| Mechanism | Conclusion |
|---|---|
| Iterate (159) using the known Frobenius lower bounds | Insufficient |
| Iterate (159) using the **actual** resultants | Still subject to the determinant bound (164)–(168) |
| Use the quadratic multiplicity inequality (160) to contradict the closure | Too much slack |
| Recover finite-length determinant entropy using per-digit linear prediction | Unavoidable loss \(\gg nr^2\log r\) |
| Count additional expanding coordinates independently | Misses the resultant-index correction |
| Bound the entire common cofactor using larger coefficient alphabets | Promising quantitative improvement, but no gap yet |

This is a stronger negative conclusion than the one we reached previously about the quadratic discriminant factor.

We now understand that three apparently different phenomena are linked:

- divisibility by an additional Salem power;
- a large cross-resultant;
- a reduction in the finite-length state volume.

Each is a manifestation of the same arithmetic index.

Counting that index as a gain in the first calculation and omitting it from the second calculation creates the illusion that a contradiction is available.

# 9. Where I would redirect the investigation

I would now move away from improving the determinant and entropy constants.

The missing object is the **actual distribution of integer points inside the relevant coefficient sections**.

For a polynomial \(G\), write

\[
\Lambda_G(N)=
\{Q\in\mathbb Z[X]_{<N}:G\mid Q\}.
\]

We know that for certain powered Salem factors \(F_p\),

\[
\Lambda_{F^r}(N)\cap[-1,1]^N
=
\Lambda_{F^rF_p}(N)\cap[-1,1]^N.
\]

The question is why this equality should eventually fail.

A possible approach is to study the quotient

\[
\Lambda_{F^r}(N)/
\Lambda_{F^rF_p}(N)
\]

with the quotient norm inherited from the coefficient cube.

The arithmetic information one needs is the existence of an element outside the smaller lattice with **ambient coefficient norm exactly one**.

The determinant inequalities estimate the entire section volume. They cannot distinguish adequately between this precise integer threshold and coefficient norms slightly larger than one.

The following alternative problem seems substantially more promising to me.

> Given a Salem polynomial \(F\), can one construct a ternary multiple of \(F^r\) of length \(O(nr^2\operatorname{polylog}r)\) that avoids a specified power factor \(F_p\), using the fact that the expanding embeddings of \(F\) and \(F_p\) are related by an exact power map?

At the Dobrowolski scale, such a result with an appropriate length bound and choice of \(p\) would directly clash with the arithmetic common-factor theorem.

The relevant new ingredient would be a quantitative integer interpolation or rounding theorem exploiting the particular pair

\[
(\lambda,\lambda^p),
\]

rather than independent estimates for the two polynomial lattices.

---

**The unrestricted Salem gap remains open.** The most substantial result of this round is the exact determinant obstruction (164)–(168), accompanied by the finite-length entropy obstruction (171)–(176). They establish that the specific closure-and-cancellation argument cannot deliver the desired contradiction through its present inequalities.

I would continue with the constructive short-multiple problem, particularly the minimum coefficient norm required to separate \(F^r\) from \(F^rF_p\). That directly targets the arithmetic distinction left unresolved by the preceding methods.

The cloud workspace remains inaccessible. These derivations have not been committed to the repository, and the proposed larger-alphabet argument in Section 7 still needs a complete independent audit.

---

## 536 · User

Continue with the multi-agent approach. Let us try to construct short ternary multiples of F^r avoiding F_p by exploiting the exact power relation between λ and λ^p, and see whether we can close the unrestricted Salem gap.

---

## 537 · Assistant

I’ll split the attack between constructing a multiple, testing what the power relation forces, and checking whether the required length is compatible with the resultant bound. The workspace is unavailable, so I’ll work from the formulas in the conversation.

---

## 538 · Assistant

The first decimation calculation gives genuine divisibility for each residue class of coefficients. Its gain is offset by the drop in multiplicity from \(r\) to \(\lfloor r/p\rfloor\). I’ll check whether combining the classes recovers what that calculation loses.

---

## 539 · Assistant

I found a way to turn the average-case estimate into a test for every ternary multiple. The key is to count how tightly the conjugates of \(\lambda^p\) can cluster, then bound the geometric mean of the polynomial’s values there. I’m checking the constants and how far this moves the obstruction.

---

## 540 · Assistant

There’s a stronger obstruction than the entropy estimate suggested. Jensen’s formula on a disk tangent to the unit circle bounds the total contribution of all forced positive roots by an absolute constant. Combined with the conjugate count, this rules out every nonzero ternary multiple in part of the target range, even before asking it to avoid \(F_p\).

---

