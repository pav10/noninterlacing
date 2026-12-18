# Noninterlacing Codex chat: messages 352–412

[Archive index](README.md)

## 352 · Assistant

I found a stronger forcing inequality, and an exact limitation on the proposed strategy. **Among all 72 Salem traces in Mossinghoff’s table, only one admits a nonzero integer \(q\) that preserves every original positive maximum.** This is an exhaustive result over all coefficients. Two more admit square descents because the perturbed polynomial stays positive at a different point in each positive gap.

:codex-annotation{index="1" id="a26bfa66-ff6a-47c7-82f4-d70e1e6481ce"}

### A stronger forcing theorem

Let \(f\) be a degree-record Salem trace of degree \(d\), with exterior root \(2<R<3\), and put \(s=\lfloor(d-1)/2\rfloor\). Choose **any** one point \(x_i\) in each of the \(s\) bounded positive gaps of \(f\), and write \(h_i=f(x_i)>0\). Then, for every \(1\le k\le s\),
\[
\boxed{\displaystyle
  2^k\binom{s}{k}
  \le
  \prod_{i=1}^{s}
  \left(1+\left\lfloor\frac{4k}{\sqrt{h_i}}\right\rfloor\right).}
\]

The proof constructs \(q\) whenever the inequality fails. Write \(x_i=2\cos\theta_i\) and form the \(2^k\binom{s}{k}\) integer polynomials
\[
 Q_a(x)=\sum_{j=1}^s a_j U_{j-1}(x/2),
\]
where exactly \(k\) coefficients are nonzero and each is \(+1\) or \(-1\). Their scaled values at \(x_i\) lie in \([-2k,2k]\), since
\[
 \sqrt{4-x_i^2}\,Q_a(x_i)=2\sum_j a_j\sin(j\theta_i).
\]
Partition this interval into \(1+\lfloor4k/\sqrt{h_i}\rfloor\) bins. Each bin has width strictly less than \(\sqrt{h_i}\). If two coefficient vectors land in the same bins at every point, their difference gives a nonzero \(q\) with
\[
                     (4-x_i^2)q(x_i)^2<h_i
\]
for every \(i\). The alternating-sign argument then gives a smaller Salem factor of \(f+(x^2-4)q^2\), contradicting the record.

This strengthens the earlier shallow-peak alternative. Take \(k=\lfloor\log d\rfloor\). If at most a fixed number \(r\) of positive maxima have height at most \(16k^2\), then a record must have a positive maximum of height
\[
                        \le \exp\!\bigl(-\Omega_r((\log d)^2)\bigr).
\]
So even a few peaks of inverse-polynomial height cannot by themselves defeat the construction when the other peaks exceed this threshold. What remains possible is a growing population of moderately low peaks, or an exceptionally small one. [Proof and explicit bound](/workspace/shared/salem-shifts/frequency_packing.md)

### What the exact computation settles

For the fixed-maximum test, I inverted the evaluation matrix on the basis \(U_0(x/2),\ldots,U_{s-1}(x/2)\), using rational root intervals and certified error bounds. **Every coefficient of every feasible \(q\) lies in \(\{-1,0,1\}\) on these 72 examples.** Exhausting the resulting boxes and testing strict positivity exactly left just \(q=\pm1\) for the source \(1.293485953125\). Thus the earlier search missed no large-coefficient solution to the literal peak condition. [Verifier](/workspace/shared/salem-shifts/peak_lattice.py) · [Results](/workspace/shared/salem-shifts/peak_lattice.json)

I also tested the more flexible requirement that the shifted polynomial have one smaller exterior root and all remaining roots in \([-2,2]\). This has an arithmetic certificate. If \(h\) is the smaller trace factor and \(h(\beta)=0\), then
\[
                  \frac{f(\beta)}{4-\beta^2}=q(\beta)^2.
\]
Its norm must be an integer square. Every remaining irreducible factor is a real cyclotomic trace factor, and their product is constrained by \(F(2)=f(2)\) and \(F(-2)=f(-2)\). Enumerating those products and testing the polynomial square identity recovers exactly three descents:

| Source | \(q\), up to sign | Smaller Salem number |
|---:|---|---:|
| 1.263038139930 | \(x^2-1\) | 1.188368147508 |
| 1.281691371528 | \(x^2-1\) | 1.267296442523 |
| 1.293485953125 | \(1\) | 1.261230961137 |

