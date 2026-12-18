# Noninterlacing Codex chat: messages 654–683

[Archive index](README.md)

## 654 · Assistant

The multi-agent investigation produced a fairly decisive answer about the amplified determinant. We obtained **a sharp obstruction to improving Dobrowolski using the forced Frobenius congruences, an arithmetic family exhibiting that obstruction, and a genuine improvement when the Galois action has suitable structure.**

The unrestricted improvement remains open.

I would now abandon the optimization of the ordinary powered determinant. We can prove that considerably more general choices of powers and multiplicities cannot improve its asymptotic performance using the presently available universal divisibility estimates.

There is, however, a more promising determinant using selected conjugates. I explain it below.

## 1. The exact ceiling of the Frobenius determinant

Let \(\lambda\) be a Salem number of degree \(n\), with minimal polynomial \(F\). Write

\[
H=\log n,\qquad h=\log H,\qquad L=\log\lambda.
\]

Let \(F_a\) denote the minimal polynomial of \(\lambda^a\). Recall that \(\deg F_a=n\) for every positive integer \(a\).

The previous investigation established the simultaneous divisibility

\[
v_p\operatorname{Res}(F_a,F_{ap^j})
\ge n(1+v_p(a))
\qquad(j\ge1).
\]

This includes the higher-depth gain from repeated applications of Frobenius.

Define the symmetric matrix \(K\), with zero diagonal, by

\[
K(a,b)=
\begin{cases}
(1+v_p(a))\log p,&b=ap^j,\quad j\ge1,\\
(1+v_p(b))\log p,&a=bp^j,\quad j\ge1,\\
0,&\text{otherwise}.
\end{cases}
\]

For arbitrary finitely supported multiplicities \(r_a\ge0\), put

\[
R=\sum_a r_a,\qquad
M=\sum_a ar_a,\qquad
D=\sum_a r_a^2.
\]

The ordinary confluent Vandermonde argument gives, for integer multiplicities,

\[
\sum_{a,b}K(a,b)r_ar_b
\le (H+\log R)D+2LRM.
\tag{461}
\]

The question was whether the simultaneous interaction between the different residue characteristics could produce a substantially better choice of \(r\).

We can now solve that optimization asymptotically.

### Theorem 1. Sharp Frobenius ceiling

As \(H\to\infty\),

\[
\boxed{
\sup_{\substack{r\ge0\\r\ne0}}
\frac{\displaystyle
\sum_{a,b}K(a,b)r_ar_b-HD}
{2RM}
=
\left(\frac94+o(1)\right)
\left(\frac hH\right)^3.
}
\tag{462}
\]

The supremum is over **all** finitely supported nonnegative real multiplicities, with no restriction on the powers used.

Thus the following freedoms together still reproduce the classical \(9/4\) asymptotic constant.

- Arbitrarily many prime characteristics.
- Arbitrarily high prime powers.
- Composite exponents involving many small primes.
- Different multiplicities at every exponent.
- The enhanced \(p\)-adic depth at previously powered roots.
- Real-valued multiplicity optimization.

The \(9/4\) lower construction is classical, associated with Louboutin's refinement. The important conclusion here is the matching upper bound for this enlarged optimization problem.

### Proof

We work with the half-numerator

\[
\mathcal Q=
\sum_{a<b}K(a,b)r_ar_b-\frac H2D.
\]

**Step 1. Large powers are negligible.**

Since \(K(a,b)\le\log b\) for \(a<b\),

\[
\sum_{\substack{a<b\\b>H^3}}K(a,b)r_ar_b
\le
\frac{3h}{H^3}RM
=o\left(\left(\frac hH\right)^3RM\right).
\]

We may therefore restrict attention to \(a,b\le H^3\).

**Step 2. Small primes contribute a negligible operator.**

Orient each edge from \(a\) to \(ap^j\).

For \(p\le H^{3/2}\), the maximum weighted outgoing row sum is

\[
O(H^{3/2}h^2),
\]

and the maximum weighted incoming column sum is \(O(h^2)\).

Consequently, the operator norm of this part is bounded by

\[
O(H^{3/4}h^2)=o(H).
\]

Its entire quadratic contribution can be absorbed into \(o(H)D\).

**Step 3. The remaining graph is a disjoint union of stars.**

Suppose

\[
p>H^{3/2},\qquad ap^j\le H^3.
\]

Then necessarily

\[
j=1,\qquad a<H^{3/2},\qquad p\nmid a.
\]

Moreover, no integer \(b\le H^3\) has two prime divisors exceeding \(H^{3/2}\).

Every remaining child therefore has a unique parent. The parent cannot itself be a child.

This is where the attempted multi-prime amplification collapses. All the interactions between successive large-prime multiplications disappear at the height scale relevant to Dobrowolski.

Primes \(p>H^2\) can also be discarded by Young's inequality. Their contribution is at most

\[
o(H)D+
o\left(\left(\frac hH\right)^3RM\right).
\]

Indeed, on each star, writing \(x\) for the parent weight and \(S\) for the sum of the weights of such children,

\[
3hxS
\le \delta Hx^2+
O\left(\frac{h^2}{\delta H}\right)S^2,
\]

and \(RM\) dominates the sum of \(H^2S^2\) over these stars. Take \(\delta=h^{-1/2}\).

**Step 4. Optimize an individual star.**

Write \(x\) for its parent multiplicity and \(Sw_p\) for its child multiplicities, where

\[
\sum_p w_p=1.
\]

The relevant numerator is at most

\[
2hxS-\frac{(1-o(1))H}{2}
\left(x^2+S^2\sum_p w_p^2\right).
\]

Optimizing over \(x\) gives

\[
\frac{h^2}{H}S^2
\left(
2+o(1)
-(1-o(1))\frac{H^2}{2h^2}\sum_p w_p^2
\right).
\]

Set

\[
N=\frac{H^2}{2h^2},\qquad
Y=\frac{H^2}{h}.
\]

For every fixed \(c>0\), completing squares gives

\[
N\sum_p w_p^2+c\sum_p\frac pYw_p
\ge
2\sqrt c-
\frac1{4N}\sum_p
\left(2\sqrt c-c\frac pY\right)_+^2.
\]

The prime number theorem evaluates the right-hand side as

\[
\frac43\sqrt c+o(1).
\]

Taking \(c>9/4\) makes this greater than \(2\).

Summing over the disjoint stars and using

\[
RM\ge\sum_{\text{stars}}S^2\sum_p pw_p
\]

proves the required upper bound.

**Step 5. Sharpness.**

Take only the parent \(a=1\), with weight \(2h/H\), and prime children with normalized weights proportional to

\[
\left(3-\frac94\frac pY\right)_+.
\]

The prime number theorem gives

\[
N\sum_p w_p^2\longrightarrow1,
\qquad
\frac1Y\sum_p pw_p\longrightarrow\frac49.
\]

This attains the constant \(9/4\). Multiplying the weights by \(H^4\) and rounding gives integer multiplicities with \(\log R=o(H)\).

∎

### Consequence

Even replacing the diagonal cost \(H\) by \(H-O(\log a)\) throughout does not change the leading answer.

This excludes a substantial collection of possible improvements to the determinant method.

---

## 2. Can actual Salem polynomials have essentially no additional interaction?

Theorem 1 concerns the universally guaranteed valuations. Actual resultants can have much larger valuations.

We therefore investigated whether the Salem signature and irreducibility might force enough additional simultaneous divisibility to escape (462).

There is a fairly strong obstruction.

### Theorem 2. Simultaneous minimality in a genuine Salem family

Consider

\[
A(X)=X^3-X-1,\qquad B(X)=A^*(X)=1-X^2-X^3,
\]

and

\[
P_k(X)=X^kA(X)-B(X).
\]

Let \(F_k\) be its Salem factor, of degree \(n=k+O(1)\), and let \(F_{k,a}\) be the minimal polynomial of the \(a\)-th power of its Salem root.

There is a density-one set of integers \(k\) for which, simultaneously for every

\[
p,a,b\le n^{1/1000},\qquad a>b,
\]

we have

\[
\boxed{
v_p\operatorname{Res}(F_{k,a},F_{k,b})
=
n(1+v_p(b))
\mathbf1_{\{a/b=p^j,\ j\ge1\}}
+O(n^{1/3}).
}
\tag{463}
\]

Furthermore, writing

\[
I_a=[\mathbb Z[\lambda_k]:\mathbb Z[\lambda_k^a]],
\]

we have simultaneously

\[
v_p(I_a)=O(n^{1/3})
\tag{464}
\]

and

\[
v_p(\operatorname{disc}F_k)=O(\log_p n).
\tag{465}
\]

The powers and primes in this statement range much farther than the polylogarithmic ranges used in Dobrowolski's argument.

Two independent agents obtained the cross-resultant construction. A separate argument handles the original discriminant.

### 2.1. Why the cross-resultants simplify

Put

\[
R(X)=\frac{B(X)}{A(X)}.
\]

Every root \(\alpha\) of \(F_k\) satisfies the exact equation

\[
\alpha^k=R(\alpha).
\tag{466}
\]

Also,

\[
\operatorname{Res}(A,B)=\pm1,
\]

so \(A(\alpha)\) is a unit.

Fix \(a>b\) and write

\[
g=(a,b),\qquad r=a/g,\qquad s=b/g.
\]

For each \(\zeta^g=1\), choose \(\kappa\) with \(\kappa^s=\zeta\). If \(\xi^s=\alpha\), the points

\[
y=\kappa\xi^r
\]

parametrize the solutions of \(y^b=\alpha^a\).

Define

\[
\begin{aligned}
J_\kappa(X)
={}&\kappa^{ks}B(X^s)^r A(\kappa X^r)^s\\
&-A(X^s)^rB(\kappa X^r)^s.
\end{aligned}
\tag{467}
\]

Its degree is at most \(6rs\). Its dependence on \(k\) is periodic modulo the order of \(\kappa\).

At \(\xi^s=\alpha\), equation (466) gives

\[
J_\kappa(\xi)
=A(\alpha)^r
\left(
(y^kA(y))^s-B(y)^s
\right).
\]

Therefore

\[
v_pF_k(y)\le v_pJ_\kappa(\xi).
\]

We have reduced the interaction of two degree-\(n\) polynomials to the evaluation of a polynomial of degree \(O(ab)\).

### 2.2. The exact forced contribution

Write \(c_p(J)\) for the minimum valuation of the coefficients of \(J\).

The exact identity

\[
\sum_{\xi:F_k(\xi^s)=0}v_pJ_\kappa(\xi)
=
ns\,c_p(J_\kappa)
+
\sum_{\substack{\gamma:J_\kappa(\gamma)=0\\v_p(\gamma)=0}}
v_pF_k(\gamma^s)
\tag{468}
\]

follows by factoring \(J_\kappa\) over a \(p\)-adic algebraic closure and applying Gauss's lemma.

The first term is the common coefficient divisibility.

Here the special feature of the plastic polynomial is

\[
R(X)=-1+X+O(X^2).
\]

Comparing the first nonconstant terms in the corresponding rational-function identity modulo \(p\) shows that positive content is possible only when

\[
r=p^j,\qquad s=1,\qquad \kappa\equiv1\pmod{\mathfrak p}.
\]

In that case,

\[
c_p(J_\kappa)=
\begin{cases}
1,&\kappa=1,\\
v_p(1-\kappa),&\kappa\ne1
\text{ of }p\text{-power order}.
\end{cases}
\]

For example, the upper bound \(1\) follows from the coefficient of \(X^{p^{j-1}}\) in \(R(X)^{p^j}\), which has valuation exactly \(1\). For \(v_p(1-\kappa)<1\), comparing the constant and \(X^{p^j}\) coefficients gives the sharper value.

Summing over the roots of unity gives precisely

\[
n(1+v_p(g))
\]

in the prime-power case and zero otherwise.

Thus the main term in (463) is exactly the forced Frobenius term of Theorem 1.

### 2.3. Why the remaining valuations are simultaneously small

This uses an arithmetic separation argument reminiscent of Silverman's supergap mechanism.

Take \(N\le k<2N\) and \(M=(3N)^{1/1000}\).

All the auxiliary polynomials (467) for \(a,b,p\le M\), including every possible residue class of \(k\), produce at most \(O(M^7)\) relevant choices of a prime and algebraic point

\[
x=\gamma^s.
\]

The degrees and logarithmic heights of these points are bounded polynomially in \(M\). Crude estimates suffice,

\[
[\mathbb Q(x):\mathbb Q](1+h(x))\ll M^6.
\]

Suppose first that \(x\) is not torsion and two integers \(k,\ell\) satisfy

\[
v_pF_k(x)\log p>T,\qquad
v_pF_\ell(x)\log p>T.
\]

Since \(F_k\mid P_k\), and \(A(x),B(x)\) are units whenever these valuations are positive, it follows that

\[
v_p(x^{k-\ell}-1)\log p>T.
\]

The elementary norm bound gives

\[
T\ll M^6|k-\ell|.
\]

Hence these exceptional integers are separated by

\[
|k-\ell|\gg T/M^6.
\]

For torsion \(x\), the same required bound follows by evaluating \(P_k(x)\) or its first nonzero derivative when \(P_k(x)=0\). The degree of \(x\) is much smaller than \(n\), so \(F_k(x)\ne0\).

Taking \(T=N^{1/4}\), the union of the exceptional sets has cardinality at most

\[
O\left(M^7+N^{3/4}M^{13}\right)=o(N).
\]

Outside that set, the second term in (468), summed over the relevant roots of unity, is \(O(M^3N^{1/4})\). This proves the error bound in (463).

The matching lower bound follows from

\[
F_{k,bp^j}\equiv F_{k,b}
\pmod{p^{1+v_p(b)}}.
\]

The same argument with \(r=s=1\) and \(\kappa\ne1\), using

\[
a^nI_a^2
=
\left|
\prod_{\substack{\zeta^a=1\\\zeta\ne1}}
\prod_{F_k(\alpha)=0}F_k(\zeta\alpha)
\right|,
\]

gives (464).

### 2.4. Controlling the original discriminant

There is an additional issue here. The original discriminant could itself provide a hidden gain at all these characteristics.

Define

\[
D_k(X)=kA(X)B(X)+X(A'(X)B(X)-A(X)B'(X)).
\]

The identity

\[
XA P_k'=D_k+(kA+XA')P_k
\]

reduces the discriminant calculation to a polynomial of degree at most six.

Put

\[
\mathcal K(X)=X\left(\frac{B'}B-\frac{A'}A\right).
\]

Every relevant critical point \(\gamma\) satisfies

\[
\mathcal K(\gamma)=k.
\]

If \(v_p(\operatorname{disc}F_k)>6T\), Gauss's lemma gives such a \(\gamma\) with

\[
v_pP_k(\gamma)>T,\qquad
v_pP_k'(\gamma)>T.
\]

Here \(A(\gamma)\) and \(B(\gamma)\) are units.

The following counting argument controls this uniformly. Set

\[
m=\lceil10\log_p M\rceil,\qquad
T=3\log_p(2N).
\]

Exclude the \(k\) lying within \(p\)-adic depth \(m\) of the values of \(\mathcal K\) at the roots of its derivative numerator and at the relevant Teichmüller lifts multiplied by \(p^4\)-th roots of unity. There are \(O(p^5)\) such centres.

