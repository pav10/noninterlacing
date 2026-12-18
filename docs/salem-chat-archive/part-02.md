# Noninterlacing Codex chat: messages 119–225

[Archive index](README.md)

## 119 · Assistant

**The Bender–Robinson construction works: every Salem number \(\lambda\) has a power \(\lambda^N\) that is the reciprocal Mahler measure of an integer symmetric matrix.** I also get a restriction on which exponents can work. For the padded construction, if \(\lambda^N\) stays bounded while the degree grows, its trace polynomial must eventually have interlacing level at most **six**. Without padding, the level must be **one**. The remaining gap is an upper bound on the *first* exponent with an integral realization.

Bender’s Theorem 1 gives a rational symmetric matrix \(S\) with characteristic polynomial \(f\) when the Salem trace degree \(d\) is odd, and \(xf\) when \(d\) is even. Your modification of Dade–Robinson–Taussky–Ward is valid. Passing to \(A[y]/(y^2-Sy+1)\) gives a unit \(y\) even when the padded matrix \(S\) is singular. Some power of \(y\) is \(1\) modulo the extended conductor, so \(T=C_N(S)\) is integral. Its unique exceptional eigenvalue is \(\lambda^N+\lambda^{-N}\). McKee–Smyth then gives \(N\log\lambda\ge\log\lambda_{\mathrm L}\). This verifies the existence argument against both attached papers. [Bender, Theorem 1](</workspace/attachments/39af4155-98bd-4097-a35a-7fbbf3ec4941/CHARACTERISTIC POLYNOMIALS OF SYMMETRIC MATRICES.pdf>) · [Dade–Robinson–Taussky–Ward, §3](/workspace/attachments/eff5b16b-0d78-4c08-9b12-ad97a3aaf064/robinson1964.pdf)

**A restriction on good exponents.** Let \(f_N\) be the trace polynomial of \(\lambda^N\). Suppose an integral symmetric \(T\) realizes \((x-c)f_N\), where \(c=C_N(0)\in\{-2,0,2\}\). Then its minimal interlacing level satisfies the finite-degree bound
\[
\boxed{\displaystyle
m(f_N)\le
\left\lfloor\frac1d\sum_{f_N(s)=0}(s-c)^2\right\rfloor .}
\]
This condition depends only on \(f_N\) and \(c\), so it can exclude an exponent without searching for a rational frame.

To prove it, take a nonzero column \(v\) of \(T-cI\). It is an integer vector orthogonal to the padded eigenspace. Its rational cyclic subspace has minimal polynomial \(f_N\) by irreducibility, so \(v\) has nonzero projection onto every \(f_N\)-eigendirection. Consequently
\[
v^{\mathsf T}(xI-T)^{-1}v=\frac{g_v(x)}{f_N(x)}
\]
has strictly positive residues. The adjugate formula gives \(g_v\in\mathbb Z[x]\), and its leading coefficient is \(\|v\|^2\). Thus \(g_v\) strictly interlaces \(f_N\). At least \(d\) columns are nonzero, and their squared lengths sum to \(\operatorname{Tr}((T-cI)^2)\). Choosing the shortest proves the bound.

For bounded \(\lambda^N\) and growing degree, the ordinary trace conjugates tend to the arcsine law on \([-2,2]\), whose first two moments are \(0\) and \(2\). The exceptional root contributes \(o(1)\) to the average. Since the level is integral, eventually \(m(f_N)\le 2+c^2\). In the unpadded case a coordinate vector already gives a level-one interlacer.

**The conductor bound also survives padding**, with a correction. When \(4\mid N\), the padded component of \(y^N-1\) vanishes, so its full determinant norm gives no bound. Projecting the conductor \(I\) to an ideal \(J\subseteq\mathbb Z[r]\) instead gives
\[
[\mathbb Z[r]:J]^2\mid D_N,\qquad
[A:I]\le[\mathbb Z[r]:J]^2,\qquad
D_N=|N_{\mathbb Q(\lambda)/\mathbb Q}(\lambda^N-1)|.
\]
Thus \(\log[A:I]\le\log D_N\) even when \(4\mid N\). This applies to exponents certified by the conductor congruence. [Projection argument and interlacer proof](/workspace/noninterlacing/notes/salem_gap_programme.md)

For the Salem problem, the direction of the exponent bound is decisive. McKee–Smyth gives \(N\ge\log\lambda_{\mathrm L}/\log\lambda\). To infer a gap from it, we need an **upper** bound on a successful \(N\). Bender supplies a frame, and the conductor argument supplies a finite exponent, but neither controls how large that exponent is as the degree grows. The level test sharpens the obstruction: even a power passing the numerical threshold \(\lambda^N\ge\lambda_{\mathrm L}\) can still be excluded by its trace polynomial. I do not have a proof that some bounded exponent passes these tests and admits a realization, so the general gap and the existence of a smallest Salem number remain open.

---

## 120 · User

Note that with symmetric matrices we have Cauchy's interlacing too, i.e. the characteristic polynomial of symmetric matrix M is interlaced by the characteristic polynomials of all the principal submatrices of M. See also the other relations there as wrt angles, for example, as in Section 4 of [https://arxiv.org/pdf/2104.04330](https://arxiv.org/pdf/2104.04330)

---

## 121 · Assistant

I’ll check Section 4 and apply its angle identities to the Salem factor and the padded eigenvalue. The distinction between weak and strict interlacing matters here.

---

## 122 · Assistant

For one padded eigenvalue \(c\), the angle formula yields an exact divisibility: the squared length of its primitive integer eigenvector divides \(|f_N(c)|\). This gives level-one and level-two tests using only a single evaluation of the powered trace polynomial.

---

## 123 · Assistant

Yes. Cauchy interlacing gives a whole family of interlacers for the **same** matrix, and the angle identities constrain which families can occur together. For the Bender construction, this yields a stronger necessary condition on a candidate exponent \(N\): if its powered Salem trace has degree \(d\) and admits the one-dimensional padding at \(c\), then
\[
\boxed{\quad |f_N(c)|\,\operatorname{disc}(f_N)\ \ge\ d^d.\quad}
\]
There are also exact tests for when that padding already forces level one or two.