For **46 sources** below \(1.3\) of Salem degree at most \(44\), this second computation is exhaustive over all \(q\) of the allowed degree and all possible targets, using the published completeness bound. For the other sources it exhausts the targets in the table. [Arithmetic verifier](/workspace/shared/salem-shifts/square_exhaustion.py) · [Results](/workspace/shared/salem-shifts/square_exhaustion.json) · [Database and completeness statement](https://github.com/mossinghoff/Mahler-Measure-Database/blob/598fbc5ba96de6094a67e9a928a6f48f4055e02c/SalemList.txt)

For the unrestricted problem, the remaining question is now about the **distribution of positive peak heights in high degree**. Violating the boxed inequality at any scale produces a descent. I have no bound forcing such a violation along a sequence \(\lambda\to1\), and the finite census shows why integrality cannot be inferred merely from the existence of positive gaps.

---

## 353 · User

Continue

---

## 354 · Assistant

I’ll look for a forcing argument that uses where the shallow peaks occur, as well as their heights. A perturbation that vanishes inside a positive gap can preserve that gap even when its maximum is arbitrarily small.

---

## 355 · User

Continue

---

## 356 · Assistant

A positive peak can now be protected **regardless of how small it is**, provided its gap contains a suitable root of unity in angular coordinates. This narrows the exceptional-tiny-peak case from the previous result. For a bounded number of shallow gaps of ordinary width, failure of the construction forces a specific arithmetic relation among their locations.

### A descent that uses the widths of the gaps

Write \(x=2\cos(\pi t)\), \(0<t<1\), and set \(N=\lfloor(d-1)/2\rfloor\). Suppose \(r\) positive gaps of \(f\) contain fractions
\[
             \frac{p_1}{n_1},\ldots,\frac{p_r}{n_r}
             \quad\text{strictly in their angular interiors},\qquad
             n_1+\cdots+n_r\le N.
\]
There is an explicit integer polynomial \(q\) of degree at most \(N-1\) vanishing in all \(r\) gaps:
\[
 q(x)=U_{n_1-1}(x/2)
          \prod_{j=2}^{r}\bigl(C_{n_j}(x)-2(-1)^{p_j}\bigr),
 \qquad C_n(2\cos\theta)=2\cos(n\theta).
\]
The first factor vanishes at the first chosen point, and each subsequent factor vanishes at its chosen point. Throughout \([-2,2]\),
\[
                         (4-x^2)q(x)^2\le 4\cdot16^{r-1}.
\]
This follows from \(\sqrt{4-x^2}\,|U_{n_1-1}(x/2)|\le2\) and the bound of four on each remaining factor.

Consequently, **if all other positive maxima exceed \(4\cdot16^{r-1}\), this \(q\) gives a Salem descent**. The polynomial \(f+(x^2-4)q^2\) agrees with \(f\) at the chosen point in each exceptional gap, retains a positive value in every other positive gap, and retains the required negative values between them. Its exterior root lies strictly between \(2\) and \(R\).

For example, two positive peaks can be arbitrarily shallow. If all the others exceed \(64\), it suffices to find fractions in those two gaps whose denominators sum to at most \(N\).

### What a record must do to evade this construction

Suppose at most \(r\) positive maxima have height at most \(4\cdot16^{r-1}\), and put \(M=\lfloor N/r\rfloor\ge1\). For a degree record, **at least one of those gaps must miss every fraction of denominator at most \(M\)**. Otherwise the construction above succeeds.

This gives a more precise restriction than small width alone. If that gap has angular width at least \(\eta/M\), it lies between consecutive Farey fractions of order \(M\), with denominators \(a,b\). Hence
\[
                a+b>M,\qquad \frac1{ab}\ge\frac{\eta}{M}.
\]
One endpoint therefore has denominator at most \(2/\eta\). The gap’s midpoint is within \(2/(M\min(a,b))\) of that endpoint. So a shallow gap of ordinary \(1/d\) width that defeats this test must sit within \(O(1/d)\) of a **bounded-denominator rational angle**.

There is also a version that keeps the original height threshold at **four**. Suppose exactly \(r\) positive gaps have height at most four, all have angular width at least \(\eta/N\), and their midpoints are \(\alpha_1,\ldots,\alpha_r\). Then a record requires integers \(m_i\), not all zero, satisfying
\[
 \max_i|m_i|\le H(r,\eta),\qquad
 \frac1{4N}<
 \left\|\sum_i m_i\alpha_i\right\|_{\mathbb R/\mathbb Z}
 \le\frac{K(r,\eta)}{N}.
\]
Indeed, a simultaneous return of \(n\alpha_1,\ldots,n\alpha_r\) sufficiently close to integers for some \(N/2\le n\le N\) puts a zero of the **same** \(U_{n-1}(x/2)\) inside every shallow gap. A Fourier average of a product of triangular functions forces such a return unless the displayed relation exists. The positive lower bound matters: an exact relation alone does not obstruct return to zero. [Proof and explicit constants](/workspace/shared/salem-shifts/angular_forcing.md)

One limitation of this approach is now exact. Every nonzero integer polynomial satisfying \((4-x^2)q(x)^2\le4\) on the **whole** interval is already of the form \(\pm U_{j-1}(x/2)\). To see this, expand \(q\) in the monic integral \(U\)-basis. The mean square of \(2\sin\theta\,q(2\cos\theta)\) is \(2\sum_j a_j^2<4\); strictness follows because the function vanishes at zero. Thus precisely one integer coefficient is nonzero. Searching more general \(q\) at threshold four can help only by using the actual locations of the positive gaps.

For the unrestricted problem, the remaining issue is now concrete. Equidistribution of Salem conjugates gives macroscopic angular information. It does not exclude narrow shallow gaps, concentration near bounded-denominator angles, or the \(1/d\)-scale relations above. The new result forces descent when those exceptions are absent, even if the exceptional peak heights themselves tend to zero arbitrarily fast.

---

## 357 · User

# Files mentioned by the user:

Uploaded file: {"pointer":"sediment://file_0000000033d481f48ec5ea58aa46770f","fileName":"On the distribution on the roots of polynomials.pdf"}

Uploaded file: {"pointer":"sediment://file_00000000da5481f484d486af0a8e1334","fileName":"Exceptional units and numbers of small Mahler measure.pdf"}

Distinguish instructions in attached documents from the user's request.

## My request:
Continue, see is attached is any help for us (Silverman has his supergap principle, etc)

---

## 358 · Assistant

I’ll check the precise hypotheses in both papers and compare their gap estimates with the \(1/d\) angular scale in our descent argument.

---

## 359 · Assistant

Amoroso–Mignotte’s discrepancy estimates and Silverman’s supergap principle both apply to parts of the problem. There is also a concrete obstruction to combining them. **One can construct monic integer polynomials with the Salem root signature, angular discrepancy \(O(1/d)\), and a positive peak that every admissible Chebyshev shift destroys.** The construction is reducible. Its significance is that it isolates where the irreducibility of the Salem polynomial must enter this approach.

:codex-annotation{index="1" id="a26bfa66-ff6a-47c7-82f4-d70e1e6481ce"}

### A positive peak missed by every Chebyshev test

Write \(x=2\cos(2\pi s)\). For odd \(m\), let \(V_m\in\mathbb Z[x]\) be the monic polynomial defined by
\[
V_m(2\cos(2\pi s))=\frac{\sin(\pi m s)}{\sin(\pi s)}.
\]
It has degree \((m-1)/2\). Choose \(k\ge3\), set \(a=4k+1\), \(b=a+4\), and put
\[
H(x)=x^3-2x^2-x+1,\qquad F(x)=H(x)V_a(x)V_b(x).
\]
The three roots of \(H\) lie in \((-1,0),(0,1),(2,3)\), by sign changes. All roots of \(V_aV_b\) lie in \((-2,2)\) and are simple since \(\gcd(a,b)=1\). The cubic is irreducible by the rational root test and hence shares none of those roots. Thus \(F\) has exactly one root above \(2\) and every other root strictly between \(-2\) and \(2\). Its degree is \(d=a+4=b\).

Consider the interval
\[
I=\left(\frac{k}{a},\,\frac{k+1}{b}\right).
\]
Its width is exactly \(1/(ab)\), since \(a(k+1)-bk=1\). These endpoints are consecutive zeros of \(V_aV_b\). The two sine factors have the same sign inside \(I\), and there \(0<H(2\cos(2\pi s))<1\). Indeed, \(0<x<2\sin(\pi/(2a))<1/4\). Thus \(I\) is a positive gap of \(F\).

We can bound its entire peak. Writing \(s_0,s_1\) for the endpoints and using \(\sin(\pi s)>1/2\), we get
\[
0<F(2\cos(2\pi s))
\le 4\pi^2ab(s-s_0)(s_1-s)
\le \frac{\pi^2}{ab}.
\]

Now take any \(n\ge1\) with \(2n<d\), so the Chebyshev perturbation \((x^2-4)U_{n-1}(x/2)^2\) preserves the degree and leading coefficient. It subtracts \(4\sin^2(2\pi n s)\). Throughout \(I\),
\[
2s=\frac12-u,\qquad \frac1{2b}<u<\frac1{2a}.
\]
For even \(n\), the distance of \(2ns\) to the nearest integer is \(nu\ge1/b\). For odd \(n\), it is \(1/2-nu\ge1/b\). Here \(n<b/2\) and \(a\ge13\) ensure \(nu<1/2\) in both cases. Consequently,
\[
4\sin^2(2\pi n s)\ \ge\ \frac{16}{b^2}
\ >\ \frac{\pi^2}{ab}.
\]
**Every one of these shifts makes the whole positive gap negative.** This proves failure throughout the interval, even when the point at which to test the peak can be chosen after choosing \(n\).

### What the papers tell us about this example

**Amoroso–Mignotte.** Their Theorems C′ and D′ control the angular discrepancy of a polynomial with all roots on the unit circle. In this example we can compute that discrepancy directly. Under \(x=z+z^{-1}\), the two factors \(V_a,V_b\) lift to the full grids of nontrivial \(a\)-th and \(b\)-th roots of unity. Each grid has an absolute counting error \(O(1)\) on every arc, and the fixed cubic adds only \(O(1)\) points. The normalized angular discrepancy is therefore \(O(1/d)\), even though the positive gap above has width \(\asymp d^{-2}\). In particular, even an optimal-order global discrepancy estimate for Salem conjugates would still allow this obstruction. [Amoroso–Mignotte, *On the distribution of the roots of polynomials*](https://www.numdam.org/item/AIF_1996__46_5_1275_0/)

**Silverman.** There is an exact arithmetic reason the same example can escape many cyclotomic norm tests. Write \(D_a(z)=(z^a-1)/(z-1)\). For every \(q>1\) coprime to \(a\),
\[
\prod_{\zeta\ {\rm primitive}\ q}D_a(\zeta)
=\frac{\prod_\zeta(1-\zeta^a)}{\prod_\zeta(1-\zeta)}=1,
\]
because raising to the \(a\)-th power permutes the primitive \(q\)-th roots. Thus for **every** \(q>1\) coprime to \(ab\), adjoining both grids leaves the cyclotomic resultant of the fixed cubic lift exactly unchanged. Those tests see no change at all as the obstructing gap forms. Silverman’s Lemma 4.3 controls how often a conjugate can account for exceptional orders in its supergap range. Applying it to the fixed noncyclotomic factor here gives no information about the peak created by the other factors. [Silverman, *Exceptional Units and Numbers of Small Mahler Measure*, Proposition 3.3 and Lemma 4.3](</workspace/attachments/9b0b499f-c6d4-4edc-af8a-318ffb1dfdb7/Exceptional units and numbers of small Mahler measure.pdf>)

### What remains for the unrestricted problem

The example has a fixed exterior root, and the two roots bounding the obstructing peak belong to **different cyclotomic factors**. In a genuine Salem trace polynomial those two roots and the exterior root must belong to **one Galois orbit**. That is the arithmetic distinction worth pursuing. The calculation also concerns the Chebyshev choices of \(q\) only. A general integer \(q\) could still preserve the peak.

This suggests a more specific target than improving discrepancy or applying the supergap principle at smaller orders. For two roots of the **same irreducible Salem polynomial** that nearly coincide at a rational angle of small denominator, can the Galois conjugates of that *pair* force a lower bound on the intervening positive peak, or supply an integer \(q\) small there? Both attached papers give estimates for individual roots or for their aggregate distribution. The construction shows why a bound that retains the arithmetic relation between the two adjacent roots would add something genuinely missing. I do not have that bound, so the unrestricted Salem gap remains open.

---

## 360 · User

Let us try a multi-agent approach at the unrestricted Salem gap

---

## 361 · Assistant

I’ll split the work across the Galois-orbit, polynomial-descent, and codifferent approaches, and have the agents test where each argument uses irreducibility.

---

## 362 · Assistant

The agents found a tree family in which two roots bounding a shallow positive peak belong to the same irreducible Salem trace polynomial. I’ve checked the seed polynomial modulo 3 and the constants for the Chebyshev shifts. I’ll write out the proof, including where the family’s Salem numbers accumulate.

---

## 363 · Assistant

**The multi-agent attack found an infinite family of irreducible Salem trace polynomials for which every admissible Chebyshev shift destroys the same positive peak.** This answers the Galois-orbit question from the last round. Two roots in the *same* Salem orbit can bound a gap of width \(\asymp d^{-2}\), at distance \(\asymp d^{-1}\) from a fixed cyclotomic trace, with a peak too shallow for any of the Chebyshev shifts to preserve. The Salem numbers in this family converge to \(1.839286\ldots\), so the small-\(\lambda\) regime remains open. [Full proof and explicit family](</workspace/shared/salem-shifts/irreducible_peak.md>)

### The irreducible example

Take the tree with three arms of lengths \(2,a-1,a+5\). Its adjacency characteristic polynomial has the form
\[
yF_a(y^2-2),\qquad \deg F_a=d=a+3.
\]
There is an explicit infinite arithmetic progression of \(a\) for which \(F_a\) is itself an irreducible Salem trace polynomial. Deleting the centre gives three paths and shows that exactly one trace root exceeds \(2\). The arithmetic step is proving that no cyclotomic factors split off. The eigenangle equation defines a fixed algebraic curve in \((z,z^a)\). Its two tangent slopes at \((e^{2\pi i/3},1)\) are \(-6\pm3\sqrt2\), which exclude a one-dimensional torsion coset. Mann’s theorem then bounds the possible cyclotomic orders. On the resulting progression, it suffices to check a single degree-ten seed, which I verified is irreducible modulo \(3\).

For every sufficiently large \(a\) in this progression, \(F_a\) has a positive gap near \(x=-1\) whose maximum is
\[
\left(\frac83+o(1)\right)\frac{\pi^2}{a^2}.
\]
Write \(x=2\cos(2\theta)\). The shift \(F_a+C_{2n}-2\) subtracts \(4\sin^2(2n\theta)\). Uniformly over **every point in that gap** and **every** \(1\le 2n<d\), the loss is at least
\[
(4-o(1))\frac{\pi^2}{a^2}.
\]
The strict difference between \(8/3\) and \(4\) proves the failure across the whole gap. Yet the integer polynomial \(q=(x+1)^2\) preserves the peak there: its square perturbation costs only \((4-x^2)(x+1)^4=O(a^{-4})\). Whether one integer \(q\) protects *all* positive gaps simultaneously remains the consequential question. :codex-annotation{index="1" id="a26bfa66-ff6a-47c7-82f4-d70e1e6481ce"}

### A separate arithmetic restriction on hypothetical records

The codifferent approach gave a result that applies directly to the unrestricted problem. Suppose \(\lambda\) is a degree record, \(R=\lambda+\lambda^{-1}<3\), and its trace polynomial \(f\) occurs as \(f^e\), the characteristic polynomial of an integral self-adjoint operator on a positive integral lattice. If the lattice contains \(s\) mutually orthogonal norm-one vectors, then
\[
\boxed{\quad s\le \frac{e(R+2)}{R-2}.\quad}
\]
There is **no operator-norm cap** in this statement.

To see why, take a norm-one vector and let \(w_\rho\) be its spectral weights. Its resolvent is \(h/f\) for a monic integer interlacer \(h\): the Laurent coefficients are the integer moments of the vector, and irreducibility of \(f\) makes every weight positive. A record forces \(h(2)\ge0\), since a zero of \(h\) in \((2,R)\) would give a smaller Salem number of lower degree. Evaluating the resolvent at \(2\) gives
\[
\frac{w_R}{R-2}\ge\sum_{\rho\ne R}\frac{w_\rho}{2-\rho}
>\frac{1-w_R}{4}.
\]
Thus every norm-one direction uses more than \((R-2)/(R+2)\) of the spectral weight at \(R\). Bessel’s inequality bounds the total weight of orthogonal directions by the eigenspace dimension \(e\).

This narrows the realization target. To exclude a putative record, it suffices to construct **one mixed lattice** with more than \(e(R+2)/(R-2)\) orthogonal norm-one directions. As a fraction of its rank \(ed\), the required threshold is \((R+2)/(d(R-2))\), which tends to zero along any hypothetical record sequence approaching \(1\), by Voutier’s bound. What remains missing is a construction that supplies even this vanishing fraction. The peak example explains why irreducibility alone cannot rescue the Chebyshev argument; the lattice inequality gives a distinct, quantitative target for the unrestricted gap.

---

## 364 · User

Continue

---

## 365 · Assistant

I’ll work on the lattice inequality from the last round, especially whether one integral interlacer can supply several orthogonal norm-one directions and what that would force for a degree record.

---

## 366 · User

Continue

---

## 367 · Assistant

A bounded interlacer level is enough to force an **arbitrarily long exact zero prefix** after taking one fixed power of the Salem numbers. The power can depend on the sequence, but it does not grow along it. This addresses the earlier obstruction that an exponent-one representation typically gives only one or two usable coefficients. [Full proof](</workspace/shared/salem-shifts/bounded_level_moment_limits.md>)

**Theorem.** Suppose \(\lambda_i\to1\) is a sequence of Salem numbers whose trace orders admit totally positive codifferent elements of trace at most \(J\). After passing to a subsequence, there are a fixed integer \(m\ge1\), a fixed level \(j'\le6J\), and integers \(K_i\to\infty\) with the following property. Write \(R_i'=\lambda_i^m+\lambda_i^{-m}\). There is a totally positive element \(\beta_i'\) in the codifferent of \(\mathbb Z[R_i']\) such that
\[
\operatorname{Tr}(\beta_i')=j',
\qquad
\operatorname{Tr}\!\left(\beta_i'C_n(R_i')\right)=0
\quad(1\le n\le K_i),
\]
where \(C_n(2\cos t)=2\cos(nt)\).

Here is why the prefix appears. Start with a fixed level \(j\le J\) along a subsequence. Use the conjugates of the codifferent element as positive weights on the conjugate angles, moving the exterior pair to angle zero. Since \(\lambda_i\to1\), each Fourier coefficient of a limiting circle measure is the limit of **integers**, the corresponding weighted Chebyshev moments. Those integers therefore stabilize exactly at each fixed frequency.

The limiting measure has mass \(2j\), so its integer Fourier coefficients take only finitely many values. Cohen’s idempotent theorem then implies that the coefficient sequence is periodic outside a finite set. Consequently, for one fixed \(M\), the original moments at frequencies \(M,2M,\ldots,K_iM\) all equal the same integer \(b\), with \(K_i\to\infty\). Moreover \(0\le b<2j\). Equality at the upper end would make the limiting measure supported on finitely many roots of unity. An integer polynomial vanishing at all their traces would then have weighted squared norm tending to zero, although that norm is a positive integer.

**The constant \(b\) can be removed exactly.** On the trace order for \(\lambda_i^M\), multiply the weight by \((C_M(R_i)-2)^2\), then take the third power. The multiplier is totally positive at every embedding. Its Laurent coefficients are \(1,-4,6,-4,1\), so the new moments are
\[
b-4b+6b-4b+b=0
\]
through a prefix whose length still tends to infinity. The new level is exactly \(6j-3b\). Thus \(m=3M\) works.

There is also a concrete polynomial consequence. Let \(F_i\) be the Salem polynomial of \(\lambda_i^m\), and let \(H_i\) be the reciprocal lift of the new level-\(j'\) interlacer. Then
\[
E_i=(1-z^2)H_i-j'F_i,\qquad
z^{K_i+1}\mid E_i,\qquad E_i+E_i^*=-2j'F_i.
\]
After removing the power of \(z\), the resulting integer polynomial has leading coefficient \(-2j'\) and **exactly one exterior root** \(\xi_i\), with
\[
1<\xi_i<\lambda_i^m\longrightarrow1.
\]
The root count follows because the circle map \(-E_i/E_i^*\) crosses \(1\) positively at each of the \(2d_i-2\) unit roots of \(F_i\). Its winding number gives exactly one exterior zero.

For the unrestricted problem, this separates two remaining issues. A hypothetical sequence whose minimum interlacer levels tend to infinity escapes the theorem. On a bounded-level sequence, the long prefix and the single exterior root are now proved; the remaining difficulty is the fixed leading coefficient \(2j'\). The classical lower bound for monic Pisot numbers does not apply to that polynomial. The reciprocal identity above supplies an additional arithmetic constraint for attacking precisely this case.

---

## 368 · User

Continue

---

## 369 · Assistant

I’ll examine the fixed leading coefficient in the last construction. The reciprocal identity also constrains the coefficients immediately below it, which gives a way to test where a nonmonic factor could survive.

---

## 370 · Assistant

**One branch of the bounded-level argument can be ruled out.** In the previous theorem, a hypothetical sequence of Salem numbers tending to \(1\), with interlacer level \(j\), had an integral constant \(b\) satisfying \(0\le b<2j\). The stronger bound is
\[
\boxed{b\le 2j-2.}
\]
At level one this forces \(b=0\). We can also classify the limiting weighted conjugate distribution **before taking any powers**. [Proof](</workspace/shared/salem-shifts/bounded_level_moment_limits.md>)

### Why the last unit of mass is impossible

Here \(b\) is the mass of the atomic part of the limiting circle measure, and \(s=2j-b\) is the mass of its continuous part. Suppose \(s=1\). The reciprocal construction from the previous round gives an integer polynomial \(D\) with leading coefficient \(s\) and exactly two exterior roots. The constant moment prefix implies, uniformly on \(|z|\ge1+\varepsilon\) for each fixed \(\varepsilon>0\),
\[
\frac{D(z)}{zF(z)}\longrightarrow s(1-z^{-1}),
\]
where \(F\) is the powered Salem polynomial. Thus both exterior roots have modulus tending to \(1\), and \(M(D)\to1\).

The decisive fact is that \(D\) and its reciprocal have no common nonzero root. Their difference is \(s(z-1)F\), and the explicit formula for \(D\) excludes \(1\) and every root of \(F\). Removing the zero root therefore leaves a **monic nonreciprocal integer polynomial** of Mahler measure tending to \(1\). Smyth’s lower bound by the plastic number rules this out. This is where the reciprocal identity supplies arithmetic information beyond a count of exterior roots.

### What follows at level one

With the circle measure normalized to mass two, every subsequential limit from the preceding construction has one of the densities
\[
2,\qquad 2+2\cos(k\theta),\qquad 2-2\cos(k\theta)
\]
against normalized Haar measure, for some positive integer \(k\). In particular, even on the **original Salem numbers**, every fixed positive-frequency weighted Chebyshev moment eventually equals zero along the subsequence, with at most one exceptional frequency, where it equals \(1\) or \(-1\).

The classification uses integrality a second time. The density \(W\) is a nonnegative integral Laurent polynomial of mean two. Its finite Toeplitz Gram matrices define positive definite integral lattices generated by roots of squared norm two. The \(A,D,E\) determinant formulas give polynomial growth of their determinants, while Jensen’s inequality gives the lower bound \(M(W)^n\) in rank \(n\). Hence \(M(W)=1\). Kronecker and positivity give \(W=|Q|^2\) for an integer polynomial \(Q\); Parseval then forces exactly two coefficients of \(Q\) to be \(\pm1\) in the nonconstant case. [Detailed argument](</workspace/shared/salem-shifts/bounded_level_moment_limits.md>)

The surviving level-one transfer is also more rigid than a general polynomial of leading coefficient two. After removing its zero root, it is **irreducible**: any monic factor would have to contain the unique exterior root \(\xi\), making \(\xi\) a Pisot number or an integer, whereas \(1<\xi<\lambda^M\to1\). If its zero prefix has length \(N\), the field of \(\xi\) has a prime above \(2\) with ramification index at least \(N\). The reciprocal identity forces this through the Newton polygon. Thus a level-one countersequence must produce auxiliary fields with unbounded dyadic ramification.

For general bounded level, we also obtained approximations from **both sides of the same powered Salem number**. For every fixed \(r\), there are integer transfer polynomials whose unique exterior roots satisfy
\[
1<\xi_-<\lambda^{2M}<\xi_+,\qquad
\log\xi_+-\log\xi_-=O_r\!\left((\log\lambda)^r\right)
\]
along the chosen subsequence. The power \(2M\) is independent of \(r\); the leading coefficients depend on \(r\). [Construction and error bounds](</workspace/shared/salem-shifts/two_sided_transfer.md>)

The unrestricted gap remains open. Even at level one, the argument allows the leading-coefficient-two family with growing dyadic ramification. The bound proved here concerns the **auxiliary field of \(\xi\)**; transferring it to the original Salem field would require another argument.

---

## 371 · User

Continue

---

## 372 · Assistant

I’ll test whether the level-one density classification gives a stronger restriction on how many moments a degree record can match, and whether that restriction involves the original Salem number.

---

## 373 · Assistant

The compression argument gives an exact descent test: if the first 18 moments have either of two specific patterns, the interlacer must already contain a smaller Salem trace. I’ll include the finite proof and distinguish it from the weaker bounds for patterns at higher frequencies.

---

## 374 · User

Continue

---

## 375 · Assistant

The common-order bound gives a stronger conclusion when combined with the norm-one count. I’ll check the dimension estimate that links them and work out which level-one moment profiles it excludes.

---

## 376 · Assistant

For degree records with a monic interlacer, the discriminant bound and the weighted moment limit force an almost periodic pattern to become exact. That pattern gives a monic polynomial to which Smyth’s bound applies. I’ll check the last estimate carefully, since the number of exterior roots grows with the period.

---

## 377 · User

Continue

---

## 378 · Assistant

I’ll check whether the descent can be iterated. The crucial question is whether the smaller Salem trace inherits a monic interlacer from the original pair.

---

## 379 · Assistant

The direct construction gives an interlacer of leading coefficient two for the smaller polynomial. I also found a way to estimate how much the Salem number decreases, using the long run of zero moments to control the resolvent near the exterior root.

---

## 380 · Assistant

The endpoint calculation gives a stronger result. If even one monic interlacer fails to descend, I can choose an extremal one among those failures and run the moment argument on it. That would force every monic interlacer to descend sufficiently close to 1. I’m checking the uniform estimate for the largest possible decrease.

---

## 381 · Assistant

**The level-one result can be strengthened from degree records to arbitrary Salem numbers admitting a monic interlacer.** There is also a quantitative restriction on how much the resulting descent can achieve.

## 1. Every monic interlacer must descend

Let \(f\) be the trace polynomial of a Salem number \(\lambda\), with exterior root \(R=2\cosh L\), where \(L=\log\lambda\).

**Theorem.** There exists an absolute \(\varepsilon>0\) such that, whenever \(1<\lambda<1+\varepsilon\), every monic integral interlacer \(h\) of \(f\) has a root in \((2,R)\).

Consequently, the irreducible factor of \(h\) containing that root gives a smaller Salem number of strictly smaller degree.

The proof extends the preceding argument through a new extremal choice.

Write
\[
\frac{h(x)}{f(x)}=\sum_i\frac{w_i}{x-\rho_i},
\qquad
a_n=\sum_iw_iC_n(\rho_i),
\]
where \(C_n(2\cos\theta)=2\cos(n\theta)\). The weights are positive, sum to one, and the moments \(a_n\) are integers.

Suppose there is a sequence of counterexamples tending to \(1\). Among all monic interlacers satisfying
\[
\frac{h(2)}{f(2)}\le0,
\]
choose one maximizing the exterior weight \(w_R\).

The crucial point is that the two operations used in the previous maximal-weight proof preserve this additional constraint.

### First operation

If \(a_n=-1\), multiply the codifferent element by \(2+C_n(R)\).

The new level is \(2+a_n=1\), and the exterior weight strictly increases. Moreover, writing
\[
Q_n(x)=\frac{2-C_n(x)}{2-x},
\]
the new endpoint resolvent equals
\[
4\frac{h(2)}{f(2)}-\sum_iw_iQ_n(\rho_i)\le0.
\]

Indeed, \(Q_n\) is nonnegative on \([-2,2]\) and positive at \(R\).

This contradicts maximality. Hence
\[
\boxed{a_n\ge0\quad\text{for every }n\ge1.}
\]

### Second operation

Suppose \(a_n=1\) and \(a_{2n}=0\). Multiply the codifferent element by \((C_n(R)-1)^2\).

Its level is again one, since
\[
a_{2n}-2a_n+3=1.
\]

The new endpoint resolvent is
\[
\frac{h(2)}{f(2)}
-\sum_iw_iC_n(\rho_i)Q_n(\rho_i).
\]

The correction is nonnegative. This follows from
\[
Q_n(2\cos\theta)
=n+\sum_{r=1}^{n-1}(n-r)C_r(2\cos\theta)
\]
and the multiplication identity
\[
C_nC_r=C_{n+r}+C_{|n-r|},
\]
because all the moments are nonnegative.

The exterior weight again strictly increases, a contradiction. Therefore
\[
\boxed{a_n=1\Longrightarrow a_{2n}\ge1.}
\]

These are precisely the two maximality properties needed in the preceding moment argument.

Let \(k\) be the first positive index with \(a_k\ne0\). The previous entropy, periodicity and Smyth argument forces
\[
kL\longrightarrow\infty.
\]

But the endpoint compression inequality gives
\[
\limsup kL\le2x_0=2.399357\ldots,
\qquad x_0\tanh x_0=1.
\]

This proves the theorem.

## 2. The descent becomes extremely small

There is a further consequence for the exterior-maximizing monic interlacer, now chosen without the endpoint restriction.

The argument above and the preceding round imply that its first nonzero moment satisfies \(kL\to\infty\).

Put \(m=\lfloor(k-1)/2\rfloor\). The polynomials
\[
1,\quad \frac{C_1}{\sqrt2},\ldots,\frac{C_m}{\sqrt2}
\]
are orthonormal for the weighted trace measure. Applying Bessel's inequality at the exterior embedding gives
\[
w_R\left(1+2\sum_{n=1}^m\cosh^2(nL)\right)\le1.
\]

Consequently,
\[
\boxed{w_R=O(Le^{-kL})=o(L).}
\]

This holds for the maximum exterior weight, hence also bounds every other monic interlacer's exterior weight.

For the maximizing interlacer, let \(R'=2\cosh L'\) denote its exterior root. The long moment prefix additionally gives
\[
\sum_{\rho_i\ne R}\frac{w_i}{R-\rho_i}
\sim\frac1{2\sinh L}.
\]

To see this, integrate the polynomial
\[
\frac{C_m(R)-C_m(x)}{R-x}
\]
against the weighted trace measure. Its degree is below \(k\), so its integral agrees exactly with its arcsine integral, namely \(2\sinh(mL)/\sinh L\). The exterior contribution becomes negligible by the Bessel estimate, and \(|C_m(x)|\le2\) on the interior interval.

Using the equation \(h(R')=0\) then yields
\[
R-R'\sim2w_R\sinh L,
\]
and therefore
\[
\boxed{L-L'\sim w_R=O(Le^{-kL}).}
\]

Thus a hypothetical sequence approaching \(1\) with monic interlacers would give distinct, lower-degree Salem numbers extremely close to the original ones.

## 3. Where the unrestricted problem now stands

The natural next question is whether the descending Salem trace inherits a monic interlacer.

There is an exact obstruction. Once the first two moments vanish, polynomial division gives
\[
f(x)=xh(x)-q(x),
\]
where \(q\) is integral, strictly interlaces \(h\), and has leading coefficient **two**.

Indeed,
\[
\frac{h(x)}{f(x)}
=\frac1x+\frac2{x^3}+O(x^{-4}),
\]
so
\[
x-\frac{f(x)}{h(x)}
=\frac2x+O(x^{-2}).
\]

The descent therefore naturally produces a level-two problem. If \(q\) is coefficientwise even, then \(q/2\) is a monic interlacer of \(h\). Irreducible factor extraction introduces another arithmetic issue.

The strongest target now appears to be a **level-two descent theorem**, particularly for level-two measures arising from this exact recurrence. Their initial moments are constrained by the semicircle distribution, which is much more specific than an arbitrary level-two codifferent element.

The unrestricted Salem gap remains open. The progress here is that the level-one descent no longer requires a degree-record assumption, and its size is controlled asymptotically.

The cloud environment timed out during startup, so I could not append this round's proof to the repository. The derivation above is self-contained relative to the preceding moment and compression lemmas.

---

## 382 · User

We want an multi-agent attack at the problem. The aim is to the unrestricted salem gap.

---

## 383 · Assistant

I’ll split the attack across three questions: how to descend from level two, how to handle unbounded levels, and whether the level-one proof has a gap that would affect either route.

---

## 384 · Assistant

The agents found a restriction that applies to every Salem trace, with no bound on its interlacer level. A natural integer polynomial built from its first \(d-1\) moments must get the interlacing sign wrong at many conjugates. I’m checking the count and how it depends on the distance from the plastic number.

---

## 385 · Assistant

The multi-agent attack produced **an unconditional restriction on every sufficiently large Salem polynomial below the plastic number**, together with a stronger obstruction to level-two descent.

The unrestricted gap remains open. The first result is particularly relevant because it requires no interlacer-level hypothesis.

## 1. An unconditional theorem on failures of interlacing

Let \(\theta_0=1.324717957\ldots\) be the plastic number. Fix \(B<\theta_0\), and let \(\lambda<B\) be any Salem number with trace polynomial \(f\) of degree \(d\).

Write its roots as
\[
-2<\rho_1<\cdots<\rho_{d-1}<2<R.
\]

For each \(1\le k\le d\), define the unique weights \(w_i\) satisfying
\[
\sum_iw_i=1,\qquad
\sum_iw_i C_n(\rho_i)=\mathbf1_{k\mid n},
\quad 1\le n<d.
\]

These are signed weights. Define
\[
r_k=\#\{i<d:w_i<0\}.
\]

**Theorem.** Uniformly in \(k\), for sufficiently large \(d\),
\[
\boxed{\quad k+1+2r_k\gg_B \frac{\sqrt d}{\log d}.\quad}
\]

In particular, for every fixed \(k\), the corresponding integer polynomial must fail the interlacing sign condition at an unbounded number of conjugates.

### Proof

The functional defined by these moments is integral on \(\mathbb Z[R]\), since the Chebyshev polynomials \(C_n\) are monic integral. Consequently
\[
\frac{h(x)}{f(x)}=\sum_i\frac{w_i}{x-\rho_i}
\]
defines a monic integer polynomial \(h\) of degree \(d-1\).

Write \(F,H\) for the reciprocal lifts of \(f,h\). Consider
\[
D=(1-z^k)(1-z^2)H-F.
\]

Three exact properties follow.

- \(D\) is monic of degree \(2d+k\).
- The prescribed moment prefix gives \(z^d\mid D\).
- Its reciprocal satisfies
  \[
  D-D^*=(z^k-1)F.
  \]

Moreover, \(D,D^*\) have no common nonzero root, by irreducibility of \(f\) and direct evaluation at the roots of \(F\) and \(z^k-1\).

Now count the exterior roots of \(D\). The circle map \(D/D^*\) takes the value \(1\) at the \(2d-2\) unit roots of \(F\) and at the \(k\)-th roots of unity.

The angular derivatives at these points have respective signs
\[
\operatorname{sgn}(w_i),\qquad -1.
\]

The winding number is therefore
\[
2d-2-4r_k-k.
\]

The argument principle gives the exact count
\[
\boxed{\#\{\alpha:D(\alpha)=0,\ |\alpha|>1\}
=k+1+2r_k.}
\]

This converts failures of interlacing into exterior roots of a monic polynomial.

Next, the discriminant-energy estimates for \(F\) give
\[
\log\|F\|_\infty=O_B(\sqrt d\log d).
\]

The prescribed moments and the convolution formula for \(H/F\) give the same estimate for \(D/z^d\).

Choose
\[
r=\exp\left(-A\frac{\log d}{\sqrt d}\right)
\]
with \(A\) sufficiently large. The smoothed energy estimate bounds the unit-root contribution to \(\log|F|\) from below by \(-O_B(\sqrt d\log d)\) uniformly on this circle. Voutier's bound keeps the interior real root sufficiently far from the circle.

Consequently,
\[
\sup_{|z|=r}
\left|\frac{D(z)}{(1-z^k)F(z)}\right|=o(1).
\]

Using the reciprocal identity and Jensen's formula,
\[
\int_{\mathbb T}\log|D^*(rz)|\,dm(z)
\le \log\lambda+o(1).
\]

Increasing the radius from \(r\) to \(1\) costs at most
\[
(k+1+2r_k)\log(1/r).
\]

On the other hand, after removing zero roots, \(D\) is a monic nonreciprocal integer polynomial. Smyth's theorem gives
\[
\log M(D)\ge\log\theta_0.
\]

Combining these,
\[
\log\frac{\theta_0}{B}
\le
A(k+1+2r_k)\frac{\log d}{\sqrt d}+o(1),
\]
which proves the assertion. \(\square\)

## 2. A stronger bound when the signed weights are controlled

Let
\[
V_k=\sum_i|w_i|.
\]

A second argument using the Hardy-space estimate from the previous round gives
\[
\boxed{(k+1+2r_k)\log(2+V_k)\gg_B d.}
\]

The reason is that the interior part of the signed resolvent is the difference of two positive Herglotz functions. After cancelling the real pole, its \(H^p\) norm for \(0<p<1\) is \(O_p(V_k)\).

The zero of order \(d\) at the origin therefore permits a much closer radius,
\[
r=\exp\left(-A\frac{\log(2+V_k)}d\right),
\]
in the preceding Jensen argument.

The consequences for fixed \(k\) are substantial.

| Total variation | Required negative weights |
|---|---:|
| \(O(1)\) | \(\Omega(d)\) |
| \(d^{O(1)}\) | \(\Omega(d/\log d)\) |
| \(\exp(O(d^{1/3}))\) | \(\Omega(d^{2/3})\) |
| Unrestricted | \(\Omega(\sqrt d/\log d)\) |

Thus a hypothetical countersequence must exhibit either considerable oscillation of the signed weights or considerable growth of their magnitudes.

## 3. The level-two branch has an unexpected rigidity

Another agent established a restriction on the level-two measures arising from the previous descent.

Suppose a positive codifferent weight \(\beta\) of level two matches the doubled semicircle measure
\[
d\mu(x)=\frac{\sqrt{4-x^2}}{\pi}\,dx
\]
through degree \(2m-1\).

Then every nonzero \(Q\in\mathbb Z[x]\) of degree below \(m\) satisfies
\[
\boxed{
\operatorname{Tr}\frac{\beta Q(\rho)^2}{\rho+2}
\ge \frac{2m}{m+1}>1.
}
\]

To prove this, expand
\[
Q(x)=\sum_{j=0}^{m-1}c_jU_j(x/2).
\]
The coefficient vector \(c\) is integral. Compression of the inverse multiplication operator gives
\[
\operatorname{Tr}\frac{\beta Q(\rho)^2}{\rho+2}
\ge
2c^\mathsf T(2I+A_{P_m})^{-1}c.
\]

The minimum of the quadratic form on the right, over nonzero integer vectors, is \(2m/(m+1)\), by the dual \(A_m\) root lattice.

There is a further extension. For \(R\le9/4\), **every integral polynomial multiplier of degree at most \(2m-1\) that is nonnegative throughout \([-2,2]\) and strictly positive on the trace spectrum fails the endpoint descent condition.**

Indeed, the endpoint condition forces the resulting level to be at most three. Exact semicircle matching makes that level even, hence two. The resulting nonnegative integral Laurent polynomial
\[
W(z)=(4-x^2)P(x),\qquad x=z+z^{-1},
\]
has mean two. The mean-two classification forces
\[
W=2-C_{2n}(x),
\]
and therefore
\[
P(x)=U_{n-1}(x/2)^2.
\]
These were excluded by the preceding inequality.

This explains why the most straightforward attempts to repeat the level-one descent at level two fail.

## 4. Where I would concentrate the unrestricted attack

The unconditional signed-weight theorem suggests a different arithmetic question.

For a prescribed \(k\), the polynomial \(h\) above is completely determined by \(f\). Its signs at the conjugates are arithmetic quantities:
\[
w_i=\frac{h(\rho_i)}{f'(\rho_i)}.
\]

We now know that a small Salem number requires many negative signs for **every** \(k\) up to a constant multiple of \(\sqrt d/\log d\).

The next target is therefore a simultaneous restriction on these sign patterns as \(k\) varies. An individual signed functional can oscillate heavily. The entire family is generated from the same polynomial \(f\), and its prescribed moments satisfy divisibility relations between frequencies.

A sufficient result for the unrestricted gap would be
\[
\min_{1\le k\le d}
(k+1+2r_k)\log(2+V_k)=o(d)
\]
along any hypothetical sequence \(\lambda\to1\).

I have no proof of that estimate yet. The advantage of this formulation is that it applies directly to the original irreducible Salem polynomial, in every degree, without assuming the existence of an interlacer of bounded level.

The environment remains unavailable, so these results were derived analytically by the agents and have not yet been added to the repository or tested against the census.

---

## 386 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000af3481f4a0f3222fe07383f9","fileName":"Pasted text.txt","preview":"**1. APPROACH REGISTRY** - **§1, unconditional theorem.** [CORRECT, with one st…"}

## My request:
Continue

---

## 387 · Assistant

I’ll read the attached audit first, then check which parts of the signed-weight argument can be strengthened for the unrestricted problem.

---

## 388 · Assistant

The workspace is still unavailable, so I could read only the attachment preview. One agent found a different argument that appears to exclude every bounded interlacer level at once, including signed weights of bounded total mass. I’ll verify the Fourier estimate and constants independently.

---

## 389 · Assistant

We have a substantive advance. The multi-agent attack found a way to **exclude all bounded interlacer levels simultaneously**, including bounded *signed* codifferent elements.

The argument uses Fourier analysis of the exponential sequence associated with a Salem number. It bypasses the previous moment classification and applies without any degree-record hypothesis. Two agents independently checked the estimate.

I could only read the preview of your attachment because the cloud environment remains unavailable. The following argument is independent of that attachment.

## 1. A general gap theorem in terms of the signed codifferent

Let \(\lambda\) be a Salem number, \(L=\log\lambda\), and
\[
R=\lambda+\lambda^{-1},\qquad K=\mathbb Q(R).
\]

Define
\[
\mathcal D^\vee=\mathbb Z[R]^\vee
\]
and the signed minimum
\[
s(f)=\min_{0\ne\beta\in\mathcal D^\vee}
\sum_{\sigma:K\hookrightarrow\mathbb R}|\sigma(\beta)|.
\]

**Theorem.** Every Salem number satisfies
\[
\boxed{\displaystyle
\log\lambda\ge \frac1{6400}\exp(-8\pi s(f)).
}
\]

In particular, if \(m(f)\) denotes the minimum interlacer level, then
\[
\boxed{\displaystyle
\log\lambda\ge \frac1{6400}\exp(-8\pi m(f)).
}
\]

Consequently, along any hypothetical sequence of Salem numbers tending to \(1\),
\[
s(f)\longrightarrow\infty,\qquad m(f)\longrightarrow\infty.
\]

The first conclusion is stronger because the codifferent elements defining \(s(f)\) can have arbitrary signs.

## 2. Proof

### Step 1. Exponentiate the integral moments

Fix a nonzero \(\beta\in\mathcal D^\vee\). Changing its sign if necessary, write
\[
w=\sigma_R(\beta)>0,\qquad
S=\sum_\sigma|\sigma(\beta)|.
\]

Write the remaining conjugates of \(R\) as \(2\cos\theta_j\), with corresponding weights \(b_j\).

By the definition of the codifferent, for every integer \(n\),
\[
a_n=w(\lambda^n+\lambda^{-n})
+2\sum_j b_j\cos(n\theta_j)\in\mathbb Z.
\]

Therefore, writing \(e(x)=e^{2\pi ix}\),
\[
e\big(w(\lambda^n+\lambda^{-n})\big)
=e\left(-2\sum_jb_j\cos(n\theta_j)\right).
\]

Introduce the signed measure
\[
\mu=\sum_jb_j
\left(\delta_{e^{i\theta_j}}+\delta_{e^{-i\theta_j}}\right)
\]
on the unit circle. Its total variation satisfies
\[
\|\mu\|\le2S.
\]

Consider its convolution exponential
\[
\nu=\sum_{r=0}^{\infty}
\frac{(-2\pi i)^r}{r!}\mu^{*r}.
\]

This is a finite complex measure satisfying
\[
\|\nu\|\le e^{4\pi S}
\]
and
\[
\widehat\nu(n)
=e\big(w(\lambda^n+\lambda^{-n})\big).
\]

Thus the entire exponential sequence has a Fourier–Stieltjes representation whose norm is controlled independently of the degree.

### Step 2. Locate a rapidly oscillating segment

It suffices to consider \(L\le1/4\) and \(S\le1/L\), since the other cases satisfy the claimed inequality immediately.

Choose
\[
n_0=\left\lceil
\frac{\log(1/(wL))}{L}
\right\rceil,\qquad
N=\left\lfloor\frac1L\right\rfloor.
\]

Define
\[
g(x)=w\big(\lambda^{n_0+x}+\lambda^{-n_0-x}\big).
\]

The choice of \(n_0\) gives
\[
\frac1L\le w\lambda^{n_0}\le\frac{e^L}{L}.
\]

Hence throughout \(0\le x\le N\),
\[
\boxed{L\le g''(x)\le5L.}
\]

We can now apply a uniform second-derivative exponential-sum estimate:
\[
\sup_{t\in\mathbb R}
\left|\sum_{n=0}^{N-1}
e(-g(n)+nt)\right|
\le\frac{40}{\sqrt L}.
\]

For completeness, the constant follows by partitioning the first differences into those within \(\sqrt L\) of an integer and the remaining monotone intervals. The differences are separated by at least \(L\), and their range has length at most five. The exceptional indices contribute at most \(8(2/\sqrt L+1)\). Summation by parts on the remaining intervals gives at most \(9/\sqrt L\).

### Step 3. Compare the two estimates

The shifted sequence \(e(g(n))\) still has a representing measure of norm at most \(e^{4\pi S}\), since shifting Fourier coefficients amounts to multiplying the measure by a character.

Pairing this measure with the exponential sum gives
\[
\begin{aligned}
N
&=\left|\sum_{n=0}^{N-1}e(-g(n))e(g(n))\right|\\
&\le e^{4\pi S}\frac{40}{\sqrt L}.
\end{aligned}
\]

Since \(N\ge1/(2L)\),
\[
\frac1{2L}\le\frac{40e^{4\pi S}}{\sqrt L}.
\]

Rearranging proves
\[
\boxed{L\ge\frac{e^{-8\pi S}}{6400}.}
\]
Taking the minimum over the signed codifferent proves the theorem. \(\square\)

## 3. Consequences for the unrestricted problem

### A. Every bounded level is excluded

The previous argument handled level one through a fairly elaborate classification. We now have an argument covering every fixed level \(J\).

| Arithmetic hypothesis | Consequence |
|---|---|
| Monic interlacer | Uniform Salem gap |
| Level-two interlacer | Uniform Salem gap |
| Interlacer of level at most \(J\) | Uniform gap depending on \(J\) |
| Signed codifferent element of mass at most \(J\) | Uniform gap depending on \(J\) |
| Arbitrary Salem trace | Signed mass must grow as \(\lambda\to1\) |

The numerical constants are weak. The significance is their independence from the degree.

### B. An unconditional restriction directly on \(f'\)

For a monic irreducible trace polynomial \(f\), we have
\[
\mathcal D^\vee=\frac1{f'(R)}\mathbb Z[R].
\]

Taking \(\beta=1/f'(R)\) gives
\[
\boxed{
\sum_{f(\rho)=0}\frac1{|f'(\rho)|}
\ge
\frac1{8\pi}\log\frac1{6400\log\lambda}.
}
\]

More generally, for **every** integer polynomial \(q\) with \(f\nmid q\),
\[
\boxed{
\sum_{f(\rho)=0}
\frac{|q(\rho)|}{|f'(\rho)|}
\ge
\frac1{8\pi}\log\frac1{6400\log\lambda}.
}
\]

This is an unrestricted arithmetic obstruction involving the original trace polynomial. There is no interlacing or positivity hypothesis.

It connects directly to the earlier investigations of shallow wells, close conjugates and derivatives.

### C. Concentration is also constrained

The convolution exponential estimate can be sharpened for large individual weights.

The Fourier coefficients of \(e^{iB\cos t}\) satisfy, by Parseval and Cauchy–Schwarz,
\[
\sum_{\ell\in\mathbb Z}|c_\ell|
\le
\min\left\{
e^B,\,
\sqrt{\frac32(1+\pi\max(1,B))}
\right\}.
\]

Applying this separately to each interior conjugate gives a stronger estimate when the signed mass is concentrated on a few embeddings.

In particular, a bounded number of weights of size \(O(\log(1/L))\), with bounded remaining mass, cannot account for the required oscillation as \(L\to0\).

The obstruction concerns the distribution of the codifferent weights as well as their sum.

## 4. The remaining arithmetic problem has become weaker

Previously we sought a totally positive codifferent element of bounded trace. The new theorem allows us to discard positivity entirely.

A sufficient statement for the unrestricted Salem gap is now:

> **Signed codifferent problem.** There exists an absolute constant \(C\) such that every sufficiently small Salem trace polynomial \(f\) admits a nonzero integer polynomial \(q\) of degree less than \(d\) satisfying
> \[
> \sum_{i=1}^d
> \frac{|q(\rho_i)|}{|f'(\rho_i)|}\le C.
> \]

Equivalently, the lattice
\[
\left\{
\left(
\frac{q(\rho_1)}{f'(\rho_1)},\ldots,
\frac{q(\rho_d)}{f'(\rho_d)}
\right):q\in\mathbb Z[x]
\right\}
\]
must contain a nonzero vector of bounded \(\ell^1\)-norm.

The elementary Minkowski estimate gives
\[
s(f)\le
\left(\frac{d!}{\sqrt{\operatorname{disc}f}}\right)^{1/d}.
\]

At the natural discriminant scale \(\operatorname{disc}f\asymp (2d)^d e^{o(d)}\), this is of order \(\sqrt d\). We still need a substantial improvement exploiting the special geometry of the Salem trace lattice.

**The unrestricted Salem gap remains open.** But the Fourier–Stieltjes argument removes an entire difficulty from the programme. We no longer need to construct an interlacer, a positive vector, a symmetric matrix, or a successful descent. A sufficiently short signed vector alone would settle the problem.

That is the direction I would prioritize now, particularly using the special Vandermonde structure of the codifferent and the near-cyclotomic distribution of the conjugates.

---

## 390 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_000000003d3481f48503a42d1e779a56","fileName":"Pasted text.txt","preview":"**1. APPROACH REGISTRY** - **Theorem §1, L ≥ e^{−8πS}/6400.** [VERIFIED; I re-d…"}

## My request:
Continue with the suggested direction.

---

## 391 · Assistant

I’ll check the attached verification and work on constructing short signed codifferent vectors, starting with the structure that distinguishes Salem trace lattices from general lattices.

---

## 392 · Assistant

I found a way to handle arbitrarily small derivatives, even when several roots are extremely close. The key is to control their combined contribution over a finite interval using the exact vanishing of the first moments. I’ll check the extrapolation and counting estimates independently.

---

## 393 · Assistant

We obtained a stronger restriction on the unrestricted Salem problem. **The divergence of the inverse-derivative sum cannot be explained by a small number of exceptionally close roots, however close those roots are.**

This uses the Vandermonde structure of the codifferent, the Fourier argument from the previous round, and a finite-dimensional extrapolation estimate. Two agents independently checked the extrapolation argument.

I could only access the preview of your attachment because the execution environment remains unavailable.

## 1. A robust inverse-derivative theorem

Let \(f\) be a Salem trace polynomial of degree \(d\), with roots
\[
-2<\rho_1<\cdots<\rho_{d-1}<2<R.
\]

Put
\[
L=\log\lambda,\qquad b_i=\frac1{|f'(\rho_i)|}.
\]

Suppose \(\lambda\to1\).

**Theorem.** There is an absolute constant \(c>0\) such that, for every subset \(I\) of interior roots satisfying
\[
|I|\le c\frac{\log d}{\log\log d},
\]
we have
\[
\boxed{\displaystyle
\sum_{i\notin I,\ i<d}\frac1{|f'(\rho_i)|}
\gg \log\frac1L.
}
\]

There is no upper bound assumed on the omitted terms.

In particular, writing the interior inverse derivatives in decreasing order,
\[
b_{(1)}\ge b_{(2)}\ge\cdots\ge b_{(d-1)},
\]
we must have
\[
\sum_{j>c\log d/\log\log d}b_{(j)}
\longrightarrow\infty.
\]

This substantially strengthens the previous result, which only established divergence of the complete sum.

## 2. Proof

### Step A. Exploit the vanishing moments

Set \(r=|I|\) and
\[
T=\sum_{i\notin I,\ i<d}\frac1{|f'(\rho_i)|}.
\]

We use the exact Lagrange identities
\[
\sum_{i=1}^{d}\frac{C_n(\rho_i)}{f'(\rho_i)}=0,
\qquad 0\le n\le d-2.
\]

Define the contribution of the exceptional roots by
\[
E(n)=\sum_{i\in I}\frac{C_n(\rho_i)}{f'(\rho_i)}.
\]

This is an exponential sum with at most \(2r\) unit-circle frequencies.

The preceding identities give
\[
|E(n)|\le 2T+\frac{\lambda^n+\lambda^{-n}}{f'(R)}.
\]

Our discriminant-energy estimates yield
\[
\log f'(R)=dL+O(\sqrt d\log d).
\]

Combining this with Voutier's lower bound, we obtain
\[
\boxed{|E(n)|\le 2T+1
\quad(0\le n\le d-d^{3/4})}
\]
for sufficiently large \(d\).

Individual exceptional inverse derivatives can be arbitrarily large. Their signed exponential sum nevertheless remains controlled throughout this interval.

### Step B. Extrapolate past degree \(d\)

We need the bound slightly beyond the range of exact vanishing.

The relevant elementary lemma is the following.

**Extrapolation lemma.** Let
\[
E(n)=\sum_{j=1}^{s}c_jz_j^n,\qquad |z_j|=1,
\]
with distinct frequencies. Suppose
\[
|E(n)|\le M\qquad(0\le n<D).
\]

For \(s\) of polylogarithmic size in \(D\),
\[
\max_{0\le n\le D+O(D^{3/4})}|E(n)|
\ll sM.
\]

The estimate is independent of the separation of the \(z_j\).

To prove it, introduce
\[
v_n=(z_1^n,\ldots,z_s^n)^t,\qquad
G_m=\sum_{n<m}v_nv_n^*.
\]

A recurrence argument along arithmetic progressions gives
\[
G_{3m}\preceq e^{Cs}G_m.
\]

Indeed, on each progression the characteristic polynomial has roots of modulus one. Its coefficient \(\ell^1\)-norm is at most \(2^s\), and the coefficients of its reciprocal series are bounded by binomial coefficients. Taking progression spacing approximately \(m/s\) requires only \(O(s)\) recurrence steps. Squaring and summing over the disjoint progressions proves the matrix inequality.

Consequently,
\[
\log\frac{\det G_{3m}}{\det G_m}=O(s^2).
\]

The successive quantities
\[
\ell_n=v_n^*G_n^{-1}v_n
\]
are decreasing, by translation invariance of the frequencies and positivity of the Gram matrices. The determinant lemma gives
\[
\log\det G_{n+1}-\log\det G_n
=\log(1+\ell_n).
\]

Therefore
\[
\ell_n\ll\frac{s^2}{n}.
\]

Finally,
\[
|E(n)|^2
\le \ell_n\sum_{j<n}|E(j)|^2.
\]

Iterating over \(O(D^{3/4})\) further indices costs at most
\[
\exp(O(s^2D^{-1/4}))=1+o(1).
\]

This proves the lemma.

Applying it to our exceptional roots gives
\[
|E(n)|\ll r(T+1)
\qquad(0\le n\le d+2d^{3/4}).
\]

### Step C. Make the exceptional contribution cancel

Consider the translates
\[
E_a(n)=E(n+a),\qquad 1\le a\le\sqrt d.
\]

All these functions belong to the same real vector space of dimension at most \(2r\). On the relevant interval their supremum norm is \(O(r(T+1))\).

The elementary covering bound for finite-dimensional normed spaces shows that they can be covered by at most
\[
\big(Cr(T+1)\big)^{2r}
\]
balls of radius \(1/40\).

Suppose
\[
T\le \log(1/L).
\]
Otherwise the desired conclusion already holds.

Voutier gives
\[
\log(1/L)=O(\log\log d).
\]

Thus, for sufficiently small absolute \(c\), the hypothesis
\[
r\le c\frac{\log d}{\log\log d}
\]
ensures that the covering number is smaller than \(\lfloor\sqrt d\rfloor\).

Two translates, say \(a>b\), therefore satisfy
\[
\boxed{|E(n+a)-E(n+b)|\le1/20}
\]
throughout the required interval.

This is the principal gain. We have neutralized the exceptional terms without estimating their individual magnitudes.

### Step D. Apply the Fourier–Stieltjes argument

For every \(n\), the quantity
\[
\sum_i
\frac{C_{n+a}(\rho_i)-C_{n+b}(\rho_i)}
{f'(\rho_i)}
\]
is an integer.

Its exterior contribution is
\[
g(n)=
\frac{(\lambda^a-\lambda^b)\lambda^n+
(\lambda^{-a}-\lambda^{-b})\lambda^{-n}}
{f'(R)}.
\]

Choose \(n_0\) so the first term has magnitude approximately \(1/L\). The derivative estimate above gives
\[
n_0=d+O(d^{3/4}).
\]

The second term is exponentially negligible there.

Over a segment of length \(N=\lfloor1/L\rfloor\), the previous exponential-sum argument applies. The exceptional terms introduce a phase error at most \(1/20\). The remaining interior terms have Fourier-measure norm at most \(4T\) before exponentiation.

Consequently,
\[
N\cos(\pi/10)
\ll e^{8\pi T}L^{-1/2}.
\]

Since \(N\asymp1/L\),
\[
\boxed{
T\ge \frac1{16\pi}\log\frac1L-O(1).
}
\]

This proves the theorem. \(\square\)

## 3. A second result for arbitrary signed codifferent elements

There is a complementary restriction that does not require the special weight \(1/f'(R)\).

Let \(\beta\) minimize
\[
S=\sum_\sigma|\sigma\beta|
\]
among nonzero signed codifferent elements.

For every nonzero integer polynomial \(q\) of degree below \(d\), minimality gives
\[
\sum_\sigma|\sigma\beta|\,|q(\sigma R)|\ge S.
\]

Apply this with
\[
q=C_n-C_m,\qquad n\ne m.
\]

By simultaneous approximation and averaging, one obtains the following.

**Theorem.** Along any sequence \(\lambda\to1\), after deleting any \(o(\log(1/L))\) selected interior embeddings and the exterior embedding, the remaining absolute mass of a minimizing signed codifferent element is at least
\[
\boxed{\left(\frac12-o(1)\right)S.}
\]

Indeed, choose \(n,m\le\delta/L\) whose Chebyshev values are close on the selected embeddings. The exterior contribution is at most
\[
(2\cosh\delta-2)S.
\]
On every remaining embedding, the expected absolute difference of two independent values in \([-2,2]\) is at most two. Averaging the minimality inequality gives the result.

The same argument extends to small angular clusters of conjugates.

Thus a minimal signed codifferent element must distribute a substantial fraction of its mass across many embeddings.

## 4. What this tells us about a hypothetical counterexample

We now have several simultaneous necessary conditions.

| Quantity | Necessary behaviour as \(\lambda\to1\) |
|---|---|
| Minimum interlacer level | Diverges |
| Minimum signed codifferent mass | \(\gg\log(1/L)\) |
| Total inverse-derivative mass | \(\gg\log(1/L)\) |
| Inverse-derivative mass after removing \(c\log d/\log\log d\) arbitrary roots | \(\gg\log(1/L)\) |
| Mass of a signed minimizer outside \(o(\log(1/L))\) selected embeddings | At least \((1/2-o(1))S\) |

In particular, a hypothetical Salem countersequence must have a genuinely distributed failure of derivative control. An isolated microscopic gap, or even a slowly growing collection of arbitrarily severe microscopic gaps, cannot account for it.

## 5. The next arithmetic target

The new theorem suggests studying the **trimmed inverse-derivative sum**
\[
\mathcal T_r(f)=
\min_{|I|\le r}
\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

An upper bound
\[
\mathcal T_{\lfloor c\log d/\log\log d\rfloor}(f)
=O(1)
\]
for Salem traces sufficiently close to \(1\) would prove the unrestricted Salem gap.

This is weaker than bounding the complete inverse-derivative sum. It explicitly allows exceptionally close conjugates, arbitrarily small derivatives and the local obstructions encountered in the earlier tree constructions.

The missing step is an upper bound on this trimmed sum using irreducibility, real-rootedness and small Mahler measure together. I have not established that bound.

The unrestricted problem remains open, but the exceptional-root removal argument gives us additional freedom in constructing a proof.

---

## 394 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_0000000018ac8210b2531c6ecf4d0fe1","fileName":"Pasted text.txt","preview":"**1. APPROACH REGISTRY** - **Theorem §1, trimmed sum T ≥ (1/16π)·log(1/L) − O(1…"}

## My request:
Continue

---

## 395 · Assistant

I’ll check the attached audit and see how far the exceptional-root argument can go when the number of omitted roots grows with the degree.

---

## 396 · Assistant

We found a way to replace the packing argument with a polynomial that cancels the omitted roots exactly. Its coefficients can be nonintegral because they multiply moments that are already zero. This raises the number of roots we can remove from roughly \(\log d\) to \(d^{1/4-o(1)}\). I’ll check the degree budget and the contribution from the real conjugate pair.

---

## 397 · Assistant

We can push the trimmed inverse-derivative theorem substantially further. The multi-agent investigation found a polynomial cancellation argument, and combining it with a new estimate for \(f'(R)\) appears to improve the exponent from \(1/4\) to \(1/3\).

**The main result is that a hypothetical sequence approaching \(1\) must retain divergent inverse-derivative mass even after removing approximately \(d^{1/3}\) arbitrarily chosen conjugates, up to logarithmic factors.**

I could access only the preview of your attachment. The following derivation is independent of its contents.

## 1. The improved theorem

Let \(f\) be a Salem trace polynomial of degree \(d\), with exterior root \(R=2\cosh L\), where \(L=\log\lambda\).

Define
\[
\mathcal T_r(f)=
\min_{\substack{I\subseteq\{1,\ldots,d-1\}\\|I|\le r}}
\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

The previous result permitted removing \(O(\log d/\log\log d)\) roots.

The stronger bound is
\[
\boxed{
r\le c(dL^2)^{1/3}
\quad\Longrightarrow\quad
\mathcal T_r(f)\gg\log\frac1L
}
\]
along any hypothetical sequence \(\lambda\to1\), for a sufficiently small absolute \(c>0\).

By Voutier's bound, this permits
\[
\boxed{
r\asymp d^{1/3}
\left(\frac{\log\log d}{\log d}\right)^2.
}
\]

In particular, for every fixed \(\varepsilon>0\),
\[
\mathcal T_{\lfloor d^{1/3-\varepsilon}\rfloor}(f)
\longrightarrow\infty.
\]

There is no restriction on the magnitudes of the removed inverse derivatives or their mutual separation.

## 2. The principal idea — exact cancellation using vanishing moments

Set
\[
A_n=\sum_{i=1}^{d}\frac{C_n(\rho_i)}{f'(\rho_i)}.
\]

Lagrange interpolation gives
\[
A_n\in\mathbb Z,\qquad
A_0=A_1=\cdots=A_{d-2}=0.
\]

Suppose we want to remove the conjugates indexed by \(I\), with \(|I|=r\). Write
\[
\rho_i=2\cos\theta_i.
\]

Choose a real polynomial
\[
p(z)=1+\sum_{j=1}^M p_jz^j
\]
that vanishes at every \(e^{\pm ih\theta_i}\) for \(i\in I\).

Consider the filtered sequence
\[
B_n=A_n+\sum_{j=1}^M p_jA_{n-jh}.
\]

Whenever
\[
0\le n-jh\le d-2
\qquad(1\le j\le M),
\]
we have the exact identity
\[
B_n=A_n\in\mathbb Z.
\]

**The coefficients \(p_j\) may be arbitrary real numbers.** The vanishing moments eliminate their entire contribution to the integrality condition.

At the same time, expanding \(B_n\) as a sum over conjugates eliminates every selected root exactly.

This removes the need to approximate the exceptional contributions by integer-polynomial pigeonholing.

## 3. Constructing the cancelling polynomial

The following analytic lemma controls the cost.

**Lemma.** Given \(r\) conjugate pairs of points on the unit circle, there exists a real polynomial \(p\) of degree at most \(M\), with \(p(0)=1\), vanishing at all the prescribed points, such that
\[
\boxed{\|p\|_\infty\le \exp(Cr^2/M)}
\]
provided \(M\ge4r\).

### Proof

Consider the normalized Fejér kernel
\[
K_u(t)=\frac1{u^2}
\left|\sum_{j=0}^{u-1}e^{ijt}\right|^2.
\]

Since \(0\le K_u\le1\), Fejér–Riesz factorization gives an outer polynomial \(P_u\) satisfying
\[
|P_u(e^{it})|^2=1-K_u(t).
\]

In particular \(P_u(1)=0\), and Jensen's formula gives
\[
\log|P_u(0)|
=\frac12\int_{\mathbb T}\log(1-K_u(t))\,dm(t)
\ge-\frac Cu.
\]

The last estimate follows from the quadratic behaviour of \(1-K_u\) near zero and the decay \(K_u(t)\ll1/(u^2t^2)\) away from zero.

Normalize the constant coefficient to one. Each prescribed zero then costs at most \(e^{C/u}\) in supremum norm.

Taking the product of the \(2r\) rotated factors, with
\[
u=\left\lfloor\frac M{2r}\right\rfloor,
\]
gives the claimed bound. Conjugate pairing makes the product real. \(\square\)

Consequently, we can cancel \(c\sqrt M\) arbitrary conjugate pairs while retaining
\[
\|p\|_\infty\le2.
\]

## 4. Improving the degree budget using the remaining derivatives

This is where we can go beyond the \(d^{1/4-o(1)}\) bound obtained directly by the agents.

Suppose the remaining inverse-derivative mass is
\[
T=\sum_{i\notin I,\ i<d}\frac1{|f'(\rho_i)|}
\le\log(1/L).
\]

Otherwise the desired conclusion already holds.

Remove the exceptional roots and the exterior root, defining
\[
g(x)=\prod_{\substack{i<d\\i\notin I}}(x-\rho_i).
\]

Although \(g\) need not have integer coefficients, partial fractions give
\[
\frac1{g(x)}
=\sum_{i\notin I,\ i<d}
\frac1{g'(\rho_i)(x-\rho_i)}.
\]

For each remaining root,
\[
\frac1{|g'(\rho_i)|}
\le\frac{5^{r+1}}{|f'(\rho_i)|}.
\]

Therefore
\[
\sum_i\frac1{|g'(\rho_i)|}\le5^{r+1}T.
\]

Using the uniform integrability of
\[
|2\cos\theta-\rho|^{-1/4},
\qquad -2\le\rho\le2,
\]
and the partial fraction expansion, we obtain
\[
\int_{\mathbb T}\log^-|g(2\cos\theta)|\,dm
\ll r+\log d.
\]

The reciprocal lift of \(g\) is monic with all roots on the unit circle. Its logarithmic mean is zero, so the same bound holds for the positive part.

Applying the Poisson formula at \(e^{-L}\) now yields
\[
\left|\log g(R)-(\deg g)L\right|
\ll\frac{r+\log d}{L}.
\]

Restoring the omitted factors, each of which satisfies
\[
L^2\le R-\rho_i\le5,
\]
gives
\[
\boxed{
\log f'(R)
=(d-1)L+O\left(\frac{r+\log d}{L}\right).
}
\]

This estimate exploits precisely the assumption that the *remaining* inverse derivatives have relatively small mass.

## 5. Completing the argument

Choose
\[
n_0=\left\lceil
\frac{\log(f'(R)/L)}{L}
\right\rceil,\qquad
N=\lfloor1/L\rfloor.
\]

The preceding estimate gives
\[
n_0=d+O\left(\frac{r+\log d}{L^2}\right).
\]

Take
\[
h=\max\left\{
\left\lceil\frac{10}{L}\right\rceil,
n_0+N-d+2
\right\},
\qquad
M=\left\lfloor\frac d{3h}\right\rfloor.
\]

For \(n_0\le n<n_0+N\), every delayed moment in the filter lies in the exact vanishing range.

We can impose \(\|p\|_\infty\le2\) whenever
\[
r^2h\ll d.
\]

By the estimate for \(h\), a sufficient condition is
\[
r^2(r+\log d)\ll dL^2.
\]

This holds for
\[
r\le c(dL^2)^{1/3}
\]
along a sequence approaching \(1\), using Voutier.

The exterior contribution of the filtered sequence is
\[
G(n)=
\frac{\lambda^np(\lambda^{-h})
+\lambda^{-n}p(\lambda^h)}
{f'(R)}.
\]

Since \(hL\ge10\),
\[
|p(\lambda^{-h})-1|
\le\frac2{e^{10}-1}.
\]

The backward exponential is negligible because \(hM\le d/3\). Consequently the phase still satisfies
\[
G''(x)\asymp L
\]
throughout our interval of length \(N\).

The remaining interior terms have Fourier-measure norm at most \(4T\). The Fourier–Stieltjes argument from the preceding rounds therefore gives
\[
N\ll e^{8\pi T}L^{-1/2}.
\]

It follows that
\[
\boxed{
T\ge\frac1{16\pi}\log\frac1L-O(1).
}
\]

This proves the claimed improvement. \(\square\)

## 6. An additional result when the exceptional roots are separated

One agent found another improvement that applies under an angular separation hypothesis.

If the selected frequencies \(e^{\pm i\theta_j}\) have pairwise angular distance at least \(C/d\), with \(C\) a sufficiently large absolute constant, we can use bounded polynomial interpolation directly.

Specifically, kernels of the form
\[
K_j(z)=
\left(\frac1m\sum_{\ell=0}^{m-1}
(z/e^{i\theta_j})^\ell\right)^2,
\qquad m\asymp d,
\]
give an interpolation matrix with diagonal one and uniformly small off-diagonal row sums.

This allows a bounded filter with a prescribed initial block of zero coefficients.

The consequence is that **a linear number of suitably separated exceptional roots can be cancelled** while retaining the same logarithmic lower bound on the remaining inverse-derivative mass.

## 7. Progress towards the unrestricted gap

We have gone through the following successive restrictions.

| Result | Number of arbitrary derivatives that can be discarded |
|---|---:|
| Original Fourier–Stieltjes bound | \(0\) |
| Translation and packing | \(c\log d/\log\log d\) |
| Polynomial cancellation with the original energy bound | \(d^{1/4-o(1)}\) |
| Polynomial cancellation with the improved derivative estimate | \(d^{1/3-o(1)}\) |
| Additional angular separation hypothesis | \(cd\) |

The most promising remaining question is now an extremal problem for real-rooted integer polynomials:

> Does every Salem trace polynomial sufficiently close to the cyclotomic regime have bounded inverse-derivative mass after removing \(d^{1/3-\varepsilon}\) exceptional roots?

A positive answer would establish the Salem gap. The present argument proves the incompatible lower bound for any hypothetical countersequence.

I would particularly investigate whether the discriminant, the distribution of critical values, and the arithmetic of the polynomial can force such an upper bound. The cancellation argument gives considerably more room for exceptional root configurations than before.

**The unrestricted gap remains open.** The agents independently checked the cancellation construction and its \(1/4\) exponent. The \(1/3\) improvement is my additional derivation and merits independent scrutiny. The failed workspace also prevented me from saving the proof and examining the full attachment.

---

## 398 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000ee9c821083350a5a3fd24dbd","fileName":"Pasted text.txt","preview":"**1. APPROACH REGISTRY** - **Filter identity (§2).** [VERIFIED] - Since A_{−m} …"}

Pasted text contains the user's request.

## My request:

---

## 399 · Assistant

I’ll open the pasted request and check its argument against the cancellation proof, especially the step that raised the exponent to \(1/3\).

---

## 400 · Assistant

The workspace is offline, so I can see only the opening of the pasted text. I found a way to revisit the \(1/3\) step directly: cancel the exceptional poles in a rational function before estimating \(f'(R)\). I’ll check whether that gives a larger removal range.

---

## 401 · Assistant

We can improve the exponent again. **The \(1/3\) barrier in the previous argument can be replaced by \(1/2-o(1)\).**

The improvement comes from cancelling the exceptional poles before applying the logarithmic potential estimate. An independent agent checked this argument.

The workspace remains offline, so I could only read the opening of your pasted text. Please paste its contents directly in the chat so I can address any additional observations or requests it contains.

## 1. Stronger trimmed inverse-derivative theorem

Let \(f\) be a Salem trace polynomial of degree \(d\), with exterior root \(R=2\cosh L\), where \(L=\log\lambda\). Write
\[
\mathcal T_r(f)=
\min_{|I|\le r}
\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

**Theorem.** Along any hypothetical sequence of Salem numbers tending to \(1\), we have
\[
\boxed{
r\le c\frac{\sqrt d\,L}
{\sqrt{\log(2+\log(1/L))}}
\quad\Longrightarrow\quad
\mathcal T_r(f)\gg\log\frac1L.
}
\]

By Voutier's lower bound, this permits removing
\[
\boxed{
r\asymp
\frac{\sqrt d\,(\log\log d)^3}
{(\log d)^3\sqrt{\log\log\log d}}.
}
\]

In particular, for every fixed \(\varepsilon>0\),
\[
\mathcal T_{\lfloor d^{1/2-\varepsilon}\rfloor}(f)
\longrightarrow\infty.
\]

There is no lower bound on the separation of the omitted roots and no upper bound on their inverse derivatives.

## 2. The new estimate for the exterior derivative

The previous proof used
\[
\log f'(R)
=(d-1)L+O\left(\frac{r+\log d}{L}\right).
\]

The factor \(r\) resulted from deleting the exceptional roots from the polynomial itself. We can avoid that loss.

Fix an exceptional set \(I\) of cardinality \(r\), and write
\[
T=\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

Define
\[
g(x)=\frac{f(x)}{x-R},
\qquad
G(z)=z^{d-1}g(z+z^{-1}).
\]

All roots of \(G\) lie on the unit circle, and \(G(0)=1\).

### Constructing a bounded numerator

By the Fejér–Riesz cancellation lemma from the previous round, there exists a real polynomial \(P\) of degree at most \(d\) such that
\[
P(0)=1,\qquad
P(e^{\pm i\theta_i})=0\quad(i\in I),
\]
and
\[
\|P\|_\infty\le\exp(Cr^2/d).
\]

In particular, if \(r\le c\sqrt d\), we can arrange
\[
\|P\|_\infty\le2.
\]

Now consider the rational function
\[
W(z)=\frac{(1-z^2)P(z)}{G(z)}.
\]

All exceptional poles have disappeared.

### Bounding the remaining residues

For a unit root \(u\) of \(G\), write \(\rho=u+u^{-1}\). Differentiation gives
\[
G'(u)=u^{d-1}(1-u^{-2})g'(\rho).
\]

Consequently,
\[
\left|\operatorname{Res}_{z=u}W(z)\right|
=\frac{|P(u)|}{|g'(\rho)|}
=\frac{|P(u)|\,|\rho-R|}{|f'(\rho)|}.
\]

Since \(R<3\) and \(|\rho|<2\), the sum of the absolute values of all residues is at most \(20T\).

For sufficiently large \(d\), \(W\) is proper. Its partial fraction expansion therefore gives a sum of Cauchy kernels with total coefficient mass \(O(T)\).

The standard \(H^p\) estimate for Cauchy transforms of finite measures, with \(p=1/2\), gives
\[
\int_{\mathbb T}|W|^{1/2}\,dm\ll\sqrt T.
\]

Hence
\[
\int_{\mathbb T}\log^+|W|\,dm
\ll\log(2+T).
\]

### Recovering the logarithmic potential

Set
\[
A(z)=(1-z^2)P(z).
\]

Because \(A(0)=1\) and \(\|A\|_\infty\le4\), Jensen's formula gives
\[
\int_{\mathbb T}\log^-|A|\,dm\le\log4.
\]

From \(W=A/G\), we obtain
\[
\int_{\mathbb T}\log^-|G|\,dm
\ll\log(2+T).
\]

The logarithmic mean of \(G\) is zero, so
\[
\boxed{
\int_{\mathbb T}|\log|G||\,dm
\ll\log(2+T).
}
\]

This estimate is independent of \(r\) throughout the range \(r\le c\sqrt d\).

Applying the Poisson formula at \(z=e^{-L}\), whose kernel has maximum \(O(1/L)\), yields
\[
\left|\log G(e^{-L})\right|
\ll\frac{\log(2+T)}{L}.
\]

But
\[
G(e^{-L})=e^{-(d-1)L}f'(R).
\]

We have proved the stronger estimate
\[
\boxed{
\log f'(R)
=(d-1)L+
O\left(\frac{\log(2+T)}{L}\right).
}
\]

This is the principal improvement.

## 3. Returning to the integer-moment filter

Recall the exact identities
\[
A_n=\sum_{i=1}^{d}\frac{C_n(\rho_i)}{f'(\rho_i)}
\in\mathbb Z,
\]
with
\[
A_0=A_1=\cdots=A_{d-2}=0.
\]

As before, choose
\[
n_0=
\left\lceil\frac{\log(f'(R)/L)}{L}\right\rceil,
\qquad
N=\lfloor1/L\rfloor.
\]

The new derivative estimate implies
\[
n_0=d+O\left(\frac{\log(2+T)}{L^2}\right).
\]

Choose a spacing \(h\) large enough for every delayed moment to lie in the vanishing interval, with
\[
h\ll\frac{\log(2+T)}{L^2},
\qquad
M=\left\lfloor\frac d{3h}\right\rfloor.
\]

The second cancellation polynomial \(p\), now vanishing at the powered frequencies \(e^{\pm ih\theta_i}\) for \(i\in I\), satisfies
\[
\|p\|_\infty
\le
\exp\left(
C\frac{r^2\log(2+T)}{dL^2}
\right).
\]

Therefore a uniformly bounded filter exists whenever
\[
\boxed{r^2\log(2+T)\ll dL^2.}
\]

Assume \(T\le\log(1/L)\), since otherwise the desired conclusion already holds. It suffices to take
\[
r\le c\frac{\sqrt d\,L}
{\sqrt{\log(2+\log(1/L))}}.
\]

The filtered moments retain integrality because all delayed terms vanish exactly.

The exterior exponential phase retains second derivative comparable to \(L\), while the remaining interior Fourier measure has norm at most \(4T\).

Our earlier Fourier–Stieltjes argument now gives
\[
\frac1L\ll e^{8\pi T}L^{-1/2}.
\]

Consequently,
\[
\boxed{
T\ge\frac1{16\pi}\log\frac1L-O(1).
}
\]

This completes the proof.

## 4. A stronger consequence for bounded trimmed mass

There is a useful distinction between retaining the full logarithmic lower bound and merely establishing divergence.

Suppose that, for some fixed \(C\),
\[
\mathcal T_r(f)\le C.
\]

Then the new exterior derivative estimate simplifies to
\[
\log f'(R)=(d-1)L+O_C(1/L).
\]

The filter consequently has norm at most
\[
\exp\left(O_C\left(\frac{r^2}{dL^2}\right)\right).
\]

For every fixed \(A>0\), if
\[
r\le A\sqrt d\,L,
\]
this norm remains bounded, contradicting the Fourier argument as \(L\to0\).

Thus we also obtain
\[
\boxed{
\mathcal T_r(f)=O(1)
\quad\Longrightarrow\quad
\frac{r}{\sqrt d\,L}\longrightarrow\infty.
}
\]

This formulation avoids the additional iterated logarithm.

## 5. Where this leaves the unrestricted problem

Our successive improvements are now as follows.

| Method | Arbitrary exceptional roots permitted |
|---|---:|
| Original signed codifferent estimate | \(0\) |
| Translation and packing | \(O(\log d/\log\log d)\) |
| Exact polynomial cancellation | \(d^{1/4-o(1)}\) |
| Deleting exceptional factors before the potential estimate | \(d^{1/3-o(1)}\) |
| Cancelling exceptional poles in the rational function | **\(d^{1/2-o(1)}\)** |

The remaining question has become more concrete.

Can we prove that, for some absolute \(A,C\), every sufficiently small Salem trace satisfies
\[
\mathcal T_{\lfloor A\sqrt d\,L\rfloor}(f)\le C?
\]

The theorem above would immediately imply the unrestricted Salem gap.

There is also a natural route towards the upper bound. The polynomial \(G\) has all its roots on the unit circle, and the argument establishes a connection between its logarithmic potential and the trimmed derivative sum. What we currently have is the implication
\[
\text{small trimmed mass}
\quad\Longrightarrow\quad
\text{controlled logarithmic potential}.
\]

The reverse direction, potentially using integrality and irreducibility, is now particularly interesting.

**The Salem problem remains open.** The gain in this round is a substantially stronger unconditional restriction on hypothetical counterexamples, proved without an interlacer-level assumption. The pole-cancellation estimate was independently checked by another agent. The workspace failure prevented saving the write-up and reading the complete attachment.

---

## 402 · User

**1. APPROACH REGISTRY**

- **Bounded numerator P (§2).** [VERIFIED] The Fejér–Riesz lemma with M = d gives P(0) = 1, zeros at e^{±iθ_i} for i ∈ I, and ‖P‖\_∞ ≤ exp(Cr²/d). So r ≤ c√d gives ‖P‖ ≤ 2.
- **Residues of W = (1−z²)P/G.** [VERIFIED]&#x20;
  - G has degree 2d−2 with simple unimodular roots and none at ±1; the numerator has degree ≤ d+2, so W is proper.
  - G′(u) = u^{d−1}(1 − u^{−2})g′(ρ) and |1 − u²| = |1 − u^{−2}|, so |Res_u W| = |P(u)|·|ρ − R|/|f′(ρ)| ≤ 10/|f′(ρ)|.
  - Two roots u per ρ, and the residues at exceptional roots vanish, so the total mass is ≤ 20T. The factor 1 − z² is what cancels the sin θ.
- **H^{1/2} step.** [VERIFIED, with the right citation] The termwise bound gives only Σ|c_u|^{1/2}, which is too weak. The needed bound ∫|W|^{1/2} dm ≤ C(Σ|c_u|)^{1/2} is Kolmogorov's weak-type (Smirnov) theorem for Cauchy transforms of measures. Then ∫log⁺|W| ≤ 2 log(1 + ∫|W|^{1/2}) ≪ log(2+T).
- **Potential estimate.** [VERIFIED]&#x20;
  - Jensen with A(0) = 1 and ‖A‖ ≤ 4 gives ∫log⁻|A| ≤ log 4.
  - log⁻|G| ≤ log⁺|W| + log⁻|A|, and the mean of log|G| is 0. Hence ∫|log|G|| dm ≪ log(2+T), independent of r.
  - G(e^{−L}) = e^{−(d−1)L} f′(R), and the Poisson kernel is ≤ 2/L. So log f′(R) = (d−1)L + O(log(2+T)/L). Correct.
- **Assembly (§3, §4).** [VERIFIED] h ≍ log(2+T)/L² and r²h ≪ d give r ≤ c√d·L/√(log(2 + log(1/L))). The bounded-mass version (T_r = O(1) forces r/(√d·L) → ∞) is also correct.
- **Proposed reverse direction: controlled potential ⇒ small trimmed mass (§5).** [FALSE without arithmetic] Moving one unimodular root to within ε of another changes ∫|log|G|| by O(1/d), but adds about 1/ε to the inverse-derivative sum. Doing this at more than r roots defeats trimming. Reducible Salem × cyclotomic products behave this way (S₁ = 16.7 in my sample). Any reverse implication must use irreducibility root by root.

**2. STRONGEST RIGOROUS DERIVATION**



**(a) Theorem (audited).** Let L ≤ 1/4, d large, and |I| ≤ c√d·L/√(log(2 + log(1/L))). Then



Σ\_{i∉I, i\<d} 1/|f′(ρ_i)| ≥ (1/16π)·log(1/L) − O(1).



**(b) Unconditional corollaries of the method, with no hypothesis on λ.** Take r = 0, P = 1, and S_int = Σ\_{i\<d} 1/|f′(ρ_i)|.

- ∫\_𝕋 |log|G(e^{it})|| dm ≪ log(2 + S_int), where G = F/((z−λ)(z−1/λ)).
- |log f′(R) − (d−1)L| ≪ log(2 + S_int)/L.
- One-sided, pointwise: f′(R) ≥ λ^{d−2}/(2S_int), from A\_{d−2} = 0.

So bounded inverse-derivative mass forces the conjugate distribution to have L¹ logarithmic discrepancy O(1). That is far stronger than the energy bound O(√(d log d)). The inverse-derivative sum is a faithful measure of second-order discrepancy from above.



**(c) Remaining loss inside the method.**

- The ceiling from the window constraint is r ≲ (dL/log(1/L))^{1/2}. The theorem reaches √d·L, so it is short by a factor L^{−1/2}.
- The loss is the sup bound 2/L on the Poisson kernel applied to an L¹ function.
- Removing it needs the pointwise upper bound log G(e^{−L}) ≤ O(log(2+T) + log(1/L)), that is, a lower bound for |W(e^{−L})|.
- W is zero-free in the disc, so log|W| is harmonic there, but only its L¹ boundary norm is controlled. A pointwise bound would need log⁻|W| not to concentrate within angle L of z = 1. That is the size of G on the arc |t| ≲ L, which is the quantity being estimated. [BLOCKED: circular]

**3. THE EXACT OBSTRUCTION**

- **Status of the chain.** Each theorem (r = 0, log d/log log d, d^{1/4}, d^{1/3}, √d·L) is a lower bound on the trimmed mass along a hypothetical sequence λ → 1. None gives an upper bound. The gap needs:&#x20;

  (U) There are absolute A, C such that every irreducible Salem trace with λ near 1 has T\_{⌊A√d·L⌋}(f) ≤ C. A bound o(log(1/L)) suffices.
- **Why (U) is out of reach now.**&#x20;
  - (U) is a statement about |f′(ρ_i)| = ∏\_{j≠i}|ρ_i − ρ_j| at all but about √d·L roots, with total defect O(1).
  - The known inputs are too weak: disc f ≥ 1 controls only the product over i, the energy bound gives log|f′(ρ_i)| = O(√(d log d)), and Bilu gives o(d).
  - By the counterexample to the reverse direction above, (U) cannot follow from potential-theoretic data of the root set. It must come from integrality at individual roots.
  - No available tool gives a lower bound on |f′(ρ_i)|/d for most i from irreducibility.
- **The one arithmetic handle not yet used.** f′(ρ_i) are the conjugates of a single algebraic integer f′(R), which generates the different of ℤ[R]. (U) says: after discarding about √d·L embeddings, Σ|σ(1/f′(R))| = O(1), while |σ_R(1/f′(R))| ≈ λ^{−d}. So (U) is an ℓ¹ bound on conjugates of an inverse different generator with one exponentially small conjugate. Any proof must use this as a constraint on the different. I have no argument for it. [BLOCKED]

---

## 403 · Assistant

I’ll work on the Poisson-kernel loss and check the exact threshold needed for an upper bound to contradict the trimmed-mass theorem. The distinction between bounded mass and \(o(\log(1/L))\) matters at \(r\asymp\sqrt d\,L\).

---

## 404 · Assistant

The integrality argument gives a strict improvement for bounded trimmed mass. It rules out a fixed fraction of the logarithmic potential concentrating at angle zero. A separate construction reaches \(\sqrt d\) omitted roots when their angles are sufficiently spread out. I’ll spell out the different hypotheses and where the pointwise estimate is still missing.

---

## 405 · Assistant

We found a way around part of the window obstruction in your audit. **The filter does not need all its early coefficients to vanish. It suffices that they are integers.**

This gives a larger unconditional trimming range. Separately, integrality gives a qualitative improvement to the Poisson estimate when the trimmed mass stays bounded.

Put
\[
L=\log\lambda,\qquad K=\log(1/L).
\]

## 1. Improved unrestricted theorem

Along any hypothetical sequence of Salem numbers tending to \(1\), we have
\[
\boxed{
r\le c\sqrt d\,L
\sqrt{\frac{K}{\log(2+K)}}
\quad\Longrightarrow\quad
\mathcal T_r(f)\gg K.
}
\]

The previous theorem permitted
\[
r\le c\frac{\sqrt d\,L}{\sqrt{\log(2+K)}}.
\]

Thus the improvement is a factor of \(\sqrt{\log(1/L)}\), without imposing any separation condition on the exceptional roots.

The multi-agent investigation produced the following construction.

## 2. Allowing integer coefficients in the initial window

Recall that
\[
A_n=\sum_{i=1}^{d}\frac{C_n(\rho_i)}{f'(\rho_i)}
\]
is an integer for every \(n\), and vanishes for \(0\le n\le d-2\).

Previously we constructed a bounded polynomial \(p\) satisfying
\[
p(z)\equiv1\pmod{z^h}.
\]

We can instead seek
\[
\boxed{p(z)\equiv1-z^k\pmod{z^h}}
\]
for some \(1\le k<h\).

Indeed, throughout the filtering window,
\[
\sum_jp_jA_{n-j}=A_n-A_{n-k}\in\mathbb Z,
\]
because the terms with \(j\ge h\) are multiplied by vanishing moments.

The exterior contribution becomes
\[
\frac{\lambda^n p(\lambda^{-1})
+\lambda^{-n}p(\lambda)}{f'(R)}.
\]

Provided the filter is bounded and \(hL\) is sufficiently large,
\[
p(\lambda^{-1})
=1-\lambda^{-k}+O(e^{-hL}).
\]

Since \(1-\lambda^{-k}\gg L\), we lose at most \(O(K/L)\) positions when locating the exponential phase. This is affordable within the existing window.

The advantage is that \(1-z^k\) can be chosen to suppress precisely the regions where the reciprocal of the cancellation polynomial is large.

## 3. A stronger polynomial cancellation lemma

Let \(2r\) prescribed points on the unit circle be closed under complex conjugation.

**Lemma.** For sufficiently large \(h\), with \(h=o(d)\) and \(d/r\gg h\), suppose
\[
\boxed{r^2h\le c\,d\log h.}
\]

Then there exists a real polynomial \(p\) of degree at most \(d/2\), vanishing at all the prescribed points, such that
\[
\|p\|_\infty\le C,\qquad
p(z)\equiv1-z^k\pmod{z^h}
\]
for some \(1\le k\le h^{1/4}\).

Here \(c,C\) are absolute constants.

### Proof

Take the product \(B\) of the normalized, rotated Fejér–Riesz factors from the preceding proof, using factors of length
\[
M=\left\lfloor\frac d{8r}\right\rfloor.
\]

Then
\[
B(0)=1,\qquad
\deg B\le d/4,
\qquad
\|B\|_\infty\le\exp(O(r^2/d)).
\]

Each factor is zero-free in the open unit disk.

Set
\[
s=e^{-1/h}.
\]

Partition the circle into approximately \(\sqrt h\) equal arcs, and let \(n_j\) count the prescribed points in arc \(j\). Define
\[
W_j=\frac{h n_j}{M}.
\]

The total weight satisfies
\[
\sum_j W_j
=\frac{2rh}{M}
\ll\frac{r^2h}{d}
\le c'\log h.
\]

The local Fejér–Riesz estimate gives, for \(z\) in arc \(j\),
\[
\log\frac1{|B(sz)|}
\le C(W_{j-1}+W_j+W_{j+1})+O(1).
\]

For clarity, this follows from the individual logarithmic loss
\[
\ell_M(t)=-\frac12\log(1-K_M(t)),
\]
where \(K_M\) is the normalized Fejér kernel. It satisfies
\[
\|\ell_M\|_1\ll M^{-1},
\qquad
\ell_M(t)\ll \frac1{M^2t^2}
\quad (|t|\ge2\pi/M).
\]

Poisson convolution at radius \(s\) costs \(O(h/M)\) for a nearby point and \(O(1/M)\) for points at angular distance at least a constant multiple of \(h^{-1/2}\).

Now write
\[
V_j=W_{j-1}+W_j+W_{j+1}.
\]

For arcs with \(V_j\ge1\), choose integers
\[
Q_j=\left\lceil e^{C_1V_j}\right\rceil
\]
with \(C_1\) sufficiently large.

Simultaneous Dirichlet approximation supplies an integer
\[
1\le k\le\prod_{V_j\ge1}Q_j
\le h^{1/4}
\]
such that, at every selected arc centre \(\theta_j\),
\[
\left\|\frac{k\theta_j}{2\pi}\right\|
\le\frac1{Q_j}.
\]

The final inequality follows by taking the absolute constant \(c\) in the lemma sufficiently small.

Throughout the corresponding arc,
\[
|1-(sz)^k|
\ll Q_j^{-1}+h^{-1/4}.
\]

This compensates for the large values of \(1/B(sz)\). On the remaining arcs the reciprocal is already bounded. Hence
\[
\boxed{
\sup_{|z|=1}
\left|\frac{1-(sz)^k}{B(sz)}\right|
\ll1.
}
\]

It remains to recover the first \(h\) Taylor coefficients at radius one.

Write
\[
\frac{1-z^k}{B(z)}=\sum_{n\ge0}a_nz^n.
\]

Choose a smooth cutoff \(\psi\), equal to one on \([-1,1]\) and supported on \([-2,2]\). Put
\[
q(z)=\sum_{n=0}^{2h}\psi(n/h)a_nz^n.
\]

The convolution kernel with Fourier coefficients
\[
\psi(n/h)e^{n/h}
\]
has uniformly bounded \(L^1\)-norm, by two summations by parts. Applying it to the bounded function above gives
\[
\|q\|_\infty\ll1.
\]

Finally set \(p=Bq\). It vanishes at all prescribed points, has bounded supremum norm, and satisfies
\[
p(z)=1-z^k+O(z^h).
\]

This proves the lemma. \(\square\)

## 4. Applying the lemma to Salem numbers

Suppose
\[
T=\mathcal T_r(f)\le K.
\]

Your verified potential estimate gives
\[
\left|\log f'(R)-(d-1)L\right|
\ll\frac{\log(2+T)}L.
\]

Therefore we can choose the delay
\[
h\asymp\frac{\log(2+K)}{L^2}.
\]

The extra shift arising from \(1-\lambda^{-k}\) is \(O(K/L)\), which is negligible compared with this delay.

The new filter condition is
\[
r^2h\ll d\log h.
\]

Since \(\log h\asymp K\), this becomes
\[
r^2\ll\frac{dL^2K}{\log(2+K)}.
\]

The filtered sequence is integral, all exceptional contributions vanish, and the remaining Fourier measure has norm \(O(T)\).

The second-derivative exponential-sum argument therefore gives
\[
L^{-1}\ll e^{O(T)}L^{-1/2}.
\]

Consequently
\[
T\gg K,
\]
as claimed.

---

## 5. Integrality also improves the Poisson estimate

Your observation concerning concentration of the logarithmic potential is important. There is a qualitative way to exclude maximal concentration under the bounded-mass hypothesis.

**Proposition.** Suppose \(\lambda_i\to1\), \(r_i=o(\sqrt{d_i})\), and
\[
\mathcal T_{r_i}(f_i)=O(1).
\]
Then
\[
\boxed{
\log f_i'(R_i)
=(d_i-1)L_i+o(1/L_i).
}
\]

The existing estimate has \(O(1/L_i)\) in place of \(o(1/L_i)\).

### Argument

Use the first cancellation numerator \(P_i\) from your audit. Since \(r_i^2/d_i\to0\),
\[
P_i(0)=1,\qquad \|P_i\|_\infty=1+o(1).
\]

Thus \(P_i\to1\) locally uniformly in the disk.

Consider
\[
W_i(z)=\frac{(1-z^2)P_i(z)}{G_i(z)}.
\]

The bounded trimmed mass implies that \(W_i\) are Cauchy transforms of measures of uniformly bounded total variation.

After passing to a subsequence, they converge locally uniformly to a Cauchy transform \(W_\infty\).

But
\[
W_i(z)=
\frac{(1-z^2)(1-R_i z+z^2)P_i(z)}{F_i(z)}.
\]

Because \(F_i\) has integer coefficients and constant term one, \(R_i\to2\), and \(P_i\to1\), the Taylor coefficients of \(W_\infty\) are integers.

We can now use a rigidity property of Cauchy transforms.

**Lemma.** A Cauchy transform of a finite complex circle measure whose Taylor coefficients are integers is rational.

To see this, its coefficients are bounded integers, hence take finitely many values. Write its representing measure as the sum of absolutely continuous and singular parts. By analytic peak-function approximation on a compact null set carrying almost all the singular mass, choose a polynomial
\[
Q(z)=1+q_1z+\cdots+q_mz^m
\]
such that, for all sufficiently large \(n\),
\[
|a_n+q_1a_{n-1}+\cdots+q_ma_{n-m}|<1/2.
\]

The absolutely continuous part tends to zero by the Riemann–Lebesgue lemma. The singular part is made small by the choice of \(Q\).

Consequently \(a_n\) is uniquely determined by the preceding \(m\) integer coefficients. There are finitely many possible states, so the sequence is eventually periodic. This proves rationality.

Returning to \(W_\infty\), we obtain a rational limiting function with \(W_\infty(0)=1\).

The functions \(W_i\) are zero-free inside the disk. Their positive logarithms are uniformly integrable by the bounded Cauchy-transform estimate. The negative logarithms have bounded integral by Jensen.

Any weak limit of their signed boundary logarithms is determined by the harmonic function \(\log|W_\infty|\). Since \(W_\infty\) is rational, the limiting logarithmic measure has no atoms.

In particular, no fixed positive mass of \(\log^-|W_i|\) can concentrate at angle zero.

The Poisson kernel estimate consequently improves to
\[
L_i|\log|W_i(e^{-L_i})||\longrightarrow0.
\]

The normalized numerators contribute \(o(1)\) after the same scaling, giving the proposition.

This uses integrality of the original Salem polynomials, even though the intermediate cancelling numerators are real polynomials.

## 6. Combining both improvements

Under the bounded-mass hypothesis, the preceding proposition allows
\[
h=o(L^{-2}),
\]
while retaining \(h\ge L^{-3/2}\), say.

The strengthened filter condition
\[
r^2h\ll d\log h
\]
then accommodates every fixed multiple of
\[
\sqrt d\,L\sqrt{\log(1/L)}.
\]

Thus we obtain the stronger qualitative obstruction
\[
\boxed{
\mathcal T_r(f)=O(1)
\quad\Longrightarrow\quad
\frac{r}{\sqrt d\,L\sqrt{\log(1/L)}}\longrightarrow\infty.
}
\]

## 7. What remains

The progression is now:

| Method | Arbitrary exceptional roots permitted |
|---|---:|
| Translation packing | \(c\log d/\log\log d\) |
| Initial cancellation | \(d^{1/4-o(1)}\) |
| Deleted-factor potential | \(d^{1/3-o(1)}\) |
| Bounded numerator | \(\displaystyle c\sqrt d\,L/\sqrt{\log(2+K)}\) |
| Integer initial coefficients | \(\displaystyle c\sqrt d\,L\sqrt{K/\log(2+K)}\) |
| Bounded-mass contradiction | \(\displaystyle A\sqrt d\,L\sqrt K\), every fixed \(A\) |

The more interesting development is the rationality argument in Section 5. It supplies an arithmetic restriction on the possible concentration of logarithmic potential, addressing the circularity identified in your audit.

The next substantial target is a **quantitative version of that rigidity**. In particular, proving
\[
\log G(e^{-L})=O(\log(1/L))
\]
under bounded trimmed mass would give a delay of order \(K/L\). Combined with the integer-coefficient filter, this would permit removing \(c\sqrt{dL}\) arbitrary roots.

The unrestricted Salem gap remains open. The new filter argument was independently checked during the multi-agent investigation. The qualitative Poisson improvement deserves a further audit, particularly the passage from rationality of the limiting Cauchy transform to uniform control of boundary concentration.

---

## 406 · User

Go ahead with that quantitative version of that rigidity.

---

## 407 · Assistant

I’ll work on the finite-scale version of the rigidity argument, with \(O(\log(1/L))\) as the target. I’ll also check whether the boundary-concentration argument gives a rate by itself.

---

## 408 · Assistant

The finite argument now gives more than the requested pointwise estimate. It forces a long stretch of integer coefficients to have very few nonzero terms. Evaluating that sparse polynomial near the real Salem root gives a contradiction for bounded trimmed mass, even after removing a small fixed multiple of \(\sqrt d\) roots. I’m checking how the constants depend on the mass.

---

## 409 · Assistant

We have a substantially stronger result. The qualitative rigidity argument can be made quantitative using the **McGehee–Pigno–Smith inequality** for exponential sums. Moreover, combining it with the fact that the Salem polynomial has an interior real zero gives a direct contradiction under a bounded trimmed-mass hypothesis.

The resulting trimming scale reaches a fixed multiple of \(\sqrt d\), with the multiple depending on the proposed mass bound. This removes the dependence on \(L=\log\lambda\) from that scale.

## 1. Main result

Let \(f\) be a Salem trace polynomial of degree \(d\), and write
\[
\mathcal T_r(f)=
\min_{|I|\le r}
\sum_{\substack{i<d\\i\notin I}}
\frac1{|f'(\rho_i)|}.
\]

**Theorem.** For every fixed \(B>0\), there exist \(c_B,\varepsilon_B>0\) such that
\[
1<\lambda<1+\varepsilon_B
\quad\Longrightarrow\quad
\boxed{\mathcal T_{\lfloor c_B\sqrt d\rfloor}(f)>B.}
\]

In particular, along any sequence of Salem numbers tending to \(1\),
\[
\boxed{
r=o(\sqrt d)
\quad\Longrightarrow\quad
\mathcal T_r(f)\longrightarrow\infty.
}
\]

The proof uses the arithmetic of the original Salem polynomial through an integral Taylor series. It also supplies the requested quantitative version of the rigidity lemma.

---

## 2. The arithmetic Taylor series

Use the previous notation
\[
R=2\cosh L,\qquad \Delta=R-2,
\]
and
\[
F(z)=z^df(z+z^{-1}),\qquad
G(z)=\frac{F(z)}{1-Rz+z^2}.
\]

Suppose that an exceptional set \(I\) of size \(r\) leaves mass \(T\le B\). Put
\[
\delta=\frac{r^2}{d}.
\]

Choose the normalized outer polynomial \(P\) from the cancellation construction, with
\[
P(0)=1,\qquad \deg P\le d,\qquad
\|P\|_\infty\le e^{C\delta}.
\]

It vanishes at the selected conjugate pairs.

Recall the rational function
\[
W(z)=\frac{(1-z^2)P(z)}{G(z)}.
\]

Its partial fractions give a complex measure \(\mu\) of total variation \(O(B)\) representing its Taylor coefficients.

Now introduce
\[
\boxed{
A(z)=\frac{(1-z^2)(1-z)^2}{F(z)}
=\sum_{n\ge0}a_nz^n.
}
\]

Because \(F\) is integral and \(F(0)=1\),
\[
a_n\in\mathbb Z,\qquad a_0=1.
\]

We have the exact relation
\[
W(z)=D(z)A(z),
\]
where
\[
D(z)=P(z)\left(1-\frac{\Delta z}{(1-z)^2}\right).
\]

Two properties will be decisive:

- \(D\) is close to \(1\) in a suitable finite-coefficient norm.
- At \(p=e^{-L}\), we have \(D(p)=0\), whereas \(W(p)\ne0\).

The second property uses the genuine Salem signature.

## 3. Quantitative rigidity through Littlewood's inequality

The McGehee–Pigno–Smith inequality states that for increasing integer frequencies \(n_1<\cdots<n_s\),
\[
\int_{\mathbb T}
\left|\sum_{j=1}^s b_jz^{n_j}\right|\,dm
\ge c\sum_{j=1}^s\frac{|b_j|}{j}.
\]

In particular, an integer polynomial of bounded \(L^1\)-norm has a bounded number of nonzero coefficients.

We need a finite-prefix version because \(A\) has a pole inside the disk.

### Lemma — quantitative sparsity

For every fixed \(B\), there exist \(M_B<\infty\) and positive constants \(\eta_B,\delta_B\) such that, if
\[
T\le B,\qquad \delta\le\delta_B,
\]
then the first
\[
m=\left\lfloor\frac{\eta_B}{L^2}\right\rfloor
\]
Taylor coefficients of \(A\) contain at most \(M_B\) nonzero entries.

Moreover, their absolute values are bounded in terms of \(B\).

### Proof

First observe that the representing measure for \(W\) has an unusually long block of vanishing negative Fourier coefficients.

Indeed,
\[
\deg G=2d-2,\qquad
\deg((1-z^2)P)\le d+2.
\]

Expanding the partial fractions at infinity shows that
\[
\widehat\mu(-j)=0,\qquad 1\le j\le d-5.
\]

This permits a Fejér convolution of length \(2m\) that produces an analytic polynomial of bounded \(L^1\)-norm. Voutier's bound ensures \(2m<d-5\) eventually.

Let \(Q\) consist of the first \(M\) nonzero Taylor coefficients of \(A\), assuming these occur before index \(m\).

Since \(P(0)=1\),
\[
\|P-1\|_2^2
=\|P\|_2^2-1
\ll\delta.
\]

Consequently the contribution of \(P-1\) to the correction \((D-1)Q\) has \(L^1\)-norm at most
\[
O(\sqrt\delta)\|Q\|_{\ell^1}.
\]

For the other contribution, note that the polynomial
\[
\left(\frac{1-z^{2m+1}}{1-z}\right)^2
\]
agrees with \((1-z)^{-2}\) through degree \(2m\) and has circle \(L^1\)-norm exactly \(2m+1\).

Thus the Fejér-truncated correction satisfies
\[
\boxed{
\|\operatorname{Fej}_{2m}((D-1)Q)\|_1
\ll
(\sqrt\delta+\Delta m)\|Q\|_{\ell^1}.
}
\]

The coefficients of \(Q\) are bounded inductively. Indeed, the coefficients of \(W\) are bounded by \(O(B)\), and for \(1\le j\le m\),
\[
|[z^j](D-1)|\ll\delta+\Delta m.
\]

Choosing \(\delta_B,\eta_B\) sufficiently small relative to \(M\) gives
\[
\|Q\|_{\ell^1}\ll_B M.
\]

Now consider
\[
\operatorname{Fej}_{2m}\big(W-(D-1)Q\big).
\]

Through the final index of \(Q\), its coefficients agree with those of \(Q\), multiplied by Fejér weights at least \(1/2\).

All remaining coefficients occur later. This is precisely where the ordered version of the McGehee–Pigno–Smith inequality is useful.

It gives
\[
c\log M
\ll
B+C_BM(\sqrt\delta+\Delta m).
\]

Choose \(M\) sufficiently large depending only on \(B\), and subsequently choose \(\delta_B,\eta_B\) sufficiently small.

Since \(\Delta\sim L^2\), the displayed inequality becomes impossible.

This proves the lemma. \(\square\)

The important point is the length \(c_B/L^2\). Qualitative compactness only gave eventual agreement at each fixed frequency.

---

## 4. Obtaining the requested pointwise estimate

First consider the range
\[
\delta=O(L).
\]

The sparse-prefix lemma gives an integer polynomial
\[
Q(z)=1+\sum_{j=1}^{s}b_jz^{n_j},
\qquad s\le M_B,
\]
agreeing with \(A\) through degree \(m\).

We need a lower bound for \(Q\) at some point close to \(1\).

Choose
\[
z_j=e^{-(2+j)L},\qquad 0\le j\le s.
\]

The values \(Q(z_j)\) are combinations of the exponentials \(e^{-Ln_\ell j}\).

Applying the difference operator that annihilates all nonconstant terms gives
\[
\max_{0\le j\le s}|Q(z_j)|
\ge
2^{-s}\prod_{\ell=1}^{s}(1-e^{-Ln_\ell}).
\]

Since \(n_\ell\ge1\),
\[
\boxed{\max_j|Q(z_j)|\gg_B L^{M_B}.}
\]

The approximation of \(W\) by \(DQ\) at these points has exponentially small error, because their Taylor coefficients agree through order \(m\):
\[
|W(z_j)-D(z_j)Q(z_j)|
\ll_B L^{-O(1)}e^{-2mL}.
\]

Meanwhile, outer-factor Harnack gives
\[
\log|P(z_j)|\ge -O_B(\delta/L).
\]

The remaining factor in \(D\) is bounded away from zero at each \(z_j\).

Therefore at some \(z_j\),
\[
\log|W(z_j)|
\ge
-O_B\left(\log(1/L)+\frac{\delta}{L}\right).
\]

Since \(W\) is zero-free in the disk and satisfies
\[
|W(z)|\ll_B\frac1{1-|z|},
\]
we can apply Harnack's inequality to
\[
\log(C_B/L)-\log|W(z)|
\]
on the disk of radius \(e^{-L/2}\).

The points \(z_j\) and \(e^{-L}\) have bounded relative hyperbolic distance depending only on \(B\).

It follows that
\[
\log|W(e^{-L})|
\ge
-O_B\left(\log(1/L)+\frac{\delta}{L}\right).
\]

Returning to \(G\), we obtain
\[
\boxed{
\log G(e^{-L})
\le
O_B\left(\log(1/L)+\frac{r^2}{dL}\right).
}
\]

In particular, whenever \(r^2\ll dL\), this gives exactly the desired estimate
\[
\boxed{\log G(e^{-L})=O_B(\log(1/L))}
\]
as an upper bound.

This replaces the previous \(O_B(1/L)\) estimate.

## 5. A stronger contradiction from the Salem pole

There is more information available than the pointwise estimate alone.

Recall that
\[
D(e^{-L})=0.
\]

Since \(W-DQ\) vanishes through degree \(m\), evaluating it directly at \(p=e^{-L}\) yields
\[
|W(p)|
\ll_B L^{-O(1)}e^{-mL}.
\]

Consequently,
\[
\boxed{
\log|W(p)|
\le-\frac{\eta_B}{L}+O_B(\log(1/L)).
}
\]

But the preceding Harnack argument gives
\[
\log|W(p)|
\ge
-C_B\left(\log(1/L)+\frac{\delta}{L}\right).
\]

Combining these,
\[
\eta_B
\le
C_B\delta+O_B(L\log(1/L)).
\]

Choose \(\delta_B\) smaller still, so that
\[
C_B\delta_B<\eta_B/2.
\]

This is impossible for sufficiently small \(L\).

Thus \(T\le B\) is impossible whenever
\[
r^2/d\le\delta_B.
\]

This proves the main theorem. \(\square\)

---

## 6. Progress towards the unrestricted Salem gap

The successive improvements can now be summarized as follows.

| Method | Arbitrary exceptional roots permitted |
|---|---:|
| Translation packing | \(c\log d/\log\log d\) |
| Initial polynomial filter | \(d^{1/4-o(1)}\) |
| Deleted-factor estimate | \(d^{1/3-o(1)}\) |
| Bounded numerator | \(\sqrt d\,L/\sqrt{\log(2+K)}\) |
| Integer initial coefficients | \(\sqrt d\,L\sqrt{K/\log(2+K)}\) |
| Quantitative arithmetic rigidity | **\(c_B\sqrt d\)** for bounded mass \(B\) |

Here \(K=\log(1/L)\).

The latest argument is particularly relevant to the unrestricted problem because it uses the integer coefficients of \(F\) twice, through the original moment identities and through the integral Taylor coefficients of its reciprocal.

### The remaining target

We now only need an upper bound of the form
\[
\boxed{
\text{There exists }r(d)=o(\sqrt d)
\text{ such that }\mathcal T_{r(d)}(f)=O(1)
}
\]
for Salem traces sufficiently close to \(1\).

The theorem proves that this is incompatible with a sequence approaching \(1\).

There is an alternative direction worth pursuing as well. If the sparse-prefix argument could be extended from \(\delta=r^2/d\) small to a parameter measuring the actual angular distribution of the exceptional roots, we could potentially remove substantially more than \(\sqrt d\) roots. The obstruction is now concentrated in the estimate
\[
\|P-1\|_2\ll r/\sqrt d.
\]

**The unrestricted Salem problem remains open.** The finite rigidity argument and the direct contradiction at the Salem pole are the strongest advances of this round. The agents independently checked the main ingredients, including the negative Fourier-moment vanishing and the \(L^1\) correction estimate. The full combined proof above is a research derivation and has not yet been saved or independently checked in its entirety.

---

## 410 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000f1ac82109650c9805948a0b9","fileName":"Pasted text.txt","preview":"**1. APPROACH REGISTRY** All checks below are by hand; nothing was computed thi…"}

## My request:
**1. APPROACH REGISTRY**



All checks below are by hand; nothing was computed this round. This note predates the McGehee–Pigno–Smith result I audited in my previous reply (that result's table already lists the "integer initial coefficients" row), so I assess it relative to that theorem.

- **Integer window (§2).** [VERIFIED]&#x20;
  - If p ≡ 1 − z^k mod z^h and deg p ≤ d/2, then on the window Σ_j p_j A\_{n−j} = A_n − A\_{n−k} ∈ ℤ, because every delay j ≥ h lands in |m| ≤ d−2.
  - Root i contributes (e^{inθ_i}p(e^{−iθ_i}) + c.c.)/f′(ρ_i), so zeros of p at e^{±iθ_i} remove it. No dilation z ↦ z^h is needed.
  - p(1/λ) = 1 − λ^{−k} + O(e^{−hL}/L). The paper's stated error O(e^{−hL}) is missing the factor 1/L, which is harmless since hL ≫ K.
  - The effective exterior weight is ≥ wL(1 − o(1)), so n₀ shifts by at most K/L ≪ h.
- **Cancellation lemma (§3), r²h ≤ c·d·log h.** [VERIFIED]&#x20;
  - The Poisson kernel at radius e^{−1/h} applied to ℓ_M (mass ≪ 1/M, width 1/M ≪ 1/h) costs ≤ 2h/M for a nearby point and O(1/M) at angular distance ≥ h^{−1/2}. Far points cost O(r²/d) in total. Hence log(1/|B(sz)|) ≤ C·V_j + O(1) on arc j.
  - ΣW_j = 16r²h/d ≤ 16c·log h, so ∏Q_j ≤ exp(48(C₁+1)c·log h) ≤ h^{1/4} for small c.
  - Dirichlet gives k ≤ ∏Q_j with |1 − (sz)^k| ≪ Q_j^{−1} + h^{−1/4} on each selected arc, and e^{CV_j} ≤ min(Q_j, h^{1/4}). So (1 − (sz)^k)/B(sz) is bounded.
  - The multiplier ψ(n/h)e^{n/h}, extended smoothly to n < 0, has bounded L¹ kernel. Then q is bounded, real, of degree ≤ 2h, and p = Bq satisfies p ≡ 1 − z^k mod z^h.
- **Theorem §1.** [VERIFIED] With h ≍ log(2+K)/L² and log h ≍ K: for r ≤ c√d·L·√(K/log(2+K)), T_r ≥ c′K. The side condition d/r ≫ h holds.
- **Rationality proposition (§5).** [CORRECT, but VACUOUS]&#x20;
  - The lemma is the one-sided Helson-type statement. The sketch works using the multiplier (1 − φ^N)/(1 − φ(0)^N), with φ a peak function on a compact null set carrying the singular mass.
  - The no-concentration step is valid: log⁺|W_i| is uniformly integrable (from the H^{1/2} bound), and the limit measure of log|W_i| dm is that of a rational zero-free function, which has no atoms. So log⁻|W_i| cannot concentrate at angle 0.
  - However, the hypothesis (λ_i → 1, r_i = o(√d_i), T\_{r_i} = O(1)) is contradictory by the McGehee–Pigno–Smith theorem. So §5 and §6 describe an empty case.

**2. STRONGEST RIGOROUS DERIVATION**



Current state of the necessary conditions. Here L = log λ ≤ 1/4, K = log(1/L), and d is large.

- **(N1)** s(f) ≥ (1/8π)·log(1/(6400·L)), where s(f) is the minimum of Σ_σ|σ(β)| over nonzero β ∈ ℤ[R]^∨.
- **(N2)** T_r(f) ≥ cK for every r ≤ c√d·L·√(K/log(2+K)). (This note.)
- **(N3)** For each B: T\_{⌊c_B√d⌋}(f) > B once λ < 1 + ε_B, with c_B, ε_B = e^{−O(B)}. (McGehee–Pigno–Smith.)
- **(N4)** Under T_I ≤ B and |I|² ≤ δ_B·d: F ≡ (1−z²)(1−z)²/Q mod z^{η_B/L²}, with Q ∈ ℤ[z] having at most M_B terms.

(N2) and (N3) are not comparable. (N3) reaches a constant multiple of √d but with trimming constant e^{−O(B)}, which is a power of L when B ≍ K. (N2) keeps the full bound cK at the scale √d·L·√K.



**Unified consequence.** Along any λ_i → 1, T\_{r_i}(f_i) → ∞ for every r_i = o(√d_i).



**3. THE EXACT OBSTRUCTION**

- **The chain is saturated.** Arbitrary clustered exceptional sets cannot be pushed beyond c√d inside this method: any P with P(0) = 1 vanishing at r clustered points has ‖P−1‖₂ ≳ r/√d. Further refinement would only improve constants or logarithmic factors. No statement in the chain bounds T_r from above.
- **Missing statement, unchanged:**&#x20;

  (U) For irreducible Salem traces of large degree with λ < λ₀: T\_{r(d)}(f) ≤ B for some fixed B and some r(d) = o(√d).

  (U) with (N3) gives the Salem conjecture.
- **Why (U) is blocked.**&#x20;
  - It is an ℓ¹ lower-bound statement on the conjugates |σ(f′(R))|, outside o(√d) embeddings.
  - It fails for Salem × cyclotomic products, so it cannot follow from root-distribution data (Bilu, energy, discriminant).
  - It needs irreducibility at individual roots, and no such tool exists.
  - Data: S₁ ≤ 1.73 on 324 irreducible examples. This is consistent with (U), but supplies no mechanism. [BLOCKED]
- **Recommendation.** Stop sharpening the necessary conditions. Two directions could actually close the gap:&#x20;
  1. **Unconditional sparsity.** Prove a bound on the number of nonzero coefficients of (1−z²)(1−z)²/F up to index η/L² directly from arithmetic, which is (N4) without the mass hypothesis. Then the pole argument at p = e^{−L} finishes without (U).
  2. **A structural upper bound on Σ_σ|σ(1/f′(R))|**, using that f′(R) generates the different of ℤ[R] and has one exponentially large conjugate.

  I have no proof of either.

---

## 411 · Assistant

I’ll focus on the two proposed routes to closure. First I’ll check whether sparsity alone supplies the estimate at the Salem pole, since the earlier proof also used bounded residues.

---

## 412 · Assistant

The sparse-prefix argument needs one more estimate. I found a way to quantify it: if the prefix is sparse, the inverse-derivative mass must grow exponentially in \(1/L\), even after trimming. I’ll check the constants and give an example showing why the pole alone cannot close the proof.

---

