# Noninterlacing Codex chat: messages 579–609

[Archive index](README.md)

## 579 · Assistant

We pursued four directions in parallel. The main outcome is a stronger understanding of the obstruction in (289), together with a counterexample to an approach based on partial integrality.

**Reciprocity, one interior zero, and even exact integrality of the first and last \(\asymp\sqrt{n\log n}\) coefficients do not suffice to establish (289).** Full integrality must enter substantially deeper into the argument.

There is also a new restriction on where the Fourier energy of a hypothetical counterexample can occur.

We have not obtained an asymptotic improvement to Dobrowolski. I think the results below indicate where the next serious attack should be directed.

# 1. The setting

Retain the notation
\[
H=\log n,\qquad h=\log H,\qquad L=\log\lambda.
\]

Suppose that along a sequence of Salem numbers,
\[
L\le C\left(\frac hH\right)^3.
\tag{291}
\]

Write
\[
F(z)=(1-\lambda z)(1-\lambda^{-1}z)
\prod_{i=1}^{n-2}(1-u_i z),
\qquad |u_i|=1,
\]
and
\[
S_j=\sum_i u_i^j,\qquad
W_j=S_j+2e^{-jL}.
\]

Put
\[
\|A\|_r^2=\sum_{j\ge1}\frac{r^j}{j}|A_j|^2,
\qquad r=e^{-2/n}.
\]

Our approximation target was
\[
\mathfrak D_n(S)=
\inf_{\substack{R_j=\sum_q b_qc_q(j)\\
\sum_q\varphi(q)|b_q|\le n\sqrt h}}
\frac1n\|S-R\|_r^2.
\]

We wanted to prove
\[
\mathfrak D_n(S)=o(H).
\]

The first question was whether this approximation problem is genuinely easier than bounding the original energy.

# 2. First result — cyclotomic approximation has negligible leading-order benefit

The small-prime smoothing argument from our previous investigation can be extended beyond the bounded-conductor profiles appearing in the semidefinite program.

### Theorem 9

Under (291), allowing arbitrary conductors and real signed coefficients,
\[
\boxed{
\mathfrak D_n(S)
=
\frac1n\|S\|_r^2+o(H).
}
\tag{292}
\]

Thus a signed cyclotomic approximation of the permitted total variation cannot remove a positive proportion of the leading energy.

The important extension is that no bound on
\[
\sum_q\varphi(q)b_q^2
\]
needs to be assumed.

## Proof

It is enough to consider profiles satisfying
\[
\|S-R\|_r^2\le\|S\|_r^2,
\]
since the zero profile is admissible.

The discriminant estimate gives
\[
\|R\|_r^2\ll nH.
\]

Write
\[
R=R_+-R_-,
\qquad
G=R_++R_-,
\]
where \(R_\pm\) are the contributions from the positive and negative coefficients, with disjoint conductor supports.

For distinct conductors, the resultant inequality gives
\[
\langle c_q,c_m\rangle_r
\le\frac{\varphi(q)\varphi(m)}n.
\]

Consequently,
\[
\langle R_+,R_-\rangle_r\ll nh,
\]
and therefore
\[
\|G\|_r^2
=\|R\|_r^2+4\langle R_+,R_-\rangle_r
\ll nH.
\tag{293}
\]

We can now use positivity of \(G\) as a measure.

Let
\[
K_N(t)=\frac1N\sum_{j\in\mathbb Z}
e^{-|j|/N}e^{ijt}.
\]

For \(N\ge n/2\), the local Poisson energy satisfies
\[
\langle G,G\rangle_{K_N}\ll nH,
\]
by pointwise comparison of normalized Poisson kernels.

For \(N=n/(2P)\), where \(P=\sqrt H\), the same conclusion follows from (293) and the zeroth coefficient contribution
\[
\frac{\|G\|_{\mathrm{TV}}^2}{N}
\ll nh\sqrt H=o(nH).
\]

Indeed, for the nonzero frequencies one uses
\[
\frac{e^{-j/N}}N\ll \frac{e^{-2j/n}}j.
\]

For the primes dividing the conductors, there is an additional useful inequality. Put
\[
G_p=\sum_s|b_{ps}|\omega_s.
\]

Every primitive \(s\)-th root has at least \(p-1\) primitive \(ps\)-th roots above it. For each difference of two image points and every inverse branch, at least \(p-2\) pairs survive the restriction to primitive roots.

The exact Poisson identity
\[
\sum_{k=0}^{p-1}K_N(t+2\pi k/p)
=K_{N/p}(pt)
\]
therefore gives
\[
\boxed{
\langle G_p,G_p\rangle_{K_{N/p}}
\le\frac1{p-2}\langle G,G\rangle_{K_N}.
}
\tag{294}
\]

This replaces the squared-multiplicity assumption from the earlier proof.

The second prime average, over primes \(p\asymp\sqrt H\), now gives the same coarse-to-fine smoothing estimate:
\[
|\langle W,R\rangle_r-\langle W,R\rangle_{r_f}|
\ll_C nH^{3/4}h^{3/2},
\]
where
\[
r_f=e^{-1/(nH^4)}.
\]

For the fine-scale estimate, positivity and a dyadic decomposition give
\[
\|G\|_{r_f}^2\ll nHh.
\]

We may discard conductors \(q>n^{20}\) here at negligible cost, using
\[
|c_q(j)|\le (q,j)\le j,
\qquad
\varphi(q)\ge\sqrt{q/2}.
\]

The original prime average over \(p\asymp H^2/h\), applied separately to \(R_+\) and \(R_-\), then gives
\[
|\langle W,R\rangle_{r_f}|
\ll_C nh^{3/2}+o(nH).
\]

Combining the two estimates shows
\[
|\langle S,R\rangle_r|=o(nH).
\]

Finally,
\[
\|S-R\|_r^2
=
\|S\|_r^2+\|R\|_r^2
-2\langle S,R\rangle_r
\ge \|S\|_r^2-o(nH).
\]

This proves (292). ∎

### Interpretation

The cyclotomic approximation route now has a very clear requirement. To establish (289), we must exploit arithmetic information that can actually force the original energy down. Better approximations by themselves cannot circumvent the obstruction.

# 3. Second result — a restriction on the location of the energy

Another agent investigated the interaction between the Euler expansion and the Ramanujan transform.

The resulting estimate constrains how much of the energy can arise from the initial Newton sums.

### Theorem 10

For every fixed \(0<\alpha<1/4\), under (291),
\[
\boxed{
\sum_{j\le n^\alpha}
\frac{e^{-2j/n}|S_j|^2}{j}
\le
\left(\frac23+\frac{4\alpha}{3}+o(1)\right)
\|S\|_r^2+o(nH).
}
\tag{295}
\]

In particular, taking \(\alpha=1/10\), at least approximately one fifth of the required leading energy must occur above \(n^{1/10}\).

This uses the Euler product of the Ramanujan transform.

## Main calculation

For \(Q=\lfloor\sqrt n/8\rfloor\), define
\[
K_{jk}=
\sum_{q\le Q}
\frac{c_q(j)c_q(k)}{\sqrt{jk}\,\varphi(q)}.
\]

Consider the Dirichlet series
\[
\mathcal K_{jk}(s)
=
\sum_{q\ge1}
\frac{c_q(j)c_q(k)}
{\sqrt{jk}\,\varphi(q)q^s}.
\]

Its Euler product has the form
\[
\mathcal K_{jk}(s)=\zeta(1+s)B_{jk}(s).
\]

The remarkable identities are
\[
B_{jk}(0)=\mathbf1_{j=k}
\]
and
\[
B'_{jk}(0)=0
\]
for distinct \(j,k\) unless their ratio, in one direction, is a prime power.

For \(k=jp^a\), direct local computation gives
\[
B'_{j,jp^a}(0)
=
\left(1-p^{-v_p(j)-1}\right)
\frac{\log p}{p^{a/2}}.
\tag{296}
\]

On the diagonal,
\[
B'_{jj}(0)=-\log j+O(\log\log(3j)).
\]

Truncating the Euler product and applying a weighted Schur estimate with weights \(j^{-1/2}\) gives, on indices \(j\le D=n^\alpha\),
\[
\boxed{
\lambda_{\min}(K)
\ge
\log Q-2\log D-O(\log\log n)-o(1).
}
\tag{297}
\]

The truncation error is controlled for \(\alpha<1/4\). The relevant off-diagonal row estimate is based on
\[
\sum_{p^a\mid j}\log p=\log j
\]
and
\[
\sum_{p^a\le D/j}\frac{\log p}{p^a}
\le\log(D/j)+O(1).
\]

The corresponding upper bound for the full smoothed Ramanujan Gram operator is
\[
H+\log Q+O(h).
\]

By our preceding simultaneous cyclotomic correlation argument, the projection of the true Salem sequence onto these low-conductor Ramanujan vectors has squared norm \(o(nH)\).

Comparing the lower bound (297) on the initial coordinate block with the full Gram upper bound gives (295).

The significance of this computation is that the prime-power interaction (296) occurs directly in the spectral analysis of the Euler transform. It is the same arithmetic structure as that appearing in the Frobenius resultants, obtained here from an independent calculation.

## Combining both localization estimates

Our earlier upper-frequency localization gave
\[
\sum_{j\le n/h^{1/4}}\frac{S_j^2}{j}
\gg_C nH.
\]

Together with (295), the picture now involves constraints at both ends of the frequency spectrum.

We still need sharper estimates to force an outright contradiction. The present results allow the energy to be spread across a broad intermediate range.

# 4. Third result — a counterexample to partial-integrality arguments

This is arguably the most instructive outcome for deciding what to try next.

The question was whether the following properties might already imply (289):

- reciprocity;
- a single zero in the open unit disk;
- every remaining nonreal root on the unit circle;
- substantial initial integrality;
- a large discriminant.

They do not.

### Proposition — reciprocal countermodel

There exist real monic reciprocal polynomials \(F_n\) of even degree \(n\), with

- exactly one root inside the open unit disk;
- exactly one root outside the closed unit disk, at
  \[
  \lambda_n=\exp\left((h/H)^3\right);
  \]
- all remaining roots simple and unimodular;
- integer coefficients through degree \(\lfloor c\sqrt{nH}\rfloor\) from both ends;

such that
\[
\boxed{
\mathfrak D_n(S)\gg H.
}
\tag{298}
\]

The construction does not produce integral Salem polynomials.

## Construction

Let
\[
M=\lfloor n^{3/5}\rfloor,
\qquad
\mathcal P=\{p\text{ prime}:M<p\le2M\}.
\]

Choose balanced signs \(\sigma_p\in\{-1,1\}\), omitting one prime if necessary.

Prescribe Fourier moments on this prime interval by
\[
S_p=\sigma_p A,\qquad
A=c_1\sqrt n\,H.
\]

There are
\[
|\mathcal P|\asymp M/H
\]
such frequencies.

Their energy contribution alone is
\[
\frac1n\sum_{p\in\mathcal P}\frac{|S_p|^2}{p}
\asymp H.
\]

Meanwhile, at indices \(j\le m=c\sqrt{nH}\), recursively choose the Newton sums in their permitted Dold residue classes, rounding the real contribution \(2\cosh(jL)\) using unbiased randomized rounding.

The resulting errors \(u_j\) satisfy
\[
|u_j|\le j
\]
and have conditional mean zero.

Consider the angular density
\[
w(t)=1+
\frac2{n-2}
\left(
\sum_{j\le m}u_j\cos(jt)
+\sum_{p\in\mathcal P}\sigma_p A\cos(pt)
\right).
\]

Martingale concentration for the initial block and concentration for the balanced signs on the prime interval show that signs and rounding choices exist for which
\[
\|w-1\|_\infty=o(1).
\]

In particular, the density is positive.

We can replace this density by \(n-2\) symmetrically placed unit roots using midpoint quantiles. The inverse distribution map has first derivative \(O(1)\) and second derivative \(O(M)\). Consequently, the error at the low frequencies is
\[
O\left(\frac{j^2+jM}{n}\right)=o(1)
\]
uniformly for \(j\le m\).

The moment error here is for the unnormalized sum: the midpoint quadrature error for the normalized integral is multiplied by \(n-2\).

A continuous adjustment of the prescribed low moments, followed by Brouwer's fixed-point theorem, makes the initial Newton sums exactly equal to their required integral values.

The high prime moments still satisfy
\[
S_p=\sigma_p A+o(A).
\]

Adding the real pair \(\lambda_n,\lambda_n^{-1}\) gives a reciprocal polynomial. The initial Dold conditions give integrality of the first \(m\) coefficients, and reciprocity gives integrality of the last \(m\).

## Why no permitted cyclotomic correction works

For a Ramanujan profile
\[
R_j=\sum_qb_qc_q(j),
\]
we have the exact identity
\[
c_q(p)-c_q(1)
=
\begin{cases}
p\mu(q/p),&p\mid q,\\
0,&p\nmid q.
\end{cases}
\]

Consequently,
\[
\sum_{p\in\mathcal P}|R_p-R_1|
\le
\sum_q|b_q|
\sum_{\substack{p\in\mathcal P\\p\mid q}}p.
\]

For all sufficiently large \(M\),
\[
\sum_{\substack{p\in\mathcal P\\p\mid q}}p
\le3\varphi(q).
\]

Indeed, if \(q\) contains \(k\) distinct primes from the interval, their contribution to \(\varphi(q)\) is at least \((M-1)^k\), whereas their sum is at most \(2Mk\).

It follows that
\[
\sum_{p\in\mathcal P}|R_p-R_1|
\le3n\sqrt h.
\]

The prescribed moments require
\[
\sum_{p\in\mathcal P}\sigma_p S_p
\asymp A|\mathcal P|
\asymp M\sqrt n.
\]

Since \(M=n^{3/5}\),
\[
M\sqrt n\gg n\sqrt h.
\]

The signs are balanced, so the common value \(R_1\) cannot help.

Finally, Cauchy–Schwarz gives
\[
\sum_{p\in\mathcal P}\frac{|S_p-R_p|^2}{p}
\ge
\frac{\left|\sum_p\sigma_p(S_p-R_p)\right|^2}
{\sum_p p}
\gg nH.
\]

This proves (298).

### What the countermodel establishes

| Property | Countermodel |
|---|---|
| Reciprocal | Yes |
| One interior zero | Yes |
| Exterior root at the Dobrowolski scale | Yes |
| All other roots unimodular | Yes |
| Integral initial and terminal coefficient blocks of length \(c\sqrt{nH}\) | Yes |
| Small signed-cyclotomic approximation error | No |
| Full integrality | No |

The agents also investigated a strengthened construction retaining a discriminant of size \(n^{(1-o(1))n}\) up to a prescribed small constant loss in the exponent. That strengthening requires a more detailed analytic quadrature argument, so I would keep it separate from the counterexample proved above.

# 5. What reciprocity actually gives us

Let us now isolate the information discarded by the countermodel.

Write
\[
F(z)=\sum_{j=0}^n a_jz^j,
\qquad
a_0=a_n=1,
\qquad
a_j=a_{n-j}.
\]

The Euler expansion is
\[
F(z)=\prod_{d\ge1}(1-z^d)^{b_d}.
\]

Newton's identities imply
\[
ja_j=-\sum_{k=1}^jT_ka_{j-k}.
\]

