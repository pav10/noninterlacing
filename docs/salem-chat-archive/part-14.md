# Noninterlacing Codex chat: messages 684–691

[Archive index](README.md)

## 684 · Assistant

We obtained two substantial results from the multi-agent attack. One strengthens the proposed Boyd strategy considerably. The other gives an explicit obstruction to extracting the identity from the short relations.

**The unrestricted asymptotic improvement to Dobrowolski remains open.** However, we can now specify exactly how much complexity an extracted rational function may have, without imposing any bound on its coefficients.

## 1. A height-independent Boyd theorem

Let \(F\) be the minimal polynomial of a Salem number \(\lambda\), and write
\[
n=\deg F,\qquad L=\log\lambda,\qquad
\kappa=1+\log^+\frac{n}{|\operatorname{disc}F|^{1/n}}.
\]

Suppose that we have a nontrivial identity
\[
\lambda^k U(\lambda)=V(\lambda),
\qquad U,V\in\mathbb Z[X],
\qquad \max(\deg U,\deg V)\le m<n/2.
\]

Cancel common factors and remove monomial shifts, absorbing them into \(k\). Write \(W=\log M(U)\) for the resulting numerator.

**Theorem.** For bounded \(\lambda\), we have
\[
\boxed{
nW\le kL+
O\left(mW+\sqrt{mnW\kappa}\right).
}
\tag{512}
\]

The implied constant is absolute when \(\lambda\le 2\). There is no restriction on the coefficient heights of \(U,V\).

In particular, writing \(\theta_0=1.324717957\ldots\) for the plastic number, we obtain
\[
\boxed{
m=o(n/\log n)
\quad\Longrightarrow\quad
kL\ge (1-o(1))n\log\theta_0.
}
\tag{513}
\]

This has three consequences.

| Extracted identity | Consequence |
|---|---|
| \(k=n+o(n)\), \(m=o(n/\log n)\) | \(\lambda\ge\theta_0-o(1)\) |
| \(k=O(n)\), \(m=o(n/\log n)\) | An absolute Salem gap |
| \(k=o(n(\log n/\log\log n)^3)\), \(m=o(n/\log n)\) | An asymptotic improvement to Dobrowolski |

The first conclusion recovers the plastic-number threshold for a considerably more general class of Boyd representations, allowing the auxiliary polynomial to vary with \(n\) and have unbounded height.

### Proof of (512)

**Step 1. Reciprocity forces the Boyd form.**

Evaluating the identity at \(\lambda^{-1}\) and multiplying gives
\[
U(\lambda)U(\lambda^{-1})
=
V(\lambda)V(\lambda^{-1}).
\]

Since \(2m<n\), this is a Laurent polynomial identity. Coprimality then gives, after normalization,
\[
V=\pm U^*,\qquad U^*(X)=X^mU(1/X).
\]

In particular, \(U\) has no roots on the unit circle and no reciprocal irreducible factors. Smyth's theorem yields
\[
W\ge\log\theta_0.
\tag{514}
\]

**Step 2. An arithmetic norm bound.**

The identity gives
\[
\boxed{
|N_{\mathbb Q(\lambda)/\mathbb Q}U(\lambda)|
\le |\operatorname{Res}(U,U^*)|.
}
\tag{515}
\]

Indeed, the Sylvester relations for \(U,U^*\) vanish in
\[
\mathbb Z[\lambda]/U(\lambda)\mathbb Z[\lambda].
\]
The powers of \(\lambda\) occurring in the Sylvester matrix generate this finite quotient. This can be checked modulo each prime using the primitivity of \(U\).

Consequently its cardinality is at most the absolute Sylvester determinant.

**Step 3. The resultant controls a positive logarithmic energy.**

Fold the roots \(u_j\) of \(U\) into the open unit disk by putting
\[
\beta_j=
\begin{cases}
u_j,& |u_j|<1,\\
1/\overline{u_j},& |u_j|>1.
\end{cases}
\]

