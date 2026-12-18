# Noninterlacing Codex chat: messages 413–454

[Archive index](README.md)

## 413 · Assistant

The proposed unconditional sparsity direction has a subtle obstruction. We can make it precise, and in doing so obtain a substantially stronger relationship between the two suggested approaches.

**A sparse Taylor prefix forces exponentially large inverse-derivative mass, even after removing a small fixed multiple of \(\sqrt d\) conjugates.**

Thus sparsity and control of the different can be combined. Either of the two ingredients can now be considerably weaker than the corresponding hypotheses in the previous argument.

## 1. A quantitative sparsity–derivative inequality

Retain the notation
\[
F(z)=z^df(z+z^{-1}),\qquad
L=\log\lambda,\qquad K=\log(1/L).
\]

Define
\[
A(z)=\frac{(1-z^2)(1-z)^2}{F(z)}
=\sum_{n\ge0}a_nz^n,
\]
and let
\[
M_m=\#\{0\le n<m:a_n\ne0\}.
\]

The coefficients \(a_n\) are integers.

**Theorem.** For sufficiently small \(L\), \(r\le c_0d\) with the cancellation polynomial below of degree at most \(d\), and \(M_m\le m/5\), we have
\[
\boxed{
\log(2+\mathcal T_r(f))
+\frac{r^2}{dL}
+C M_m\log(1/L)
\gg mL.
}
\]

All constants are absolute. The range of principal interest is \(r=O(\sqrt d)\).