Taking \(n=2d\), reciprocity gives the exact reverse equations
\[
\boxed{
(n-j)a_j
=
-\sum_{k=1}^{n-j}
T_k a_{|n-j-k|_{\mathrm{rec}}},
}
\tag{299}
\]
where the reciprocal index denotes reflection into the first half of the coefficient vector.

More transparently, introduce
\[
A(z)=\sum_{j=0}^{d-1}a_jz^j.
\]

Then
\[
\boxed{
F(z)=A(z)+a_dz^d+z^{2d}A(1/z).
}
\tag{300}
\]

The single-interior-zero property gives
\[
A(e^{-L})+a_de^{-dL}+e^{-2dL}A(e^L)=0.
\tag{301}
\]

The available coefficient bound
\[
\max_j|a_j|\le\exp(O(\sqrt n H))
\]
and Voutier's lower bound imply
\[
dL\gg\sqrt n H.
\]

Consequently,
\[
\boxed{
|A(e^{-L})|
\le
\exp\left(-dL+O(\sqrt n H)\right).
}
\tag{302}
\]

This is an exponentially accurate arithmetic constraint on an integral polynomial of half the original degree.

The earlier nonmonic-factor investigation encountered closely related approximations. The distinctive additional information here is that \(A\) is the complete initial half of the Salem polynomial, and it has an exact reciprocal completion with all but two roots unimodular.

# 6. A sharper formulation using the logarithmic derivative

Define
\[
B(z)=\frac{1-z^2}{F(z)}.
\]

Its Taylor coefficients are integers. Since \(F\) is reciprocal, it satisfies
\[
\boxed{
B(1/z)=-z^{n-2}B(z).
}
\tag{303}
\]

The single pole in the open unit disk is at \(p=e^{-L}\).

Remove that pole by defining
\[
G(z)=
\frac{(1-\lambda z)(1-z^2)}{F(z)}.
\]

Then \(G\) is analytic and zero-free inside the unit disk, and
\[
G(z)=
\frac{1-z^2}
{(1-\lambda^{-1}z)\prod_i(1-u_i z)}.
\]

If
\[
B(z)=\sum_{j\ge0}v_jz^j,
\qquad v_j\in\mathbb Z,
\]
we obtain
\[
G(z)=1+\sum_{j\ge1}(v_j-\lambda v_{j-1})z^j.
\tag{304}
\]

Thus the analytic function carrying the unit-root information has coefficients belonging to the very special set
\[
\mathbb Z+\lambda\mathbb Z
\]
with consecutive coefficient dependence.

Taking logarithms,
\[
\log G(z)=
\sum_{j\ge1}
\frac{S_j+\lambda^{-j}-2\mathbf1_{2\mid j}}{j}z^j.
\]