Write \(f=f_N\), \(p=(x-c)f\), and let \(q_i\) be the characteristic polynomial obtained by deleting row and column \(i\) of the proposed integral symmetric matrix \(T\). At a simple eigenvalue \(s\), the squared \(i\)-th coordinate of a normalized eigenvector is
\[
\frac{q_i(s)}{p'(s)}.
\]
Cauchy interlacing permits zero here, and that distinction is useful. The angle formula also gives \(\sum_i q_i=p'\). More strongly, for every pair \(i,j\), the product \(q_iq_j\) **must be a square modulo \(f\)**: its square root is the \((i,j)\) entry of \(\operatorname{adj}(xI-T)\), since the adjugate has rank one at each root of \(f\). This gives a way to reject individually valid interlacers that cannot be principal minors of the same matrix.

**At the padded eigenvalue, the angles are arithmetic.** Choose a primitive integer \(c\)-eigenvector \(v\). Then
\[
\operatorname{adj}(cI-T)=\frac{f(c)}{\|v\|^2}vv^{\mathsf T}.
\]
The adjugate is integral, and the products \(v_iv_j\) have gcd one. Hence \(\|v\|^2\mid |f(c)|\). Two consequences follow immediately:

- If \(|f(c)|<d+1\), some \(v_i=0\). The coordinate vector \(e_i\) then gives a **level-one** strict interlacer of \(f\).
- If \(\displaystyle |f(c)|<\sum_{j=1}^{d+1}j^2\), then some coordinate vanishes or two have the same absolute value. In the latter case a signed difference \(e_i\pm e_j\) lies in \(v^\perp\), giving **level at most two**.

Strictness in both cases follows from irreducibility: any nonzero rational vector in \(v^\perp\) has minimal polynomial \(f\) under \(T\), so it has nonzero projection on every \(f\)-eigendirection.

**For the discriminant bound**, choose a coordinate having nonzero projection on the \(f\)-space. Its \(d\) squared angles at the roots of \(f\) are all positive and sum to at most one. Their product is exactly
\[
\prod_{f(r)=0}\frac{q_i(r)}{(r-c)f'(r)}
=\frac{|\operatorname{Res}(f,q_i)|}{|f(c)|\,\operatorname{disc}(f)}.
\]
AM–GM bounds the left side by \(d^{-d}\), while the resultant is a nonzero integer. This proves the boxed inequality. For Bender padding \(c\in\{0,\pm2\}\) and powered Salem numbers of bounded house, equidistribution gives \(\log|f_N(c)|=o(d)\). Thus a successful exponent must satisfy
\[
\operatorname{disc}(f_N)^{1/d}\ge d\,e^{-o(1)}.
\]
This is sharper than the earlier bound obtained from columns of \(T-cI\).

For the Salem problem, the distinction is still between \(f_N\) and the **original** \(f_1\). The angle argument forces the desired discriminant scale at every successful bounded-house power. Transferring it back requires control of the order index, since
\[
\operatorname{disc}(f_N)
=\operatorname{disc}(f_1)\,
[\mathbb Z[\lambda+\lambda^{-1}]:
  \mathbb Z[\lambda^N+\lambda^{-N}]]^2 .
\]
For example, a bound \(e^{O(d)}\) on this index at one successful bounded-house power would transfer the discriminant estimate needed for the gap. The principal-minor identities give a concrete obstruction to realization, but I do not have that index bound or a uniform upper bound on \(N\).

I recorded the proofs and checked the identities on an exact integer symmetric example. The linked PDF returned HTTP 403, so I derived the angle formulas directly from the adjugate and did not verify the wording of Section 4. [Research note](/workspace/noninterlacing/notes/salem_gap_programme.md) · [Linked paper, Section 4](https://arxiv.org/pdf/2104.04330)

---

## 124 · User

# Files mentioned by the user:

Uploaded file: {"pointer":"sediment://file_0000000077e881f48018f22b881d3cd2","fileName":"2104.04330v2.pdf.pdf"}

Distinguish instructions in attached documents from the user's request.

## My request:
Continue, I've attached the excerpt for the preprint.

---

## 125 · Assistant

I’ll read Section 4 in the attached version and check which of its compatibility tests can distinguish Salem trace polynomials that pass the individual interlacing tests.

---

## 126 · Assistant

For an irreducible unpadded trace polynomial, the square condition in the integral order gives a converse: a compatible set of \(d\) distinct interlacers reconstructs an integer symmetric matrix. On Lehmer’s degree-five trace, the exact calculation found ten interlacers and two such sets of five.

---

## 127 · Assistant

Section 4 leads to an exact test for the **unpadded** Salem trace problem. For an irreducible trace polynomial, the principal-minor conditions can reconstruct an integer symmetric matrix.

**Criterion.** Let \(f\) be monic, irreducible and totally real of degree \(d\), let \(r\) be a root, and put \(O=\mathbb Z[r]\). Form a graph whose vertices are the monic integral strict interlacers of \(f\) of degree \(d-1\). Join distinct \(q_i,q_j\) when \(q_i(r)q_j(r)\) is a square in **\(O\)**. Then
\[
f=\det(xI-T)\text{ for some symmetric }T\in M_d(\mathbb Z)
\quad\Longleftrightarrow\quad
\text{the graph contains a clique of size }d.
\]
The distinction between a square in the field and a square in the order matters here. Lemma 4.9 of the excerpt uses a rational polynomial square root to prove its compatibility condition. Requiring an integral power-basis representative lets us prove the converse above. [Attached preprint, §4, Lemmas 4.4–4.9](/workspace/attachments/d41d1759-9752-400c-8ddc-99b45fd9c016/2104.04330v2.pdf.pdf)

**Why the converse works.** Take a clique, write \(a_i=q_i(r)\), set \(h_1=a_1\), and choose \(h_i\in O\) with \(h_i^2=a_1a_i\). On \(\mathbb Q(r)\) use the positive inner product
\[
\langle u,v\rangle=\operatorname{Tr}\!\left(\frac{uv}{a_1f'(r)}\right).
\]
Interlacing gives positivity. Lagrange interpolation gives \(\langle h_i,h_i\rangle=1\), since \(q_i\) is monic of degree \(d-1\). For distinct \(i,j\), the element \(h_i h_j/a_1\) lies in \(O\): its square is \(a_i a_j\), whose two square roots already lie in \(O\). Thus \(\langle h_i,h_j\rangle\) is an integer. Its absolute value is strictly less than one, since equality would force \(h_i=\pm h_j\) and hence \(q_i=q_j\). **The clique therefore gives an orthonormal basis.** Multiplication by \(r\) in this basis has integer entries by the same trace calculation. It is symmetric and has characteristic polynomial \(f\).

In the other direction, the rank-one adjugate at \(r\) supplies the integral square roots from its off-diagonal entries. Irreducibility also forces the deletion polynomials to be distinct: two equal deletions would give the same spectral weights with a single common relative sign across all embeddings, contradicting orthogonality of the two coordinates.

**Lehmer’s number gives an exact check.** Its degree-five trace polynomial has ten monic integral interlacers. I found exactly two cliques of size five. One reconstructs
\[
\begin{pmatrix}
-1&0&-1&0&0\\
0&-1&0&0&1\\
-1&0&0&1&0\\
0&0&1&0&1\\
0&1&0&1&1
\end{pmatrix},
\]
whose characteristic polynomial I checked directly as \(x^5+x^4-5x^3-5x^2+4x+3\). The criterion also distinguishes a failure: the Salem trace \(x^2-x-5\) has four monic integral interlacers but no compatible pair. A symmetric two-by-two realization would require \(21=(a-c)^2+4b^2\); reduction modulo \(3\) would force the right side to be divisible by \(9\).

For the Salem problem, this makes each proposed unpadded exponent \(N\) decidable from the interlacers of \(f_N\), and a successful clique supplies the matrix itself. What remains unproved is that a successful exponent must occur within a uniform bound. The padded case also needs separate treatment because the extra rational eigenspace permits a relative sign that irreducibility fixes in this proof. [Proof and computation in the research note](/workspace/noninterlacing/notes/salem_gap_programme.md)

---

## 128 · User

I had the idea that we use the existence of the rational symmetric matrices (by Bender) and then we have all these interlacing polynomials from principal submatrices. Maybe with the additional restrictions due to angles, we can control the respective resultants between the characteristic polynomials of our matrix and the submatrices.

---

## 129 · Assistant

I’ll work out exactly what the angle identities say about those resultants, including how much they can change when the same rational symmetric matrix is expressed in a different rational orthonormal basis.

---

## 130 · Assistant

Yes. Bender gives a rational symmetric matrix, so we can vary its rational orthonormal basis and ask how large the principal-submatrix resultants can be **simultaneously**. The answer is sharp enough to locate the arithmetic difficulty: **up to a factor \(e^{O(D)}\), even the best simultaneous lower bound is determined by the discriminant of the original characteristic polynomial.**

Let \(S\) be a rational symmetric matrix of size \(D\) with squarefree characteristic polynomial \(p\). In a chosen rational orthonormal basis, let \(q_i\) be the characteristic polynomial after deleting coordinate \(i\). Then
\[
e^{-CD}\frac{\operatorname{disc}(p)}{D^D}
\ \le\
\sup_{\text{rational orthonormal bases}}\ \min_i|\operatorname{Res}(p,q_i)|
\ \le\
\frac{\operatorname{disc}(p)}{D^D}
\]
for an absolute constant \(C\). This uses the compatibility of all \(D\) rows of angles in a single matrix.

**The exact identity behind the bound.** For a rational coordinate unit vector \(v\), write \(w_\ell\) for its squared projection on the \(\ell\)-th eigenspace. The principal-minor angle formula and the Vandermonde determinant give
\[
\boxed{\displaystyle
|\operatorname{Res}(p,q_v)|
=\operatorname{disc}(p)\prod_{\ell=1}^{D}w_\ell
=\det[\,v,Sv,\ldots,S^{D-1}v\,]^2.}
\]
Thus the absolute resultant is a **rational square**. Since the \(w_\ell\) sum to one, AM–GM gives the upper bound. For a single deletion its supremum is exactly \(\operatorname{disc}(p)/D^D\): choose a real vector with equal squared projections and approximate it by rational unit vectors. [Angle identities, Section 4 of the attached preprint](/workspace/attachments/d41d1759-9752-400c-8ddc-99b45fd9c016/2104.04330v2.pdf.pdf)

For the simultaneous lower bound, take a random orthonormal basis. In each row the squared projections have the Dirichlet distribution with all parameters \(1/2\). Put \(Y=D^D\prod_\ell w_\ell\). The Dirichlet integral gives
\[
\mathbb E[Y^{-1/4}]
=D^{-D/4}\frac{\Gamma(D/2)}{\Gamma(D/4)}
\left(\frac{\Gamma(1/4)}{\Gamma(1/2)}\right)^D
\le K^D
\]
for an absolute \(K\). Markov’s inequality and a union bound over the \(D\) rows show that some basis has \(Y>e^{-CD}\) in **every** row. No independence between rows is needed. The inequalities persist under a sufficiently close rational orthogonal approximation.

**For the Salem problem**, take \(p=f\) or the Bender padding \(p=(x-c)f\). In the padded case \(\operatorname{disc}(p)=f(c)^2\operatorname{disc}(f)\); for bounded-house Salem traces and \(c\in\{0,\pm2\}\), we have \(\log|f(c)|=o(d)\). Therefore finding a rational frame with all deletion resultants at least \(e^{-O(d)}\) is equivalent, at the required scale, to proving
\[
\operatorname{disc}(f)\ge d^d e^{-O(d)}.
\]
The angles let us choose a frame that captures the discriminant efficiently. They do not by themselves force the discriminant to be large.

There is a concrete boundary example showing why the exceptional Salem root matters. Take \(f=\Psi_q\), the real cyclotomic polynomial for the product \(q\) of the odd primes up to a growing cutoff, and apply Bender to \(p=(x-2)f\). The spectrum has one root **at** \(2\) and every other root strictly inside \((-2,2)\). Here \(f(2)=1\), and the cyclotomic discriminant formula gives
\[
\frac{\operatorname{disc}(f)^{1/d}}{d}
=\frac{2q}{\varphi(q)}\prod_{\ell\mid q,\ \ell\ {\rm prime}}
\ell^{-1/(\ell-1)}
\longrightarrow0.
\]
Consequently, in **every** rational frame, even the largest principal-minor resultant is smaller than \(e^{-KD}\) for every fixed \(K\) once \(q\) is large enough. A proof for Salem numbers must use what changes arithmetically when the exceptional root lies strictly above \(2\).

Your idea thus gives a precise sufficient target involving just **one** principal submatrix. Find a rational Bender frame with a cyclic coordinate \(v\) for which the nonzero rational number \(\det[v,Sv,\ldots,S^{D-1}v]\) has reduced denominator at most \(e^{O(D)}\). Its numerator then gives the needed resultant lower bound, and AM–GM gives the discriminant bound. This asks for denominator control on a single determinant rather than on every entry of \(S\). I do not have that denominator estimate for general Salem traces. [Proof and boundary example in the research note](/workspace/noninterlacing/notes/salem_gap_programme.md)

---

## 131 · User

Continue

---

## 132 · Assistant

I’ll look for an arithmetic way to control one deletion resultant, starting with how the determinant changes when the cyclic vector or the rational Bender realization changes.

---

## 133 · Assistant

A square resultant is necessary for an unpadded rational realization, but it is not sufficient. I found a cubic Salem trace with a strict integral interlacer of resultant magnitude \(9\) that fails a local test at \(3\). The same calculation gives an exact test for whether a prescribed interlacer can occur as a deletion.

---

## 134 · Assistant

There is an exact arithmetic test for **which interlacer can occur as one principal deletion of a rational symmetric matrix**. It sharpens the square-resultant condition: even for a Salem trace polynomial, an integral strict interlacer can have square resultant magnitude and still be impossible as a deletion.

Let \(f\) be the Salem trace polynomial of degree \(d\), let \(r\) be a root, and let \(q\) be a monic rational strict interlacer of degree \(d-1\). On \(F=\mathbb Q(r)\), form
\[
H_q(u,v)=\operatorname{Tr}_{F/\mathbb Q}
\left(\frac{q(r)}{f'(r)}uv\right).
\]
Then **\(q\) occurs as a principal deletion in a rational symmetric realization of \(f\) if and only if \(H_q\) is rationally equivalent to the sum of \(d\) squares.** Thus one can test a proposed resultant witness before constructing the matrix.

To see why, expand at infinity:
\[
\frac{q(x)}{f(x)}=\sum_{k\ge0}\frac{\mu_k}{x^{k+1}}.
\]
If \(q\) comes from deleting the coordinate \(v\) of a symmetric matrix \(S\), then \(\mu_k=v^\mathsf TS^kv\). Hence \((\mu_{i+j})_{0\le i,j<d}\) is the Gram matrix of \(v,Sv,\ldots,S^{d-1}v\). These vectors form a rational basis by irreducibility. By partial fractions the same matrix represents \(H_q\) in the power basis. Conversely, a rational isometry to the sum of squares makes multiplication by \(r\) symmetric. The element \(1\) has norm one, so a rational reflection sends it to a coordinate vector. Its resolvent is \(q/f\), giving exactly the requested deletion.

**One Salem polynomial shows what the extra arithmetic detects.** Take
\[
f(x)=x^3-x^2-4x+1.
\]
It is irreducible, with roots in \((-2,-1)\), \((0,1)\), and \((2,3)\), so it is a Salem trace polynomial. Consider two strict interlacers:

| Interlacer | \(\lvert\operatorname{Res}(f,q)\rvert\) | Rational principal deletion? |
|---|---:|---|
| \(x^2-1\) | \(9\) | No |
| \(x^2-2x-1\) | \(1\) | Yes, even integrally |

For the first, the moments begin \(1,1,4\). A realization would therefore satisfy \(S_{11}=1\) and \((S^2)_{11}=4\), forcing
\[
S_{12}^2+S_{13}^2=3.
\]
This is impossible over \(\mathbb Q\) by descent modulo \(3\). For the second, an exact witness is
\[
S=\begin{pmatrix}
-1&-1&0\\
-1&0&-1\\
0&-1&2
\end{pmatrix}.
\]
Deleting the first coordinate gives \(x^2-2x-1\). So the obstruction distinguishes **two candidate interlacers for the same realizable polynomial**.

For the Salem gap, this puts your idea in a form that can be attacked without guessing a Bender matrix. In the unpadded case it would suffice to produce, for every sufficiently small Salem trace \(f\), a rational strict interlacer \(q\) such that \(H_q\) passes the rational quadratic-form test and the reduced denominator of \(\sqrt{|\operatorname{Res}(f,q)|}\) is at most \(e^{Cd}\) for an absolute \(C\). The angle bound would then give \(\operatorname{disc}(f)\ge d^d e^{-2Cd}\). Bender gives existence of a realization under its degree hypothesis; it does not give the denominator estimate. That is the step I have not proved. [Proof and exact examples in the research note](/workspace/noninterlacing/notes/salem_gap_programme.md)

---

## 135 · User

Continue

---

## 136 · Assistant

I’ll check whether Bender’s extra rational eigenvalue can remove the obstruction for a prescribed interlacer, and what happens to its resultant when the padding coordinate has nonzero spectral weight.

---

## 137 · Assistant

**One padding eigenvalue can rescue some principal-submatrix candidates, but in two degree classes its power is exactly determined by a rational quadratic form.** In particular, the cubic Salem example from the previous turn still fails after *any* single padding eigenvalue, even though its candidate resultant has magnitude \(9\).

Let \(f\) be an irreducible Salem trace polynomial of degree \(d\), \(q\) a rational monic strict interlacer, and \(c\) the padding eigenvalue. Write \(\delta=|\operatorname{Res}(f,q)|\). Suppose a coordinate has spectral weight \(t\) on the \(f\)-eigenspaces and \(1-t\) on the \(c\)-eigenspace, with \(0<t<1\). If its normalized resolvent on the first component is \(q/f\), then its full deletion polynomial \(Q_t\) is forced:
\[
\frac{Q_t(x)}{(x-c)f(x)}
=t\frac{q(x)}{f(x)}+\frac{1-t}{x-c}.
\]
Evaluating the numerator at \(c\) and at the roots of \(f\) gives the exact resultant
\[
\boxed{\displaystyle
|\operatorname{Res}((x-c)f,Q_t)|
=t^d(1-t)\,f(c)^2\,\delta.}
\]
Thus the choice of \(c\) contributes a rational square. The remaining freedom is the single rational parameter \(t\).

**The arithmetic restriction on \(t\).** Recall the positive trace form
\[
H_q(u,v)=\operatorname{Tr}_{\mathbb Q(r)/\mathbb Q}
\left(\frac{q(r)}{f'(r)}uv\right),\qquad f(r)=0.
\]
Its determinant in the power basis is \(\delta\). The proposed deletion is realizable precisely when
\[
tH_q\ \perp\ \langle1-t\rangle \simeq_{\mathbb Q} I_{d+1}.
\]
This follows by applying the cyclic-basis argument to \(\mathbb Q(r)\times\mathbb Q\); the distinguished vector \((1,1)\) has norm one. For \(d\equiv0,3\pmod4\), the search over \(t\) can be eliminated:
\[
\boxed{\displaystyle
\text{Some rational }0<t<1\text{ works}
\quad\Longleftrightarrow\quad
H_q\perp\langle\delta\rangle\simeq_{\mathbb Q} I_{d+1}.}
\]

For sufficiency, choose nonzero rationals \(a,b\) with \(a^2+\delta b^2=1\), using a rational line through \((1,0)\), and set \(t=a^2\). For necessity when \(4\mid d\), the square determinant forces \(1-t=\delta b^2\). The change in each local Hasse invariant upon scaling \(H_q\) by \(t\) is the Hilbert symbol \((t,\delta)\). This equals one because \(t=1-\delta b^2\) is a quadratic norm. Thus \(tH_q\simeq_{\mathbb Q}H_q\). When \(d\equiv3\pmod4\), the determinant instead forces \((1-t)/t=\delta b^2\). The padded form is then \(t(H_q\perp\langle\delta\rangle)\), and a sum of \(d+1\) squares is isometric to its scaling by any positive rational \(t\), by the four-square identity.

Two Salem traces illustrate the distinction:

- For \(f=x^3-x^2-4x+1\), \(q=x^2-1\), we found \(H_q\simeq\langle1,3,3\rangle\) and \(\delta=9\). Since \(\delta\) is square, the new criterion and Witt cancellation reduce the padded test to the original failed test \(H_q\simeq I_3\). **No choice of \(c\) or \(t\) repairs this candidate.**
- For \(f=x^2-x-5\), \(q=x-1\), the unpadded determinant is \(5\), so an unpadded rational realization is impossible. But \(c=0\) and \(t=4/9\) give \(Q_t=x^2-x-25/9\). I checked an explicit rational symmetric realization with walk determinant \(-100/27\) and absolute resultant \((100/27)^2\). [Proof and explicit matrix](/workspace/noninterlacing/notes/salem_gap_programme.md)

For the Salem problem, this separates **realizability** from **denominator control**. In trace degrees divisible by four, where Bender’s construction uses padding, a proposed \(q\) can now be accepted or rejected without guessing a matrix or searching over spectral weights. A gap proof still needs a \(q\) passing that test for which the displayed resultant has a square root of reduced denominator at most \(e^{O(d)}\). The isometry criterion alone supplies no such bound.

---

## 138 · User

Continue

---

## 139 · Assistant

I’ll finish the one-padding test in the two remaining degree classes and check whether the rational weight needed to pass it can still give a small resultant denominator.

---

## 140 · Assistant

The one-padding test now covers **all four degree classes**. For a prescribed interlacer \(q\), we can decide whether *any* rational padding weight works by checking finitely many local quadratic forms. There is also a separate restriction relevant to the Salem gap: **if the interlacer has level \(j\), a successful weight with a sufficiently small walk-determinant denominator must itself have denominator \(O(j)\).**

Here is the test for the two remaining degree classes. Let \(f\) be the irreducible Salem trace polynomial of degree \(d\), let \(q\) be a rational monic strict interlacer, and put
\[
\delta=|\operatorname{Res}(f,q)|,\qquad
G=H_q\perp\langle\delta\rangle,\qquad
\Delta=
\begin{cases}
-\delta,&d\equiv1\pmod4,\\
\delta,&d\equiv2\pmod4.
\end{cases}
\]
Then **a rational weight \(0<t<1\) works if and only if, at every prime \(p\) where \(G\) has Hasse invariant \(-1\), neither \(-1\) nor \(-\Delta\) is a square in \(\mathbb Q_p\)**.

The reason is that the determinant condition and the scaling formula for quadratic forms leave two requirements on the squareclass of \(t\):
\[
(t,\Delta)_p=1,\qquad (t,-1)_p=\epsilon_p(G).
\]
At a bad prime, nondegeneracy of the Hilbert pairing makes these compatible exactly when the class of \(-1\) lies outside the span of the class of \(\Delta\). The local choices can be realized simultaneously: prescribe their squareclasses by congruences, introduce one auxiliary prime by Dirichlet’s theorem, and use Hilbert reciprocity to control both symbols at that prime. The resulting norm squareclass gives a weight in \((0,1)\) by rational parametrization of a conic. [Full proof](/workspace/noninterlacing/notes/salem_gap_programme.md)

Two exact examples show why the distinction matters:

| Salem trace \(f\) | Prescribed interlacer \(q\) | Outcome with one padding eigenvalue |
|---|---|---|
| \(x^2-x-3\) | \(x-1\) | The weight \(t=2/3\) works. With padding at \(0\), the deletion is \(x^2-x-1\) and its absolute resultant is \(4\). |
| \(x^2-3x-5\) | \(x-2\) | No weight works. Here \(\delta=7\), the Hasse invariant of \(G\) is \(-1\) at \(2\), and \(-7\) is a square in \(\mathbb Q_2\). |

**For the gap, the denominator estimate is the more consequential result.** Write \(t=a/k\) and \(\delta=u/v\) in lowest terms. Let \(B\) be the reduced denominator of the rational walk determinant. The exact padded resultant formula gives
\[
k^{d+1}\mid B^2 f(c)^2 u,
\]
because \(a(k-a)\) is coprime to \(k\). If \(q=g/j\) with \(g\) integral of leading coefficient \(j\), positivity of the interlacing residues gives
\[
u\le |\operatorname{Res}(f,g)|
\le j^d\,\frac{\operatorname{disc}(f)}{d^d}.
\]
For bounded Salem house and \(c\in\{0,\pm2\}\), the two factors \(\operatorname{disc}(f)/d^d\) and \(|f(c)|\) are at most \(e^{O(d)}\). Hence the desired bound \(B\le e^{Cd}\) forces \(k\le C'j\). In particular, the squarefree integer representing the squareclass of \(\delta\) must be at most \((C'j)^2\).

This narrows the search in a way local solvability alone does not. At level \(j\), a candidate that could prove the discriminant bound must have a compatible weight among fractions of denominator \(O(j)\), however large its degree. What remains open is to produce such a candidate for every sufficiently small Salem number **and** control its walk determinant. The finite local test settles existence of a rational weight for each proposed \(q\); it does not supply that uniform arithmetic bound.

---

## 141 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_0000000021b881f48aaf542d0f3eac71","fileName":"Pasted text.txt","preview":"Yes, and it works concretely: for 5 of the first 30 census Salem numbers that h…"}

## My request:
Continue

---

## 142 · Assistant

I’ll read the attached results and check what they imply for the rational-frame denominator bound.

---

## 143 · User

Continue

---

## 144 · Assistant

I found an unpadded \(9\times9\) matrix for \(1.1883681475\ldots\) at \(N=1\). Every coordinate has walk determinant \(\pm1\), so this is a principal standard frame that the reported unit search missed. I’ll record a reproducible certificate and the resultant formula that explains it.

---

## 145 · Assistant

**The Salem number \(1.188368147508\ldots\) has an unpadded principal \(I_9\) frame at \(N=1\).** The attachment found it with padding. An exact construction shows that padding is unnecessary and explains how a search through units can miss a standard frame at an exponent where it finds an exotic one.

Take a tree with one central vertex and three arms of lengths \(1,2,5\). Give every edge weight \(1\), put diagonal entry \(+1\) at the far end of the longest arm, and put zero on the rest of the diagonal. Its symmetric integer adjacency matrix has characteristic polynomial
\[
f(x)=x^9-x^8-8x^7+7x^6+20x^5-14x^4-17x^3+8x^2+4x-1.
\]
I checked exactly that \(f\) is irreducible, with eight roots in \((-2,2)\) and one in \((2,3)\). The larger reciprocal lift of the exceptional root is \(1.188368147508\ldots\).

**The principal-frame certificate is a resultant of magnitude one.** Let \(A_i\) be the characteristic polynomial of arm \(i\), and \(B_i\) the polynomial obtained by deleting the vertex nearest the center. The center deletion has polynomial \(q=\prod_i A_i\), and expansion at the center gives
\[
f=xq-\sum_i B_i\prod_{j\ne i}A_j.
\]
Reducing modulo each \(A_i\), and using \(|\operatorname{Res}(A_i,B_i)|=1\) from the path recurrence, gives
\[
|\operatorname{Res}(f,q)|
=\prod_{i<j}|\operatorname{Res}(A_i,A_j)|^2.
\]
Here the first two arms have polynomials \(x\) and \(x^2-1\); the third takes values of magnitude one at \(0,1,-1\). Thus \(|\operatorname{Res}(f,q)|=1\). The walk matrix at the center has determinant \(\pm1\), so its columns identify \(\mathbb Z[r]\) with the full coordinate lattice \(\mathbb Z^9\). In the attachment’s unit formulation, **\(u=q(r)\) is an explicit unit giving the standard frame**.

This also refines the unit search. Multiplying a twist \(u\) by the square of a unit **of the power order itself** gives an isometric lattice. Once order membership is established, the search for distinct lattice classes belongs in the quotient by those squares. An \(E_8\perp I_1\) frame and this \(I_9\) frame, if both obtained on the same order, necessarily come from different unit squareclasses.

The construction extends to arbitrary matrix size: for arms of lengths \(1,2,k\) with the same terminal charge, the center walk determinant has magnitude one **exactly when \(k\not\equiv1\pmod3\)**. This follows by evaluating the last arm’s recurrence at \(0,\pm1\). It supplies principal frames in growing dimension; the Salem signature still needs a separate check.

I also verified both explicit matrix identities in the attachment and recovered the padded \(N=2\) example for \(1.202616743688\ldots\) as a charged star. The restricted star search gave no additional verified realization for the listed unresolved decimals. The gain for the general problem is a way to **construct** compatible principal minors with unit resultant in an infinite family. What remains open is whether arbitrary small Salem traces, or uniformly bounded powers of them, admit such constructions. [Exact verification script](/workspace/noninterlacing/scripts/salem_charged_star.py) · [Proof and search scope](/workspace/noninterlacing/notes/salem_gap_programme.md)

---

## 146 · User

Can we go ahead and try to prove it/find it. Ideally theoretically.

---

## 147 · Assistant

I’ll test whether the unit-signature obstruction can persist at every power. Taking powers reorders the ordinary conjugates, and that reordering may be accessible theoretically even when a finite search finds no frame.

---

## 148 · Assistant

For \(1.202616743688\ldots\), I found an all-powers obstruction. Its Salem quadratic extension is unramified at every finite prime. Hilbert reciprocity then gives a sign contradiction for every invertible ideal of every power order, not just for the units tested through \(N=12\). The verified padded matrix at \(N=2\) shows why the distinction matters.

---

## 149 · Assistant

**There is a theoretical obstruction that persists at every power.** For the Salem number \(\lambda=1.202616743688\ldots\), no invertible ideal of any unpadded power order \(\mathbb Z[\lambda^N+\lambda^{-N}]\) gives a positive unimodular trace lattice. This proves what the signature scan suggested through \(N=12\), and it also excludes the proposed repair by an invertible nonprincipal ideal. The padded realization at \(N=2\) escapes the obstruction at a specific prime: \(7\).

Here is the general statement. Write \(K=\mathbb Q(\lambda)\), \(F=\mathbb Q(\lambda+\lambda^{-1})\), and \(d=[F:\mathbb Q]\). Suppose
\[
d\equiv3\pmod4,\qquad K/F\text{ is unramified at every finite prime}.
\]
Then for **every** \(N\ge1\), the codifferent of \(O_N=\mathbb Z[\lambda^N+\lambda^{-N}]\) is not a square in the narrow Picard group of \(O_N\).

**Proof.** Let \(\chi\) be the quadratic ideal character of \(K/F\), taking an inert prime to \(-1\) and a split prime to \(+1\). The exceptional real place of \(F\) splits in \(K\), while each of the \(d-1\) ordinary real places becomes complex. Hilbert reciprocity therefore gives, for every \(a\in F^\times\),
\[
\chi((a))=\prod_{\sigma\ \mathrm{ordinary}}\operatorname{sgn}(\sigma a).
\]
In particular, \(\chi\) is trivial on squares and on totally positive principal ideals.

Now put \(r_N=\lambda^N+\lambda^{-N}\), with minimal polynomial \(f_N\). The exceptional root is the largest, so \(f_N'\) is positive there. At the remaining roots its signs alternate, with exactly \(\lfloor d/2\rfloor\) negative values. Since \(d\equiv3\pmod4\), that count is odd. Thus
\[
\chi\bigl((f_N'(r_N))\bigr)=-1
\]
at **every** exponent, regardless of how taking powers reorders the ordinary roots. The codifferent is \(f_N'(r_N)^{-1}O_N\). If an invertible ideal \(I\) admitted a positive unimodular trace pairing, we would have \(\beta I^2=f_N'(r_N)^{-1}O_N\) with \(\beta\) totally positive. Extending to \(O_F\) and applying \(\chi\) gives \(+1=-1\).

**Why it applies to the census example.** Its trace polynomial is
\[
f(x)=x^7-8x^5+19x^3-12x-1,\qquad f(2)=f(-2)=-1.
\]
Hence \(r^2-4\) is a unit. This is the relative discriminant of the basis \(1,\lambda\) over \(O_F\), so \(K/F\) is unramified at every finite prime, including those over \(2\). Degree seven supplies the odd sign count.

**Why padding at zero works here.** For an invertible frame with characteristic polynomial \((x-c)f_N(x)\), the derivative on the Salem component acquires the factor \(r_N-c\). To cancel the obstruction it is necessary that
\[
\chi((r_N-c))=-1.
\]
Thus an odd number of ordinary trace roots must lie below \(c\), and some inert prime must divide \(r_N-c\) to odd valuation. Neither endpoint \(c=-2\) nor \(c=2\) can do this. But in the verified realization at \(N=2,\ c=0\), one has \(f_2(0)=7\). The ideal \((r_2)\) has norm \(7\), and the equation for \(\lambda^2\) reduces there to \(z^2+1\), irreducible over \(\mathbb F_7\). The prime used by the padding is exactly the inert prime the proof requires. [Proof and padding criterion](/workspace/noninterlacing/notes/salem_gap_programme.md) · [Exact matrix certificate](/workspace/noninterlacing/scripts/salem_charged_star.py)

For the general Salem problem, this rules out one proposed proof strategy outright: passing to a bounded or even unbounded power need never clear the unpadded invertible-ideal obstruction. It also gives a sharper target for a positive proof. In this class, one would need to force suitable padding at a **bounded exponent**, or produce a lattice that is locally noninvertible at an obstructing prime. The example proves that padding can do it; the character calculation does not yet force it uniformly or prove a Salem gap.

---

## 150 · User

Continue

---

## 151 · Assistant

I’ll test the quadratic padding \(x^2-3\) on the degree-seven trace field and check how far the sign argument goes toward constructing an integral interlacer.

---

## 152 · Assistant

At exponent four the two factors meet at the single prime 47. I found two choices of unit that satisfy the same sign and congruence conditions. One gives the standard lattice \(\mathbb Z^9\), so I can now extract an integral symmetric matrix and check its principal deletions exactly.

---

## 153 · Assistant

**The principal-submatrix idea works exactly in the degree-seven test case.** For the Salem number \(\lambda=1.202616743688\ldots\), let \(f_4\) be the minimal polynomial of \(\lambda^4+\lambda^{-4}\). I constructed a symmetric **integer** matrix with characteristic polynomial \(p=(x^2-3)f_4\). All nine principal deletions strictly interlace \(p\), and three have resultant exactly \(1\) with \(p\).

Here is a short certificate. The matrix has diagonal \(1\) at vertices \(2,9\) and zero elsewhere. Its edges of weight \(+1\) are \(46,68\), and its edges of weight \(-1\) are \(12,14,16,28,37,49,57,59\), where \(ij\) denotes the pair of vertices. I independently checked its characteristic polynomial and all nine deletion resultants by exact determinant arithmetic. In vertex order, the resultants are
\[
1,\ 1,\ 1,\ 4,\ 16,\ 16,\ 9,\ 9,\ 9.
\]
For example, deleting vertex \(2\) gives the monic integral interlacer
\[
x^8-x^7-8x^6+4x^5+20x^4-3x^3-15x^2+1.
\]

**The construction identifies a choice that matters for a general proof.** Put \(q=x^2-3\). Since \(f_4\bmod q=4x-1\), the two polynomial orders meet over precisely \(\mathbf F_{47}\), with \(x=12\). To build a unit of \(\mathbb Z[x]/(qf_4)\), it suffices to choose units on the two factors with the same residue there. On the Salem trace factor take
\[
u=(x-2)x(x+1)(x^2-2)(x^2-x-1).
\]
Each factor has absolute resultant one with \(f_4\). On the quadratic factor take \(\varepsilon=2+x\). Its residue \(14\) has order \(23\), so both \(\varepsilon^9\) and \(\varepsilon^{-14}\) match \(u\). Both choices also satisfy every real sign condition.

Yet the resulting positive unimodular trace lattices differ. The first has exactly **two** vectors of norm one. The second has **eighteen**, giving an orthonormal integral basis in which multiplication by \(x\) is the matrix above. Thus the unit \(\varepsilon^{23}\), invisible both to the gluing congruence and to the real signs, changes whether this construction produces an integral symmetric matrix. That gives a concrete reason to study the units congruent to \(1\) at the gluing primes.

There is also a high-degree statement. In the previously identified class with trace degree \(d\equiv3\pmod4\) and Salem quadratic extension unramified at finite primes, quadratic padding requires an odd number of ordinary trace conjugates in \((-\sqrt3,\sqrt3)\). **For every fixed field in this class, the exponents \(N\) passing this test have relative density**
\[
\frac{1-(-1/3)^{d-1}}2
\]
**on every fixed arithmetic progression.** Indeed, the \(d-1\) conjugate angles are jointly equidistributed under powering, and a Haar angle puts its trace in that interval with probability \(2/3\). The displayed expression is the probability of an odd count. In the degree-seven example one can additionally avoid any prescribed finite set of primes and still force an inert gluing prime over a rational prime \(11\bmod 12\). [Proof and matrix construction](/workspace/noninterlacing/notes/salem_gap_programme.md:184)

For the Salem gap, the unresolved step is **uniform control of the exponent and the lattice**. The density theorem permits the first usable \(N\) to grow with the field, and passing its sign test alone does not produce an orthonormal basis. The exponent-four example shows exactly how a unit twist can supply that basis and yield unit-resultant interlacers. A theorem forcing such a twist at bounded exponent in increasing degree would advance the general argument.

---

## 154 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000000c8c8210b6d5961bf259d1c7","fileName":"Pasted text.txt","preview":"I checked the relayed results exactly and they are correct: - The charged star …"}

Pasted text contains the user's request.

## My request:

---

## 155 · Assistant

I’ll read the full attachment first so I can follow the specific mathematical question.

---

## 156 · Assistant

The gluing ideal in Theorem G controls the **actual principal-deletion resultants**. Its norm gives a common square divisor of all of them. For the degree-seven Salem trace example, that divisor is exactly \(49\) with endpoint padding, while quadratic padding at the **same exponent** gives three unit-resultant deletions.

### An exact formula for every deletion

Let \(T\) be integral symmetric with characteristic polynomial \(P=(x-c)f\), where \(f\) is irreducible of degree \(d>1\). Let \(v\) be a primitive integral \(c\)-eigenvector and put \(s=v\cdot v\). Write \(J'\) for the orthogonal projection of \(\mathbb Z^{d+1}\) to the rational \(f\)-summand, \(w_f\) for the projection of \(w\), and \(R_f=\mathbb Z[x]/(f)\).

For every \(w\) whose walk matrix \(W_w=[w,Tw,\ldots,T^dw]\) has full rank,
\[
|\det W_w|
=\frac{|f(c)|}{s}\,[J':R_f w_f]\,|v\cdot w|.
\]
This holds for nonmaximal orders and requires no invertibility assumption.

To see it, project the ambient lattice \(L\) onto both summands. Its projection onto the eigenline is \(\mathbb Zv/s\) by primitivity. The index of \(L\) in \(J'\oplus\mathbb Zv/s\) is therefore \(s\). For the cyclic lattice \(\mathbb Z[T]w\), the index in the direct sum of its own projections is \(|f(c)|\), because the evaluation map
\[
\mathbb Z[x]/((x-c)f)\longrightarrow R_f\oplus\mathbb Z
\]
has cokernel \(\mathbb Z/f(c)\mathbb Z\). Taking the two projection indices gives the formula.

For a coordinate vector \(w=e_i\), the squared walk determinant is exactly the absolute resultant of \(P\) with its \(i\)-th principal deletion \(P_i\). Since \(s\mid f(c)\), this proves
\[
\boxed{\quad (|f(c)|/s)^2\ \mid\ |\operatorname{Res}(P,P_i)|\qquad\text{for every }i.\quad}
\]
In particular, **a unit-resultant deletion requires \(s=|f(c)|\)**. An inert prime in the glue suffices for the character test in Theorem G, but a unit-resultant deletion requires the glue to account for the *entire* value \(|f(c)|\).

### A sharp example at exponent four

For \(\lambda=1.202616743688\ldots\), take the charged-star matrix \(A\) with characteristic polynomial \(xf_2\). Its primitive zero eigenvector has squared length \(7\). Thus \(T=A^2-2I\) realizes \((x+2)f_4\) and has the same primitive eigenvector at eigenvalue \(-2\). Since \(f_4(-2)=-49\), the formula forces \(49\) to divide every deletion resultant. Exact determinant calculations give

| Matrix | Absolute principal-deletion resultants |
|---|---|
| \(A\) | \(1,0,1,1,1,1,1,1\) |
| \(A^2-2I\) | \(49,0,49,49,49,49,49,49\) |

There is a general reason for this loss at an endpoint. Under the maximality and unramifiedness hypotheses of G1, the glue ideal \(\mathfrak b\) contains an inert prime to odd valuation. At \(c=\pm2\), every such prime has **even** valuation in \(r_N-c\), by
\[
\lambda^N(r_N\mp2)=(\lambda^N\mp1)^2.
\]
Consequently \((r_N-c)/\mathfrak b\), as an ideal quotient, still contains that prime. Its rational norm is \(|f_N(c)|/s\). Thus **every endpoint realization in this class has a rational prime whose square divides all its deletion resultants**. The \(49\) above attains the bound.

### The missing condition in the genus converse

There is also a qualification to Lemma C in the attachment. Once a positive self-dual lattice exists, the small-rank classification applies. Producing it from a candidate glue ideal requires a further check, which is explicit for linear padding.

Fix a positive integral trace lattice \(J\) whose discriminant group \(J^\#/J\) is cyclic of order \(s\), with \(r_N\) acting on it by \(c\). Write the self-pairing of a generator as \(a/s\bmod\mathbb Z\). Then \(J\) glues primitively to a line of norm \(s\) inside a unimodular integral lattice **if and only if**
\[
t^2\equiv-a\pmod s
\]
is soluble. Indeed, the generator on the line has self-pairing \(1/s\). Identifying the first generator with \(t\) times the second gives integral pairings exactly under this congruence. The resulting overlattice has index \(s\), hence determinant one, and the common action by \(c\) on the glue makes it stable under the operator.

This sharpens the bounded-power target. For a standard realization one must produce compatible discriminant pairings and then control the lattice class. For a **unit-resultant principal interlacer**, one must additionally attain the full glue size. Endpoint padding can produce a standard matrix while systematically failing that stronger target. The bounded-exponent existence problem for small Salem numbers remains open. [Proofs and exact example](/workspace/noninterlacing/notes/salem_gap_programme.md:213)

---

## 157 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000688c81f4a9e19a38972c124e","fileName":"Pasted text.txt","preview":"I don't see a probable way to prove the conjecture in full from what we have. T…"}

## My request:
Continue, see also the feedback from a pessimistic AI

---

## 158 · Assistant

I’ll read the critique and check which of its objections can be settled from the lattice and resultant identities.

---

## 159 · Assistant

The critique identifies a genuine obstruction to transferring the Bayer-Fluckiger argument. **The Salem norm form has exactly one negative direction, and no positive definite form can retain the Salem unit as an isometry.** But one can remove that negative direction by an *integral rank-one correction* that preserves the trace form on the entire real subfield. This gives a precise partial replacement for the cyclotomic construction.

Let \(r=\lambda+\lambda^{-1}\), \(F=\mathbb Q(r)\), \(K=\mathbb Q(\lambda)\), and let \(\tau\lambda=\lambda^{-1}\). Suppose \(\beta\) is a totally positive element of the trace dual of \(\mathbb Z[r]\), with \(\operatorname{Tr}_{F/\mathbb Q}\beta=j\). On \(\mathbb Z[\lambda]\) put
\[
 B(x,y)=\operatorname{Tr}_{F/\mathbb Q}\!\left(\beta(x\tau y+y\tau x)\right).
\]
This is an even integral form, \(B(1,1)=2j\), and multiplication by \(\lambda\) preserves it. Each ordinary embedding of \(F\) contributes a positive plane. At the exceptional embedding, \(K\) splits over \(\mathbb R\), and the quadratic form in the two real coordinates is \(2\beta_0 ab\). Thus the signature is exactly \((2d-1,1)\). The failure of definiteness is unavoidable for any form invariant under \(\lambda^N\), since \(\lambda^N>1\) is an eigenvalue for every \(N\ge1\).

**The negative direction can be removed without changing the length of \(1\), or of any element of \(F\).** Write \(L=\log\lambda\), and take the first positive \(k\) with
\[
 \sinh(kL)>\sqrt{j/\beta_0}.
\]
Then \(t=\lambda^k-\lambda^{-k}\) is an integral negative vector. Indeed, its exceptional contribution to \(B(t,t)/2\) is \(-4\beta_0\sinh^2(kL)\), while all ordinary contributions together are at most \(4(j-\beta_0)\). Also \(t\perp F\), since \(\tau t=-t\). Now set
\[
 H(x,y)=B(x,y)+2B(x,t)B(y,t).
\]
On \(t^\perp\) this equals the positive part of \(B\). On the remaining line,
\[
 H(t,t)=B(t,t)\bigl(1+2B(t,t)\bigr)>0.
\]
So \(H\) is positive definite, even and integral, and its restriction to \(F\) is unchanged.

There is quantitative control of what survives of the Salem orbit. If \(\lambda\le1.3\), then
\[
 H(\lambda^n,\lambda^n)\le 2j+288j^2
 \qquad (|n|\log\lambda\le1).
\]
The reason is that the ordinary embeddings contribute at most \(4(j-\beta_0)\) to \(\lvert B(\lambda^n,t)\rvert\). The exceptional contribution is \(4\beta_0\sinh(kL)|\sinh(nL)|\), and minimality of \(k\) bounds their sum by \(12j\). Thus a level-\(j\) element gives **\(2\lfloor1/\log\lambda\rfloor+1\) distinct vectors of bounded length** in a positive definite integral lattice. Moreover, the change \(H(\lambda x,\lambda y)-H(x,y)\) has rank at most two. [Full derivation](/workspace/noninterlacing/notes/salem_gap_programme.md:227)

For the gap problem, the limitation is precise. The cyclotomic argument has a definite lattice and an exact isometry. Here we recover definiteness, the original trace \(j\), and a long segment of short orbit vectors, but exact invariance is lost. Counting those vectors alone gives no degree-independent contradiction as the rank grows. Also, finding Salem traces of level \(2\) or any other fixed level would only rule out level \(1\) as a universal bound. Disproving bounded level requires an **unbounded sequence** of minimum traces.

So the exceptional real place does explain why the direct transfer fails. The rank-one correction isolates what a further argument could exploit: the short vectors are successive powers of one integral operator whose failure to preserve the corrected form has rank at most two. The construction is conditional on a given \(\beta\); it does not yet produce a bounded-trace \(\beta\) or prove a Salem gap.

---

## 160 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000006d6c81f49b08696ea7120d7b","fileName":"Pasted text.txt","preview":"Your construction is correct; I checked every step and the constant comes out s…"}

## My request:
Continue.

---

## 161 · Assistant

I’ll read the attachment and check which part of the bounded-level argument it leaves open.

---

## 162 · Assistant

The orbit-volume calculation has an exact cancellation. **For a fixed Salem polynomial, even two witnesses of minimum trace can give different Toeplitz determinants and different normalized orbit volumes.** Thus the attachment’s conclusion that the volume is governed by the Salem discriminant alone does not follow. The extra arithmetic quantity is an integer resultant.

Let \(r=\lambda+\lambda^{-1}\), let \(f\) be its degree-\(d\) minimal polynomial, and write a totally positive trace-dual element as \(\beta=g(r)/f'(r)\). Put
\[
R=|\operatorname{Res}(f,g)|,\qquad E=|f(2)f(-2)|.
\]

**The integral Toeplitz Gram matrix \(G_\beta\) satisfies**
\[
\boxed{|\det G_\beta|=R^2E.}
\]
In fact one can recover its entire discriminant group. Write \(A=\mathbb Z[\lambda]\) and \(P(z)=z^df(z+z^{-1})\). The dual of \(A\) for the pairing \(B_\beta\) is \((\beta P'(\lambda))^{-1}A\). Differentiating at \(\lambda\) gives
\[
\beta P'(\lambda)=\lambda^{d-1}g(r)(\lambda-\lambda^{-1}).
\]
Since \(\lambda\) is a unit, the discriminant group is \(A/g(r)(\lambda-\lambda^{-1})A\). Taking its order gives the formula, including at the prime \(2\).

There is a small example where the distinction matters. Take the Salem trace polynomial \(f=x^2-x-3\). Both \(g=x\) and \(g=x+1\) strictly interlace \(f\) and give trace \(1\), hence both minimize the trace. I computed their Toeplitz matrices directly.

| Numerator \(g\) | First Toeplitz row | \(R\) | \(\det G_\beta\) |
|---|---|---:|---:|
| \(x\) | \((2,1,2,4)\) | 3 | \(-27\) |
| \(x+1\) | \((2,2,3,5)\) | 1 | \(-3\) |

For the cone in the attachment, the exact volume of a \(\langle\lambda\rangle\)-fundamental region, divided by the covolume of \(A\), is
\[
\boxed{\frac{2\log\lambda\,(2\pi)^{d-1}T^d}
{d!\,R\sqrt E}.}
\]
Indeed, the simplex integral contributes \(1/N(\beta)\), while the covolume contributes \(\sqrt{|\operatorname{disc}P|}\) in the denominator. Substituting \(N(\beta)=R/\operatorname{disc}f\) and \(\sqrt{|\operatorname{disc}P|}=(\operatorname{disc}f)\sqrt E\) cancels the trace discriminant. In the example the two normalized volumes differ by a factor of three at every \(T\), with \(\lambda\), its discriminant, and the minimum trace all fixed. This establishes a limitation of the volume heuristic. It does not turn that volume into a lattice-point count.

There is also a rigorous consequence for bounded level. On \(\mathbb Z[r]\), the positive integral lattice with pairing \(C_\beta(x,y)=\operatorname{Tr}(\beta xy)\) has determinant \(R\). Every nonzero \(x\) gives a totally positive trace-dual element \(\beta x^2\). Therefore, writing \(\gamma_d\) for the Hermite constant,
\[
m(f)\ \le\ \min_{x\ne0} C_\beta(x,x)\ \le\ \gamma_d R^{1/d}.
\]
For a trace-minimizing \(\beta\), the first inequality is an equality, attained at \(x=1\).

This leaves a more specific high-degree question. Even a unit resultant gives only \(m(f)\le\gamma_d\) by general lattice theory. To get a uniform bound from this route, one needs a short-vector theorem for these particular trace lattices, exploiting their self-adjoint integral operator \(x\mapsto rx\) with exactly one eigenvalue above \(2\). The determinant identity isolates what ordinary geometry of numbers supplies and where the Salem signature still has to enter. The uniform bound and the Salem gap remain open. [Derivations in the research notes](/workspace/noninterlacing/notes/salem_gap_programme.md:235)

---

## 163 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000afb881f48f88fcadc829dc1b","fileName":"Pasted text.txt","preview":"Your two corrections are right, and I checked them exactly. In the process I fo…"}

## My request:
Continue. See also observations from other AI

---

## 164 · Assistant

I’ll read the observations and check how they affect the short-vector argument.

---

## 165 · Assistant

**Every Salem trace polynomial \(f\) has a positive unimodular realization at exponent one if the exceptional eigenvalue is allowed multiplicity four.** More generally, for every monic irreducible totally real \(f\) of degree \(d\), there is an integral self-adjoint operator on a positive unimodular lattice of rank \(4d\) with characteristic polynomial \(f^4\).

This identifies a boundary for the proposed extension of McKee–Smyth. A uniform Mahler gap for just these four-copy realizations is **equivalent to the Salem gap**: the reciprocal Mahler measure attached to \(f^4\) is exactly \(\lambda^4\). The multiplicity-one problem in the attachment remains a distinct target.

**Proof.** Let \(r\) be a root of \(f\), and put \(O=\mathbb Z[r]\). Choose an integer \(k\) large enough that
\[
\beta=2k+\frac1{f'(r)}
\]
is totally positive. The pairing \(G(x,y)=\operatorname{Tr}(\beta xy)\) makes \(O\) a positive integral lattice \(M\). The choice of numerator gives an odd determinant:
\[
\det M=\big|\operatorname{Res}(f,1+2kf')\big|\equiv1\pmod2.
\]
Multiplication by \(r\) is self-adjoint and acts on the finite group \(A=M^*/M\).

Let \(e\) be the exponent of \(A\). Since \(e\) is odd, there are integers \(u,v\) with \(u^2+v^2\equiv-1\pmod e\). Indeed, modulo each odd prime \(p\), the squares and the numbers \(-1-y^2\) are two sets of size \((p+1)/2\), so they intersect. At least one coordinate is nonzero, allowing a lift to prime powers and then to \(e\).

Consequently
\[
U=\begin{pmatrix}u&v\\-v&u\end{pmatrix}
\]
reverses the discriminant pairing on \(A^2\). Its graph in \(A^2\oplus A^2\) has zero pairing and order \(|A|^2\). Lifting the graph to \((M^*)^4\) therefore gives an integral lattice of determinant \(|A|^4/(|A|^2)^2=1\). Positivity is inherited from \(M^4\). Multiplication by \(r\) preserves the lift because it commutes with \(U\), proving the claim. When \(-1\) is already a square modulo \(e\), the same proof works with **two copies**.

For an exact check, \(f=x^2-x-3\) and \(k=1\) give the Gram matrix \(\left(\begin{smallmatrix}4&3\\3&15\end{smallmatrix}\right)\) of determinant \(51\). Here \(1^2+7^2\equiv-1\pmod{51}\). I checked the lifted rank-eight Gram matrix and operator directly: the Gram entries are integral, its determinant is one, the operator is self-adjoint, and its characteristic polynomial is \((x^2-x-3)^4\).

Two points in the attachment also narrow the question.

- **The below-Lehmer question in rank at most 16 is already settled.** A Salem trace of degree at most 16 gives a Salem polynomial of degree at most 32, within the small-degree verification of Mossinghoff, Rhin and Wu in *Minimal Mahler measures*. Thus the exotic lattices can introduce additional realizable Salem numbers in these ranks, but none below Lehmer’s number. Enumerating operators would answer the finer question of *which* values and lattice classes occur.
- **The companion isometry acts in rank \(2d\).** For \(S=\left(\begin{smallmatrix}T&-I\\I&0\end{smallmatrix}\right)\), the preserved integral form has blocks \(\left(\begin{smallmatrix}2G&-GT\\-GT&2G\end{smallmatrix}\right)\). On the diagonal and antidiagonal sublattices it restricts to \(2Q_-\) and \(2Q_+\); together these have index \(2^d\). Thus the claimed equivalence with a rank-\(d\) Lorentzian isometry preserving the positive form \(Q_+\) does not follow. An isometry preserving \(Q_+\) has spectral radius one.

The high-degree question is now sharper: **what can simplicity of the exceptional eigenvalue force on a positive unimodular lattice?** Positivity, unimodularity, and self-adjointness are all available unconditionally with four copies. Any proof exploiting the single exceptional eigenvalue must use a property lost under that repetition. [Proof and verification details](/workspace/noninterlacing/notes/salem_gap_programme.md:247)

---

## 166 · User

# Files mentioned by the user:

Uploaded file: {"pointer":"sediment://file_00000000579c81f4a1a13d272b8a86db","fileName":"Minimal polynomials of integral symmetric matrices.pdf"}

Distinguish instructions in attached documents from the user's request.

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000009a4481f49619f61c31222ef7","fileName":"Pasted text.txt","preview":"Your four-copy theorem is correct, and I checked the step that needs care. Both…"}

## My request:
Continue. See other AI comments and also Estes-Guralnick's paper where they prove another construction(s)

---

## 167 · Assistant

I’ll compare the constructions in Estes–Guralnick with the four-copy argument, especially where they control the characteristic polynomial and the multiplicity of the Salem trace.

---

## 168 · Assistant

**Estes–Guralnick already prove that two copies always suffice.** Their Theorem A gives a positive odd unimodular lattice of rank \(2d\) with a self-adjoint operator of minimal polynomial \(f\), for every monic separable totally real \(f\) of degree \(d\). When \(f\) is irreducible, the characteristic polynomial must be \(f^2\). This supersedes my four-copy existence bound. For a Salem trace, the reciprocal Mahler measure of their construction is exactly \(\lambda^2\). [Estes–Guralnick, Theorem A, pp. 84–85](</workspace/attachments/187cc057-c5ed-49e4-8245-a1e3fd88863e/Minimal polynomials of integral symmetric matrices.pdf>)

Combining their theorem with the attachment’s ideal-lattice argument gives two further results.

### Which multiplicities occur

Suppose \(\mathbb Z[r]=\mathcal O_F\), and let \(\mathfrak D\) be the different of \(F\). The possible multiplicities \(h\) for which \(f^h\) is realized on a positive integral unimodular lattice are **all positive integers** if \([\mathfrak D]\) is a square in the narrow class group, and **exactly the even positive integers** otherwise.

The extra step is necessity at *every odd multiplicity*. A realization of \(f^h\) is a projective \(\mathcal O_F\)-module \(M\) of rank \(h\), with form \(\operatorname{Tr}_{F/\mathbb Q}(x^\mathsf{T}Hy)\). Write \(\mathfrak a\) for its determinant ideal in a chosen \(F\)-basis. Taking top exterior powers in the self-duality identity gives
\[
(\det H)\,\mathfrak a^2=\mathfrak D^{-h}.
\]
Since \(H\) is positive definite at every real embedding, \(\det H\) is totally positive. For odd \(h\) this forces \([\mathfrak D]\) to be a narrow square. Conversely, a narrow square gives a rank-one ideal realization, while Theorem A supplies multiplicity two in every case. Orthogonal sums finish the proof. In particular, for each maximal-order census example where the reported class is nonzero, the same obstruction excludes multiplicities \(3,5,7,\ldots\) as well as \(1\).

### An exact link to the Salem gap

Let \(m(f)\) be the least trace of a totally positive element of \(\mathbb Z[r]^\vee\), and let \(\min L\) denote the least **squared** length in a lattice. Then
\[
\boxed{\displaystyle
m(f)=\min\bigl\{\min L:\ L\text{ positive integral unimodular, admitting a
self-adjoint }T\text{ with characteristic polynomial }f^8\bigr\}.}
\]
This identity holds for nonmaximal trace orders too.

For the lower bound, take any realization of \(f^h\) and any nonzero \(v\in L\). The functional \(a\mapsto G(v,av)\) is integral on \(\mathbb Z[r]\), so its trace representative \(\beta_v\) belongs to the codifferent. Its weight at every embedding is positive: in \(F^h\), a nonzero vector stays nonzero at each embedding, and the corresponding real form is positive definite. Hence
\[
G(v,v)=\operatorname{Tr}(\beta_v)\ge m(f).
\]

For attainment, start with a minimizing \(\beta\). In \(M=(\mathbb Z[r],\operatorname{Tr}(\beta xy))\), the vector \(1\) already has squared length \(m(f)\). Let \(e\) be the exponent of \(M^*/M\), and write \(e-1\) as a sum of four squares. The corresponding integral quaternion matrix \(U\) satisfies \(U^\mathsf{T}U=(e-1)I_4\). Its graph on \((M^*/M)^4\) therefore glues \(M^8\) to a unimodular overlattice. Multiplication by \(r\) preserves the graph, and the vector \((1,0,\ldots,0)\) retains its length. The lower bound proves equality. [Proofs in the research notes](/workspace/noninterlacing/notes/salem_gap_programme.md:261)

For the gap problem, this separates two questions that initially looked alike. **Existence** of a unimodular realization is settled at multiplicity two. **Existence of a uniformly short vector** in some realization at multiplicity eight is exactly the bounded-level problem. In particular, by the bounded-level inequality, a hypothetical sequence \(\lambda\to1\) would force the squared minima of *every* associated Estes–Guralnick lattice to tend to infinity. Their construction gives odd lattices, but oddness alone supplies no uniform bound on the least norm. That short-vector bound remains the missing step.

---

## 169 · User

Continue

---

## 170 · Assistant

I’ll check whether a trace-minimizing vector can survive the passage to a unimodular lattice with fewer than eight copies, and what obstructs doing this with two.

---

## 171 · Assistant

**Four copies suffice to preserve any prescribed trace witness, and two copies can fail even for a witness of trace one.** Estes–Guralnick guarantee a two-copy realization of every Salem trace polynomial. The distinction is whether a vector in that realization has the particular trace weights we need. For maximal trace orders, there is an exact arithmetic test for this.

### The two-copy criterion

Let \(f\) be the trace polynomial, \(r=\lambda+\lambda^{-1}\), and assume \(\mathbb Z[r]=\mathcal O_F\). Fix a totally positive witness \(\beta=g(r)/f'(r)\). Say that a vector \(v\) realizes \(\beta\) if
\[
G(v,av)=\operatorname{Tr}_{F/\mathbb Q}(\beta a)\qquad(a\in\mathcal O_F).
\]
In particular, its squared length is \(\operatorname{Tr}(\beta)\).

**Such a vector occurs in a positive unimodular realization of \(f^2\) if and only if** there is a totally positive \(\delta\in F^\times\) with even valuation at every finite prime satisfying the following test. At each prime \(\mathfrak p\) of odd residue characteristic where \(g(r)\) has odd valuation, the negative of the unit part of \(\delta\) must be a square in the residue field. The **same** squareclass \(\delta\) must work at all these primes.

The reason is that, in an \(F\)-basis starting with \(v\), the form before taking the trace diagonalizes as \(\beta\langle1,\delta\rangle\). Unimodularity forces the valuations of \(\delta\) to be even. Locally, after accounting for the different and removing squares, the remaining issue at an odd valuation of \(g(r)\) is whether the residue plane \(\langle1,\delta_0\rangle\) has an isotropic line. If it does, lifting that line gives a self-dual lattice containing \(v\). If it does not, all integral norms locally lie in the maximal ideal, which rules out unimodularity at odd residue characteristic. At dyadic primes the residue line always exists for this bilinear gluing problem. The local lattices then assemble into a global one.

### Two minimizing witnesses that behave differently

Take \(f=x^2-x-3\). Both \(g=x\) and \(g=x+1\) strictly interlace \(f\) and give the minimum trace \(1\). The field has discriminant \(13\) and class number one, and the unit \(r+1\) has norm \(-1\). Consequently every totally positive \(\delta\) with even finite valuations is a square.

- For \(g=x\), the ideal \((r)\) has norm \(3\). Since \(-1\) is a nonsquare in \(\mathbb F_3\), **no two-copy unimodular realization contains this witness**.
- For \(g=x+1\), the numerator is a unit. Its trace lattice already has determinant one, so **this witness occurs with one copy**.

There is a short independent check of the exclusion. Every positive integral unimodular lattice of rank four is standard. If a unit vector realized the first witness, we could take it as \(e_1\), with \(T_{11}=1\). Write \(c\) for the remaining first column and \(B\) for the \(3\times3\) principal deletion. From \(T^2=T+3I\) we get \(c^\mathsf Tc=3\) and \(Bc=0\). Coordinate sign changes make \(c=(1,1,1)\). Thus \(B\) has zero row sums, forcing its trace to be even. But \(f^2\) gives \(\operatorname{Tr}T=2\), hence \(\operatorname{Tr}B=1\).

### What survives uniformly in high degree

For **arbitrary** trace orders, the previous eight-copy minimum identity improves to
\[
\boxed{\displaystyle
m(f)=\min\{\min L:\ L\text{ positive integral unimodular and admitting a
self-adjoint operator with characteristic polynomial }f^4\}.}
\]
Here \(\min L\) is squared minimum. The additional step is at \(2\). For a discriminant group \(A\) of exponent \(2^k\), \(k\ge2\), the subgroup \(2^{k-1}A\) is invariant and isotropic. Passing to its orthogonal quotient reduces the exponent. At exponent two, the diagonal in \(A^2\) is self-annihilating. Lifting back handles the entire \(2\)-part, while the earlier four-copy construction handles the odd part. The resulting unimodular lattice contains the original witness vector with its length unchanged. [Proofs and example](/workspace/noninterlacing/notes/salem_gap_programme.md:277)

For the Salem gap, the remaining issue is still a uniform upper bound on \(m(f)\). The two-copy criterion gives a way to test proposed constructions of a short vector. The example establishes that failure for one minimizing numerator cannot exclude other numerators, even at the same trace and for the same Salem number.

---

## 172 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000001eac8210ba5b24c0c39923a9","fileName":"Pasted text.txt","preview":"All three relayed points check out, and Estes–Guralnick's Theorem A is exactly …"}

## My request:
Continue

---

## 173 · Assistant

I’ll check the attachment against the two-copy criterion and follow the mathematical question it leaves open.

---

## 174 · Assistant

**The trace-two witnesses have a closed form for all nine conductors in the attachment.** For the eight semiprime conductors, the formula stays strictly positive at every Salem embedding, including the exceptional one. What can fail is membership in the codifferent. I found an explicit example where it fails, and a related construction where it survives but the resulting Salem number is always greater than \(3/2\).

### The cyclotomic witness

Write \(C_k(z+z^{-1})=z^k+z^{-k}\). For distinct odd primes \(p<q\), put \(n=pq\) and \(\alpha=2\cos(2\pi/n)\). Then a trace-two witness for \(\Psi_n\) is
\[
\boxed{\displaystyle B(\alpha)=\frac{(2-C_p(\alpha))(2-C_q(\alpha))}{pq}.}
\]
At prime conductor \(\ell\), the element \((2-2\cos(2\pi/\ell))/\ell\) is a totally positive codifferent element of trace one. The displayed formula multiplies the two prime witnesses. Their real cyclotomic fields have coprime discriminants, and their compositum has index two in \(\mathbb Q(\alpha)\), giving trace two.

For \(105=15\cdot7\), the same construction uses
\[
 B(x)=\frac{2-C_{15}(x)}7\,\mu_{15}(C_7(x)),
 \qquad \mu_{15}(y)=\frac{-y^3+y^2+3y+1}{15}.
\]
I checked all nine cases by reducing \(B\Psi_n'\) modulo \(\Psi_n\). Each remainder is integral with leading coefficient two. One qualification to the attachment is that the repository already reports **level three at conductor \(231\)**: three separate field-tower searches found no trace-two witness. Those searches use floating-point enumeration bounds and exact checks on candidates. [Cyclotomic constructions and enumeration details](/workspace/noninterlacing/results/higher_interlacing_cyclotomic.md:143)

### What transfers to a Salem trace

For the semiprime formula, both factors \(2-C_k(r)\) are negative at the exceptional trace \(r=\lambda+\lambda^{-1}>2\). At every ordinary embedding they are strictly positive, since a zero would make a Salem conjugate a root of unity. Thus **positivity transfers automatically**.

For a concrete integrality test, the conductor-\(21\) formula gives
\[
g=2x^5-2x^4-8x^3+6x^2+7x-3.
\]
Now take the Salem trace polynomial
\[
F=\Psi_{21}-g=x^6-3x^5-4x^4+14x^3+2x^2-15x+4.
\]
It is irreducible modulo \(11\). At a root of \(F\), the literal substitution \(B(r)\) is totally positive, but the remainder of \(F'B\) modulo \(F\) has leading coefficient \(3497/21\). Hence \(B(r)\) is outside the codifferent. On the other hand, **the same integral numerator \(g\) strictly interlaces \(F\)**, so \(g(r)/F'(r)\) *is* a trace-two witness. The distinction is which part of the cyclotomic construction one carries across.

### A uniform limit on this construction

For every distinct pair of odd primes and every positive integer \(t\), form \(F_t=\Psi_{pq}-tg\) from the displayed semiprime witness. It has one root above \(2\) and all others in \((-2,2)\). Its exceptional reciprocal root satisfies **\(\lambda_t>3/2\)**, uniformly in the degree, including when \(F_t\) factors.

The estimate comes from the positive partial fractions of \(g/\Psi_{pq}\). Above the largest pole this function decreases strictly, and its value at the exceptional trace is \(1/t\). Averaging the explicit witness over the \(pq\)-th roots of unity gives
\[
\frac{g(3/2+2/3)}{\Psi_{pq}(3/2+2/3)}>1.
\]
The exceptional root therefore lies beyond \(3/2+2/3\) in the trace variable. When both \(p\) and \(q-p\) tend to infinity, the same calculation gives the sharper limit \(\lambda_1\to1+\sqrt2\). [Fourier identity and proof](/workspace/noninterlacing/notes/salem_gap_programme.md:291)

So this family gives explicit Salem trace interlacers and a degree-independent bound, but it cannot approach the small-Salem regime. For an arbitrary Salem trace, the open step is still to produce a bounded-trace witness satisfying the codifferent congruences. The semiprime formula settles the exceptional-sign issue for this candidate and isolates exactly where its direct transfer breaks.

---

## 175 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000c18081f4967a72ebdc6af765","fileName":"Pasted text.txt","preview":"No, not properly. For the last few rounds I worked from the conversation and th…"}

Uploaded pasted text: {"pointer":"sediment://file_00000000bcf082109f33eb67a1f8f747","fileName":"Pasted text.txt","preview":"I checked the semiprime witnesses exactly, and everything you report holds. Bui…"}

## My request:
Continue with you attack. See also other comments.

---

## 176 · Assistant

I’ll read both comments and check their claims against the repository before extending the argument.

---

## 177 · Assistant

Searching the cyclotomic factors directly resolves all six capped cases. Each has a level-two subtraction, including the four where the earlier search found none. I’ll test the same criterion on higher-degree examples and check whether the stronger subtraction condition can fail.

---

## 178 · Assistant

**The proposed cyclotomic-subtraction condition fails, even for a Salem trace of ordinary interlacing level one.** I found a degree-38 Salem number below the plastic number for which no positive integer \(t\) and no integral strict interlacer \(g\), of any level, make \(f+tg\) cyclotomic. This separates the subtraction strategy from the bounded-level strategy.

### A counterexample below the plastic number

Let \(A(z)=z^3-z-1\), let \(A^*(z)=z^3A(1/z)\), and set
\[
P(z)=\frac{z^{43}A(z)-A^*(z)}
{\Phi_1(z)\Phi_2(z)\Phi_3(z)\Phi_8(z)}.
\]
The quotient is irreducible of degree \(38\). Its Salem root is
\(\lambda=1.324713908139894\ldots\), and its degree-19 trace polynomial \(f\) has an integral monic strict interlacer. Thus \(m(f)=1\).

The exclusion of **every** cyclotomic subtraction comes from a finite test without a level cutoff. Write the roots of \(f\) as \(r_1<\cdots<r_d\). A cyclotomic \(C=f+tg\) must have exactly one root in each of
\[
[-2,r_1),\quad (r_1,r_2),\quad\ldots,\quad(r_{d-1},2].
\]
Every irreducible factor of \(C\) is a real cyclotomic polynomial \(\Psi_n\) with \(\varphi(n)\le 2d\). After discarding factors that occupy a gap twice, **47 possible factors** remain. I independently checked their root ordering using rational isolating intervals. Their disjoint unions give 4,184 distinct subsets of gaps, and the largest occupies **17 of the required 19**. The monic interlacer and the reproducible exclusion are recorded together. [Proof and certificate](/workspace/noninterlacing/notes/salem_gap_programme.md:305)

### What padding changes

For this example, one linear factor repairs the failure: with padding \(x+1\), the product
\[
C=\Psi_2\Psi_4\Psi_5\Psi_8\Psi_{10}\Psi_{20}\Psi_{40}
\]
makes \(C-(x+1)f\) a level-two strict interlacer.

But **one padding degree does not suffice universally either**. Replacing \(43\) by \(52,59,67,77\) in the same Salem construction gives trace degrees \(22,25,29,34\). In all four cases I checked that unpadded subtraction and every linear cyclotomic padding fail. Each admits a quadratic padding at level two, so its minimum padding degree for strict subtraction is **exactly two**. [Enumeration code](/workspace/noninterlacing/scripts/salem_cyclotomic_covers.py)

There is also a simplification of the remaining positive conjecture. **For strict cyclotomic subtraction below the plastic number, the level bound is automatic, even with padding.** If the padded trace roots are \(r_i\), the cyclotomic roots are \(c_i\), and \(R=\lambda+\lambda^{-1}\), strict alternation gives
\[
t\,\operatorname{lc}(g)
=\sum_i(r_i-c_i)
=R-c_1-\sum_{i<d}(c_{i+1}-r_i)
\le R+2<5.
\]
Thus \(t\,\operatorname{lc}(g)\le4\). For this route, the single quantity that still needs uniform control is **padding degree**.

I also completed the six capped cases in the attachment. All six admit level-two subtraction, including the four previously unresolved. Across the twenty polynomials reconstructed from the supplied degrees and rounded values, ten first admit subtraction at level one and ten at level two. The separate eleven higher-degree census inputs were unavailable as a list of polynomials, so that batch remains unverified. [Exact inputs, counts, and witnesses](/workspace/noninterlacing/results/salem_cyclotomic_covers.json)

The counterexamples approach the plastic number. They rule out universal unpadded and linear-padded subtraction on the whole interval below it. They leave open both bounded padding of higher degree and the possibility that a stronger construction holds specifically for Salem numbers close to \(1\).

---

## 179 · User

Continue

---

## 180 · Assistant

I’ll look for a single cyclotomic cover that works throughout the Salem–Boyd family from the last round, and try to bound its padding independently of degree.

---

## 181 · Assistant

The roots of unity of order \(n+1\) give an alternating cover for every exponent \(n\ge8\). I also found four polynomial multipliers that appear to give ordinary level at most four after the padding is removed. I’ll verify them exactly and document why a finite check covers every exponent.

---

## 182 · Assistant

**Every Salem trace in the plastic-number Salem–Boyd family has ordinary interlacing level at most four, independently of degree.** This includes the examples from the last round that admit no unpadded cyclotomic subtraction at any level. I also found a uniform cyclotomic subtraction of level two after padding by at most seven degrees.

Let
\[
A(z)=z^3-z-1,\qquad H_n(z)=z^nA(z)-A^*(z),\qquad n\ge8,
\]
and let \(f_n\) be the trace polynomial of the Salem factor of \(H_n\).

**The cover comes from the \((n+1)\)-st roots of unity.** Remove the forced endpoint factors from \(H_n\), and call the resulting trace polynomial \(F_n\). Let \(C_n\) have roots \(-2\) and the distinct traces of the nonreal \((n+1)\)-st roots of unity. At the interior grid angles \(\theta_j=2\pi j/(n+1)\), the sign of \(F_n(2\cos\theta_j)\) is exactly \((-1)^j\). The calculation reduces to
\[
\operatorname{Im}\!\left(e^{-2i\theta}A(e^{i\theta})\right)
=2\sin\theta(1+\cos\theta)>0\qquad(0<\theta<\pi).
\]
The endpoint signs then give strict alternation. Hence \(g_n=C_n-F_n\) is an integral interlacer; its leading coefficient is exactly two.

**The padding is explicit.** Write \(F_n=K_nf_n\). The following table gives every possible factor of \(K_n\), with its exact condition for occurring.

| Factor | Condition |
|---|---|
| \(\Psi_3\) | \(n\equiv1\pmod3\) |
| \(\Psi_5\) | \(n\equiv2\pmod5\) |
| \(\Psi_8\) | \(n\equiv3\pmod8\) |
| \(\Psi_{12}\) | \(n\equiv4\pmod{12}\) |
| \(\Psi_{18}\) | \(n\equiv5\pmod{18}\) |
| \(\Psi_{30}\) | \(n\equiv6\pmod{30}\) |

The list is exhaustive by applying a Galois conjugation to the root-of-unity equation \(z^n=A^*(z)/A(z)\) and eliminating \(z^n\). The pattern repeats modulo \(360\). Its largest padding degree is seven, attained at \(n\equiv347\pmod{360}\). This is the maximum for the displayed cover; smaller covers can exist. [Proof of the cover and factor classification](/workspace/noninterlacing/notes/salem_gap_programme.md:323)

**The step that gives the ordinary level bound is stabilization of the moments.** At a root \(u\) of \(F_n\), multiply the positive interlacing weight \(g_n(u)/F_n'(u)\) by \(W(u)^2\), with \(K_n\mid W\). This removes every cyclotomic weight. The remaining weights still have integral moments, and their total mass, if positive, is a level for \(f_n\).

Four fixed polynomials \(W\) suffice for all exponents. The reason a finite check proves an infinite-family result is the exact identity
\[
\frac{C_n(z+z^{-1})}{F_n(z+z^{-1})}
=\frac{(z^{n+1}-1)(z+1)^2}{z^nA(z)-A^*(z)}.
\]
Its expansion at infinity shows that the moments through degree \(n-2\) have already stabilized. For \(n\ge38\), the four candidate masses are exactly \(3,4,4,3\); at least one multiplier removes all active cyclotomic factors. I verified the remaining exponents \(8\le n<38\) by integer polynomial remainders. Thus **\(m(f_n)\le4\) for every \(n\ge8\)**. [Executable certificate](/workspace/noninterlacing/scripts/salem_plastic_level.py)

This gives a mechanism worth distinguishing from the numerical evidence: a single rational function controls the low moments across growing degrees, so the same short witnesses work repeatedly. The proof uses the fixed seed \(z^3-z-1\). These Salem numbers accumulate at the plastic number, and a corresponding moment bound for Salem traces approaching \(1\) remains open.

---

## 183 · User

Continue

---

## 184 · Assistant

I’ll test whether the long path in the tree model gives a shorter witness for the plastic-number family. A coordinate vector has norm one, so the question is whether its projections onto all cyclotomic eigenspaces can vanish at once.

---

## 185 · User

Continue. Also check the write-up on the repo.

---

## 186 · Assistant

The path argument gives level one at every exponent except five, and level at most two in those five cases. It also turns the write-up’s observed discriminant inequality for this family into an all-exponent result. I’ll add the proof and the exact checks for the exceptions.

---

## 187 · Assistant

The discriminant calculation also extends beyond the plastic-number example. For either sign and any fixed nonreciprocal Pisot seed \(\theta\), I get \(\operatorname{rd}(f_n)/\deg f_n\to 2\theta^2\). I’ll add the derivation to the discriminant write-up, including how removing cyclotomic factors affects the estimate.

---

## 188 · Assistant

For the plastic-number Salem–Boyd family, **the ordinary interlacing level is one at every exponent \(n\ge8\), with at most five exceptions**:
\[
n=52,\ 59,\ 67,\ 77,\ 347.
\]
At each of those five, the level is at most two. This improves the previous uniform bound of four. Whether any of the five actually needs level two remains open. [Proof and exact witnesses](/workspace/noninterlacing/notes/salem_gap_programme.md:342)

The proof uses the tree with arms of lengths \(1,2,n-2\). If \(M\) is its adjacency matrix, the eigenvalues of \(M^2-2I\) consist of the Salem traces and explicitly known cyclotomic traces. Along the long arm, a cyclotomic eigenvector has coordinates proportional to \(\sin(\ell\pi a/m)\), where \(m\) is its order. A vertex index divisible by all active orders therefore gives a **single norm-one coordinate vector supported entirely on the Salem eigenspaces**. Its resolvent produces a monic integral interlacer. The orders all divide \(360\), so a sufficiently long arm always contains such a vertex. At the five unresolved exponents, explicit sums or differences of two coordinate vectors give the level-two witnesses.

**Checking the repository’s discriminant write-up led to a result for a broader family.** Let \(A\) be the minimal polynomial of any fixed nonreciprocal Pisot number \(\theta\). For either sign in \(z^nA\pm A^*\), let \(f_n\) be the irreducible Salem trace factor for sufficiently large \(n\), and put \(d_n=\deg f_n\). Then
\[
\boxed{\displaystyle
\frac{|\operatorname{disc} f_n|^{1/d_n}}{d_n}\longrightarrow 2\theta^2.}
\]
The unit-circle roots contribute through the mean of \(\log|A|\), which is \(\log\theta\). The exterior reciprocal pair contributes a second \(\log\theta\). Removing the cyclotomic factors changes the logarithmic discriminant by only \(O_A(\log n)\). Thus **no fixed Pisot seed in this construction gives bounded polynomial root discriminant in unbounded degree**. For the plastic seed the limiting ratio is about \(3.510\); for its minus-sign family I also verified \(\operatorname{disc}(f_n)\ge d_n^{d_n}\) at every \(n\ge8\). [Discriminant proof](/workspace/noninterlacing/notes/high_degree_discriminants.md:66)

I also corrected the README’s codifferent statement for reducible squarefree \(f\): the trace is taken in the full algebra \(\mathbb Q[x]/(f)\), since choosing a single root can discard factors. The exact family certificate and all 62 repository tests passed. The estimates above depend on the fixed seed; they do not establish a gap for a sequence with varying seeds and Salem numbers tending to one. [README correction](/workspace/noninterlacing/README.md:18) · [Exact certificate](/workspace/noninterlacing/scripts/salem_plastic_level.py)

---

## 189 · User

Continue

---

## 190 · Assistant

I’ll look for a bound that remains valid when the Pisot seed varies. The reciprocal-polynomial identity lets us estimate the contribution of every conjugate inside the unit disk without a degree-dependent error.

---

## 191 · Assistant

The disk estimate gives a uniform reduction: a sequence tending to \(1\) cannot use exponents \(n\ge4\) in these Pisot-seed representations. The borderline case is \(n=4\) with seeds approaching the golden ratio. I’ll write out the argument that rules out this case, since the first inequality alone allows it.

---

## 192 · Assistant

**There is a uniform Salem gap for Pisot-seed representations of exponent \(n\ge4\), even when the seed varies in degree and height.** More precisely, let \(A\) be the minimal polynomial of any nonreciprocal Pisot number and \(A^*(z)=z^{\deg A}A(1/z)\). If a Salem number \(\lambda\) is a root of \(z^nA(z)\pm A^*(z)\), then:

| Exponent | Conclusion |
|---|---|
| \(n\ge4\) | \(\lambda\ge1+\varepsilon\) for an absolute \(\varepsilon>0\). The proof does not give its numerical value. |
| \(n\ge8\) | The exact minimum is **Lehmer’s number**, attained at \(n=8\) with \(A=z^3-z-1\). |
| \(n\ge9\) | \(\lambda>6/5\). |

The starting estimate is independent of the seed degree. Write \(\theta\) for its Pisot root. When \(1<\lambda<\theta\) and \(n\ge2\),
\[
\theta\le\frac{\lambda^{n+1}-1}{\lambda^n-\lambda}.
\]
Indeed, \(A/A^*\) has just one pole in the unit disk, at \(q=1/\theta\). Multiplying by \((z-q)/(1-qz)\) cancels that pole and gives a function bounded by one. Evaluating at \(z=1/\lambda\) gives the inequality. For \(n\ge8\) and \(\lambda\) below Lehmer’s number, it forces \(\theta<4/3\). The classical ordering of Pisot numbers leaves only the plastic seed, for which the \(n=8\) polynomial factors as \((z-1)P_{\rm Lehmer}\). I checked the factorization and numerical cutoffs using exact rational arithmetic.

**The borderline is \(n=4\).** Suppose there were a sequence \(\lambda_i\to1\) with \(n_i\ge4\). The first estimate bounds the exponents and seed roots. After passing to a subsequence, the exponent is fixed and the distinct Pisot seeds converge to some \(\Theta\). The golden ratio \(\varphi\) is the smallest accumulation point of the Pisot numbers, so \(\Theta\ge\varphi\). A sharper Schwarz–Pick estimate then gives
\[
n\le\frac{4\Theta}{\Theta^2-1}\le4.
\]
This leaves exactly \(n=4\), \(\Theta=\varphi\), with equality.

Integrality rules out that equality case. Near equality forces the pole-cancelled functions to converge strongly in Hardy \(H^2\) to the disk automorphism associated with \(P(z)=z^2-z-1\). But \(P^*A_i/A_i^*\mp P\) has integer Taylor coefficients. If it is nonzero, its first nonzero coefficient has magnitude at least one; after pole cancellation the corresponding coefficient still has magnitude at least \(1/\theta_i\). Strong convergence forces that coefficient to vanish. Hence eventually \(A_i=P\), contradicting distinctness of the seeds. [Full proof, including the boundary estimate](/workspace/noninterlacing/notes/salem_gap_programme.md:368)

This narrows the remaining problem: **along any hypothetical sequence of Salem numbers tending to one, every representation of this form must eventually have exponent \(1\), \(2\), or \(3\)**. Those three cases remain open here.

---

## 193 · User

Continue

---

## 194 · Assistant

I’ll check whether the classification of Pisot numbers below \(2\) settles exponent three. The point that needs care is what happens to the extra factors when a Pisot seed is replaced by one of its defining polynomials.

---

## 195 · Assistant

The cofactor check works for the regular Pisot families. It gives a stronger statement than a gap: for every \(B\) below the plastic number, only finitely many Salem numbers \(\lambda\le B\) have a representation of exponent at least three. I’ll record where the proof uses Talmoudi’s classification and where the polynomial identities suffice.

---

## 196 · Assistant

**Exponent three also has a uniform gap.** In fact, for every \(B<\theta_0=1.324717957\ldots\), only finitely many distinct Salem numbers \(\lambda\le B\) occur as roots of
\[
z^nA(z)\pm A^*(z),\qquad n\ge3,
\]
where \(A\) ranges over the minimal polynomials of nonreciprocal Pisot numbers. Since this class contains Lehmer’s number, **it has a smallest member**. The proof does not identify that member for \(n\ge3\); Lehmer’s number remains the proved minimum for \(n\ge8\). [Proof in the research notes](/workspace/noninterlacing/notes/salem_gap_programme.md:417)

Two steps make exponent three accessible.

1. **The seed is uniformly separated from \(2\).** Write \(\theta\) for the Pisot seed. The disk estimate gives \(\theta\le\lambda+\lambda^{-1}<25/12\). If the noninteger seed has norm of absolute value two, Schwarz–Pick forces the integer \(\operatorname{sign}(A(0))(A/A^*)'(0)\) strictly between \(3\) and \(4\). Thus the seed is a unit, apart from the separate integer seed \(2\). For a unit the sharper inequality is
   \[
   \theta-\theta^{-1}\le
   (\lambda-\lambda^{-1})\frac{\lambda^n+1}{\lambda^n-1}.
   \]
   At \(n=3\) and \(\lambda=4/3\), the right side is \(637/444\), giving **\(\theta<39/20\)** throughout the range of interest.

2. **Regular Pisot seeds produce uniformly sparse Salem multiples.** Talmoudi’s classification leaves only finitely many irregular seeds below \(39/20\). For the regular families, I checked the seven circle identities showing that their defining templates \(z^mP\pm Q\) satisfy \(|Q|\le |P|\) on the unit circle. Rouché’s theorem then controls the extra factors: after removing the Pisot minimal polynomial and any monomial, they are all cyclotomic. Clearing the geometric sums gives a multiple of \(A\) with at most 16 terms, hence a cyclotomic multiple of the Salem polynomial with **at most 32 terms**, independently of both degrees. The repository’s bounded-term finiteness theorem now applies. [Bounded-term theorem](/workspace/noninterlacing/notes/salem_minimum.md)

This also narrows the two remaining exponents. If distinct Salem numbers tend to \(1\) through exponent-one or exponent-two representations, their seeds must eventually be **irregular**, with \(\liminf\theta\ge2\). At exponent two, every seed limit \(\Theta\) must lie in one of the following ranges:

| Absolute norm of the seed | Necessary range for \(\Theta\) |
|---|---|
| \(1\) | \(2\le\Theta\le1+\sqrt2\) |
| \(2\) | \((2+\sqrt{22})/3\le\Theta\le1+\sqrt3\) |

So the regular Pisot families are excluded as a source of a sequence approaching one even at exponents one and two. **Irregular seeds at those exponents remain the open case in this argument.**

---

## 197 · User

Continue

---

## 198 · Assistant

I’ll test the exponent-two case against the integer Taylor coefficients of \(A/A^*\). The disk bound controls their size, and integrality may exclude parts of the remaining seed intervals.

---

## 199 · User

Continue

---

## 200 · Assistant

I’ll check whether the exponent-two argument at the limiting seed \(2\) can say anything about the finite seeds themselves. That distinction matters because their degrees can grow.

---

## 201 · Assistant

For exponent two, I proved that **a hypothetical sequence of Salem numbers tending to \(1\) whose Pisot seeds tend to \(2\) has a unique possible limiting quotient**. I also found an explicit family of Pisot seeds that realizes this limit and produces a completely cyclotomic polynomial. This identifies exactly where the limiting argument loses the information needed for a Salem gap. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:443)

Let \(A_i\) be the seed polynomials, \(A_i^*\) their reversals, and normalize \(U_i=-\operatorname{sgn}(A_i(0))A_i/A_i^*\). At the endpoint \(\theta_i\to2\), the forced limit near zero is
\[
U_i(z)\longrightarrow-\frac{1}{1-2z}.
\]
In fact, **every fixed Taylor coefficient eventually agrees exactly**. The initial coefficients of \(U_i\) must be \(-1,-2,-4,-8,\ldots\) for a length \(h_i\to\infty\), and that length satisfies
\[
\frac{|\theta_i-2|}{2\theta_i-1}\le 4\,2^{-h_i}.
\]

The rigidity comes from combining integrality with boundary contact. The disk argument writes any subsequential limit as \(Q/(1-2z)\), where \(Q\) is an integer polynomial satisfying \(Q(0)=Q(1)=-1\), \(\sum Q_j^2<5\), and \(|Q(z)|\le |1-2z|\) on the unit circle. The only alternative to \(Q=-1\) is \(Q=-1+z^u-z^v\) for distinct positive integers \(u,v\). Exponent two forces \(u>v\) by the derivative inequality at \(1\). But comparing the quadratic terms in the boundary inequality at \(z=e^{it}\) gives \(u(u-v)\le1\), which is impossible.

The explicit family shows how sharp this is. For every \(m\ge2\), take the irreducible Pisot polynomial
\[
A_m(z)=z^m(z-2)-1.
\]
Its seed satisfies \(\theta_m-2\sim2^{-m}\), and its quotient agrees with the forced limit for exactly \(m\) coefficients. Yet the entire exponent-two polynomial factors as
\[
\boxed{A_m^*(z)-z^2A_m(z)=(1-z)^2(1-z^{m+1}).}
\]
Thus arbitrarily long agreement and the correct exponential displacement both occur with entirely cyclotomic output. The unresolved endpoint question is whether a different admissible tail can split a reciprocal pair off the unit circle arbitrarily close to the double root at \(1\). [Family and exact identities](/workspace/noninterlacing/notes/salem_gap_programme.md:475)

Away from \(2\), the next integer coefficient also narrows the possible exponent-two seed limits. For unit seeds, the upper endpoint drops from \(1+\sqrt2\) to the root \(2.328589413\ldots\) of \(2X^3-3X^2-3X-2\). For norm-two seeds it drops from \(1+\sqrt3\) to the root \(2.658967082\ldots\) of \(X^3-2X^2-X-2\). Both new upper bounds are strict. These results constrain a hypothetical sequence, but the general Salem gap remains open.

---

## 202 · User

Continue

---

## 203 · Assistant

I’ll look for a finite-degree condition that decides whether a seed with the forced Taylor prefix can produce a Salem root near \(1\).

---

## 204 · Assistant

The first coefficient that breaks the forced prefix gives a second polynomial with leading coefficient \(2\). I can show that a hypothetical Salem sequence forces this coefficient break to be exactly \(+1\) or \(-1\), and that it must occur before the midpoint of the seed polynomial.

---

## 205 · Assistant

At exponent two and seed limit \(2\), **the first coefficient that breaks the forced Taylor prefix must differ by exactly \(1\) in absolute value, and the break must occur before the midpoint of the seed polynomial.** This rules out the discrepancy pattern of the explicit cyclotomic family from the previous turn. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:482)

Let \(A\) be a degree-\(d\) Pisot seed, \(a=A(0)=\pm1\), and \(A^*\) its reversal. Write
\[
A^*-a(1-2z)A=z^hT,\qquad T(0)\ne0.
\]
Here \(h\) is the number of Taylor coefficients that agree with the forced limit \(-1/(1-2z)\). Along any hypothetical sequence with \(\theta\to2\) and \(\lambda\to1\), we already know \(h\to\infty\). The new conclusions are
\[
|T(0)|=1,\qquad d\ge 2h+1.
\]

The proof uses an exact identity that transfers the Salem root to \(T\):
\[
z^{h+1}T+aT^*=2(A^*+az^2A).
\]
Rouché’s theorem and this identity force \(T\) to have a unique exterior root \(\xi\), eventually positive. In fact, writing \(s=1/\lambda\) gives the quantitative estimate
\[
1-\frac1{\xi}\le 1-s+\frac{2}{h+2}.
\]
Thus \(\xi\to1\). Since \(T\) has leading coefficient \(2a\), its nonzero integer constant term eventually has magnitude at most two. At magnitude two, the disk bound forces \(T/T^*\) so close to its constant term that even its first possible nonzero discrepancy, of magnitude at least \(1/2\), is impossible. This leaves \(|T(0)|=1\). Now \(z^hT\equiv A^*+A\pmod2\), whose first and last odd coefficients occur at \(h\) and \(d-h\). They are distinct because the middle coefficient of \(A^*+A\) is even. This proves the midpoint bound.

There is a further restriction on the surviving odd case. **Every subsequential coefficient limit of \(2T/T^*\) is, up to sign, \(1\) or \(1\pm z^j\).** The transfer identity gives integrality of its first \(h+1\) Taylor coefficients. After the pole moves to the boundary, the limit is bounded by two on the disk. Parseval and a root-of-unity average then leave only those three forms.

The remaining obstruction is specific. A hypothetical sequence must produce *primitive polynomials of leading coefficient two*, with a unique exterior root tending to \(1\), an odd first discrepancy, and one of those sparse coefficient limits. The ordinary Pisot lower bound applies to monic polynomials. Excluding these surviving tails, even just at seed limit \(2\), remains open.

---

## 206 · User

Continue

---

## 207 · Assistant

I’ll test whether the transfer identity forces the second Taylor prefix to persist for a length comparable to \(h\). That would give a finite-degree restriction beyond the list of possible limits.

---

## 208 · Assistant

The exponent-two argument now gives a **finite test for a lower bound on the Salem root**. It applies at the seed limit \(\theta\to2\) and uses the coefficients of an individual seed. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:519)

Write \(A^*-a(1-2z)A=z^hT\) as before, where \(a=A(0)=\pm1\), and expand \(W=2T/T^*\) at zero. Let \(J\) be the first degree at which the Taylor polynomial of \(W\) departs from the following pattern: a constant \(\pm1\) and at most one further term, also with coefficient \(\pm1\). If \(12J\le h\), then
\[
\boxed{\displaystyle
1-\lambda^{-1}\ \ge\
1-\left(\frac{24}{25}\right)^{1/(2(12J+1))}
-\frac{2}{h+2}.}
\]
In particular, along a hypothetical sequence with \(\lambda\to1\) and \(J=o(h)\),
\[
\liminf J\log\lambda\ \ge\ \frac{\log(25/24)}{24}.
\]
Thus the first violation must recede on the scale \(1/\log\lambda\) whenever it occurs well before the end of the integral prefix.

The proof uses the matrix for multiplication by \(W\) modulo \(z^M\), with \(M=12J+1\). Removing its pole at \(p=1/\xi\) gives an operator-norm upper bound \(2p^{-M}\). Integrality gives a competing lower bound: three nonzero coefficients by degree \(J\) force norm at least \(5/\sqrt6\). For a trinomial this follows by evaluating where its outer two terms agree. If a fourth term appears nearby, two shifted columns already have a Gram matrix with largest eigenvalue five. The resulting bound on \(p\) transfers back to \(\lambda\).

The remaining obstacle is the location of \(J\). The theorem allows the second prefix to stay sparse for a length comparable to \(h\), and even when \(J=o(h)\), the lower bound can tend to zero as \(J\) grows. A degree-independent Salem gap still requires control over those late coefficients.

---

## 209 · User

Continue

---

## 210 · Assistant

I’ll check whether the transfer identity imposes a condition on the whole tail, including coefficients beyond the finite prefix test.

---

## 211 · Assistant

The inverse transfer gives a stronger bound than the prefix test alone. Evaluating it at \(1\) bounds the exterior root of the tail in terms of \(h\). Combined with Voutier’s bound, this forces the Salem degree to grow at least as \(\exp(c\,h^{1/3}\log h)\) along a hypothetical endpoint sequence.

---

## 212 · Assistant

For exponent two and Pisot seeds tending to \(2\), **the second Taylor prefix must stay sparse for a positive fraction of the first prefix length \(h\)**. This rules out the previously open regime in which its first violation occurs at \(J=o(h)\). The same argument gives a lower bound on the degree of any hypothetical Salem sequence in this branch. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:547)

The key step is to evaluate the inverse transfer identity at \(1\). Put \(N=h+1\), let \(\xi>1\) be the unique exterior root of the transferred polynomial \(T\), and write \(p=1/\xi\). After removing a possible simple factor \(z-1\), logarithmic differentiation gives
\[
\frac{1+p}{1-p}\ \ge\ N-2+
\sum_{|\beta|<1}\frac{1-|\beta|^2}{|1-\beta|^2},
\]
where the sum runs over the interior roots of \(T\), with multiplicity. **Every interior root contributes with the same sign.** In particular, \(\log\xi\le (2+o(1))/N\), regardless of how late the next Taylor coefficient appears.

Two consequences follow.

- **Prefix length.** If \(J\) is the first degree at which the Taylor expansion of \(2T/T^*\) departs from a constant \(\pm1\) and at most one further coefficient \(\pm1\), then \(\displaystyle \liminf J/(h+1)\ge\log(25/24)/48\). The fraction is small, about \(0.00085\), but it is uniform.
- **Salem degree.** Writing \(L=\log\lambda\), the transfer inequality gives \((N-2)\tanh(L/2)\tanh(NL/2)\le1\). Hence \(\limsup NL\le2.3993573\), the positive solution of \(x\tanh(x/2)=2\), rounded. Combining this with Voutier’s bound yields \(\log D\gg h^{1/3}\log h\), where \(D\) is the degree of the **Salem number itself**.

The remaining possibility is a sequence in which the sparse prefix persists for order \(h\) and the Salem degree grows at least this fast. The derivative identity retains the full positive sum over interior roots. The estimate above uses only its sign, so controlling its size is a concrete remaining question.

---

## 213 · User

Continue

---

## 214 · Assistant

I’ll examine the positive sum over interior roots and check what its size can tell us about the remaining endpoint case.

---

## 215 · Assistant

The positive sum over interior roots gives a new restriction. Write \(N=h+1\) and let \(K\) be that sum. **For seeds with \(A(0)=+1\), \(K\) must grow at least linearly in \(N\). For either sign, \(K=o(N)\) forces \(N\log\lambda\to0\).** Thus the previous upper endpoint \(N\log\lambda\to2.399357\ldots\) is excluded for both signs. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:583)

The argument uses \(K\) as a boundary derivative. The transferred Blaschke product \(H\) satisfies \(H(1)=1\) and \(H'(1)=K\). Its integral Taylor prefix gives a polynomial \(P\) with at most two terms such that \(2H+b_pP\) vanishes to order at least \(\lfloor N/1500\rfloor\), where \(p=1/\xi\) is the reciprocal exterior root of the tail. Schwarz’s lemma bounds this error inside the disk. Julia’s inequality independently bounds how far \(H(x)\) can fall below \(1\).

Combining them at \(x=1-b/N\), along a subsequence with \(N(1-p)\to t\), gives for every fixed \(b>2\)
\[
\liminf \frac KN\ \ge\ \frac1b\left(\frac{2t}{b+t}-2e^{-b/1500}\right).
\]
For every \(t>0\), some \(b\) makes the right side positive. Consequently \(K=o(N)\) forces \(t=0\), and the transfer inequality then gives \(N\log\lambda\to0\). For positive-constant seeds, the exact identity \(K=(1+p)/(1-p)-N+2\) rules out that regime altogether.

There is a sharper conclusion if \(K\) stays **bounded**. Every subsequential limit of \(H\) must then be \((1+z^j)/2\), with \(j/2\le\liminf K\) along that subsequence. This leaves a specific possibility for negative-constant seeds. Sequences with \(K\) of order \(N\) or larger also remain open, so the argument does not yet establish a Salem gap.

---

## 216 · User

Continue

---

## 217 · Assistant

I’ll examine the negative-constant case, where the derivative identity has an extra term. Its sign is known, but its size could distinguish the surviving sequences.

---

## 218 · Assistant

For the remaining negative-constant case with \(K=o(N)\), I obtained a quantitative bound on how fast the Salem root must approach \(1\). With \(N=h+1\), \(L=\log\lambda\), and \(p\) the reciprocal exterior root of the transferred polynomial,
\[
1-p\ll \frac{K^{3/2}}{N^{5/2}},
\qquad
L\ll \frac{K^{3/4}}{N^{7/4}}.
\]
For **bounded \(K\)**, Voutier’s bound then forces the Salem degree \(D\) to satisfy
\[
\boxed{\log D\gg N^{7/12}\log N.}
\]
[Full proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:614)

The new ingredient is that the signs in the sparse prefix are forced. Through degree \(\lfloor N/1500\rfloor\), the Taylor expansion of \(-2U/U^*\) must equal \(1+z^j\), with \(j\le(4+o(1))K\). This gives two positive measures on the unit circle whose first \(\lfloor N/1500\rfloor\) Fourier moments agree. One has an atom of mass \(1/K\) at \(1\). For the other, an explicit polynomial cancels its possible atoms and leaves a density with a quadratic zero at \(1\). Testing both measures against the same polynomial concentrated near \(1\) gives the bound on \(1-p\).

The extra term in the negative-sign derivative identity also has a precise size:
\[
\frac{|A(1)|}{U(1)}\sim\frac1{1-p}\sim\frac{2}{N(\log\lambda)^2}.
\]
Thus the values of the seed and its reduced tail at \(1\) determine the leading scale of the Salem root in this regime. The estimates still allow sequences of sufficiently large degree, and the case where \(K\) is comparable to or larger than \(N\) remains open.

---

## 219 · User

Continue

---

## 220 · Assistant

I’ll test how much of the bounded-\(K\) case the moment argument can settle, and look for an arithmetic condition on the tails that survive it.

---

## 221 · Assistant

The binomial prefix leads to a monic auxiliary polynomial. Its exterior root forces a nonreciprocal factor, while an early second term would put its Mahler measure below Smyth’s bound. This excludes the whole \(K=o(N)\) case, including bounded \(K\).

---

## 222 · Assistant

**The entire \(K=o(N)\) branch is excluded**, for both signs of the Pisot seed. In the exponent-two case with seed limit \(2\), every hypothetical sequence with \(\lambda\to1\) now satisfies
\[
\liminf \frac{K}{N}\ge \frac1{300000}.
\]
This includes the bounded-\(K\) case left open previously. [Proof in the repository](/workspace/noninterlacing/notes/salem_gap_programme.md:645)

The decisive step is to show that the Taylor series of \(-2U/U^*\) must stay **constant** through degree \(\lfloor\lfloor N/1500\rfloor/50\rfloor-1\). Suppose a second term appeared there, giving the binomial prefix \(P=c+vz^j\) with \(c,v\in\{\pm1\}\). Form
\[
E=2U+P U^*=z^\ell V,\qquad V(0)\ne0.
\]
Because \(j>0\) and \(|U(0)|=1\), \(V\) is monic up to sign. At the positive exterior root \(\xi\) of \(U\), reciprocity of \(V\) would force \(2\xi^{j+\ell}=|P(\xi)|\le1+\xi^j\), which is impossible. Smyth’s theorem therefore gives \(M(V)\ge1.324717\ldots\). But the long exact prefix and two applications of Rouché’s theorem give \(M(V)\le e^{1/5}=1.221402\ldots\). This contradiction excludes the early second term. Each coefficient in the resulting constant-prefix window contributes at least \(1/4\) to the squared Hardy norm defining \(K\).

The surviving case has a further arithmetic restriction. If \(c\) is the constant prefix and \(2U+cU^*=z^kW\), then \(W\) has leading coefficient \(\pm3\), exactly one exterior root, and that root tends to \(1\) from above. The exact identity
\[
3U=2z^kW-cW^*
\]
forces **every coefficient of \(W^*\) below degree \(k\) to be divisible by three**, with \(k\ge\lfloor\lfloor N/1500\rfloor/50\rfloor\). Whether such tails can produce Salem numbers tending to \(1\) remains open.

---

## 223 · User

The proof is still not complete. Their boundary-derivative identity at z = 1 carries over exactly to the exponent-1 transfer T, which every Salem number has, and I checked it numerically to 38 digits on 266 examples (Lemma D below). It does not settle the exponent-1 case. There N is usually 2, and the identity then only says K ≥ δ. The tools they used for exponent 2 at seed limit 2 (constant-prefix windows, Smyth's bound, H² testing) need an integral Taylor prefix whose length grows. At exponent 1 the prefix has fixed length and its coefficients are only in (1/j)ℤ, so those tools have nothing to work on.

### 1. APPROACH REGISTRY

**Audit of the latest steps (from your message; I have not read the repository proofs):**

- **Derivative identity at 1, with the sum over interior roots:** confirmed independently, by my own derivation and numerical check (Lemma D), in the general non-monic form.
- **The (24/25)-norm bound, J/(h + 1) ≥ log(25/24)/48, Nℓ ≤ 2.3994, the Julia/Schwarz combination giving K/N ≥ 1/300000, and the Smyth-versus-Rouché step M(V) ≤ e^{1/5} < θ₀:** [NOT AUDITED].
- **The Smyth step:** its logic is consistent provided V is not ±V\*. Smyth's bound then applies, because a product of polynomials that are each reciprocal up to sign is itself reciprocal up to sign. The non-reciprocity argument (2ξ^{j+ℓ} ≤ 1 + ξ^j is impossible) looks right.

**Carrying their methods over to exponent 1:**

- **Derivative identity:** carries over (Lemma D).
- **Constant-prefix and Smyth arguments:** need an integral Taylor prefix of length → ∞. At exponent 1 the prefix length is h = N − 1, the first index where μ_k/j ≠ ν_k, and h is 1 in 227 of the 266 test seeds. The coefficients lie in (1/j)ℤ. [BLOCKED as j → ∞]
- **Julia/Schwarz combination for K:** needs N → ∞ in the same way. [BLOCKED]

### 2. STRONGEST RIGOROUS DERIVATION

**Lemma D (exact derivative identity, all levels).** Take a Boyd representation (z − 1)P_λ = zA − A\* with A Pisot, θ_A > 0, and A(0) = 1 − j. Let T and h be as in Lemma TR, and put N = h + 1. Let ξ be the unique exterior root of T, p = 1/ξ, and K = Σ\_{|β|<1, T(β)=0} (1 − |β|²)/|1 − β|². Then



&#x20; (1 + p)/(1 − p) = N + K − j·P_λ(1)/T(1),  where T(1) = j·f(2) − 2g(2).



*Proof.*

1. Put Q = z^N T − T\* = j(z − 1)P_λ, so Q′(1) = jP_λ(1).
2. Put Φ = z^N T/T\*. Then Φ(1) = 1, and Q′(1) = T(1)·(zΦ′/Φ)(1).
3. On the circle, T/T\* = c·H/b_p, where H is the Blaschke product over the interior roots of T. Hence (zΦ′/Φ)(1) = N + K − (1 + p)/(1 − p).
4. T(1) = jP_λ(1) + C(1), because z^h T = jP_λ + C. ∎

**Checked:** on 266 Pisot seeds (degrees 3–5, k = 1–3), the maximum error was 3.5·10⁻³⁸. For θ_A > 0 we always had ξ > 0 and T(1) < 0.



**Interlacer meaning.** In the genuine case, P_λ(1) = f(2) < 0 and T(1) < 0, so



&#x20; (ξ + 1)/(ξ − 1) = N + K − δ,  δ = j|f(2)|/(j|f(2)| + 2g(2)) > 0.

- δ < 1 if and only if g(2) > 0, that is, the largest root of g is below 2.
- ξ is the unique solution z > 1 of (g/jf)(z + 1/z) = z/(1 + z).
- The interior roots β are the other solutions of the same equation. So K is a Poisson-kernel sum over the solutions of a level-normalised resolvent equation.

**What it gives at N = 2 (generic).** The disk bound gives ξ ≤ λ + 1 + 1/λ, hence (ξ + 1)/(ξ − 1) ≥ 2 − o(1), hence K ≥ δ − o(1). This is a nontrivial constraint, but it does not force a contradiction for any level j.

### 3. THE EXACT OBSTRUCTION

The open case at exponent 1 is a sequence λ_i → 1 whose every Boyd representation has level j_i → ∞ and bounded N_i, typically N_i = 2. For such sequences:

- Lemma D holds with N = 2: (ξ + 1)/(ξ − 1) = 2 + K − δ, with ξ ∈ (1, 3.1].
- The Taylor coefficients of T/T\* lie in (1/j_i)ℤ.

Every exclusion mechanism in their exponent-2 analysis needs at least one of:

- (a) N → ∞, so that boundary contact forces ξ → 1 and a long integral prefix exists;
- (b) a bounded denominator, so that a first discrepancy has size ≥ 1/J.

At exponent 1 with j → ∞, neither holds. Closing the case therefore needs one of two things:

- **(M1′)** Show that small λ forces some Boyd representation with N ≥ N₀(λ) → ∞, i.e. an interlacer whose normalised moments match ν_k for many k. Their machinery would then apply in the non-monic form of Lemma D.
- **(M1)** Bound j directly.



Continue with your reductions. Let us be a bit more ambitious. I want to see clear gains and steps towards the complete resolution.

---

## 224 · Assistant

I’ll check the exponent-one transfer against the repository definitions, then test whether choosing the interlacer can force a growing prefix and what that costs in its level \(j\).

---

## 225 · Assistant

I found a construction for exponent one. It gives a genuine Boyd representation with \(N\) of order \((\log\lambda)^{-2/3}\) and a second Taylor window with denominator two. A separate endpoint estimate gives the same order as an upper bound for \(N\) at large level.

---

