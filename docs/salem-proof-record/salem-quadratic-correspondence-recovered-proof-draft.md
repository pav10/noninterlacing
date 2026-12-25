# Salem quadratic correspondence: recovered proof draft

Private recovery copy of the latest mathematical write-up in the [original Noninterlacing Codex chat](README.md#source-reference). This preserves the source draft, not an independent verification or a claim that the smallest Salem number problem is solved. The source chat reports that the proof was not saved to the repository.

We have a substantially stronger result for the quadratic case. The multi-agent investigation produced an argument that appears to establish a **uniform gap for sufficiently low-complexity quadratic correspondences**, including genuinely nonsplit ones.

The key is to average the logarithmic potential over the second variable. This allows us to recover the Mahler measure of the bivariate polynomial from its values at the Salem conjugates, even though its specialization can have other noncyclotomic factors.

I give the proof below. I would subject it to another independent audit before treating it as a publishable theorem.

# 1. The quadratic correspondence theorem

Let \(F\) be the minimal polynomial of a Salem number \(\lambda\), with
\[
n=\deg F,\qquad L=\log\lambda,\qquad H=\log n.
\]

Suppose there is a primitive irreducible polynomial
\[
Q(X,Y)=A(X)Y^2+B(X)Y+C(X)\in\mathbb Z[X,Y]
\]
such that
\[
Q(\lambda,\lambda^k)=0,
\qquad \deg_X Q=m.
\]

Write
\[
W=\log M(Q),\qquad W_A=\log M(A),
\]
where \(M(Q)\) is the two-variable Mahler measure.

**Theorem.** Suppose \(k>m\), \(4m<n\), and \(\lambda\le2\). Then
\[
\boxed{
nW\le kW_A+kL+
O\left(
mW+\sqrt{mnW\log n}
+m\log\frac{2}{L}
\right).
}
\tag{525}
\]

In particular, since \(W_A\le W\),
\[
\boxed{
(n-k)W
\le kL+
O\left(
mW+\sqrt{mnW\log n}
+m\log\frac{2}{L}
\right).
}
\tag{526}
\]

There is no bound required on the heights of the coefficients, the multiplicities of the roots of \(A\), or the Mahler measure of the complementary factor of \(Q(X,X^k)\).

We will also prove
\[
\boxed{
W\ge c_2:=\frac{\log(11/4)}{12}
=0.084300\ldots
}
\tag{527}
\]

Consequently, if \(m=o(n/\log n)\) and \(k/n\to\alpha<1\), then
\[
\boxed{
\liminf L\ge \frac{1-\alpha}{\alpha}c_2.
}
\tag{528}
\]

The natural quadratic specialization has \(k\sim n/2\). In this case,

\[
\boxed{\liminf\lambda\ge(11/4)^{1/12}
=1.0879\ldots}
\tag{529}
\]

This is an absolute gap for this class.

| Range of \(k/n\) | Resulting asymptotic lower bound for \(\lambda\) |
|---:|---:|
| \(1/2\) | \(1.0879\) |
| \(3/5\) | \(1.0578\) |
| \(2/3\) | \(1.0431\) |
| \(3/4\) | \(1.0285\) |
| \(9/10\) | \(1.0094\) |

Since \(n\le 2k+m\), the range beginning at \(k/n=1/2\) is precisely the relevant one.

# 2. Reciprocity is automatic

Put
\[
P(X)=Q(X,X^k).
\]

We know that \(F\mid P\). Since \(F\) is reciprocal, both
\[
Q(\lambda,\lambda^k)=0
\]
and
\[
\lambda^{m+2k}Q(\lambda^{-1},\lambda^{-k})=0
\]
hold.

Define
\[
Q^\dagger(X,Y)=X^mY^2Q(X^{-1},Y^{-1}).
\]

The resultant
\[
\operatorname{Res}_Y(Q,Q^\dagger)
\]
has degree at most \(4m<n\) and vanishes at \(\lambda\). It therefore vanishes identically.

Irreducibility gives
\[
Q^\dagger=\pm Q.
\]

In particular, using reversal with respect to degree \(m\),
\[
C=\pm A^*,\qquad B=\pm B^*.
\tag{530}
\]

There is also a useful primitivity consequence. If a prime divided every coefficient of \(A\), it would divide every coefficient of \(C\). Reducing \(F\mid P\) modulo that prime would then give
\[
\overline F\mid X^k\overline B.
\]

Since \(F(0)=1\) and \(\deg B<n\), this forces the prime to divide \(B\) as well. Thus \(A\) is primitive.

# 3. A uniform bivariate Mahler gap

This part has an unexpectedly short proof.

Let \(p\) be a prime and consider
\[
R_p(X)=
\operatorname{Res}_Y
\bigl(Q(X,Y),Q(X^p,Y^p)\bigr).
\]

The Frobenius congruence gives
\[
Q(X^p,Y^p)\equiv Q(X,Y)^p\pmod p.
\]

Subtracting \(Q(X,Y)^p\) from the second resultant entry shows that
\[
p^2\mid R_p(X).
\]

Moreover, \(R_p\ne0\). Otherwise irreducibility would imply
\[
Q(X,Y)\mid Q(X^p,Y^p).
\]

Iterating this divisibility would give
\[
Q(\lambda^{p^j},\lambda^{kp^j})=0
\]
for every \(j\ge0\), making the nonzero polynomial \(P\) vanish at infinitely many distinct points.

Hence
\[
\log M(R_p)\ge2\log p.
\]

On the other hand, factoring the two polynomials in \(Y\) and using
\[
|a^p-b|
\le2\max(1,|a|)^p\max(1,|b|)
\]
gives
\[
\log M(R_p)\le4\log2+2(p+1)W.
\]

Therefore
\[
W\ge\frac{\log p-2\log2}{p+1}.
\]

Taking \(p=11\) proves (527).

This argument also gives a uniform positive bivariate Mahler bound for every fixed \(Y\)-degree \(r\),
\[
\log M(Q)\ge\frac{\log p-r\log2}{p+1},
\qquad p>2^r,
\]
under the same nonvanishing hypothesis.

The remaining difficulty is transferring this lower bound to the Salem factor.

# 4. The averaged logarithmic potential

Define the function on the unit circle
\[
h(z)=\int_{\mathbb T}\log|Q(z,u)|\,dm(u),
\]
where \(dm\) denotes normalized Haar measure.

Its mean is \(W\).

Let \(z_1,\ldots,z_{n-2}\) be the unit-circle conjugates of \(\lambda\).

For each \(z_i\), the polynomial \(Q(z_i,Y)\) has \(z_i^k\) as a root. By reciprocity,
\[
|A(z_i)|=|C(z_i)|.
\]

Since \(A(z_i)\ne0\), its other root also has modulus one.

Jensen's formula now gives the essential identity
\[
\boxed{
h(z_i)=\log|A(z_i)|
\qquad(1\le i\le n-2).
}
\tag{531}
\]

This is where the Salem signature and the quadratic assumption interact. For degree greater than two, one unimodular root and a unimodular product would leave additional roots uncontrolled.

## 4.1. Energy of the averaged root distribution

For each \(u\in\mathbb T\), take the roots \(a_j(u)\) of \(Q(X,u)\) and fold them into the closed disk using
\[
v(a)=
\begin{cases}
a,&|a|\le1,\\
1/\overline a,&|a|>1.
\end{cases}
\]

Let \(\mu\) be the averaged counting measure of these folded roots. Its total mass is \(m\).

Then
\[
h(z)=W+\int\log|1-z\overline v|\,d\mu(v),
\qquad |z|=1.
\]

Write
\[
\mathcal E(\mu)=
\sum_{\ell\ge1}
\frac1\ell
\left|\int v^\ell\,d\mu(v)\right|^2.
\]

**Energy lemma.**
\[
\boxed{\mathcal E(\mu)\le2mW.}
\tag{532}
\]

Indeed,
\[
\mathcal R(u,v)=
\operatorname{Res}_X(Q(X,u),Q(X,v))
\]
is a nonzero integral polynomial in \(u,v\). It is nonzero because \(Q\) has no common factor in \(X\) for independent parameter values.

Its Mahler measure is at least one.

For complex numbers \(a,b\), folding gives
\[
\frac{|a-b|}
{\max(1,|a|)\max(1,|b|)}
\le |1-v(a)\overline{v(b)}|.
\]

Apply this inequality to every pair of roots in the resultant and average over \(u,v\). We obtain
\[
0\le \log M(\mathcal R)
\le2mW-\mathcal E(\mu).
\]

This proves (532).

The argument handles repeated roots and roots lying on the unit circle. Averaging before estimating the energy is crucial.

## 4.2. Sampling at the Salem conjugates

The next estimate is
\[
\boxed{
\sum_{i=1}^{n-2}\log|A(z_i)|
\ge
(n-2)W
-O\left(mW+\sqrt{mnW\log n}\right).
}
\tag{533}
\]

I spell out the near-collision argument, since this is one of the more delicate parts of the proof.

Let \(\nu\) denote the averaged root measure before folding. For each unit conjugate put
\[
R_i=\min\left(\frac1n,
\frac13\min_{j\ne i}|z_i-z_j|\right).
\]

The disks \(B(z_i,R_i)\) are disjoint.

The discriminant bound for \(F\) gives
\[
\sum_i\log\frac1{R_i}=O(n\log n).
\]

Define
\[
J_i=\int\log^+\frac{R_i}{|z_i-a|}\,d\nu(a).
\]

These are the losses caused by exceptional proximity to roots of \(Q(X,u)\).

We claim
\[
\sum_i J_i\ll mW+\sqrt{nm}.
\tag{534}
\]

For each \(i\), choose the largest radius \(s_i\le R_i\) for which the averaged mass inside the disk is at most \(1/2\).

At the smaller radius, Jensen's formula expresses the loss as the average of
\[
J_i(u)=
\int_{\mathbb T}\log|Q(z_i+s_i v,u)|\,dm(v)
-\log|Q(z_i,u)|.
\]

This is nonnegative. It vanishes whenever the disk contains no root of \(Q(X,u)\).

Since \(Q\) has degree two in \(u\), the centered logarithm of \(|Q(x,u)|\), as a function of \(u\), has uniformly bounded \(L^2\) norm. This follows immediately by factoring the quadratic and using the Fourier series of \(\log|1-au|\).

Consequently,
\[
\mathbb E J_i(u)\ll \sqrt{\nu(B(z_i,s_i))}.
\]

Summing and applying Cauchy–Schwarz costs \(O(\sqrt{nm})\).

On the remaining scales, where the mass is at least \(1/2\), use
\[
\nu(B)\le2\nu(B)^2.
\]

Disjointness and integration over the radii bound the total remaining contribution by
\[
2\iint\log^+\frac{2}{n|a-b|}\,d\nu(a)d\nu(b).
\]

The same averaged resultant as in (532), with the kernel smoothed at radius \(1-2/n\), bounds this by
\[
O(mW+m^2/n).
\]

This proves (534).

Finally replace each \(z_i\) by
\[
z_i'=(1-R_i/(2n))z_i.
\]

The discrete energy of the smoothed points is \(O(n\log n)\), by the discriminant and the bound on the radii. The cross-energy with \(\mu\) is at most
\[
\sqrt{O(n\log n)\mathcal E(\mu)}
\ll\sqrt{mnW\log n}.
\]

Returning to the original points costs at most \(\sum_iJ_i+O(m)\). This establishes (533).

# 5. The arithmetic upper bound

We now exploit the quadratic equation itself.

Write
\[
G(X)=X^kB(X)+C(X),
\]
so
\[
P(X)=X^{2k}A(X)+G(X).
\]

At \(\lambda\),
\[
G(\lambda)=-\lambda^{2k}A(\lambda).
\]

The basic idea is to bound the norm of \(A(\lambda)\) by the resultant of \(A\) and \(G\). Two complications arise.

- \(A\) and \(G\) may have common factors.

- \(A(\lambda)\) or \(A(\lambda^{-1})\) may be extraordinarily small.

Both can be handled.

## 5.1. The common factors

Factor
\[
A=D A_0,
\]
where \(D\) contains, with full multiplicity in \(A\), all irreducible factors of \(A\) dividing \(P\).

Then
\[
\gcd(A_0,G)=1.
\]

We first show
\[
\boxed{k\log M(D)\le2mW.}
\tag{535}
\]

For this, define the harmonic extension of \(h\) to the disk by
\[
\Phi(v)=W+\int\log|1-v\overline w|\,d\mu(w).
\]

Since \(\log|A|\le h\) on the circle, the folded potential of \(A\) is bounded above by \(\Phi\).

If \(\nu_A\) is its folded counting measure, integrating this inequality against \(\mu\) gives
\[
mW_A+\int\Phi(v)\,d\nu_A(v)
\le 2mW.
\tag{536}
\]

For every primitive factor \(E\mid A\), subharmonicity gives
\[
\log M\bigl(\operatorname{Res}_X(E,Q(X,Y))\bigr)
\le m\log M(E)+\int\Phi\,d\nu_E.
\]

The resultant is a nonzero integer polynomial, so its logarithmic Mahler measure is nonnegative.

For \(E=D\), every root \(a\) of \(D\) satisfies \(Q(a,a^k)=0\). Hence its resultant contains the corresponding \(k\)-th-power polynomials, with multiplicities. Their combined logarithmic Mahler measure is \(k\log M(D)\).

Combining with (536) proves (535).

Furthermore, apart from a possible monomial factor, \(D\) has no reciprocal pair of roots. Such a pair would force a common zero of \(A,B,C\).

The linear resultant-energy lemma therefore gives
\[
\mathcal E(\nu_D)\le2m\log M(D).
\]

By the usual smoothed energy upper bound,
\[
\sum_i\log|D(z_i)|
\le
(n-2)\log M(D)
+O\left(m+\sqrt{mn\log M(D)\log n}\right).
\]

Because \(k\ge(n-m)/2\), equation (535) allows us to remove \(D\) from (533) at a cost absorbed by the existing error.

Thus
\[
\boxed{
\sum_i\log|A_0(z_i)|
\ge nW-O\left(mW+\sqrt{mnW\log n}\right).
}
\tag{537}
\]

## 5.2. The real embeddings and their cancellation

Put \(t=\lambda^{-1}\) and write
\[
\delta(u,v)=\left|\frac{u-v}{1-u\overline v}\right|.
\]

Define
\[
D_{\rm in}=\prod_{\substack{A_0(a)=0\\|a|<1}}\delta(a,t),
\qquad
D_{\rm out}=\prod_{\substack{A_0(a)=0\\|a|>1}}\delta(v(a),t).
\]

The real pair contributes
\[
\log|A_0(\lambda)A_0(t)|
\ge
\log(D_{\rm in}D_{\rm out})
-O\left(m\log\frac2L\right).
\tag{538}
\]

The product \(D_{\rm in}D_{\rm out}\) may be extremely small. We must retain it.

Let \(\mathcal O\) be the outer function whose boundary modulus is \(e^h\). Thus
\[
\log|\mathcal O(v)|=\Phi(v).
\]

The coefficient estimates for quadratic polynomials give
\[
|A/\mathcal O|,\ |C/\mathcal O|\le1,\qquad
|B/\mathcal O|\le2
\]
in the disk.

For an interior root \(a\) of \(A_0\), Schwarz–Pick applied to \(G/\mathcal O\), together with
\[
G(t)=-t^{2k}A(t),
\]
gives
\[
|G(a)|
\le 7e^{\Phi(a)}\delta(a,t).
\tag{539}
\]

For exterior roots use the reversed polynomial
\[
\widetilde G(X)=X^{k+m}G(1/X).
\]

The corresponding estimate is
\[
\frac{|\widetilde G(v(a))|}{e^{\Phi(v(a))}}
\le
\min\left(3,\,
6\delta(v(a),t)+\lambda^kD_{\rm out}
\right),
\]
up to conjugating the arguments, which leaves the product unchanged.

The elementary product bound
\[
\prod_j\min(3,6d_j+e^u\prod_\ell d_\ell)
\le7^s e^u\prod_jd_j
\]
holds for \(0<d_j\le1\) and \(u\ge0\).

Indeed, putting \(d_j=e^{-b_j}\), its logarithmic excess is bounded by
\[
\sum_j\min\left(b_j,
\left(u-\sum_{\ell\ne j}b_\ell\right)_+\right)\le u.
\]

We conclude that
\[
\begin{aligned}
\log|\operatorname{Res}(A_0,G)|
\le{}&
kW_A+2mW+O(m)+kL\\
&+\log(D_{\rm in}D_{\rm out}).
\end{aligned}
\tag{540}
\]

Here (536) bounds the accumulated outer-function contributions, and the leading coefficient of \(A_0\) is included in its Mahler measure.

Finally,
\[
|N A_0(\lambda)|
\le|\operatorname{Res}(A_0,G)|.
\]

To see this, reduce the Sylvester relations for \(A_0,G\) in
\[
\mathbb Z[\lambda]/A_0(\lambda)\mathbb Z[\lambda].
\]
Both polynomials vanish there, and primitivity of \(A_0\) ensures that the powers represented in the Sylvester matrix generate the quotient.

Combining (537), (538), and (540), the term
\[
\log(D_{\rm in}D_{\rm out})
\]
cancels exactly.

This proves (525).

# 6. Consequences for the unrestricted problem

Using the existing Dobrowolski–Voutier bound,
\[
\log(2/L)=O(\log\log n)
\]
along any hypothetical sequence of Salem numbers tending to one.

Consequently, (526) and \(W\ge c_2\) give the following necessary condition.

**Corollary.** For every fixed \(\varepsilon>0\), if \(\lambda_i\to1\), every genuinely quadratic relation with
\[
k_i\le(1-\varepsilon)n_i
\]
must satisfy
\[
\boxed{
m_i\gg_\varepsilon\frac{n_i}{\log n_i}.
}
\tag{541}
\]

This includes arbitrary coefficient heights and arbitrary complementary factors.

There is also a useful extension beyond the restriction \(k<n\). Retaining \(W_A\) in (525) gives
\[
\boxed{
\frac{kW_A}{nW}
+\frac{kL}{nW}
\ge1-o(1)
}
\tag{542}
\]
whenever \(m=o(n/\log n)\).

For example, if \(A\) is cyclotomic or monomial, \(W_A=0\). Then
\[
kL\ge(c_2-o(1))n.
\]

Thus a monic quadratic correspondence in \(Y\) would improve Dobrowolski asymptotically even for
\[
k=o\left(n\left(\frac{\log n}{\log\log n}\right)^3\right).
\]

## Comparison with our previous results

| Correspondence | Complexity allowed | Gap mechanism |
|---|---:|---|
| Linear, rational Boyd identity | \(o(n/\log n)\) | \(kL\ge (1-o(1))n\log\theta_0\) |
| Quadratic, genuinely nonsplit | \(o(n/\log n)\) | \(kL\ge(n-k)c_2-o(n)\) |
| Quadratic with cyclotomic leading coefficient | \(o(n/\log n)\) | \(kL\ge nc_2-o(n)\) |

Our counterexample from the preceding investigation,
\[
(X^2-4X+1)(X^K-1)^2-X^{K+1},
\]
is now covered. It has \(m=2\), \(k=K\sim n/2\), and its exterior root indeed stays bounded away from one.

# 7. Where I would concentrate the next attack

The main gain here is that we can abandon the requirement that the algebraic correspondence split rationally.

There is now a substantially broader target.

For a hypothetical near-Dobrowolski sequence, construct a nonzero integral relation
\[
\boxed{
A(\lambda)\lambda^{2k}
+B(\lambda)\lambda^k+C(\lambda)=0,
\quad
k\le(1-\varepsilon)n,
\quad
\max(\deg A,\deg B,\deg C)=o(n/\log n).
}
\tag{543}
\]

Factorization reduces this to the linear or quadratic theorem.

The most promising direction, in my view, is to return to the simultaneous short relations and investigate whether they force a **low-degree algebraic correspondence through their common components**, using elimination and the discriminant deficit. In particular, we should examine the geometry of the common zero set of the short relations before attempting to extract a rational parametrization.

There is also a precise arithmetic formulation. A relation (543) exists exactly when the three subspaces
\[
V_m,\qquad \lambda^kV_m,\qquad\lambda^{2k}V_m,
\qquad
V_m=\operatorname{span}_{\mathbb Q}\{1,\lambda,\ldots,\lambda^m\},
\]
fail to have direct sum.

Under a hypothetical sequence approaching one, the theorem above establishes that these spaces must have full combined dimension throughout the indicated range. This gives us a concrete rigidity statement against which to test the progression-order and conductor arguments.

**We have made progress on the transfer problem. The extraction problem remains open.** In particular, we have not established an unrestricted asymptotic improvement to Dobrowolski yet.

The cloud environment still reports a failed provisioning state, so I have not been able to save this proof to the repository or run computational checks. The derivation above is the mathematical result of the multi-agent investigation.