For the remaining \(k\), the associated \(\gamma\) satisfies

\[
v_p\mathcal K'(\gamma)<12m
\]

and, for \(v_p(k-\ell)\ge4\),

\[
v_p(\gamma^{k-\ell}-1)
\le v_p(k-\ell)+m.
\tag{469}
\]

The second estimate follows from the elementary lifting-the-exponent calculation after four \(p\)-power iterations. The local degree of \(\gamma\) is at most six.

Partition the remaining \(k\) according to \(k\bmod p^{84m}\) and the nearby root of the corresponding degree-six polynomial \(D_r\).

Two exceptional integers \(k,\ell\) in the same cell would have respective critical points \(\gamma,\delta\) with

\[
\tau=v_p(\gamma-\delta)\ge14m.
\]

Taylor expansion of \(\mathcal K\) yields

\[
v_p(k-\ell)<\tau+12m.
\]

On the other hand, the simultaneous near-vanishing of \(P_\ell\) and \(P_\ell'\) at \(\delta\) gives

\[
v_p(\gamma^{k-\ell}-1)\ge\min(T,2\tau),
\]

contradicting (469).

Each cell therefore contains at most one exceptional integer. The total number excluded over every \(p\le M\) is

\[
O(N/M^4+M^6+M^{925})=o(N).
\]

This proves (465).

Finally, the Salem-family assertions follow from the unit-circle equation \(z^k=B(z)/A(z)\). Its winding number gives \(k+1\) simple unit roots for sufficiently large \(k\), with the remaining reciprocal pair converging to the plastic number and its inverse. The cyclotomic factors have bounded total degree. For a torsion root \(\zeta\) of order \(m\), applying the Galois automorphism \(\zeta\mapsto\zeta^q\) for the least prime \(q\nmid m\) gives

\[
R(\zeta^q)=R(\zeta)^q,
\]

so \(\varphi(m)\le6q=O(\log m)\). Thus \(m\) is absolutely bounded.

∎

### What this establishes

For this density-one family, the *total* additional normalized contribution from all the primes and powers in the indicated range is negligible, even when the diagonal discriminants are included.

Consequently, a universal theorem forcing substantial additional interaction between residue characteristics cannot follow merely from irreducibility, the Salem signature and bounded Mahler measure.

There is an essential caveat.

\[
\lambda_k\longrightarrow1.324717957\ldots
\]

These examples approach the plastic number. They leave open a mechanism specific to \(\lambda\to1\).

That distinction is crucial for our problem.

---

## 3. A positive result from selecting individual conjugates

The previous determinant uses all \(n\) conjugates with identical multiplicities.

One of the agents found a way to break this symmetry. This gives an actual improvement over Dobrowolski in a class of growing-degree extensions.

### Theorem 3. Relative Frobenius amplification

Let \(K\subseteq\mathbb Q(\lambda)\) be a Galois subfield, and put

\[
D=[K:\mathbb Q],\qquad
J=\max_{\sigma\in\operatorname{Gal}(K/\mathbb Q)}
|\operatorname{Cl}(\sigma)|.
\]

Then, for bounded Salem numbers of sufficiently large degree,

\[
\boxed{
\log\lambda\gg
\frac{D}{J^3}
\left(\frac{\log\log n}{\log n}\right)^3.
}
\tag{470}
\]

In particular, this improves Dobrowolski asymptotically whenever

\[
D/J^3\longrightarrow\infty.
\]

The abelian case gives the particularly transparent factor \(D\).

### Proof

Partition the conjugates of \(\lambda\) into blocks of size

\[
m=n/D
\]

according to their restrictions to \(K\).

Choose one parent block \(B\).

For each prime \(p\) unramified in \(K\), consider the possible images of \(B\) under inverse Frobenius elements. These form a collection of at most \(J\) blocks.

Use the following rows in a confluent determinant.

- Every element of \(B\), with multiplicity \(x\).
- Every \(p\)-th power of an element of any of those at most \(J\) blocks, with multiplicity one.

At every prime above \(p\), one of the chosen blocks has Frobenius image equal to \(B\).

Writing

\[
F_B(X)=\prod_{\alpha\in B}(X-\alpha),
\]

the coefficients of the corresponding block polynomials are related by the Frobenius map modulo \(p\). Since \(K\) is unramified at \(p\),

\[
v_p F_B(\alpha^p)\ge1
\]

for every \(\alpha\) in that particular block.

This remains valid even when the polynomial \(F\) has repeated roots modulo \(p\).

The resulting contribution is at least \(mx\log p\).

Now take the field norm of the determinant. The archimedean estimate improves because the unique exterior conjugate occurs in only a proportion \(1/D\) of the conjugates of a selected block.

If \(c_p\le J\) denotes the number of child blocks, we obtain

\[
\begin{aligned}
x\sum_{p\le P}^{*}\log p
\le{}&
\frac{\log N}{2}
\left(x^2+\sum_{p\le P}^{*}c_p\right)\\
&+\frac LD
\left(x+\sum_{p\le P}^{*}c_p\right)
\left(x+\sum_{p\le P}^{*}pc_p\right),
\end{aligned}
\tag{471}
\]

where \(N=m(x+\sum c_p)\) and stars omit primes ramified in \(K\).

The omitted primes are inexpensive. Every ramified rational prime contributes at least \(D/2\) to the valuation of the discriminant of \(K\). Hence

\[
\sum_{p\text{ ramified in }K}\log p
\le 2H+4L,
\]

using the tower discriminant formula and

\[
|\operatorname{disc}F|\le n^ne^{2nL}.
\]

Choose

\[
P=CJ\frac{H^2}{h},\qquad
x=\left\lfloor\frac P{8H}\right\rfloor
\]

with \(C\) a sufficiently large absolute constant.

The prime number theorem then gives

\[
\sum_{p\le P}^{*}\log p\ge P/2,
\qquad
\log N\le3H
\]

for sufficiently large \(n\).

After absorbing the first term on the right of (471), we get

\[
\frac{P^2}{H}
\ll
\frac LD\frac{J^2P^3}{(\log P)^2}.
\]

Consequently,

\[
L\gg
\frac{D(\log P)^2}{J^2HP}
\gg
\frac D{J^3}\frac{h^3}{H^3}.
\]

∎

This is a mechanism by which the interaction of several residue characteristics can produce a genuine asymptotic improvement. It uses the same small collection of parent conjugates across many primes.

The missing ingredient in the unrestricted case is that sufficiently large Galois subfields with small conjugacy classes need not exist.

## 4. The more general arithmetic mechanism

The subfield argument is a special case of a formulation that does not require a Galois subfield.

Let \(G\) act on the roots of \(F\). At an unramified prime \(p\), let \(\sigma_p\) be a Frobenius element and define the doubly stochastic matrix

\[
P_p=
\frac1{|G|}\sum_{\tau\in G}
\tau^{-1}\sigma_p\tau,
\]

using permutation matrices.

Choose any subset \(A\) of the conjugates, of cardinality \(m\), and define

\[
q_p=P_p\mathbf1_A,
\qquad
c_p(A)=\frac{\|q_p\|_2^2}{m}.
\]

We have

\[
\frac mn\le c_p(A)\le1.
\]

The endpoints correspond to complete mixing and perfect preservation of a small subset.

Using parent multiplicity \(X\) on \(A\) and child multiplicities proportional to \(q_p(i)\log p\), the normed determinant gives

\[
\boxed{
\begin{aligned}
\sum_{p\le P}c_p(A)(\log p)^2
\le{}&J_0^2+\frac{J_0\vartheta(P)}X\\
&+\frac{2LmJ_0}{n}
\left(1+\frac{\vartheta(P)}{J_0}\right)
\left(1+\frac{P\vartheta(P)}{J_0}\right),
\end{aligned}}
\tag{472}
\]

where the sum may be restricted to any collection of unramified primes,

\[
\vartheta(P)=\sum_{p\le P}\log p,\qquad
J_0=\max\{1,\log(Xm(1+\vartheta(P)))\}.
\]

The inequality follows by taking integer multiplicities

\[
r_{p,i}=
\left\lfloor
\frac{Xq_p(i)\log p}{J_0}
\right\rfloor
\]

and completing squares in the determinant estimate. The rounding error is bounded using \(\sum_iq_p(i)=m\).

In particular, if there exist sets \(A\) with \(m=o(n)\) for which the average \(c_p(A)\) stays bounded below over an appropriate positive proportion of primes near \(CH^2/h\), then

\[
L\gg\frac nm\left(\frac hH\right)^3.
\tag{473}
\]

This would give the desired asymptotic improvement.

## 5. The exact obstruction to this new mechanism

Unfortunately, generic Galois groups can defeat this form of amplification.

Suppose the Galois action on the \(d=n/2\) reciprocal pairs is doubly transitive.

On the space of reciprocal pairs, the conjugacy-averaged Frobenius operator then has the form

\[
P_p=t_pI+(1-t_p)\frac{\mathbf1\mathbf1^T}{d},
\]

where

\[
t_p=\frac{\#\operatorname{Fix}(\sigma_p)-1}{d-1}.
\]

For a subset of \(k\) reciprocal pairs, direct calculation gives

\[
c_p(A)=t_p^2+(1-t_p^2)\frac kd.
\tag{474}
\]

If Frobenius has exactly one fixed pair, then \(t_p=0\), and

\[
c_p(A)=\frac kd
\]

for **every** choice of \(A\).

Even a Frobenius element acting as a full \(d\)-cycle gives essentially the same answer.

Thus selecting individual conjugates supplies a gain only when the relevant Frobenius actions fail to mix sufficiently.

The Salem signature alone does not exclude doubly transitive trace Galois groups.

## 6. Assessment and recommendation

The results of this round are substantially different in strength.

| Result | Status | Consequence |
|---|---|---|
| Arbitrary powers and multiplicities | Sharp asymptotic upper bound | Forced Frobenius gains stop at \(9/4\) |
| Additional interactions at polynomially many primes | Explicit Salem-family obstruction | Bounded height and Salem signature do not force large extra gains |
| Galois subfield amplification | Proved | Improvement by \(D/J^3\) |
| Selected conjugate determinant | Proved | Improvement under collective Frobenius concentration |
| Unrestricted asymptotic improvement | Open | Generic mixing remains possible |

The first two results give a reason to stop optimizing the scalar determinant. The third and fourth identify a mathematically different source of improvement.

**My recommendation is to attack the Galois-mixing case directly.** In particular, the next question should concern the compatibility of three simultaneous conditions along a hypothetical sequence near Dobrowolski's lower bound,

\[
\begin{cases}
\log\lambda=O((h/H)^3),\\[2mm]
\log|\operatorname{disc}F|\le (1-\kappa)nH,\\[2mm]
\text{strong Frobenius mixing across the relevant primes}.
\end{cases}
\]

The discriminant deficit in the second line is already forced by the original amplified determinant for some fixed \(\kappa>0\) depending on the assumed constant. The third line is what allows the new determinant to fail.

An argument showing that these conditions cannot coexist would improve Dobrowolski asymptotically in the unrestricted Salem case. The plastic-family obstruction does not settle their compatibility, since its exterior root stays away from \(1\).

I would focus the next multi-agent effort on that incompatibility, particularly the relationship between the discriminant deficit, inertia, and the permutation representation on conjugates.

The cloud environment failed to provision during this round, so the proofs above were developed and cross-checked in the conversation. I have not added them to the repository or run a computational verification there.

---

## 655 · User

Continue with your recommendations.

---

## 656 · Assistant

I’ll focus on whether a low discriminant and strong Frobenius mixing can coexist at the height scale in question. I’ll have separate agents try to prove an incompatibility and construct examples that test its limits.

---

## 657 · Assistant

The first checks point to a limitation. At small primes, a nearly uniform Frobenius action can leave very little signal in any chosen subset of conjugates. I’m checking whether the low discriminant forces a different signal, either across many powered polynomials or through the ramified primes.

---

## 658 · Assistant

I found a way to isolate what selecting individual conjugates can add when the trace Galois group is doubly transitive. The extra terms come from a root being matched to itself or its inverse. Each such match contributes to a cyclic resultant \(D_{p^j-1}\) or \(D_{p^j+1}\). I’m checking whether combining many weak matches can outperform the strongest single test.

---

## 659 · Assistant

The reduction now works for arbitrary powers and multiplicities in the normalized Frobenius argument. It narrows any possible improvement to one prime power between \(n/(\log n)^5\) and \(n(\log n)^4\). I also checked a separate result for the smaller powers used in Dobrowolski’s argument. There, even the full resultant valuations give essentially no advantage from selecting individual conjugates.

---

## 660 · Assistant

The proof check passed for the reduction to one prime power. It also gives a concrete test for ordinary primes near \(n\), counting roots of \(F\bmod p\) in the multiplicative group of the prime field and in the norm-one group of its quadratic extension. I’ll include the threshold and the limitation that keeps this from proving the unrestricted bound.

---

## 661 · Assistant

We made progress on the interaction between the discriminant deficit and Frobenius mixing. The result is somewhat unexpected.

**In the doubly transitive case, the determinant using individually selected conjugates essentially reduces to the ordinary determinant and a single cyclic-resultant test.** This remains true when the multiplicities and powers are chosen arbitrarily.

We also obtained a stronger necessary condition on the discriminants of the powered polynomials. A hypothetical sequence attaining the order of Dobrowolski's bound must have a substantial discriminant deficit simultaneously at many prime powers of its generating Salem number.

These results narrow the unrestricted problem. They do not yet improve Dobrowolski asymptotically in the unrestricted case.

## 1. Simultaneously small discriminants are compulsory

Continue with the notation

\[
n=\deg F,\qquad H=\log n,\qquad h=\log H,
\qquad L=\log\lambda.
\]

Write

\[
\Delta_a=|\operatorname{disc}F_a|,
\qquad
E_a=H-\frac{\log\Delta_a}{n}.
\]

Suppose that, for some fixed \(C\),

\[
L\le C\left(\frac hH\right)^3.
\tag{475}
\]

Previously, we established that this forces \(E_1\gg_C H\). We can now extend that observation to almost all the prime children of the determinant.

### Theorem 4. Simultaneous discriminant deficit

There exists \(c=c(C)>0\) such that, setting

\[
P=c\frac{H^2}{h},
\]

we have

\[
\boxed{
\sum_{P/2<p\le P}
\frac{1}{\max(1,E_p)+10h}
\ll_C \frac{H}{h^2}.
}
\tag{476}
\]

In particular, for every fixed \(\varepsilon>0\), there exists \(\kappa=\kappa(C,\varepsilon)>0\) such that at least a proportion \(1-\varepsilon\) of the primes in this interval satisfy

\[
\boxed{
\Delta_p^{1/n}\le n^{1-\kappa}.
}
\tag{477}
\]

This is an unrestricted result. There is no assumption on the Galois group.

### Proof

Put \(B_a=\max(1,E_a)+10h\). Take the parent polynomial \(F\) with multiplicity \(r_1\), and children \(F_p\) with multiplicities \(r_p\).

Retaining the actual discriminants in the confluent determinant and using the Frobenius divisibility gives

\[
2\sum_p x_p\log p
\le
B_1+\sum_p B_px_p^2+
2L\left(1+\sum_p x_p\right)
\left(1+P\sum_p x_p\right)+o(1),
\tag{478}
\]

where \(x_p=r_p/r_1\). We may take \(r_1=\lceil H^3\rceil\) and round the desired ratios. The \(10h\) allowance absorbs the additional logarithmic determinant cost.

Set

\[
A=\sum_{P/2<p\le P}\frac{\log^2p}{B_p}.
\]

Suppose \(A>4H\). Choose

\[
x_p=\frac{4H}{A}\frac{\log p}{B_p}.
\]

Then

\[
2\sum_p x_p\log p=8H,
\]

whereas

\[
\sum_p B_px_p^2=\frac{16H^2}{A}<4H.
\]

Moreover,

\[
\sum_p x_p\ll H/h.
\]

The entire height contribution in (478) is therefore

\[
O\left(LP\frac{H^2}{h^2}\right)
=O(CcH).
\]

Choosing \(c\) sufficiently small contradicts (478), since \(B_1\le H+10h\).

Thus \(A\le4H+o(H)\). Since \(\log p\sim2h\), this proves (476). The prime number theorem and Markov's inequality give (477). ∎

### Why this matters

A counterexample to an asymptotic improvement would have to exhibit an unusual phenomenon across approximately

\[
\frac{(\log n)^2}{(\log\log n)^2}
\]

different generators of the same field.

For almost all those \(p\),

\[
\mathbb Z[\lambda^p]\subseteq\mathbb Z[\lambda]
\]

would have comparatively small polynomial discriminant, even though its generator has exponentially enlarged exterior conjugate \(\lambda^p\).

Recall the exact identity

\[
\Delta_p=\Delta_1 I_p^2,
\qquad
I_p=[\mathbb Z[\lambda]:\mathbb Z[\lambda^p]].
\]

Consequently, a theorem forcing large power indices on a positive proportion of these primes would now suffice for an asymptotic improvement.

---

## 2. A stronger obstruction in the highly mixing case

The next result addresses the main recommendation from the previous round.

Let the conjugates of \(\lambda\) be

\[
\alpha_1,\ldots,\alpha_n,
\]

organized into reciprocal pairs. Let \(G\) be the Galois group of the splitting field.

Assume that the action of \(G\) on the \(d=n/2\) reciprocal pairs is doubly transitive.

This includes the natural generic situation where the trace polynomial has symmetric or alternating Galois group.

### Lemma 5. There are exactly three types of ordered pairs

For sufficiently large \(d\), the action on ordered pairs of roots has three orbits:

1. \((\alpha,\alpha)\).
2. \((\alpha,\alpha^{-1})\).
3. \((\alpha,\beta)\) with \(\beta\notin\{\alpha,\alpha^{-1}\}\).

**Proof.**

Complex conjugation fixes the real reciprocal pair and exchanges the two members of every other reciprocal pair.

Its Galois conjugates therefore give permutations that exchange all pairs except a specified one.

Multiplying two such permutations exchanges precisely two specified pairs. The group consequently contains all even sign changes.

Together with double transitivity on reciprocal pairs, this gives the assertion. ∎

This elementary fact has a powerful consequence. After taking the field norm of any determinant, there is essentially no freedom left to distinguish two unrelated conjugates.

The only additional freedom concerns a root and its own inverse.

---

## 3. Even the full local valuations give little benefit at ordinary powers

Define

\[
C_{ab}=
\begin{cases}
n^{-1}\log|\operatorname{Res}(F_a,F_b)|,&a\ne b,\\[1mm]
n^{-1}\log\Delta_a,&a=b.
\end{cases}
\]

Here we use the entire resultant, including every extra prime divisor and every higher valuation.

For a cutoff \(X\), consider the relaxed scalar optimization

\[
\mathcal B_{\rm sc}(X)=
\sup_{u_a\ge0}
\frac{\displaystyle
\sum_{a,b\le X}C_{ab}u_au_b-H\sum_{a\le X}u_a^2}
{\displaystyle
2\left(\sum_a u_a\right)\left(\sum_a au_a\right)}.
\tag{479}
\]

Now allow separate integer multiplicities \(r_{a,i}\) on every conjugate \(\alpha_i^a\). Let \(\mathcal B_{\rm sel}(X)\) denote the best lower bound resulting from the corresponding normed determinants, using the usual Hadamard estimate and all actual finite-place valuations.

### Theorem 6. Collapse of conjugate selection

Suppose \(L\le1\) and the trace Galois action is doubly transitive. For every fixed \(\varepsilon>0\), uniformly for

\[
X\le n^{1/3-\varepsilon},
\]

we have

\[
\boxed{
\mathcal B_{\rm sel}(X)
\le
\frac{n}{n-2}
\max(0,\mathcal B_{\rm sc}(X))
+
o\left(\left(\frac hH\right)^3\right).
}
\tag{480}
\]

In particular, this covers every fixed polylogarithmic range of powers.

The scalar side is deliberately relaxed by dropping its additional multiplicity entropy. The comparison therefore concerns what extra information can be obtained from selecting individual conjugates.

### Proof

Write

\[
U_a=\sum_i r_{a,i},\qquad
N=\sum_a U_a,\qquad
M=\sum_a aU_a,
\qquad
D=\sum_{a,i}r_{a,i}^2.
\]

By Lemma 5, the averaged total logarithmic valuation for an unrelated pair of roots at exponents \(a,b\) is at most

\[
\frac{C_{ab}}{n-2}.
\]

Indeed, there are \(n(n-2)\) ordered unrelated pairs, and their total logarithmic valuation is bounded by \(nC_{ab}\).

The two exceptional types have exact averaged logarithmic valuations

\[
\frac1n\log D_{|a-b|},
\qquad
\frac1n\log D_{a+b},
\]

where

\[
D_m=|N_{\mathbb Q(\lambda)/\mathbb Q}(1-\lambda^m)|.
\]

For \(m\le2X\), the cyclic-resultant estimate proved in the next section gives

\[
\frac{\log D_m}{n}
\ll
\sqrt{\frac{(H+X)H}{n}}.
\]

Each exceptional row has at most \(2X\) possible partners. Hence the exceptional part of the quadratic form is bounded by

\[
O\left(
X\sqrt{\frac{(H+X)H}{n}}
\right)D.
\]

For \(X\le n^{1/3-\varepsilon}\), this is \(o(H^{-A})D\) for every fixed \(A\).

The remaining determinant entropy satisfies

\[
D\log N\ge \frac Hn\sum_a U_a^2.
\tag{481}
\]

For \(N\ge n\), this follows immediately from Cauchy–Schwarz. For \(2\le N<n\), use \(D\ge N\), \(\sum U_a^2\le N^2\), and \(\log N/N\ge\log n/n\).

Combining these estimates gives (480). ∎

**This is a significant limitation.** Even if we compute every additional local valuation exactly, the highly transitive case forces us back to correlations between entire powered polynomials throughout the range ordinarily relevant to Dobrowolski's argument.

We must examine whether much larger powers offer a way around this.

---

## 4. Large powers reduce to one cyclic resultant

The following quantitative estimate will be useful.

### Lemma 7. A single cyclic resultant gives a height bound

Define

\[
\Phi(x)=\min\left\{x,\frac{x^2}{\log(e+1/x)}\right\},
\qquad \Phi(0)=0.
\]

Then, uniformly for all positive integers \(m\),

\[
\boxed{
n\Phi\left(\frac{\log D_m}{n}\right)
\ll H+mL.
}
\tag{482}
\]

### Proof

Take the ordinary roots of \(F_m\), together with the point \(1\) repeated with multiplicity \(r\), where \(1\le r\le n\).

The confluent Vandermonde determinant is divisible in absolute norm by \(D_m^r\). Hadamard's inequality gives

\[
r\log D_m
\ll
n(H+mL)+r^2\log(en/r).
\tag{483}
\]

The refined logarithmic factor comes from the binomial bounds for the derivative rows at \(1\).

Write \(z=\log D_m/n\). When \(0<z\le1\), choose

\[
r\asymp\frac{nz}{\log(e+1/z)}
\]

with a sufficiently small implied constant. If this choice falls below one, the desired bound is immediate.

When \(z>1\), choose a sufficiently small fixed multiple of \(n\).

Substitution into (483) proves (482). ∎

We can now handle arbitrary prime powers simultaneously.

### Theorem 8. Reduction to a single splitting event

For \(q=p^j\), fix a \(p\)-adic embedding of the splitting field and define

\[
s_q=\frac{\log p}{n}
\sum_{i=1}^{n}
\left[
\min(1,v_p(\alpha_i^{q-1}-1))
+
\min(1,v_p(\alpha_i^{q+1}-1))
\right].
\tag{484}
\]

This measures how much of the root set is fixed or inverted by the \(q\)-power map modulo \(p\), including fractional depths at ramified primes.

Put

\[
B_0=\left(\frac hH\right)^3,
\qquad
\mathcal U=
\max_{\substack{q=p^j\\ n/H^5\le q\le nH^4}}
\frac nq\Phi(s_q).
\tag{485}
\]

For a doubly transitive trace Galois action, the best determinant bound using arbitrary individual conjugates, arbitrary powers and the normalized Frobenius matches satisfies

\[
\boxed{
\mathcal B_{\rm Frob}\ll B_0+\mathcal U.
}
\tag{486}
\]

Moreover,

\[
\boxed{
\mathcal U\ll L+\frac{H^6}{n}.
}
\tag{487}
\]

The normalized matches in this theorem have total mass one per root. Extra valuation mass beyond those matches remains available to other arguments.

The important consequence is that **if this class of determinants improves Dobrowolski asymptotically, a single prime power already provides an asymptotic improvement through its cyclic resultant.**

There is no need to accumulate many weak exceptional splitting events.

### Proof outline with the quantitative estimates

Let \(q=p^j\). Consider the matrix with entries

\[
\min(1,v_p(\alpha_i^q-\alpha_k)).
\]

Its row sums are at least one, since

\[
F(\alpha_i^q)\equiv F(\alpha_i)^q\equiv0\pmod p.
\]

After Galois averaging, the row and column sums are constant. Divide by that common sum to obtain a doubly stochastic matrix of guaranteed matches.

At powers \(a\) and \(aq\), the valuation of each match increases by the factor \(1+v_p(a)\), using the elementary lifting inequality.

Lemma 5 separates the unrelated pairs from the fixed and inverted ones.

The unrelated part is bounded by the scalar Frobenius optimization of Theorem 1. The exceptional part has weight at most

\[
w_{a,q}=(1+v_p(a))s_q.
\]

We divide the analysis into three ranges.

#### Small prime powers

Let \(d_p=v_p(\Delta_1)\). The discriminant controls the exceptional mass through

\[
\frac{ns_q}{\log p}
\ll q+\sqrt{q\,d_p}.
\tag{488}
\]

To prove this, group the roots by their reductions satisfying \(u^{q-1}=1\) or \(u^{q+1}=1\). There are at most \(2q\) groups.

If two roots have respective depths \(v_i,v_j\le1\) relative to the same Teichmüller lift, their mutual distance has valuation at least

\[
\min(v_i,v_j)\ge v_iv_j.
\]

Summing within groups and applying Cauchy–Schwarz proves (488).

For \(q\le X=n/H^5\), the contribution from the square-root term has maximum squared weighted row norm

\[
\ll \frac{H^2X}{n^2}\sum_p d_p
\ll\frac{H^3X}{n},
\]

using

\[
\sum_p d_p\log p=\log\Delta_1\le nH+2nL.
\]

Each column has \(O(H)\) incoming prime-power edges, so the resulting operator norm is

\[
O\left(H^2\sqrt{X/n}\right)=O(H^{-1/2}).
\]

It can therefore be absorbed into the determinant entropy.

The \(q\)-term in (488) is even simpler. For \(b=aq\),

\[
\frac{Hq}{n}
\le
H^{-3/2}a^{-1/2}\sqrt{\frac bn}.
\]

Cauchy–Schwarz absorbs this at a height cost \(O(H^{-3})=o(B_0)\).

#### Very large prime powers

Since every normalized weight is at most \(\log b\), the contribution from \(b>nH^4\) is bounded by

\[
n\sup_{b>nH^4}\frac{\log b}{b}
=O(H^{-3})
\]

in the resulting lower bound for \(L\).

#### Intermediate prime powers

It remains to consider

\[
n/H^5\le q\le nH^4.
\]

By the definition of \(\mathcal U\), when \(s_q\ge1\) the contribution is bounded directly by \(O(\mathcal U b/n)\).

For \(s_q<1\), discard weights \(w_{a,q}\le\eta/N\), for a small fixed \(\eta>0\). Their total cost is absorbed by the entropy.

The remaining weights satisfy

\[
w_{a,q}
\ll_\eta
a^{-1/4}
\sqrt{\frac{\mathcal U b\log N}{n}}.
\tag{489}
\]

Here the factor \(a^{-1/4}\) absorbs the extra \(p\)-adic lifting depth and the logarithmic factor in \(\Phi\).

The decisive elementary estimate is

\[
\boxed{
\sum_{\substack{aq=b\\q=p^j}}a^{-1/2}\ll1
}
\tag{490}
\]

uniformly in \(b\).

Indeed, writing \(\omega(b)\) for the number of distinct prime factors,

\[
\sum_{\substack{aq=b\\q=p^j}}a^{-1/2}
\le
\frac1{1-2^{-1/2}}
\sum_{p\mid b}\sqrt{\frac{p^{v_p(b)}}b}
\ll
\omega(b)2^{-(\omega(b)-1)/2}.
\]

Consequently, a Cauchy–Schwarz estimate over the incoming edges bounds their quadratic contribution by

\[
O_\eta\left(
\sqrt{
\frac{\mathcal U\log N}{n}
NMD}
\right).
\]

Young's inequality absorbs this into

\[
\varepsilon D\log N+
O_{\eta,\varepsilon}\left(\frac{\mathcal U NM}{n}\right).
\]

Applying the sharp scalar ceiling to the remaining unrelated pairs proves (486).

Finally,

\[
s_q\le\frac{\log D_{q-1}+\log D_{q+1}}n.
\]

Lemma 7 gives

\[
n\Phi(s_q)\ll H+qL.
\]

Since \(q\ge n/H^5\), this proves (487). ∎

---

## 5. An explicit necessary condition at primes near the degree

The preceding calculation gives a concrete arithmetic theorem.

Let \(p\asymp n\) be a prime at which \(F\bmod p\) is squarefree. Define

\[
m_p=
\#\left\{
u:F(u)=0,\quad
u^{p-1}=1\ \text{or}\ u^{p+1}=1
\right\}
\]

over the algebraic closure of \(\mathbb F_p\).

Equivalently, \(m_p\) counts roots belonging to

\[
\mathbb F_p^\times
\quad\text{or}\quad
\ker\left(
N_{\mathbb F_{p^2}/\mathbb F_p}
\right).
\]

Every such root supplies a full unit of valuation in (484).

### Corollary

Under the near-Dobrowolski hypothesis (475),

\[
\boxed{
m_p\ll_C
n\frac{(\log\log n)^2}{(\log n)^{5/2}}
\qquad(p\asymp n).
}
\tag{491}
\]

Indeed, (482) implies

\[
\Phi\left(\frac{m_p\log p}{n}\right)
\ll_C \frac{h^3}{H^3},
\]

which yields (491).

Conversely, an asymptotic violation of (491) along a sequence of Salem numbers would give an asymptotic improvement over Dobrowolski along that sequence.

The scale is interesting. The relevant prime characteristics have moved from approximately

\[
\frac{(\log n)^2}{\log\log n}
\]

to approximately \(n\).

There is a genuine distinction between these mechanisms.

| Mechanism | Relevant scale | What supplies the gain |
|---|---:|---|
| Classical Frobenius determinant | \(p\asymp H^2/h\) | Universal congruences |
| Powered discriminant improvement | \(p\asymp H^2/h\) | Large progression indices |
| Exceptional Frobenius splitting | \(p^j=n(\log n)^{O(1)}\) | Fixed or inverted conjugates |
| Individual conjugate selection | All powers | Reduces to the preceding mechanisms in the mixing case |

For a generic polynomial with a large Galois group, the number of fixed roots of a typical Frobenius element is expected to be of constant order. Thus an argument forcing the violation of (491) would require a very strong arithmetic consequence of small height.

## 6. What remains of the proposed strategy

We now know substantially more about the hypothetical case

\[
L=O\left(\left(\frac{\log\log n}{\log n}\right)^3\right).
\]

It must satisfy all of the following.

1. The original polynomial discriminant has a power-saving deficit.
   \[
   \Delta_1^{1/n}\le n^{1-\kappa}.
   \]

2. Almost all prime children in a suitable interval have analogous deficits, by Theorem 4.

3. Every intermediate prime-power splitting event satisfies the restriction from Theorem 8.

4. In the doubly transitive case, arbitrary individual selections of conjugates cannot yield a further asymptotic gain from the normalized Frobenius information.

5. Even the complete local valuations at polylogarithmic powers reduce to the scalar resultant problem under that Galois hypothesis.

The multi-agent investigation also examined Artin conductors and explicit-formula inequalities. We found no contradiction between the available conductor bounds and strong Frobenius mixing. Those inequalities permit permutation representations with highly dispersed Frobenius actions and comparatively small normalized conductor.

## 7. My recommendation

**I would now move away from the Galois-mixing attack and concentrate on Theorem 4.**

The most promising remaining target is a simultaneous lower bound for the progression indices

\[
I_p=[\mathbb Z[\lambda]:\mathbb Z[\lambda^p]].
\]

The key advantage is that these are indices of actual suborders inside one fixed order. They are coupled through the same algebraic integer and its different.

For example, define

\[
\delta_p=\frac{F_p'(\lambda^p)}{F'(\lambda)}
\in\mathbb Z[\lambda].
\]

Then

\[
|N(\delta_p)|=I_p^2,
\]

and the different and codifferent identities give

\[
\delta_p\mathbb Z[\lambda]\subseteq
\mathbb Z[\lambda^p].
\]

These identities hold simultaneously for every prime \(p\).

The target I would attack next is whether so many small-index progression orders can coexist inside a monogenic Salem order with a large discriminant deficit. In particular, the products, intersections, and conductor ideals of the orders

\[
\mathbb Z[\lambda^p],
\qquad P/2<p\le P,
\]

retain arithmetic information that has been discarded by the scalar determinant.

That is where I see the best remaining prospect for an unrestricted asymptotic improvement. The current results give a rigorous reason to stop the previous optimization and a specific arithmetic phenomenon to investigate.

The cloud environment still reports a startup failure, so this round's proofs were developed and independently checked in the conversation. They have not been added to the repository.

---

## 662 · User

Continue with the multi-agent approach. Let us exploit the intersections and conductor ideals of the progression orders to obtain simultaneous lower bounds for the indices I_p and improve Dobrowolski asymptotically in the unrestricted case.

---

## 663 · Assistant

I’ll split the work across the conductor identities, the size of intersections, and the archimedean estimates needed to turn an index bound into an improvement over Dobrowolski. I’ll also check whether the proposed target is strong enough for that last step.

---

## 664 · Assistant

Two agents independently found that a common fractional codifferent element forces divisibility by every nonempty subset of the chosen primes. That makes its denominator exponentially expensive. I’m checking whether the cost is higher still when the same residue classes have to support all those constraints.

---

## 665 · Assistant

I’ve found a way to test the size of the required index gains on a genuine Salem family. It separates the contribution of each divisor of a composite exponent. That distinction matters because a large total index can come entirely from smaller powers. The family approaches the plastic number, so it tests the argument away from \(1\).

---

## 666 · Assistant

The family gives a stronger result than an index estimate alone. For distinct sufficiently large primes, I can bound how much their conductor ideals overlap. This makes the logarithm of the intersection index nearly additive. I’m checking the proof at primes where the orders have bad reduction, and whether the estimates hold for every large family member.

---

## 667 · Assistant

The checks gave two useful refinements. A standard bound for linear forms in logarithms removes the exceptional family members from the index estimate. An entropy argument also bounds how much the individual indices can overlap in an arbitrary Salem order, including at ramified primes. Neither argument yet forces large indices when \(\lambda\) approaches \(1\).

---

## 668 · Assistant

We obtained three results from the multi-agent investigation. The strongest is an **exponential divisibility theorem for simultaneous progression orders**, valid even at ramified primes. We also obtained a general bound on how much the indices can overlap, and a rather precise description of their behaviour in an infinite family of genuine Salem numbers.

The unrestricted improvement remains open. There is, however, a substantially more economical arithmetic target than the one we started with.

## 1. An exponential divisibility theorem

Let \(\lambda\) be a Salem number of degree \(n\), and continue to write

\[
A=\mathbb Z[\lambda],\qquad
A_m=\mathbb Z[\lambda^m],\qquad
I_m=[A:A_m].
\]

Choose distinct primes \(p_1,\ldots,p_r\), and put

\[
Q=\prod_{i=1}^r p_i,\qquad
B=\sum_{i=1}^r A_{p_i}.
\]

The sum is an additive lattice in \(A\). Let

\[
\mathfrak b=\{a\in A:aA\subseteq B\}
\]

be the largest \(A\)-ideal contained in \(B\), and define

\[
D=[A:\mathfrak b],\qquad
J=[A:B],\qquad
e=\exp(A/B).
\]

Here \(e\) is the smallest positive integer such that \(eA\subseteq B\).

### Theorem 9

We have the simultaneous divisibilities

\[
\boxed{e^{2^r}\mid D,}
\tag{492}
\]

\[
\boxed{J^Q\mid D^{\varphi(Q)},}
\tag{493}
\]

and

\[
\boxed{D^{2^r-1}\mid I_Q^2.}
\tag{494}
\]

In particular,

\[
\boxed{
e^{\,2^{r-1}(2^r-1)}\mid I_Q.
}
\tag{495}
\]

These statements require no squarefreeness assumption on the reductions of \(F\), no restriction on the Galois group, and no hypothesis on the Mahler measure.

The exponent in (495) grows essentially as \(4^r/2\).

| Number of primes \(r\) | Required exponent of \(e\) in \(I_Q\) |
|---:|---:|
| 1 | 1 |
| 2 | 6 |
| 3 | 28 |
| 4 | 120 |
| 5 | 496 |
| 6 | 2016 |
| 8 | 32640 |
| 10 | 523776 |

This extends the earlier two-progression conductor argument considerably.

### Proof of (494)

For every \(d>1\), introduce the homogeneous cyclotomic polynomial

\[
\Phi_d(X,Y)=Y^{\varphi(d)}\Phi_d(X/Y)
\]

and the algebraic integer

\[
c_d=\prod_{\substack{\alpha:F(\alpha)=0\\\alpha\ne\lambda}}
\Phi_d(\lambda,\alpha).
\]

Define the primitive index

\[
J_d^{\mathrm{prim}}
=
\left|
\prod_{i<j}\Phi_d(\alpha_i,\alpha_j)
\right|.
\]

The product is a rational integer up to sign, and

\[
|N(c_d)|=(J_d^{\mathrm{prim}})^2.
\]

The factorization of \(X^m-Y^m\) gives the exact identities

\[
I_m=\prod_{\substack{d\mid m\\d>1}}J_d^{\mathrm{prim}},
\qquad
\frac{F_m'(\lambda^m)}{F'(\lambda)}
=\prod_{\substack{d\mid m\\d>1}}c_d.
\tag{496}
\]

The main new observation is

\[
\boxed{
c_d A\subseteq\sum_{p\mid d}A_p
}
\tag{497}
\]

for every squarefree \(d>1\).

For prime \(d=p\), this follows from the usual conductor identity for monogenic orders.

For composite squarefree \(d\), take any \(P\in\mathbb Z[X]\) and define

\[
W(X)=P(X)\prod_{\operatorname{ord}\zeta=d}F(\zeta X).
\]

This polynomial has integer coefficients. Let \(c_d(k)\) denote the Ramanujan sum. The integral polynomial

\[
W(X)-\mu(d)\sum_{\operatorname{ord}\zeta=d}W(\zeta X)
\]

has its coefficient at \(X^k\) multiplied by

\[
1-\mu(d)c_d(k).
\]

This is zero whenever \((k,d)=1\).

Consequently, all surviving exponents are divisible by one of the primes dividing \(d\).

Evaluating at \(X=\lambda\), every term \(W(\zeta\lambda)\) vanishes. We obtain

\[
W(\lambda)\in\sum_{p\mid d}A_p.
\]

On the other hand,

\[
W(\lambda)=P(\lambda)\lambda^{\varphi(d)}c_d,
\]

because \(\Phi_d(1)=1\) for composite squarefree \(d\). Since \(\lambda\) is a unit and \(P\) is arbitrary, this proves (497).

Thus, for every nontrivial divisor \(d\mid Q\),

\[
c_dA\subseteq\mathfrak b.
\]

It follows that

\[
D\mid |N(c_d)|
\]

separately for every one of the \(2^r-1\) nontrivial divisors of \(Q\).

Multiplication proves (494). ∎

The decisive point is that each subset of the chosen primes produces a separate conductor factor.

### Proof of (492)

Choose an additive character

\[
\chi:A/B\longrightarrow\mathbb Q/\mathbb Z
\]

of order \(e\), and write

\[
t_j=\chi(\lambda^j).
\]

Since \(B\) contains each \(A_{p_i}\),

\[
t_j=0
\qquad\text{whenever }(j,Q)>1.
\tag{498}
\]

Work one prime-primary component at a time. If its exponent is \(\ell^a\), some \(t_{j_0}\) has order \(\ell^a\).

Choose \(h_i\) by the Chinese remainder theorem so that

\[
h_i\equiv-j_0\pmod{p_i},
\qquad
h_i\equiv0\pmod{p_j}\quad(j\ne i).
\]

For each subset \(S\subseteq\{1,\ldots,r\}\), let

\[
h_S=\sum_{i\in S}h_i.
\]

Consider the \(2^r\times2^r\) matrix

\[
\left(t_{j_0+h_S-h_T}\right)_{S,T}.
\]

Whenever \(S\not\subseteq T\), the corresponding entry vanishes by (498).

All diagonal entries equal \(t_{j_0}\).

Ordering the subsets by cardinality gives a triangular matrix with diagonal entries of full order \(\ell^a\).

Therefore the \(2^r\) shifted characters are independent over \(\mathbb Z/\ell^a\mathbb Z\). They all belong to the character group of \(A/\mathfrak b\).

Hence

\[
\ell^{a2^r}\mid D.
\]

Combining the primary components proves (492). ∎

### Proof of (493)

There is a useful entropy argument here.

Take a uniformly random character of the \(\ell\)-primary component of \(A/\mathfrak b\). Its moment sequence

\[
t_j=\chi(\lambda^j)
\]

is periodic because multiplication by \(\lambda\) is an automorphism of this finite group.

Choose a period divisible by \(Q\). The sequence determines the character, and its distribution is invariant under translation.

The fraction of indices divisible by at least one \(p_i\) is

\[
1-\frac{\varphi(Q)}Q.
\]

Shearer's entropy inequality, applied to all cyclic translations of this set, shows that restricting the sequence to these indices retains at least this fraction of its total entropy.

The kernel of that restriction is precisely the character group of the \(\ell\)-primary part of \(A/B\).

Consequently,

\[
v_\ell(J)\le\frac{\varphi(Q)}Qv_\ell(D).
\]

This proves (493). ∎

---

## 2. A consequence for common codifferent elements

This theorem connects directly to the earlier attempts involving signed elements of the codifferent.

Suppose

\[
0\ne\beta\in\bigcap_{i=1}^r A_{p_i}^{\vee}.
\]

Put

\[
D_\beta=
[A:\{a\in A:a\beta\in A^\vee\}],
\qquad
S_\beta=\sum_\sigma|\sigma(\beta)|.
\]

Since

\[
\bigcap_i A_{p_i}^{\vee}=B^\vee,
\]

the conductor argument gives

\[
D_\beta^{2^r-1}\mid I_Q^2.
\tag{499}
\]

Write

\[
E=H-\frac{\log|\Delta_1|}{n},
\qquad H=\log n.
\]

The norm inequality for a fractional codifferent element gives

\[
S_\beta\ge
n|\Delta_1|^{-1/n}D_\beta^{-1/n}.
\]

Also,

\[
2\log I_Q
=\log|\Delta_Q|-\log|\Delta_1|
\le nE+2nQL.
\]

Combining these estimates yields

\[
\boxed{
\log S_\beta
\ge
\left(1-\frac1{2^r-1}\right)E
-\frac{2QL}{2^r-1}.
}
\tag{500}
\]

This is a strong obstruction to our old construction of common elements with small conjugate mass.

For example, if \(E\ge\kappa H\), \(QL=o(H)\), and \(r\to\infty\), then

\[
S_\beta\ge n^{\kappa-o(1)}.
\]

There is also an exact cutoff.

### Corollary

If \(2^r>n\), then

\[
\boxed{
\sum_{i=1}^r A_{p_i}=A,
\qquad
\bigcap_{i=1}^r A_{p_i}^\vee=A^\vee.
}
\tag{501}
\]

Indeed, a nontrivial primary character in the proof of (492) would produce \(2^r\) independent characters of a finite quotient of a rank-\(n\) lattice.

This closes off attempts to obtain a new fractional denominator by imposing too many independent progression conditions.

## 3. How much can the progression orders overlap?

The additive sum in Theorem 9 is relevant to common codifferents. For the direct index problem, we also need the intersection

\[
C=\bigcap_{i=1}^r A_{p_i}.
\]

Always,

\[
[A:C]\le\prod_i I_{p_i}.
\]

One might worry that the left-hand side is much smaller because the same local defects occur repeatedly.

We can bound this loss.

### Theorem 10. Simultaneous intersection bound

For distinct primes \(p_1,\dots,p_r\),

\[
\boxed{
\sum_{i=1}^r\log I_{p_i}
\le
\left(2+\frac{\log_2 n}{2}\right)
\log[A:C].
}
\tag{502}
\]

Thus

\[
[A:C]\ge
\left(\prod_i I_{p_i}\right)^{
1/(2+\frac12\log_2 n)}.
\]

This is unconditional, including at primes where the polynomial reduction is inseparable.

### Proof

Fix a rational prime \(\ell\), temporarily excluding the progression \(p_i=\ell\) if it occurs.

After passing to a sufficiently large unramified extension of \(\mathbb Z_\ell\), split the algebra \(A\) into its local components indexed by the distinct residue roots \(u\) of \(F\).

For \(p\ne\ell\), the \(p\)-power map is locally invertible at every nonzero residue root. Accordingly, the image of \(A_p\) couples precisely those components whose residues satisfy

\[
u^p=v^p.
\]

Within a single component its projection is surjective.

The dual quotient

\[
V_p=A_p^\vee/A^\vee
\]

therefore decomposes into modules supported on the corresponding \(p\)-fibres. Each such fibre module contains no nonzero vector supported at a single residue component.

Write \(W=\sum_p V_p\). Its length is the \(\ell\)-adic valuation of the corresponding intersection index.

The roots in each connected group of fibres can be labelled by a subset of a Cartesian product, with each \(p\)-fibre forming a coordinate line.

We use the following elementary module inequality. If such a configuration has \(m\) vertices, then

\[
\sum_p\operatorname{length}(V_p)
\le
\left(1+\tfrac12\log_2m\right)
\operatorname{length}(W).
\]

To prove it, partition by a coordinate into slices of sizes \(m_j\).

Let \(w=\operatorname{length}(W)\), and let \(w_j\) be the length of the submodule of \(W\) supported entirely on slice \(j\).

The contribution of the partitioning coordinate is at most

\[
w-\max_j w_j,
\]

because its line modules project injectively after any one slice is deleted.

The other contributions are bounded inductively by

\[
\sum_j w_j\left(1+\tfrac12\log_2m_j\right).
\]

Writing \(t_j=w_j/\sum w_j\), the required estimate follows from

\[
-\sum_jt_j\log_2t_j
\ge2(1-\max_jt_j)
\]

and

\[
-\sum_jt_j\log_2t_j+
\sum_jt_j\log_2m_j
\le\log_2m.
\]

The omitted progression \(p_i=\ell\) costs at most one additional copy of the full intersection length.

Summing the resulting inequalities over all \(\ell\) proves (502). ∎

This bound is useful, although its direction must be kept in mind. It ensures that simultaneous index gains cannot be hidden entirely by overlaps. It does not force the individual gains to exist.

---

## 4. A genuine Salem family with nearly independent conductor ideals

We then investigated whether irreducibility and the Salem signature force substantial overlap between the progression conductors.

The answer is negative in a strong asymptotic sense.

Consider again the plastic family

\[
U(X)=X^3-X-1,\qquad
V(X)=1-X^2-X^3,
\]

\[
P_k(X)=X^kU(X)-V(X).
\]

Let \(F_k\) be its Salem factor and \(\lambda_k\) its Salem root. Then

\[
n=\deg F_k=k+O(1),
\qquad
\lambda_k\longrightarrow\theta
=1.324717957\ldots.
\]

We obtained two complementary results for this family.

### Theorem 11. Nearly additive intersection indices

There is an absolute \(p_0\) such that, for every finite set \(S\) of distinct primes exceeding \(p_0\),

\[
\boxed{
0\le
\sum_{p\in S}\log I_p
-
\log\left[A:\bigcap_{p\in S}A_p\right]
\ll
\left(\sum_{p\in S}p\right)^2.
}
\tag{503}
\]

The implied constant is independent of \(k\).

The argument also applies if the set contains one additional small prime.

For every fixed polylogarithmic range of primes, the error is only polylogarithmic in \(n\).

### Proof

Write \(R=V/U\). At every root \(\alpha\) of \(F_k\),

\[
\alpha^k=R(\alpha).
\]

For \(\zeta\) a primitive \(p\)-th root of unity define

\[
D_{\zeta}(X)
=
\zeta^kV(X)U(\zeta X)-U(X)V(\zeta X).
\]

This has degree at most six.

Form the product over primitive \(\zeta\), remove its power of \(X\), and divide by \(p\). Denote the resulting polynomial by \(T_p\).

The construction gives

\[
T_p\in\mathbb Z[X],\qquad
T_p(0)=\pm1,
\]

\[
\deg T_p\le6(p-1),
\qquad
\log\|T_p\|_1=O(p).
\]

Moreover,

\[
T_p(\lambda_k)A\subseteq A_p.
\tag{504}
\]

Indeed, evaluating each factor at \(\lambda_k\) and using the defining equation of \(P_k\) produces the corresponding rotation factors of \(F_k\), whose product contains the conductor generator. The cyclotomic cofactor contributes additional integral factors.

The key point is that \(T_p\) and \(T_q\) are coprime for distinct sufficiently large primes.

Suppose they shared a nonzero root \(\gamma\). Then \(\gamma\) would have degree at most six over \(\mathbb Q(\zeta_q)\).

Consequently, \(\zeta_p\) would have degree at least

\[
\frac{p-1}{6}
\]

over \(\mathbb Q(\gamma,\zeta_q)\).

By Dirichlet approximation, choose \(1\le t\le\sqrt p\) with

\[
tk\equiv u\pmod p,\qquad |u|\le\sqrt p.
\]

Write \(\zeta_p=w^t\) for a primitive \(p\)-th root \(w\).

The compatibility equation becomes

\[
w^uV(\gamma)U(w^t\gamma)
-
U(\gamma)V(w^t\gamma)=0.
\]

This is a nonzero Laurent polynomial in \(w\) with exponent span at most \(4\sqrt p\).

It cannot vanish when

\[
4\sqrt p<\frac{p-1}{6}.
\]

This proves coprimality.

Now replace \(T_p\) by its reciprocal, which is monic up to sign. Since \(\lambda_k^{-1}\) also generates \(A\), the ordinary resultant bound gives

\[
\log[A:T_p(\lambda_k)A+T_q(\lambda_k)A]
\le
\log|\operatorname{Res}(T_p,T_q)|
\ll pq.
\]

Finally, when successively intersecting the orders, use

\[
\prod_{i<j}T_{p_i}(\lambda_k)A
\subseteq
\bigcap_{i<j}A_{p_i}
\]

and the multiplicativity of resultants.

The total loss is \(O(\sum_{i<j}p_ip_j)\), proving (503). ∎

## 5. The primitive indices in this family

The second result identifies their growth rate.

### Theorem 12. Uniform primitive index growth

For the same Salem family, there are absolute positive constants \(c,C,d_0\) such that, for every sufficiently large \(k\),

\[
\boxed{
cn\varphi(d)
\le
\log J_d^{\mathrm{prim}}
\le
Cn\varphi(d)
}
\tag{505}
\]

simultaneously for

\[
d_0\le d\le n^{1/1000}.
\]

In particular,

\[
\boxed{\log I_m\asymp nm}
\tag{506}
\]

for all sufficiently large \(m\le n^{1/1000}\).

This version holds for every sufficiently large family member. The earlier separation argument only established estimates on a density-one set.

### Main ingredients of the proof

For \(\zeta\) primitive of order \(d\), put \(w=\zeta^k\) and

\[
D_{\zeta,w}(X)
=wV(X)U(\zeta X)-U(X)V(\zeta X).
\]

The exact rotation identities and standard bounds for linear forms in logarithms give

\[
\begin{aligned}
2\log J_d^{\mathrm{prim}}
={}&n\left(
\sum_{\operatorname{ord}\zeta=d}
\log M(D_{\zeta,\zeta^k})
-\log\Phi_d(1)
\right)\\
&+o(n\varphi(d)),
\end{aligned}
\tag{507}
\]

uniformly in the stated range.

To justify the uniform error, the roots \(\gamma\) of each auxiliary polynomial have degree \(O(d)\) and bounded absolute logarithmic height. Evaluating \(P_k(\gamma)\) requires controlling

\[
\gamma^k-\frac{V(\gamma)}{U(\gamma)}.
\]

Baker–Wüstholz applied to the associated three logarithms gives a lower bound with logarithmic error \(O(d^{8}\log(2d)\log(2k))\), more than sufficient in our range. Roots of unity are treated separately by evaluating \(P_k\) or its derivative and removing the bounded cyclotomic cofactor.

The remaining step is a uniform positive Mahler-measure estimate.

Define

\[
B(\zeta,w)=
\begin{cases}
\log M(D_{\zeta,w})-\log|1-w|,&w\ne1,\\
\log M(D_{\zeta,1})-\log|1-\zeta|,&w=1.
\end{cases}
\]

The constant or first nonzero coefficient gives \(B(\zeta,w)\ge0\).

In fact, there exist \(c_0,\eta>0\) such that

\[
B(\zeta,w)\ge c_0
\quad
\text{whenever }0<|\zeta-1|<\eta,
\quad |w|=1.
\tag{508}
\]

For the potentially difficult limit \((\zeta,w)\to(1,1)\), put

\[
N(X)=V'(X)U(X)-V(X)U'(X)
=X^4+2X^3+X^2+2X+1.
\]

When \((\zeta-1)/(w-1)\to b\in\mathbb R\), the normalized auxiliary polynomial tends to

\[
UV-bXN.
\]

Every one of these polynomials has Mahler measure greater than one.

For \(b<0\), this follows by evaluating \(XN/(UV)\) on \((0,1/\theta)\). For \(b\ge0\), the trace substitution \(x=X+X^{-1}\) gives

\[
-\frac{UV-bXN}{X^3}
=x^3+(1+b)x^2+(2b-4)x-5-b.
\]

This cubic is negative throughout \([-2,0]\) and has exactly one positive root. Therefore it cannot have all three roots in \([-2,2]\).

The remaining limiting cases give \(UV\) or \(XN\), again with Mahler measure greater than one. Compactness proves (508).

Primitive roots of unity become equidistributed as \(d\to\infty\), so a fixed positive proportion fall inside the arc in (508). The contribution of the subtracted constant or linear coefficients has nonnegative total logarithm.

Equation (507) now proves (505). Summing over the divisors of \(m\) gives (506). ∎

### Combined consequence

For distinct sufficiently large primes in a fixed polylogarithmic range, the two theorems give

\[
\log\left[A:\bigcap_{p\in S}A_p\right]
\asymp n\sum_{p\in S}p.
\]

Thus genuine Salem orders can possess simultaneously large and essentially independent progression indices.

The limitation is important. This family has

\[
\lambda_k\to\theta>1,
\]

and its original polynomial discriminant is already close to maximal. It does not model the low-height, low-discriminant regime that would challenge Dobrowolski.

---

## 6. A considerably weaker arithmetic target for improving Dobrowolski

This is where I think we have made the most useful progress towards the unrestricted problem.

Assume again

\[
L\le C\left(\frac hH\right)^3,
\qquad H=\log n,\quad h=\log H.
\]

Take the largest primorial

\[
Q=\prod_{p\le y}p
\le\frac{H^4}{h^4}.
\]

The prime number theorem gives

\[
y=(4+o(1))h,
\]

and

\[
r=\pi(y)
=(4+o(1))\frac h{\log h}.
\]

Consequently the number of divisors of \(Q\) is

\[
\boxed{
\tau(Q)=2^r
=
\exp\left((4\log2+o(1))
\frac h{\log h}\right).
}
\tag{509}
\]

Since

\[
QL=O_C(H/h)=o(H),
\]

we have the total index budget

\[
2\log I_Q\le n(H+o(H)).
\]

Using the primitive factorization (496),

\[
\boxed{
\sum_{\substack{d\mid Q\\d>1}}
\frac{2\log J_d^{\mathrm{prim}}}{n}
\le H+o(H).
}
\tag{510}
\]

Every summand is nonnegative.

Moreover, almost all divisors of \(Q\) satisfy

\[
d=H^{2+o(1)}.
\]

Indeed, the logarithm of a uniformly random divisor has mean \(\frac12\log Q\) and variance \(O(h\log h)\).

### New sufficient criterion

To improve Dobrowolski asymptotically, it would therefore suffice to prove that, for some fixed \(\varepsilon>0\), a positive proportion of those divisors satisfy

\[
\boxed{
\frac{2\log J_d^{\mathrm{prim}}}{n}
\ge
H\exp\left(
-(4\log2-\varepsilon)\frac h{\log h}
\right).
}
\tag{511}
\]

This would contradict (510).

The gain is that the required lower bound for each individual primitive resultant has been reduced by an unbounded factor.

We could alternatively exploit the common additive quotient from Theorem 9. Equation (495) gives

\[
\log e
\le
\frac{n(H+o(H))}{2^r(2^r-1)}.
\tag{512}
\]

A sufficiently large exponent of the common quotient would therefore force a contradiction even more efficiently.

The unresolved difficulty is to force either phenomenon from small Salem height.

## 7. Where the investigation stands

| Result | Status |
|---|---|
| Exponential divisibility for common conductors | Proved |
| Quadratic-in-\(2^r\) cost of a common denominator | Proved |
| Bound on overlap of arbitrary progression indices | Proved |
| Nearly independent conductors in a genuine Salem family | Proved |
| Simultaneous linear growth of primitive indices in that family | Proved |
| Primitive-index criterion sufficient for asymptotic improvement | Proved |
| Required primitive-index lower bound for unrestricted Salem numbers | Open |

There is an important warning about the remaining target. The natural archimedean contribution to a primitive index is approximately

\[
n\varphi(d)L.
\]

At \(d=H^{2+o(1)}\) under the near-Dobrowolski hypothesis, this is much smaller than the lower bound sought in (511). A successful proof must extract additional arithmetic information from the *low original discriminant*. Merely extending the plastic-family estimate to arbitrary seeds would be insufficient.

**My recommendation for the next attack is the primitive resultant itself**, in the form

\[
J_d^{\mathrm{prim}}
=
\left|
N_{\bigwedge^2}
\Phi_d(\alpha_i,\alpha_j)
\right|,
\]

where the product runs over unordered pairs of conjugates.

We should try to exploit the simultaneous divisibility of these quantities together with the small discriminant of \(F\), particularly by comparing the \(d\)-th cyclotomic rotation products on the same exterior-square lattice. The primorial construction gives a large collection of separate arithmetic factors with a single shared budget. That is a more promising target than demanding almost maximal growth from individual \(I_p\).

The environment is still unavailable, so these results have been developed and cross-checked mathematically in the conversation. They have not yet been written to the repository.

---

## 669 · User

Continue with the multi-agent approach. Let us exploit the primitive resultants on the exterior-square lattice and the small discriminant of F to prove (511) and improve Dobrowolski asymptotically in the unrestricted case.

---

## 670 · Assistant

I’ll split the attack between the exterior-square identities, the effect of a small discriminant, and an independent check of whether (511) is the right target. I’ll look for a bound that uses the shared lattice across divisors, since treating each resultant separately has left a large gap.

---

## 671 · Assistant

The exterior-square calculation needs a correction. The primitive index is a determinant of a symmetric polynomial in two commuting operators. Using the ordinary exterior power alone introduces extra factors. We also found low-discriminant examples where every relevant primitive index equals one. They’re cyclotomic, so I’m checking which parts of the argument can use the Salem signature to rule them out.

---

## 672 · Assistant

The strongest obstruction now has the exact Salem root pattern, a small discriminant, and integer values for the tested determinants. It also satisfies the forced Frobenius divisibilities. Its coefficients are integral only through a growing initial segment. That distinction is important because the example tests the numerical consequences of the lattice while leaving the full integral lattice available for a proof.

---

## 673 · Assistant

We pursued (511) through six independent approaches. The main outcome is a clearer separation between the arithmetic information retained by the exterior-square lattice and the information lost when passing to its determinants.

**We obtained an exact simultaneous finite-algebra formulation of (511), and a substantial obstruction to proving it through discriminants, primitive resultants and Frobenius divisibility alone.**

The unrestricted improvement remains open. In particular, we have not proved (511) for irreducible Salem polynomials.

There are three results I think are worth retaining from this investigation.

## 1. The correct exterior-square operator

Let \(F\) be the minimal polynomial of a Salem number \(\lambda\), of degree \(n=2d\), with roots \(\alpha_1,\ldots,\alpha_n\). Let \(M\) be its companion matrix.

Recall that

\[
J_m=
\left|\prod_{i<j}\Phi_m(\alpha_i,\alpha_j)\right|,
\]

where \(\Phi_m(X,Y)\) is the homogeneous cyclotomic polynomial.

There is a correction to my previous formulation of the exterior-square approach.

The ordinary matrix \(\bigwedge^2M\) has eigenvalues \(\alpha_i\alpha_j\). The primitive index involves the ratios \(\alpha_i/\alpha_j\).

Reciprocity connects the two, but introduces additional factors.

### Theorem 13. Exact exterior-square identities

Put

\[
W(X)=\frac{\operatorname{char}(\bigwedge^2M)(X)}
{(X-1)^d}.
\]

Writing \(\rho_1,\ldots,\rho_d\) for the trace roots, we have

\[
\boxed{
W(X)=\prod_{i<j}
\left[
X^4-\rho_i\rho_jX^3+
(\rho_i^2+\rho_j^2-2)X^2
-\rho_i\rho_jX+1
\right].
}
\tag{513}
\]

In particular,

\[
\boxed{W(1)=\operatorname{disc}f.}
\tag{514}
\]

Furthermore,

\[
\boxed{
J_m^2=
|\operatorname{Res}(W,\Phi_m)|^2
|\operatorname{Res}(F_2,\Phi_m)|.
}
\tag{515}
\]

Here \(F_2\) is the minimal polynomial of \(\lambda^2\).

The exact integral operator whose determinant gives \(J_m\) directly is

\[
\mathcal T_m=
\left.
\Phi_m(M\otimes I,I\otimes M)
\right|_{\bigwedge^2\mathbb Z^n}.
\]

Indeed, the homogeneous polynomial is symmetric for \(m>1\), so the operator preserves the alternating tensors. Its eigenvalues there are precisely

\[
\Phi_m(\alpha_i,\alpha_j),\qquad i<j.
\]

Thus

\[
\boxed{|\det\mathcal T_m|=J_m.}
\tag{516}
\]

All these operators commute and act on the same integral lattice of rank \(\binom n2\).

### Why this is useful

The small discriminant condition determines the value of \(W\) at \(1\), whereas the desired lower bounds concern its values on primitive roots of unity.

Equation (515) makes that relationship exact.

There is an immediate difficulty, however. The polynomial \(W\) has degree approximately \(n^2/2\), while even the full logarithmic discriminant budget is only of order \(n\log n\). Consequently, the determinants we are trying to control are exceptionally small relative to their matrix dimensions.

That observation led to a more useful formulation.

---

## 2. A simultaneous finite algebra encoding every primitive resultant

This is the most promising positive result of the investigation.

Let

\[
A=\mathbb Z[\lambda],
\]

and define

\[
G(Z)=\lambda^{-n}\frac{F(\lambda Z)}{Z-1}\in A[Z].
\]

Because \(\lambda\) is a unit and \(F(\lambda)=0\), this is a monic polynomial of degree \(n-1\).

At the embedding \(\lambda\mapsto\alpha_i\), its roots are exactly

\[
\frac{\alpha_j}{\alpha_i},\qquad j\ne i.
\]

For any finite set \(\mathcal S\) of integers greater than one, put

\[
D_{\mathcal S}(Z)=\prod_{m\in\mathcal S}\Phi_m(Z)
\]

and define the finite algebra

\[
\mathcal R_{\mathcal S}
=
A[Z]/(G(Z),D_{\mathcal S}(Z)).
\]

### Theorem 14. Exact cardinality

We have

\[
\boxed{
|\mathcal R_{\mathcal S}|
=
\prod_{m\in\mathcal S}J_m^2.
}
\tag{517}
\]

In particular, for

\[
\mathcal S=\{m:m\mid Q,\ m>1\},
\]

we obtain

\[
\boxed{
\left|
A[Z]\bigg/
\left(
\lambda^{-n}\frac{F(\lambda Z)}{Z-1},
1+Z+\cdots+Z^{Q-1}
\right)
\right|
=I_Q^2.
}
\tag{518}
\]

### Proof

The algebra \(A[Z]/(G)\) is free over \(\mathbb Z\) of rank \(n(n-1)\).

Multiplication by \(D_{\mathcal S}\) on this lattice has determinant of absolute value

\[
\prod_{i\ne j}
\left|
D_{\mathcal S}\left(\frac{\alpha_j}{\alpha_i}\right)
\right|.
\]

For each \(m\), pairing the terms \((i,j)\) and \((j,i)\), and using that all the \(\alpha_i\) are units, gives \(J_m^2\).

The cokernel of this multiplication operator is precisely \(\mathcal R_{\mathcal S}\). ∎

This preserves more arithmetic information than the determinant inequalities. It retains the entire quotient module, including the interaction of its different prime-primary components.

### 2.1. A forced short bivariate relation

Take

\[
H=\log n,\qquad h=\log H,
\]

and suppose, as before, that

\[
L=\log\lambda\le C(h/H)^3.
\]

Let \(Q\) be the largest primorial satisfying

\[
Q\le H^4/h^4.
\]

Recall the upper bound

\[
2\log I_Q\le n(H+o(H)).
\]

Consider the binary polynomials

\[
P(X,Z)=
\sum_{0\le i<m}
\sum_{0\le j<Q-1}
\varepsilon_{ij}X^iZ^j,
\qquad
\varepsilon_{ij}\in\{0,1\}.
\]

There are \(2^{m(Q-1)}\) such polynomials.

Consequently, whenever

\[
m(Q-1)\log2>n(H+o(H)),
\]

two of them have the same image in the algebra (518).

Taking their difference proves the following.

### Corollary 14.1

Every hypothetical near-Dobrowolski sequence admits a **nonzero ternary bivariate polynomial**

\[
P(X,Z)\in\{-1,0,1\}[X,Z]
\]

with

\[
\deg_X P\le nH^{-3+o(1)},
\qquad
\deg_Z P<Q-1,
\]

such that

\[
\boxed{
P(\lambda,Z)\in
\left(
\lambda^{-n}\frac{F(\lambda Z)}{Z-1},
1+Z+\cdots+Z^{Q-1}
\right)
}
\tag{519}
\]

inside \(A[Z]\).

The notation \(\{-1,0,1\}[X,Z]\) means that every coefficient belongs to that set.

In particular, for every primitive \(m\)-th root \(\zeta\), with \(m\mid Q\) having at least two distinct prime divisors,

\[
\boxed{
\frac{P(\lambda,\zeta)}{F(\lambda\zeta)}
\in\mathbb Z[\lambda,\zeta].
}
\tag{520}
\]

Here we used that \(1-\zeta\) is a unit.

The same polynomial works at every one of these rotations.

This is considerably stronger than a collection of unrelated small numerical resultants. It gives simultaneous algebraic divisibility by the rotated Salem polynomials.

---

## 3. An individual version that targets (511) directly

Write

\[
T=\tau(Q)=2^{\omega(Q)}.
\]

Recall that

\[
T=
\exp\left((4\log2+o(1))\frac h{\log h}\right).
\]

For almost all \(m\mid Q\),

\[
m=H^{2+o(1)},\qquad
\varphi(m)=H^{2+o(1)}.
\]

Let

\[
r_m=\left\lfloor\frac{\varphi(m)}2\right\rfloor
\]

and, for some fixed \(0<\eta<1\), put

\[
s_m=
\left\lceil
\frac{nH}{r_mT^{1-\eta}}
\right\rceil.
\]

Consider the reduction map

\[
\begin{aligned}
\mathcal P_m&\longrightarrow A[Z]/(G,\Phi_m),\\
P&\longmapsto P(\lambda,Z),
\end{aligned}
\]

where \(\mathcal P_m\) consists of the binary polynomials of bidegree less than \((s_m,r_m)\).

If this map is injective, then (517) gives

\[
2\log J_m
\ge
s_mr_m\log2.
\]

Therefore

\[
\boxed{
\frac{2\log J_m}{n}
\ge
\frac{H\log2}{T^{1-\eta}}.
}
\tag{521}
\]

Injectivity for a fixed positive proportion of the divisors would contradict the total index budget.

This gives a new sufficient criterion for improving Dobrowolski.

### Arithmetic separation problem

For a fixed positive proportion of the divisors \(m\mid Q\), exclude nonzero ternary \(P\) satisfying

\[
\begin{cases}
\deg_X P<s_m,\\
\deg_Z P<r_m,\\[1mm]
P(\lambda,\zeta_m)/F(\lambda\zeta_m)
\in\mathbb Z[\lambda,\zeta_m].
\end{cases}
\tag{522}
\]

The dimensions in this problem are worth emphasizing:

\[
s_m=nH^{-1+o(1)},
\qquad
r_m=H^{2+o(1)}.
\]

Both are substantially smaller than the full dimensions of the relevant algebra.

The degree restriction in \(Z\) also rules out the trivial explanation that the ternary polynomial vanishes because it is a multiple of \(\Phi_m(Z)\).

We have not proved this separation statement. But it gives an explicit formulation in which the full coefficient integrality of \(F\) can be used.

---

## 4. A serious obstruction from actual integral exterior-square lattices

We investigated whether the small discriminant and the integrality of the shared exterior-square lattice could themselves force the separation in (522).

There is an exact counterexample to that broader proposition.

### Theorem 15. Integral orders with a large discriminant deficit and trivial primitive indices

There exist monic, reciprocal, squarefree integer polynomials \(F\) of arbitrarily large degree \(n\) satisfying

\[
\boxed{
\log|\operatorname{disc}F|
=
\left(\frac12+o(1)\right)n\log n
}
\tag{523}
\]

such that simultaneously

\[
\boxed{J_m=1\qquad(1<m\le n^{1/2-o(1)}).}
\tag{524}
\]

### Construction

Take

\[
F_X(Z)=\prod_{\substack{p\ \mathrm{prime}\\X<p\le2X}}
\Phi_p(Z).
\]

Then

\[
n=\sum_{X<p\le2X}(p-1)
\asymp\frac{X^2}{\log X}.
\]

For distinct primes \(p,q\),

\[
|\operatorname{Res}(\Phi_p,\Phi_q)|=1.
\]

Consequently,

\[
|\operatorname{disc}F_X|
=\prod_{X<p\le2X}p^{p-2}.
\]

Hence

\[
\frac{\log|\operatorname{disc}F_X|}{n}
=\log X+O(1)
=\frac12\log n+\frac12\log\log n+O(1).
\]

For every \(m<X\), powering by \(m\) simply permutes the roots of each cyclotomic factor.

Therefore

\[
I_m=1,
\]

and the primitive factorization forces \(J_m=1\). ∎

This example simultaneously satisfies:

- Exact integrality of the companion matrix.
- Exact integrality of every exterior-square operator.
- A discriminant deficit of approximately \(H/2\).
- All primitive resultant identities.
- Every progression-order and conductor identity.

Yet every relevant primitive operator is unimodular.

### 4.1. Even connectedness of the integral order does not suffice

A stronger version uses

\[
F(Z)=\Phi_q(Z)
\prod_{P<p\le2P}\Phi_{qp}(Z),
\]

where \(q\) is another prime, growing more slowly than any fixed power of \(P\).

The order \(\mathbb Z[Z]/(F)\) has no nontrivial idempotent. Indeed, each satellite factor \(\Phi_{qp}\) meets the central factor \(\Phi_q\) modulo \(p\), since

\[
\Phi_{qp}(Z)\equiv\Phi_q(Z)^{p-1}\pmod p.
\]

Thus every integral idempotent must have the same value on all rational components.

Nevertheless,

\[
I_m=1\qquad(m<q),
\]

and one can retain the discriminant deficit in (523).

These examples are cyclotomic and reducible over \(\mathbb Q\). They show exactly why irreducibility and the one-exterior-pair condition must enter any successful proof.

---

## 5. Irreducible noncyclotomic examples with trivial primitive indices

One of the agents found a complementary construction that removes the cyclotomic and irreducibility objections.

Let

\[
U(X)=X^3-X-1,\qquad V(X)=U^*(X),
\]

and consider

\[
P_{k,Q}(X)=X^kU(X^Q)-V(X^Q),
\qquad (k,Q)=1.
\]

If \(\alpha\) is any root, then

\[
\alpha^k=\frac{V(\alpha^Q)}{U(\alpha^Q)}.
\]

We have

\[
\operatorname{Res}(U,V)=\pm1.
\]

Therefore Bézout's identity implies that \(U(\alpha^Q)\) is a unit in \(\mathbb Z[\alpha^Q]\), and hence

\[
\alpha^k\in\mathbb Z[\alpha^Q].
\]

Both \(\alpha^k\) and \(\alpha^Q\) are units. Since \((k,Q)=1\),

\[
\boxed{\mathbb Z[\alpha]=\mathbb Z[\alpha^Q].}
\tag{525}
\]

It follows that

\[
I_m=J_m=1
\qquad(1<m\mid Q).
\]

This holds for every irreducible factor separately.

By choosing \(Q\) to be a sufficiently large primorial and letting \(k/Q\to\infty\), we obtain irreducible noncyclotomic polynomials of growing degree with house tending to one and with all the primitive indices in our selected divisor family equal to one.

The obstruction to turning these into Salem examples is precise. The polynomial has approximately \(Q\) exterior roots, of modulus close to

\[
\theta^{1/Q},
\]

where \(\theta\) is the plastic number.

Its total Mahler measure approaches \(\theta\).

In fact, taking \(Q\) of order \((\log k)^5\), Dobrowolski's existing bound already excludes a Salem factor for sufficiently large \(k\). An irreducible noncyclotomic factor must contain at least

\[
\gg Q\left(\frac{\log\log k}{\log k}\right)^3
\]

exterior conjugates.

Thus we have isolated the importance of the single exterior pair independently of the torsion example.

---

## 6. The strongest obstruction to the numerical determinant approach

The most ambitious part of the multi-agent effort was to investigate whether the following constraints, imposed simultaneously, might force (511):

- Exactly one exterior reciprocal pair.
- All remaining roots distinct and unimodular.
- The near-Dobrowolski value of \(L\).
- A substantial discriminant deficit.
- Positive primitive index growth and integral primitive indices.
- The forced Frobenius resultant divisibilities.
- Integrality of a growing initial segment of the polynomial.

We found a construction showing that these numerical conditions still leave considerable freedom.

I want to distinguish its status carefully. This is a theoretical construction for real-coefficient polynomials. It is not a construction of Salem numbers.

### 6.1. The underlying real-root configuration

There exist reciprocal root configurations of growing degree \(n\), with exterior roots \(e^{\pm L}\), where

\[
L=C\left(\frac hH\right)^3,
\]

having simultaneously, for all \(a\le H^4\),

\[
\frac{\log\Delta_a}{n}
=
(\gamma+o(1))H+2aL,
\qquad 0<\gamma<1,
\]

with the error in the power-dependent part smaller than any required fixed negative power of \(H\).

Their primitive products satisfy

\[
\boxed{
\frac{2\log J_m}{n}
=
2\varphi(m)L+o(H^{-5})
\qquad(2\le m\le H^4).
}
\tag{526}
\]

The same configurations can satisfy all the forced logarithmic cross-resultant inequalities

\[
\frac1n\log|\operatorname{Res}(F_a,F_{ap^j})|
\ge (1+v_p(a))\log p.
\]

The construction uses independently rotated regular polygons of distinct large prime orders. Their phases are sampled with prescribed Fourier covariances.

Here is the essential mechanism.

Choose a large parameter \(R\), approximately \(R^{20}\) distinct primes \(Q_i\asymp R^{60}\), and \(r\asymp R^4\) signed phase centres per polygon family. Then

\[
n\asymp R^{84}.
\]

Within each family choose a density

\[
1+2\sum_{\sqrt R\le j\le R}u_j\cos(jt),
\qquad
u_j=\sqrt{\frac{H}{(r-2)\log R}}\,\varepsilon_j,
\]

where the signs \(\varepsilon_j\) have a prescribed joint distribution.

The density is positive because its departure from \(1\) is \(O(R^{-1})\).

The contribution of each family to the normalized logarithmic discriminant has expectation

\[
\log Q_i-
(r-2)\sum_j\frac{\mathbb E(u_{aj}^2)}j
=
\log Q_i-\frac H2+o(1).
\]

The contribution to a cross-resultant instead involves

\[
-(r-2)\sum_j\frac{\mathbb E(u_{aj}u_{bj})}{j}.
\]

By choosing the sign correlations negative when \(b/a\) is a prime power, one can enforce the Frobenius lower bounds while preserving the same diagonal energies for every power.

The joint sign distribution can be constructed using a positive quartic density in independent signs. For the small primes the essential positivity comes from the polynomial

\[
1+x+x^4>0.
\]

The remaining correlations can be bounded by the height contribution \((a+b)L\).

Distinct polygon orders make the interaction between different families negligible. Concentration over the independent families then gives a single configuration satisfying all the estimates.

Finally, Möbius inversion of the powered discriminant identities gives (526).

### 6.2. Why (526) is an obstruction

For almost all the divisors relevant to (511),

\[
m=H^{2+o(1)}.
\]

Consequently,

\[
2\varphi(m)L=H^{-1+o(1)}.
\]

Compare that with the required lower bound

\[
H\exp\left(-(4\log2-\varepsilon)\frac h{\log h}\right)
=H^{1-o(1)}.
\]

The two scales differ by a factor

\[
H^{2-o(1)}.
\]

So the failure of the desired inequality in the real-root model is very substantial.

### 6.3. Integrality of the scalar data

There is an additional refinement.

The logarithms of the primitive indices can be adjusted independently by introducing tiny near-collisions between selected pairs of unit roots.

For a prescribed \(m\), take two otherwise generic phases whose ratio is

\[
\exp(2\pi i/m+i\delta_m).
\]

Under powering by \(a\), their separation contributes a logarithmic singularity precisely when \(m\mid a\).

Differentiating with respect to \(\log|\delta_m|\) therefore gives the divisibility-incidence matrix

\[
\mathbf1_{\{m\mid a\}},
\]

up to arbitrarily small errors. Möbius inversion diagonalizes this matrix.

Analogous phase pairs control cross-resultants, and perturbations near individual roots of unity control cyclic resultants.

Because the quantities being rounded are exponentially large, the changes necessary to make the individual primitive products integers can be made extremely small. The cross-products can likewise be rounded to multiples of their required Frobenius factors when the initial construction has strict slack.

One can also add a separate family of nearly equidistant points to correct an initial segment of Newton sums. In the construction above, even a prefix of length \(n^{1/15}\) can be accommodated while keeping the perturbative estimates small.

The complete simultaneous tuning argument needs a careful written verification of the quantitative inverse-function estimates. I regard this refinement as a strong working construction, with less verification than Theorems 13–15.

The important limitation is unchanged. The entire polynomial is not known to have integer coefficients.

## 7. What the investigation has ruled out

The different constructions separate the hypotheses rather clearly.

| Property | Cyclotomic integral example | Irreducible noncyclotomic example | Real root configuration |
|---|:---:|:---:|:---:|
| Integral polynomial | Yes | Yes | No |
| Small discriminant | Yes | Unproved | Yes |
| Noncyclotomic | No | Yes | Yes |
| Irreducible over \(\mathbb Q\) | No | Yes | Unproved |
| Exactly one exterior pair | No | No | Yes |
| House tending to one | Yes | Yes | Yes |
| Failure of (511) | Yes | Yes | Yes |
| Trivial primitive indices | Yes | Yes | No |

None of these is a counterexample to the Salem conjecture.

Together they show that an argument based solely on the exterior-square spectrum, discriminant deficit, positive energies and individual primitive determinant inequalities faces a serious obstruction.

## 8. The next direction I recommend

I would now concentrate entirely on the simultaneous arithmetic relation (519), particularly its interpretation inside the tensor product of the Salem order.

There is a second exact identity that may be useful here.

Let

\[
\mathcal A=\mathbb Z[X,Y]/(F(X),F(Y)),
\qquad
\mathfrak d=(X-Y)\mathcal A.
\]

Then

\[
\boxed{
[\mathfrak d:(X-Y)^s\mathcal A]
=
|\operatorname{disc}F|^{s-1}.
}
\tag{527}
\]

Thus the diagonal \(X=Y\) has an explicit arithmetic cost, simultaneously with the cyclotomic rotation costs

\[
[\mathcal A:\Phi_m(X,Y)\mathcal A]
=
\Phi_m(1)^n J_m^2.
\tag{528}
\]

We can therefore impose both high-order diagonal congruences and primitive rotation congruences on a single short bivariate polynomial.

In particular, the diagonal congruences yield coupled derivative relations. If

\[
P(X,X+t)=P_0(X)+P_1(X)t+\cdots
\]

and \(P\in(X-Y)^s\mathcal A\), after removing the literal diagonal vanishing the first relations include

\[
F'(\lambda)\mid P_1(\lambda)
\]

and

\[
F'(\lambda)P_2(\lambda)
-\frac{F''(\lambda)}2 P_1(\lambda)
\equiv0\pmod{F'(\lambda)^2}
\]

when the corresponding orders of vanishing are imposed.

These are restrictions in the actual order \(A\). Neither the real-root countermodel nor scalar determinant optimization captures them.

There is a real danger here too. A naive argument claiming that sufficiently many such congruences force literal polynomial divisibility by \((X-Y)^s\) is false. Pigeonhole already supplies counterexamples to that lifting assertion for bounded Salem numbers.

The promising question is whether **simultaneously** imposing these diagonal conditions and the large collection of rotation conditions forces a contradiction through the arithmetic of the different.

That is the direction I would pursue next. It is the one surviving part of the current programme that uses information demonstrably absent from the obstruction constructions.

The cloud environment still reports a startup failure. The investigation was mathematical, and the results have not been added to the repository.

---

## 674 · User

Continue with the multi-agent approach. Let us exploit the simultaneous diagonal and cyclotomic rotation congruences through the arithmetic of the different to prove (511) and improve Dobrowolski asymptotically in the unrestricted case.

---

## 675 · Assistant

I’ll have the agents attack the joint congruences from several directions. I’ll focus on whether combining them forces extra divisibility beyond the separate index bounds, and whether that gain could reach (511).

---

## 676 · Assistant

I found a seven-term polynomial that satisfies all the rotation congruences at once in a genuine Salem family, even when the primitive indices are large. This separates the proposed binary injectivity test from the lower bound we want. I’m checking how many diagonal conditions the example can absorb while keeping its coefficients ternary.

---

## 677 · Assistant

We obtained a fairly strong result, although it goes in a different direction from the hoped-for proof of (511).

**The diagonal and primitive rotation congruences are arithmetically independent at every composite squarefree rotation order.** More importantly, we found an explicit seven-term polynomial satisfying all the rotation congruences simultaneously in a genuine irreducible Salem family, even though its primitive indices are large.

This gives a rigorous obstruction to the proposed separation criterion (522). We also obtained a positive, quantitative lifting theorem involving the different, but its range falls short of what is needed.

The unrestricted improvement remains open.

## 1. Exact interaction between the diagonal and rotation ideals

Continue with

\[
A=\mathbb Z[\lambda],\qquad
G(Z)=\lambda^{-n}\frac{F(\lambda Z)}{Z-1},
\]

and introduce the off-diagonal algebra

\[
B=A[Z]/(G(Z)).
\]

Write \(T=Z-1\). Recall that \(B\) has rank \(n(n-1)\) over \(\mathbb Z\).

The two determinant identities are

\[
[B:T^sB]=|\Delta_F|^s
\]

and

\[
[B:\Phi_m(Z)B]=J_m^2.
\]

We wanted to exploit their interaction.

### Theorem 16. Exact Chinese remainder decomposition

Let \(\mathcal S\) be any collection of integers, each having at least two distinct prime divisors, and put

\[
D_{\mathcal S}(Z)=\prod_{m\in\mathcal S}\Phi_m(Z).
\]

For every integer \(s\ge1\),

\[
\boxed{
B/(T^sD_{\mathcal S})
\cong
B/T^s\times B/D_{\mathcal S}.
}
\tag{529}
\]

In particular,

\[
\left|B/(T^sD_{\mathcal S})\right|
=
|\Delta_F|^s\prod_{m\in\mathcal S}J_m^2.
\]

This holds integrally, including at primes ramified in the Salem field.

**Proof.** Each \(m\in\mathcal S\) satisfies \(\Phi_m(1)=1\). Hence \(D_{\mathcal S}(1)=1\).

Writing

\[
D_{\mathcal S}(1+T)=1+TV(T)
\]

with \(V\in\mathbb Z[T]\), the polynomial

\[
\sum_{j=0}^{s-1}(-TV(T))^j
\]

is an integral inverse to \(D_{\mathcal S}\) modulo \(T^s\).

Thus the two ideals are comaximal. The Chinese remainder theorem proves the claim. ∎

This applies to virtually every divisor in the primorial family relevant to (511).

There is an important qualification. The decomposition is a statement about the entire integral algebra. A prescribed small-coefficient box need not decompose in this way.

We therefore investigated that restriction separately.

## 2. Exactly where the local interaction survives

Suppose \(Q\) is squarefree and consider

\[
D_Q(Z)=\frac{Z^Q-1}{Z-1}.
\]

The only rotation factors that interact directly with the diagonal are \(\Phi_p\) for \(p\mid Q\).

We can describe this interaction more precisely.

### Theorem 17. Local overlap formula

Fix \(p\mid Q\), let \(\zeta_p\) be a primitive \(p\)-th root of unity, and put

\[
\mathcal O=\mathbb Z_p[\zeta_p],
\qquad \pi=\zeta_p-1.
\]

Let \(b_1,\ldots,b_n\) denote the Smith exponents over \(\mathcal O\) of multiplication by \(G(\zeta_p)\) on \(A\otimes\mathcal O\).

Then

\[
\sum_i b_i=2v_p(I_p)
\]

and

\[
\boxed{
\log_p|B/(T^s,\Phi_p)|
=
\sum_i\min(s,b_i).
}
\tag{530}
\]

Consequently,

\[
\boxed{
\log|B/(T^s,D_Q)|
\le sn\log Q.
}
\tag{531}
\]

For the primorial \(Q\) in (511),

\[
\log Q=(4+o(1))\log\log n.
\]

The total overlap therefore costs at most

\[
O(sn\log\log n),
\]

compared with the natural diagonal cost \(s n\log n\) when the logarithmic root discriminant is a positive proportion of \(\log n\).

There is an even sharper formula in the mildly ramified case.

Write the reduction of \(F\) over an algebraic closure of \(\mathbb F_p\) as

\[
\overline F(X)=\prod_u(X-u)^{e_u}.
\]

If every multiplicity satisfies \(2e_u-2<p-1\), then the Smith exponents contributed by the fibre at \(u\) are precisely

\[
0,2,4,\ldots,2e_u-2.
\]

In particular,

\[
\boxed{
2v_p(I_p)=\sum_u e_u(e_u-1).
}
\tag{532}
\]

**Reason.** Modulo \(\pi^s\), for \(s\le p-1\), the local diagonal algebra is described by

\[
\overline{\mathbb F}_p[x,y]/
\left(
x^{e_u},
\frac{y^{e_u}-x^{e_u}}{y-x},
(y-x)^s
\right).
\]

Multiplication by \(y-x\) identifies the first two relations with the image of multiplication by \(y-x\) in the truncated tensor algebra

\[
\overline{\mathbb F}_p[x,y]/(x^{e_u},y^{e_u}).
\]

The Jordan block lengths of \(y-x\) there are

\[
2e_u-1,\ 2e_u-3,\ldots,1
\]

in the indicated characteristic range. Passing to its image shortens each by one, yielding the stated Smith exponents.

Thus the local part of the interaction is explicitly accounted for by repeated roots in the reduction.

For the composite orders central to (511), the direct overlap is identically zero by Theorem 16.

---

## 3. A quantitative positive result from the different

Although the ideals separate, integrality of the Taylor coefficients still produces a genuine restriction.

Suppose

\[
P(X,Z)=\sum_{\substack{0\le i<m\\0\le j<r}}
\varepsilon_{ij}X^iZ^j,
\qquad
\varepsilon_{ij}\in\{-1,0,1\},
\]

where \(m<n\), and assume

\[
P(\lambda,Z)\in T^sB.
\]

Expand

\[
P(X,1+T)=\sum_{j\ge0}P_j(X)T^j.
\]

Let \(j<s\) be the first index at which \(P_j\ne0\).

Since

\[
G(1)=\lambda^{1-n}F'(\lambda),
\]

comparison of the first nonzero Taylor coefficient gives

\[
\boxed{
F'(\lambda)\mid P_j(\lambda)
\quad\text{in }A.
}
\tag{533}
\]

The resulting norm bound can be improved substantially over the trivial coefficient estimate.

### Theorem 18. Quantitative diagonal lifting

Suppose \(L\le1\). Under the preceding assumptions, either the first \(s\) Taylor coefficients vanish literally or the first nonzero coefficient at \(j<s\) satisfies

\[
\boxed{
|\Delta_F|^{1/n}
\ll
e^{mL/n}
\binom r{j+1}
\sqrt{m\left(1+\frac{m\log n}{n}\right)}.
}
\tag{534}
\]

### Proof

Let \(z_1,\ldots,z_{n-2}\) be the unit-circle conjugates and write

\[
S_k=\sum_i z_i^k.
\]

The standard discriminant-energy estimate gives

\[
\sum_{k\le2m}\frac{|S_k|^2}{k}
\ll n\log n.
\]

For arbitrary \(|\beta_i|\le1\), write

\[
U_k=\sum_i\beta_i z_i^k.
\]

Fejér positivity implies

\[
\sum_{k=0}^{m-1}|U_k|^2
\ll
n^2+mn\log n.
\]

Indeed, after expanding the weighted Fejér sum, its kernel is nonnegative, so replacing \(\beta_i\overline{\beta_j}\) by \(1\) bounds the sum from above.

Now each coefficient of \(P_j\) has absolute value at most

\[
B_j=\binom r{j+1}.
\]

Choose the phases \(\beta_i\) so that

\[
\beta_iP_j(z_i)=|P_j(z_i)|.
\]

Cauchy–Schwarz gives

\[
\frac1n\sum_i|P_j(z_i)|
\ll
B_j\sqrt{m\left(1+\frac{m\log n}{n}\right)}.
\]

Apply AM–GM to the unit-circle evaluations and bound the exterior pair by

\[
|P_j(\lambda)P_j(\lambda^{-1})|
\le (mB_j)^2e^{mL}.
\]

Finally, (533) and \(\deg P_j<n\) give

\[
|N(P_j(\lambda))|\ge|\Delta_F|.
\]

Combining these estimates proves (534). ∎

### Consequence

Suppose that, for some \(\delta>0\),

\[
|\Delta_F|^{1/n}\ge n^{1/2+\delta}.
\]

When \(r\le H^A\), the theorem forces literal vanishing of the first

\[
\boxed{
\min\left\{s,\left(\frac{\delta}{A}-o(1)\right)
\frac{H}{h}\right\}
}
\tag{535}
\]

Taylor coefficients, where \(H=\log n\) and \(h=\log H\).

For the full primorial window \(r=H^{4+o(1)}\), this means approximately

\[
\frac{\delta H}{4h}
\]

literal zeros at \(Z=1\).

This is a genuine lifting theorem using the different. Unfortunately, it requires a lower bound on the discriminant, and the number of forced zeros is too small for our intended contradiction.

## 4. Why strengthening this lifting theorem is difficult

The next result shows that the obstruction is quantitative and substantial.

Define

\[
c(r,s)=\sum_{j=1}^s
\log\left(1+\binom rj\right).
\]

Then

\[
c(r,s)\ll s^2\log(2r/s).
\]

Consider the \(2^{mr}\) binary polynomials in the same coefficient box as before.

There are at most

\[
\exp(mc(r,s))
\]

possible collections of their first \(s\) literal Taylor coefficients at \(Z=1\).

This follows directly by bounding each Taylor coefficient separately.

### Theorem 19. Simultaneous short relations with literal diagonal zeros

If

\[
\boxed{
mr\log2>
2\log I_Q+mc(r,s),
}
\tag{536}
\]

then there exists a nonzero ternary polynomial \(P\) of widths \(m,r\) such that

\[
(Z-1)^s\mid P(X,Z)
\]

literally in \(\mathbb Z[X,Z]\), and simultaneously

\[
\boxed{
P(\lambda,Z)\in
(Z-1)^sD_Q(Z)B.
}
\tag{537}
\]

This includes all prime-axis factors and arbitrary ramification.

**Proof.**

Choose a largest class of binary polynomials having identical first \(s\) Taylor coefficients.

Fix one member \(P_0\) of that class. For each other member, the polynomial

\[
R_P(X,Z)=\frac{P(X,Z)-P_0(X,Z)}{(Z-1)^s}
\]

is integral.

Map these quotients into \(B/D_QB\), which has cardinality \(I_Q^2\).

Condition (536) guarantees two distinct quotients with the same image. Their original binary polynomials have a nonzero ternary difference satisfying both conclusions. ∎

For our primorial choice,

\[
r=Q-1=H^{4+o(1)}.
\]

Every diagonal depth

\[
s=o\left(\sqrt{\frac r{\log r}}\right)
\]

costs only \(o(mr)\) additional entropy.

In particular, one can impose literal diagonal multiplicity

\[
s=H^{2-\varepsilon}
\]

for every fixed \(\varepsilon>0\), essentially for free in the original pigeonhole argument.

Compare this with (535).

| Quantity | Scale |
|---|---:|
| Literal multiplicity currently forced by the different | \(H/h\) |
| Literal multiplicity available at negligible additional cost | \(H^{2-o(1)}\) |
| Multiplicity sufficient to exclude a ternary row of width \(r\) | \(O(\sqrt r)\) |

Even a substantial improvement of Theorem 18 would still fall inside the inexpensive range.

There is also a complementary obstruction for large \(s\). A nonzero ternary polynomial of degree \(r\) has multiplicity at \(1\) at most \(4\sqrt r+O(1)\), by an elementary polynomial moment test. Nevertheless, for sufficiently wide binary boxes, the determinant budget forces modular diagonal multiplicities far beyond this bound.

Thus a universal lifting principle at arbitrary depth is false.

---

## 5. A seven-term obstruction in genuine Salem polynomials

This is arguably the most useful discovery of the round.

It refutes the proposed binary separation test as a general consequence of large primitive resultants.

Return to the plastic family

\[
U(X)=X^3-X-1,\qquad
V(X)=1-X^2-X^3,
\]

\[
P_k(X)=X^kU(X)-V(X).
\]

Let \(F_k\) be its irreducible Salem factor and \(\lambda_k\) its Salem root.

For sufficiently large \(k\),

\[
n=\deg F_k=k+O(1),
\qquad
\lambda_k\longrightarrow\theta
=1.324717957\ldots.
\]

Consider the following polynomial with exactly seven nonzero coefficients:

\[
\boxed{
S(X,Y)=
1+X+Y+XY+X^2Y+XY^2+X^2Y^2.
}
\tag{538}
\]

A direct calculation gives

\[
V(X)U(Y)-U(X)V(Y)=(X-Y)S(X,Y).
\tag{539}
\]

The significance of this identity becomes apparent using the defining equation of the Salem family.

### Theorem 20. Simultaneous seven-term rotation relation

Whenever \(Q\mid k\),

\[
\boxed{
S(\lambda_k,\lambda_k Z)
\in D_Q(Z)B.
}
\tag{540}
\]

Explicitly, the binary polynomial

\[
\boxed{
1+X+XZ+X^2Z+X^3Z+X^3Z^2+X^4Z^2
}
\tag{541}
\]

belongs to the kernel of every rotation reduction map associated with a divisor \(m>1\) of \(Q\).

Its \(X\)-degree is only four, and its \(Z\)-degree is only two.

### Proof

Work in the tensor algebra with coordinates \(X,Y\). Since both satisfy \(P_k=0\),

\[
V(X)=X^kU(X),\qquad
V(Y)=Y^kU(Y).
\]

Substitute in (539):

\[
(X-Y)S(X,Y)
=
U(X)U(Y)(X^k-Y^k).
\]

In the off-diagonal algebra, multiplication by \(X-Y\) is injective. Cancelling gives

\[
S(X,Y)
=
U(X)U(Y)\frac{X^k-Y^k}{X-Y}.
\]

Now put \(Y=XZ\). This gives

\[
S(X,XZ)
=
X^{k-1}U(X)U(XZ)
(1+Z+\cdots+Z^{k-1}).
\]

Since \(Q\mid k\),

\[
D_Q(Z)\mid 1+Z+\cdots+Z^{k-1}.
\]

The conclusion follows. ∎

### This happens at the exact primorial scale of (511)

We can arrange that \(Q\) is exactly the largest primorial below \(H^4/h^4\).

Take successive primorials \(Q\), choose \(H_0\) satisfying

\[
H_0^4/(\log H_0)^4=2Q,
\]

and choose \(k\) to be a multiple of \(Q\) sufficiently close to \(e^{H_0}\).

Then the associated Salem degrees satisfy the required primorial condition.

Thus (541) gives a genuine failure of injectivity throughout the proposed rotation windows, for arbitrarily large degrees.

### 5.1. The primitive indices can still be large

This is particularly revealing because the plastic family from the previous round satisfies

\[
\log J_m\asymp n\varphi(m)
\]

for sufficiently large \(m\le n^{1/1000}\).

Our primorial divisors are within that range.

Consequently, these Salem polynomials have very large primitive indices and nevertheless admit the same seven-term binary relation at all the relevant orders.

The implication we established previously,

\[
\text{binary injectivity}\Longrightarrow
\text{large primitive index},
\]

is therefore extremely far from reversible.

In particular, the arithmetic separation criterion (522) would require a special argument using \(\lambda\to1\).

### 5.2. Adding literal diagonal conditions

The seven-term relation also survives many diagonal constraints.

Take a ternary polynomial \(W\) divisible by \((Z-1)^s\). Then

\[
P(X,Z)=S(X,XZ)W(Z^3)
\]

is still ternary.

This is because the \(Z\)-exponents of \(S(X,XZ)\) lie in \(\{0,1,2\}\), so consecutive translated copies do not overlap.

Moreover,

\[
(Z-1)^s\mid P(X,Z)
\]

literally, and

\[
P(\lambda_k,Z)\in (Z-1)^sD_Q(Z)B.
\]

By the ordinary binary moment pigeonhole argument, such nonzero \(W\) exist with degree

\[
O(s^2\log(2s)).
\]

Hence even an \(X\)-degree-four relation can absorb diagonal depths up to approximately

\[
\sqrt{r/\log r}
\]

within a \(Z\)-degree budget \(r\).

This directly obstructs the idea that a growing number of diagonal conditions necessarily eliminates short rotation relations.

---

## 6. A stronger necessary condition than a single short relation

Although individual relations are insufficient, we obtained a potentially useful refinement involving the dimension of their space.

Let

\[
T=\tau(Q)
\]

and take the central divisors

\[
\mathcal S=
\left\{
m\mid Q:
\left|\log m-\tfrac12\log Q\right|
\le h^{2/3}
\right\}.
\]

Then

\[
|\mathcal S|=(1-o(1))T
\]

and, writing

\[
t=\sum_{m\in\mathcal S}\varphi(m),
\]

we have

\[
t=H^2T^{1+o(1)}.
\]

Under the hypothetical near-Dobrowolski assumption, choose

\[
m_X=\left\lceil nT^{-1/4}\right\rceil,
\qquad
s=\left\lceil HT^{5/8}\right\rceil.
\]

The joint determinant cost is bounded by

\[
\log\left|B/(T_0^sD_{\mathcal S})\right|
\le
sn(H+O(1))+n(H+o(H)),
\qquad T_0=Z-1.
\]

But

\[
m_Xt=nH^2T^{3/4+o(1)},
\]

so

\[
\frac{snH+nH}{m_Xt}
=
T^{-1/8+o(1)}
\longrightarrow0.
\]

The simultaneous congruences therefore force a binary fibre containing

\[
2^{(1-o(1))m_Xt}
\]

elements.

This has two consequences.

**First**, the ternary differences span a rational vector space of dimension

\[
(1-o(1))m_Xt.
\]

Indeed, a \(k\)-dimensional affine subspace contains at most \(2^k\) binary vectors.

**Second**, one can choose a difference whose coefficient matrix has rank

\[
(1-o(1))t.
\]

To see this, count matrices whose rows lie in a subspace of codimension \(u\). Choosing spanning rows and then bounding the remaining binary choices gives an upper bound

\[
(t+1)m_X^t2^{t^2}2^{m_X(t-u)}.
\]

This is smaller than the available fibre size when \(u\) is a suitable \(o(t)\).

Meanwhile,

\[
s=HT^{5/8}\gg\sqrt t.
\]

Therefore these relations cannot have the demanded diagonal multiplicity literally. They must exploit the arithmetic of the different at high order.

We have thus upgraded the necessary condition from the existence of an isolated sparse relation to the existence of an almost full-dimensional system of such relations.

The seven-term example warns that high dimension by itself may still be inadequate, because many shifted copies of a fixed relation can generate a large space.

## 7. What remains

The results of this round can be summarized as follows.

| Question | Outcome |
|---|---|
| Can the diagonal interact directly with composite rotation ideals? | Exact integral CRT separation |
| Can ramification restore that interaction? | Only through specified prime-axis overlaps |
| Does the different force literal Taylor zeros? | Yes, quantitatively, at moderate depth |
| Does that depth contradict the ternary pigeonhole construction? | No |
| Does a large primitive index guarantee binary separation? | No, even for genuine Salem polynomials |
| Can near-Dobrowolski examples have only a few exceptional short relations? | No, the relations must span almost the entire coefficient space |
| Is (511) proved? | No |

## 8. My recommendation

I would change the target of the next investigation.

The seven-term polynomial (538) suggests that we should study **why the short relations exist**, specifically whether large families of them necessarily arise from low-complexity rational relations between conjugates.

For the plastic family they arise from the single equation

\[
\lambda^k=\frac{V(\lambda)}{U(\lambda)}.
\]

This is exactly a Boyd-type representation with a fixed Pisot seed. It prevents the exterior root from approaching one.

That suggests a potentially useful inverse problem:

> Suppose that a Salem polynomial of large degree has an almost full-dimensional family of short relations satisfying the simultaneous diagonal and rotation congruences. Must those relations arise from a rational-function identity of controlled complexity for a power of its Salem root?

The objective would be to extract an identity

\[
\boxed{
\lambda^k=\frac{V(\lambda)}{U(\lambda)}
}
\]

with sufficiently strong restrictions on the degrees, heights and exterior roots of \(U,V\) to obtain a Mahler-measure lower bound.

There is no established inverse theorem of the required strength here. In particular, the dimension estimate alone does not justify such an extraction. We would need to exploit closure under multiplication, the structure of the annihilator ideal, and the fact that the relations come from a single irreducible polynomial.

I consider that a more promising next step than further attempts to increase the diagonal multiplicity. The latter now faces both an exact algebraic separation theorem and explicit Salem counterexamples to its intended lifting mechanism.

The cloud workspace remains unavailable, so these results have been developed mathematically with the agents and have not yet been added to the repository.

---

## 678 · User

Continue with the multi-agent approach. Let us try to extract a Boyd-type rational-function identity of controlled complexity from the short relations and use it to improve Dobrowolski asymptotically in the unrestricted case.

---

## 679 · Assistant

I’ll split the work between extracting a rational identity, testing what complexity bounds would improve Dobrowolski, and looking for examples where many short relations coexist without a useful identity.

---

## 680 · Assistant

We have a stronger result on what an extracted identity would buy. The argument uses the norm of the numerator and its reciprocal, and removes the need to bound the coefficients in advance. I’m checking the contribution from roots very close to the unit circle, which determines the degree range.

---

## 681 · Assistant

We found an obstruction to the extraction step. An explicit irreducible Salem family has all the rotation indices equal to one, yet it rules out low-degree rational identities across a wide range of exponents. I’m checking how far that obstruction extends and which extra information a small-\(L\) proof would need.

---

## 682 · Assistant

The counterexample also works with a nontrivial rotation quotient. I get an exact index of \((4^Q+1)/5\) for one choice of parameters. That makes it possible to test the extraction claim without relying on rotation congruences that hold automatically.

---

## 683 · Assistant

I found a sign error in the provisional index. At \(x^Q=-1\), the last term of the polynomial contributes \(+x\). For even \(Q\), the corrected index is \(4^{Q/2}(\alpha^{Q/2}+\alpha^{-Q/2})\), where \(\alpha+\alpha^{-1}=15/4\). It’s still nontrivial and has logarithm of order \(Q\).

---