Define
\[
E_\beta=
\sum_{\ell\ge1}\frac1\ell
\left|\sum_j\beta_j^\ell\right|^2
\]
and
\[
C=
-\sum_{\substack{|u_i|<1\\|u_j|>1}}
\log\left|
\frac{\beta_i-\beta_j}{1-\beta_i\overline{\beta_j}}
\right|\ge0.
\]

Multiplying the linear factors in the resultant gives the exact identity
\[
\boxed{
\log|\operatorname{Res}(U,U^*)|
=2mW-E_\beta-2C.
}
\tag{516}
\]

In particular,
\[
E_\beta+2C\le2mW.
\]

This is where integrality enters decisively. It controls the energy even when the coefficient height of \(U\) is enormous.

**Step 4. Control the unit-circle conjugates.**

Let \(z_1,\ldots,z_{n-2}\) be the unimodular conjugates of \(\lambda\). We obtain
\[
\sum_i\log|U(z_i)|
\ge
(n-2)W
-O\left(m+\sqrt{E_\beta(n\kappa+E_\beta)}\right).
\tag{517}
\]

The delicate point is that a root of \(U\) can be arbitrarily close to a root of \(F\).

To accommodate this, use individual smoothing radii
\[
d_i=\min\left(1,\min_j|z_i-\beta_j|\right),
\qquad
z_i'=(1-d_i/n)z_i.
\]