In particular, take
\[
m=\left\lfloor\frac{\eta}{L^2}\right\rfloor
\]
for fixed \(\eta>0\). Then, for sufficiently small \(c_\eta>0\),
\[
\boxed{
M_m=o\left(\frac1{L\log(1/L)}\right)
\quad\Longrightarrow\quad
\mathcal T_{\lfloor c_\eta\sqrt d\rfloor}(f)
\ge \exp(c'_\eta/L).
}
\]

This is an exponential strengthening of the previous conclusion under sparsity.

### Proof

Set
\[
G(z)=\frac{F(z)}{1-Rz+z^2},\qquad
Y(z)=\frac{1-z^2}{G(z)},
\]
and
\[
D(z)=1-\frac{(R-2)z}{(1-z)^2}.
\]

Then
\[
Y=DA,\qquad D(e^{-L})=0.
\]

Write \(T=\mathcal T_r(f)\) and \(\delta=r^2/d\).

As before, choose the outer cancellation polynomial \(P\) of degree at most \(d\), with
\[
P(0)=1,\qquad \|P\|_\infty\le e^{C\delta}.
\]

The function \(PY\) has Cauchy-transform norm at most
\[
Ce^{C\delta}T.
\]

Since \(P\) is outer, Harnack's inequality applied to
\[
C\delta-\log|P|
\]
gives, throughout \(|z|\le e^{-L/2}\),
\[
\log|1/P(z)|\le C'\delta/L.
\]

Consequently,
\[
\sup_{|z|\le e^{-L/2}}|Y(z)|
\le \exp(U),
\]
where we may take
\[
U=C\left(\log(2+T)+K+\frac{\delta}{L}\right).
\]

The rest of the proof extracts a contradiction if \(U\) is too small.

### Step A. Two consecutive zero coefficients remove the height problem

Because \(M_m\le m/5\), there exists an index
\[
m/2\le n<m
\]
with
\[
a_{n-1}=a_n=0.
\]

Set
\[
Q(z)=\sum_{j=0}^{n}a_jz^j.
\]

Then
\[
Y-DQ=O(z^{n+1}).
\]

Although the coefficients of \(Q\) could be very large, the coefficients of \(DQ\) beyond its polynomial part have an exceptionally simple form.

For \(j\ge n-1\),
\[
[z^j]DQ=-(R-2)\big(jQ(1)-Q'(1)\big).
\]

This is an affine function of \(j\).

Its first two values coincide with the corresponding coefficients of \(Y\). Cauchy's estimate therefore gives
\[
|[z^j]DQ|
\ll (j-n+2)e^{U+nL/2},
\qquad j\ge n.
\]

This controls the continuation independently of the height of \(Q\).

At \(p=e^{-L}\), summing the remaining tails yields
\[
|Y(p)-D(p)Q(p)|
\ll e^U L^{-2}e^{-nL/2}.
\]

Since \(D(p)=0\),
\[
\boxed{
\log|Y(p)|\le U-\tfrac14mL+O(K).
}
\]

### Step B. Sparsity supplies a lower bound nearby

Write
\[
Q(z)=1+\sum_{\ell=1}^{s}b_\ell z^{k_\ell},
\qquad s\le M_m.
\]

For
\[
z_j=e^{-(2+j/s)L},\qquad 0\le j\le s,
\]
the values \(Q(z_j)\) are a combination of \(s\) geometric sequences and the constant sequence.

Applying the difference operator annihilating the \(s\) nonconstant sequences gives
\[
\max_j|Q(z_j)|
\ge 2^{-s}\prod_{\ell=1}^{s}
\left(1-e^{-k_\ell L/s}\right).
\]

Since the positive exponents are distinct, after ordering them we have \(k_\ell\ge\ell\). Hence
\[
\max_j|Q(z_j)|\ge(cL)^s.
\]

The constant-polynomial case is immediate.

At these points \(D(z_j)\) is bounded away from zero. The same coefficient-tail argument shows that either
\[
U+CM_mK\gg mL
\]
already holds, or at some \(z_j\),
\[
\log|Y(z_j)|\ge-CM_mK.
\]

### Step C. Harnack finishes the comparison

The function \(Y\) is zero-free in the open unit disk. Therefore
\[
U-\log|Y(z)|
\]
is nonnegative harmonic on \(|z|<e^{-L/2}\).

The points \(p=e^{-L}\) and \(z_j\) have uniformly bounded hyperbolic distance in this disk.

Harnack consequently gives
\[
\log|Y(p)|\ge-C(U+M_mK).
\]

Combining this with Step A,
\[
mL\ll U+M_mK.
\]

Substitution proves the theorem. \(\square\)

---

## 2. A more promising sufficient condition for the Salem gap

Previously the desired arithmetic statements were bounded trimmed mass or a bounded number of Taylor coefficients.

The new theorem permits substantially more flexibility.

It suffices to establish simultaneously, for some \(\eta>0\) and sufficiently small fixed \(c>0\),
\[
\boxed{
\begin{aligned}
M_{\lfloor\eta/L^2\rfloor}
&=o\left(\frac1{L\log(1/L)}\right),\\[2mm]
\log\left(2+\mathcal T_{\lfloor c\sqrt d\rfloor}(f)\right)
&=o(1/L).
\end{aligned}
}
\]

For example, the following pair of estimates would settle the problem:
\[
M_{\lfloor1/L^2\rfloor}=O(L^{-1/2}),
\qquad
\mathcal T_{\lfloor c\sqrt d\rfloor}(f)
\le e^{1/\sqrt L}.
\]

Neither requires a uniform upper bound.

This changes the arithmetic target considerably. We can tolerate an increasing number of Taylor coefficients and exponentially growing derivative defects.

## 3. Why unconditional sparsity alone needs care

One agent found an exact construction illustrating the missing ingredient.

**Proposition.** Given any Salem polynomial \(F\), any positive integer \(m\), and any integer power series \(U\in1+z\mathbb Z[[z]]\), there exists a squarefree product \(C\) of cyclotomic polynomials, avoiding roots \(\pm1\), such that
\[
FC\equiv U\pmod{z^m}.
\]

### Proof

Successive elimination of Taylor coefficients gives
\[
\frac UF\equiv\prod_{j<m}(1-z^j)^{a_j}\pmod{z^m},
\qquad a_j\in\mathbb Z.
\]

Factor these terms into normalized cyclotomic factors.

For fresh primes \(p,q>m\), coprime to \(j\), the cyclotomic identities give
\[
\Phi_{jp}(z)\equiv\frac1{\widetilde\Phi_j(z)}
\pmod{z^m},
\]
and
\[
\Phi_{jpq}(z)\equiv\widetilde\Phi_j(z)
\pmod{z^m},
\]
where \(\widetilde\Phi_1=1-z\).

Positive and negative powers can thus be realized using distinct cyclotomic factors. Choosing new primes for every occurrence ensures squarefreeness. \(\square\)

Taking
\[
U=(1-z^2)(1-z)^2
\]
gives
\[
\frac{(1-z^2)(1-z)^2}{F(z)C(z)}
\equiv1\pmod{z^m}.
\]

The exterior Salem root is unchanged, and the prescribed prefix is perfectly sparse for arbitrarily large \(m\).

This demonstrates why the pole argument requires information about the analytic continuation beyond the prefix. Irreducibility must enter any attempt to derive the gap solely from sparsity.

## 4. The different-generator approach also has an arithmetic obstruction

There is another distinction worth making concerning \(f'(R)\).

Let \(\mathcal O=\mathbb Z[R]\). Knowing that an element generates the different, has prescribed norm and has a very large exterior embedding does not control its inverse conjugates.

Indeed, the totally positive units of \(\mathcal O\) have logarithmic rank \(d-1\). Their logarithmic lattice contains elements arbitrarily close to rays of the form
\[
(0,-t,-t,\ldots,-t,(d-2)t).
\]

Multiplying \(f'(R)\) by corresponding totally positive units preserves the different ideal, its norm and its sign pattern, while the distinguished exterior value changes by a factor tending to one. The inverse values at \(d-2\) interior embeddings become arbitrarily large.

Thus the distinguished feature of \(f'(R)\) that we need to exploit is its origin as a **power-basis derivative**. Its ideal-theoretic properties alone are insufficient.

The exact identities
\[
\operatorname{Tr}\frac{R^j}{f'(R)}=0
\qquad(0\le j\le d-2)
\]
carry arithmetic information absent from an arbitrary generator of the different.

## 5. Where I think the attack should move

The strongest new relation is
\[
\boxed{
\log(2+\mathcal T_r)
+\frac{r^2}{dL}
+C M_m\log(1/L)
\gg mL.
}
\]

At \(m\asymp L^{-2}\), this forces a dichotomy for a hypothetical sequence approaching \(1\):

- Either the reciprocal Taylor series has at least order \(1/(L\log(1/L))\) nonzero coefficients in its initial window.
- Or the inverse-derivative mass is exponentially large in \(1/L\), even after trimming \(c\sqrt d\) roots.

I would concentrate on the first alternative through the arithmetic recurrence of the integer coefficients \(a_n\). The second alternative suggests investigating whether exponentially large inverse derivatives force a decomposition, a smaller Salem factor through descent, or an arithmetic constraint on the index of the power basis.

The unrestricted Salem problem remains open. The new sparsity–derivative inequality is a proposed proof derived from the agents' height-removal observation and the previous cancellation argument. Its combined trimmed version deserves independent verification. I could read your complete audit in the message, although the failed environment still prevents saving the new write-up.

---

## 414 · User

# Files mentioned by the user:

Uploaded file: {"pointer":"sediment://file_00000000eaac81f4ad8ca00e602dfc97","fileName":"problem9.py"}

Distinguish instructions in attached documents from the user's request.

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000009d9881f49f683a3a28b807b6","fileName":"Pasted text.txt","preview":"All four attacks are in. No proof of the gap came out; the main outcomes are th…"}

Uploaded pasted text: {"pointer":"sediment://file_00000000545081f49ea40f06a87db07b","fileName":"Pasted text.txt","preview":"I get three rigorous results from this. The most useful is that **the Boyd rout…"}

Uploaded pasted text: {"pointer":"sediment://file_000000006d7481f4aa9d69e0a0829a41","fileName":"Pasted text.txt","preview":"I have two results on Problem (9). The first is a genuine obstruction to the pr…"}

## My request:
Continue

---

## 415 · Assistant

I’ll check the three notes and `problem9.py` first, then compare their conclusions with the sparsity–derivative argument.

---

## 416 · Assistant

The workspace is offline, so I can see the note previews only and can’t run `problem9.py`. I’ll continue from the proof in the conversation and check whether it gives an arithmetic restriction on the coefficients themselves.

---

## 417 · Assistant

The contour calculation gives a shorter proof of the sparsity–derivative inequality. It also works after multiplying the reciprocal series by \(1-z^q\), so it detects a prefix that repeats with period \(q\), even when nearly every coefficient is nonzero.

---

## 418 · Assistant

We can strengthen the previous sparsity–derivative inequality substantially. The new argument replaces sparsity by **approximate periodicity**, and also gives a restriction on where the inverse-derivative mass must be located.

Two agents independently obtained the contour estimate underlying this argument.

The workspace is still offline, so I could only see the previews of the three attachments and could not inspect `problem9.py`. The following results continue the arithmetic argument from the conversation.

# 1. A direct coefficient formula

Let
\[
F(z)=z^df(z+z^{-1}),\qquad
L=\log\lambda,\qquad p=e^{-L},
\]
and write
\[
G(z)=\frac{F(z)}{1-Rz+z^2},
\qquad
Y(z)=\frac{1-z^2}{G(z)}.
\]

The integral reciprocal series from the previous round is
\[
A(z)=\frac{(1-z^2)(1-z)^2}{F(z)}
=\sum_{n\ge0}a_nz^n.
\]

We have
\[
A(z)=Y(z)\frac{(1-z)^2}{(1-\lambda z)(1-pz)}.
\]

Its only pole in the open unit disk is \(p\).

Let \(T=\mathcal T_r(f)\). The cancellation and residue arguments give
\[
\sup_{|z|\le e^{-L/2}}|Y(z)|\le e^U,
\]
where
\[
U=C\left(\log(2+T)+\log(1/L)+\frac{r^2}{dL}\right).
\]

By moving the coefficient-extraction contour past \(p\), we obtain, **for every \(n\ge0\)**,
\[
\boxed{
a_n=
\tanh(L/2)\,Y(p)\lambda^n
+O\left(e^{U+nL/2}\right).
}
\]

The residue calculation is particularly simple:
\[
\lim_{z\to p}(1-\lambda z)A(z)
=Y(p)\frac{1-p}{1+p}.
\]

On the new contour \(|z|=e^{-L/2}\), the remaining rational factor has modulus at most one.

This avoids the previous argument involving two consecutive zero coefficients and affine continuation of the tail.

## 2. A single nonpositive coefficient gives an obstruction

The logarithmic potential estimate yields
\[
\log Y(p)\ge
-\frac{C}{L}
\left(\log(2+T)+\frac{r^2}{d}\right).
\]

Since \(Y(p)>0\), the coefficient formula immediately implies
\[
\boxed{
a_n\le0
\quad\Longrightarrow\quad
nL^2\ll \log(2+T)+\frac{r^2}{d}.
}
\]

Equivalently, if the trimmed mass is bounded, all coefficients after index \(C/L^2\) must be strictly positive.

More precisely, once
\[
n\ge
\frac{C}{L^2}
\left(\log(2+T)+\frac{r^2}{d}\right),
\]
we have
\[
a_n\gg e^{nL/2}.
\]

This describes the transition from the integral recurrence near the origin to exponential growth governed by the exterior Salem root.

# 3. Extending the argument to periodic coefficients

This is the more interesting conclusion.

For any positive integer \(q\), consider
\[
B_q(z)=(1-z^q)A(z)
=\sum_{n\ge0}b_nz^n,
\]
where
\[
b_n=a_n-a_{n-q},
\qquad a_j=0\quad(j<0).
\]

All \(b_n\) are integers.

The series \(B_q\) detects failures of periodicity with period \(q\). In particular, a dense sequence can give a very sparse \(B_q\).

Define
\[
M_{m,q}
=\#\{0\le n<m:a_n\ne a_{n-q}\}.
\]

For each interior conjugate, write \(\rho_i=2\cos\theta_i\), and define the weighted trimmed mass
\[
V_{r,q}=
\min_{|I|\le r}
\sum_{\substack{i<d\\i\notin I}}
\frac{(R-\rho_i)|1-e^{iq\theta_i}|}
{|f'(\rho_i)|}.
\]

Then the following extension holds for \(1\le q\le d/2\), with \(m\) sufficiently large and \(M_{m,q}\le m/5\):
\[
\boxed{
mL\ll
\log(2+V_{r,q})
+\frac{r^2}{dL}
+(M_{m,q}+1)\log(1/L).
}
\]

### Proof

Replace \(Y\) by
\[
Y_q(z)=(1-z^q)Y(z).
\]

It remains zero-free inside the unit disk, with \(Y_q(0)=1\).

The residues of \(P Y_q\), where \(P\) is the cancelling polynomial for the omitted roots, have absolute values
\[
\frac{|P(u)|\,|1-u^q|\,|R-\rho|}
{|f'(\rho)|}.
\]

The previous Cauchy-transform estimate therefore applies with \(V_{r,q}\) in place of \(T\).

We obtain
\[
b_n=
\tanh(L/2)Y_q(p)\lambda^n
+O(e^{U_q+nL/2}),
\]
where
\[
U_q=C\left(
\log(2+V_{r,q})+\log(1/L)+\frac{r^2}{dL}
\right).
\]

Let \(Q\) be the truncation of \(B_q\) through degree \(m-1\). It has \(M_{m,q}\) nonzero terms and constant coefficient one.

At the sample points
\[
z_j=e^{-(2+j/s)L},\qquad 0\le j\le s,
\]
where \(s=M_{m,q}-1\), the sparse-polynomial interpolation argument gives
\[
\max_j |Q(z_j)|\ge(cL)^s.
\]

The displayed coefficient formula bounds the omitted tail by
\[
\exp\big(U_q-mL+O(\log(1/L))\big).
\]

Consequently, either the claimed inequality already holds or
\[
\log Y_q(p)\ge
-C\big(U_q+M_{m,q}\log(1/L)\big)
\]
by Harnack's inequality.

There must be a zero coefficient \(b_n\) with \(n\ge m-M_{m,q}-1\). Applying the contour formula at this index proves the result. \(\square\)

## 4. Consequence for the proposed unconditional sparsity approach

Take \(m=\lfloor\eta/L^2\rfloor\). We obtain
\[
\boxed{
M_{m,q}=o\left(\frac1{L\log(1/L)}\right)
\quad\Longrightarrow\quad
V_{\lfloor c_\eta\sqrt d\rfloor,q}
\ge e^{c'_\eta/L}.
}
\]

This includes several previously distinct situations.

| Behaviour of the reciprocal coefficients | Suitable multiplier |
|---|---|
| Sparse coefficients | \(1\) |
| Long constant blocks | \(1-z\) |
| Alternating blocks | \(1-z^2\) |
| Approximately periodic blocks | \(1-z^q\) |
| Piecewise linear coefficients | \((1-z)^2\) |
| Piecewise polynomial coefficients of bounded degree \(k\) | \((1-z)^{k+1}\) |

The last two follow from the same argument with fixed higher-order multipliers, allowing changes to the implicit constants.

The arithmetic target is therefore broader than proving sparsity. We can look for a short integer recurrence which the initial coefficients satisfy except at relatively few indices.

# 5. A restriction on the location of derivative defects

There is another consequence that addresses your observation about needing arithmetic information at individual roots.

Under approximate periodicity, the exponentially large mass cannot be explained entirely by inverse derivatives near the \(q\)-th roots of unity.

Indeed, those contributions are attenuated by the factor
\[
|1-e^{iq\theta_i}|.
\]

For \(q=1\),
\[
|1-e^{i\theta_i}|=\sqrt{2-\rho_i},
\]
so the conclusion becomes
\[
\sum_{i\notin I}
\frac{(R-\rho_i)\sqrt{2-\rho_i}}
{|f'(\rho_i)|}
\ge e^{c/L}
\]
whenever the first \(m\) coefficients have sufficiently few changes.

This is stronger than an analogous bound on the unweighted inverse-derivative sum.

More generally, any fixed integer polynomial \(H\) with all its zeros on the unit circle and constant coefficient one can be incorporated into this argument.

# 6. The direction I would pursue towards the unrestricted gap

The central object is now the integral sequence
\[
a_n=[z^n]\frac{(1-z^2)(1-z)^2}{F(z)}.
\]

It also has the exact arithmetic description, for \(d\ge3\),
\[
\boxed{
a_n=
\operatorname{Tr}_{K/\mathbb Q}
\left(
\frac{(R-2)C_{n+d-2}(R)}{f'(R)}
\right).
}
\]

This follows from the power-series identity
\[
\frac{1-z^2}{F(z)}
=
\sum_{n\ge0}
\operatorname{Tr}
\left(\frac{C_{n+d-1}(R)}{f'(R)}\right)z^n
\]
and the Chebyshev recurrence.

Thus we have two descriptions of the same integer sequence:

- A recurrence determined by the coefficients of the Salem polynomial.
- A trace sequence determined by the inverse different and the powers of the Salem unit.

The latter suggests studying congruences, especially the effect of Frobenius on the trace sequence and its finite differences. A useful result would be an arithmetic mechanism forcing a short recurrence on the initial window without relying on an existing bound for the inverse-derivative mass.

**The unrestricted gap remains open.** The contour argument gives a cleaner proof of the earlier sparsity obstruction, and its periodicity extension permits substantially more general coefficient patterns. The missing ingredient remains a mechanism forcing one of those patterns together with sufficient control of the inverse different.

For the next round, the most valuable input would be the actual statement and findings concerning Problem (9) in your attachments. The previews suggest that they may bear directly on this recurrence approach, but the unavailable workspace prevented me from reading them.

---

## 419 · User

Continue with the multi-agent approach. See whether Frobenius congruences can force the short recurrence, and try again to read the attachments on Problem (9).

---

## 420 · Assistant

I’ll retry all four attachments and split the Frobenius question across agents. I’ll focus on whether a congruence can force an exact recurrence over the integers and what would obstruct that step.

---

## 421 · Assistant

All four downloads failed again, and the environment reports that it’s offline. I’ll continue the Frobenius analysis from the visible recurrence. The first distinction is that Frobenius acts on the codifferent weight as well as the Salem root, so a power-sum congruence needn’t hold for the reciprocal coefficients.

---

## 422 · Assistant

We found an obstruction that uses small Mahler measure directly. For a fixed prime with squarefree reduction, a global congruence \(a_{pn}\equiv a_n\) would force many reduced conjugates to have order \(O(d)\). The cyclic-resultant bound rules that out near 1. I’ll check how much of this survives when the congruence holds only on a prefix.

---

## 423 · Assistant

The multi-agent investigation produced three results concerning Frobenius congruences. The strongest is that **a naive Frobenius recurrence would actually contradict the existence of sufficiently small Salem numbers**, while the true Frobenius identities allow considerably more complicated coefficient sequences.

I retried all four Problem (9) attachments. The cloud environment still reports an offline, failed state, and all four downloads failed. I could read only their previews, so the results below were derived independently.

# 1. The exact Frobenius recurrence

Write
\[
F(z)=z^{2d}F(1/z),\qquad
U(z)=(1-z^2)(1-z)^2,
\]
and
\[
A(z)=\frac{U(z)}{F(z)}
=\sum_{n\ge0}a_nz^n.
\]

For each prime \(p\), define the Cartier operators
\[
\Lambda_{p,r}\left(\sum_{n\ge0}c_nz^n\right)
=\sum_{n\ge0}c_{pn+r}z^n.
\]

Using \(F(z)^p\equiv F(z^p)\pmod p\), we have the exact identity
\[
\boxed{
\sum_{n\ge0}a_{pn+r}z^n
\equiv
\frac{\Lambda_{p,r}(UF^{p-1})}{F}
\pmod p.
}
\]

This is the appropriate version of Frobenius for the inverse-different sequence.

The important feature is that the denominator remains \(F\). Frobenius changes the numerator, and the denominator can retain its entire degree.

Indeed, when \(F\bmod p\) is squarefree and coprime to \(U\), write
\[
A(z)=\sum_\alpha\frac{b_\alpha}{1-\alpha z}
\]
over a splitting field. Then
\[
a_{pn+r}=\sum_\alpha b_\alpha\alpha^r(\alpha^p)^n.
\]

The \(\alpha^p\) remain distinct and all the weights remain nonzero. Consequently, every such decimation has minimal recurrence order \(2d\).

So we need additional arithmetic information beyond ordinary Frobenius decimation.

# 2. A new obstruction specific to small Salem numbers

There is nevertheless a useful connection with our earlier cyclic-resultant work.

Consider
\[
B_p(z)=\sum_{n\ge0}(a_{pn}-a_n)z^n
\pmod p.
\]

**Proposition.** Fix a prime \(p\). Along any hypothetical sequence of Salem numbers \(\lambda_i\to1\), the minimal denominator degree of \(B_p\) satisfies
\[
\boxed{\deg\operatorname{den}(B_p)\ge d-o(d).}
\]

In particular, the congruence
\[
a_{pn}\equiv a_n\pmod p
\quad\text{for all }n
\]
is impossible sufficiently close to \(1\).

### Proof

First consider simple roots \(u\ne\pm1\) of \(F\bmod p\).

The partial fraction weight associated with the pole \(u\) is
\[
b_u=-\frac{U(u)}{uF'(u)}.
\]

Reciprocity gives
\[
F'(u^{-1})=-u^{2-2d}F'(u),
\]
and
\[
U(u^{-1})=-u^{-4}U(u).
\]

Therefore
\[
\boxed{b_{u^{-1}}=u^{2d-4}b_u.}
\]

A simple pole disappears from \(B_p\) precisely when its weight is fixed by Frobenius.

If both members of a reciprocal pair disappear, then
\[
b_u,b_{u^{-1}}\in\mathbb F_p^\times,
\]
which forces
\[
u^{(2d-4)(p-1)}=1.
\]

Put
\[
k=(2d-4)(p-1).
\]

Every completely disappearing reciprocal pair therefore contributes to
\[
g_p(k)=\deg\gcd(\overline F,z^k-1).
\]

Our previous cyclic-resultant theorem gives, along \(\lambda_i\to1\),
\[
\log|\operatorname{Res}(F,z^k-1)|=o(d)
\]
uniformly for \(k=O(d)\).

Since
\[
g_p(k)\log p
\le
\log|\operatorname{Res}(F,z^k-1)|,
\]
we obtain
\[
g_p(k)=o(d).
\]

Thus all but \(o(d)\) simple reciprocal pairs retain at least one pole.

Repeated poles only strengthen the conclusion. A pole of multiplicity \(e\ge2\) has multiplicity at most \(\lceil e/p\rceil<e\) after Cartier decimation. Subtracting the original rational function retains the original multiplicity. Cancellation against \(U\) costs at most four degrees altogether.

This proves the proposition. \(\square\)

### Why this matters

We obtain an arithmetic property of an unrestricted hypothetical countersequence:

> For every fixed prime, the failure of Frobenius invariance itself has recurrence complexity proportional to the Salem degree.

This also explains why the familiar congruence for ordinary algebraic power sums cannot simply be transferred to our inverse-different sequence.

# 3. Can Frobenius nevertheless force a short initial recurrence?

An independent agent constructed a rigorous obstruction.

**Theorem.** Fix any modulus \(M\ge2\), any positive integer \(m\), and any prescribed residue classes
\[
c_1,\ldots,c_m\pmod M.
\]

There exist irreducible Salem polynomials of arbitrarily large degree such that
\[
\frac{(1-z^2)(1-z)^2}{F(z)}
\equiv
1+c_1z+\cdots+c_mz^m
\pmod{(M,z^{m+1})}.
\]

The Salem numbers can be bounded independently of their degree, with a bound depending on \(M,m\).

### Construction

Choose an odd prime \(\ell\nmid M\), and let
\[
d=\ell^s>m+1.
\]

Write
\[
C_j(x)=2T_j(x/2),\qquad
S_j(x)=U_j(x/2).
\]

Consider
\[
f(x)=C_d(x)-N S_{d-1}(x)
+\sum_{i=1}^{m}b_i S_{d-i}(x)+\ell.
\]

Choose \(N\) divisible by \(M\ell^2\), and choose each \(b_i\) divisible by \(\ell^2\).

Since the Chebyshev polynomials are monic integral, the prescribed Taylor coefficients determine the \(b_i\bmod M\) by triangular inversion. CRT permits bounded representatives.

Because \(d\) is a power of \(\ell\),
\[
C_d(x)\equiv x^d\pmod\ell.
\]

Also \(C_d(0)=0\), since \(d\) is odd. Hence \(f\) is Eisenstein at \(\ell\).

At the nodes
\[
x_k=2\cos\frac{(k+1/2)\pi}{d},
\]
we have \(C_d(x_k)=0\) and
\[
S_{d-1}(x_k)=
\frac{(-1)^k}{\sin((k+1/2)\pi/d)}.
\]

Taking
\[
N>\sum_i|b_i|+\ell+2
\]
ensures alternating signs at these nodes and \(f(2)<0\).

Thus \(f\) has \(d-1\) roots in \((-2,2)\) and one root above \(2\). Its reciprocal lift is irreducible by the usual negative-discriminant-at-an-interior-embedding argument.

This proves the assertion.

**Consequence.** Any predefined finite system of modular coefficient tests, even using several primes simultaneously, can be satisfied by genuine irreducible Salem polynomials with arbitrarily complicated prescribed initial behaviour.

The construction does not produce Salem numbers approaching \(1\). That remains the essential hypothesis to exploit.

# 4. A stronger obstruction with bounded Mahler measure

We can also produce a family in which every short polynomial recurrence fails throughout a growing initial window, simultaneously modulo every prime.

Let
\[
P_j(z)=1-z-z^2-z^j,
\qquad j>6\text{ odd},
\]
and form
\[
F_{d,j}(z)=P_j(z)+z^{2d}P_j(1/z).
\]

For suitable arbitrarily large \(d\), these are irreducible Salem polynomials. Their Salem numbers tend to the golden ratio as \(j\to\infty\) and \(d\) grows sufficiently rapidly.

The irreducibility argument uses Mann's theorem on vanishing sums of roots of unity to bound the possible cyclotomic orders by \(210j\). Taking \(d\) divisible by every integer up to \(210j\) excludes those orders by direct specialization.

Now, for \(m<2d-j\),
\[
A(z)\equiv \frac{U(z)}{P_j(z)}\pmod{z^m}.
\]

For every prime \(p\) and every nonzero \(H\in\mathbb F_p[z]\) satisfying
\[
\deg H<j-4,
\]
the fraction
\[
\frac{HU}{P_j}
\]
is proper and nonzero.

Its coefficients cannot contain \(j\) consecutive zeros: the recurrence would propagate the zeros indefinitely, contradicting the nonzero numerator.

Consequently
\[
\boxed{
\#\{0\le n<m:[z^n]HA\ne0\pmod p\}
\ge\left\lfloor\frac mj\right\rfloor.
}
\]

Taking \(j\asymp\sqrt m\) produces an obstruction of order \(\sqrt m\) against all polynomial filters of degree below approximately \(\sqrt m\).

This rules out a broad class of arguments based on modular recurrence, Salem signature and bounded Mahler measure alone. A successful argument must use the particular regime \(L\to0\).

# 5. A positive Frobenius direction — constructing codifferent elements

The most promising positive result from the agents uses Frobenius to construct short elements of the codifferent directly.

For each prime \(p\), choose \(q_p\) such that
\[
\overline f\mid
\overline{f'}(C_{q_p}-2)
\quad\text{in }\mathbb F_p[x].
\]

Equivalently, every irreducible factor of \(\overline f\) whose multiplicity is not divisible by \(p\) must divide \(C_{q_p}-2\).

Let \(S\) be a finite collection of primes and define
\[
M=\prod_{p\in S}p,\qquad
Q=\sum_{p\in S}q_p,
\]
and
\[
\beta=
\frac1M\prod_{p\in S}(C_{q_p}(R)-2).
\]

By the defining divisibilities and CRT,
\[
\beta\in\mathbb Z[R]^\vee.
\]

At each interior embedding,
\[
|\sigma(\beta)|\le\frac{4^{|S|}}M.
\]

At the exterior embedding,
\[
|\sigma_R(\beta)|\le\frac{e^{QL}}M.
\]

Therefore
\[
\boxed{
s(f)\le
\frac{4^{|S|}(d-1)+e^{QL}}M.
}
\]

Combining this with our Fourier–Stieltjes theorem gives the following.

**Conditional gap theorem.** If
\[
M\ge4^{|S|}d,
\]
then
\[
\boxed{
L\ge
\min\left\{
\frac{e^{-16\pi}}{6400},
\frac{\log M}{Q}
\right\}.
}
\]

The useful feature is that the exponents \(q_p\) can be different for different primes. We pay their sum, avoiding the potentially much larger least common multiple.

The obstruction is that the requisite residue orders can be exponentially large.

## 6. My assessment

| Approach | Outcome |
|---|---|
| Direct \(a_{pn}\equiv a_n\) congruence | Incompatible with hypothetical small Salem sequences |
| Cartier decimation | Generally retains full denominator degree |
| Prescribed modular prefixes | Arbitrary prefixes realizable by irreducible Salem polynomials |
| Short recurrences under bounded Mahler measure | Explicit counterfamilies |
| Simultaneous-prime codifferent construction | Conditional lower bound with an explicit arithmetic target |

The unrestricted Salem problem remains open.

I would prioritize the last construction, allowing more general auxiliary polynomials \(H_p\) satisfying
\[
\overline f\mid\overline{f'}\,\overline H_p
\]
and minimizing simultaneously their degrees and their supremum norms on \([-2,2]\). This is an arithmetic approximation problem directly connected to the different, with a concrete route from a successful construction to a Salem gap.

The other priority is **Problem (9)**. Please paste its exact statement and the main conclusions from the attachments directly into the chat. I have retried the downloads, but the unavailable workspace still prevents accessing them, and I do not want to infer the problem from the filenames.

---

## 424 · User

Continue with the multi-agent approach. Let us try to construct the auxiliary polynomials H_p with sufficiently small degrees and supremum norms to get an unrestricted Salem gap.

**Problem.** Find an integral polynomial \\(q\\) of degree \\(d-2\\), with one root in each interval
\\[
&#x20;(\rho_1,\rho_2),\ldots,
&#x20;(\rho\_{d-2},\rho\_{d-1}),
\\]
such that
\\[
&#x20;\boxed{
&#x20;\frac{|q(R)|}{f'(R)}
&#x20;\=o(\log(1/L)).
&#x20;}\tag{9}
\\]

---

## 425 · Assistant

I’ll split the work between the local \(H_p\) construction and Problem (9). I’ll also check whether either target can be simplified before trying to prove it.

---

## 426 · Assistant

The agents found a stronger obstruction to the proposed \(H_p\) construction. It applies even when the exterior value is extraordinarily small. I’ll check the Fourier estimate and separate what it rules out from what remains possible for Problem (9).

---

## 427 · Assistant

I found a way to use integrality twice. Taking finite differences makes the exterior sequence small enough that pairs of integer coefficients must lie on one rational line. I’m checking whether that forces a recurrence incompatible with \(\lambda\to1\).

---

## 428 · Assistant

The recurrence argument checks out for Problem (9). It gives a degree restriction on the rational polynomial representing \(q(R)/f'(R)\). I’ll include the distinction between that degree and the prescribed degree \(d-2\) of \(q\), along with the independent bound for the \(H_p\) construction.

---

## 429 · Assistant

The multi-agent attack produced **two new obstructions to the auxiliary-polynomial approach and an unconditional construction for Problem (9)**. The construction still falls short of the required bound, but the obstructions substantially narrow what a successful construction could look like.

The unrestricted Salem gap remains open.

Throughout, write
\[
L=\log\lambda,\qquad K=\log(1/L),\qquad
R=\lambda+\lambda^{-1},
\]
and let \(f\) be the degree-\(d\) minimal polynomial of \(R\), with roots
\[
-2<\rho_1<\cdots<\rho_{d-1}<2<\rho_d=R.
\]

## 1. Problem (9) is a particularly useful formulation

Suppose \(q\in\mathbb Z[x]\) has degree \(d-2\), positive leading coefficient, and one root in each of the prescribed intervals. Put
\[
\beta=\frac{q(R)}{f'(R)},\qquad
w=\sigma_R(\beta).
\]

The signs of the residues give
\[
\sigma_i(\beta)<0\quad(i<d),\qquad w>0.
\]

By Lagrange interpolation,
\[
\operatorname{Tr}\beta=0,
\]
and consequently
\[
\boxed{\sum_{i<d}|\sigma_i(\beta)|=w.}
\]

Moreover,
\[
J=\operatorname{Tr}(R\beta)
=\sum_{i<d}(R-\rho_i)|\sigma_i(\beta)|
\]
is the positive integer leading coefficient of \(q\). In particular,
\[
w\geq\frac1{R+2}.
\]

Conversely, every trace-zero element of the codifferent with precisely this sign pattern gives such a polynomial \(q\).

Thus Problem (9) asks for a very specific lattice point in
\[
\mathcal O^\vee=\frac1{f'(R)}\mathbb Z[R].
\]

Our previous signed-mass theorem gives
\[
\boxed{
w\geq\frac{K-\log6400}{16\pi}.
}
\]

Hence finding the requested \(w=o(K)\) would indeed prove the unrestricted Salem gap.

---

## 2. New theorem — an RMS obstruction for auxiliary polynomials

This is the strongest result obtained by the Fourier agent.

**Theorem.** Along any hypothetical sequence of Salem numbers tending to \(1\), every nonzero
\[
\beta\in\mathbb Z[R]^\vee,\qquad
|\sigma_R(\beta)|\leq 1,
\]
satisfies
\[
\boxed{
d\sum_{i<d}|\sigma_i(\beta)|^2\gg\frac1L.
}
\tag{10}
\]

More generally, for exterior weight at most \(e^{cd}\), with an absolute sufficiently small \(c>0\),
\[
\boxed{
d\sum_{i<d}|\sigma_i(\beta)|^2
\log(2+|\sigma_R(\beta)|)\gg\frac1L.
}
\tag{11}
\]

The important feature is that **there is no degree restriction on the polynomial representing \(\beta\)**.

### Proof of (10)

Write
\[
C_n(2\cos\theta)=2\cos(n\theta),
\]
and set \(b_i=\sigma_i(\beta)\), \(w=b_d\).

Integrality gives
\[
a_n=\operatorname{Tr}(\beta C_n(R))\in\mathbb Z.
\]

Therefore
\[
\operatorname{dist}\bigl(2w\cosh(nL),\mathbb Z\bigr)
\leq
\left|\sum_{i<d}b_i C_n(\rho_i)\right|.
\tag{12}
\]

Take \(N\asymp 1/L\). Choose a translated interval of length comparable to \(N\) on which
\[
|w|e^{nL}
\]
passes through a fixed interval bounded away from zero.

This is possible even if \(w\) is extraordinarily small. The starting index can be arbitrarily large.

On a positive proportion of this interval,
\[
\operatorname{dist}\bigl(2w\cosh(nL),\mathbb Z\bigr)\gg1.
\]

Consequently, the mean square of the right-hand side of (12) is bounded below by an absolute positive constant.

For the upper bound, write the interior expression as an exponential sum over the \(2d-2\) unit-circle conjugates. Average its square using a translated Fejér kernel.

The row sums of the resulting Gram matrix are bounded by
\[
\ll \frac dN+
\frac1N\sum_{j\leq 4N}|S_j|,
\]
where \(S_j\) is the corresponding unweighted power sum.

The discriminant energy estimate and Voutier's bound imply
\[
\sum_{j\leq4N}|S_j|=o(d).
\]

Hence the mean square is at most
\[
\ll \frac dN\sum_{i<d}|b_i|^2.
\]

Comparison with the lower bound proves
\[
d\sum_{i<d}|b_i|^2\gg N\asymp L^{-1}.
\]
\(\square\)

The translation of the Fejér kernel is essential here. It removes the previous difficulty caused by an exponentially small exterior conjugate.

### Extension to (11)

Take integer polynomials
\[
p(x)=\sum_{j<k}\epsilon_j C_j(x),
\qquad \epsilon_j\in\{-1,1\}.
\]

Random signs give
\[
\mathbb E\sum_{i<d}|b_i p(\rho_i)|^2
\leq4k\sum_{i<d}|b_i|^2.
\]

At least half the sign vectors therefore have controlled weighted square norm.

Their values at \(R\) are distinct whenever \(k<d\), by irreducibility. They lie in an interval of length \(O(k\lambda^k)\).

Pigeonholing two of them produces a nonzero integer polynomial \(p_0\) such that
\[
|p_0(R)|\ll k\lambda^k2^{-k},
\]
while
\[
\sum_{i<d}|b_i p_0(\rho_i)|^2
\ll k\sum_{i<d}|b_i|^2.
\]

Choose
\[
k\asymp\log(2+|w|)
\]
with a sufficiently large absolute implied constant. Then apply (10) to \(\beta p_0(R)\).

This proves (11).

---

## 3. Consequence for the proposed \(H_p\)

Recall the proposed construction. For primes \(p\), we seek integral polynomials \(H_p\) satisfying
\[
f\mid f'H_p\pmod p.
\]

Writing
\[
H=\prod_p H_p,\qquad M=\prod_p p,
\]
we obtain
\[
\beta=\frac{H(R)}M\in\mathbb Z[R]^\vee.
\]

Put
\[
D=\deg H,\qquad B=\|H\|_{[-2,2]}.
\]

The desired supremum-norm argument would give
\[
\sum_i|\sigma_i(\beta)|
\leq\frac{(d-1+e^{DL})B}{M}.
\]

But the new theorem implies
\[
d\sum_{i<d}|\sigma_i(\beta)|^2
\leq \frac{d^2B^2}{M^2},
\]
and consequently
\[
\boxed{
\frac{dB}{M}
\gg
\frac1{\sqrt{L\log(2+|H(R)|/M)}}.
}
\tag{13}
\]

In particular, if the exterior contribution is \(O(K)\), then
\[
\frac{dB}{M}
\gg\frac1{\sqrt{L\log(2+K)}}.
\]

Compare the two scales.

| Desired construction | Necessary lower bound |
|---|---:|
| \(dB/M=O(1)\) | \(\gg L^{-1/2}\) for bounded exterior weight |
| \(dB/M=o(K)\) | \(\gg (L\log(2+K))^{-1/2}\) for exterior weight \(O(K)\) |

The latter lower bound grows much faster than \(K\).

**This rules out the proposed uniform supremum-norm strategy along a hypothetical sequence approaching \(1\).** Any successful auxiliary-polynomial construction must exploit strongly nonuniform values at the conjugates.

There is an interesting consequence for Problem (9) itself. If a candidate has exterior weight \(w=O(K)\), then
\[
\max_{i<d}|\sigma_i(\beta)|
\geq
\frac{\sum_{i<d}|\sigma_i(\beta)|^2}
{\sum_{i<d}|\sigma_i(\beta)|}
\gg\frac1{dLw\log(2+w)}.
\]

Relative to the average \(w/d\), this forces concentration by a factor at least
\[
\gg\frac1{Lw^2\log(2+w)}.
\]

The weights of a successful interlacer would have to be very uneven.

---

## 4. A second obstruction — finite differences force an exact recurrence

I pursued a separate arithmetic argument using the agents' congruence calculations.

It gives a substantially stronger degree restriction for Problem (9).

**Proposition.** Fix \(\varepsilon>0\). Along any hypothetical sequence \(\lambda\to1\), suppose \(q\) satisfies the interlacing conditions of Problem (9) and
\[
w=\frac{q(R)}{f'(R)}=O(K).
\]

Write its codifferent element in the unique reduced rational representation
\[
\frac{q(R)}{f'(R)}=\frac{H(R)}M,
\qquad
H\in\mathbb Z[x],\quad \deg H<d,
\]
where the denominator is minimal.

Then, for all sufficiently large degrees,
\[
\boxed{\deg H>d^{1/2-\varepsilon}.}
\tag{14}
\]

Here the degree refers to the rational representation of the codifferent element. The polynomial \(q\) itself already has degree \(d-2\).

### Step 1. The denominator is small

Set \(D=\deg H\).

Since \(H(R)/M\) belongs to the codifferent,
\[
f\mid f'H\pmod M.
\]

For each \(p^e\Vert M\), multiplication by \(H\) on
\(\mathbb Z_p[x]/(f)\) has at least \(d-D\) independent columns modulo \(p\). Multiplication by \(f'\) annihilates their images modulo \(p^e\).

Thus
\[
M^{d-D}\mid\operatorname{disc}f.
\]

The Chebyshev–Vandermonde determinant bound gives
\[
|\operatorname{disc}f|
\leq (4d)^d e^{2dL}.
\]

If \(D\leq d^{1/2-\varepsilon}\), it follows that
\[
M=O(d).
\tag{15}
\]

### Step 2. The Chebyshev coefficients are small

Write
\[
H=h_0+\sum_{j=1}^D h_j C_j,\qquad h_j\in\mathbb Z.
\]

Let \(A=\max|h_j|\). Because all interior residues have the same sign,
\[
\sum_{i<d}|H(\rho_i)|=Mw.
\]

On the other hand, discrete Chebyshev orthogonality with the discriminant-energy error gives, uniformly for the relevant frequencies,
\[
\sum_{i<d}H(\rho_i)C_n(\rho_i)
=
2d h_n+O\!\left(A D\sqrt{d\log d}+A\right)
\]
for \(1\le n\le D\), with the corresponding constant-term formula.

Using (15) and \(D\leq d^{1/2-\varepsilon}\), we obtain
\[
A=O(w).
\]

More precisely, retaining the denominator in the estimate gives
\[
\frac{dA}{M}=O(w).
\]

Consequently the integer traces satisfy
\[
a_n
=
w(\lambda^n+\lambda^{-n})
+\frac{2d}{M}h_n
+O(d^{-\varepsilon+o(1)}),
\tag{16}
\]
uniformly for the polylogarithmic frequencies used below, taking \(h_n=0\) beyond \(D\).

### Step 3. Finite differences

This is where integrality becomes useful a second time.

Choose a small fixed \(\delta>0\), for example
\[
\delta=\frac{\min(\varepsilon,1/4)}{20}.
\]

Take
\[
k=\left\lceil\frac{8\delta\log d}{K}\right\rceil
\]
and choose \(n_0\) so that
\[
w\lambda^{n_0}\asymp d^{4\delta}.
\]

Both \(k\) and \(n_0\) are polylogarithmic in \(d\), by Voutier's bound and \(w\geq1/(R+2)\).

Apply the \(k\)-th forward difference to (16). On a block of \(m=\lceil\log d\rceil\) consecutive indices beginning at \(n_0\), this gives
\[
u_n-\alpha v_n=y_n+E_n,
\]
where
\[
u_n=\Delta^k a_n\in\mathbb Z,\qquad
v_n=\Delta^k h_n\in\mathbb Z,\qquad
\alpha=\frac{2d}{M},
\]
and
\[
y_n=w(\lambda-1)^k\lambda^n.
\]

The estimates are
\[
|v_n|\leq 2^k A=d^{o(1)},
\]
\[
y_n=d^{-4\delta+o(1)},
\]
and
\[
E_n=O(d^{-12\delta+o(1)}).
\]

The final estimate incorporates the decaying exterior term and the differenced energy error.

Now eliminate \(\alpha\) between two indices:
\[
u_nv_j-u_jv_n
=(y_n+E_n)v_j-(y_j+E_j)v_n.
\]

The right-hand side is \(o(1)\), whereas the left-hand side is an integer. Therefore
\[
u_nv_j-u_jv_n=0
\]
throughout the block.

All pairs \((u_n,v_n)\) lie on a single rational line.

Since \(y_n\) dominates the error, none of the relevant \(v_n\) vanish. It follows that
\[
v_n=c\,y_n\bigl(1+O(d^{-8\delta+o(1)})\bigr)
\]
for a fixed nonzero constant \(c\).

### Step 4. Exact geometric progression

Because \(y_n\) is geometric,
\[
v_nv_{n+2}-v_{n+1}^2
=O(d^{-8\delta+o(1)}).
\]

Again, the left-hand side is integral. Hence
\[
v_nv_{n+2}=v_{n+1}^2.
\]

The nonzero integers \(v_n\) therefore form an exact geometric progression with rational ratio \(a/b\) in lowest terms.

But an integer geometric progression of length \(m\) with ratio \(a/b\) requires its first term to be divisible by \(b^{m-1}\), and its last term to be divisible by \(a^{m-1}\).

Since
\[
m=\lceil\log d\rceil,\qquad
\max|v_n|=d^{o(1)},
\]
we must have \(|a|=|b|=1\).

The ratio is positive, so it equals \(1\).

On the other hand, the approximation to \(y_n\) gives
\[
\frac{v_{n+1}}{v_n}
=\lambda\bigl(1+O(d^{-8\delta+o(1)})\bigr).
\]

Thus
\[
\lambda-1\leq d^{-8\delta+o(1)},
\]
contradicting Voutier.

This proves (14).

### Why this matters

The proposed \(H_p\) construction was aiming for total degree roughly
\[
D=O\left(\frac{\log d}{L}\right),
\]
which is polylogarithmic in \(d\).

The new proposition forces a successful Problem (9) construction to have rational representative of degree at least
\[
d^{1/2-o(1)}.
\]

This is an arithmetic obstruction in addition to the RMS obstruction.

---

## 5. A positive result — Problem (9) always has an \(O(d)\) solution

The two agents studying the codifferent lattice independently found a construction. The sharper version gives the following.

**Theorem.** For every totally real monic irreducible integer polynomial \(f\) of degree \(d\geq2\), there exists an integral polynomial \(q\) of degree \(d-2\) with the required interlacing and
\[
\boxed{
0<\frac{q(R)}{f'(R)}
<
\frac{22}{\pi}(d-1).
}
\tag{17}
\]

This does not require the Salem hypothesis.

### Proof

Consider the lattice
\[
\Lambda=
\left\{
(a_1-a_d,\ldots,a_{d-1}-a_d):
a\in\mathbb Z[R]
\right\},
\]
where \(a_i=\sigma_i(a)\).

Its dual identifies with the interior coordinates of trace-zero elements of the codifferent.

For nonzero \(u\in\Lambda\), append \(u_d=0\) and put
\[
M_i=\max(1,B|u_i|).
\]

Suppose the corresponding algebraic integer \(a\) has degree \(e\), so each distinct conjugate is repeated \(d/e\) times.

The discriminant of the minimal polynomial of \(a\) is a nonzero integer. Taking the product over all unequal pairs of conjugates and using
\[
|u_i-u_j|\leq \frac2B M_iM_j
\]
gives
\[
\prod_{i=1}^d M_i\geq(B/2)^{d/2}.
\tag{18}
\]

Now periodize a product of triangular functions of halfwidth \(B/\pi\) over \(\Lambda^\ast\).

Its normalized Fourier transform at \(u\) is bounded by
\[
\prod_{i<d}M_i^{-2}.
\]

Using (18),
\[
\prod M_i^{-2}
\leq
(2/B)^{3d/10}\prod M_i^{-7/5}.
\]

To sum the remaining expression, take independent random variables \(T_i\geq1\) satisfying
\[
\Pr(T_i\geq t)=t^{-7/5}.
\]

A norm-separation argument bounds the number of nonzero lattice points in the box \(|u_i|\leq T_i/B\) by
\[
\prod_{i<d}(1+2T_i/B).
\]

Taking expectations yields
\[
\sum_{u\in\Lambda\setminus\{0\}}
|\widehat\phi(u)|
\leq
(2/B)^{3d/10}(1+7/B)^{d-1}.
\]

For \(B=11\), this is strictly less than \(1\).

Poisson summation therefore shows that every open box of halfwidth \(11/\pi\) contains a point of \(\Lambda^\ast\).

Choose the box
\[
\left(-\frac{22}{\pi},0\right)^{d-1}.
\]

Its lattice point supplies a trace-zero codifferent element whose interior conjugates are strictly negative and whose exterior conjugate is less than
\[
\frac{22}{\pi}(d-1).
\]

The equivalence in Section 1 supplies \(q\). \(\square\)

## 6. Why ordinary geometry of numbers cannot finish the argument

There is a complementary obstruction to improving (17) by uniform lattice covering.

The covolume of the trace-zero residue lattice is
\[
|\operatorname{disc}f|^{-1/2}.
\]

The simplex
\[
v_i>0,\qquad \sum_{i<d}v_i<W
\]
has volume
\[
\frac{W^{d-1}}{(d-1)!}.
\]

Any argument that establishes a lattice point in **every translate** of this simplex requires
\[
W\geq
\left(
\frac{(d-1)!}{\sqrt{|\operatorname{disc}f|}}
\right)^{1/(d-1)}.
\]

For bounded Salem numbers, the discriminant upper bound gives
\[
\boxed{W\gg\sqrt d.}
\]

Thus the gap between the linear construction and the desired logarithmic construction cannot be bridged by ordinary uniform covering estimates. We have to exploit the special position of the unshifted lattice.

---

## 7. Where I would now concentrate the attack

The results leave a considerably more specific arithmetic problem.

A successful solution of Problem (9), along a hypothetical sequence approaching \(1\), must simultaneously have:

| Quantity | Required behaviour |
|---|---|
| Exterior residue \(w\) | \(o(K)\) |
| Interior residue signs | All negative |
| Interior absolute mass | Exactly \(w\) |
| Interior quadratic mass | \(\displaystyle\gg\frac1{dL\log(2+w)}\) |
| Degree of reduced rational representative | At least \(d^{1/2-o(1)}\) |
| Lattice construction | Must exploit the particular unshifted lattice |

The promising change of direction is to **construct concentrated codifferent elements directly**, allowing high-degree auxiliary polynomials.

In particular, write
\[
v_i=-\sigma_i(\beta)>0.
\]

The dual-lattice requirements become the exact moment conditions
\[
\boxed{
\sum_{i<d}v_i
\bigl(C_n(R)-C_n(\rho_i)\bigr)
\in\mathbb Z,
\qquad 1\leq n\leq d-1.
}
\tag{19}
\]

Every summand is positive. Consequently each of these moments is a positive integer.

This gives a finite-dimensional positive moment problem with no explicit appearance of \(f'\), no auxiliary prime choices, and no restriction on the degree of the rational representative.

I would pursue (19) through its **integer moment cone**, seeking an arithmetic property of its first lattice point that depends on the Salem signature. The Fourier results now tell us precisely why approximately uniform weights will fail.

The biggest gain this round is that the low-degree, small-supremum \(H_p\) strategy has a rigorous obstruction. The positive construction in (17) provides a starting point for the complementary high-degree approach.

The remaining improvement from \(O(d)\) to \(o(\log(1/L))\) is substantial. I do not yet have it.

The cloud workspace was unavailable during this round, so these are mathematical derivations from the multi-agent work. I have not committed them to the repository or run new numerical experiments.

---

## 430 · User

Go ahead with the sharpest and most promising directions.

---

## 431 · Assistant

I’ll focus on the integer moment cone and check whether its positivity gives a stronger bound than the earlier Fourier argument. I’ll also have the other agents test independent constructions and look for counterexamples.

---

## 432 · Assistant

The Fourier and lattice arguments now give complementary results. The lattice construction can give smaller errors at roots where rounding is most expensive. The Fourier argument shows that any candidate near the logarithmic bound must spread significant weight across many short arcs. I’m checking how tightly those two constraints fit together.

---

## 433 · Assistant

The multi-agent attack has produced three advances. The most interesting is that we can now say considerably more about the **structure of any hypothetical solution of Problem (9)**. We also have a new constructive approach using discrepancy theory.

I have not proved the unrestricted Salem gap. However, the results suggest a more precise arithmetic direction than the previous auxiliary-polynomial strategy.

Throughout, put
\[
L=\log\lambda,\qquad K=\log(1/L),
\]
and suppose that
\[
\beta=\frac{q(R)}{f'(R)},\qquad
v_i=-\sigma_i(\beta)>0,\qquad
w=\sigma_R(\beta)=\sum_{i<d}v_i.
\]

Recall that our objective is \(w=o(K)\).

---

# 1. A stronger concentration theorem

The moment-cone agent obtained a substantial improvement over our previous quadratic-mass bound.

**Theorem 1.** Suppose \(w=O(K)\). Along any hypothetical sequence of Salem numbers tending to \(1\),
\[
\boxed{
d\sum_{i<d}v_i^2
\gg \frac{K\log K}{L}.
}
\tag{20}
\]

Previously we had essentially \(1/L\) on the right-hand side.

This gives a quantitative restriction on how many conjugates can carry the residue mass.

Define the effective number of conjugates by
\[
N_{\mathrm{eff}}
=\frac{(\sum_i v_i)^2}{\sum_i v_i^2}.
\]

The theorem gives
\[
\boxed{
N_{\mathrm{eff}}\ll
\frac{dLK}{\log K}.
}
\tag{21}
\]

In particular,
\[
N_{\mathrm{eff}}=o(d).
\]

A successful construction must therefore be quite concentrated.

### Proof

As before,
\[
a_n=2w\cosh(nL)-2\sum_{i<d}v_i\cos(n\theta_i)
\in\mathbb Z,
\]
where \(\rho_i=2\cos\theta_i\).

Write
\[
F(n)=2w\cosh(nL).
\]

The earlier proof used a block of length \(1/L\) on which \(F(n)\) swept through an interval containing nonintegral values. We can instead use much longer blocks by exploiting higher derivatives.

Consider the ranges
\[
L^{-j-1/4}\leq we^{nL}\leq L^{-j-3/4},
\]
for
\[
1\leq j\leq \left\lfloor\tfrac12\log_2K\right\rfloor.
\]

Each has length asymptotic to \(K/(2L)\).

On the \(j\)-th range,
\[
L^{3/4}\ll F^{(j+1)}(n)\ll L^{1/4}.
\]

Apply \(j-1\) van der Corput differencing steps, with shifts bounded by
\[
H=\left\lfloor L^{-1/(16j)}\right\rfloor.
\]

The remaining second derivative is bounded below by a constant times \(L^{3/4}\) and above by a constant times \(L^{3/16}\).

The second-derivative test and the iterated differencing inequality give a normalized exponential-sum estimate
\[
\left|
\frac1{|I_j|}\sum_{n\in I_j}e^{2\pi iF(n)}
\right|
\ll
\exp\left(-\frac{cK}{j2^j}\right)=o(1)
\]
uniformly in these ranges.

Using
\[
1-\cos(2\pi x)\leq2\pi^2\operatorname{dist}(x,\mathbb Z)^2,
\]
we obtain a positive lower bound for the average squared distance from the integers throughout a positive proportion of an interval of length
\[
N\asymp\frac{K\log K}{L}.
\]

The translated Fejér argument then gives
\[
1\ll \frac dN\sum_{i<d}v_i^2.
\]

This proves (20).

---

# 2. Concentration cannot be confined to a few exceptional conjugates

The preceding result might suggest constructing \(q\) by arranging several extremely large residues and making all the others negligible.

We can now exclude a substantial version of that strategy.

**Theorem 2.** Under the same assumptions, for an absolute \(c>0\), every subset
\[
I\subseteq\{1,\ldots,d-1\},
\qquad |I|\leq\frac{c}{LK}
\]
satisfies
\[
\boxed{
d\sum_{\substack{i<d\\i\notin I}}v_i^2
\gg K\log K.
}
\tag{22}
\]

The exceptional conjugates can be chosen arbitrarily, including those with the largest residues.

### Proof

Take
\[
H=\lfloor1/L\rfloor
\]
and consider the \(2^H\) integer polynomials
\[
P(x)=\sum_{j=1}^H\epsilon_j C_j(x),
\qquad \epsilon_j\in\{-1,1\}.
\]

Random signs give
\[
\mathbb E
\sum_{i\notin I}v_i^2P(\rho_i)^2
\leq4H\sum_{i\notin I}v_i^2.
\]

At least half the polynomials satisfy the corresponding bound with \(8H\).

For these polynomials, simultaneously consider the coordinates
\[
P(R),\quad P(\rho_i)\quad(i\in I).
\]

They all belong to an interval of length \(O(H)\).

Partition each coordinate into intervals of length \(\eta/K\), with \(\eta\) a sufficiently small fixed constant.

The number of boxes is at most
\[
(CHK)^{|I|+1}.
\]

For
\[
|I|\leq c/(LK)
\]
and sufficiently small \(c\), there are fewer boxes than good sign polynomials.

The difference of two polynomials in the same box gives a nonzero integer polynomial \(P_0\) satisfying
\[
|P_0(R)|\leq\eta/K,
\qquad
|P_0(\rho_i)|\leq\eta/K\quad(i\in I),
\]
and
\[
\sum_{i\notin I}v_i^2P_0(\rho_i)^2
\leq32H\sum_{i\notin I}v_i^2.
\]

Since \(H<d\), irreducibility ensures \(P_0(R)\ne0\).

Apply the preceding exponential-sum argument to
\[
\beta P_0(R)\in\mathbb Z[R]^\vee.
\]

The selected conjugates contribute at most \(2\eta w/K=O(\eta)\) to the moment equations. This can be absorbed into the lower bound for the distance from integers.

We obtain
\[
32Hd\sum_{i\notin I}v_i^2
\gg\frac{K\log K}{L}.
\]

Since \(H\asymp1/L\), the result follows. \(\square\)

This is useful because the number of removable exceptional conjugates tends to infinity much faster than \(K\).

---

# 3. A stronger geometric restriction — angular clusters

The Fourier agent obtained a different result, which I consider particularly promising.

It controls the ordinary mass rather than its square.

**Theorem 3.** Suppose \(w=O(K)\). Let \(E\) be the union of any \(m=o(K)\) angular intervals of radius \(L\). Then
\[
\boxed{
\sum_{\theta_i\notin E}v_i
\geq\frac{K}{8\pi}-o(K).
}
\tag{23}
\]

Thus nearly the entire leading-order logarithmic obstruction survives the removal of arbitrary angular clusters.

### The mechanism

The integer moment identities give
\[
e^{4\pi iw\cosh(nL)}
=
\exp\left(4\pi i\sum_i v_i\cos(n\theta_i)\right).
\]

Choose \(n_0\) such that
\[
we^{n_0L}\asymp1/L.
\]

On the following \(N\asymp1/L\) indices, the left-hand side is a chirp whose normalized correlation with every single exponential is
\[
O(N^{-1/2}).
\]

Consequently, any Fourier–Stieltjes representation of the right-hand side on this interval must have norm
\[
\gg\sqrt N.
\]

For an arbitrary collection of residues of mass \(V\), the convolution-exponential argument gives a representation with norm at most
\[
e^{4\pi V}.
\]

The improvement is that a concentrated cluster of mass \(V_j\) on an interval of radius \(L\) admits a representation of norm only
\[
C(1+V_j)^2.
\]

Indeed, if its centre is \(\theta_0\), its contribution to the phase is
\[
\operatorname{Re}\left(
e^{in\theta_0}A((n-n_0)L)
\right),
\]
where \(A\) and its first two derivatives are \(O(V_j)\).

A smooth cutoff and a two-dimensional Fourier expansion bound the Fourier norm of its exponential by \(C(1+V_j)^2\).

Putting the clusters together, with \(V\) the remaining mass, gives
\[
\frac K2-O(1)
\leq
4\pi V+m\log C+
2m\log(1+w/m).
\]

For \(m=o(K)\) and \(w=O(K)\), the last two terms are \(o(K)\).

This proves (23).

### The resulting tension

We now know that hypothetical residues of logarithmic total mass have to exhibit two properties simultaneously.

- Their effective support is \(o(d)\).
- Their mass cannot be concentrated in \(o(K)\) angular clusters of width \(L\).

The arithmetic problem has become more structured.

There must be many distinct regions of substantial concentration.

---

# 4. A new additive-combinatorial consequence

We can say something about the relations between those regions.

After removing the clusters in Theorem 3, let \(V\) denote the remaining mass and define the symmetric probability measure
\[
\mu=\frac1{2V}\sum_{\theta_i\notin E}
v_i(\delta_{\theta_i}+\delta_{-\theta_i})
\]
on the circle.

Then for every positive integer \(k=o(K)\), the Fourier argument gives
\[
\boxed{
\mu^{*2k}([-L,L])
\geq
\left(\frac{ck}{V}\right)^{2k}.
}
\tag{24}
\]

Here intervals and addition are taken modulo \(2\pi\), with an immaterial absolute adjustment to the interval width.

### Proof idea

Expand
\[
\exp(4\pi i V\widehat\mu(n))
\]
through Taylor order \(2k-1\).

The Fourier norm of this truncated expansion is at most
\[
\sum_{j<2k}\frac{(4\pi V)^j}{j!}
=e^{o(K)}.
\]

Even after including the erased cluster factors, its normalized correlation with the exterior chirp tends to zero.

Therefore the Taylor remainder must contribute substantially. The real-variable remainder estimate gives
\[
\frac1N\sum_n|\widehat\mu(n)|^{2k}
\gg\frac{(2k)!}{(4\pi V)^{2k}}.
\]

A translated positive Fourier majorant supported at angular scale \(1/N\asymp L\) converts this into (24).

For example, taking \(k=1\),
\[
\mu*\mu([-L,L])\gg K^{-2}.
\]

Haar measure would give a quantity of order \(L=e^{-K}\).

The discrepancy is exponential in \(K\).

**This is now an additive-structure question about the weighted conjugates of a single algebraic integer.** It is a more specific target than bounding an arbitrary inverse-derivative sum.

---

# 5. A new constructive theorem for Problem (9)

The geometry agent found a different approach based on discrepancy theory. It is the main positive construction of this round.

Order the interior roots so that
\[
t_1\geq t_2\geq\cdots\geq t_{d-1},
\qquad
t_j=\frac1{|f'(\rho_{i_j})|}.
\]

**Theorem 4.** There exists an integral polynomial \(q\) of degree \(d-2\), with precisely the interlacing required in Problem (9), satisfying
\[
\boxed{
0<\frac{q(R)}{f'(R)}
\ll\sum_{j=1}^{d-1}\sqrt j\,t_j.
}
\tag{25}
\]

In particular,
\[
\frac{q(R)}{f'(R)}
\ll\sqrt d\sum_{i<d}\frac1{|f'(\rho_i)|}.
\]

This is complementary to our unconditional bound \(22(d-1)/\pi\).

### Construction

First construct the real polynomial \(Q\) of degree at most \(d-2\) by interpolation:
\[
Q(\rho_{i_j})
=
-A\sqrt j\operatorname{sgn}f'(\rho_{i_j}),
\]
where \(A\) is a sufficiently large absolute constant.

Expand it in the integral Chebyshev basis
\[
1,C_1,\ldots,C_{d-2}.
\]

We want to round its coefficients to integers while preserving all of its signs at the interior roots.

The corresponding evaluation matrix has entries bounded by \(2\).

A direct application of Spencer's discrepancy theorem gives simultaneous errors \(O(\sqrt d)\). We can improve the errors at the expensive roots using the Lovett–Meka partial-colouring theorem.

At a stage with \(m\) unfixed coefficients:

- Preserve the first \(\lfloor m/32\rfloor\) evaluations exactly.
- Allow errors
  \[
  C\sqrt{m\log(2+j/m)}
  \]
  at the remaining evaluations.
- Fix at least half the remaining coefficients.

The partial-colouring entropy condition is satisfied for sufficiently large absolute \(C\).

For row \(j\), errors begin only once \(m<32j\). Summing over the geometrically decreasing sequence of remaining dimensions yields total error
\[
O(\sqrt j).
\]

Choosing \(A\) larger than the rounding constant guarantees
\[
q(\rho_{i_j})f'(\rho_{i_j})<0
\]
at every interior root.

The alternating signs force the prescribed interlacing, and the degree must be exactly \(d-2\).

Finally,
\[
\frac{q(R)}{f'(R)}
=
\sum_{j=1}^{d-1}
\frac{|q(\rho_{i_j})|}{|f'(\rho_{i_j})|}
\ll
\sum_{j=1}^{d-1}\sqrt j\,t_j.
\]

This proves (25).

---

# 6. Can this construction close the gap?

There is an immediate difficulty.

Our earlier inverse-derivative theorem already implies
\[
\sum_{i<d}\frac1{|f'(\rho_i)|}\gg K
\]
along a hypothetical sequence approaching \(1\).

Therefore even a uniform \(O(1)\) discrepancy estimate in the preceding construction would fall short of proving Problem (9) through this particular upper bound.

We need to exploit the locations where \(f'\) is small much more aggressively.

In precise terms, the necessary improvement is an arithmetic rounding theorem with substantially subunit errors at selected evaluations.

For an integral polynomial \(q\), there is no requirement that
\[
|q(\rho_i)|\geq1.
\]

The values are algebraic integers, and individual real embeddings can be very small. Their product, however, satisfies
\[
\prod_{i=1}^{d}|q(\rho_i)|
=|\operatorname{Res}(f,q)|\geq1.
\]

Thus small values on expensive conjugates can, in principle, be compensated for by large values at inexpensive conjugates.

This is precisely the freedom that ordinary coefficient rounding fails to exploit.

---

# 7. The direction I now favour — multiplicative balancing

There is a useful exact operation on codifferent elements.

Given any integral polynomial \(a\), multiplication by \(a(R)^2\) preserves the signs of all conjugates:
\[
\beta\longmapsto a(R)^2\beta.
\]

Its interior weights become
\[
v_i\longmapsto a(\rho_i)^2v_i.
\]

The resulting trace is
\[
\operatorname{Tr}(a(R)^2\beta)
=
wa(R)^2-\sum_{i<d}v_i a(\rho_i)^2
\in\mathbb Z.
\]

Suppose we can arrange simultaneously
\[
0<wa(R)^2<1
\]
and
\[
0<\sum_{i<d}v_i a(\rho_i)^2<1.
\]

Then the trace is an integer strictly between \(-1\) and \(1\), hence zero.

The new element is automatically a solution of Problem (9), with
\[
w_{\mathrm{new}}=wa(R)^2<1.
\]

This gives the following exact sufficient criterion.

**Multiplicative descent lemma.** Let \(\beta\) be any trace-zero codifferent element with the desired sign pattern. If there is a nonzero \(a\in\mathbb Z[R]\) satisfying
\[
\boxed{
\max\left\{
w|\sigma_R(a)|^2,\,
\sum_{i<d}v_i|\sigma_i(a)|^2
\right\}<1,
}
\tag{26}
\]
then there is a solution of Problem (9) with exterior weight less than \(1\).

Even the trace-zero hypothesis on the initial \(\beta\) can be dropped, provided its conjugates have the prescribed signs.

### The quadratic-form interpretation

Consider
\[
\mathcal Q_\beta(a)=
w|\sigma_R(a)|^2+
\sum_{i<d}v_i|\sigma_i(a)|^2.
\]

On the lattice \(\mathbb Z[R]\), its Gram determinant is exactly
\[
\begin{aligned}
\det\mathcal Q_\beta
&=|\operatorname{disc}f|\,|N(\beta)|\\
&=|\operatorname{Res}(f,q)|.
\end{aligned}
\]

In particular,
\[
\boxed{\det\mathcal Q_\beta\in\mathbb Z_{\geq1}.}
\tag{27}
\]

Its associated signed form
\[
\mathcal B_\beta(a,b)=\operatorname{Tr}(\beta ab)
\]
is integral and has signature \((1,d-1)\).

For a trace-zero \(\beta\), the vector \(1\) is isotropic:
\[
\mathcal B_\beta(1,1)=0.
\]

Furthermore, multiplication by \(R\) is an integral self-adjoint operator for both the positive and signed forms.

This places Problem (9) within the geometry of **integral Lorentzian lattices carrying a distinguished totally real self-adjoint operator and an isotropic vector**.

There is an important limitation. Minkowski's theorem alone applied to (27) gives a bound of order
\[
d|\operatorname{Res}(f,q)|^{1/d},
\]
which is insufficient. We need to use the signed integrality or the special self-adjoint operator.

In fact, for the initial interlacer,
\[
\mathcal Q_\beta(1)=2w.
\]

Finding a shorter isotropic vector is exactly a multiplicative descent of \(w\).

---

# 8. Assessment and next attack

The landscape has changed somewhat.

| Approach | Current result | Assessment |
|---|---|---|
| Small-degree auxiliary \(H_p\) | Degree and RMS obstructions | Unpromising in its original form |
| Uniform lattice covering | \(w<22(d-1)/\pi\) | Generic volume barrier |
| Weighted discrepancy rounding | \(w\ll\sum\sqrt j\,t_j\) | Constructive, requires arithmetic refinement |
| Fourier analysis | Robust logarithmic and quadratic-mass lower bounds | Strong structural information |
| Additive relations among conjugates | Equation (24) | Potential arithmetic obstruction |
| Multiplicative descent | Exact criterion (26) | Promising, unresolved |
| Lorentzian lattice | Integral form, determinant and isotropic vector | Worth investigating further |

I would now concentrate the multi-agent effort on three questions.

1. **Isotropic descent.** For a minimizer of \(w\), exploit the integral Lorentzian form and the action of multiplication by \(R\) to produce a shorter isotropic vector.

2. **Arithmetic additive structure.** Determine whether the concentration of approximate additive relations in (24) is compatible with the residues of an irreducible Salem trace.

3. **Multiplicative balancing using units.** Investigate whether the logarithmic embedding of the unit group permits compensation between the expensive and inexpensive conjugates while keeping the signed trace zero.

Of these, I favour the first. It incorporates the integrality, the interlacing, and the exceptional exterior embedding simultaneously. It also offers a genuine descent operation, whereas most of the Fourier arguments so far have supplied necessary conditions.

The central outstanding problem is to exploit that additional arithmetic structure strongly enough to obtain a short isotropic vector independently of the degree.

The cloud workspace remains unavailable, so I have not added these derivations to the repository or run numerical experiments on the Lorentzian forms.

---

## 434 · User

Go ahead, but we need to see some real progress. I do not want to make million steps into nowhere.

---

## 435 · Assistant

I’ll test whether multiplicative descent can actually improve the best interlacer. I’ll ask the agents to look for a proof and for structural counterexamples in parallel, and I’ll use those results to decide whether to keep this route.

---

## 436 · Assistant

I found a concrete counterexample on Lehmer’s own trace polynomial. One primitive interlacer gives \(w\approx1.358\), and another gives \(w\approx0.391\). No integral square or totally positive integral multiplier can take the first to any smaller value. I’ll check the exact arithmetic and whether allowing denominators changes the result.

---

## 437 · Assistant

We have a decisive result. **The multiplicative descent strategy fails in general, even for Lehmer’s number itself.** We can now close that direction instead of spending more time refining it.

More importantly, the counterexample identifies an arithmetic obstruction involving the prime divisors of the resultant. It survives even when rational squares are allowed.

## 1. An explicit counterexample on Lehmer’s polynomial

Consider Lehmer’s trace polynomial
\[
f(x)=x^5+x^4-5x^3-5x^2+4x+3.
\]

Its roots are approximately
\[
-1.886610,\quad -1.468876,\quad -0.584664,
\quad 0.913732,\quad 2.026418.
\]

I found two primitive integral polynomials satisfying the exact interlacing requirements of Problem (9):
\[
\begin{aligned}
q_0(x)&=x^3+2x^2-1,\\
q_1(x)&=4x^3+7x^2-2x-4.
\end{aligned}
\]

Put
\[
\beta_j=\frac{q_j(R)}{f'(R)}.
\]

Their conjugates are as follows.

| Embedding | \(\beta_0\) | \(\beta_1\) |
|---|---:|---:|
| \(\rho_1\) | −0.100076 | −0.364407 |
| \(\rho_2\) | −0.047448 | −0.443414 |
| \(\rho_3\) | −0.114608 | −0.274707 |
| \(\rho_4\) | −0.128792 | −0.275834 |
| \(R\) | **0.390924** | **1.358363** |
| Resultant | **1** | **607** |

I checked the signs using rational isolating intervals and computed both resultants by exact integer determinants.

The first interlacer is more than three times better than the second.

Nevertheless:

> **There is no nontrivial totally positive algebraic integer \(u\) such that \(\operatorname{Tr}(\beta_1u)=0\) and \(\sigma_R(u)<1\).**

This excludes every integral square multiplier, every unit square and every totally positive integral multiplier.

### Proof

We use the elementary inequality
\[
x-\log x-\frac12\log|x-1|
\geq 2-\log2
\]
for \(x>0,\ x\ne1\).

Indeed, the only stationary points are \(1/2\) and \(2\), and the global minimum is attained at \(2\).

Summing this inequality over the conjugates of a totally positive algebraic integer \(u\ne1\), and using
\[
|N(u)|\geq1,\qquad |N(u-1)|\geq1,
\]
gives
\[
\boxed{\operatorname{Tr}(u)\geq(2-\log2)d.}
\tag{30}
\]

Now write
\[
w=\sigma_R(\beta_1),\qquad
v_i=-\sigma_i(\beta_1),\qquad
v_{\min}=\min_{i<d}v_i.
\]

If \(\operatorname{Tr}(\beta_1u)=0\), then
\[
wu_R=\sum_{i<d}v_i u_i
\geq v_{\min}(\operatorname{Tr}(u)-u_R).
\]

Therefore
\[
u_R\geq
\frac{d(2-\log2)v_{\min}}{w+v_{\min}}.
\]

For our example,
\[
w<1.359,\qquad v_{\min}>0.274.
\]

Consequently
\[
u_R>
\frac{5(2-\log2)(0.274)}{1.359+0.274}
>1.09.
\]

Every nontrivial admissible integral multiplication actually **increases** the objective by at least nine percent. \(\square\)

---

## 2. Even rational square descent fails

This is a stronger obstruction.

Since
\[
\operatorname{Res}(f,q_1)=607
\]
is prime, the principal ideal generated by \(q_1(R)\) in the maximal order is squarefree.

Suppose that \(a\in\mathbb Q(R)\) and
\[
\beta_1a^2\in\mathbb Z[R]^\vee.
\]

Then
\[
q_1(R)a^2\in\mathbb Z[R]\subseteq\mathcal O_K.
\]

At every prime ideal \(\mathfrak p\),
\[
v_{\mathfrak p}(q_1(R))+2v_{\mathfrak p}(a)\geq0.
\]

But the first valuation is either zero or one. Consequently
\[
v_{\mathfrak p}(a)\geq0
\]
at every prime ideal.

Thus \(a\) is already an algebraic integer.

The preceding theorem applies to \(u=a^2\).

We obtain the stronger conclusion
\[
\boxed{
\text{No rational square multiplier can improve }q_1.
}
\]

This argument generalizes immediately.

**Squarefree resultant lemma.** Whenever an admissible \(q\) has squarefree absolute resultant with \(f\), every rational square multiplier preserving membership in the codifferent is the square of an algebraic integer.

This is why allowing denominators in the square multiplier does not rescue the Lorentzian approach.

---

## 3. The obstruction is genuinely arithmetic

Interestingly, we can compute the multiplier which connects the two interlacers exactly.

The integer polynomial identity modulo \(f\) gives
\[
\frac{q_0(R)}{q_1(R)}
=
\frac{
42R^4-27R^3-209R^2+90R+367
}{607}.
\]

This element is totally positive, since the two interlacers have the same sign at every embedding.

Its exterior value is approximately
\[
0.28779.
\]

It produces the desired descent
\[
\beta_0=\beta_1\frac{q_0(R)}{q_1(R)}.
\]

The denominator \(607\) is unavoidable for this move.

In fact, **every descending totally positive multiplier from \(\beta_1\) must have denominator divisible by \(607\)**, when the denominator is taken in \(\mathbb Z[R]\).

To see this, suppose \(mu\in\mathbb Z[R]\), with \(607\nmid m\), and \(q_1(R)u\in\mathbb Z[R]\). Multiplication by \(q_1(R)\) is invertible modulo \(m\), since its determinant is \(607\). Hence \(u\in\mathbb Z[R]\), which the preceding argument excludes.

This is a concrete demonstration of what goes wrong with bounded-denominator descent.

---

## 4. We can also certify the optimum for Lehmer’s trace

The first interlacer is particularly interesting:
\[
q_0(x)=(x+1)(x^2+x-1).
\]

I checked that it is the unique minimizer of Problem (9) for this trace polynomial, with the normalization of positive leading coefficient.

Indeed, any superior interlacer must have leading coefficient
\[
J=\sum_{i<d}(R-\rho_i)v_i
<(R+2)w.
\]

If \(w\leq0.390926\), then
\[
J<1.575.
\]

Since \(J\) is a positive integer, \(J=1\).

Write the candidate as
\[
q=x^3+bx^2+cx+e.
\]

The interlacing intervals force
\[
b\in\{2,3\},\qquad |c|\leq12,\qquad |e|\leq3.
\]

That leaves only 350 candidates. I exhaustively checked their signs using rational interval arithmetic.

Exactly one survives:
\[
\boxed{q=x^3+2x^2-1.}
\]

Thus the counterexample starts from a primitive admissible interlacer and prevents access to the actual optimum.

---

## 5. This failure occurs in every sufficiently large degree

The independent agents obtained the following generalization.

**Theorem.** Let \(f\) be any totally real monic irreducible polynomial of degree \(d\geq3\), with distinguished largest root \(R\). There exist infinitely many primitive admissible interlacers \(q\), with arbitrarily large \(q(R)/f'(R)\), for which every nonidentity totally positive integral multiplier preserving trace zero strictly increases the objective.

### Proof

By (30), it suffices to have
\[
\min_{i<d}v_i>
\frac{w}{(2-\log2)d-1}.
\]

This condition defines a nonempty open cone in the trace-zero space, since it contains the equal-weight ray
\[
v_1=\cdots=v_{d-1}.
\]

The trace-zero codifferent is a full-rank lattice in this space.

Choose a primitive lattice vector \(b\) inside the cone and extend it to an integral basis containing another vector \(a\).

Then
\[
\beta_n=nb+a
\]
is primitive for every integer \(n\), and belongs to the same open cone for sufficiently large \(n\).

Its exterior weight tends to infinity, although \(b\) itself is a fixed, smaller admissible competitor.

No admissible integral multiplication can decrease its exterior weight. \(\square\)

Allowing temporary increases in a sequence of multiplications cannot help either. The product of all the multipliers is itself a totally positive integral multiplier.

**We should abandon universal multiplicative descent.**

---

# 6. What remains worth pursuing?

There is one distinction in the counterexample that I think warrants serious investigation.

The optimal polynomial satisfies
\[
\operatorname{Res}(f,q_0)=1.
\]

The inferior polynomial satisfies
\[
\operatorname{Res}(f,q_1)=607.
\]

If we could systematically construct interlacers with resultant \(1\), the ideal obstruction would disappear.

For such an interlacer, \(q(R)\) is a unit of \(\mathbb Z[R]\), and
\[
\beta=\frac{q(R)}{f'(R)}
\]
generates the entire codifferent as a fractional ideal.

Every other admissible interlacer could then be reached by a totally positive integral multiplier.

This is an exact characterization, although existence of such a seed alone does not bound its weight.

There is also a connection with the Lorentzian lattice that is more restrictive than we initially appreciated.

For a resultant-one interlacer,
\[
\mathcal B_\beta(a,b)=\operatorname{Tr}(\beta ab)
\]
is an integral **unimodular** form of signature \((1,d-1)\), and \(1\) is a primitive isotropic vector.

The associated Gram determinant is exactly \(\pm1\).

This eliminates the unbounded discriminant of the auxiliary lattice, which was one of our previous obstructions. It leaves the difficult question of controlling the position of the distinguished exterior eigendirection.

I would test this before investing in another general descent theorem.

## 7. A strict research strategy from here

I agree that we should avoid indefinitely generating necessary conditions. I would impose the following stopping rules.

| Direction | Decision | Required evidence to continue |
|---|---|---|
| Universal integral multiplicative descent | **Closed** | Explicit counterexample |
| Rational square descent | **Closed as a universal method** | Prime-resultant counterexample |
| Small-denominator descent | **Closed as a universal method** | Arithmetic denominator obstruction |
| Further Fourier lower bounds | Pause | Must lead to a contradiction with an independent upper bound |
| Resultant-one interlacers | Test | Establish a construction or identify explicit arithmetic counterexamples |
| Direct minimization of Problem (9) | Continue | Obtain exact minima and identify a mechanism controlling their growth |
| Unrestricted Salem gap | Primary objective | Prove a degree-independent lower bound or improve Dobrowolski asymptotically |

My priority would now be **exact minimization of Problem (9) combined with the resultant-one test**. In particular, determine whether the minimizers for the smallest Salem traces have bounded resultants and whether their structure survives at higher degrees.

The present counterexample gives us a clean reason to stop the previous strategy. It also provides an exact benchmark against which any replacement can be tested.

The cloud workspace is still unavailable. I performed the Lehmer computations using the available JavaScript execution engine, including the integer determinants and interval sign checks. I could not access the full census or commit the results to the repository.

---

## 438 · User

Continue

---

## 439 · Assistant

I’ll test the resultant-one idea against actual Salem traces. The key distinction is whether a unit interlacer exists at all and whether it minimizes the weight when it does.

---

## 440 · Assistant

I’ve identified 69 candidate trace polynomials in a small-coefficient search, including Lehmer’s and the next five smallest examples in the earlier census. I’ll use integer moments to certify minima without imposing a coefficient cutoff on the interlacers.

---

## 441 · Assistant

The exact search found a nonunit optimum already at \(\lambda\approx1.200027\). It also found examples where a unit interlacer exists but loses to a nonunit. I’m checking a constructive link to the minimum totally positive trace that bypasses the resultant condition.

---

## 442 · Assistant

We now have concrete evidence against the resultant-one strategy, including counterexamples among the smallest known Salem numbers. We also obtained a constructive connection between Problem (9) and the minimum trace of totally positive codifferent elements.

I would **drop the resultant-one requirement** and concentrate on the latter connection.

# 1. Exact minimization of Problem (9)

I generated 69 distinct Salem trace polynomials of degrees up to 12, including 43 below the plastic number. I checked irreducibility by excluding cyclotomic factors and verifying the required root distribution.

For each polynomial, I enumerated the admissible interlacers satisfying
\[
w=\frac{q(R)}{f'(R)}\leq1.
\]

Every example had a solution in this range. Consequently, the enumeration determines the global minimum in each case.

### Results for the smallest examples

| Salem number | Trace degree | Minimum \(w\) | Leading coefficient of minimizer | Absolute resultant |
|---:|---:|---:|---:|---:|
| 1.176281 | 5 | 0.390924 | 1 | 1 |
| 1.188368 | 9 | 0.735238 | 1 | 1 |
| 1.200027 | 7 | 0.747530 | 2 | 5 |
| 1.202617 | 7 | 0.698115 | 2 | 7 |
| 1.216392 | 5 | 0.378038 | 1 | 1 |
| 1.219721 | 9 | 0.716888 | 1 | 1 |
| 1.230391 | 5 | 0.624459 | 1 | 1 |
| 1.232614 | 10 | 0.836857 | 2 | 1 |
| 1.236318 | 8 | 0.754125 | 1 | 1 |
| 1.240726 | 6 | 0.627524 | 1 | 1 |
| 1.252776 | 9 | 0.763639 | 2 | 13 |
| 1.260104 | 12 | 0.859917 | 2 | 1103 |
| 1.260284 | 11 | 0.909406 | 2 | 2015 |

The aggregate results are revealing.

| Property | All 69 examples | 43 below the plastic number |
|---|---:|---:|
| Minimum \(w<1\) | 69 | 43 |
| Monic minimizer | 32 | 18 |
| Leading coefficient 2 | 37 | 25 |
| Resultant-one minimizer | 33 | 19 |
| Some resultant-one interlacer with \(w\leq1\) | 40 | 22 |

The largest minimum observed was approximately \(0.909406\).

The most striking result is that **every minimizer had leading coefficient at most two**, even though the resultants grew into the thousands.

This sample is restricted to polynomials generated by the small-coefficient search. It is not a complete census of Salem numbers in any degree range.

## 2. How the exact optimization works

The moment formulation from our previous discussion makes exhaustive optimization quite practical.

Write
\[
m_k=\operatorname{Tr}(\beta R^k)
=wR^k-\sum_{i<d}v_i\rho_i^k,
\]
where
\[
m_0=0,\qquad m_k\in\mathbb Z.
\]

For a proposed upper bound \(W\geq w\), introduce the positive measure
\[
\mu=\sum_{i<d}v_i\delta_{\rho_i}+(W-w)\delta_R.
\]

Its moments satisfy
\[
\int x^k\,d\mu=WR^k-m_k.
\]

For any polynomial
\[
P(x)=\sum_{j=0}^k p_jx^j
\]
nonnegative on the conjugates of \(R\), we have
\[
\boxed{
WP(R)-\sum_{j=1}^k p_jm_j\geq0.
}
\]

Taking products of \(k\) distinct linear factors corresponding to conjugates, and choosing their signs appropriately, gives the supporting inequalities of the truncated moment polytope.

We recursively enumerate the integer moments one at a time.

Once \(m_1,\ldots,m_{d-1}\) are known, the polynomial \(q\) is uniquely determined through
\[
\frac{q(x)}{f(x)}
=\sum_{k\geq0}\frac{m_k}{x^{k+1}}.
\]

I used rational root isolation, integer arithmetic for the inequalities with conservative error bounds, and exact resultant determinants. Final candidate signs and comparisons were checked with refined rational intervals.

This avoids imposing arbitrary coefficient bounds on \(q\).

---

# 3. A concrete counterexample to the resultant-one optimum

Consider the Salem number
\[
\lambda=1.200026523987\ldots
\]
with trace polynomial
\[
f(x)=x^7-7x^5-x^4+13x^3+4x^2-4x-1.
\]

The optimum is attained at
\[
\boxed{
q(x)=2x^5+2x^4-7x^3-6x^2+3x+1.
}
\]

We have
\[
\frac{q(R)}{f'(R)}
=0.747530412390\ldots
\]
and
\[
\operatorname{Res}(f,q)=-5.
\]

There is no resultant-one admissible interlacer with \(w\leq1\).

Even more informative is the example
\[
\lambda=1.252775937410\ldots.
\]

Here the optimal unrestricted interlacer gives
\[
w=0.763639465568\ldots,\qquad
|\operatorname{Res}(f,q)|=13,
\]
whereas the optimal resultant-one interlacer gives
\[
w=0.801766277917\ldots.
\]

Thus even when a unit interlacer exists, restricting to units can exclude the optimum.

This settles one of our proposed tests.

---

# 4. A general theorem against bounded resultants

An agent also found an infinite family showing that the obstruction can be made arbitrarily large.

**Theorem.** For every \(M>0\) and every degree \(d\) divisible by \(4\), there exists a Salem trace polynomial \(f\) of degree \(d\) such that every admissible interlacer \(q\) satisfies
\[
\boxed{|\operatorname{Res}(f,q)|>M.}
\]

### Construction

Write
\[
C_n(2\cos\theta)=2\cos(n\theta).
\]

Choose a sufficiently large prime \(p\) satisfying
\[
p\equiv-1\pmod{
8\prod_{\substack{\ell\leq M\\\ell\text{ odd prime}}}\ell
}.
\]

Put
\[
f(x)=C_d(x)+2-pC_{d-1}(x).
\]

Since \(d\) is even,
\[
f(x)=C_{d/2}(x)^2-pC_{d-1}(x).
\]

At the points
\[
x_j=2\cos\frac{j\pi}{d-1},
\qquad 0\leq j\leq d-1,
\]
the values \(C_{d-1}(x_j)=2(-1)^j\) force alternating signs.

Consequently, \(f\) has \(d-1\) interior roots and one exterior root \(R>2\).

If \(f\) were reducible, some irreducible factor would have all its roots in \([-2,2]\). For a root \(\rho\) of that factor, every conjugate of the algebraic integer \(C_{d-1}(\rho)\) would have modulus at most \(4/p<1\).

Hence
\[
C_{d-1}(\rho)=0,
\qquad
C_{d/2}(\rho)=0.
\]

These two Chebyshev polynomials have no common root because \(d-1\) is odd and \(d/2\) is even. This proves irreducibility.

Now modulo \(p\),
\[
f\equiv C_{d/2}^2.
\]

Thus
\[
\operatorname{Res}(f,q)
\]
is a square modulo \(p\).

On the other hand, the required interlacing signs imply
\[
\operatorname{sgn}\operatorname{Res}(f,q)
=(-1)^{(d-1)(d-2)/2}=-1.
\]

By the choice of \(p\) and quadratic reciprocity, every positive integer up to \(M\) is a quadratic residue modulo \(p\), whereas its negative is a nonresidue.

Consequently
\[
\operatorname{Res}(f,q)\notin\{-1,\ldots,-M\}.
\]
\(\square\)

**Limitation.** The exterior roots in this family are large. The theorem does not exclude a bounded-resultant result specifically for Salem numbers approaching \(1\). The computational results nevertheless give little motivation to impose that extra condition.

---

# 5. The more promising result — a constructive transfer theorem

This is the positive theoretical result I would keep.

Define
\[
j(f)=\min_{\substack{\gamma\in\mathbb Z[R]^\vee\\
\gamma\gg0}}\operatorname{Tr}\gamma,
\]
the minimum trace of a totally positive codifferent element, and
\[
W(f)=\min_q\frac{q(R)}{f'(R)}
\]
over the interlacers of Problem (9).

We now have a direct comparison between these two optimization problems.

## Theorem
\[
\boxed{
\frac{j(f)}{R+2}\leq W(f)\leq4\lambda\,j(f)^2.
}
\tag{31}
\]

The upper bound is constructive and makes no assumption on a resultant.

### Lower bound

For an admissible \(\beta\), the element
\[
\gamma=(R-2)\beta
\]
is totally positive and belongs to the codifferent.

Its trace is
\[
\operatorname{Tr}\gamma
=\operatorname{Tr}(R\beta)
=\sum_{i<d}(R-\rho_i)v_i
<(R+2)w.
\]

Therefore
\[
W(f)\geq\frac{j(f)}{R+2}.
\]

### Upper bound

Take a totally positive codifferent element \(\gamma\) of minimum trace \(j\).

Write
\[
s=\sigma_R(\gamma)>0.
\]

Define the integer sequence
\[
m_n=\operatorname{Tr}(\gamma C_n(R)).
\]

Because
\[
m_n=s(\lambda^n+\lambda^{-n})
+\sum_{i<d}\gamma_i C_n(\rho_i),
\]
and the interior contribution has absolute value at most \(2(j-s)\), eventually \(m_n>2j\).

Let \(n\geq1\) be the first such index.

Consider
\[
\boxed{
\beta=\gamma\bigl(jC_n(R)-m_n\bigr).
}
\]

This element belongs to the codifferent, and
\[
\operatorname{Tr}\beta
=jm_n-m_nj=0.
\]

At every interior embedding,
\[
jC_n(\rho_i)-m_n\leq2j-m_n<0.
\]

The exterior embedding is therefore positive. We have constructed precisely the sign pattern required for Problem (9).

Its exterior weight satisfies
\[
w=s\bigl(jC_n(R)-m_n\bigr)
<sjC_n(R).
\]

Minimality of \(n\) gives
\[
sC_{n-1}(R)\leq4j.
\]

Finally,
\[
C_n(R)\leq\lambda C_{n-1}(R),
\]
so
\[
w<4\lambda j^2.
\]
\(\square\)

This provides an explicit passage from ordinary totally positive interlacers to Problem (9), without requiring the former to satisfy auxiliary endpoint conditions.

---

# 6. An additional improvement when \(f(2)=-1\)

There is an exact equivalence in the particularly important unit-endpoint case.

When
\[
f(2)=-1,
\]
the element \(R-2\) is an algebraic unit of \(\mathbb Z[R]\).

Consequently, multiplication by \(R-2\) is a bijection of the codifferent.

The admissible trace-zero elements correspond exactly to totally positive \(\gamma\) satisfying
\[
\operatorname{Tr}\left(\frac{\gamma}{R-2}\right)=0.
\]

Writing \(\Delta=R-2\), the equality becomes
\[
\boxed{
\frac{\gamma_R}{\Delta}
=
\sum_{i<d}\frac{\gamma_i}{2-\rho_i}
=W_\gamma.
}
\tag{32}
\]

Here \(W_\gamma\) is the corresponding weight in Problem (9).

In particular, the endpoint question becomes a precise balancing problem between one exterior embedding and all interior embeddings.

There is also a useful integrality consequence:
\[
\frac{\gamma_R}{\Delta}
-\sum_{i<d}\frac{\gamma_i}{2-\rho_i}
\in\mathbb Z.
\]

Hence it suffices to find a totally positive codifferent element for which both quantities are less than \(1\). Their difference would automatically vanish.

This is a genuine arithmetic rounding mechanism, although obtaining the required inequalities remains open.

---

# 7. What this tells us about the unrestricted problem

The data support a much simpler question than the resultant-one proposal.

> **Can every sufficiently small Salem trace admit a totally positive codifferent element of trace at most two?**

All 69 computed minimizers of Problem (9) generate such elements through multiplication by \(R-2\).

The previous signed-mass theorem already shows that a uniform bound on \(j(f)\) would prove the Salem gap. The new comparison theorem additionally connects the constructions explicitly.

There is an important caution. The 69 examples are of low trace degree, at most 12. Generic degree-dependent bounds on the minimum trace are already relatively strong in this range. The observed trace-two phenomenon needs testing in genuinely high degrees before it deserves conjectural status.

## My assessment

| Direction | Decision |
|---|---|
| Universal multiplicative descent | Closed |
| Rational square descent | Closed |
| Resultant-one minimizers | Disproved |
| Bounded resultants without a smallness hypothesis | Disproved |
| Exact integer moment enumeration | Useful and working |
| Transfer from totally positive interlacers | Proved |
| Degree-independent minimum trace bound | Main remaining target |

The most worthwhile next attack is the **minimum totally positive trace problem in high degree**, using the special geometry of the Salem trace order. I would stop pursuing auxiliary resultant restrictions unless there is new evidence for them.

The cloud workspace remains inaccessible. I performed the enumeration using the available JavaScript execution engine, so the results above have been computed, but the scripts and certificates have not yet been saved to the repository.

---

## 443 · User

Continue

---

## 444 · Assistant

I’ll test the trace-two hypothesis in higher degree and look for a proof or a counterexample. I’ll also check whether the earlier transfer theorem can be sharpened enough to change what we need for the gap.

---

## 445 · Assistant

The first high-degree tests uncovered a bias in the sample. Many classical Salem families come with a level-one interlacer built into their construction. I’ll separate those cases and focus on examples where that shortcut is unavailable.

---

## 446 · Assistant

I found a single construction that handles both signs in the Boyd families and removes cyclotomic factors. There’s also a short proof of when that construction can reach level one. I’ll check the endpoint factors and test the formulas on explicit high-degree examples.

---

## 447 · Assistant

We have a new high-degree result. **For every fixed Pisot seed, the classical Boyd construction eventually produces Salem traces of interlacer level at most two.** This includes families with additional cyclotomic factors, which were an obstacle in our earlier analysis.

I also found a rigidity result explaining exactly when this construction can produce level one.

The unrestricted Salem gap remains open. The significance here is that we can now distinguish a large class where bounded level is provable from the genuinely unrestricted problem.

# 1. The high-degree theorem

Let \(A\in\mathbb Z[z]\) be the minimal polynomial of a Pisot number \(\theta\), of degree \(m\), and write
\[
A^*(z)=z^mA(1/z).
\]

Consider the Boyd polynomials
\[
F_n(z)=z^nA(z)+\varepsilon A^*(z),
\qquad \varepsilon\in\{-1,1\}.
\]

Suppose that \(F_n\) consists of a Salem polynomial and cyclotomic factors. Write \(\lambda_n\) for its Salem number and \(f_n\) for the corresponding trace polynomial.

Recall our minimum level
\[
j(f)=\min_{\substack{\gamma\in\mathbb Z[R]^\vee\\
\gamma\gg0}}\operatorname{Tr}\gamma.
\]

**Theorem.** For every fixed Pisot seed \(A\), for all sufficiently large \(n\),
\[
\boxed{
\begin{aligned}
\lambda_n<\theta&\implies j(f_n)=1,\\
\lambda_n>\theta&\implies j(f_n)\leq2.
\end{aligned}}
\]

There is no restriction on the degree of the Salem factor.

In particular, the theorem gives infinitely many high-degree examples for which the trace-two hypothesis holds unconditionally.

## 2. Proof — an exact quadrature formula

Introduce
\[
S(z)=\frac{z^nA(z)}{F_n(z)}.
\]

Assume initially that the roots \(u\) of \(F_n\) are simple, as is the case for sufficiently large \(n\).

Define
\[
b_u=\frac{u^{n-1}A(u)}{F_n'(u)}.
\]

Partial fractions give
\[
S(z)=\sum_{F_n(u)=0}b_u\frac{z}{z-u}.
\]

At infinity,
\[
S(z)=1+O(z^{-n}).
\]

Consequently,
\[
\boxed{
\sum_u b_u=1,\qquad
\sum_u b_u u^k=0
\quad(1\leq k<n).
}
\tag{33}
\]

Reciprocity gives
\[
b_u=b_{u^{-1}},
\]
so the same identity holds for negative \(k\) with \(|k|<n\).

Therefore, for every Laurent polynomial \(P\) supported on frequencies strictly between \(-n\) and \(n\),
\[
\boxed{
\sum_u b_uP(u)=[z^0]P(z).
}
\tag{34}
\]

This is an exact quadrature rule, independent of the degree of the Salem factor.

There is also an arithmetic property valid without the frequency restriction:
\[
\sum_u b_u u^k\in\mathbb Z
\qquad(k\in\mathbb Z).
\tag{35}
\]

Indeed, these are the Laurent expansion coefficients of the integral rational function \(S\) at infinity, together with their reciprocal counterparts.

### Signs of the weights

Put
\[
\Phi(z)=\frac{z^nA(z)}{A^*(z)}.
\]

At a root of \(F_n\),
\[
b_u=\left(\frac{u\Phi'(u)}{\Phi(u)}\right)^{-1}.
\]

For \(u=e^{it}\), this is the reciprocal of the angular derivative of \(\Phi\).

Because \(A\) is fixed and has no unit-circle zeros,
\[
\frac{d}{dt}\arg\Phi(e^{it})
=n-m+2\operatorname{Re}\frac{e^{it}A'(e^{it})}{A(e^{it})}
=n+O_A(1).
\]

Hence all unit-circle weights \(b_u\) are positive for sufficiently large \(n\).

The exterior weight has sign
\[
\operatorname{sgn}b_{\lambda_n}
=\operatorname{sgn}A(\lambda_n)
=
\begin{cases}
-1,&\lambda_n<\theta,\\
+1,&\lambda_n>\theta.
\end{cases}
\]

We now need a polynomial that removes the unwanted cyclotomic roots while preserving positivity on the Salem embeddings.

---

# 3. Removing every cyclotomic factor at once

Let \(N\geq2\) be a common multiple of the orders of all the cyclotomic roots of \(F_n\).

Consider the Laurent polynomial
\[
P_N(z)=2-z^N-z^{-N}.
\]

On the unit circle,
\[
P_N(e^{it})=4\sin^2(Nt/2)\geq0.
\]

It vanishes at every cyclotomic root of \(F_n\). At the exterior root,
\[
P_N(\lambda_n)<0.
\]

### Case A — approach from below

Suppose \(\lambda_n<\theta\).

The products
\[
b_uP_N(u)
\]
are strictly positive at every Salem root and vanish at every other root.

They are equal on reciprocal pairs and therefore define the embeddings of an element \(\gamma\in\mathbb Q(R)\).

For \(N<n\), formula (34) gives
\[
2\operatorname{Tr}\gamma
=\sum_u b_uP_N(u)=2.
\]

Hence
\[
\operatorname{Tr}\gamma=1.
\]

Furthermore, for every \(k\geq1\),
\[
\operatorname{Tr}(\gamma C_k(R))
=\sum_u b_uP_N(u)u^k\in\mathbb Z
\]
by (35).

Because the monic Chebyshev polynomials form an integral basis of the trace order as a free abelian group, this proves
\[
\gamma\in\mathbb Z[R]^\vee.
\]

We have constructed a totally positive element of trace one.

Thus
\[
\boxed{j(f_n)=1.}
\]

### Case B — approach from above

Suppose \(\lambda_n>\theta\).

Now the exterior weight is already positive. Use
\[
Q_N(z)=(2-z-z^{-1})(2-z^N-z^{-N}).
\]

This polynomial is positive at the noncyclotomic unit roots and at the exterior pair, and vanishes at every cyclotomic root.

For \(N+1<n\), its constant coefficient is \(4\), so
\[
2\operatorname{Tr}\gamma=4.
\]

The same integrality argument gives
\[
\boxed{j(f_n)\leq2.}
\]

This is the desired construction.

---

# 4. Why the degree condition eventually holds

The remaining question is whether the least common multiple \(N\) might grow with \(n\).

For a fixed Pisot seed, it is uniformly bounded.

Let
\[
s=\#\operatorname{supp}A,
\qquad
M_A=\prod_{\substack{p\text{ prime}\\p\leq2s}}p.
\]

**Lemma.** Every root of unity \(\zeta\) satisfying
\[
\zeta^nA(\zeta)+\varepsilon A^*(\zeta)=0
\]
has order at most
\[
2mM_A.
\]

### Proof

Partition the vanishing sum into minimal rational vanishing subsums.

Mann's theorem implies that the ratio of any two roots of unity appearing in a common minimal subsum has order dividing \(M_A\).

If two terms in such a subsum come from the same side of the equation, their exponents differ by a nonzero integer of absolute value at most \(m\), giving the required bound.

Otherwise, every minimal subsum is a pair consisting of one term from each side. Comparing two such pairs gives an exponent difference of absolute value at most \(2m\).

If all those differences vanish, the support and coefficients of \(A\) agree with its reciprocal up to a common monomial and sign. This would make \(A\) reciprocal, contrary to its Pisot character, apart from the reciprocal quadratic case which can be treated separately.

This proves the lemma.

Consequently, a fixed common multiple of all possible conductors works for every \(n\).

That completes the high-degree theorem for nonreciprocal Pisot seeds; the reciprocal quadratic case has a direct factorization and does not produce a growing Salem family.

---

# 5. A rigidity theorem for level one

There is a surprisingly short classification explaining the preceding construction.

**Theorem.** Suppose
\[
P(z)=2+\sum_{j=1}^D a_j(z^j+z^{-j}),
\qquad a_j\in\mathbb Z,
\]
is nonnegative on the unit circle.

Then either \(P=2\), or
\[
\boxed{P(z)=2\pm(z^D+z^{-D})}
\]
for some \(D\geq1\).

### Proof

Assume \(a_D\ne0\).

Since \(P\geq0\), its Fourier coefficients satisfy
\[
|a_D|<2.
\]

Integrality forces \(a_D=\pm1\).

Now average \(P\) over the \(D\) roots of
\[
z^D=-a_D.
\]

All intermediate frequencies disappear under the averaging, giving
\[
\frac1D\sum_{z^D=-a_D}P(z)
=2-2a_D^2=0.
\]

Every summand is nonnegative, so \(P\) vanishes at each of these \(D\) points.

Each zero has even multiplicity because \(P\) is nonnegative on the circle. The polynomial \(z^DP(z)\) has degree \(2D\), so all its zeros are now accounted for.

Therefore
\[
P(z)=2+a_D(z^D+z^{-D}).
\]
\(\square\)

### Consequence

Within our exact quadrature construction, the globally nonnegative integral multipliers of trace one are completely classified.

For approach from below, the only nonconstant possibility is
\[
2-C_D(x).
\]

For approach from above, one can also obtain level one when all the cyclotomic roots simultaneously satisfy
\[
\zeta^D=-1
\]
for some \(D<n\), using
\[
2+C_D(x).
\]

Otherwise the level-two construction remains available.

This classification avoids the much more elaborate root-system argument that we initially considered.

---

# 6. High-degree examples

I tested the construction using the smallest Pisot seed
\[
A(z)=z^3-z-1,
\]
whose exterior root is the plastic number
\[
\theta=1.324717957244746\ldots.
\]

The cyclotomic factors below were calculated by exact integer polynomial division. Mann's bound here gives maximum possible conductor \(180\), so the division search covers all possible cyclotomic factors.

| \(n\) | Sign | Salem trace degree | Cyclotomic conductors | Certified level |
|---:|:---:|---:|---|---:|
| 39 | − | 20 | 1, 2 | 1 |
| 39 | + | 19 | 8 | 1 |
| 46 | + | 22 | 2, 12 | ≤2 |
| 100 | − | 48 | 1, 3, 12 | 1 |
| 101 | − | 51 | 1, 2 | 1 |
| 106 | + | 52 | 2, 12 | ≤2 |
| 300 | − | 151 | 1 | 1 |
| 301 | − | 150 | 1, 2, 3 | 1 |
| 1000 | − | **498** | 1, 3, 12 | **1** |
| 1001 | − | **501** | 1, 2 | **1** |
| 1006 | + | **502** | 2, 12 | **≤2** |

For instance, take \(n=1000\) in the minus family. Its entire cyclotomic part is removed by
\[
P(z)=2-z^{12}-z^{-12}.
\]

This yields a monic integral interlacer of a trace polynomial of degree \(498\), corresponding to a Salem number of degree \(996\).

The degrees can be increased arbitrarily.

---

# 7. What this means for Problem (9)

Recall our earlier constructive transfer
\[
W(f)\leq4\lambda j(f)^2.
\]

Combining it with the new theorem gives
\[
\boxed{
W(f_n)\leq
\begin{cases}
4\lambda_n,&\lambda_n<\theta,\\
16\lambda_n,&\lambda_n>\theta,
\end{cases}
}
\]
for sufficiently large \(n\).

Thus we have a degree-independent construction of the interlacers required in Problem (9) throughout these families.

There is an important limitation. The Salem numbers in these families approach a fixed Pisot number greater than one. They cannot provide a sequence approaching one.

Consequently, their high degrees alone do not constitute evidence that the same construction will work for the unrestricted Salem gap.

---

# 8. The next genuinely unrestricted question

The useful part of this proof is the quadrature identity. It suggests replacing the original minimum-trace problem by a rational-function construction.

Let \(F\) be an arbitrary Salem polynomial. Seek an auxiliary cyclotomic product \(C\) and an integral rational function
\[
S(z)=\frac{B(z)}{C(z)F(z)}
\]
such that:

1. \(S(z)+S(1/z)=1\).
2. \(S(z)=1+O(z^{-h})\) at infinity.
3. The normalized pole residues are positive at the interior Salem conjugates.
4. There exists an integral Laurent polynomial \(P\) of degree below \(h\), with bounded constant coefficient, vanishing on the auxiliary cyclotomic roots and correcting the exterior sign.

The preceding argument would then manufacture a bounded-trace totally positive codifferent element.

For the Boyd families, we have explicit solutions to all four requirements.

For unrestricted Salem numbers, the decisive issue is whether we can construct such rational functions with sufficient contact at infinity **without first assuming the existence of a bounded-level interlacer**.

That is where I would concentrate the next attack. It offers an explicit construction to generalize and a precise condition by which to judge progress.

**Bottom line:** we have proved a bounded-level result in arbitrarily high degrees, classified the simplest multipliers, and identified why the most accessible high-degree numerical families are biased toward positive results. We have not yet obtained a new unconditional lower bound for arbitrary Salem numbers.

The cloud workspace remains inaccessible. The exact polynomial divisions were performed in the available JavaScript execution engine, and the derivations have not been committed to the repository.

---

## 448 · User

Continue

---

## 449 · Assistant

I’ll check whether the rational-function construction adds any leverage beyond finding an interlacer directly. I’ll also test whether the level-one restriction can be relaxed without losing integrality.

---

## 450 · Assistant

The reverse construction works. Starting from a positive codifferent element, we can manufacture arbitrarily long contact at infinity, so that length alone gives no new bound. I also found a degree obstruction for multipliers with simple cyclotomic zeros. I’ll check the count against the angular spacing of Salem conjugates.

---

## 451 · Assistant

Counting many empty arcs together gives a stronger bound than using the largest gap alone. For bounded Salem numbers, a cyclotomic multiplier positive at every interior conjugate either has only even-multiplicity zeros or has nearly linear degree in the trace degree. This leaves the globally nonnegative multipliers as a separate case.

---

## 452 · Assistant

We have obtained a useful distinction between the genuinely restrictive part of the quadrature construction and the part that merely reformulates the Salem problem.

There are three results from this round.

1. An **exact converse theorem** for the auxiliary rational-function construction.
2. A new **nearly linear degree obstruction** for cyclotomic multipliers that change sign on the unit circle.
3. A further rigidity condition for level-one constructions with simple auxiliary poles.

The second result is the one I find most interesting, because it combines the arithmetic of cyclotomic polynomials with the distribution of Salem conjugates.

# 1. The rational-function construction has an exact converse

Let
\[
F(z)=z^d f(z+z^{-1})
\]
be the Salem polynomial, and assume that
\[
\gamma=\frac{g(R)}{f'(R)}\in\mathbb Z[R]^\vee
\]
is totally positive, with
\[
\operatorname{Tr}\gamma=j.
\]

Recall that we were looking for an auxiliary function \(S\) satisfying
\[
S(z)+S(1/z)=1,\qquad
S(z)=1+O(z^{-h})
\]
with suitable pole residues.

**Theorem 1.** Every totally positive codifferent element of trace \(j\) gives such a rational function with integral numerator, a cyclotomic auxiliary denominator, and contact order exceeding the degree of the correcting Laurent polynomial.

We can even arrange arbitrarily large contact order and simple auxiliary poles.

### Proof

Put \(x=z+z^{-1}\) and define
\[
D(z)=(z-z^{-1})\frac{g(x)}{f(x)}.
\]

Then
\[
D(1/z)=-D(z),
\qquad D(\infty)=j.
\]

Take a symmetric integral Laurent polynomial
\[
P(z)=2j+\sum_{k=1}^m a_k(z^k+z^{-k}),
\]
with \(a_m=1\), whose lift \(z^mP(z)\) is cyclotomic.

Define
\[
\boxed{
S(z)=
\frac{D(z)+j+\sum_{k=1}^m a_kz^k}{P(z)}.
}
\tag{36}
\]

Immediately,
\[
S(z)+S(1/z)=1.
\]

Furthermore,
\[
S(z)-1
=
\frac{D(z)-j-\sum_{k=1}^m a_kz^{-k}}{P(z)}
=O(z^{-m-1}).
\]

The numerator is integral after clearing the denominator \(F(z)z^mP(z)\).

At a Salem root \(u\), the normalized residue is
\[
b_u=\frac{\sigma_i(\gamma)}{P(u)},
\qquad u+u^{-1}=\rho_i.
\]

Thus multiplying the residues by \(P\) recovers precisely the original element \(\gamma\).

A simple choice is the Fejér polynomial
\[
P(z)=
\left(\sum_{k=0}^{2j-1}z^k\right)
\left(\sum_{k=0}^{2j-1}z^{-k}\right),
\]
which is nonnegative on the circle and has constant coefficient \(2j\).

Its cyclotomic roots are repeated, but we can remove that restriction.

## 2. Simple auxiliary poles and arbitrarily long contact

The second agent found the following particularly effective alternative:
\[
P_0(z)=z^{-(4j-2)}
\left(\sum_{k=0}^{2j-1}z^{2k}\right)
\left(\sum_{k=0}^{4j-2}z^k\right).
\]

It has the following properties.

- It is a symmetric integral Laurent polynomial.
- Its constant coefficient is \(2j\).
- Its lift is a squarefree product of cyclotomic polynomials.
- It is positive in a neighbourhood of \(z=1\).

Indeed,
\[
P_0(e^{it})=
\frac{\sin(2jt)}{\sin t}
\frac{\sin((4j-1)t/2)}{\sin(t/2)}.
\]

The two sets of cyclotomic roots are disjoint because the relevant orders divide \(4j\) and \(4j-1\), respectively.

Now use simultaneous Dirichlet approximation to choose an arbitrarily large positive integer \(N\) such that
\[
u_i^N
\]
lies sufficiently close to \(1\) for every unit-circle conjugate \(u_i\).

Then
\[
P(z)=P_0(z^N)
\]
is positive at all the Salem conjugates, including the exterior pair, and still has squarefree cyclotomic lift.

Substituting this into (36) gives
\[
h\geq N(4j-2)+1.
\]

Therefore:

\[
\boxed{
\begin{gathered}
\text{A positive codifferent element of trace }j\\
\Longleftrightarrow\\
\text{the generalized corrected quadrature construction}\\
\text{with constant coefficient }2j.
\end{gathered}}
\]

Here the equivalence permits auxiliary residues of either sign and only requires multiplier positivity on the Salem spectrum.

This is important for our research strategy. **Arbitrarily long contact at infinity cannot itself provide the missing arithmetic bound.** The contact can be manufactured once the desired codifferent element is already known.

---

# 3. A new obstruction from the spacing of cyclotomic roots

The preceding construction used a potentially enormous integer \(N\). Is that expense essential?

For sign-changing cyclotomic multipliers, we can prove that a substantial degree expense is unavoidable.

Let \(P\) be a symmetric integral Laurent polynomial whose lift is cyclotomic. Suppose
\[
P(u_i)>0
\]
at all the unit-circle conjugates of the Salem number.

Write \(2b\) for the number of distinct roots of the lift that occur with odd multiplicity.

These are precisely the zeros where \(P(e^{it})\) changes sign.

**Theorem 2.** For bounded Salem numbers of trace degree \(d\), either \(b=0\), or
\[
\boxed{
b\gg
\frac{d}{\log(2d)\,[\log\log(10d)]^2}.
}
\tag{37}
\]

The implied constant can depend on the fixed upper bound for the Salem number.

In particular, for a sequence with \(d\to\infty\), a cyclotomic multiplier of degree \(d^{1-\varepsilon}\) or smaller which is positive at all the Salem conjugates cannot change sign on the circle.

This is substantially stronger than a bound obtained from the largest angular gap alone.

## 4. Proof of the degree obstruction

The argument combines two ingredients.

### Step A. The negative arcs cannot all be extremely short

Normalize the circle to have circumference \(1\).

Let \(\mathcal N\) be the set of conductors of the odd-multiplicity cyclotomic factors. Thus
\[
\sum_{n\in\mathcal N}\varphi(n)=2b.
\]

The \(2b\) sign-changing zeros divide the circle into alternating positive and negative arcs.

Every negative arc contains no Salem conjugate.

We need a lower bound for the total length of a substantial collection of these arcs.

For two conductors \(r,s\), let
\[
g=\gcd(r,s),\qquad \ell=\operatorname{lcm}(r,s).
\]

The difference between two corresponding rational angles is a multiple of \(1/\ell\).

For each fixed difference, the number of ordered pairs of primitive angles producing it is at most \(\varphi(g)\). Indeed, there are \(g\) unrestricted solutions, and imposing primitivity at every prime dividing \(g\) leaves at most the proportion \(\varphi(g)/g\).

Hence the number of distinct ordered pairs at circular distance less than \(\delta\) is bounded by
\[
2\delta\ell\varphi(g).
\]

Using
\[
\ell\varphi(g)
=
\varphi(r)\varphi(s)\frac{\ell}{\varphi(\ell)},
\]
and the standard estimate
\[
\frac{\ell}{\varphi(\ell)}
\ll\log\log(10\ell),
\]
we obtain, after summing over the conductors,
\[
\#\{\text{distinct close pairs}\}
\ll
\delta b^2\log\log(10b).
\]

Here we used \(r,s\ll b^2\), which follows from the elementary lower bound for Euler's totient.

Take
\[
\delta=\frac{c}{b\log\log(10b)}
\]
with a sufficiently small absolute \(c\).

At most \(b/2\) negative arcs can have length less than \(\delta\).

We conclude that there are at least \(b/2\) disjoint arcs of length \(\delta\) containing no Salem conjugate.

### Step B. The energy cost of many empty arcs

Let
\[
\nu=\frac1{2d-2}\sum_{\text{unit conjugates }u_i}
\delta_{\arg u_i/(2\pi)}
\]
and let \(m\) be normalized Haar measure.

The discriminant energy estimate gives, for \(r=e^{-1/(2d)}\),
\[
\sum_{k\geq1}
\frac{r^k|\widehat\nu(k)|^2}{k}
\ll\frac{\log(2d)}d.
\tag{38}
\]

Place a smooth nonnegative bump of height one, supported in the middle half of each of the empty arcs of length \(\delta\). Let \(G\) be the sum of these bumps.

Then
\[
\int G\,d\nu=0,
\qquad
\int G\,dm\gg b\delta.
\]

Since their supports are disjoint,
\[
\|G\|_2^2\ll b\delta,\qquad
\|G'\|_2^2\ll b/\delta.
\]

Consequently,
\[
\sum_{k\ne0}|k||\widehat G(k)|^2
\leq
\left(\sum_k|\widehat G(k)|^2\right)^{1/2}
\left(\sum_k k^2|\widehat G(k)|^2\right)^{1/2}
\ll b.
\]

Apply Cauchy–Schwarz to the Poisson-smoothed discrepancy using (38). This gives
\[
\left|\int G\,d(\nu_{\sqrt r}-m)\right|
\ll\sqrt{\frac{b\log(2d)}d}.
\]

The smoothing cost is \(O(1/(d\delta))\), since every conjugate is separated from the support of \(G\) by a distance comparable to \(\delta\).

We therefore obtain
\[
b\delta
\ll
\sqrt{\frac{b\log(2d)}d}
+\frac1{d\delta}.
\]

Substitute the value of \(\delta\).

Either the second term is already sufficiently large to imply
\[
b\gg\frac{d}{[\log\log(10b)]^2},
\]
or the first gives
\[
b\gg
\frac{d}{\log(2d)[\log\log(10b)]^2}.
\]

If \(b>d\), the desired conclusion is automatic. Otherwise we may replace \(b\) inside the iterated logarithm by \(d\).

This proves (37). \(\square\)

---

# 5. What the obstruction eliminates

Here is the consequence for our original proposal.

Suppose we want to construct an auxiliary multiplier of Laurent degree
\[
m=O\left(\frac{\log d}{L}\right)
\]
or even
\[
m=L^{-A}
\]
for a fixed \(A\).

Voutier's lower bound implies that these quantities are polylogarithmic in \(d\) along a hypothetical sequence approaching \(1\).

Theorem 2 therefore forces every cyclotomic zero to have even multiplicity.

Since the multiplier is positive at the Salem conjugates, it must be nonnegative throughout the circle.

We have thus reduced the low-degree multiplier search to
\[
\boxed{
P(e^{it})\geq0\quad\text{for every }t.
}
\]

This is an actual restriction on the permissible auxiliary-polynomial construction. We cannot exploit narrow sign-changing regions between the Salem conjugates using a low-degree cyclotomic polynomial.

It also explains why the Dirichlet construction in Section 2 is expensive.

---

# 6. The level-one case becomes especially rigid

Recall the previous classification:

If
\[
P(z)=2+\sum_{k=1}^m a_k(z^k+z^{-k})
\]
is integral and globally nonnegative, then
\[
P(z)=2\pm(z^m+z^{-m})
\]
or \(P=2\).

Combine this with Theorem 2.

For sufficiently large degree, every sublinear-degree cyclotomic multiplier of level one, with degree \(O(d^{1-\varepsilon})\) and positive on the Salem conjugates, necessarily has the form
\[
\boxed{P=2-C_m\quad\text{or}\quad P=2+C_m.}
\]

There is a further restriction when the rational function is required to have simple auxiliary poles.

Consider \(P=2-C_m\). Formula (36) becomes
\[
S(z)=\frac{D(z)+1-z^m}{2-z^m-z^{-m}}.
\]

At a nonreal \(m\)-th root of unity \(\zeta\), the denominator has a double zero.

For the pole of \(S\) to be at most simple, its numerator must vanish there.

Since \(1-\zeta^m=0\),
\[
D(\zeta)=0.
\]

But
\[
D(\zeta)
=(\zeta-\zeta^{-1})
\frac{g(\zeta+\zeta^{-1})}
{f(\zeta+\zeta^{-1})}.
\]

Consequently
\[
\boxed{
g(2\cos(2\pi a/m))=0
}
\]
for every relevant nonreal \(m\)-th root.

Equivalently,
\[
\boxed{
\prod_{\substack{r\mid m\\r>2}}\Psi_r(x)
\mid g(x),
}
\tag{39}
\]
where \(\Psi_r\) denotes the real cyclotomic polynomial.

For \(P=2+C_m\), the analogous divisibility holds using the roots of \(z^m=-1\).

Thus a long-contact, low-degree, simple-pole construction of level one forces a large, explicitly prescribed cyclotomic divisor of the interlacer itself.

This is considerably stronger than merely asking for an integral interlacer.

---

# 7. A further dichotomy from the winding number

The agents also checked the following exact relationship.

Suppose a reduced rational function of the type under consideration is written
\[
S(z)=\frac{z^hA(z)}{z^hA(z)\pm A^*(z)},
\]
with only one exterior reciprocal pair in its denominator.

Let \(r\) be the number of exterior roots of \(A\), counted with multiplicity, and let \(k_-\) be the number of negative normalized residues at the unit-circle poles.

Then, assuming simple unit poles,
\[
\boxed{r=1+k_-.}
\tag{40}
\]

Indeed, the winding number of
\[
\Phi(z)=z^h\frac{A(z)}{A^*(z)}
\]
equals
\[
h+\deg A-2r.
\]

Counting signed crossings of the corresponding level on the circle gives
\[
h+\deg A-2-2k_-.
\]

Equating the expressions proves (40).

In particular, if every unit-circle residue is positive, the seed has exactly one exterior root. In the reduced, nondegenerate situation this leads back to a Pisot seed.

Thus a genuinely new unrestricted construction outside the Pisot framework must involve negative auxiliary weights, or a mechanism compensating for signs at selected poles.

---

# 8. Assessment

The situation is now clearer.

| Proposed mechanism | Result |
|---|---|
| Arbitrarily long rational contact | Equivalent to the original bounded-level problem when unrestricted auxiliary factors are allowed |
| Simple auxiliary poles | Can also be manufactured by sufficiently high-degree cyclotomic dilations |
| Low-degree sign-changing cyclotomic correction | Excluded by Theorem 2 |
| Low-degree level-one multiplier | Classified as \(2\pm C_m\) |
| Simple-pole level-one construction | Forces explicit cyclotomic divisibility of the interlacer |
| All unit-circle residues positive | Forces a Pisot-type seed |

**The most promising remaining case is level two with globally nonnegative integral Laurent multipliers.**

At level two, their constant coefficient is \(4\). Unlike the level-one case, there is greater flexibility. For example,
\[
(2-C_a)(2-C_b),\qquad a\ne b,
\]
is always available, and its vanishing set can remove several different cyclotomic families simultaneously.

The question worth pursuing is whether the combination of constant coefficient \(4\), global nonnegativity, integrality and cyclotomic roots admits a useful structural classification. Such a classification would tell us precisely how much flexibility this construction actually provides.

I would also keep Theorem 2 independently of the quadrature programme. Its conclusion applies to arbitrary cyclotomic sign tests on Salem conjugates, and it may have applications to the earlier interlacing and record-descent approaches.

The unrestricted gap is still unresolved. The new result eliminates a sizeable class of possible auxiliary-polynomial constructions, but it does not yet produce the required bounded-trace element.

The cloud workspace remains inaccessible, so the proofs have not been committed to the repository.

---

## 453 · User

Continue

---

## 454 · Assistant

I’ll work on the constant-coefficient-four classification and test whether it gives a construction for Salem traces. I’ll also check whether the classification is already known under a different name.

---