Consequently, its radial Dirichlet integral satisfies
\[
\frac1\pi
\int_{|z|<e^{-1/n}}
\left|\frac{G'(z)}{G(z)}\right|^2\,dA(z)
=
\sum_{j\ge1}
\frac{e^{-2j/n}}j
\left|S_j+\lambda^{-j}-2\mathbf1_{2\mid j}\right|^2.
\]

In particular,
\[
\boxed{
E_n=
\frac1{\pi n}
\int_{|z|<e^{-1/n}}
\left|\frac{G'(z)}{G(z)}\right|^2\,dA(z)
+o(H).
}
\tag{305}
\]

This gives a different analytic formulation of the problem.

We need to show that a zero-free rational function \(G\), whose coefficients arise from the integral recurrence (304) and whose denominator is constrained by (303), cannot have logarithmic Dirichlet energy of order \(n\log n\) when \(\lambda\) approaches one at the Dobrowolski scale.

# 7. My assessment of the next attack

I would now prioritize the analytic formulation (303)–(305).

It retains three pieces of information simultaneously:

- the integrality of the entire reciprocal Taylor series;
- the exact reciprocal functional equation;
- the unique interior pole and its removal.

The earlier counterexample demonstrates that approximate versions involving only initial coefficients are insufficient.

The specific next objective would be a quantitative rigidity theorem of the following form.

> Let \(B\) be a rational function with integral Taylor coefficients, satisfying
> \[
> B(1/z)=-z^{n-2}B(z),
> \]
> having exactly one simple interior pole at \(1/\lambda\), with all remaining poles except its reciprocal on the unit circle, and numerator \(1-z^2\). Put \(G=(1-\lambda z)B\).
>
> Can one establish
> \[
> \int_{|z|<e^{-1/n}}
> |(\log G)'(z)|^2\,dA(z)
> =o(n\log n)
> \]
> using the arithmetic recurrence of the Taylor coefficients?

The formulation itself remains equivalent to the energy target in the relevant class. Its advantage is that it permits tools from rational approximation, Hankel determinants, integer power series and analytic prediction theory that have not yet been exhausted in this particular combination.

## Current status

| Result | Status |
|---|---|
| Arbitrary-conductor signed cyclotomic approximation | Leading energy obstruction retained |
| Prime-power structure of the Ramanujan transform | Derived |
| Restriction on low-frequency energy concentration | Derived |
| Counterexample to partial integrality plus reciprocity | Constructed analytically |
| Exact reciprocal half-polynomial approximation | Established |
| Logarithmic Dirichlet formulation | Established |
| \(E_n=o(\log n)\) | Open |
| Asymptotic improvement to Dobrowolski | Open |

**I do not think another round of optimizing the signed cyclotomic approximations is justified.** The new countermodel and the strengthened energy comparison both point toward exploiting the arithmetic of the complete coefficient sequence.

The workspace remains unavailable. These results have been developed analytically with the agents, without numerical testing or repository updates. The prime-power Gram estimates in particular warrant an independent audit before being treated as publication-ready.

---

## 580 · User

Continue with the multi-agent approach. Let us attack (303)–(305) and exploit the integrality of the entire Taylor series and the reciprocal functional equation to prove E_n = o(log n) and improve Dobrowolski asymptotically.

---

## 581 · Assistant

I’ll split the attack between the integer Taylor recurrence, Hankel determinants, and the reciprocal boundary identity. I’ll also check what extra information the infinite series gives beyond integrality of the denominator.

---

## 582 · Assistant

The strongest result so far concerns the inverse derivatives. At the hypothetical Dobrowolski scale, their total mass must grow at least as a power of the degree, even after removing a large set of the worst terms. I’m checking the trimming argument and a separate identity that expresses the energy through integer determinants of the Taylor coefficients.

---

## 583 · Assistant

The multi-agent investigation produced two substantial results.

1. **A hypothetical Salem sequence at the Dobrowolski scale must have polynomially growing inverse-derivative mass**, even after removing a large number of exceptional conjugates. Our previous lower bound was logarithmic in \(1/L\).
2. **The logarithmic Dirichlet energy admits a characterization in terms of explicit integer determinants of the Taylor coefficients of \(1/F\)**, with the exponential growth caused by the exterior root removed.

The second result gives us a new arithmetic formulation of the problem. The first provides a stronger connection to the earlier codifferent approach.

We have not proved \(E_n=o(\log n)\). I will distinguish what is established from the remaining conjectural step.

# 1. The setup

Let \(F\) be a Salem polynomial of degree \(n=2d\), with Salem root \(\lambda=e^L\).

Write
\[
H=\log n,\qquad h=\log H.
\]

Let \(f\) be its trace polynomial, with roots
\[
-2<\rho_1<\cdots<\rho_{d-1}<2<R,
\qquad R=\lambda+\lambda^{-1}.
\]

Put
\[
F(z)=(1-\lambda z)(1-\lambda^{-1}z)U(z),
\]
where \(U\) has all its roots on the unit circle.

We have the integral Taylor series
\[
B(z)=\frac{1-z^2}{F(z)}
=\sum_{j\ge0}v_jz^j,\qquad v_j\in\mathbb Z,
\]
with
\[
B(1/z)=-z^{n-2}B(z).
\]

After removing the interior pole,
\[
G(z)=(1-\lambda z)B(z)
=\frac{1-z^2}{(1-\lambda^{-1}z)U(z)}
\]
is analytic and zero-free inside the unit disk.

Set
\[
r=e^{-1/n}.
\]

The energy under investigation is
\[
\mathcal D_r(\log G)
=
\frac1\pi\int_{|z|<r}
\left|\frac{G'(z)}{G(z)}\right|^2\,dA(z).
\]

By the previous calculation,
\[
\boxed{
\mathcal D_r(\log G)=nE_n+o(nH).
}
\tag{306}
\]

We want to exclude
\[
L\le C(h/H)^3
\tag{307}
\]
for every fixed \(C\).

Under this assumption, our previous Frobenius argument gives
\[
E_n\gg_C H.
\]

# 2. First advance — an entropy inequality for the reciprocal Taylor series

Define
\[
M_G=
\min_{\substack{P\in\mathbb Z[z]\setminus\{0\}\\
\deg P<n}}
\|P(rz)G(rz)\|_{L^2(\mathbb T)}.
\]

This is an arithmetic minimum associated with a positive-definite Toeplitz quadratic form.

### Theorem 11

For bounded Salem numbers and sufficiently large \(n\),
\[
\boxed{
E_n-\frac12\log\log n-O(1)
\le \log M_G
\le \frac12E_n+\frac12\log n+O(1).
}
\tag{308}
\]

The lower bound holds uniformly for every nonzero integral multiplier of degree below \(n\).

## Proof of the lower bound

Let \(u_1,\ldots,u_{n-2}\) denote the unit conjugates and introduce their Poisson-smoothed probability density
\[
\rho(t)=\frac1{n-2}\sum_{a=1}^{n-2}
P_r(t-\arg u_a).
\]

The Fourier energy bound gives
\[
\int_{\mathbb T}\rho(t)^2\,dm(t)\ll H.
\]

Consequently its relative entropy satisfies
\[
\int\rho\log\rho\,dm
\le \log H+O(1).
\tag{309}
\]

There is an exact energy identity
\[
-\sum_{a=1}^{n-2}\log|U(r^2u_a)|
=
\sum_{j\ge1}\frac{r^{2j}|S_j|^2}{j}.
\]

The Poisson formula therefore gives
\[
\int\rho(t)\log|G(re^{it})|\,dm(t)
\ge E_n-O(1).
\tag{310}
\]

The endpoint factors \(1-z^2\) are controlled using \(F(1),F(-1)\ne0\), and the factor \(1-\lambda^{-1}z\) contributes a bounded error.

Now take a nonzero integral \(P\) of degree \(k<n\).

Since \(F\) is irreducible,
\[
|\operatorname{Res}(F,P)|\ge1.
\]

Applying the Poisson formula to the factors of \(P\) gives
\[
\int\rho\log|P(rz)|\,dm
\ge
-\frac{kL+2\log\|P\|_\infty}{n-2}
-O(k/n).
\tag{311}
\]

The height term can be absorbed using
\[
\|P\|_\infty
\le e\sqrt n\,\|P(rz)G(rz)\|_2
\sup_{|z|=r}|G(z)^{-1}|,
\]
and
\[
\log\sup_{|z|=r}|G(z)^{-1}|=O(n).
\]

Finally, the entropy inequality gives
\[
\int\rho\log|PG|\,dm
\le
\log\|PG\|_2+
\frac12\int\rho\log\rho\,dm.
\]

Combining these estimates yields the lower bound in (308).

## Proof of the upper bound

Consider the lattice generated by
\[
G(rz),\quad rzG(rz),\quad\ldots,\quad
r^{n-1}z^{n-1}G(rz).
\]

Its Gram determinant is a weighted Toeplitz determinant.

The strong Szegő upper estimate gives
\[
\log\det T_n(|G_r|^2)
\le
\mathcal D_r(\log G),
\]
because \(G(0)=1\).

The discrepancy between \(\mathcal D_r(\log G)\) and \(nE_n\) is \(O(\sqrt n H)\) under our original energy bound.

Minkowski's theorem then gives
\[
\log M_G
\le \frac12 H+\frac12E_n+O(1).
\]

This proves (308). ∎

## Consequence for Taylor coefficients

Taking \(P=1\), we obtain
\[
\boxed{
\sum_{j\ge0}
e^{-2j/n}|v_j-\lambda v_{j-1}|^2
\ge
\frac{\exp(2E_n)}{O(\log n)},
}
\tag{312}
\]
where \(v_{-1}=0\).

Thus, under (307), there exists \(c_C>0\) such that
\[
\sum_{j\ge0}
e^{-2j/n}|v_j-\lambda v_{j-1}|^2
\ge n^{c_C}.
\]

The integer sequence \(v_j\) cannot approximate its geometric recurrence too accurately.

More generally, this conclusion survives multiplication by **every** nonzero integral polynomial of degree less than \(n\).

That uniformity is important.

---

# 3. Second advance — polynomial growth of the inverse different

Recall our earlier quantity
\[
T_I(f)=
\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

We previously proved bounds of order
\[
T_I(f)\gg \log(1/L)
\]
for suitable sizes of the exceptional set \(I\).

The new entropy argument gives a much stronger result.

### Theorem 12 — polynomial lower bound with trimming

Suppose (307) holds. There exist positive constants \(c_C,\delta_C\) such that, for every exceptional set
\[
|I|\le c_C\sqrt{\frac{n\log n}{\log\log n}},
\]
we have
\[
\boxed{
T_I(f)\ge n^{\delta_C}.
}
\tag{313}
\]

In particular,
\[
\boxed{
\sum_{i<d}\frac1{|f'(\rho_i)|}
\ge n^{\delta_C}.
}
\tag{314}
\]

This is considerably stronger than the previous logarithmic obstruction.

The argument has several components.

## 3.1. The untrimmed case

Set
\[
W(z)=\frac{1-z^2}{U(z)}.
\]

The exact residue formula at \(u=e^{i\theta_i}\) gives
\[
|\operatorname{Res}_u W|
=
\frac{|R-\rho_i|}{|f'(\rho_i)|}
\le\frac5{|f'(\rho_i)|}.
\]

Thus \(W\) is a Cauchy transform with total residue mass bounded by a constant times \(T_\varnothing(f)\).

At radius \(r=e^{-1/n}\), this gives the elementary estimate
\[
\int_{\mathbb T}|W(rz)|\,dm
\ll
H\,T_\varnothing(f).
\]

Applying the entropy inequality with the density \(\rho\) from Section 2 yields
\[
E_n\le
\log(2+T_\varnothing(f))+O(h).
\tag{315}
\]

It follows immediately that whenever \(E_n\gg_C H\),
\[
T_\varnothing(f)\ge n^{\delta_C}.
\]

The untrimmed result already provides a useful new criterion:

\[
\boxed{
T_\varnothing(f)=n^{o(1)}
\quad\Longrightarrow\quad
E_n=o(H).
}
\tag{316}
\]

A subpolynomial upper bound for the inverse-derivative mass would therefore improve Dobrowolski asymptotically.

## 3.2. Removing exceptional poles

Let \(s=|I|\). For each of the \(2s\) exceptional unit roots, construct a Fejér–Riesz polynomial \(P_a\) with boundary modulus
\[
|P_a(e^{it})|^2
=
e^{2b_M}
\left(
1-
\left|
\frac{\sin(M(t-\theta_a)/2)}
{M\sin((t-\theta_a)/2)}
\right|^2
\right),
\]
normalized by \(P_a(0)=1\).

Here
\[
b_M\ll \frac1M,
\qquad
M\asymp\frac n{s+1}.
\]

Choose the implicit constant so that
\[
P=\prod_a P_a
\]
has degree below \(n/2\).

Then
\[
\log\|P\|_\infty\ll\frac{s^2}{n}.
\]

All exceptional poles disappear from
\[
W_I(z)=P(z)W(z).
\]

The remaining residues have total mass
\[
\ll \exp(O(s^2/n))T_I(f).
\]

Put
\[
w(t)=\log|W_I(re^{it})|.
\]

The logarithmic singularities corresponding to the cancelled roots are controlled by an elementary estimate for the fractional derivative of the individual Fejér factors.

Writing \(|D|\) for the Fourier multiplier with symbol \(|j|\), this gives
\[
\|(|D|w)_-\|_\infty\ll n
\]
and
\[
\|(|D|w)_+\|_2^2\ll n^2H.
\]

Applying the entropy inequality to the positive part of \(|D|w\), and using the mean-zero property of \(w\), yields
\[
\boxed{
\mathcal D(w)
\ll
n\left(
\log(2+T_I(f))+h+\frac{s^2}{n}
\right).
}
\tag{317}
\]

## 3.3. Recovering the Frobenius lower bound after trimming

This is the delicate step.

Take primes
\[
p\asymp \frac{H^2}{h}
\]
and average the Fourier sequences of the powered Salem conjugates.

The resulting test sequence \(Y\) satisfies
\[
\mathcal D(Y)\ll_C\frac{nh^2}{H},
\]
while the Frobenius resultants force
\[
\langle \log|W|,Y\rangle
\le -cnh.
\]

The Fejér factors contribute additional logarithmic terms. Truncating each negative logarithmic singularity at height \(h\) gives

- an \(L^1\) truncation error \(O(e^{-h}/M)\) per factor;
- Dirichlet energy \(O(1+h)\) per truncated factor.

Their total adverse contribution to the Frobenius pairing is therefore
\[
O_C\left(
s^2e^{-h}
+
s\sqrt{\frac{nh^3}{H}}
\right).
\]

If
\[
s\le c_C\sqrt{\frac{nH}{h}},
\]
with \(c_C\) sufficiently small, this is less than half the forced negative contribution.

Cauchy–Schwarz consequently gives
\[
\mathcal D(w)\gg_C nH.
\]

Combining with (317) proves (313).

The trimming argument is the most technically delicate part of this investigation. I would prioritize an independent audit of its fractional-derivative and truncation estimates.

## Comparison with our earlier results

| Result | Lower bound for inverse-derivative mass |
|---|---:|
| Original Fourier argument | \(c\log(1/L)\) |
| Earlier bounded-mass trimming theorem | Divergence after deleting \(o(\sqrt n)\) roots |
| New untrimmed entropy argument | \(n^{\delta_C}\) |
| New trimmed entropy argument | \(n^{\delta_C}\) after deleting \(c_C\sqrt{nH/h}\) roots |

This substantially narrows the possible arithmetic behaviour of an extremal Salem sequence.

---

# 4. Third advance — an exact integer determinant formulation

The Hankel and Padé investigation produced a different result, potentially more useful for the next stage.

Write
\[
\frac1{F(z)}=\sum_{j\ge0}a_jz^j.
\]

Then
\[
a_j\in\mathbb Z,\qquad
a_j=\sum_{k\ge0}v_{j-2k},
\]
where coefficients at negative indices are defined to be zero.

For a partition \(\rho\) of length at most \(n\), define the integral Jacobi–Trudi determinant
\[
\Delta_\rho=
\det(a_{\rho_i-i+j})_{1\le i,j\le n}.
\tag{318}
\]

These are completely explicit integral determinants of the reciprocal Taylor series.

Let \(X\) be the multiset of all roots of \(F\) except \(\lambda\), and let \(Y=X\cup\{\lambda\}\).

The Jacobi–Trudi identity gives
\[
\Delta_\rho=s_\rho(Y),
\]
where \(s_\rho\) is the corresponding Schur polynomial.

### Theorem 13 — integer determinant characterization

There exist absolute constants \(A_0,A_1\) such that, for every integer
\[
M\ge A_0n^{3/2},
\]
under (307),
\[
\boxed{
\begin{aligned}
&\max_{\substack{
\ell(\kappa)\le n-1\\
\kappa_1\le M\\
|\kappa|\le A_1n^2H}}
\left(
\log|\Delta_{(M,\kappa)}|
-ML-\frac{|\kappa|}{n}
\right)\\
&\hspace{35mm}
=\frac12 nE_n+O(n\sqrt H).
\end{aligned}
}
\tag{319}
\]

The logarithm of a zero determinant is interpreted as \(-\infty\).

The theorem removes the exterior pole contribution exactly at leading order.

## 4.1. The Cauchy identity

The Schur-function Cauchy identity gives
\[
\sum_\kappa r^{2|\kappa|}|s_\kappa(X)|^2
=
\prod_{\alpha,\beta\in X}
(1-r^2\alpha\overline\beta)^{-1}.
\]

Taking logarithms,
\[
\log\sum_\kappa r^{2|\kappa|}|s_\kappa(X)|^2
=
\sum_{j\ge1}\frac{r^{2j}}j
\left|\sum_{\alpha\in X}\alpha^j\right|^2.
\tag{320}
\]

The right-hand side is
\[
nE_n+O(\sqrt n H).
\]

The partition tail with
\[
|\kappa|>A_1n^2H
\]
is negligible, by applying the same identity at the slightly larger radius \(r^{1/2}\).

The number of partitions of size at most \(A_1n^2H\) is
\[
\exp(O(n\sqrt H)).
\]

Thus
\[
\max_\kappa
\left(
\log|s_\kappa(X)|-\frac{|\kappa|}{n}
\right)
=
\frac12nE_n+O(n\sqrt H).
\tag{321}
\]

## 4.2. Returning to integer determinants

The obstruction is that the values \(s_\kappa(X)\) need not be rational integers because we removed the exterior root.

The branching identity gives
\[
\lambda^{-M}s_{(M,\kappa)}(Y)
=
\sum_{\substack{
\nu/\kappa\text{ horizontal strip}\\
\nu_1\le M}}
\lambda^{-|\nu/\kappa|}s_\nu(X).
\tag{322}
\]

There is an exact inverse using vertical strips:
\[
\boxed{
s_\rho(X)=
\lambda^{-M}
\sum_{\substack{
\kappa/\rho\text{ vertical strip}\\
\kappa_1\le M}}
(-\lambda^{-1})^{|\kappa/\rho|}
\Delta_{(M,\kappa)}.
}
\tag{323}
\]

The number of terms in this inverse is at most \(2^{n-1}\).

Consequently, passing to integral determinants costs only \(O(n)\) in logarithmic size in this direction.

The reverse direction costs
\[
O\left(n\log\frac1L\right)=O(nh),
\]
using the geometric sums over the horizontal strips and Voutier's lower bound.

These losses are negligible compared with \(nH\).

## 4.3. Why polynomially bounded widths suffice

One must still ensure that the partitions contributing to (321) have first part at most \(M\).

The normalized squared Schur weights in (320) define a determinantal point process whose projection space is the model space associated with the Blaschke product
\[
\Theta(z)=\prod_{\alpha\in X}
\frac{z-r\overline\alpha}{1-r\alpha z}.
\]

The smoothed energy bound implies that any arc of length \(1/n\) contains at most \(O(\sqrt n)\) unit roots. To see the sharper crowding estimate, let \(B_0\) be the maximum occupancy. Applying Fejér kernels at scales from \(Cn/B_0\) to \(n\) gives
\[
B_0^2\log(2+B_0)\ll nH.
\]

Hence
\[
B_0\ll\sqrt n.
\]

The local Poisson estimate for the Blaschke product then yields
\[
\log\sup_{|z|=e^{1/(2n)}}|\Theta(z)|
\ll\sqrt n.
\]

The determinantal tail beyond index \(M\) is at most
\[
O\left(n\exp(C\sqrt n-M/n)\right).
\]

Taking \(M\ge A_0n^{3/2}\) therefore suffices.

This establishes the width restriction needed for (319).

---

# 5. What the determinant theorem gives us

Equation (319) means that, along any sequence satisfying (307), for **every** sufficiently large \(M\), there must exist a partition \(\kappa\) with
\[
\boxed{
|\Delta_{(M,\kappa)}|
\ge
\lambda^M
\exp\left(
\frac{|\kappa|}{n}+c_C n\log n
\right).
}
\tag{324}
\]

We have converted the Fourier energy problem into a statement about extraordinary growth of integral determinants generated by a single reversible recurrence.

An upper bound
\[
\boxed{
\log|\Delta_{(M,\kappa)}|
\le
ML+\frac{|\kappa|}{n}+o(n\log n)
}
\tag{325}
\]
uniformly over the indicated partitions would prove the desired asymptotic improvement.

There is an important opportunity here. These determinants are heavily dependent on one another.

They satisfy:

- the same order-\(n\) integral recurrence;
- Plücker relations;
- Jacobi–Trudi identities;
- reciprocal symmetries;
- congruences arising from Frobenius;
- restrictions from the one-dimensional expanding eigenspace.

The Cauchy identity uses their combined magnitudes but does not exploit most of these arithmetic relations.

# 6. A fourth result — the arithmetic of decimation

Another agent investigated the exact effect of prime decimation on the integral Taylor sequence in the trace field.

Let
\[
C_p(x)=2T_p(x/2)
\]
be the monic Chebyshev polynomial satisfying
\[
C_p(z+z^{-1})=z^p+z^{-p}.
\]

Let \(f_p\) be the minimal polynomial of \(C_p(R)\).

There exists an integral polynomial \(g_p\) of degree below \(d\) such that
\[
\boxed{
g_p(C_p(\rho_i))
=
\frac{f_p'(C_p(\rho_i))}{f'(\rho_i)}.
}
\tag{326}
\]

This follows from the inclusion of orders
\[
\mathbb Z[C_p(R)]\subseteq\mathbb Z[R]
\]
and the reverse inclusion of their codifferents.

Its resultant is exactly
\[
\boxed{
|\operatorname{Res}(f_p,g_p)|
=
\frac{|\operatorname{disc}f_p|}
{|\operatorname{disc}f|}
=
[\mathbb Z[R]:\mathbb Z[C_p(R)]]^2.
}
\tag{327}
\]

At a prime \(p\), suppose that
\[
\overline f=\prod_i f_i^{e_i}
\]
is its factorization over \(\mathbb F_p\).

A local valuation argument gives
\[
\boxed{
v_p([\mathbb Z[R]:\mathbb Z[C_p(R)]])
\ge
\frac12\sum_i
\deg(f_i)(e_i-1)\min(e_i,p-1).
}
\tag{328}
\]

The important feature is the quadratic dependence on repeated-root multiplicities when \(e_i<p\).

Unfortunately, squarefree reductions evade this estimate entirely. At present it does not supply the upper bound needed in (325).

---

# 7. A new interpretation through geometry of numbers

The inequality (308) identifies another precise obstruction.

Let \(\Lambda_G\) be the rank-\(n\) lattice with basis
\[
G(rz),rzG(rz),\ldots,r^{n-1}z^{n-1}G(rz).
\]

Write
\[
\gamma_G=
\frac{\lambda_1(\Lambda_G)^2}
{\det(\Lambda_G)^{2/n}}
\]
for its Hermite invariant.

The entropy lower bound and the Toeplitz determinant upper bound give
\[
\boxed{
\log\gamma_G\ge E_n-h-O(1).
}
\tag{329}
\]

Thus any sequence at the Dobrowolski scale produces lattices with
\[
\gamma_G\ge n^{c_C}.
\]

Conversely,
\[
\boxed{
\gamma_G=n^{o(1)}
\quad\Longrightarrow\quad
E_n=o(H).
}
\tag{330}
\]

The unrestricted Hermite estimate \(\gamma_G\ll n\) loses exactly the order that we are trying to save.

But this particular lattice has considerable additional structure. Its defining quadratic form comes from an integral rational function with one unstable pole, and its basis consists of consecutive shifts of the same analytic function.

The question is whether such lattices can genuinely have polynomially growing Hermite invariants.

# 8. Where I would concentrate next

We now have three specific arithmetic targets, any one of which would give an asymptotic improvement.

| Target | Sufficient estimate |
|---|---|
| Inverse different | \(T_I(f)=n^{o(1)}\) after the permitted trimming |
| Integral Taylor determinants | \(\log|\Delta_{(M,\kappa)}|-ML-|\kappa|/n=o(nH)\) |
| Reciprocal Taylor lattice | \(\gamma_G=n^{o(1)}\) |

Of these, **I would prioritize the integral determinant formulation**.

The inverse-different route has repeatedly encountered the absence of a general upper bound on the mass of its conjugates. The Hermite route risks encountering the same general lattice obstruction as our earlier weighted-theta investigations.

The determinant formulation is different. It offers an explicit family of integers with exact recurrence relations, a known expanding eigenspace of dimension one, and an exact asymptotic link to the energy we need to bound.

The next concrete attack should be to exploit the exterior powers of the companion matrix and the Plücker relations among the determinants in (324). In particular, we should determine whether their simultaneous growth is compatible with the reciprocal spectrum and the integral symplectic structure of the recurrence.

**The unrestricted Salem gap and the asymptotic improvement remain unproved.** The polynomial-growth result for the trimmed inverse different and the integer determinant characterization are the strongest outcomes of this round. The more technical trimming and determinantal-process arguments warrant independent verification.

The cloud workspace remains unavailable, so no repository files have been updated or computational experiments performed.

---

## 584 · User

Continue with the multi-agent approach. Let us exploit the exterior powers of the companion matrix and the Plücker relations among the integral determinants in (324) to prove (325) and improve Dobrowolski asymptotically.

---

## 585 · Assistant

I’ll split the attack between exterior powers, Plücker relations, and an independent check of the determinant reduction. I’ll also test whether the large minors in (324) can be forced by a simpler invariant of the recurrence.

---

## 586 · Assistant

The exterior-power argument has produced a shorter range of witnesses. Under the hypothetical Dobrowolski-scale bound, a large integer minor must already occur among the first \(O(n\log n/\log\log n)\) powers of the companion matrix. I’m checking the leading constant and how the short minor transfers to the padded determinants in (325).

---

## 587 · Assistant

The short-window proof checks out. It also gives a concrete test using only \(k\times k\) minors, where \(k\) can be a fixed power of \(n\) smaller than \(n\). I’ll spell out the normalization because the exterior eigenvalue can make individual entries large on its own.

---

## 588 · Assistant

We obtained a substantial improvement in the determinant reduction.

**If Salem numbers exist at the Dobrowolski scale, the exceptionally large determinants in (324) must already occur among the first**
\[
\boxed{O\left(\frac{n\log n}{\log\log n}\right)}
\]
**powers of the companion matrix.**

Previously, our determinant characterization required exponents of order \(n^{3/2}\).

Moreover, exterior-power arguments show that the phenomenon persists in minors of substantially smaller rank, even after removing the growth associated with the exterior eigenvalue.

We have not proved (325), but the range of determinants that would suffice to improve Dobrowolski is now considerably narrower.

# 1. Notation

Write
\[
H=\log n,\qquad h=\log H,\qquad L=\log\lambda.
\]

Suppose that along a sequence of Salem numbers
\[
L\le C\left(\frac hH\right)^3.
\tag{326}
\]

Let \(F\) be the minimal polynomial, and write
\[
Y=\{\lambda,\lambda^{-1},u_1,\ldots,u_{n-2}\}
\]
for its roots.

Let \(A\) denote its integral companion matrix, acting as multiplication by \(z\) in
\[
\mathcal O=\mathbb Z[z]/(F).
\]

Put
\[
v_j=A^je_0.
\]

For any increasing set of exponents
\[
K=\{k_1<\cdots<k_n\},
\]
define
\[
\Delta_K=\det(v_{k_1},\ldots,v_{k_n}).
\]

These are integers, and
\[
\Delta_K=
\frac{\det(\alpha_i^{k_j})_{i,j=1}^n}
{\det(\alpha_i^{j-1})_{i,j=1}^n}
\]
up to sign, where \(\alpha_i\) run over \(Y\).

Thus they are precisely the Schur determinants studied in the previous investigation.

# 2. First breakthrough — a much shorter determinant window

### Theorem 14

Under (326), put
\[
m=\left\lfloor
\frac{3}{4\sqrt C}\frac{nH}{h}
\right\rfloor.
\]

Then
\[
\boxed{
\max_{\substack{K\subseteq\{0,\ldots,n+m-1\}\\|K|=n}}
\log|\Delta_K|
\ge
\left(\frac{3}{4\sqrt C}-o(1)\right)nH.
}
\tag{327}
\]

The striking feature is that the entire expanding-eigenvalue contribution over this window satisfies
\[
(n+m)L=O_C\left(\frac{nh^2}{H^2}\right)=o(n).
\]

Thus the large determinants cannot be attributed to \(\lambda^{k_n}\).

The proof combines the Frobenius correlations with a variational argument for Toeplitz determinants.

## 2.1. A prime-averaged trial measure

Let
\[
W_j=\sum_{i=1}^{n-2}u_i^j+2\lambda^{-j}.
\]

These are the moments of a positive measure of mass \(n\), obtained by reflecting the exterior root into the disk.

For
\[
x=a\frac{H^2}{h},
\]
take the triangular prime weights
\[
w_p=1-\frac px,\qquad p\le x,
\]
and normalize them to sum to one:
\[
\gamma_p=\frac{w_p}{\sum_{q\le x}w_q}.
\]

Define a probability density \(\rho\) by its Fourier coefficients
\[
\widehat\rho(j)=
\frac{e^{-j/n}}n
\sum_{p\le x}\gamma_pW_{pj}.
\]

This is a positive density because it is a convex combination of Poisson-smoothed positive measures.

The Frobenius resultant inequalities from our earlier work give
\[
\boxed{
\int_{\mathbb T}\log|F(z)|\,\rho(z)\,dm(z)
\ge(2-o(1))h.
}
\tag{328}
\]

Indeed, the main contribution is the weighted mean of \(\log p\), while the real-pair and smoothing losses are \(O(1)+O(xL)=o(h)\).

The mutual cross-resultant bounds similarly give
\[
\boxed{
\mathcal I(\rho):=
\sum_{j\ge1}\frac{|\widehat\rho(j)|^2}{j}
\le
\left(\frac8{3a}+\frac{2Ca}{3}+o(1)\right)
\frac{h^2}{nH}.
}
\tag{329}
\]

The constants come from
\[
\int_0^1(1-t)^2\,dt=\frac13,\qquad
\int_0^1t(1-t)\,dt=\frac16.
\]

Finally, we have
\[
\int\rho^2\,dm=1+O_C(h^2/H),
\]
and hence
\[
\operatorname{Ent}(\rho)
=\int\rho\log\rho\,dm
=O_C(h^2/H).
\tag{330}
\]

In other words, \(\rho\) is very close to Haar measure in quadratic mean, yet it detects a large positive logarithmic potential of \(F\).

## 2.2. A useful Toeplitz determinant inequality

Write
\[
D_m(F)=\det T_m(|F|^2),
\]
the Gram determinant of
\[
F,zF,\ldots,z^{m-1}F.
\]

The following variational estimate is the key additional ingredient.

### Lemma

For a probability density \(\rho\) of finite logarithmic energy,
\[
\boxed{
\log D_m(F)
\ge
2m\int\log|F|\rho\,dm
-m^2\mathcal I(\rho)
-m\operatorname{Ent}(\rho)
-O(m).
}
\tag{331}
\]

**Proof.**

Heine's identity gives
\[
D_m(F)=\frac1{m!}
\int_{\mathbb T^m}
\prod_{i<j}|z_i-z_j|^2
\prod_i|F(z_i)|^2
\prod_i dm(z_i).
\]

Partition the circle into \(m\) consecutive arcs \(I_i\), each carrying \(\rho\)-mass \(1/m\).

Choose one independent point from each arc according to the conditional distribution of \(\rho\).

The \(m!\) possible assignments of the arcs cancel the prefactor in Heine's identity.

Jensen's inequality gives the desired linear potential term and the entropy cost. For the pair interactions, the omitted same-arc integrals contribute at least
\[
m\log m-O(m),
\]
because the total length of the arcs is \(2\pi\) and
\[
\sum_i\log |I_i|
\le m\log(2\pi/m).
\]

This cancels the \(m\log m\) contribution from normalizing the conditional distributions.

The remaining interaction term is
\[
-m^2\mathcal I(\rho).
\]
∎

Using independent points without stratification would lose a factor of order \(m\log m\). At the present scale that would destroy the argument.

## 2.3. Optimization

Take
\[
m=b\frac{nH}{h}.
\]

Substitution of (328)–(330) into (331) gives
\[
\frac{\log D_m(F)}{nH}
\ge
4b-b^2\left(\frac8{3a}+\frac{2Ca}{3}\right)-o(1).
\]

Optimizing first in \(a\), then in \(b\), gives
\[
a=\frac2{\sqrt C},
\qquad
b=\frac3{4\sqrt C}.
\]

Consequently,
\[
\boxed{
\log D_m(F)
\ge
\left(\frac3{2\sqrt C}-o(1)\right)nH.
}
\tag{332}
\]

## 2.4. Returning to integer determinants

The complementary-minor identity gives exactly
\[
D_m(F)
=
\sum_{\substack{K\subseteq\{0,\ldots,n+m-1\}\\|K|=n}}
|\Delta_K|^2.
\tag{333}
\]

Equivalently, this is the finite dual Cauchy identity
\[
D_m(F)=
\sum_{\substack{\ell(\kappa)\le n\\\kappa_1\le m}}
|s_\kappa(Y)|^2.
\]

The number of summands is
\[
\binom{n+m}{n}=\exp(O(nh)).
\]

Since \(nh=o(nH)\), equation (332) proves Theorem 14.

This argument avoids the long tail of the Schur measure used in our previous proof.

---

# 3. Second advance — the exterior powers force smaller minors

The preceding theorem supplies an integral \(n\times n\) matrix
\[
V=(v_{k_1},\ldots,v_{k_n})
\]
with
\[
\log|\det V|\ge(c_C-o(1))nH,
\qquad
c_C=\frac3{4\sqrt C}.
\]

We now exploit the exterior powers.

Let
\[
\sigma_1\ge\cdots\ge\sigma_n>0
\]
be the singular values of \(V\).

Then
\[
\|\wedge^k V\|_F^2
=
\sum_{\substack{|I|=k\\|J|=k}}
|\det V_{I,J}|^2
=e_k(\sigma_1^2,\ldots,\sigma_n^2).
\]

Maclaurin's inequalities imply
\[
e_k(\sigma_1^2,\ldots,\sigma_n^2)
\ge
\binom nk|\det V|^{2k/n}.
\]

It follows that
\[
\boxed{
\max_{|I|=|J|=k}|\det V_{I,J}|
\ge
\frac{|\det V|^{k/n}}{\sqrt{\binom nk}}.
}
\tag{334}
\]

Hence for every \(1\le k\le n\),
\[
\boxed{
\log\max|\det V_{I,J}|
\ge
k\left(
c_CH-\frac12\log\frac{en}{k}-o(H)
\right).
}
\tag{335}
\]

For example, take \(k=n^\gamma\). Then
\[
\log\max|\det V_{I,J}|
\ge
\left(c_C-\frac{1-\gamma}{2}-o(1)\right)
kH.
\]

This is positive whenever
\[
\gamma>1-\frac3{2\sqrt C}.
\]

### Quantitative implications

| Hypothetical Dobrowolski constant \(C\) | Sufficient rank exponent \(\gamma\) |
|---:|---:|
| \(2.25\) | \(>0\) |
| \(4\) | \(>0.25\) |
| \(9\) | \(>0.50\) |
| \(16\) | \(>0.625\) |
| \(100\) | \(>0.85\) |

Thus the determinant concentration is visible well below full rank.

There is an especially useful choice that works uniformly for every fixed \(C\):
\[
k=\left\lfloor\frac nH\right\rfloor.
\]

In this case,
\[
\boxed{
\max|\det V_{I,J}|
\ge
\exp((c_C-o(1))n).
}
\tag{336}
\]

The expanding eigenvalue contributes only
\[
\exp(o(n))
\]
throughout our window.

This gives a new sufficient target for an asymptotic improvement.

---

# 4. A more focused target than (325)

Let
\[
\mathcal V_N=(v_0,v_1,\ldots,v_{N-1}),
\]
where
\[
N=n+\left\lceil\frac{nH}{h}\right\rceil
\]
or any sufficiently large constant multiple of this quantity, and put \(k=\lfloor n/H\rfloor\).

The preceding argument proves that the following statement would suffice:

\[
\boxed{
\log
\max_{\substack{I\subseteq[1,n],\,|I|=k\\
J\subseteq[0,N-1],\,|J|=k}}
|\det(\mathcal V_N)_{I,J}|
=o(n).
}
\tag{337}
\]

Indeed, (336) would contradict (337) for every fixed hypothetical constant \(C\).

Compare the targets:

| | Previous target (325) | New target (337) |
|---|---:|---:|
| Matrix rank | \(n\) | \(n/\log n\) |
| Required exponent range | \(O(n^{3/2})\) | \(O(n\log n/\log\log n)\) |
| Exterior pole normalization | Explicit subtraction | Negligible at target scale |
| Required logarithmic upper bound | \(o(n\log n)\), after normalization | \(o(n)\) |

This reduction does not guarantee that the smaller-rank problem is easier, but it isolates a much smaller family of exterior powers and removes the large-exponent normalization issue.

# 5. The integral symplectic structure

The companion matrix admits an exact arithmetic symplectic structure.

Let
\[
\mathcal O=\mathbb Z[\lambda],\qquad n=2d,
\]
and define the involution
\[
a(\lambda)\longmapsto a^*(\lambda)=a(\lambda^{-1}).
\]

Consider the alternating pairing
\[
\boxed{
\mathcal B(a,b)
=
\operatorname{Tr}_{\mathbb Q(\lambda)/\mathbb Q}
\left(
\frac{\lambda^{d-1}a(\lambda)b^*(\lambda)}
{F'(\lambda)}
\right).
}
\tag{338}
\]

Reciprocity implies
\[
F'(\lambda^{-1})=-\lambda^{2-n}F'(\lambda).
\]

Together with trace duality, this proves that \(\mathcal B\) is integral, unimodular and alternating.

Multiplication by \(\lambda\) preserves the pairing:
\[
\mathcal B(\lambda a,\lambda b)=\mathcal B(a,b).
\]

Write \(J_F\) for its matrix in the monomial basis. Then
\[
A^\top J_F A=J_F.
\]

In particular, for every exponent set \(K\),
\[
\boxed{
\Delta_K=
\frac{\operatorname{Pf}
\bigl(\mathcal B(\lambda^{k_i},\lambda^{k_j})\bigr)}
{\operatorname{Pf}(J_F)}.
}
\tag{339}
\]

The denominator is \(\pm1\).

## An exact zero pattern

Write
\[
\frac1{F(z)}=\sum_{j\ge0}a_jz^j.
\]

Lagrange interpolation gives, for \(s>0\),
\[
\mathcal B(1,\lambda^s)=
\begin{cases}
0,&s<d,\\
-a_{s-d},&s\ge d.
\end{cases}
\tag{340}
\]

Thus the Pfaffian is formed from a skew matrix with a substantial vanishing band.

This is a genuine extra constraint on the Plücker coordinates. An arbitrary integral symplectic matrix need not have this power-orbit zero pattern in a prescribed cyclic basis.

The remaining difficulty is to convert that zero pattern and the recurrence satisfied by \(a_j\) into an upper bound on the large mixed Pfaffians.

---

# 6. What we can already prove for arithmetic progressions

The modular investigation yields a result for a special but natural family of exponent sets.

For an integer \(m\ge1\), put
\[
I_m=[\mathbb Z[\lambda]:\mathbb Z[\lambda^m]].
\]

Then
\[
I_m=
\left|
\frac{\prod_{i<j}(\alpha_i^m-\alpha_j^m)}
{\prod_{i<j}(\alpha_i-\alpha_j)}
\right|.
\]

Using homogeneous cyclotomic polynomials, define
\[
J_q=
\left|
\prod_{i<j}\Phi_q(\alpha_i,\alpha_j)
\right|,
\qquad q>1.
\]

These are positive integers, and
\[
\boxed{
I_m=\prod_{\substack{q\mid m\\q>1}}J_q.
}
\tag{341}
\]

Consequently, if \(a,b\) are coprime,
\[
I_a I_b\mid I_{ab}.
\tag{342}
\]

The discriminant upper bound gives
\[
\log I_m
\le
\frac n2\log n+(n-1)mL.
\]

Take any fixed number \(s\) of pairwise coprime integers
\[
m_1,\ldots,m_s\le H^{o(1)}.
\]

Then
\[
\sum_{i=1}^s\log I_{m_i}
\le
\log I_{\prod_i m_i}
\le
\left(\frac12+o(1)\right)nH.
\]

Therefore:

### Proposition

For every fixed \(\varepsilon>0\), there are at most
\[
\left\lfloor\frac1{2\varepsilon}\right\rfloor+O(1)
\]
pairwise coprime steps of size \(H^{o(1)}\) satisfying
\[
\log I_m\ge\varepsilon nH.
\tag{343}
\]

In particular, large arithmetic-progression determinants cannot occur independently at arbitrarily many coprime steps.

This establishes the desired upper bound for most sufficiently small prime steps, in the corresponding density sense.

The obstruction is mixed exponent sets. A general large minor need not have the multiplicative divisibility structure of (341).

# 7. A new consequence at roots of unity

The short-window theorem also yields a different necessary condition that may be useful for the arithmetic attack.

Put
\[
N=n+m.
\]

For the \(N\)-th roots of unity, discrete Heine's identity gives
\[
D_m(F)
=
N^{-m}\sum_{\substack{S\subseteq\mathbb Z/N\mathbb Z\\|S|=m}}
|\Delta(\zeta^S)|^2
\prod_{a\in S}|F(\zeta^a)|^2.
\]

Using complementary Fourier minors,
\[
D_m(F)
=
\frac{|\operatorname{Res}(F,z^N-1)|^2}{N^n}
\sum_{|T|=n}
\frac{|\Delta(\zeta^T)|^2}
{\prod_{a\in T}|F(\zeta^a)|^2}.
\tag{344}
\]

Now
\[
|\operatorname{Res}(F,z^N-1)|
\le 2^ne^{NL}
=\exp(O_C(n)),
\]
and
\[
|\Delta(\zeta^T)|^2\le n^n.
\]

The number of subsets \(T\) is \(\exp(O(nh))\).

The lower bound (332) therefore implies the existence of an \(n\)-element subset \(T\) satisfying
\[
\boxed{
\sum_{a\in T}\log|F(\zeta^a)|
\le
-\left(\frac3{4\sqrt C}-o(1)\right)nH.
}
\tag{345}
\]

Equivalently, the geometric mean of the \(n\) smallest values of \(F\) on this grid is at most
\[
n^{-3/(4\sqrt C)+o(1)}.
\]

The same reasoning applies to rotated grids, since discrete orthogonality survives rotation and the complete-product upper bound remains valid.

Thus a hypothetical extremal Salem polynomial must exhibit severe, persistent small-value concentration on every such rotated grid.

This is more specific than the global logarithmic-energy condition.

# 8. Why the Plücker relations alone are insufficient

The agents identified a rigorous obstruction to proving the desired bound from abstract exterior algebra alone.

Consider
\[
F_M(z)=(z^2-3z+1)\prod_{q=3}^M\Phi_q(z).
\]

This is an integral reciprocal polynomial with one interior zero and one exterior zero. Its companion matrix preserves an integral unimodular symplectic form. Every determinant satisfies the Plücker and Pfaffian identities above.

Nevertheless, the unit-root set has logarithmic discriminant
\[
\frac12n\log n+O(n),
\]
and Farey spacing \(\gg1/n\).

The lower large-sieve inequality, followed by Cauchy–Binet, produces mixed exponent determinants with logarithmic size
\[
\ge\frac14n\log n-O(n)
\]
after removing the expanding contribution.

This example is reducible and has fixed exterior root. It demonstrates that the symplectic structure and Plücker relations permit the prohibited growth in a broader class.

There are also irreducible Salem examples with large exterior root obtained by perturbing the corresponding trace polynomial. These do not resolve the bounded-\(\lambda\) case.

Therefore, the missing argument must use the combination of small Mahler measure and the arithmetic noncollision of distinct Salem powers.

# 9. Where I would push next

I see two particularly worthwhile directions.

### A. Arithmetic of the short exterior powers

Study the orbit
\[
v_0,v_1,\ldots,v_{N-1},
\qquad N\asymp nH/h,
\]
inside the integral symplectic lattice.

The new target is (337). It asks whether every rank-\(n/H\) subdeterminant has logarithmic size \(o(n)\).

The promising ingredient is the interaction between:

- the vanishing band (340);
- the multiplicative divisibility of progression indices;
- the exchange relations between nearby mixed minors;
- the fact that the exterior eigenvalue contributes only \(o(n)\) over the entire window.

### B. Arithmetic exclusion of the small-value sets in (345)

Here the problem becomes one of controlling the distribution of values of an integral reciprocal polynomial on a complete cyclotomic orbit.

The full product satisfies
\[
\prod_{a=0}^{N-1}|F(\zeta^a)|\ge1,
\]
yet a subset of relative size
\[
\frac nN\asymp\frac hH
\]
must contribute a negative logarithm of order \(nH\).

The remaining points must compensate for this deficit.

We should investigate whether the Galois action on these small-value subsets, together with the arithmetic of cyclotomic units and resultants on nearby grids, permits this degree of concentration.

The fact that the concentration persists under arbitrary rotations gives additional geometric information.

---

## Current assessment

| Result | Status |
|---|---|
| Determinant characterization of the energy | Previously established |
| Shortening the exponent window to \(O(nH/h)\) | Derived |
| Reduction to exterior powers of rank \(n/H\) | Derived |
| Explicit integral symplectic pairing and Pfaffian formula | Established |
| Divisibility restrictions on progression determinants | Derived |
| Persistent small-value concentration on cyclotomic grids | Derived |
| General mixed-minor upper bound (337) | Open |
| Asymptotic improvement to Dobrowolski | Open |

**I would prioritize the short exterior-power problem (337).** It retains the full integral recurrence, operates before exponential growth becomes dominant, and concerns a substantially smaller rank than our earlier determinant criterion.

The variational argument leading to (327) is the strongest advance of this round. The environment is still unavailable, so these derivations have not been committed or computationally tested. I would independently audit the constants in the Toeplitz variational theorem before using them in a formal manuscript.

---

## 589 · User

Continue with the multi-agent approach. Let us attack (337) using the vanishing band (340), the divisibility of progression indices and the Plücker relations to improve Dobrowolski asymptotically.

---

## 590 · Assistant

I’ll split the attack between the vanishing band, progression divisibility, and Plücker exchanges. I’ll also check whether the rank-\(n/\log n\) target in (337) is stronger than we need for an asymptotic improvement.

---

## 591 · Assistant

I found a way to test whether (337) asks for too much. A cyclotomic family has the vanishing band and many progression indices equal to one, yet its largest minors are exponentially large. I’m checking how far that example extends and which determinant estimates still use the Salem hypothesis.

---

## 592 · Assistant

The team found a way to shorten the determinant window by a factor of \(\log\log n\). It uses the discriminant to count crowded arcs, then bounds how much the remaining conjugates can increase the determinant as the window doubles. I’m checking the losses across all scales and whether progression divisibility can supply the needed upper bound.

---

## 593 · Assistant

The scale-by-scale estimate now saves a fixed power of \(\log n\). It also gives a sharper distinction. Either the full determinant is already large on the shorter window, or the largest minors must be much larger than the threshold in (337). I’m checking the exact progression formula for the first case.

---

## 594 · Assistant

The multi-agent attack produced a **shorter-window determinant theorem** and an exact reduction to two arithmetic quantities associated with progression indices. It also exposed a substantial obstruction to proving (337) using the vanishing band alone.

The unrestricted Salem gap remains open. The new result does, however, reduce the range of determinants that would suffice for an asymptotic improvement over Dobrowolski.

## 1. A power saving in the required window

Retain the previous notation
\[
H=\log n,\qquad h=\log H,\qquad L=\log\lambda,
\]
and suppose, towards a contradiction, that
\[
L\le C\left(\frac hH\right)^3.
\]

Let \(A\) be the companion matrix of the Salem polynomial \(F\), and put
\[
v_j=A^je_0,\qquad
V_N=[v_0,\ldots,v_{N-1}].
\]

Write
\[
D(N)=\log\det(V_NV_N^*),
\]
and let \(M_k(N)\) denote the largest absolute value of a \(k\times k\) minor of \(V_N\).

Recall that the preceding Gibbs argument gave
\[
D(N_0)\gg_C nH,\qquad N_0\asymp_C\frac{nH}{h}.
\tag{342}
\]

The target in (337) was to contradict this using the upper bound
\[
\log M_{\lfloor n/H\rfloor}(N_0)=o(n).
\]

We can now shorten that window by a fixed power of \(\log n\).

### Theorem — shorter-window transfer

Assuming (342), there exists \(\delta=\delta(C)>0\) such that, with
\[
M=\left\lceil nH^{1-\delta}\right\rceil,\qquad
k=\lfloor n/H\rfloor,
\]
at least one of the following holds:
\[
\boxed{D(M)\gg_C nH}
\tag{343}
\]
or
\[
\boxed{\log M_k(M)\gg_C nH^{0.7}.}
\tag{344}
\]

Consequently,
\[
\boxed{\log M_k(M)\gg_C n.}
\tag{345}
\]

The saving in window length compared with (337) is
\[
\frac{N_0}{M}\asymp_C\frac{H^\delta}{h}\longrightarrow\infty.
\]

More importantly, (343)–(344) give a weaker sufficient target than bounding every \(k\)-minor by \(e^{o(n)}\).

### Proof

The mechanism combines local occupancy estimates, finite-dimensional Hardy spaces and exterior-power propagation.

**Step 1. Control the crowded arcs.**

Partition the circle into arcs of length comparable to \(S/n\), where
\[
S=H^{3/4},
\]
and let \(b_i\) count the unit conjugates in the \(i\)-th arc.

The discriminant energy bound gives
\[
\sum_{j\ge1}\frac{e^{-2j/n}}j|S_j|^2\ll nH.
\]

Integrating the Fejér inequalities over scales
\[
\frac{n}{H^{7/8}}\le J\le c\frac nS
\]
gives
\[
\boxed{Q:=\sum_i b_i^2\ll\frac{nH}{h}.}
\tag{346}
\]

Indeed, the Fejér kernel is \(\gg J\) on pairs belonging to the same arc. Thus
\[
JQ\ll n^2+\sum_{j\le J}|S_j|^2.
\]
Integration against \(dJ/J^2\) gives (346). The contribution \(O(nH^{7/8})\) from the constant term is harmless.

**Step 2. Compare two consecutive windows.**

Take \(N/2\le N'\le N\), with \(N'\ge M\). For \(1\le s\le S\), discard the two real roots and the conjugates in arcs satisfying
\[
b_i>cN's/n.
\]

The discarded dimension is at most
\[
q_N(s)=2+\sum_i b_i\,\mathbf1_{\{b_i>cN's/n\}}.
\]

On the remaining subspace, a row combination of \(V_N\) is an exponential sum
\[
x_j=\sum_a c_a u_a^j.
\]

Set \(r=e^{-s/n}\). The generating function of \(r^jx_j\) belongs to the model space associated with the finite Blaschke product having zeros \(r\overline{u_a}\).

At radius \(e^{s/(2n)}\), the logarithm of the modulus of this Blaschke product is bounded by a constant times the maximum occupancy at angular scale \(s/n\). The deletion threshold therefore makes the tail after \(N'\) at most half the total squared norm, provided \(c\) is sufficiently small.

Removing the radial weighting yields
\[
\sum_{j<N}|x_j|^2
\le 2e^{2sN/n}\sum_{j<N'}|x_j|^2.
\]

By the min–max principle, at most \(q_N(s)\) generalized eigenvalues of the two Gram matrices can exceed \(2e^{2sN/n}\).

**Step 3. Integrate the exceptional dimensions.**

Using the *same coarse partition at every scale* is important. It gives
\[
\int_0^S q_N(s)\,ds
\le 2S+\frac{Cn}{N'}\sum_i b_i^2.
\]

Consequently, integrating the generalized eigenvalue counting function gives
\[
D(N)-D(N')
\le O(n+Q+SN/n)
 +2\log\left\|\bigwedge^{q_N(S)}V_N\right\|.
\tag{347}
\]

This improves the earlier approach of choosing one exceptional set and paying for it at every scale.

**Step 4. Propagate exterior powers from the shorter window.**

Write
\[
X=\log\left\|\bigwedge^kV_M\right\|.
\]

Since \(V_M\) contains the identity and \(A^{M-n}\) occurs among its consecutive columns, exterior-power submultiplicativity gives
\[
\log\left\|\bigwedge^qV_N\right\|
\ll
\left(1+\frac qk\right)\frac NM X
+O\left(q\log\frac{eN}{q}\right).
\tag{348}
\]

One obtains this by dividing a wedge of \(q\) columns into consecutive windows of length \(M-n\), then pulling out the common power of \(A\) from all remaining columns at each stage.

**Step 5. Telescope.**

Take dyadic windows between \(M\) and \(N_0\). There are \(O(\delta h)\) such steps.

The contribution from (346) to their sum is
\[
O_C(\delta nH).
\]

For the exceptional dimensions, geometric summation over the windows and then over the occupancies gives
\[
\sum_N q_N(S)\frac NM
\ll
\frac{nQ}{MS}+\frac{N_0}{M}
\ll
\frac{nH^{\delta-3/4}}{h}+H^\delta.
\]

Combining (347) and (348), we obtain
\[
D(N_0)
\le D(M)+O_C(\delta nH)
 +O_C(H^{1/4+\delta}X)+o(nH).
\]

Choose \(\delta>0\) sufficiently small, in particular \(\delta<1/20\). The lower bound (342) forces either (343) or
\[
X\gg_C nH^{3/4-\delta}.
\]

Finally, Cauchy–Binet gives
\[
X\le \log M_k(M)
+\frac12\log\binom nk\binom Mk,
\]
where the additional term is \(O(nh/H)=o(n)\).

This proves (343)–(344). The implication (345) follows from singular-value concavity applied to (343). \(\square\)

---

## 2. An exact progression-index reduction

We can now exploit the divisibility of progression indices more directly.

Let
\[
p=\lceil M/n\rceil,\qquad
Q_p=[v_0,v_p,\ldots,v_{(n-1)p}],
\]
and recall
\[
I_p=|\det Q_p|
=[\mathbb Z[\lambda]:\mathbb Z[\lambda^p]].
\]

Define
\[
G_p=Q_pQ_p^*,\qquad X_p=Q_p^{-1}AQ_p.
\]

The matrix \(X_p\) represents multiplication by \(\lambda\) in the power basis of \(\lambda^p\). In particular,
\[
X_p^p=Q_p^{-1}A^pQ_p
\]
is the integral companion matrix of the minimal polynomial of \(\lambda^p\).

This is a very restrictive rational matrix-root problem.

### Proposition

For every positive integer \(p\),
\[
\boxed{
D(np)\le
2\log I_p+
(p-1)\log\det(I+X_pX_p^*).
}
\tag{349}
\]

### Proof

Partition the columns of \(V_{np}\) by their index modulo \(p\). Then
\[
V_{np}V_{np}^*
=\sum_{a=0}^{p-1}A^aG_p(A^*)^a.
\]

Let
\[
G^{(j)}=\sum_{a=0}^{j-1}A^aG_p(A^*)^a.
\]

The first determinant is
\[
\log\det G^{(1)}=2\log I_p.
\]

For each subsequent increment, determinant submodularity gives
\[
\begin{aligned}
\log\det G^{(j+1)}-\log\det G^{(j)}
&\le
\log\det(G_p+AG_pA^*)-\log\det G_p\\
&=\log\det(I+X_pX_p^*).
\end{aligned}
\]

Here we used \(|\det A|=1\) to translate consecutive progression classes.

Summation proves (349). \(\square\)

### The Plücker interpretation

The additional quantity in (349) is exactly
\[
\det(I+X_pX_p^*)
=\sum_{r=0}^n
\sum_{\substack{|I|=|J|=r}}
|\det X_p[I,J]|^2.
\tag{350}
\]

Moreover,
\[
\boxed{I_p\det X_p[I,J]\in\mathbb Z}
\tag{351}
\]
for every order \(r\).

This follows by replacing the columns \(J\) of \(Q_p\) by the corresponding selected columns of \(AQ_p\) and dividing the resulting full determinant by \(\det Q_p\).

A useful detail is that the denominator in (351) is \(I_p\), independently of the order of the minor. The naive entrywise denominator estimate would give \(I_p^r\).

Thus all these rational Plücker coordinates share a single denominator.

## 3. What the vanishing band adds

Let \(B\) denote the integral unimodular alternating matrix from (340), so that
\[
A^*BA=B,
\]
and
\[
B(v_i,v_j)=0\qquad (|i-j|<n/2).
\]

In the progression basis define
\[
C_p=Q_p^*BQ_p,\qquad
E_p=Q_p^*BAQ_p.
\]

Both are integral, and
\[
\boxed{
E_p=C_pX_p,\quad
X_p^*C_pX_p=C_p,\quad
|\det C_p|=I_p^2.
}
\tag{352}
\]

The vanishing band now becomes two simultaneous conditions
\[
(C_p)_{ij}=0
\quad\text{if}\quad p|i-j|<n/2,
\]
and
\[
(E_p)_{ij}=0
\quad\text{if}\quad |p(j-i)+1|<n/2.
\tag{353}
\]

These are exact arithmetic restrictions on the pair of integral matrices \(C_p,E_p\).

At the new shorter window, their common zero band has width approximately
\[
\frac{n}{2H^{1-\delta}},
\]
which grows faster than the target rank \(k=n/H\).

This is the most useful consequence of shortening the window. We now have a vanishing band substantially wider than the minors that need to be controlled.

---

## 4. A serious obstruction discovered by the other agents

Unfortunately, the vanishing band, progression divisibility and Plücker identities cannot establish (337) in isolation.

We obtained a family of squarefree reciprocal integral cyclotomic polynomials demonstrating this.

Take a large integer \(m\), and form
\[
G_m(z)=
\prod_{\substack{0.9m\le q\le m\\
P^+(q)\le m^{0.8}}}\Phi_q(z),
\]
where \(P^+(q)\) is the largest prime divisor of \(q\).

Choose \(t\) a power of two with \(\log t\asymp m\), and let
\[
F(z)=G_m(z^t),\qquad n=\deg F.
\]

This family has the following properties.

| Property | Behaviour |
|---|---|
| Integral, reciprocal, squarefree | Yes |
| Unimodular alternating form and band (340) | Yes |
| All Plücker relations | Yes |
| Progression indices \(I_p\), for primes \(p>m^{0.8}\) | Exactly \(1\) |
| Smoothed normalized Newton energy | \(O(\log\log n)\) |
| Largest full minors, logarithm | \(O(n\log\log n)\) |
| Some rank-\(\lfloor n/\log n\rfloor\) minors, logarithm | \(\Omega(n)\) |

The last assertion even holds inside individual progression matrices for appropriate primes \(p\).

The mechanism is that a cluster of roots
\[
e^{2\pi i/q},\qquad 0.9m\le q\le m,
\]
makes the ordinary Vandermonde matrix exponentially ill-conditioned on a subspace of dimension \(\gg m\). Raising those roots to the \(p\)-th power separates the cluster.

The resulting change of basis \(Q_p\) is unimodular, yet has exponentially large singular values. Substitution \(z\mapsto z^t\) replicates the phenomenon across \(t\) independent blocks.

In particular, the determinant-one condition does not prevent enormous intermediate exterior powers.

**This example changes the strategy.** Even an upper bound \(E_n=o(\log n)\) need not imply (337) in the larger class of squarefree reciprocal polynomials.

The example is reducible and cyclotomic. It does not refute (337) for Salem polynomials.

## 5. The remaining arithmetic problem

Combining the new results gives a more precise sufficient target for an asymptotic improvement over Dobrowolski.

Take
\[
M=\lceil nH^{1-\delta}\rceil,\qquad
p=\lceil M/n\rceil.
\]

It would suffice to prove simultaneously
\[
\boxed{
\begin{aligned}
\log I_p&=o(nH),\\
\log\det(I+X_pX_p^*)&=o(nH^\delta),\\
\log M_{\lfloor n/H\rfloor}(M)&=o(nH^{0.7}).
\end{aligned}}
\tag{354}
\]

The first two contradict (343) through (349). The third contradicts (344).

Compared with the previous target, this allows substantially larger exceptional minors and requires a shorter window.

There is also a specifically Salem arithmetic identity that the cyclotomic counterexample cannot satisfy. For prime \(p\),
\[
\boxed{
p^n\mid\det(F_p(A)),\qquad
F_p(A)\ne0,
}
\tag{355}
\]
where \(F_p\) is the minimal polynomial of \(\lambda^p\).

Indeed, \(F_p\equiv F\pmod p\), while the Salem signature ensures that \(F\) and \(F_p\) have no common root.

For the counterexample, at the relevant progression indices one has instead \(F_p=F\), and the determinant vanishes.

Thus the outstanding question is whether the **nonzero Frobenius resultant**, together with (351)–(353) and the exact power relation
\[
X_p^p=\operatorname{Comp}(F_p),
\]
prevents the simultaneous amplification of intermediate minors exhibited by the cyclotomic family.

That is where I would concentrate the next attack. It retains an arithmetic distinction that every countermodel constructed in this round fails.

---

**Assessment.** We have a genuine power saving in the determinant window and an exact progression-basis formulation. We have also identified why a direct proof from the vanishing band and Plücker relations is insufficient. Neither the necessary upper bounds in (354) nor an asymptotic improvement over Dobrowolski has yet been established.

The cloud executor was unavailable during this round, so these are mathematical derivations from the multi-agent work. I have not independently rerun computations or incorporated them into the repository.

---

## 595 · User

Go ahead with the next recommended attack.

---

## 596 · Assistant

I’ll split the next attack across the Frobenius resultant, the rational matrix root \(X_p\), and the exceptional minors. I’ll also check whether the cyclotomic obstruction survives once the resultant is required to be nonzero.

---

## 597 · Assistant

We can now remove the exceptional-minor alternative (344). The argument counts crowded arcs at each conjugate’s own scale, so the full Gram determinant must already be large in the shorter window. A separate calculation shows why the nonzero resultant alone falls short at \(p=2\). I’m checking what survives for odd primes.

---

## 598 · Assistant

The argument now reaches \(N=n(\log n)^\varepsilon\) for every fixed \(\varepsilon>0\). The extra step compares the crowded arcs with determinant growth that has already occurred at shorter lengths. I’ll spell out that comparison and the dependence on \(\varepsilon\), since a uniform bound as \(\varepsilon\to0\) would be a stronger claim.

---

## 599 · Assistant

We made a substantial improvement in the determinant argument. **The exceptional-minor alternative (344) can be eliminated, and the required window can be shortened to \(n(\log n)^\varepsilon\) for every fixed \(\varepsilon>0\).**

The arithmetic attack also produced an exact formula for the local progression indices and the denominators of the Plücker coordinates.

Neither result yet proves an asymptotic improvement over Dobrowolski. However, the first considerably changes the scale at which we need an arithmetic upper bound.

# 1. The main new theorem

Retain the notation
\[
H=\log n,\qquad h=\log H,\qquad L=\log\lambda,
\]
where \(F\) is the minimal polynomial of a Salem number \(\lambda\), of degree \(n\).

Let
\[
V_N=[e_0,Ae_0,\ldots,A^{N-1}e_0],
\qquad
D(N)=\log\det(V_NV_N^*),
\]
where \(A\) is the companion matrix of \(F\).

Recall that \(V_n=I_n\).

### Theorem — propagation to arbitrarily small logarithmic powers

Suppose
\[
L\le C\left(\frac hH\right)^3.
\]

Assuming the previously established Gibbs lower bound (342), for every fixed \(\varepsilon>0\),
\[
\boxed{
D\left(\left\lceil nH^\varepsilon\right\rceil\right)
\gg_{\varepsilon,C} nH.
}
\tag{356}
\]

Consequently, there exists a full-rank integral determinant satisfying
\[
\boxed{
\log|\det(v_{j_1},\ldots,v_{j_n})|
\gg_{\varepsilon,C}n\log n,
\qquad j_i<n(\log n)^\varepsilon.
}
\tag{357}
\]

The progression of the argument is now as follows.

| Result | Required window | Lower bound |
|---|---:|---:|
| Original Gibbs argument | \(nH/h\) | \(D\gg nH\) |
| Previous transfer | \(nH^{1-\delta}\) | Full determinant or exceptional minors |
| **New transfer** | **\(nH^\varepsilon\)** | **\(D\gg nH\)** |

This holds for arbitrarily small fixed positive \(\varepsilon\). The implied constant depends on \(\varepsilon\).

## 2. Proof of the improved transfer

The key is to measure the contribution of crowded arcs using determinant growth that has already occurred at smaller lengths.

Let \(\mu\) be the counting measure of the unit conjugates of \(F\), and write
\[
S_j=\int z^j\,d\mu(z).
\]

We use the existing energy estimate
\[
\sum_{j\le n}\frac{|S_j|^2}{j}\ll nH.
\tag{358}
\]

### Step 1. Assign each exceptional conjugate its own scale

Put \(N=nt\), where \(t\to\infty\).

For each dyadic \(s\ge1\), call a conjugate \(u\) crowded at scale \(s\) if
\[
\mu(B(u,s/n))\ge ats,
\]
where \(a>0\) is a sufficiently small absolute constant.

Let \(q(s)\) count such conjugates.

For every conjugate that is crowded at some scale, choose its largest crowded scale \(s_u\). Select a disjoint collection of the associated arcs by the usual largest-first covering argument.

Denote the selected arcs by \(B_i\), their scales by \(s_i\), and their occupancies by \(b_i\).

Maximality of the selected scales gives
\[
ats_i\le b_i\ll ats_i,
\]
and the covering argument yields
\[
\boxed{
t\sum_{s\text{ dyadic}}s\,q(s)
\ll\sum_i b_i^2.
}
\tag{359}
\]

This removes the need to leave a final exceptional subspace uncontrolled.

### Step 2. Bound the total occupancy

For each selected arc use Fejér kernels of orders
\[
\frac{n}{s_i\sqrt t}
\le J\le
\frac{n}{20s_i}.
\]

The contribution of the conjugates in \(B_i\) to their convolution with the Fejér kernel is \(\gg Jb_i\) on an appropriate arc of length \(\asymp1/J\).

Since \(Jb_i\gg n\sqrt t\), this dominates the mean-density term.

The original arcs \(B_i\) are disjoint. Positivity of the Fejér kernels allows us to sum their squared contributions even when the enlarged arcs overlap.

Integrating over the orders \(J\), using (358), gives
\[
\boxed{
\sum_i b_i^2\ll\frac{nH}{\log t}.
}
\tag{360}
\]

The Blaschke truncation argument from the preceding round, now integrated over all dyadic scales using (359), consequently gives
\[
D(2nt)-D(nt)
\ll\frac{nH}{\log t}+O(nt)+O(nh+ntL).
\tag{361}
\]

The last two real conjugates contribute the final error term.

This already eliminates alternative (344) in the previous theorem.

The next step is what allows us to reach arbitrary \(\varepsilon\).

### Step 3. Recover the occupancy from earlier determinant growth

Fix a large constant \(K\).

Call \(B_i\) good when
\[
\mu\bigl(B(u_i,t^{0.65}s_i/n)\bigr)\le Kb_i.
\]

Call it bad otherwise.

For a bad arc there are at least \(Kb_i\) nearby conjugates in the enlarged arc. Repeating the Fejér calculation with orders between
\[
\frac{n}{s_it^{0.8}}
\quad\text{and}\quad
\frac{n}{20s_it^{0.65}}
\]
gives the stronger estimate
\[
\boxed{
\sum_{\mathrm{bad}}b_i^2
\ll\frac{nH}{K\log t}.
}
\tag{362}
\]

Here the additional factor \(K\) comes from counting the interactions of the \(b_i\) original conjugates with the \(Kb_i\) nearby conjugates.

For the good arcs we can use an exact Cauchy determinant.

Group the good arcs according to their dyadic occupancy
\[
b\le b_i<2b.
\]

For the unit conjugates \(u_1,\ldots,u_m\) belonging to one such group, define
\[
G_x=
\left(
\frac1{1-e^{-2x}u_i\overline{u_j}}
\right)_{i,j=1}^m.
\]

The Cauchy determinant formula gives
\[
\det G_x=
\frac1{(1-e^{-2x})^m}
\prod_{i<j}
\frac{|u_i-u_j|^2}
{|u_i-u_j|^2+4\sinh^2x}.
\tag{363}
\]

Compare the two damping parameters
\[
x_0=\frac{C_1Kb}{n\sqrt t},
\qquad
x_2=\frac{C_1Kb}{nt}.
\]

Every pair belonging to the same selected arc has separation
\[
|u_i-u_j|\ll\frac b{nt}.
\]

Consequently, every such pair contributes \(\gg\log t\) to the logarithm of the determinant ratio. All other pairs contribute nonnegatively.

Thus
\[
\log\frac{\det G_{x_2}}{\det G_{x_0}}
\gg mb\log t.
\tag{364}
\]

The goodness condition allows the damped Gram matrices to be compared with the finite Gram matrices at lengths \(n\sqrt t\) and \(nt\), via the Blaschke tail estimate.

The cost of removing the initial damping is \(O(Kmb)\), which is absorbed by (364) for fixed \(K\) and sufficiently large \(t\).

We obtain two bounds for the generalized logarithmic eigenvalues of this restricted Gram comparison:

- Their sum is \(\gg mb\log t\).
- Each is \(O(Kb\log t)\).

The second bound follows by iterating the weighted Blaschke estimate while halving the damping parameter.

Discard the portions below \(cb\log t\) in the eigenvalue counting integral, with \(c\) sufficiently small. At least half the lower bound remains.

As \(b\) varies dyadically, the intervals
\[
[cb\log t,CKb\log t]
\]
overlap at most \(O(\log(2K))\) times.

Generalized eigenvalue interlacing with the full Gram comparison now gives
\[
\boxed{
\sum_{\mathrm{good}}b_i^2\log t
\ll \log(2K)\,D(nt).
}
\tag{365}
\]

This is the crucial improvement. It replaces the global energy budget by the determinant growth already present at the shorter window.

### Step 4. Propagate the estimate

Combining (359), (362) and (365) yields
\[
\boxed{
D(2nt)-D(nt)
\ll
\frac{\log(2K)D(nt)+nH/K}{\log t}
+O(nt+nh+ntL).
}
\tag{366}
\]

Suppose, towards a contradiction, that for some fixed \(\varepsilon>0\),
\[
D(nH^\varepsilon)=o(nH).
\]

Normalize by \(nH\), and iterate (366) over the dyadic windows between \(H^\varepsilon\) and \(H^{(1+\eta)\varepsilon}\).

The accumulated multiplicative factor is at most
\[
\exp\left(
C_2\log(2K)\log(1+\eta)
\right).
\]

Choose a fixed sufficiently small \(\eta>0\). The additive \(1/K\) contribution then gives
\[
\limsup_{n\to\infty}
\frac{D(nH^{(1+\eta)\varepsilon})}{nH}
\ll K^{-1/2}.
\]

We may now send \(K\to\infty\).

Therefore
\[
D(nH^\varepsilon)=o(nH)
\quad\Longrightarrow\quad
D(nH^{(1+\eta)\varepsilon})=o(nH).
\]

A finite number of iterations reaches the original Gibbs window \(N_0\asymp nH/h\), contradicting (342).

This establishes (356). The full-minor conclusion (357) follows from Cauchy–Binet since
\[
\log\binom{\lceil nH^\varepsilon\rceil}{n}
=O_\varepsilon(nh)=o(nH).
\qquad\square
\]

# 3. The arithmetic attack — exact progression denominators

The other agents investigated the arithmetic structure of the matrices
\[
X_p=Q_p^{-1}AQ_p,
\qquad
Q_p=[v_0,v_p,\ldots,v_{(n-1)p}].
\]

Write
\[
\mathcal O=\mathbb Z[\lambda],\qquad
\mathcal O_p=\mathbb Z[\lambda^p].
\]

For \(a\) coprime to \(p\), define
\[
\mathcal L_j=
\sum_{i=0}^{j-1}\lambda^{ai}\mathcal O_p.
\]

These lattices satisfy
\[
\mathcal O_p=\mathcal L_1
\subseteq\cdots\subseteq
\mathcal L_p=\mathcal O.
\]

Let
\[
w_j=[\mathcal L_{j+1}:\mathcal L_j].
\]

Multiplication by \(\lambda^a\) gives surjections between successive quotient groups. Hence
\[
\boxed{
w_{j+1}\mid w_j,\qquad
\prod_{j=1}^{p-1}w_j=I_p.
}
\tag{367}
\]

Furthermore, the least common denominator of **all minors of all orders** of \(X_p^a\) is precisely
\[
\boxed{
W_a=w_1=[\mathcal O_p+\lambda^a\mathcal O_p:\mathcal O_p].
}
\tag{368}
\]

This follows from the Smith normal form of the matrix
\[
[I_n,X_p^a].
\]

In particular,
\[
W_a\mid I_p\mid W_a^{p-1}.
\]

This improves the previous denominator estimate in (351).

## 4. An exact \(p\)-adic formula

Suppose
\[
F\bmod p=\prod_i f_i^{e_i},
\qquad d_i=\deg f_i,
\]
and assume the tame multiplicity condition
\[
p>2\max_i e_i.
\]

Then the local indices admit the explicit formula
\[
\boxed{
v_p([\mathcal O:\mathcal L_j])
=
\sum_i d_i\sum_{r=0}^{e_i-1}
\left\lfloor\frac rj\right\rfloor.
}
\tag{369}
\]

In particular,
\[
\boxed{
v_p(I_p)=\sum_i d_i\binom{e_i}{2}
}
\tag{370}
\]
and
\[
\boxed{
v_p(W_a)=\sum_i d_i
\left\lfloor\frac{e_i^2}{4}\right\rfloor.
}
\tag{371}
\]

### Proof sketch

Pass to an unramified extension splitting the distinct residue-field roots, and consider a local component of multiplicity \(e\).

Write
\[
\lambda=c(1+t),
\]
where \(c\) is the Teichmüller lift of the corresponding root and \(t^e\in p\mathcal O\).

The element
\[
\beta=\frac{(1+t)^p-1}{p}
\]
is integral under the stated multiplicity condition, and reduces modulo \(p\) to the truncated logarithm \(\log(1+t)\).

The local lattice is generated by
\[
p^k\beta^k(1+t)^{ai},
\qquad 0\le i<j.
\]

The smallest possible \(p\)-adic cost of choosing \(e\) generators is
\[
\sum_{r=0}^{e-1}\left\lfloor\frac rj\right\rfloor.
\]

This cost is attained. After the change of variable \(x=\log(1+t)\), the unscaled generators reduce to
\[
x^k e^{aix}\pmod{x^e}.
\]

Their coefficient matrix for the cheapest \(e\) generators is a confluent Vandermonde matrix at distinct points \(ai\bmod p\). Its determinant is a unit.

Summing over the local components gives (369).

The formulas (370) and (371) follow by taking \(j=1,2\).

### What this tells us

An important distinction emerges.

If \(F\bmod p\) is squarefree, then
\[
v_p(I_p)=v_p(W_a)=0,
\]
even though
\[
p^n\mid\operatorname{Res}(F,F_p).
\]

Thus the Frobenius resultant and the progression denominators measure genuinely different arithmetic phenomena.

In particular, the forced \(p^n\) cannot automatically be converted into a large \(p\)-part of the progression index.

# 5. What the nonzero Frobenius resultant actually gives

Put
\[
g=\frac{F_p-F}{p}\in\mathbb Z[z],
\qquad C_p=X_p^p.
\]

The nonzero resultant implies that both \(g(A)\) and \(g(C_p)\) are invertible over \(\mathbb Q\).

There is an exact identity
\[
\boxed{
g(A)=g(C_p)U_p,
}
\tag{372}
\]
where \(U_p\) is an integral upper unitriangular Toeplitz matrix given by
\[
(U_p)_{ij}
=[z^{j-i}]\frac{F_p(z)}{F(z)}
\quad(j\ge i).
\]

Moreover,
\[
U_p\equiv I\pmod p.
\]

This follows directly by polynomial division. For a polynomial \(r\) of degree below \(n\), the corresponding transformation is
\[
r\longmapsto r+p\,\operatorname{quo}(gr,F).
\]

Consequently, the normalized resultant gives an isomorphism of finite modules
\[
\mathcal O/g(\lambda)\mathcal O
\simeq
\mathcal O_p/g(\lambda^p)\mathcal O_p,
\]
both having cardinality
\[
\frac{|\operatorname{Res}(F,F_p)|}{p^n}.
\]

The difficulty is that the matrix identity itself remains valid when the resultant vanishes. Nonvanishing supplies invertibility and uniqueness, but it does not yet supply the necessary upper bound on the archimedean size of \(U_p\).

# 6. The revised target for improving Dobrowolski

The exceptional-minor condition in (354) is now unnecessary.

Take any sufficiently small fixed \(\varepsilon>0\), and choose a prime
\[
H^\varepsilon\le p\le2H^\varepsilon.
\]

Define
\[
T_p(a)=\log\det\bigl(I+X_p^a(X_p^a)^*\bigr).
\]

The progression argument extends to any generating residue \(a\bmod p\), giving
\[
D(np)\le
2\log I_p+
(p-1)\min_{1\le a<p}T_p(a)
+o(nH).
\tag{373}
\]

Combining this with (356), any hypothetical sequence at the Dobrowolski scale must satisfy
\[
\boxed{
2\log I_p+
(p-1)\min_{1\le a<p}T_p(a)
\gg_{\varepsilon,C}nH.
}
\tag{374}
\]

This holds for every prime in that interval.

Equivalently, every such prime satisfies at least one of
\[
\boxed{\log I_p\gg_{\varepsilon,C}nH}
\tag{375}
\]
or
\[
\boxed{
T_p(a)\gg_{\varepsilon,C}nH^{1-\varepsilon}
\quad\text{for every }1\le a<p.
}
\tag{376}
\]

The latter is particularly restrictive. It requires large mixed Plücker volumes for **every nontrivial power of the same rational matrix root**.

The matrix simultaneously satisfies
\[
X_p^p=C_p,\qquad
X_p^*B_pX_p=B_p,
\]
with \(C_p\) integral companion and \(B_p\) integral alternating, together with the vanishing band and the exact denominator formulas above.

## 7. Which direction I would pursue now

I would concentrate the next effort on the simultaneous amplification in (376).

There is a useful additional structural identity. Let \(S\) be the cyclic shift matrix. Since \(C_p\) differs from \(S\) by rank one and every power of \(X_p\) commutes with \(C_p\),
\[
\boxed{
\operatorname{rank}[S,X_p^a]\le2
\qquad(a\ge1).
}
\tag{377}
\]

Furthermore,
\[
\operatorname{rank}
\left(X_p^p(X_p^p)^*-I\right)\le2.
\tag{378}
\]

Thus the surviving problem is whether a rational matrix with all of the following properties can exhibit (376):

- Its \(p\)-th power is an integral companion matrix.
- Every power has displacement rank at most two relative to the cyclic shift.
- It preserves the alternating form with the wide vanishing band.
- All its exterior powers have the exact arithmetic denominator restrictions in (367)–(371).
- Its spectrum has precisely the Salem signature.
- Every intermediate power has logarithmic Plücker volume of order at least \(nH^{1-\varepsilon}\).

This last formulation appears substantially more rigid than the original problem of bounding isolated minors.

**My assessment:** the determinant propagation theorem (356) is the strongest advance in this round. The arithmetic identities are exact, but we have yet to turn them into an upper bound contradicting (374). That remains the essential missing argument for an asymptotic improvement over Dobrowolski.

These results were derived through the multi-agent mathematical analysis. The cloud executor remains unavailable, so I have not added them to the repository or independently tested the local formulas computationally.

---

## 600 · User

Continue with the multi-agent approach. Let us exploit the displacement rank identities (377)–(378) and the arithmetic denominator restrictions to rule out the simultaneous amplification in (376) and improve Dobrowolski asymptotically.

But more importantly, I don't care about marginal improvement. So far we had more than 10 rounds going almost no where, we need significant gain that can justify further inverstigation.

---

## 601 · Assistant

I’ll treat this as a test of whether the strategy deserves another round. I’ll have separate agents try to prove the upper bound, build counterexamples to it, and audit the earlier transfer theorem. I’ll focus on whether the matrix identities add enough information to rule out simultaneous amplification.

---

## 602 · Assistant

The main obstruction is now concrete. We found integral examples with denominator one in every exterior power where every intermediate power reaches order \(n\log n\), larger than (376) requires. They’re cyclotomic, so I’m checking how much of that behavior persists with nonzero Frobenius resultants and the Salem root pattern.

---

## 603 · Assistant

A second result changes my recommendation. For a broad class of discriminant and Frobenius tests, we can bound the best possible gain at exactly the Dobrowolski scale, even when the tests use arbitrary rational powers and semidefinite weights. I’m checking the scope of that bound so the conclusion stays tied to the inequalities it actually covers.

---

## 604 · Assistant

I agree that we need a decisive result about whether this strategy is worth pursuing. The multi-agent investigation has produced one.

**My recommendation is to stop trying to prove the Salem gap through displacement rank and progression denominators alone.** We have found two substantial mathematical obstructions, including a general limitation on the Dobrowolski method itself.

| Question | Result |
|---|---|
| Can displacement rank prevent simultaneous amplification? | No, even maximal-order amplification is possible. |
| Does imposing denominator one on every exterior power prevent it? | No. |
| Does requiring nonzero Frobenius resultants rescue the matrix argument? | Insufficient without the Salem signature. |
| Can arbitrary rational powers and semidefinite combinations of the standard resultant inequalities improve Dobrowolski asymptotically? | We obtain a general obstruction. |
| Have we proved the unrestricted Salem gap? | No. |

The fourth result is potentially the most significant. It explains a longstanding difficulty with attempts to improve Dobrowolski by optimizing the auxiliary powers.

# 1. Simultaneous amplification can attain its maximum possible order

Recall our notation
\[
Q_p=[v_0,v_p,\ldots,v_{(n-1)p}],
\qquad X_p=Q_p^{-1}AQ_p,
\]
and
\[
T_p(a)=\log\det(I+X_p^a(X_p^a)^*).
\]

The hypothetical Dobrowolski-scale sequence would require
\[
T_p(a)\gg\frac{n\log n}{p}
\tag{376}
\]
for every intermediate power \(1\le a<p\), whenever the progression index is sufficiently small.

We hoped that
\[
\operatorname{rank}[S,X_p^a]\le2,
\qquad
\operatorname{rank}(X_p^p(X_p^p)^*-I)\le2
\]
would prevent this simultaneous behavior.

The opposite is possible.

## Theorem A — maximal simultaneous amplification

Fix \(0<\varepsilon<1\). There exists a sequence of squarefree, reciprocal, monic integral cyclotomic polynomials of degree \(n\to\infty\) such that, simultaneously for every prime
\[
(\log n)^\varepsilon\le p\le2(\log n)^\varepsilon
\]
and every \(1\le a<p\), the following hold.

1. \(I_p=1\).
2. \(X_p\in\mathrm{GL}_n(\mathbb Z)\).
3. Every exterior power of \(X_p\) is integral.
4. The vanishing band and both displacement-rank identities hold.
5. Nevertheless,
\[
\boxed{
T_p(a)\asymp n\log n.
}
\tag{379}
\]

In particular, the lower bound is larger by a factor of order \(p\) than the amplification demanded in (376).

### Construction

Take a large integer \(R\), fix a sufficiently small constant \(\delta>0\), and let
\[
\mathcal P=
\left\{p\text{ prime}:
(\log R)^\varepsilon\le p\le4(\log R)^\varepsilon
\right\}.
\]

Define
\[
F_R(z)=
\prod_{\substack{(1-\delta)R<q\le R\\
(q,\prod_{p\in\mathcal P}p)=1}}
\Phi_q(z).
\tag{380}
\]

The totient summatory estimate gives
\[
n=\deg F_R\asymp_\delta R^2.
\]

For each \(p\in\mathcal P\), raising the roots to their \(p\)-th powers permutes the entire root set.

Therefore
\[
F_p=F_R,\qquad |\det Q_p|=1.
\]

All our arithmetic denominator restrictions are satisfied in their strongest possible form.

### Why the intermediate powers are large

Write \(e(x)=e^{2\pi ix}\).

Consider reduced fractions \(A/b\) with
\[
B\le b<2B,\qquad R^{1/10}\le B\le R^{1/2},
\]
where \(B\) runs through dyadic values.

For each such fraction, take the denominators \(q\) in (380) satisfying
\[
Aq\equiv-1\pmod b.
\]

The corresponding roots have arguments
\[
x_q=\frac Ab+\frac1{bq}.
\]

They form clusters with

- approximately \(\delta R/b\) roots per cluster,
- diameter \(O(\delta/(bR))\),
- separation within a cluster at least \(1/R^2\).

Let \(W\) be the Vandermonde matrix on these powered roots, and write \(Y_a\) for the diagonal matrix corresponding to multiplication by their chosen \(p\)-th inverse branches raised to the \(a\)-th power.

We have
\[
WX_p^a=Y_aW.
\tag{381}
\]

Within each cluster the rows of \(W\) vary analytically and slowly. By polynomial approximation in the progression variable \(q=q_0+br\), a subspace of dimension proportional to the cluster size has exponentially small image under \(W^*\).

The inverse-branch phases behave very differently. Indeed, the original argument is
\[
\frac{x_q+k_q}{p},
\]
where
\[
k_q\equiv-b^{-1}(A+q^{-1})\pmod p.
\]

Consequently the modulation in \(Y_a\) contains the oscillatory factor
\[
e_p(-ab^{-1}q^{-1}).
\]

For every \(a\ne0\bmod p\), this destroys the preceding low-degree approximation on a positive proportion of the available directions.

The resulting singular-value estimate is
\[
\boxed{
\sigma_{\lfloor c_\delta BR\rfloor}(X_p^a)
\ge \exp(c'_\delta R/B).
}
\tag{382}
\]

There is a particularly useful connection with our displacement-rank idea in the proof of (382).

Let \(E\) be the orthogonal projection onto the polynomial vectors of degree below one quarter of the cluster size. If \(S\) is the cyclic shift on that cluster, then
\[
\operatorname{rank}(SES^*-E)\le2.
\]

It follows that each fixed diagonal of \(E\) has bounded total variation. This permits summation by parts against the inverse-branch phases. For fixed nonzero lag \(j\), the relevant complete exponential sum reduces to
\[
\sum_{u\in\mathbb F_p^\times}
e_p(c(u+u^{-1})),
\qquad c\ne0.
\]

Even the elementary fourth-moment estimate \(O(p^{3/4})\) suffices here.

Using the Taylor approximation for \(W\), the resulting phase cancellation gives a positive proportion of directions where \(W^*\) is exponentially small but \(W^*Y_a^*\) is not. Equation (381) then gives (382).

Finally, sum the logarithms of the singular values over disjoint rank intervals corresponding to geometrically separated values of \(B\). Each contributes
\[
\gg (BR)(R/B)=R^2.
\]

There are \(\gg\log R\) such intervals. Hence
\[
T_p(a)\gg R^2\log R\gg n\log n.
\]

The reverse inequality follows by Hadamard applied to the two Vandermonde blocks, together with the integral discriminant lower bound.

This proves the claimed order of magnitude.

### Why this matters

The same low displacement rank that we expected to prevent amplification can be used to establish amplification in this construction.

That is a fairly definitive obstruction to the proposed linear-algebra argument.

# 2. Can the nonzero Frobenius resultant save the argument?

The obvious missing condition from Theorem A is
\[
\operatorname{Res}(F,F_p)\ne0.
\]

There is an interesting exact observation here.

### Lemma

For any odd prime \(p\), if a squarefree integral polynomial \(F\) contains a cyclotomic factor, then at least one of
\[
I_p=0,\qquad \operatorname{Res}(F,F_p)=0
\]
holds.

Indeed, consider a cyclotomic factor \(\Phi_q\).

- If \(p\nmid q\), powering permutes its roots, giving a common factor of \(F\) and \(F_p\).
- If \(p\mid q\), powering identifies distinct primitive \(q\)-th roots, making the progression matrix singular.

Thus the two nonvanishing conditions together genuinely exclude cyclotomic padding.

Unfortunately, they still permit a different obstruction.

## Theorem B — integral countermodels with nonzero Frobenius resultants

Fix a Salem polynomial \(S\), and consider
\[
F_R(z)=
\prod_{\substack{R/2<q\le R\\
(q,\prod_{p\in\mathcal P}p)=1}}
S(z^q).
\tag{383}
\]

Then, simultaneously over the same growing prime interval,

\[
I_p\ne0,\qquad
0\ne\operatorname{Res}(F_R,(F_R)_p)
\equiv0\pmod{p^n},
\]
and the amplification requirement (376) holds for every \(1\le a<p\).

The construction has a useful additional feature. Its house tends to one:
\[
\log\operatorname{house}(F_R)=O(1/R).
\]

The proof replaces the rational clusters from Theorem A by clusters formed from one irrational unit conjugate of \(S\).

If \(e(\theta)\) is such a conjugate, the powered roots include arguments
\[
x_q=\frac Ab+\frac{\{bp\theta\}}{bq},
\]
where
\[
Aq\equiv\lfloor bp\theta\rfloor\pmod b.
\]

Choosing denominators with \(\{bp\theta\}\) in a suitable small fixed interval produces the same clustered Vandermonde phenomenon. The inverse branches separate the corresponding original roots.

Noncollision follows by applying a Galois automorphism sending one of the Salem conjugates to the exterior root. An equality between a powered and an unpowered root would force a relation \(q=pq'\), excluded by the choice of denominators.

**The essential defect of this countermodel is its Mahler measure.**

It has many exterior roots and
\[
\log M(F_R)\asymp R.
\]

It is therefore not a counterexample for Salem numbers.

A separate construction also preserves the exact Salem signature and irreducibility over \(\mathbb Q\), at the Dobrowolski scale, while retaining integrality away from one prime. It uses reciprocal polynomials over \(\mathbb Z[1/2]\) and a Newton-polygon perturbation. The missing \(2\)-adic height in that construction can be arbitrarily large.

Together these examples show precisely where a successful argument would have to operate. It would have to combine **global integrality with the unique exterior conjugate**, rather than either property separately.

---

# 3. A more significant result — a barrier for the Dobrowolski method

This is the result I find most worth preserving from the investigation.

We asked a broader question.

Suppose we allow every positive rational power of a Salem number, arbitrary multiplicities, all prime-power Frobenius congruences, and positive semidefinite combinations of the corresponding inequalities.

Could sufficiently clever optimization yield an asymptotic improvement?

The following argument gives a negative answer for this class of estimates.

## 3.1. The general family of auxiliary polynomials

For coprime positive integers \(a,b\), define
\[
G_{a,b}(z)=F_a(z^b),
\]
where \(F_a\) is the minimal polynomial of \(\lambda^a\).

These polynomials have
\[
\deg G_{a,b}=bn,\qquad
\log M(G_{a,b})=aL.
\]

Thus this family includes the usual integer powers and all rational-power constructions of this form.

There is an exact resultant identity. For
\[
v=(a,b),\qquad w=(c,d),\qquad g=(b,d),
\]
we have
\[
\boxed{
|\operatorname{Res}(G_{a,b},G_{c,d})|
=
|\operatorname{Res}(F_{ad/g},F_{bc/g})|^g.
}
\tag{384}
\]

It follows simply by eliminating the roots of \(z^b=\alpha\) and \(z^d=\beta\).

Distinct reduced rational powers have nonzero resultants in the Salem case.

Moreover, the higher Frobenius congruences give
\[
F_{ip^r}\equiv F_i
\pmod{p^{1+v_p(i)}}.
\]

This can be seen by expressing the coefficients of \(F_i\) as traces of exterior powers of \(A^i\) and applying the prime-power trace congruences.

Consequently
\[
\boxed{
\log|\operatorname{Res}(F_i,F_{ip^r})|
\ge n(1+v_p(i))\log p.
}
\tag{385}
\]

We allow all these gains simultaneously.

## 3.2. The optimization problem

Start with any finite collection of rational powers, with nonnegative weights \(c_{a,b}\). Define
\[
U=\sum_{a,b}a c_{a,b},
\qquad
V=\sum_{a,b}b c_{a,b},
\qquad
S=\sum_{a,b}b c_{a,b}^2.
\]

Let \(\mathcal G\) be the total weighted Frobenius gain obtained from (384)–(385), divided by \(n\), counting each unordered pair once.

The standard discriminant or logarithmic-energy comparison has the general shape
\[
2\mathcal G
\le
2LUV+\text{diagonal cost}.
\tag{386}
\]

After smoothing, the diagonal cost is at least
\[
(H-O(1))S.
\]

The natural ambition would be to find a system of auxiliary powers for which
\[
\frac{2\mathcal G-HS}{2UV}
\]
is asymptotically larger than \((h/H)^3\).

Here is the obstruction.

## Theorem C — universal bound on the Frobenius gain

For every fixed \(\eta>0\), there exists \(C_\eta\) such that every finite system of rational powers and nonnegative weights satisfies
\[
\boxed{
\mathcal G\le
\eta HS+
C_\eta\left(\frac hH\right)^3UV.
}
\tag{387}
\]

The theorem continues to hold for the corresponding positive semidefinite optimization, including nonnegative combinations obtained by aggregating identical resultant terms.

This covers arbitrary choices of auxiliary powers. In particular, it does not prescribe the prime cutoff, the multiplicities, the number of powers or the denominators of the rational exponents.

### Proof of the central estimate

Here is the more general semidefinite formulation.

Let \(\Gamma\) be a positive semidefinite matrix indexed by a finite collection of reduced rational powers. Aggregate its coefficients using the exact identity (384):
\[
\mu_{ij}=
\sum_{\substack{(a,b),(c,d)\\
ad/g=i,\ bc/g=j}}
g\,\Gamma_{(a,b),(c,d)},
\qquad g=(b,d).
\]

Assume \(\mu_{ij}\ge0\), as required to insert the individual resultant lower bounds.

Put
\[
S=\sum_i\mu_{ii},
\qquad
W=\sum_{i,j}i\mu_{ij}.
\]

In the original scalar case \(W=UV\).

The important observation is that even though \(\mu\) itself need not be positive semidefinite, the matrix
\[
\boxed{
\nu_{ij}
=
\sum_{m\mid(i,j)}
\frac{\mu_{i/m,j/m}}m
}
\tag{388}
\]
is positive semidefinite.

Indeed, define
\[
(R_t)_{i,(a,b)}
=b\,\mathbf1_{\{b\mid t,\ i=ta/b\}}.
\]

Then
\[
\nu=\sum_{t\ge1}\frac1t R_t\Gamma R_t^*.
\]

This converts the rational-power problem into one on integer indices without losing the exact resultant identifications.

Now set
\[
B=H^3,\qquad T=H^6,\qquad
P=\kappa\frac{H^2}{h},
\]
where \(\kappa>0\) will be chosen sufficiently small.

The contribution of edges \(i\to ip^r\) with \(ip^r>B\) is bounded by
\[
O\left(\frac h{H^3}\right)W,
\]
since their arithmetic weight is at most \(\log(ip^r)\).

For the remaining edges, harmonic averaging in (388) gives
\[
\sum_{\substack{i\le T\\p^r\le B}}
(1+v_p(i))\log p\,\nu_{i,ip^r}
\ge
3h\left(
\mathcal G-O\left(\frac h{H^3}\right)W
\right).
\tag{389}
\]

On the other hand,
\[
\sum_{i\le H^9}\nu_{ii}
\le (1+9h)S.
\]

Write \(\nu_{ij}=\langle y_i,y_j\rangle\).

Split the prime-power edges into three ranges.

**Small primes, \(p\le H\).** Weighted row and column estimates followed by Cauchy–Schwarz give, after dividing by the harmonic factor in (389),
\[
O(h\sqrt H)\,S=o(HS).
\]

**Intermediate primes, \(H<p\le P\).** The weighted outgoing degree is \(O(P)\), and the incoming weighted degree is \(O(h)\). Their contribution is therefore
\[
O(\sqrt{Ph})S=O(\sqrt\kappa\,H)S.
\]

**Large primes, \(p>P\).** Since \(p^2>B\), only first-power edges remain.

Apply Cauchy–Schwarz to
\[
\sum_i\left\langle
y_i,\sum_{p>P}y_{ip}
\right\rangle.
\]

The diagonal part of the resulting square is controlled by \(O(hS)\).

For distinct primes \(p,p'>P\), the pair
\[
(ip,ip')
\]
determines \(i,p,p'\) uniquely once the common factor is removed. Formula (388), nonnegativity and the definition of \(W\) then bound the off-diagonal contribution by \(O(hW/P)\).

This gives the total estimate
\[
\mathcal G
\ll
(h\sqrt H+\sqrt{Ph})S+
h\sqrt{\frac{SW}{P}}
+\frac h{H^3}W.
\tag{390}
\]

Choose \(\kappa\) sufficiently small in terms of \(\eta\). Young's inequality yields
\[
h\sqrt{\frac{SW}{P}}
\le
\frac{\eta}{2}HS+
O_\eta\left(\frac{h^2}{HP}\right)W.
\]

Finally,
\[
\frac{h^2}{HP}
=\frac1\kappa\frac{h^3}{H^3}.
\]

This proves (387). \(\square\)

## 3.3. Why the exponent three appears inevitably

The theorem gives an explanation for the familiar optimization
\[
P\asymp\frac{(\log n)^2}{\log\log n}.
\]

It arises from two competing contributions in (390):
\[
\sqrt{Ph}\,S
\qquad\text{and}\qquad
h\sqrt{\frac{SW}{P}}.
\]

To keep the first below the diagonal budget \(HS\), one is restricted to
\[
P\lesssim\frac{H^2}{h}.
\]

The second then produces
\[
\frac{h^2}{HP}
\gtrsim\frac{h^3}{H^3}.
\]

Thus the Dobrowolski exponent survives even when the optimization is expanded far beyond the original choice of primes and multiplicities.

The usual prime construction attains this order. The upper bound and the known construction agree asymptotically.

# 4. What this establishes about the unrestricted problem

Theorem C is a limitation on a method. It is not a limitation on the true lower bound for Salem numbers.

Its scope includes:

- arbitrary integer powers;
- arbitrary rational powers \(F_a(z^b)\);
- every prime-power Frobenius edge;
- the stronger \(p\)-adic trace congruence in (385);
- arbitrary nonnegative multiplicities;
- the corresponding semidefinite bounds on the arithmetic gain.

It does **not** exclude improvements that exploit additional information about the resultants, nonlinear relations between determinants, or the full arithmetic of the Salem order.

In particular, it leaves open the possibility that the actual resultant gains are substantially larger than their universal Frobenius lower bounds.

That distinction matters.

# 5. My recommendation for the project

I would now separate the research programme into two questions.

### A. A potentially independent result about Dobrowolski's method

The universal optimization bound (387) deserves a standalone write-up and independent audit. It may be useful even if the Salem conjecture remains unresolved.

I would also check the existing literature carefully before claiming novelty. In particular, the relationship to generalized Dobrowolski auxiliary functions and the optimality of the multiplicity method needs examination.

### B. The unrestricted Salem problem

I would abandon the following as primary approaches:

- optimizing the set of powered polynomials;
- sharpening displacement-rank estimates without a new arithmetic ingredient;
- bounding intermediate exterior volumes using their common denominators alone.

The most promising remaining distinction in the present programme is the **global arithmetic of a single irreducible Salem order**.

For example, the different generator
\[
F'(\lambda)
\]
simultaneously controls the ordinary discriminant, the symplectic pairing, the progression conductor quotients
\[
\frac{F_p'(\lambda^p)}{F'(\lambda)},
\]
and the inverse-different lattice underlying our earlier trace-minimization problem.

None of the countermodels above preserves all those global constraints together with small Mahler measure and the exact Salem signature.

I would return to that arithmetic structure, with a specific requirement that any proposed new input must exclude the countermodels constructed here.

---

**Bottom line.** We have not improved Dobrowolski asymptotically. We have obtained a much stronger explanation of why the current strategy cannot do so using its existing inputs. Of the results in this round, the universal Frobenius optimization barrier is the one I consider most worthy of further investigation.

The cloud executor remains unavailable. These are mathematical derivations from the multi-agent investigation, and they have not yet been incorporated into the repository or subjected to an external literature and proof audit.

---

## 605 · User

Continue with the multi-agent approach. Let us return to the global arithmetic of the Salem order and exploit the different generator and the progression conductor quotients to try to close the unrestricted Salem gap.

---

## 606 · Assistant

I’ll split the work across the different, the progression conductors, and trace minimization. I’ll also check whether the conductor identities give genuinely new constraints once we account for what discriminants and resultants already imply.

---

## 607 · Assistant

The earlier determinant bound has a stronger consequence for the codifferent than we’d used. At the Dobrowolski scale, it forces the sum of absolute conjugates of every nonzero codifferent element to grow at least as a fixed power of the degree. I’m checking how that restriction transfers across orders generated by different powers of \(\lambda\).

---

## 608 · Assistant

We found a way to use the orders together. A denominator that survives several coprime progressions forces a pattern of vanishing sums modulo a prime. I’m checking whether that pattern must double in size with each progression, including at primes where the polynomial has repeated roots.

---

## 609 · Assistant

The joint argument gives an exact divisibility theorem. For \(r\) coprime progressions, the denominator ideal is constrained by all \(2^r-1\) nonempty subsets of those progressions. We also found genuine Salem examples attaining the bound locally. I’m checking the ramified-prime proof and what the theorem implies for small traces.

---

