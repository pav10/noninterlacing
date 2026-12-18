# Noninterlacing Codex chat: messages 491–519

[Archive index](README.md)

## 491 · Assistant

We obtained a new arithmetic descent criterion. It uses global minimality in a substantially stronger way than the earlier quadratic-form and modular-rank arguments.

There is also a rigidity theorem showing that, in the high-rank case, the four-moment relations from the preceding round cannot lift independently.

The main advance is a **degree-independent bound on the possible denominator of a lifted relation**, subject to its interior and exterior sizes.

The unrestricted Salem problem remains open.

# 1. The setup — distinguish scalar and full divisibility

Let
\[
\gamma=\frac{g(R)}{f'(R)}
\]
be a totally positive codifferent element of minimum trace \(j\).

Among all such minimizers, choose one maximizing the exterior embedding
\[
s=\sigma_R(\gamma).
\]

Recall that
\[
L=\log\lambda,\qquad K=\log(1/L).
\]

For \(P\in\mathbb Z[x]\), there are two different arithmetic conditions:
\[
\operatorname{Tr}(\gamma P(R))\equiv0\pmod m
\tag{A}
\]
and
\[
gP\equiv0\pmod{m,f}.
\tag{B}
\]

Condition (B) is equivalent to
\[
\frac{\gamma P(R)}m\in\mathbb Z[R]^\vee.
\]

It implies (A), but the reverse implication is generally false.

The point of the investigation is that if (B) holds, we can use **every shifted moment** of the resulting element. This produces many simultaneous integer constraints from a single lift.

---

# 2. A new global ordering principle

The following observation is the foundation of the new argument.

## Lemma 1

Suppose
\[
\delta\in\mathbb Z[R]^\vee,\qquad
\delta_R>0,
\]
and
\[
|\delta_i|<\gamma_i,\qquad i<d.
\]

Then
\[
\boxed{\operatorname{Tr}\delta\geq1.}
\tag{91}
\]

### Proof

The element \(\gamma+\delta\) is totally positive.

By global minimality,
\[
\operatorname{Tr}(\gamma+\delta)\geq j.
\]

Equality would produce another minimizer with strictly larger exterior embedding, contrary to our choice of \(\gamma\).

Since the trace is integral, it must increase by at least one. \(\square\)

This elementary fact excludes the plateaux that complicated our earlier moment arguments.

It also gives a constructive interpretation.

Whenever we can produce a \(\delta\) satisfying the embedding conditions but with nonpositive trace, we have obtained either:

- a strictly smaller positive codifferent trace; or
- a minimizer with larger exterior embedding.

The second move cannot continue indefinitely, since there are finitely many totally positive codifferent elements of a fixed trace.

---

# 3. Full divisibility forces strictly increasing integer moments

Suppose (B) holds, and write
\[
\beta=\frac{\gamma P(R)}m.
\]

Choose the sign so that \(\beta_R>0\). Put
\[
V=\max_{i<d}|P(\rho_i)|,
\qquad
\tau=s|P(R)|.
\]

Define
\[
T_n=\operatorname{Tr}(\beta C_n(R))\in\mathbb Z,
\]
using \(C_0=2\).

## Theorem 2

If
\[
m\geq4V,
\]
then
\[
\boxed{T_{n+1}-T_n\geq1\qquad(n\geq0).}
\tag{92}
\]

Consequently,
\[
\boxed{m\ll L(jV+\tau).}
\tag{93}
\]

### Proof

Consider
\[
\delta_n=\beta\bigl(C_{n+1}(R)-C_n(R)\bigr).
\]

At the exterior embedding,
\[
C_{n+1}(R)>C_n(R),
\]
so \((\delta_n)_R>0\).

At every interior embedding,
\[
|C_{n+1}(\rho_i)-C_n(\rho_i)|<4.
\]

Therefore
\[
|(\delta_n)_i|
<
\frac{4V}{m}\gamma_i
\leq\gamma_i.
\]

Lemma 1 now gives (92).

Summing until \(N=\lfloor1/L\rfloor\), we have
\[
N\leq T_N-T_0.
\]

On the other hand,
\[
T_N-T_0
\leq
\frac{4jV+2\tau(\cosh 1-1)}m.
\]

Rearranging proves (93). \(\square\)

### Immediate consequence

Suppose a bounded-cost moment combination satisfies
\[
V=O(1),\qquad \tau=O(j).
\]

Then any full lift with \(m\geq4V\) forces
\[
j\gg\frac1L.
\]

This is already much larger than the previously established necessary condition \(j\gg K\).

But we can strengthen the argument considerably.

---

# 4. The main new result — uniqueness of all bounded-fold sums

Instead of comparing consecutive moments, compare arbitrary sums of moments.

## Theorem 3 — Additive rigidity of lifted moments

Suppose
\[
gP\equiv0\pmod{m,f},
\qquad P(R)\ne0.
\]

Let \(V,\tau,T_n\) be as above.

For every positive integer \(k\) satisfying
\[
4kV<m
\]
and every \(H<d\), the \(\binom{H+k}{k}\) unordered \(k\)-term sums
\[
T_{n_1}+\cdots+T_{n_k},
\qquad
0\leq n_1\leq\cdots\leq n_k\leq H,
\]
are all distinct.

Consequently,
\[
\boxed{
\binom{H+k}{k}
\leq
1+\frac{4k}{m}
\left(jV+\tau e^{HL}\right).
}
\tag{94}
\]

### Proof

Take two distinct multisets of indices and form
\[
A(x)=\sum_{\ell=1}^{k}C_{n_\ell}(x)
-\sum_{\ell=1}^{k}C_{r_\ell}(x).
\]

The polynomial \(A\) is nonzero because the Chebyshev polynomials are linearly independent.

Its degree is less than \(d\), so irreducibility ensures
\[
A(R)\ne0.
\]

Choose the orientation of the difference so that \(A(R)>0\).

Then
\[
\delta=\beta A(R)
\]
has positive exterior embedding. Moreover, at each interior embedding,
\[
|\delta_i|
\leq\frac{4kV}{m}\gamma_i
<\gamma_i.
\]

By Lemma 1,
\[
\operatorname{Tr}\delta\geq1.
\]

Hence the two integer moment sums are different.

There are \(\binom{H+k}{k}\) such multisets, and every moment satisfies
\[
|T_n|\leq
\frac{2jV+2\tau e^{HL}}m.
\]

Counting the integers in the resulting interval proves (94). \(\square\)

This theorem has an interesting interpretation. A successful full lift forces the integer moment sequence to behave like a \(B_k\)-set, the higher-order generalization of a Sidon set.

Our preceding investigation sought to exploit additive relations among moments. Global minimality now tells us that, after a sufficiently large full lift, **all such short additive relations are forbidden**.

## 5. Quantitative consequences

Take
\[
H=\left\lfloor\frac1L\right\rfloor.
\]

Along a hypothetical sequence approaching one, \(H<d\) by Voutier.

For every fixed \(k\) with \(m>4kV\), equation (94) gives
\[
\boxed{
m\ll_k L^k(jV+\tau).
}
\tag{95}
\]

For a bounded-cost combination with \(\tau=O(jV)\), we obtain:

| Full-lift condition | Necessary growth of \(j\) |
|---|---:|
| \(m>4V\) | \(j\gg L^{-1}\) |
| \(m>8V\) | \(j\gg L^{-2}\) |
| \(m>12V\) | \(j\gg L^{-3}\) |
| \(m>20V\) | \(j\gg L^{-5}\) |
| \(m>4kV\) | \(j\gg_k L^{-k}\) |

We can also optimize the choice of \(H\).

Taking
\[
H=\lfloor k/L\rfloor
\]
when \(k/L<d\), we have
\[
\binom{H+k}{k}\geq (H/k)^k
\]
and \(e^{HL}\leq e^k\).

Thus the same method gives, with absolute implied constants,
\[
m\ll k(CL)^k(jV+\tau).
\tag{96}
\]

The exponential cost in the exterior coordinate is absorbed by the combinatorial growth of the number of sums.

This gives a much sharper obstruction than merely bounding the degree of \(P\).

---

# 6. Application to the signed relations from the preceding round

Recall that we constructed
\[
Q(x)=P(x)-h
\]
with
\[
\operatorname{Tr}(\gamma Q(R))=0,
\qquad
\max_{i<d}|P(\rho_i)|\leq V<h.
\]

The resulting trace-zero element
\[
\beta=\gamma Q(R)
\]
has the desired sign pattern, with exterior weight
\[
w\leq j(h+V).
\]

We would like to divide it by an integer \(m\).

A direct application of Theorem 3 is problematic because
\[
\|Q\|_{\mathrm{int}}\leq h+V
\]
may be larger than \(m\).

There is, however, an additional reduction.

Suppose
\[
g(P-h)\equiv0\pmod{m,f}.
\]

For arbitrary integers \(a,b\), we also have
\[
g\bigl(aP-ah+bm\bigr)\equiv0\pmod{m,f}.
\]

By Dirichlet approximation, for each positive integer \(B\), we can choose
\[
1\leq a\leq B
\]
and \(b\in\mathbb Z\) with
\[
|ah-bm|\leq\frac{m}{B+1}.
\]

Hence the new polynomial
\[
P_0=aP-ah+bm
\]
satisfies
\[
\|P_0\|_{\mathrm{int}}
\leq BV+\frac{m}{B+1}.
\]

Its exterior cost satisfies
\[
s|P_0(R)|\ll Bj(h+V)+jm.
\]

Choose \(B\) proportional to \(k\). Then whenever
\[
m>Ck^2V,
\]
we can arrange
\[
4k\|P_0\|_{\mathrm{int}}<m.
\]

Theorem 3 applies.

In particular, for fixed \(k\),
\[
\boxed{
m>Ck^2V
\quad\Longrightarrow\quad
m\ll_k L^k j(h+V+m).
}
\tag{97}
\]

This is useful because the threshold depends on the oscillatory part \(V\), rather than the much larger constant term \(h\).

The arithmetic interpretation is that the constant shift can be reduced modulo the proposed denominator before testing the full divisibility.

---

# 7. A second obstruction — uniqueness of balanced polynomial lifts

The agent studying simultaneous congruences found another strong result. It applies even when the starting frequency \(n_0\) is much larger than the degree.

For a prime \(p\), define
\[
r_p=d-\deg\gcd(\bar f,\bar g).
\]

Write
\[
G_p=\frac{\bar f}{\gcd(\bar f,\bar g)}.
\]

Full divisibility modulo \(p\) means precisely
\[
G_p\mid P.
\]

For a polynomial \(A(z)\) supported in \([0,N]\), write
\[
U_a(A)=z^aA(z)+z^{-a}A(z^{-1}).
\]

A balanced four-moment relation corresponds to
\[
A(1)=0.
\]

## Theorem 4

Suppose \(r_p>2N\) and
\[
U_a(A)\equiv h\pmod{G_p(z+z^{-1})},
\]
where
\[
h\ne0\pmod p,\qquad A(1)=0.
\]

Then every other lift on the same window,
\[
U_a(B)\equiv k\pmod{G_p(z+z^{-1})},
\]
is proportional to the first modulo \(p\):
\[
\boxed{hB=kA.}
\tag{98}
\]

### Proof

It suffices to show that the kernel of \(U_a\) on this window is zero.

Suppose otherwise that
\[
U_a(C)=0
\]
for a nonzero polynomial \(C\) supported in \([0,N]\).

Write
\[
A^*=A(z^{-1}),\qquad C^*=C(z^{-1}),
\qquad
D=AC^*-A^*C.
\]

Eliminating \(z^a\) from the two lift relations yields
\[
D^2=-h^2CC^*
\]
modulo the reciprocal lift of \(G_p\).

The Laurent support of the difference lies in \([-2N,2N]\), while the reciprocal lift has degree \(2r_p>4N\).

The identity must therefore hold exactly over \(\mathbb F_p(z)\).

Dividing by \(C^2\), we get
\[
\left(A\frac{C^*}{C}-A^*\right)^2
=-h^2\frac{C^*}{C}.
\]

As \(z\to1\), the quotient \(C^*/C\) tends to
\[
(-1)^{\operatorname{ord}_1 C}.
\]

The left-hand side tends to zero, since \(A(1)=0\), while the right-hand side is nonzero.

This is impossible. \(\square\)

This result matters for our planned lifting strategy.

The preceding fourfold-density theorem produced many distinct scalar moment relations. But in the high-rank regime, at most one independent coefficient pattern can lift to a nonzero scalar modulo a given prime.

The passage from scalar abundance to full divisibility is therefore highly constrained.

---

# 8. The small-resultant case is even more rigid

There is a complementary argument based on the norm of the proposed multiplier.

Put
\[
M=|\operatorname{Res}(f,g)|.
\]

Suppose
\[
g(h-P)\equiv0\pmod{m,f}.
\]

Consider
\[
u=\frac{h-P(R)}m.
\]

Its denominator ideal contains both \(m\mathcal O\) and \(g(R)\mathcal O\). Thus the corresponding denominator index is at most
\[
C=\gcd(M,m^d).
\]

For every integer \(\ell\), provided \(u\ne\ell\),
\[
|N(u-\ell)|\geq C^{-1}.
\]

Choose \(\ell\) nearest to \(h/m\). Then
\[
|\sigma_i(u)-\ell|
\leq\frac12+\frac Vm
\qquad(i<d).
\]

At the exterior embedding,
\[
|\sigma_R(u)-\ell|
\leq\frac{w}{sm}+\frac hm+\frac12.
\]

Consequently,
\[
\boxed{
1\leq C
\left(\frac12+\frac Vm\right)^{d-1}
\left(\frac{w}{sm}+\frac hm+\frac12\right).
}
\tag{99}
\]

In the regime
\[
M=e^{o(d)},\quad s\geq e^{-o(d)},\quad
j,h=e^{o(d)},
\]
this already implies
\[
m\leq(2+o(1))V.
\]

A stronger Vandermonde argument gives
\[
\boxed{m\leq(1/2+o(1))V.}
\tag{100}
\]

Indeed, \(u\) has full degree because exactly one of its conjugates is negative. Its other conjugates lie in an interval of length \(2V/m\). The denominator index bounds the loss in its discriminant, and the capacity of that interval is \(V/(2m)\). A Chebyshev–Hadamard estimate gives (100).

The hypothesis on \(s\) holds automatically if \(g(2)\geq0\). In that case all the roots of \(g\) lie at most at \(2\), and
\[
g(R)\geq\min(1,R-2).
\]
Meanwhile
\[
\log f'(R)=o(d)
\]
by equidistribution and truncation of the logarithmic potential.

Thus the difficult remaining case involves either a large resultant or a positive interlacer with an exterior root exceptionally close to \(R\).

---

# 9. What have we actually achieved?

The relationships among the results are now as follows.

| Full divisibility condition | Consequence |
|---|---|
| One lifted relation with \(m\geq4V\) | Strictly increasing integer moments |
| One lifted relation with \(m>4kV\) | All \(k\)-fold lifted moment sums are distinct |
| A sufficiently large modulus | Explicit arithmetic descent or an improved minimizing tie |
| Two independent balanced lifts in a high-rank window | Impossible |
| Small resultant and moderate exterior weight | Lift denominator at most approximately \(V/2\) |
| Exponentially small exterior weight | Possible escape from the capacity argument |

The most promising result is Theorem 3.

It gives a constructive way of converting full divisibility into a contradiction: enumerate the bounded-fold moment sums, find a collision, orient the corresponding polynomial at the exterior embedding, and add the resulting codifferent element to \(\gamma\).

The missing step is forcing the existence of the initial full-divisibility relation.

The preceding theorem on balanced lifts indicates that ordinary pigeonholing of the scalar moment relations is unlikely to achieve this.

---

# 10. Where I would redirect the attack

I would now focus on **the arithmetic of the minimizing numerator \(g\)** rather than trying to lift arbitrary moment relations after constructing them.

In particular, choose the exterior-maximal minimizer and investigate the dichotomy
\[
g(2)\geq0
\qquad\text{or}\qquad
g(2)<0.
\]

The second case has an additional structural consequence.

If \(y\in(2,R)\) is the largest root of \(g\), then
\[
g(x)=(x-y)g_0(x)
\]
with all roots of \(g_0\) interior to \([-2,2]\).

Since \(g(2)\) is a nonzero integer,
\[
g_0(R)\geq g_0(2)
=\frac{|g(2)|}{y-2}
\geq\frac1{R-2}.
\]

Therefore
\[
\boxed{
R-y\leq (R-2)s f'(R).
}
\tag{101}
\]

An exponentially small exterior residue requires an exponentially close exterior root of the integral interlacer.

Moreover, for a degree-record Salem number, the irreducible factor of \(g\) containing \(y\) cannot be monic. Otherwise it would give a smaller Salem number of lower degree.

This reconnects our codifferent analysis with the earlier record-descent programme:
- a high-level minimizing interlacer;
- a nonmonic factor with one exterior root;
- an exceptionally close approximation to the Salem trace;
- and severe restrictions on its possible modular divisibility.

I think this is now a better target than pursuing arbitrary scalar-to-vector lifting.

**The unrestricted gap remains open.** We have proved substantially stronger necessary conditions for a successful lift, including a bounded-fold additive uniqueness theorem and an actual descent criterion. We have not proved that such a lift must exist, so the results do not yet improve Dobrowolski's bound.

The cloud workspace remains inaccessible. These derivations have not been committed to the repository or independently tested computationally.

---

## 492 · User

Continue with the multi-agent approach. Let us try to exploit the dichotomy for g(2), especially whether we can rule out a nonmonic factor with a root exponentially close to R for a degree-record Salem number.

---

## 493 · Assistant

I’ll split the work between the endpoint sign, nonmonic approximation, and the degree-record condition. I’ll also check whether exponential closeness occurs in explicit interlacers, since that would tell us which hypotheses a proof must use.

---

## 494 · Assistant

The agents found an infinite family with a nonmonic factor exponentially close to the Salem trace, even with resultant one. Those examples fail the record and minimum-trace hypotheses. We also found a way to use global minimality to rule out a broad class of low-degree polynomial descents. I’ll check both proofs and spell out what remains open for records.

---

## 495 · Assistant

We found an infinite family with precisely the exponential approximation phenomenon we were trying to exclude, even with resultant one. We also obtained a new obstruction to polynomial descent using global minimality of the codifferent.

The counterexample does **not** satisfy the degree-record condition. That distinction turns out to be essential.

There is also a useful strengthening of the arithmetic restrictions on the exceptional branch \(g(2)<0\).

# 1. The exceptional branch

Let
\[
\gamma=\frac{g(R)}{f'(R)}
\]
be the exterior-maximal positive codifferent element of minimum trace \(j\). Write
\[
s=\sigma_R(\gamma),\qquad \Delta=R-2.
\]

Suppose \(g(2)<0\), and let \(y\in(2,R)\) be its unique exterior root.

We previously established
\[
R-y\leq \Delta s f'(R).
\]

In fact, we can sharpen this.

## Proposition 1

Along a hypothetical sequence of Salem numbers tending to one,
\[
\boxed{
R-y\asymp_{\mathrm{log}} s
}
\]
in the precise sense that
\[
\boxed{
\log(R-y)=\log s+o(d).
}
\tag{102}
\]

Here we use the elementary bound \(j\leq d\).

### Proof

Write
\[
g(x)=j(x-y)\prod_{i=1}^{d-2}(x-\eta_i).
\]

The remaining roots \(\eta_i\) interlace the interior roots of \(f\).

Consequently,
\[
s
=
j(R-y)
\frac{\prod_{i=1}^{d-2}(R-\eta_i)}
{\prod_{i=1}^{d-1}(R-\rho_i)}.
\]

Since
\[
\rho_i<\eta_i<\rho_{i+1},
\]
we have
\[
\prod_{i=2}^{d-1}(R-\rho_i)
<
\prod_{i=1}^{d-2}(R-\eta_i)
<
\prod_{i=1}^{d-2}(R-\rho_i).
\]

It follows that
\[
\boxed{
\frac{s(R-\rho_{d-1})}{j}
<
R-y
<
\frac{s(R-\rho_1)}{j}.
}
\tag{103}
\]

In particular,
\[
\frac{s\Delta}{j}<R-y<\frac{(R+2)s}{j}.
\]

Since \(j\leq d\), and Voutier implies \(\Delta=e^{-o(d)}\), we obtain (102). \(\square\)

This exact interlacing estimate is stronger and simpler than the previous derivative estimate. It shows that the exterior residue and the root separation really are equivalent at exponential scale.

For example, ruling out
\[
s<e^{-0.01d}
\]
is essentially equivalent to ruling out an interlacer root within \(e^{-0.01d}\) of \(R\).

---

# 2. A counterexample with exponential proximity and resultant one

One agent found an explicit infinite family demonstrating that no general root-separation theorem based solely on irreducibility, interlacing and small resultant can settle this question.

Consider the recurrence
\[
f_1(x)=2x+3,\qquad
f_2(x)=x^2+x-1,
\]
\[
f_d(x)=xf_{d-1}(x)-f_{d-2}(x).
\]

For \(d\geq2\), these are monic integral polynomials.

As in our earlier work, putting
\[
A(z)=z^3-z-1,
\]
we have
\[
z^df_d(z+z^{-1})
=
\frac{z^{2d-2}A(z)-A^*(z)}{z-1}.
\]

In particular, \(f_5\) is Lehmer's trace polynomial.

The polynomials satisfy
\[
f_d(2)=9-2d,\qquad f_d(-2)=(-1)^d.
\]

For \(d\geq5\), they have precisely one exterior root \(R_d>2\), and their associated Salem numbers, whenever irreducible, increase towards the plastic number
\[
\theta=1.324717957244746\ldots.
\]

There are infinitely many irreducible members, by the cyclotomic-order argument from the preceding investigation.

Now define
\[
\boxed{
h_d(x)=2f_{d-1}(x)+f_{d-2}(x).
}
\]

## Theorem 2

For infinitely many arbitrarily large degrees \(d\):

- \(f_d\) is an irreducible Salem trace polynomial.
- \(h_d\) is a primitive integral interlacer of leading coefficient two.
- Its largest root \(y_d\) belongs to a nonmonic irreducible factor.
- The resultant satisfies
  \[
  |\operatorname{Res}(f_d,h_d)|=1.
  \]
- Nevertheless,
  \[
  \boxed{
  0<R_d-y_d\ll\theta^{-2d}.
  }
  \tag{104}
  \]

### Proof of interlacing

The recurrence gives
\[
h_d=(x+2)f_{d-1}-f_d.
\]

Hence at any root \(\rho\) of \(f_d\),
\[
h_d(\rho)=(\rho+2)f_{d-1}(\rho).
\]

Since \(\rho+2>0\), the signs agree with those of the interlacer \(f_{d-1}\).

Thus \(h_d\) strictly interlaces \(f_d\).

Its leading coefficients are \(2,3\), so it is primitive.

### Proof of the resultant assertion

Consecutive polynomials in the recurrence have resultant of absolute value one. Indeed,
\[
|\operatorname{Res}(f_d,f_{d-1})|
=
|\operatorname{Res}(f_{d-1},f_{d-2})|,
\]
and the initial resultant has absolute value one.

Therefore
\[
\begin{aligned}
|\operatorname{Res}(f_d,h_d)|
&=
|\operatorname{Res}(f_d,(x+2)f_{d-1})|\\
&=|f_d(-2)|\,
|\operatorname{Res}(f_d,f_{d-1})|\\
&=1.
\end{aligned}
\]

### Proof of exponential proximity

Put
\[
X=\theta+\theta^{-1}.
\]

Since \(A(\theta)=0\), the reciprocal-polynomial identity gives
\[
f_d(X)=C\theta^{-d},
\qquad
C=-\frac{A^*(\theta)}{\theta-1}>0.
\]

The exterior root satisfies
\[
X-R_d=O(\theta^{-2d}),
\]
by the simple-root expansion of \(A\) at \(\theta\).

The recurrence and interlacing place \(y_d\) between \(R_{d-2}\) and \(R_{d-1}\), once these roots exceed two. Hence
\[
0<R_d-y_d<X-R_{d-2}
=O(\theta^{-2d}).
\]

### Why the exterior factor is nonmonic

Suppose instead that the irreducible factor containing \(y_d\) is monic infinitely often.

The complementary primitive factor of \(h_d\) with leading coefficient two has all its roots in \((-2,2)\).

Call it \(b_d\).

The identity
\[
h_d(X)=C\theta^{-d}(2\theta+\theta^2)
\]
shows that the algebraic norm of \(h_d(X)\) is bounded independently of \(d\), because \(\theta\) is a unit.

Consequently, the norms of \(b_d(X)\) are bounded.

If \(\deg b_d\to\infty\), Bilu equidistribution applied to its reciprocal lift implies that the logarithmic potentials at the conjugates of \(X\) are asymptotic to the corresponding arcsine potentials. These are positive because those conjugates lie outside \([-2,2]\).

This forces the norms of \(b_d(X)\) to grow exponentially, a contradiction.

Thus the degrees of the \(b_d\) are bounded. There are only finitely many possibilities with leading coefficient two and roots in \([-2,2]\).

But a noncyclotomic irreducible factor cannot recur in two distinct members of this recurrence: the common-root condition forces a Chebyshev polynomial to vanish, unless two consecutive members share that root, which the recurrence excludes in the interior.

Therefore such monic exterior factors occur at most finitely often. \(\square\)

### What the counterexample retains and loses

| Property | Retained? |
|---|---|
| Irreducible Salem trace | Yes |
| Arbitrarily high degree | Yes |
| Primitive integral interlacer | Yes |
| Nonmonic exterior factor | Yes |
| Leading coefficient two | Yes |
| Unit resultant | Yes |
| Exponentially close exterior roots | Yes |
| Globally minimum interlacer | No |
| Degree-record Salem number | No |
| Salem numbers tending to one | No |

The last three distinctions are now indispensable to any proposed exclusion theorem.

In fact, the family has a monic interlacer \(f_{d-1}\). The level-two interlacer arises by multiplication of the corresponding element by the totally positive unit \(R_d+2\).

That explains the failure of global minimality particularly clearly.

---

# 3. A stronger determinant bound using global minimality

The agent studying resultants obtained an improvement on our earlier Minkowski estimate.

Previously we had
\[
M=|\operatorname{Res}(f,g)|
\leq\sqrt{|\operatorname{disc}f|}.
\]

We can now incorporate the exterior residue.

## Theorem 3

For the exterior-maximal minimizing interlacer,
\[
\boxed{
M\leq s\sqrt{|\operatorname{disc}f|}.
}
\tag{105}
\]

### Proof

Consider the lattice
\[
\mathcal L=
\left\{
\bigl(t(\rho_1),\ldots,t(\rho_{d-1})\bigr):
t\in\mathbb Z[x],\ \deg t\leq d-2
\right\}.
\]

Its determinant is the interior Vandermonde determinant
\[
\det\mathcal L=
\frac{\sqrt{|\operatorname{disc}f|}}{f'(R)}.
\]

Suppose there were a nonzero polynomial \(t\) satisfying
\[
|t(\rho_i)|<|g(\rho_i)|,\qquad i<d.
\]

The codifferent element
\[
\delta=\frac{t(R)}{f'(R)}
\]
has trace zero.

Orient \(t\) so that \(\delta_R>0\).

Then
\[
\gamma+\delta
\]
is totally positive, has the same trace as \(\gamma\), and has strictly larger exterior embedding.

This contradicts extremality.

The corresponding open box is therefore empty, so Minkowski gives
\[
\prod_{i<d}|g(\rho_i)|
\leq\frac{\sqrt{|\operatorname{disc}f|}}{f'(R)}.
\]

Multiplying by
\[
g(R)=sf'(R)
\]
gives (105). \(\square\)

Combining (103) and (105) gives the unconditional separation bound
\[
\boxed{
R-y>
\frac{\Delta M}{j\sqrt{|\operatorname{disc}f|}}.
}
\tag{106}
\]

This improves the previous lower bound by a factor involving the resultant. Unfortunately, even using
\[
|\operatorname{disc}f|^{1/d}=O(d)
\]
it remains too weak to exclude exponential proximity.

There is a useful factorwise consequence as well.

Suppose
\[
g=hB,\qquad \deg h=m,
\]
with \(h\) the factor containing \(y\).

Then for every nonzero \(t\in\mathbb Z[x]\) of degree below \(m\),
\[
\boxed{
\max_{i<d}\left|\frac{t(\rho_i)}{h(\rho_i)}\right|
\geq1.
}
\tag{107}
\]

Otherwise the perturbation \(tB/f'\) contradicts the same extremality.

This imposes a simultaneous approximation obstruction directly on the nonmonic factor.

---

# 4. A new theorem about polynomial descent

Here is another result that I consider important for deciding where to spend our effort.

We previously investigated descending from \(f\) through
\[
f+g,\qquad f+kg,\qquad f+(ax+b)g,
\]
with the appropriate leading-term correction.

We can now treat arbitrary integral polynomial multipliers of bounded degree simultaneously.

## Theorem 4 — Degree obstruction for intact descent

Let \(\gamma=g(R)/f'(R)\) be a globally minimum positive codifferent element of trace \(j\).

Suppose \(A\in\mathbb Z[x]\) is nonzero, of degree \(m<d\), and
\[
D(x)=f(x)+(A(x)g(x)\bmod f(x))
\]
is monic of degree \(d\), with all roots in \([-2,R]\).

Then, for bounded \(R\),
\[
\boxed{j\leq C^{m+1}}
\tag{108}
\]
for an absolute constant \(C\) when \(R<3\).

Consequently, along any hypothetical sequence approaching one,
\[
\boxed{
m\gg \log j\gg\log\log(1/L).
}
\tag{109}
\]

This excludes every fixed-degree multiplier as a general intact descent mechanism.

### Proof, part I — Interlacing forces bounded moments

At every root of \(f\),
\[
D(\rho_i)=A(\rho_i)g(\rho_i).
\]

The signs of \(g(\rho_i)\) alternate.

The polynomial \(A\) can change sign at most \(m\) times on these roots. Hence at least \(d-1-m\) consecutive gaps must contain a root of \(D\).

We can match these roots of \(D\) with nearby roots of \(f\), with total displacement at most \(R+2\). At most \(m+1\) pairs remain unmatched.

On a fixed circle, say \(|z|=5\), this gives
\[
\left|\frac{D(z)}{f(z)}\right|
\leq C^{m+1}.
\]

The partial fraction expansion is
\[
\frac{D(z)}{f(z)}
=
1+\sum_{i=1}^d
\frac{\gamma_i A(\rho_i)}{z-\rho_i}.
\]

Consequently the moments
\[
b_k=\operatorname{Tr}(\gamma A(R)R^k)
\]
satisfy
\[
|b_k|\leq C_1^{m+1},
\qquad 0\leq k\leq m,
\]
by Cauchy's estimate.

### Part II — A lower bound for the moment Gram matrix

Define
\[
G_m=
\left(\operatorname{Tr}(\gamma R^{a+b})\right)_{0\leq a,b\leq m}.
\]

The minimum of the associated integral quadratic form is at least \(j\).

We claim
\[
\boxed{
\lambda_{\min}(G_m)\geq j C_2^{-m-1}.
}
\tag{110}
\]

The key is to amplify a small eigenvalue by multiplication.

Let \(P\) be a real polynomial of degree at most \(m\) with coefficient norm one, and suppose
\[
E=\operatorname{Tr}(\gamma P(R)^2)
\]
is small.

For every real polynomial \(Q\) of degree at most \(m\),
\[
\operatorname{Tr}(\gamma P(R)^2Q(R)^2)
\leq C_3^{m+1}E\|Q\|_2^2.
\]

Mahler-measure multiplicativity and the usual coefficient bound give
\[
\|PQ\|_2\geq2^{-2m}\|Q\|_2.
\]

Thus the \((m+1)\)-dimensional subspace of products \(PQ\) has Rayleigh quotient bounded above by
\[
C_4^{m+1}E.
\]

At least \(m+1\) eigenvalues of \(G_{2m}\) satisfy this upper bound. The remaining \(m\) eigenvalues are at most \(jC_5^{m+1}\) by the boundedness of the conjugates.

On the other hand, Hermite's inequality gives
\[
\det G_{2m}
\geq
\left(\frac{j}{2m+1}\right)^{2m+1}.
\]

Comparing the upper and lower determinant bounds proves (110), provided \(2m<d\). For larger \(m\), (108) follows directly from \(j\leq d\).

### Part III — Finish

Let \(a\) be the integral coefficient vector of \(A\).

We have
\[
G_ma=(b_0,\ldots,b_m)^T.
\]

Since \(A\ne0\),
\[
\|a\|_2\geq1.
\]

Therefore
\[
jC_2^{-m-1}
\leq\|G_ma\|_2
\leq \sqrt{m+1}C_1^{m+1}.
\]

Absorbing the constants proves (108). \(\square\)

### Significance

This rules out a large class of low-complexity descent moves simultaneously.

There is an important limitation: the theorem assumes that the **whole polynomial \(D\)** is totally real and bounded in the required interval.

A proper irreducible factor of \(D\) might still give a smaller Salem number, with the remaining factors absorbing the unwanted roots.

That distinction is now central.

---

# 5. What the degree-record assumption really gives us

Suppose \(\lambda\) is a degree record, and \(g\) contains a root \(y\in(2,R)\).

Write \(h\) for the primitive irreducible factor containing \(y\).

If \(h\) is monic, then every other conjugate of \(y\) lies in \((-2,2)\). Hence
\[
\frac{y+\sqrt{y^2-4}}2
\]
is a smaller Salem number of lower degree.

This contradicts the record condition.

Therefore
\[
\boxed{
2\leq\operatorname{lc}(h)\leq j.
}
\]

The difficulty is precisely that \(y\) need not be an algebraic integer.

The usual resultant estimates incur a factor
\[
\operatorname{lc}(h)^d.
\]

Even when the leading coefficient is two, this permits exponentially small separation.

The counterfamily in Section 2 demonstrates that this exponential loss is genuine outside the record and minimality regime.

---

# 6. My assessment and proposed next attack

The following cases have now been distinguished.

| Hypothesis | Can exponential proximity still occur? |
|---|---|
| Irreducible Salem trace | Yes |
| Primitive integral interlacer | Yes |
| Leading coefficient two | Yes |
| Unit resultant | Yes |
| All four simultaneously | Yes |
| Globally minimal interlacer | Unresolved |
| Degree record and globally minimal interlacer | Unresolved |

The most promising arithmetic condition we have obtained is (107):
\[
\max_{i<d}\frac{|t(\rho_i)|}{|h(\rho_i)|}\geq1
\qquad
(0\ne t\in\mathbb Z[x],\ \deg t<\deg h).
\]

This says that the nonmonic factor \(h\) must itself be extremal for a weighted integer polynomial approximation problem on the conjugates of \(R\).

It is stronger than ordinary resultant control and directly exploits global minimality.

I would concentrate the next attack on whether an exponentially close nonmonic exterior factor can satisfy this extremality condition. The natural objects are weighted integer Chebyshev polynomials, simultaneous approximation on the conjugate set, and the lattice of polynomials modulo \(h\).

The other genuinely open possibility is descent through a **proper factor** of a polynomial constructed from \(f\) and \(g\). Theorem 4 explains why simply enumerating more fixed-degree multipliers with completely real outputs is unlikely to advance the unrestricted problem.

**We have not closed the Salem gap.** The substantive results are the explicit exponential-proximity counterfamily, the stronger global resultant inequality (105), the factorwise extremality condition (107), and the logarithmic degree obstruction (109).

The cloud workspace remains inaccessible, so the proofs have not been committed to the repository or independently tested by a computational implementation.

---

## 496 · User

Continue with the multi-agent approach. Let us try to exploit the weighted integer Chebyshev extremality condition (107) to rule out exponentially close nonmonic factors for degree-record Salem numbers.

---

## 497 · Assistant

I’ll split the attack between weighted approximation, the record condition, and counterexamples. I’ll also check whether global minimality gives a stronger inequality than (107) for the factor containing the exterior root.

---

## 498 · Assistant

The factor condition gives a stronger test. If a lower-degree integer polynomial fills the same interior gaps with no larger leading coefficient, multiplying it by \(x-2\) moves the exterior root away from \(R\) and contradicts extremality. I’m checking how much of that gap pattern arithmetic can force.

---

## 499 · Assistant

We have a way to test whether (107) alone can distinguish exponentially close roots. One explicit Salem family may satisfy the full inequality despite exponential closeness. I’ll check the discrete sampling and exact coefficient bounds before drawing that conclusion.

---

## 500 · Assistant

The counterexample now reduces to two finite coefficient checks. It would separate the weighted inequality from the stronger global minimum condition. The family has a monic interlacer, so it cannot settle the degree-record case itself.

---

## 501 · Assistant

We have a substantive result from the multi-agent attack, although it changes where I think we should concentrate our efforts.

**The weighted integer Chebyshev condition (107), by itself, cannot exclude exponentially close nonmonic factors.** We have constructed a family satisfying that condition, with exponential closeness, and developed a proof using discrete orthogonality and two exact Schur-algorithm computations.

On the positive side, global minimality gives a strictly stronger obstruction involving the arithmetic cost of deleting an exterior root. This is where the degree-record hypothesis may still be useful.

## 1. A stronger consequence of global minimality

Recall the setup. Write

\[
g=hB,\qquad
h(x)=a(x-y)\prod_{\nu=1}^{m-1}(x-\alpha_\nu),
\]

where \(g\) corresponds to an exterior-maximal minimum-trace element of the codifferent, \(a>0\), and

\[
2<y<R,\qquad \Delta=R-2.
\]

Each \(\alpha_\nu\) occupies a distinct interior gap between consecutive roots of \(f\).

Define \(J_h\) to be the smallest positive leading coefficient of an integral polynomial of degree \(m-1\) having one root in each of those same interior gaps.

### Theorem 109 — Deleting the exterior root

If

\[
R-y\leq \frac{\Delta^2}{R+2},
\]

then

\[
\boxed{J_h>a.}
\]

This holds simultaneously for **every divisor of \(g\) containing \(y\)**.

**Proof.** Suppose \(c\) is an integral polynomial realizing those interior gaps, with positive leading coefficient \(b\leq a\). Replace \(g\) by

\[
\widetilde g=(x-2)cB.
\]

It still strictly interlaces \(f\), and its leading coefficient is \(jb/a\).

If \(b<a\), this contradicts minimality.

Suppose \(b=a\). Denote the roots of \(c\) by \(\alpha'_\nu\). Since the corresponding gaps are disjoint, telescoping gives

\[
\prod_{\nu=1}^{m-1}
\frac{R-\alpha'_\nu}{R-\alpha_\nu}
>
\frac{\Delta}{R+2}.
\]

Consequently,

\[
\frac{\widetilde g(R)}{g(R)}
=
\frac{\Delta}{R-y}
\prod_\nu
\frac{R-\alpha'_\nu}{R-\alpha_\nu}
>
\frac{\Delta^2}{(R+2)(R-y)}
\geq1.
\]

This contradicts exterior maximality among the minimum-trace elements. \(\square\)

### Consequences

An exponentially close factor must satisfy all of the following.

- It cannot be linear.
- Its interior gaps cannot be realized by a monic integral polynomial.
- If it is quadratic, its interior gap contains no rational of denominator at most \(a\).
- Every larger divisor containing the same exterior root must satisfy its own strict leading-coefficient obstruction.

In particular, applying the theorem to \(h=g\) gives a direct connection to Problem (9).

If \(J_9\) denotes the minimum positive leading coefficient of an integral polynomial interlacing the interior roots of \(f\), then

\[
\boxed{J_9>j.}\tag{110}
\]

Here \(j\) is the minimum totally positive codifferent trace.

This is stronger than the original weighted approximation condition because it allows an entirely different polynomial to replace the factor.

## 2. A counterexample to the proposed weighted approximation principle

The other agents pursued the opposite direction. Can (107) hold even when a nonmonic exterior factor is exponentially close?

The answer is yes.

Consider

\[
f_1=2x+3,\qquad f_2=x^2+x-1,
\]

and, for \(d\geq3\),

\[
f_d=xf_{d-1}-f_{d-2}.
\]

Define

\[
h_d=2f_{d-1}+f_{d-2}
=(x+2)f_{d-1}-f_d.
\]

Let \(\theta=1.324717957\ldots\) be the plastic number and \(X=\theta+\theta^{-1}\).

The previous construction establishes, along \(d\equiv5\pmod{360}\), that

- \(f_d\) is an irreducible Salem trace polynomial for \(d\geq5\).
- Its exterior root \(R_d\) tends to \(X\).
- \(h_d\) is a primitive, leading-coefficient-two interlacer.
- Its exterior root \(y_d\) satisfies
  \[
  0<R_d-y_d\ll\theta^{-2d}.
  \]
- The irreducible factor containing \(y_d\) is nonmonic for sufficiently large \(d\).
- \(\left|\operatorname{Res}(f_d,h_d)\right|=1\).

The new result concerns the full approximation inequality.

### Theorem 111 — Weighted extremality survives exponential closeness

For all sufficiently large \(d\) in this family, every nonzero \(t\in\mathbb Z[x]\) of degree at most \(d-2\) satisfies

\[
\boxed{
\max_{i<d}
\left|\frac{t(\rho_i)}{h_d(\rho_i)}\right|
\geq1.
}\tag{111}
\]

Consequently, (107) also holds for the irreducible nonmonic factor containing \(y_d\).

The proof requires some care because the degree of the competing polynomial \(t\) is allowed to grow almost as fast as \(d\).

### Step 1. Remove an endpoint factor

Put

\[
\gamma_i=\frac{f_{d-1}(\rho_i)}{f_d'(\rho_i)}.
\]

These are positive and sum to one. Moreover,

\[
\sum_i\gamma_i\rho_i=0.
\]

Suppose that a counterexample \(t\) to (111) exists. Then

\[
|t(\rho_i)|<(2+\rho_i)|f_{d-1}(\rho_i)|
\qquad(i<d).
\]

Since \(\deg t\leq d-2\),

\[
\sum_i\frac{t(\rho_i)}{f_d'(\rho_i)}=0.
\]

Using this cancellation in the partial fraction expansion at \(-2\), together with \(|f_d(-2)|=1\), gives

\[
|t(-2)|
<
\sum_{i<d}
\gamma_i\frac{R_d-\rho_i}{R_d+2}
=
\frac{R_d}{R_d+2}<1.
\]

Integrality forces \(t(-2)=0\). Therefore

\[
t=(x+2)t_0
\]

with \(t_0\in\mathbb Z[x]\), and

\[
|t_0(\rho_i)|<|f_{d-1}(\rho_i)|
\qquad(i<d).\tag{112}
\]

### Step 2. The exact envelope

The recurrence has the invariant

\[
f_{d-1}^2+f_d^2-xf_{d-1}f_d
=(x+2)D(x),
\]

where

\[
D(x)=5+4x-x^2-x^3.
\]

Thus (112) becomes

\[
|t_0(\rho_i)|^2<(2+\rho_i)D(\rho_i).
\]

Writing \(x=z+z^{-1}\) and

\[
A(z)=z^3-z-1,
\]

we have on the unit circle

\[
D(x)=|A(z)|^2.
\]

The exact envelope is consequently

\[
|t_0(2\cos u)|<|(1+e^{iu})A(e^{iu})|
\]

at every interior sampling point.

### Step 3. Exclude competitors of degree \(d-O(1)\)

The measures

\[
\sum_i\gamma_i\delta_{\rho_i}
\]

converge to the semicircle measure

\[
d\mu(x)=\frac{\sqrt{4-x^2}}{2\pi}\,dx.
\]

This follows directly from the continued fraction for \(f_{d-1}/f_d\).

For a sequence of putative competitors, pass to a weak limit of the signed measures associated with \(t_0/f_d\). It has the form

\[
u(x)\,d\mu(x)+v\delta_X,\qquad |u|\leq1.
\]

All polynomial moments are integers, because the Laurent coefficients of \(t_0/f_d\) at infinity are integers.

Multiplying by \(D\) kills the exterior atom, since \(D(X)=0\). The coefficients of \(Du\) in the orthonormal basis

\[
U_n(x/2)
\]

are therefore integers. They are also square summable, so only finitely many are nonzero.

Hence

\[
Du=b\in\mathbb Z[x],\qquad |b(x)|\leq D(x)
\quad(-2\leq x\leq2).
\]

An exact Schur-algorithm calculation, detailed below, gives

\[
b\in\{0,D,-D\}.
\]

The possibilities \(u=\pm1\) are impossible. The zeroth moment forces \(v=\mp1\), and then the first moment is \(\mp X\), which is irrational.

Thus the weak limit vanishes.

Since the Laurent coefficients are integers, every fixed initial segment of the expansion of \(t_0/f_d\) must eventually vanish. It follows that

\[
n=\deg t_0,\qquad d-n\longrightarrow\infty.
\]

### Step 4. Exclude the remaining degrees

Consider the reciprocal polynomial

\[
T(z)=z^nt_0(z+z^{-1}).
\]

The sampling points are the unimodular solutions of

\[
z^{2d-2}\frac{A(z)}{A^*(z)}=1,
\]

apart from \(z=1\).

Their phase derivative is \(2d+O(1)\). Weighted sampling with the reciprocal phase derivative gives asymptotic orthogonality for polynomials of degree at most \(2n+1\) when \(d-n\to\infty\).

More precisely, the off-diagonal Fourier coefficients of the sampling measure are bounded by

\[
C\exp[-c(2d-2-|k|)]
\]

for \(|k|<2d-2\). This follows by expanding the periodic sampling comb in phase coordinates and moving the contour into a fixed annulus free of zeros and poles of \(A/A^*\). Summing those bounds along each Gram-matrix row gives an \(o(1)\) operator-norm error.

To include the missing point \(z=1\), apply this to \((1-z)T(z)\), which vanishes there.

The sampling bound then gives an analytic subsequential limit of \(T\), with integer Taylor coefficients, satisfying

\[
|T_\infty(z)|\leq |(1+z)A(z)|
\quad\text{a.e. on }\mathbb T.
\]

After normalizing its initial coefficient to be positive, the second exact Schur calculation leaves just two possibilities,

\[
T_\infty=(1+z)A^*
\quad\text{or}\quad
T_\infty=-(1+z)A.
\]

Both saturate the boundary envelope. Consequently the weighted polynomials \((1-z)T\) converge strongly in \(H^2\).

That is impossible. Their coefficients are anti-reciprocal, so the nonzero initial coefficient is matched by an equally large final coefficient escaping to infinity if \(n\to\infty\). If \(n\) remains bounded, neither surviving polynomial is reciprocal.

This proves (111).

## 3. The finite arithmetic checks

The agent handling the Schur classification reran both searches with exact integer arithmetic in

\[
\mathbb Q(\theta),\qquad \theta^3=\theta+1.
\]

Set \(p=\theta^{-1}\) and

\[
O(z)=\theta(1-pz)(1+\theta z+pz^2).
\]

This is an outer spectral factor of \(|A|\).

The two searches gave the following numbers of strictly surviving Taylor prefixes.

| Prefix index | Envelope \(O^2\) | Envelope \((1+z)O\) |
|---:|---:|---:|
| 0 | 1 | 1 |
| 1 | 3 | 1 |
| 2 | 4 | 0 |
| 3 | 5 | — |
| 4 | 4 | — |
| 5 | 5 | — |
| 6 | 5 | — |
| 7 | 3 | — |
| 8 | 3 | — |
| 9 | 3 | — |
| 10 | 3 | — |
| 11 | 0 | — |

The first search terminates exclusively at the three polynomials

\[
(A^*)^2,\qquad -AA^*,\qquad A^2.
\]

Reciprocity leaves only the middle one.

The second search terminates exclusively at the two polynomials used in Step 4.

For reproducibility, each prefix was tested by iterating the homogeneous Schur transformation

\[
(P,Q)\longmapsto
\left(
\frac{Q(0)P-P(0)Q}{z},
\quad Q(0)Q-P(0)P
\right).
\]

The sign of \(Q(0)^2-P(0)^2\) determines rejection, continuation, or equality. Each comparison reduces to a quadratic expression in \(\theta\), whose sign can be determined exactly by rational interval refinement.

The cloud workspace remains unavailable, so these checks ran in the agent's computational runtime. I could not save the verification code or the write-up to the repository.

## 4. What this settles

The counterfamily satisfies a surprisingly large collection of the desired conditions.

| Property | Counterfamily |
|---|---|
| Irreducible Salem trace polynomial | Yes |
| Primitive nonmonic exterior factor | Yes |
| Exponentially close exterior root | Yes |
| Unit resultant | Yes |
| Strict interlacing | Yes |
| Weighted extremality (107) | Yes |
| Globally minimum-trace interlacer | No |
| Degree-record Salem number | No |
| Salem numbers tending to \(1\) | No |

The last three distinctions are essential.

In particular, \(f_{d-1}\) itself is a monic interlacer. Our chosen \(h_d\) has level two, so it fails global minimality.

This means that even combining (107) with irreducibility, strict interlacing and the strongest possible resultant condition does not suffice.

## 5. The remaining direction I would pursue

I would now concentrate on the **leading-coefficient comparison**

\[
J_9\stackrel{?}{\leq}j.
\]

There is a useful exact codifferent formulation. Write

\[
\mathcal C=
\left\{
\beta\in\mathcal O^\vee:
\operatorname{Tr}\beta=0,\ 
\beta_R>0,\ 
\beta_i<0\ (i<d)
\right\}.
\]

Then

\[
J_9=\min_{\beta\in\mathcal C}\operatorname{Tr}(R\beta).
\]

Meanwhile,

\[
j=\min_{\substack{\gamma\in\mathcal O^\vee\\
\gamma\gg0}}\operatorname{Tr}\gamma.
\]

Thus the comparison concerns two different minimum problems in **the same lattice**.

Theorem 109 shows that an exponentially close exterior root forces a strict separation between them,

\[
\boxed{
\min_{\beta\in\mathcal C}\operatorname{Tr}(R\beta)
\geq
1+\min_{\gamma\gg0}\operatorname{Tr}\gamma.
}
\]

That is the arithmetic condition I would now attack using the Salem signature and the record hypothesis.

It is substantially more selective than weighted approximation. The counterexample above demonstrates precisely why we need that extra information.

**The unrestricted Salem gap remains open.** We have eliminated a proposed route to the proof and isolated a stronger consequence of global minimality. The outstanding question is whether a degree-record Salem number approaching \(1\) can sustain this strict separation of the two lattice minima.

---

## 502 · User

Go ahead.

---

## 503 · Assistant

I’ll work on the comparison \(J_9\le j\) from both sides, looking for a construction in the codifferent and testing whether the inequality can fail even for a degree record.

---

## 504 · Assistant

The comparison has a sharper interpretation. \(J_9\ge j\) always, and equality means that some minimum interlacer vanishes at \(2\). We found an irreducible Salem trace with \(J_9=2\) and \(j=1\), so equality needs extra hypotheses. I’ll check whether the record condition gives us something stronger.

---

## 505 · Assistant

We have made progress on the exponentially close factor obstruction. The multi-agent investigation produced three results, including a new quantitative restriction on the endpoint values that exploits both global minimality and the Salem signature.

The proposed comparison \(J_9\leq j\) is considerably more delicate than anticipated. We found an exact counterexample below the plastic number, although it is not a degree record.

## 1. The comparison between the two minima

Recall that

\[
j=\min_{\substack{\gamma\in\mathcal O^\vee\\\gamma\gg0}}
\operatorname{Tr}\gamma,
\]

and

\[
J_9=\min_{\substack{\beta\in\mathcal O^\vee\\
\operatorname{Tr}\beta=0\\
\beta_R>0,\ \beta_i<0\ (i<d)}}
\operatorname{Tr}(\rho\beta).
\]

There is an exact characterization.

### Proposition 112 — Endpoint equality

For every Salem trace polynomial,

\[
\boxed{J_9\geq j.}
\]

Moreover,

\[
\boxed{
J_9=j
\iff
\text{some minimum-level interlacer }g
\text{ satisfies }g(2)=0.
}
\]

**Proof.** Given an admissible \(\beta\), the element

\[
\gamma=(\rho-2)\beta
\]

is totally positive, belongs to the codifferent, and satisfies

\[
\operatorname{Tr}\gamma
=\operatorname{Tr}(\rho\beta).
\]

On the polynomial side this is exactly the correspondence

\[
q(x)\longmapsto (x-2)q(x).
\]

Conversely, an integral interlacer vanishing at \(2\) is divisible by \(x-2\), and its quotient is admissible for Problem (9). \(\square\)

Consequently, our proposed comparison amounts to proving that the minimum-trace simplex contains a lattice point on one particular rational hyperplane.

That is a stronger arithmetic assertion than merely finding a short codifferent element.

## 2. A counterexample below the plastic number

Consider

\[
f(x)=x^7-8x^5-x^4+19x^3+5x^2-12x-5.
\]

Its roots are approximately

\[
\begin{aligned}
&-1.967679,\quad-1.631806,\quad-0.817823,\\
&-0.488649,\quad1.056387,\quad1.797723,\\
&2.051847.
\end{aligned}
\]

The corresponding Salem number is approximately \(1.2551\).

The polynomial is irreducible modulo two. Indeed,

\[
\overline f=x^7+x^4+x^3+x^2+1
\]

has no irreducible factor of degree at most three.

The polynomial

\[
g=(x^4-4x^2+2)(x^2-2)
\]

strictly interlaces \(f\). Thus

\[
j=1.
\]

On the other hand,

\[
q=x(x+1)(2x+1)(x^2-3)
\]

has exactly one root in each of the five interior gaps, giving \(J_9\leq2\).

To exclude \(J_9=1\), observe that any monic candidate \(q\) would have all its roots in \((-2,2)\). Kronecker's theorem therefore forces it to be a product of real cyclotomic polynomials.

The complete list of eligible factors is as follows, numbering the five interior gaps from left to right.

| Conductor | Occupied gaps |
|---:|:---|
| 3 | 2 |
| 4 | 4 |
| 5 | 2, 4 |
| 6 | 4 |
| 7 | 1, 4, 5 |
| 8 | 2, 5 |
| 9 | 1, 4, 5 |
| 10 | 3, 5 |
| 12 | 1, 5 |

No collection of these factors covers all five gaps exactly once. In particular, gap 3 requires conductor 10, occupying gap 5, while every factor covering gap 1 also occupies gap 5.

Therefore

\[
\boxed{j=1,\qquad J_9=2.}\tag{113}
\]

This example eliminates a universal comparison even below the plastic number.

It leaves the degree-record version open, as well as a possible asymptotic comparison in the exponentially close branch.

## 3. A new quantitative obstruction to exponential closeness

This is the most promising result from the investigation.

Let \(\gamma\) be an exterior-maximal minimum-trace element. Write

\[
s=\gamma_R,\qquad j=\operatorname{Tr}\gamma,
\]

and define

\[
C_n(2\cos t)=2\cos(nt).
\]

For each positive integer \(m\), introduce the rational quantity

\[
U_m=\operatorname{Tr}
\frac{\gamma}{2-C_m(\rho)}.
\]

In particular,

\[
U_1=\frac{g(2)}{f(2)}
\]

and

\[
U_2=\frac14
\left(
\frac{g(2)}{f(2)}
-\frac{g(-2)}{f(-2)}
\right).
\]

### Theorem 114 — Simultaneous endpoint restrictions

Suppose along a hypothetical sequence of Salem numbers that

\[
L=\log\lambda\longrightarrow0,
\qquad s\leq e^{-cd}
\]

for some fixed \(c>0\).

Then, for every fixed positive integer \(m\),

\[
\boxed{
U_m\geq
\frac{j+1}{2}
+\Omega_c\left(\frac{j+1}{mdL}\right).
}\tag{114}
\]

In particular,

\[
\boxed{
\frac{g(2)}{f(2)}>\frac{j+1}{2}
}\tag{115}
\]

and

\[
\boxed{
\frac{g(2)}{f(2)}
-\frac{g(-2)}{f(-2)}
>2(j+1).
}\tag{116}
\]

These inequalities hold without assuming that the Salem number is a degree record.

### Proof

The crucial arithmetic observation is that

\[
P_{n,m}(x)=\frac{2-C_{mn}(x)}{2-C_m(x)}
\]

belongs to \(\mathbb Z[x]\).

Indeed, it is the usual Fejér quotient, since

\[
P_{n,m}(2\cos t)
=
\left(
\frac{\sin(mnt/2)}{\sin(mt/2)}
\right)^2.
\]

At the exterior embedding,

\[
P_{n,m}(R)
=
\left(
\frac{\sinh(mnL/2)}{\sinh(mL/2)}
\right)^2>1
\]

whenever \(n\geq2\).

Thus \(\gamma P_{n,m}(\rho)\) is a totally positive codifferent element with strictly larger exterior coordinate.

Global minimality together with exterior maximality gives the strict integral inequality

\[
\boxed{
\operatorname{Tr}\bigl(\gamma P_{n,m}(\rho)\bigr)
\geq j+1
\qquad(n\geq2).
}\tag{117}
\]

The extra \(1\) will matter.

Write \(\rho_i=2\cos\theta_i\) for \(i<d\), and let

\[
b_i=\frac{\gamma_i}{2-C_m(\rho_i)},\qquad
U=\sum_{i<d}b_i.
\]

Consider the unit vectors

\[
v_r=
\left(
\sqrt{\frac{b_i}{U}}\,
e^{2irm\theta_i}
\right)_{i<d}
\in\mathbb C^{d-1},
\]

viewed as vectors in real dimension \(D=2(d-1)\).

For distinct \(r,t\), inequality (117) gives

\[
\langle v_r,v_t\rangle
\leq
1-\frac{j+1}{2U}
+
O\left(
\frac{s e^{2NmL}}{U m^2L^2}
\right)
\]

provided \(0\leq r,t\leq N\).

Choose

\[
N=\left\lfloor\frac{cd}{4mL}\right\rfloor.
\]

Our exponential hypothesis makes the error exponentially small.

We have constructed approximately \(d/(mL)\) unit vectors in dimension \(2d-2\) whose distinct inner products are bounded above by essentially

\[
1-\frac{j+1}{2U}.
\]

The required improvement now follows from a spherical-code estimate.

### The spherical-code estimate

For \(n\) unit vectors in dimension \(D\), write

\[
t=\max_{i\ne k}\langle v_i,v_k\rangle.
\]

When

\[
D\ll n\ll D^{3/2},
\]

one has

\[
t\gg\frac{n}{D^2}.
\]

For completeness, use the polynomial

\[
p(x)=(x-t)(x+a)^2.
\]

It is nonpositive on all off-diagonal inner products.

If \(a\geq2t\), summing over the Gram matrix and using positivity of its first and third entrywise powers gives

\[
\frac{2a-t}{D}-a^2t
\leq\frac{(1+a)^2}{n}.
\]

Taking \(a=4D/n\) gives the claimed estimate. The complementary case \(a<2t\) is immediate in this range.

Voutier's bound ensures that the required dimension range holds for our \(N\) when \(L\to0\).

Consequently,

\[
1-\frac{j+1}{2U}
\gg_c\frac1{mdL}.
\]

Finally,

\[
U_m=U-\frac{s}{2\cosh(mL)-2},
\]

and the subtracted quantity is exponentially small. This proves (114). \(\square\)

## 4. Integrality makes the endpoint restriction stronger

Suppose first that

\[
|f(2)|=1.
\]

Then \(U_1\) is an integer. The strict inequality (115) gives

\[
\boxed{
U_1\geq
\left\lfloor\frac{j+1}{2}\right\rfloor+1.
}\tag{118}
\]

For example,

| Minimum trace \(j\) | Necessary minimum \(g(2)/f(2)\) |
|---:|---:|
| 1 | 2 |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |
| 5 | 4 |
| 6 | 4 |
| 7 | 5 |
| 8 | 5 |

If both endpoint values of \(f\) are units, (116) gives

\[
\boxed{
\frac{g(2)}{f(2)}
-\frac{g(-2)}{f(-2)}
\geq2j+3.
}\tag{119}
\]

More generally, each \(U_m\) has an arithmetic denominator controlled by

\[
\left|\operatorname{Res}(f,2-C_m)\right|.
\]

Thus Theorem 114 supplies an infinite collection of simultaneous rational inequalities. It exploits the full codifferent through integral multipliers, avoiding the earlier difficulty of lifting scalar congruences to codifferent divisibility.

## 5. A direct quantitative lower bound for \(s\)

We can also turn the argument around without assuming exponential smallness initially.

### Corollary 115

If

\[
\frac{g(2)}{f(2)}\leq\frac{j+1}{2},
\]

then, writing \(D=2(d-1)\),

\[
\boxed{
s\geq
\frac{(j+1)(R-2)}{4D}
e^{-8DL}.
}\tag{120}
\]

Indeed, use \(4D\) vectors in the preceding construction. The elementary Gram-matrix bound gives a pair with inner product at least \(1/(2D)\). Comparing (117) for that pair with the assumed upper bound on the endpoint ratio gives (120).

Since \(L\to0\) and \(L^{-1}\) grows at most polylogarithmically in \(d\), this implies

\[
s\geq e^{-o(d)}.
\]

Recalling the relationship between the exterior residue and the exterior root of the interlacer,

\[
R-y>\frac{s(R-\rho_{d-1})}{j},
\]

we obtain

\[
\boxed{R-y\geq e^{-o(d)}.}
\]

Hence we have genuinely excluded exponentially close factors throughout a quantitative part of the negative-\(g(2)\) branch.

Previously, we could exclude them immediately when \(g(2)\geq0\). We can now also exclude them when

\[
\boxed{
-\frac{j+1}{2}|f(2)|
\leq g(2)<0.
}
\]

## 6. The remaining arithmetic problem

The surviving hypothetical sequence now has to satisfy considerably more than weighted extremality.

For an exterior-maximal minimum interlacer \(g\), exponential closeness forces

\[
\begin{aligned}
J_9&>j,\\
-g(2)&>\tfrac12(j+1)|f(2)|,\\
\frac{g(2)}{f(2)}-\frac{g(-2)}{f(-2)}
&>2(j+1),\\
\operatorname{Tr}\frac{\gamma}{2-C_m(\rho)}
&>\frac{j+1}{2}
\qquad\text{for every fixed }m
\end{aligned}
\]

eventually along the sequence.

The degree-record hypothesis additionally excludes a monic exterior factor.

**I would now prioritize the simultaneous inequalities (114) over trying to prove \(J_9=j\) directly.** The latter is an exact lattice-point coincidence, and we have already seen it fail below the plastic number. The former gives a family of arithmetic restrictions with a common underlying positive measure.

The next target is to prove that, for some controlled \(m\),

\[
\boxed{
\operatorname{Tr}\frac{\gamma}{2-C_m(\rho)}
\leq\frac{j+1}{2}.
}
\]

Even a suitable weighted version could eliminate exponential closeness by the same argument. The challenge is that small denominators near roots of unity can make these traces large, so an upper bound would require genuinely arithmetic control of the weights \(\gamma_i\).

The unrestricted Salem gap remains open. The concrete gain is that global minimality now excludes a substantial additional range of endpoint values, with an explicit subexponential separation theorem. The remaining range has been narrowed to a simultaneous arithmetic problem involving all the cyclotomic denominators.

---

## 506 · User

Can we try with all the power we have to prove the unrestricted Salem gap? Try multi-agent or whatever will work, but not this marginal steps.

---

## 507 · Assistant

I’ll run several independent attacks on the unrestricted gap, with a stricter test for progress. Each needs to produce a proof, identify a decisive flaw in a proposed route, or reach a result that changes what we can try next. I’ll also check the last endpoint argument before building on it.

---

## 508 · Assistant

Two checks have changed the direction of the search. A genuine minimum interlacer can make all the proposed endpoint tests large, although the example lacks the record and tie-breaking hypotheses. Separately, a model of the power sums appears to reproduce the usual resultant bounds at Dobrowolski’s scale. I’ll test which arithmetic facts about actual Salem polynomials the model still misses.

---

## 509 · Assistant

The power-sum model now has a stronger form. It appears possible to put actual conjugate pairs on the unit circle, impose a growing block of integral coefficients, and still satisfy the usual discriminant and resultant lower bounds at Dobrowolski’s scale. I’m checking the proof carefully. These polynomials have real coefficients overall, so the construction cannot give a counterexample to the Salem gap.

---

## 510 · Assistant

I’ve checked the exact coefficient correction and the estimates for large powers. The result I can defend is a limitation on a broad proof strategy. It explains why optimizing the usual pairwise resultant inequalities cannot improve Dobrowolski’s asymptotic order by itself. I’ll spell out the construction and its limits, since the distinction between integer coefficients and numerical lower bounds is essential here.

---

## 511 · Assistant

I used six independent agents to attack the unrestricted Salem gap, including two approaches aimed directly at improving Dobrowolski's bound.

**We have not proved the Salem gap.** However, this investigation produced considerably more substantial results than the preceding refinements of the endpoint inequalities.

The strongest is a proposed **sharp obstruction to the Dobrowolski resultant method**. We have also obtained an obstruction to the radical-capacity approach and a positive theorem about binary expansions in small Salem bases.

I think the first result deserves particular attention. If the construction survives independent auditing, it explains why improving Dobrowolski asymptotically has been so difficult.

# 1. The main result — a barrier at Dobrowolski's exponent

Write \(n\) for the degree of the Salem polynomial and put

\[
H=\log n,\qquad
L=C\left(\frac{\log H}{H}\right)^3.
\]

Recall that Dobrowolski proves an inequality of precisely this asymptotic order.

We investigated whether the simultaneous use of all the power resultants, with optimized multiplicities, prime powers, composite powers and cyclotomic twists, can improve the exponent.

The construction below indicates that **the exponent three is intrinsic to a very large class of these inequalities.**

## Proposed theorem — simultaneous resultant barrier

For sufficiently large even \(n\), there exist monic reciprocal **real-coefficient** polynomials

\[
P(z)=(z-e^L)(z-e^{-L})
\prod_{i=1}^{(n-2)/2}
(z-e^{i\theta_i})(z-e^{-i\theta_i})
\]

with the following properties.

1. Their Mahler measure is exactly \(e^L\).

2. They have simple roots and the Salem signature.

3. A growing initial block of their coefficients is integral. Our construction aims at every coefficient through index
   \[
   n^{1/2-\varepsilon}
   \]
   for fixed \(\varepsilon>0\).

4. Writing \(P_a\) for the polynomial obtained by raising the roots to the \(a\)-th power, they satisfy the numerical lower bounds
   \[
   |\operatorname{disc}P_a|\geq1.
   \]

5. Their pairwise power resultants satisfy, simultaneously,
   \[
   |\operatorname{Res}(P_a,P_b)|\geq1
   \qquad(a\ne b).
   \]

6. They satisfy the stronger Frobenius lower bounds
   \[
   \boxed{
   \log|\operatorname{Res}(P_m,P_{mp^r})|
   \geq n(1+v_p(m))\log p
   }
   \]
   for primes \(p\) and positive \(m,r\).

The construction also has extensions incorporating primitive cyclotomic resultant inequalities. Those extensions require a longer technical verification.

The distinction between numerical inequalities and divisibility in \(\mathbb Z\) is essential here. These are **not counterexamples to Lehmer's or Salem's conjecture**.

They are potential counterexamples to any attempted proof using only the listed properties.

In particular, the proposed theorem would rule out deriving a lower bound of order

\[
\left(\frac{\log\log n}{\log n}\right)^{3-\delta}
\]

for any \(\delta>0\) from those inputs alone.

I will explain the main mechanism, including the part where exponent three appears.

## 2. Why exponent three appears

Let

\[
S_k=\sum_{|\alpha|=1,\ P(\alpha)=0}\alpha^k.
\]

The logarithmic energy associated with powers \(a,b\) is formally

\[
G_{a,b}=\frac1n\sum_{k\geq1}\frac{S_{ak}S_{bk}}k.
\]

For \(a\ne b\), after the appropriate regularization, the logarithm of the resultant divided by \(n\) has the form

\[
\frac1n\log|\operatorname{Res}(P_a,P_b)|
=(a+b)L-G_{a,b}+\text{error}.
\]

The diagonal energy is limited by the discriminant inequality, on the scale

\[
G_{a,a}\lesssim H+2aL.
\]

Frobenius requires increasingly negative correlations along prime-power edges, approximately

\[
G_{a,ap}\leq (a+ap)L-\log p.
\]

Thus the underlying question is whether a positive semidefinite correlation structure can satisfy all of these conditions at once.

It can, at the Dobrowolski scale.

### Small primes

Put

\[
K=\kappa\frac{H^2}{\log H},
\]

where \(\kappa>0\) is a sufficiently small absolute constant.

For primes up to \(K\), prescribe negative correlations of normalized size

\[
-\frac{c\log p}{H}.
\]

The outgoing absolute row sums of the corresponding directed matrix are bounded by

\[
O\left(\frac K H\right).
\]

The incoming row sums, after restricting the relevant smooth parts, are bounded by

\[
O\left(\frac{\log H}{H}\right).
\]

The operator norm is consequently bounded by

\[
O\left(\frac{\sqrt{K\log H}}{H}\right).
\]

Our choice of \(K\) makes this smaller than a fixed constant.

Therefore the required small-prime correlations can be realized while preserving positive definiteness.

### Large primes

For \(p>K\), use vectors of the form

\[
v_j=\frac12 e_j+
2\sum_{\substack{p\mid j\\p>K}}h_{j/p,j}e_{j/p},
\]

where

\[
|h_{j/p,j}|
\ll\frac{\log H}{H}
\]

on the relevant support.

The desired negative correlations are now achieved by the interaction of a coordinate and its predecessor.

There is an unavoidable additional correlation between two indices sharing a predecessor. Such an overlap has size

\[
O\left(\frac{\log^2H}{H^2}\right).
\]

After restoring the energy normalization, the resulting unwanted positive correlation is

\[
O\left(\frac{\log^2H}{H}\right).
\]

But both indices involved in such an overlap have size at least \(K\).

The exterior conjugate contribution can absorb this provided

\[
KL\gg\frac{\log^2H}{H}.
\]

Substituting the largest allowable \(K\) gives

\[
\frac{H^2}{\log H}L
\gg\frac{\log^2H}{H},
\]

or equivalently

\[
\boxed{
L\gg\frac{\log^3H}{H^3}.
}
\]

This is exactly Dobrowolski's exponent.

The construction has a useful interpretation. The small primes are limited by the positivity of a large correlation matrix. The large primes are limited by the correlations they induce with each other. Balancing those two effects gives the classical exponent.

Merely optimizing the relative multiplicities of the primes is unlikely to overcome this obstruction.

## 3. Why this is stronger than an abstract matrix example

An obvious objection is that the entries \(G_{a,b}\) are generated by a single sequence of power sums. One cannot independently choose an arbitrary positive semidefinite matrix.

We addressed that objection in three stages.

### A. Realize the correlations by a single sequence

Use frequencies

\[
n^{0.65}\leq k\leq n^{0.8}.
\]

Construct correlated Gaussian variables \(X_k\), with covariance given by the preceding positive semidefinite construction, and put

\[
S_k=\sqrt n\,w_k^{1/2}\operatorname{sgn}(X_k).
\]

The factors \(w_k\) introduce a controlled variation in the diagonal energies.

The identity

\[
\mathbb E[\operatorname{sgn}X\operatorname{sgn}Y]
=\frac2\pi\arcsin(\operatorname{Corr}(X,Y))
\]

allows the required correlations to be prescribed exactly by applying the inverse sine transformation to the covariance data.

The resulting dependency graph has polylogarithmic maximum degree. Concentration estimates therefore allow simultaneous control of all the relevant harmonic sums.

The construction produces a single sequence satisfying the multiplicative indexing relations in the Gram matrix.

### B. Realize the sequence by actual points on the circle

Define a probability density

\[
w(\theta)=
1+\frac{2}{n-2}\sum_{k\geq1}S_k\cos(k\theta).
\]

The random Fourier series is uniformly \(o(n)\) before normalization, so the density is positive and uniformly close to one.

Partition the upper semicircle into equal-mass intervals under this density. Choose one random point independently in each interval and include its conjugate.

This gives exactly \(n-2\) unimodular roots.

The logarithmic kernel

\[
D(t)=\log|2\sin(t/2)|
\]

can be truncated below at \(-100\log n\). Its Fourier expansion recovers the prescribed correlation energies.

The independent choices inside the small intervals allow concentration of the logarithmic sums, including the singularity corrections needed for the discriminants.

In the diagonal case the omitted self-interactions give the additional term

\[
\log n-\log a+O(1).
\]

This is the discrete correction that an abstract correlation matrix alone does not capture.

### C. Impose exact arithmetic on the initial coefficients

We can also prescribe the first moments using Newton's identities.

Suppose the first \(j-1\) coefficients have already been made integral. The \(j\)-th total power sum must then lie in a prescribed residue class modulo \(j\). Choose its closest admissible value.

The necessary correction has magnitude at most \(j/2\).

After sampling the angles, correct them through the deformation

\[
\theta\longmapsto
\theta+\sum_{j=1}^{M}c_j\sin(j\theta).
\]

The Jacobian of the first power sums, with the \(j\)-th equation divided by \(j\), is

\[
-2\left(
\sum_i\sin(j\theta_i)\sin(k\theta_i)
\right)_{j,k\leq M}.
\]

For near-uniform sampling this is

\[
-\frac{n-2}{2}I+o(n)
\]

in operator norm for the stated range of \(M\).

The implicit-function argument gives exact initial integrality while changing the high-frequency correlation structure by a negligible amount.

This is why the construction is more informative than simply exhibiting random configurations of points on the circle.

**Status of this result.** The agents and I have derived the covariance construction, its angular realization, and the estimates needed for the coefficient correction. I regard the full simultaneous theorem as a research draft requiring independent proof verification, particularly the uniformity over all powers and the primitive cyclotomic extensions. I would not yet cite it as an established theorem.

Even the underlying correlation construction already gives a significant warning about the proposed Dobrowolski improvements.

---

# 4. A second obstruction — the Dimitrov and Pólya approach

Another independent investigation revisited the radical method used in the proof of the Schinzel–Zassenhaus conjecture.

The natural hope is to obtain a rationality contradiction using an integral algebraic Laurent series whose branch points consist of powers of the Salem conjugates.

For example, consider the standard radical

\[
\sqrt{P_2(z)P_4(z)}.
\]

The question is whether one can choose sufficiently efficient branch cuts so that the resulting compact set has logarithmic capacity at most one.

We obtained a negative result that allows arbitrary choices of branch cuts.

### Capacity obstruction

Along a hypothetical sequence of Salem numbers tending to one, let \(E\) be any compact cut supporting a single-valued branch of this radical at infinity.

Then

\[
\boxed{
\log\operatorname{cap}(E)\gg L^2.
}
\]

More generally, the same obstruction applies to ordinary radicals formed from finitely many distinct positive integral powers of a Salem polynomial, including growing collections of powers.

The basic reason is that the unimodular branch points already force capacity extremely close to one from below. The exterior branch points then increase it by substantially more than the available deficit.

### The two competing quantities

The discriminant and a Vandermonde argument show that one can construct a probability measure supported on the portions of the cuts near the unimodular conjugates with logarithmic energy at least

\[
-O\left(\frac{\log n}{n}\right)
\]

for a bounded collection of powers.

Here the energy convention is

\[
I(\mu)=\iint\log|z-w|\,d\mu(z)d\mu(w).
\]

An exterior branch point near radius \(e^L\), separated from its nearest partner by distance \(\delta\), contributes a potential gain of order

\[
\frac{L^2}{1+\log^+(L/\delta)}.
\]

Consequently the capacity strategy can succeed only when the exterior branch point has an extraordinarily close partner.

Quantitatively, it requires separation on roughly the scale

\[
\boxed{
\delta\lesssim
L\exp\left(-c\,\frac{nL^2}{\log n}\right).
}
\]

For the usual Frobenius powers, the exterior points are separated on the scale of \(L\). This is far too large.

Voutier's bound guarantees

\[
\frac{nL^2}{\log n}\longrightarrow\infty,
\]

so optimizing the geometry of the branch cuts cannot repair the discrepancy.

### Why the nonmonic interlacer does not immediately help

This connects directly with our previous investigation of exponentially close nonmonic factors.

Suppose a primitive nonmonic irreducible polynomial supplies an exterior partner extremely close to \(R\).

At a prime dividing its leading coefficient, it necessarily has a conjugate outside the \(p\)-adic unit disk.

An integral Laurent series at infinity converges throughout the region

\[
|z|_p>1.
\]

It therefore cannot have a genuine branch singularity at that conjugate.

This excludes the straightforward strategy of inserting the nonmonic factor as an odd-order radical branch factor.

The surviving possibility is an algebraic function with more complicated monodromy, whose selected branch is regular at the offending conjugate. We have not constructed such a function.

---

# 5. A positive result — binary expansions for small Salem bases

The dynamics agent obtained a constructive result that is independent of the preceding obstructions.

### Proposed theorem — eventually periodic binary representations

Let \(\beta\) be a Salem number satisfying

\[
1<\beta\leq1.01.
\]

Then every

\[
x\in\mathbb Q(\beta),
\qquad 0<x<\frac1{\beta-1},
\]

admits an eventually periodic representation

\[
\boxed{
x=\sum_{n\geq1}d_n\beta^{-n},
\qquad d_n\in\{0,1\}.
}
\]

The digits need not be the greedy digits.

The argument exploits the fact that the expanding real coordinate can be controlled while simultaneously steering every neutral conjugate coordinate.

I have not checked whether this exact binary statement already appears in the literature. The proof mechanism is worth recording regardless.

## Proof mechanism

Replace the binary expansion by a balanced expansion with digits \(\pm1\), setting

\[
r=2x-\frac1{\beta-1}.
\]

The real state evolves by

\[
r_{k+1}=\beta r_k-u_{k+1},
\qquad u_{k+1}\in\{-1,1\}.
\]

For a conjugate \(\zeta_i\) on the unit circle, the corresponding state evolves by

\[
y_{i,k+1}=\zeta_i y_{i,k}-u_{k+1}.
\]

The objective is to keep every state bounded.

The reciprocal real coordinate is automatically controlled because its multiplier is \(\beta^{-1}<1\).

The challenge is the unit-circle coordinates.

### Simultaneous steering

Choose one member of each conjugate pair and write

\[
U=\operatorname{diag}(\zeta_1,\ldots,\zeta_D).
\]

For an initial neutral state \(y\ne0\), define

\[
c_n=\operatorname{Re}
\left\langle \frac y{\|y\|},U^{-n}\mathbf1\right\rangle.
\]

Since the \(\zeta_i\) and their inverses are distinct, orthogonality of exponential sums gives, uniformly in the initial direction,

\[
\frac1N\sum_{n=1}^{N}c_n^2\longrightarrow\frac12.
\]

Thus, for sufficiently large \(N\),

\[
\sum_{n=1}^{N}|c_n|
\geq\frac{N}{4\sqrt D}.
\]

We would like the digits \(u_n\) to correlate positively with \(c_n\) while controlling the expanding coordinate.

Prescribe a small desired signal

\[
a_n=\frac18\operatorname{sgn}(c_n).
\]

### The digit-pair construction

Group two consecutive balanced digits \(u,v\) by setting

\[
w=\frac{u+v}{2},\qquad
t=\frac{u-v}{2}.
\]

Then

\[
w\in\{-1,0,1\},
\]

and \(t=\pm1\) precisely when \(w=0\).

For the normalized tracking error \(e\), the two-step evolution is

\[
e'=\beta^2e+a-w+\delta(b-t),
\]

where

\[
a=\frac{a_1+a_2}{2},
\qquad
b=\frac{a_1-a_2}{2},
\qquad
\delta=\frac{\beta-1}{\beta+1}.
\]

Because \(\beta\leq1.01\),

\[
\delta<0.005.
\]

Choose \(w\) by randomized nearest-integer rounding of \(\beta^2e+a\), clipped at \(\pm1\). Whenever \(w=0\), choose the sign of \(t\) to give its desired mean \(b\).

The elementary tracking estimates give

\[
|e|\leq1.006,\qquad
\mathbb E|e|\leq0.506,
\]

and after the initial pair,

\[
|\mathbb E u-a_1|,\quad
|\mathbb E v-a_2|<0.047.
\]

Consequently, a realization of these digits exists with positive total correlation with the chosen neutral direction.

For a sufficiently long block, this yields

\[
\|y_{\rm new}\|^2
\leq
\|y\|^2-2\|y\|+N^2D.
\]

Thus the neutral coordinates can be kept bounded by iterating the construction.

A finite steering prefix, followed by short steering prefixes at the beginning of each block, keeps the expanding coordinate in the required tracking range. The block length can be chosen once for the given Salem number, independently of the current neutral state.

Finally, all states belong to a fixed fractional lattice

\[
q^{-1}\mathbb Z[\beta]
\]

for some positive integer \(q\).

Boundedness under every embedding leaves only finitely many possible states. A state must repeat, and repeating the intervening digit block gives the eventually periodic representation.

This would establish the theorem. \(\square\)

The distinction from Schmidt's greedy expansion problem is important. The construction uses the freedom to choose among several available digits.

## 6. A consequence directly relevant to Salem polynomials

The preceding construction can be applied to powers of the Salem number.

For every integer

\[
1\leq k\leq\frac{\log 1.01}{L},
\]

the number \(\lambda^k\) is a Salem number of the same degree, and

\[
\mathbb Q(\lambda^k)=\mathbb Q(\lambda).
\]

The equality of the fields follows because an embedding fixing \(\lambda^k\) must send \(\lambda\) to a conjugate of modulus \(\lambda\), and there is only one.

Apply the binary expansion theorem in base \(\lambda^k\) to \(x=\lambda-1\). We obtain

\[
\boxed{
1=\lambda^{-1}
+\sum_{n\geq1}d_n\lambda^{-1-kn}
}
\]

with eventually periodic binary digits.

After clearing the periodic denominator, the reciprocal Salem polynomial divides a polynomial of the form

\[
(1-z)(1-z^{kP})
-z\sum_{n=1}^{T+P}b_nz^{kn},
\]

where

\[
b_n\in\{-1,0,1\}.
\]

Here \(T\) and \(P\) are the preperiod and period.

Moreover, positivity forces the first nonzero term after the initial \(z\) to occur at an exponent at least

\[
1+\frac{\log(1/(\lambda-1))}{L}.
\]

Therefore a hypothetical Salem sequence approaching one admits an increasing collection of highly structured sparse multiples.

This is potentially useful because it supplies actual integral polynomial structure beyond the resultant inequalities.

The current weakness is the lack of sufficiently strong bounds on \(T\) and \(P\).

---

# 7. Where I think the real opportunity now lies

The six investigations have produced a fairly clear division.

| Approach | Assessment |
|---|---|
| Optimizing Dobrowolski multiplicities | A candidate sharp obstruction at exponent three |
| Adding prime powers and composite power resultants | Appears subject to the same obstruction |
| Radical-capacity arguments with Frobenius powers | Excluded by the exterior capacity cost |
| Weighted integer Chebyshev extremality | Explicit counterexample from the preceding investigation |
| Endpoint inequalities | Global minimality alone cannot supply the needed upper bounds |
| Binary dynamics and structured polynomial multiples | Positive construction, with uncontrolled period |
| Full arithmetic of the codifferent | Still viable, but requires exact lattice saturation |

My recommendation is to concentrate on **the arithmetic of the simultaneous sparse multiples**.

The feature we now have is stronger than the existence of an individual bounded-coefficient multiple. For every

\[
k\leq c/L
\]

we obtain a multiple whose nonexceptional support lies in a single residue class modulo \(k\), together with a long initial gap and a positive eventually periodic origin.

The immediate question is whether these different representations can coexist without forcing a cyclotomic factor or a smaller nonreciprocal algebraic integer.

That question is genuinely sensitive to integrality. The artificial angular configurations in the first part would have no reason to admit even one such representation.

**I would abandon the attempt to obtain the unrestricted gap through better constants in the existing endpoint and resultant inequalities.** The work above suggests that we should instead exploit exact polynomial divisibility across the simultaneous representations.

The unrestricted Salem problem remains open. The results above are research drafts, with the simultaneous resultant construction in particular requiring a full independent audit. The cloud workspace is still unavailable, so I have not been able to save or commit these proofs to the repository.

---

## 512 · User

Go ahead with your recommendations.

---

## 513 · Assistant

I’ll test whether the simultaneous sparse multiples impose a genuine restriction beyond having one eventually periodic expansion. I’ll also check the binary expansion proof independently, since the proposed attack depends on it.

---

## 514 · Assistant

The binary expansion argument now works for every Salem base below \(4/3\), including Lehmer’s number. We can also choose two sparse multiples whose exact polynomial gcd is the Salem polynomial. I’m checking the proof that removes common cyclotomic factors and what the gcd result actually buys us for the gap.

---

## 515 · Assistant

The strongest result goes beyond separate expansions for each power. One eventually periodic sign sequence can vanish at all the selected reciprocal powers at once, with prescribed multiplicities. I’ve checked a matching upper bound on the number of consecutive powers, so the construction reaches the right asymptotic scale. The remaining issue is whether integrality can rule out those simultaneous zeros for Salem numbers approaching one.

---

## 516 · Assistant

We have made a significant advance in the sparse-multiple direction. The multi-agent investigation produced three results that fit together, including a construction that simultaneously handles a growing number of powers of a hypothetical small Salem number.

**The strongest result is that we can prescribe the exact common polynomial divisor of two bounded-coefficient polynomials.** We can even prescribe multiplicities. This addresses the problem of extraneous factors absorbing the unwanted zeros, which has repeatedly obstructed our earlier approaches.

There is still a gap between this result and the unrestricted Salem conjecture. I will identify it precisely.

# 1. The main result — simultaneous polynomial multiples

Let \(\lambda\) be a Salem number, and write

\[
L=\log\lambda.
\]

Denote by \(F_k\) the minimal polynomial of \(\lambda^k\).

Recall that every positive integral power of a Salem number is a Salem number of the same degree. Indeed, the only conjugate of \(\lambda\) with modulus \(\lambda\) is \(\lambda\) itself, so

\[
\mathbb Q(\lambda^k)=\mathbb Q(\lambda).
\]

The following is the strongest construction we obtained.

## Theorem A — Synchronized bounded-coefficient multiples

Suppose that

\[
\boxed{K^2L<\frac1{110}.}
\]

Then there exists **one eventually periodic sequence**

\[
u_n\in\{-1,1\}
\]

such that

\[
\boxed{
\sum_{n\geq1}u_n\lambda^{-kn}=0
\qquad(1\leq k\leq K).
}\tag{1}
\]

Consequently, there exists a polynomial \(Q\in\mathbb Z[z]\) satisfying

\[
Q(0)=\pm1,\qquad
\|Q\|_{\mathrm{coeff},\infty}\leq2
\]

and

\[
\boxed{\prod_{k=1}^{K}F_k(z)\mid Q(z).}\tag{2}
\]

Moreover, the coefficients of \(Q\) consist of an initial consecutive block of \(\pm1\), followed by coefficients belonging to \(\{-2,0,2\}\).

We can strengthen this further.

## Theorem B — Exact common divisor

Under the same hypothesis, there exist two polynomials \(Q_1,Q_2\) of the preceding form such that

\[
\boxed{
\gcd(Q_1,Q_2)=\prod_{k=1}^{K}F_k.
}\tag{3}
\]

In particular, their common divisor has

- exactly \(K\) roots outside the closed unit disk;
- exactly \(K\) roots inside the open unit disk;
- exactly \(K(n-2)\) unimodular roots, where \(n=\deg F_1\);
- no cyclotomic factors;
- no extraneous noncyclotomic factors.

The individual polynomials can have many additional roots. Their additional factors can be made relatively prime.

This is considerably stronger than the original existence of separate sparse multiples.

There is also a multiplicity extension, discussed below.

---

# 2. Proof of the simultaneous construction

The construction uses three ingredients.

1. An interpolation inequality for real polynomials.
2. A rounding argument that preserves prescribed expectations.
3. Simultaneous control of the unimodular conjugates.

The third ingredient is where the Salem signature enters decisively.

## 2.1. A polynomial with small coefficient sum

We first construct a real polynomial

\[
H(z)=1-\sum_{j=1}^{m}h_jz^j
\]

such that

\[
H(e^{-kL})=0\qquad(1\leq k\leq K)
\]

and

\[
\boxed{\sum_{j=1}^{m}|h_j|\leq1.02.}\tag{4}
\]

Consider the space of polynomials

\[
P(x)=\sum_{k=1}^{K}a_kx^k.
\]

Markov's inequality on \([0,1]\) gives

\[
\|P'\|_\infty\leq2K^2\|P\|_\infty.
\]

The grid

\[
e^{-L},e^{-2L},e^{-3L},\ldots
\]

has maximum spacing at most \(L\), including the missing endpoint \(1\).

Consequently,

\[
\|P\|_\infty
\leq
\sup_{j\geq1}|P(e^{-jL})|
+2K^2L\|P\|_\infty.
\]

Therefore

\[
|P(1)|
\leq
\frac1{1-2K^2L}
\sup_{j\geq1}|P(e^{-jL})|.
\]

Our hypothesis gives

\[
\frac1{1-2K^2L}<1.02.
\]

By finite-dimensional duality, after truncating the grid sufficiently far, there are real \(h_j\) with

\[
P(1)=\sum_{j=1}^{m}h_jP(e^{-jL})
\]

and coefficient sum at most \(1.02\).

Applying this to \(P(x)=x^k\) proves (4).

Because we have strict slack, we may perturb \(H\) within the space satisfying these interpolation conditions. We can ensure that its prescribed roots are simple and that it does not vanish at any of the unimodular conjugates of the powers of \(\lambda\).

This last freedom will be important.

## 2.2. Producing binary signs without destroying the zeros

Let \(b_n\) be a small real control signal, and write

\[
a_n=b_n-\sum_{j=1}^{m}h_jb_{n-j}.
\]

We construct errors \(e_n\) and signs \(u_n\) recursively by

\[
e_n=\sum_{j=1}^{m}h_je_{n-j}+a_n-u_n.
\]

All initial errors and signals at nonpositive indices are zero.

In generating-function notation,

\[
U(z)=H(z)(B(z)-E(z)).
\]

Therefore, provided that \(b_n\) and \(e_n\) remain bounded,

\[
U(e^{-kL})=0
\]

simultaneously for all the prescribed \(k\).

This reduces the expanding-coordinate problem to keeping a real error sequence bounded.

There is an elementary deterministic rounding solution when \(a_n=0\). Choose

\[
u_n=\operatorname{sgn}\left(\sum h_je_{n-j}\right).
\]

If every previous error has absolute value at most one, the next error also has absolute value at most one.

However, we need considerably more freedom than deterministic rounding provides.

We need to choose signs that also control the unimodular conjugates.

## 2.3. The randomized rounding lemma

Put

\[
Z_n=\sum_{j=1}^{m}h_je_{n-j}.
\]

Suppose the previous errors are centered random variables satisfying

\[
|e_j|\leq3.5,
\qquad
\mathbb E e_j^2\leq4.
\]

Then

\[
|Z_n|\leq3.57,\qquad
\mathbb EZ_n=0,\qquad
\|Z_n\|_2\leq2.04.
\]

For a prescribed \(a_n\) with \(|a_n|\leq0.1\), choose \(u_n=1\) on the upper \((1+a_n)/2\) quantile of \(Z_n\), and \(u_n=-1\) on the rest. Split atoms randomly when necessary.

This guarantees

\[
\mathbb Eu_n=a_n.
\]

The new error is

\[
e_n=Z_n-u_n+a_n.
\]

It has mean zero.

Cantelli's inequality bounds the relevant quantile threshold by

\[
2.04\sqrt{\frac{1.1}{0.9}}.
\]

It follows that

\[
|e_n|\leq3.5.
\]

The quantile assignment also maximizes \(\mathbb E(Z_nu_n)\) among sign variables with the required expectation.

Compare it with the admissible conditional mean

\[
\mathbb E(u_n\mid Z_n)
=a_n+\frac{0.9}{3.57}Z_n.
\]

We obtain

\[
\mathbb E e_n^2
\leq
1+
\left(1-\frac{1.8}{3.57}\right)(2.04)^2
<4.
\]

Thus the error bounds are invariant.

The important consequence is that **we retain the freedom to prescribe the expected digits**, subject to a fixed small-amplitude restriction.

There is also a finite initialization procedure from any realized error history bounded by \(3.5\). First apply deterministic rounding with zero signal for \(4m\) steps. This brings every error into \([-1,1]\). Then use quantile rounding with the desired sign expectation equal to the current mean of \(Z_n\), clipped to \([-0.1,0.1]\). The maximum absolute error mean decreases by at least \(0.08\) per \(m\) steps until all means vanish. The same centered variance and support estimates apply.

The initialization has a fixed cost depending on \(H\), independently of the subsequent block length.

## 2.4. Control of every unimodular conjugate

Let

\[
\omega_1,\ldots,\omega_D
\]

contain one representative from every conjugate pair appearing among the \(F_k\).

All these frequencies are distinct, including their inverses. An equality between two different powered conjugates would, after applying a suitable Galois automorphism, contradict the distinct exterior moduli of the corresponding powers.

Write

\[
V=\operatorname{diag}(\omega_1,\ldots,\omega_D).
\]

The neutral states evolve according to

\[
y_{n+1}=Vy_n+u_{n+1}\mathbf1.
\]

For a fixed initial state \(y\ne0\), consider

\[
c_n=\operatorname{Re}
\left\langle \frac y{\|y\|},V^{-n}\mathbf1\right\rangle.
\]

The ability to prescribe a signal of the form \(a=H*b\) means that the effective frequencies available for steering are

\[
\widetilde c_n
=
c_n-\sum_{j=1}^{m}h_jc_{n+j}.
\]

These are nondegenerate because \(H\) was chosen to avoid the neutral frequencies.

Orthogonality of distinct exponentials gives

\[
\frac1N\sum_{n=1}^{N}|\widetilde c_n|^2
\geq c_H>0
\]

for every sufficiently large \(N\), uniformly over all initial directions \(y/\|y\|\).

In particular,

\[
\sum_{n=1}^{N}|\widetilde c_n|
\geq c'_H N.
\]

Choose the control signal

\[
b_n=-0.004\operatorname{sgn}(\widetilde c_n)
\]

away from the initialization and terminal portions of the block.

The rounding lemma gives a probability distribution on sign sequences for which the expected change has a strictly inward component in the neutral coordinates.

For sufficiently large fixed \(N\), there is a realization satisfying

\[
\|y_N\|^2
\leq
\|y\|^2-2\|y\|+N^2D.
\]

Iterating this construction keeps every neutral coordinate bounded.

The reciprocal real conjugates are contractive. The expanding coordinates are bounded because the generating-function identity gives an exact vanishing sum at each \(e^{-kL}\), so every expanding state is expressible through a bounded future tail.

## 2.5. Integrality forces eventual periodicity

For every \(k\), the state

\[
x_{k,N}=\sum_{j=1}^{N}u_j\lambda^{k(N-j)}
\]

belongs to \(\mathbb Z[\lambda^k]\).

Every conjugate of every \(x_{k,N}\) is bounded.

The joint state therefore lies in a bounded subset of a fixed arithmetic lattice.

Only finitely many joint states are possible. A state repeats.

Repeating the intervening sign block gives an eventually periodic common sign sequence satisfying (1).

If the preperiod is \(T\) and the period is \(P\), write

\[
Q(z)=
(1-z^P)\sum_{j\geq1}u_jz^{j-1}.
\]

Then \(Q\) is an integral polynomial of degree at most \(T+P-1\), with

\[
Q(0)=u_1=\pm1
\]

and all coefficients of absolute value at most two.

Since

\[
Q(\lambda^{-k})=0
\]

and the minimal polynomials are reciprocal, we have

\[
\prod_{k=1}^{K}F_k\mid Q.
\]

This proves Theorem A.

---

# 3. Removing the extraneous factors exactly

This addresses the principal problem we encountered in our previous work.

A single bounded-coefficient multiple can have many additional roots, including roots much further from the unit circle than the Salem root.

We can now ensure that none of those additional factors is common to two carefully chosen multiples.

## 3.1. Removing interior roots

Choose \(H\) generically in the interpolation construction so that its only algebraic zeros in the open unit disk are the designated points

\[
e^{-L},e^{-2L},\ldots,e^{-KL}.
\]

This is possible because the admissible affine space has strict coefficient-norm slack, and the unwanted algebraic zero conditions form a countable union of proper affine subspaces.

Suppose that \(w\) is an unwanted algebraic point in the open unit disk.

Start from any admissible finite prefix of the sign sequence. After the initialization procedure, compare two possible control signals which differ by an impulse at an index \(r\).

Their expected generating functions differ at \(w\) by a nonzero multiple of

\[
w^rH(w).
\]

By allowing a sufficiently long controlled block, the contribution of the remaining uncontrolled tail is arbitrarily small.

Therefore some finite extension of the prefix guarantees

\[
U(w)\ne0
\]

for every continuation.

The same argument applied to the derivative at a designated simple zero ensures

\[
U'(e^{-kL})\ne0.
\]

We can successively exclude any finite collection of unwanted interior zeros and prevent excess multiplicity at the designated roots.

## 3.2. Removing cyclotomic factors

This is subtler because an infinite sign series need not converge on the unit circle.

We exploit eventual periodicity directly.

Suppose we want to avoid a finite set of roots of unity, and let \(M\) be a common multiple of their orders.

Introduce \(M\) additional state coordinates recording the discrepancy of sign sums within each residue class modulo \(M\).

Prescribe small rational target means

\[
t_0=\delta,\qquad t_1=\cdots=t_{M-1}=0
\]

for a sufficiently small nonzero rational \(\delta\).

The Fourier transform of this target vector is nonzero at every \(M\)-th root of unity.

These additional coordinates can be controlled simultaneously with the Salem neutral coordinates. Indeed, the extra frequencies are roots of unity, whereas the Salem neutral frequencies are never roots of unity.

The same exponential orthogonality argument applies, with \(H\) chosen to avoid these finitely many additional frequencies.

The extra discrepancy states lie in a fixed rational lattice. Once the full state repeats, including the phase modulo \(M\), the resulting period is a multiple of \(M\), and its sign sums in each residue class are exactly the prescribed means times the corresponding number of positions.

Consequently, for every \(\xi^M=1\),

\[
\sum_{j=1}^{P}u_{T+j}\xi^{T+j}\ne0.
\]

Hence the cleared polynomial does not vanish at any of the specified roots of unity.

## 3.3. Obtaining the exact gcd

Choose a first polynomial \(Q_1\) by Theorem A.

It has finitely many irreducible factors.

Every noncyclotomic irreducible factor of \(Q_1\) has at least one root inside the open unit disk. Indeed, its constant coefficient is a unit, so its reversed polynomial is monic, and Kronecker's theorem applies if all reversed roots lie in the closed unit disk.

For every unwanted noncyclotomic factor, choose one of its interior roots.

Construct \(Q_2\) by simultaneously

- excluding these interior roots;
- ensuring simplicity at the designated Salem roots;
- excluding the finitely many cyclotomic factors of \(Q_1\).

Then

\[
\boxed{
\gcd(Q_1,Q_2)=F_1F_2\cdots F_K.
}
\]

This proves Theorem B.

The argument also gives the following stronger selection property.

> Given any finite collection of unwanted irreducible factors, we can construct a synchronized multiple avoiding all of them simultaneously.

This is the first point in this direction where we have genuine control over the additional irreducible factors.

---

# 4. The synchronization scale is optimal

There is a matching upper bound, independent of algebraicity.

Let

\[
U(z)=\sum_{n\geq0}u_nz^n,\qquad u_n\in\{-1,1\}.
\]

Suppose that

\[
U(e^{-kL})=0,\qquad 1\leq k\leq K.
\]

Consider the disk centered at \(1/4\) with radius \(3/4\), tangent to the unit circle at \(1\).

At the center,

\[
|U(1/4)|
\geq1-\sum_{n\geq1}4^{-n}
=\frac23.
\]

On its boundary,

\[
|U(z)|\leq\frac1{1-|z|}.
\]

The logarithm of this upper bound is integrable around the boundary because its sole singularity is logarithmic.

Jensen's formula therefore gives an absolute constant \(C\) such that

\[
\sum_{\substack{U(x)=0\\1/2<x<1}}(1-x)\leq C,
\]

counting multiplicity.

In particular,

\[
\sum_{k=1}^{K}(1-e^{-kL})\leq C.
\]

A sign series has no real zero strictly below \(1/2\), so the designated roots satisfy \(kL\leq\log2\).

It follows that

\[
1-e^{-kL}\geq\frac{kL}{2}.
\]

Thus

\[
\boxed{
LK(K+1)\leq4C.
}
\]

Combining this with Theorem A yields

\[
\boxed{
K_{\max}(\lambda)\asymp\frac1{\sqrt{\log\lambda}}
}
\]

in the small-\(L\) regime, where \(K_{\max}\) measures the maximum number of consecutive powers that can be annihilated simultaneously by an eventually periodic sign series.

This is an important limitation. We have reached the optimal order of magnitude for this particular synchronization mechanism.

---

# 5. Multiplicity amplification

The agents also found a promising generalization that goes beyond distinct powers.

Let \(r_1,\ldots,r_K\) be nonnegative integers. The desired conclusion is

\[
\boxed{
\prod_{k=1}^{K}F_k^{r_k}\mid Q,
\qquad
\|Q\|_{\mathrm{coeff},\infty}\leq2.
}
\]

The natural condition becomes

\[
\boxed{
L\sum_{k=1}^{K}kr_k<c
}\tag{5}
\]

for a suitable absolute constant \(c>0\).

There are two changes to the proof.

### Interpolation with multiplicities

Instead of requiring simple interpolation, impose

\[
H^{(j)}(e^{-kL})=0,
\qquad 0\leq j<r_k.
\]

The relevant approximation space consists of exponential polynomials

\[
\sum_{k,j}a_{k,j}t^je^{-kt}.
\]

Newman's inequality for Müntz polynomials, with coalescing exponents, gives the required interpolation norm bound on the scale of \(\sum kr_k\).

### Neutral coordinates with multiplicities

The neutral dynamics must now include Jordan blocks.

For a root \(\zeta\) of multiplicity \(r\), work in

\[
\mathbb C[\varepsilon]/(\varepsilon^r)
\]

with multiplication by

\[
A=\zeta(1+\varepsilon).
\]

The resulting frequencies are polynomially modulated exponentials

\[
n^j\zeta^n,\qquad 0\leq j<r.
\]

Rescale the \(j\)-th coordinate by \(N^{-j}\) over a block of length \(N\). The rescaled Gram matrix converges to a positive definite matrix by polynomial-exponential orthogonality.

This gives a controllable system on the rescaled coordinates. The rounding errors must be controlled over subblocks before returning to the original coordinates.

We have a proof outline for this extension, but I would keep it separate from Theorems A and B until the Jordan-block argument has received a further audit.

The most interesting specialization is

\[
K=1,\qquad r_1\asymp L^{-1}.
\]

It would give two height-two polynomials with

\[
\gcd(Q_1,Q_2)=F_1^{\,\lfloor c/L\rfloor}.
\]

Jensen's inequality again shows that this multiplicity scale is optimal up to an absolute constant.

---

# 6. A second result — binary expansions throughout the small Salem range

We also improved the earlier binary expansion theorem.

The initial threshold was \(1.01\). The next argument reached approximately \(1.2071\).

The latest argument reaches

\[
\boxed{\beta<\frac43.}
\]

This includes every Salem number below the smallest Pisot number.

### Theorem C

Let \(\beta\) be a Salem number with \(1<\beta<4/3\). Then every

\[
x\in\mathbb Q(\beta)\cap
\left[0,\frac1{\beta-1}\right]
\]

has an eventually periodic binary expansion

\[
x=\sum_{n\geq1}d_n\beta^{-n},
\qquad d_n\in\{0,1\}.
\]

Furthermore, every finite prefix admitting an infinite continuation can be retained.

The improvement comes from replacing a variance bound with an invariant inequality for the complete error distribution.

For a centered random error \(e\), define its upper quantile integral by

\[
\mathcal L_e(t)=
\sup_{\Pr(A)=t}\mathbb E[e\,1_A],
\]

allowing random splitting of atoms.

Maintain the invariant

\[
\mathcal L_e(t)\leq C t(1-t),
\qquad C=\frac4\beta.
\]

Since \(\beta<4/3\), we have \(C>3\).

For prescribed mean \(a\), set \(p=(1+a)/2\) and assign \(u=1\) to the top \(p\)-quantile of \(e\). The rest receives \(u=-1\).

The updated error is

\[
e'=\beta e-u+a.
\]

Consider an event of mass \(s\), taking mass \(m\) from the upper quantile and \(s-m\) from the lower one.

Concavity of \(\mathcal L_e\) gives the bound

\[
\mathbb E[e1_A]
\leq C\bigl[s(1-s)-(p-m)(s-m)\bigr].
\]

Using \(\beta C=4\), the slack in the desired invariant is at least

\[
(C-3)s(1-s)+(2m-s)^2+a(s-2m).
\]

For \(s\leq1/2\), this is nonnegative whenever

\[
|a|\leq\frac{C-3}{2}.
\]

For \(s>1/2\), apply the same argument to the complementary event and the reflected error distribution.

This proves invariance.

The previous neutral-coordinate steering argument now applies with a fixed positive amplitude depending only on \(\beta\). The real tracking error remains bounded by \(C\), and

\[
C(\beta-1)<1
\]

ensures that the block initialization can be repeated.

This proves the existence of the expansion using the bounded arithmetic lattice argument.

I have not verified whether this exact binary expansion theorem is already known in the literature. It makes no claim about the greedy expansion.

## Consequence for sparse multiples

For every integer

\[
k<\frac{\log(4/3)}{L}
\]

we can represent \(\lambda-1\) in base \(\lambda^k\), obtaining

\[
1=\lambda^{-1}
+\sum_{n\geq1}d_n\lambda^{-1-kn}.
\]

Thus we have separate sparse multiples at the stronger scale \(k\asymp L^{-1}\), alongside the synchronized multiples at scale \(K\asymp L^{-1/2}\).

The same prefix-selection and cyclotomic-control arguments allow the common unwanted factors of the separate sparse multiples to be removed.

---

# 7. What would actually prove the unrestricted gap now?

The most promising formulation obtained in this round concerns common divisors of bounded-coefficient polynomials with highly constrained coefficients.

Let \(\mathcal B\) consist of polynomials

\[
Q(z)=(1-z^P)\sum_{n\geq0}u_nz^n,
\]

where \(u_n\in\{-1,1\}\) is eventually periodic with period \(P\).

Every member has coefficient height at most two, constant coefficient of absolute value one, and

\[
Q(z)\equiv1+z+\cdots+z^{P-1}\pmod2.
\]

A hypothetical sequence of Salem numbers tending to one would force pairs \(Q_1,Q_2\in\mathcal B\) with

\[
\gcd(Q_1,Q_2)=\prod_{k=1}^{K}F_k,
\qquad K\longrightarrow\infty,
\]

where the factors are pairwise distinct powers of the same Salem number.

The common divisor has Mahler measure

\[
M\left(\prod_{k=1}^{K}F_k\right)
=
\exp\left(\frac{LK(K+1)}2\right).
\]

For our construction this remains bounded by a small absolute constant even though \(K\to\infty\).

In fact, taking \(K=o(L^{-1/2})\) gives

\[
M\left(\prod_{k=1}^{K}F_k\right)\longrightarrow1.
\]

We therefore have a structured obstruction involving all of the following simultaneously.

- Two bounded-coefficient integer polynomials.
- Exact control of their common irreducible factors.
- A growing number of noncyclotomic factors.
- A common splitting field.
- Exterior roots in geometric progression.
- Almost all roots on the unit circle.
- Mahler measure approaching one.

There is a crucial caveat. A generic theorem about common divisors of height-two polynomials is unlikely to suffice. Classical pigeonhole arguments already produce bounded-coefficient multiples of polynomials with small Mahler measure. We need to exploit the special coefficient structure, the simultaneous power relations, or the prescribed multiplicities.

The next approach I would pursue is **the interaction between multiplicity amplification and the congruence**

\[
Q(z)\equiv\frac{1-z^P}{1-z}\pmod2.
\]

For instance, if \(F^r\mid Q\), then

\[
\overline F^{\,r}
\mid\frac{1-z^P}{1-z}
\quad\text{over }\mathbb F_2.
\]

This forces substantial divisibility of \(P\), already at the first prime, while the archimedean construction imposes simultaneous high-order vanishing at all the unimodular conjugates. The question is whether higher \(2\)-adic information and simultaneous control of multiple periods can force something stronger than a lower bound on their lengths.

We have not obtained that contradiction yet.

---

## Overall assessment

| Result | Status |
|---|---|
| Eventually periodic binary expansions below \(4/3\) | Proof obtained |
| Separate sparse multiples for \(k\ll L^{-1}\) | Proof obtained |
| One signed sequence annihilating \(K\asymp L^{-1/2}\) powers | Proof obtained |
| Two synchronized multiples with exact prescribed gcd | Proof obtained |
| Optimality of the synchronization exponent | Proof obtained |
| Multiplicity amplification to order \(L^{-1}\) | Proof outline, further audit needed |
| Unrestricted Salem gap | Open |

I regard the exact common-divisor construction as the most important progress of this round. It removes an obstruction that had persisted throughout our earlier work on sparse multiples.

These are mathematical research drafts, and I have not established their literature priority. The cloud workspace remains unavailable, so I have not been able to incorporate them into the repository or run independent computational verification.

---

## 517 · User

Continue with the multi-agent approach. Let us prove the multiplicity amplification rigorously and exploit the higher 2-adic congruences and simultaneous period constraints to try to close the unrestricted Salem gap.

---

## 518 · Assistant

I’ll split the work between the multiplicity proof, an independent audit of the repeated-root argument, and the higher \(2\)-adic constraints. I’ll check whether those constraints survive the freedom to enlarge a period.

---

## 519 · Assistant

The multiplicity argument checks out, including the repeated roots on the unit circle. We also found a stronger limitation on the \(2\)-adic approach. For a fixed amplified divisor, once a period passes the mod‑2 test, a positive fraction of the period length in bits of precision can still be satisfied. I’m checking how this compares with the precision at which the algebraic norm forces exact divisibility.

---