Replacing \(z_i\) by \(z_i'\) in the logarithmic cross-energy costs \(O(m)\). Cauchy–Schwarz then bounds that cross-energy by
\[
\sqrt{E_\beta E_{z'}}.
\]

We claim
\[
E_{z'}\ll n\kappa+E_\beta.
\]

For the off-diagonal contribution, use
\[
|1-r_ir_jz_i\overline{z_j}|
\ge\sqrt{r_ir_j}|z_i-z_j|
\]
and the discriminant of \(F\).

The diagonal contribution requires controlling
\[
\sum_i\log(1/d_i).
\]

Assign each \(z_i\) to its nearest \(\beta_j\). Within each group, the closest point is controlled by the radial distance of \(\beta_j\) from the circle. Every other point is controlled by its distance from that closest point.

The required truncated logarithmic sums follow from
\[
\left|\frac{1-rw}{1-w}\right|
\ge
\max\left(\sqrt r,\frac{1-r}{|1-w|}\right),
\qquad r=1-\frac1n.
\]

Applied to the unit roots, the resulting bound is \(O(n\kappa)\). Applied to the folded roots, it is \(E_\beta+O(m^2/n)\). This proves (517).

**Step 5. Control the exterior pair.**

Put \(t=\lambda^{-1}\), and use the pseudohyperbolic distance
\[
\delta(a,b)=\left|\frac{a-b}{1-a\overline b}\right|.
\]

The common contribution to \(\log|U(t)|\) and \(\log|U^*(t)|\) is
\[
W+\sum_j\log|1-t\overline{\beta_j}|.
\]

The remaining contributions come from the interior and exterior classes respectively.

The pseudohyperbolic triangle inequality, applied through a folded root closest to \(t\), gives
\[
\max\{\log|U(t)|,\log|U^*(t)|\}
\ge
W+\sum_j\log|1-t\overline{\beta_j}|-C-m\log2.
\]

Moreover,
\[
\left|\sum_j\log|1-t\overline{\beta_j}|\right|
\le
\sqrt{E_\beta\log\frac1{1-t^2}}.
\]

Using the original Boyd identity and the elementary lower bound \(L\ge e^{-O(n)}\) gives
\[
\log|U(\lambda)U(\lambda^{-1})|
\ge
2W-(k-m)L-2C-O(m+\sqrt{nE_\beta}).
\tag{518}
\]

Now combine (515)–(518). The potentially troublesome \(2C\) cancels exactly.

Using \(E_\beta\le2mW\) and (514) proves (512). \(\square\)

---

## 2. A counterexample to automatic Boyd extraction

The second result changes how we should pursue the inverse problem.

Consider the family
\[
\boxed{
F_K(X)=(X^2-4X+1)(X^K-1)^2-X^{K+1}.
}
\tag{519}
\]

It has degree \(n=2K+2\).

### Proposition

For sufficiently large even \(K\), the following hold.

1. \(F_K\) is an irreducible Salem polynomial.
2. Its rotation congruences admit an exceptionally short four-term relation.
3. For every integer
   \[
   D<b\le K^2/1000,\qquad D\le K/100,
   \]
   there is no identity
   \[
   \lambda^b=\frac{P(\lambda)}{Q(\lambda)},
   \qquad \deg P,\deg Q\le D.
   \tag{520}
   \]
   This holds irrespective of coefficient heights.

Thus one can have extremely simple simultaneous rotation relations while every Boyd representation in the relevant exponent range has complexity proportional to the degree.

### Proof of the Salem property

On the circle,
\[
e^{-i(K+1)t}F_K(e^{it})
=
4(4-2\cos t)\sin^2(Kt/2)-1.
\]

At the \(K\)-th roots of unity this equals \(-1\). At the intervening midpoints it is positive.

Hence there are at least \(2K\) distinct unit-circle roots. The remaining two roots are positive and reciprocal, since \(F_K(1)<0\) and the polynomial is reciprocal.

There are no cyclotomic factors. Indeed, a root of unity \(\zeta\) would satisfy
\[
(\zeta+\zeta^{-1}-4)
(\zeta^K+\zeta^{-K}-2)=1.
\]

The first factor has every conjugate of absolute value at least \(2\), so it cannot be an algebraic unit.

Kronecker's theorem now gives irreducibility. The exterior root satisfies
\[
\lambda_K\longrightarrow2+\sqrt3.
\]

### The four-term relation

Let \(Q\mid K\), and retain the off-diagonal algebra from our preceding work, with \(X=\lambda\) and \(Y=XZ\).

Modulo the rotation ideal \(D_Q(Z)\), where
\[
D_Q(Z)=1+Z+\cdots+Z^{Q-1},
\]
we have \(X^K=Y^K=W\).

Equation (519) gives
\[
X+X^{-1}
=
4+\frac{W}{(W-1)^2}
=
Y+Y^{-1}.
\]

Here \(W-1\) is a unit by (519). Consequently
\[
\boxed{
(1-Z)(X^2Z-1)\in D_QB.
}
\tag{521}
\]

This is a ternary relation with exactly four terms, independent of \(K\) and \(Q\).

Its monomial translates already span almost the entire coefficient rectangle as both side lengths grow.

We can also make the rotation quotient nontrivial. For even \(Q\) and odd \(K/Q\), the exact index is
\[
\boxed{
I_Q=4^{Q/2}
\left(\alpha^{Q/2}+\alpha^{-Q/2}\right),
\qquad \alpha+\alpha^{-1}=\frac{15}{4}.
}
\tag{522}
\]

Indeed, \(t=\lambda+\lambda^{-1}\) belongs to \(\mathbb Z[\lambda^Q]\), and the quadratic extension over the trace order gives
\[
I_Q^2=
\left|N\frac{\lambda^{2Q}-1}{\lambda^2-1}\right|.
\]

At \(x^Q=1\), the relevant resultant factors have modulus one. At \(x^Q=-1\), equation (519) becomes \(4x^2-15x+4\), giving (522).

When \(2Q\mid K\), the same calculation instead gives \(I_Q=1\).

### Why no low-degree rational identity exists

Write
\[
A(X)=X^2-4X+1.
\]

Equation (519) gives the quadratic relation
\[
W+W^{-1}=2+\frac{X}{A(X)},
\qquad W=\lambda^K.
\tag{523}
\]

Suppose (520) holds. Dirichlet approximation supplies integers
\[
1\le j\le8,\qquad jb=uK+v,\qquad |v|\le K/8.
\]

Thus
\[
W^u=\lambda^{-v}\left(\frac{P(\lambda)}{Q(\lambda)}\right)^j.
\]

The rational function on the right has degree at most \(8D+K/8\).

Let \(C_u\) denote the monic Chebyshev polynomial characterized by
\[
C_u(w+w^{-1})=w^u+w^{-u}.
\]

Taking the quadratic norm in (523) and clearing denominators produces a polynomial vanishing at \(\lambda\), of degree at most
\[
2(8D+K/8)+2u<n.
\]

It must therefore vanish identically.

But the discriminant of the quadratic equation (523) is
\[
\frac{X(4A(X)+X)}{A(X)^2},
\]
which has a simple zero at \(X=0\). The quadratic extension of \(\mathbb Q(X)\) is genuinely nonsplit.

Its nontrivial automorphism sends \(W\) to \(W^{-1}\). Hence \(W^u\) cannot be rational for \(u>0\).

When \(u=0\), the identity would force the rational function \(P/Q\) to be a constant multiple of \(X^b\), contradicting \(b>D\).

This proves the proposition. \(\square\)

The example stays away from \(1\), so it leaves the small-Mahler-measure problem open. It does establish that the short rotation relations alone cannot force the desired rational identity.

---

## 3. What the counterexample suggests we should extract

There is a particularly useful feature of (519). Although its rational Boyd complexity is linear in \(n\), it has the fixed-complexity **quadratic** identity
\[
A(X)W^2-(2A(X)+X)W+A(X)=0.
\]

This suggests broadening the inverse problem to
\[
\boxed{
\sum_{j=0}^{r}U_j(\lambda)\lambda^{jk}=0,
\qquad
r=O(1),\qquad
\max_j\deg U_j=o(n/\log n).
}
\tag{524}
\]

The distinction is important. A short relation can encode a finite algebraic correspondence with several branches. Extracting a single rational function requires proving that the correspondence splits.

The counterexample demonstrates that splitting need not happen.

For (524), there is a separate possible source of a Mahler-measure gap. A genuinely noncyclotomic two-variable polynomial
\[
\mathcal P(X,Y)=\sum_{j=0}^{r}U_j(X)Y^j
\]
has a two-variable Mahler measure, and its specializations \(\mathcal P(X,X^k)\) fall within the scope of Boyd–Lawton-type arguments.

Two substantial problems remain here.

- We need a quantitative specialization estimate uniform in the growing \(X\)-degree and coefficient heights.
- We need the Mahler measure to be carried by the Salem factor \(F\). Other irreducible factors of the specialization may carry it instead.

The argument in §1 resolves precisely this second problem in the linear case \(r=1\), through the arithmetic norm of \(U(\lambda)\).

**My recommendation is to attack the quadratic case \(r=2\) next**, using the resultant and folded-root energy argument behind (512). It is the first case that includes the obstruction we have just constructed. A successful extension would allow us to pursue algebraic correspondences directly, without having to force their rational splitting.

The genuinely missing step for the unrestricted problem remains the extraction of such a bounded-degree correspondence using the small-\(L\) and discriminant hypotheses simultaneously.

The cloud workspace failed to provision this turn, so these results were derived in the multi-agent discussion and have not yet been added to the repository.

---

## 685 · User

Go ahead and attack the quadratic case r=2.

---

## 686 · Assistant

I’ll work on the quadratic case in parallel, focusing on whether a low-degree correspondence forces the Salem factor itself to carry a positive share of the Mahler measure. I’ll also check the previous counterexample against any proposed bound.

---

## 687 · Assistant

The quadratic case now has a promising substitute for the linear resultant. Averaging over the second variable gives an energy bound, and at every unit-circle conjugate that average equals the log of the leading coefficient exactly. I’m checking the two places where a proof could lose the gain, namely near-collisions of roots and the two real embeddings.

---

## 688 · Assistant

We now have a candidate proof for every fixed \(k/n\le 1-\varepsilon\), which includes the natural quadratic range \(k\sim n/2\). The key cancellation comes from evaluating the same auxiliary function at the real Salem root and at nearby roots of the leading coefficient. I’m auditing the proof for shared factors and nonmonic coefficients.

---

## 689 · User

Continue

---

## 690 · Assistant

The shared-factor check closes a gap in the argument. If an irreducible factor of the leading coefficient also divides the specialization, a separate resultant bounds its Mahler measure, including repeated copies. The resulting bound gives \(\liminf\lambda\ge(11/4)^{1/12}\) when \(k\sim n/2\) and \(m=o(n/\log n)\). I’m writing out the proof with the precise range of exponents.

---

## 691 · Assistant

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

---

