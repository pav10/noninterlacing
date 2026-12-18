# Noninterlacing Codex chat: messages 455–490

[Archive index](README.md)

## 455 · Assistant

The constant-four classification is complete. Every primitive multiplier factors into two binomials. I also found that equality in the earlier endpoint test at \(-2\) already gives a monic interlacer at any level. I’ll check which other cases reduce to level one.

---

## 456 · Assistant

We have completed the classification of constant-coefficient-four cyclotomic multipliers. There is also a concrete counterexample showing that the resulting simple-pole construction fails to recover an optimal interlacer for one of the smallest known Salem numbers.

This gives us a finite, exact test for the method. It also suggests that we should move away from imposing simple auxiliary poles.

# 1. Complete classification at level two

Write
\[
C_a(x)=z^a+z^{-a},\qquad x=z+z^{-1}.
\]

**Theorem 1.** Suppose \(P\in\mathbb Z[z,z^{-1}]\) is symmetric, nonnegative on the unit circle, has constant coefficient \(4\), and its polynomial lift has only roots of unity as zeros.

Then \(P\) belongs to one of the following families:
\[
\boxed{
\begin{aligned}
&P=4,\\
&P=2(2\pm C_a),\\
&P=(2-sC_a)(2-tC_b),
\qquad 1\leq a<b,\quad s,t\in\{-1,1\}.
\end{aligned}}
\tag{41}
\]

Conversely, every polynomial in this list has the required properties.

### Proof

Nonnegativity forces every unit-circle zero to have even multiplicity.

As all the zeros are cyclotomic, there exists an integral polynomial \(A\), reciprocal or anti-reciprocal, such that
\[
P(z)=cA(z)A(z^{-1}),
\qquad c\in\mathbb Z_{>0}.
\]

Writing \(A=\sum a_i z^i\), Parseval gives
\[
4=c\sum_i a_i^2.
\]

There are only three possibilities.

- \(c=4\), and \(A\) is a monomial.
- \(c=2\), and \(A\) has two nonzero coefficients, both of absolute value one.
- \(c=1\), and primitive \(A\) has four nonzero coefficients, all of absolute value one.

In the last case, remove a monomial and normalize the constant coefficient to one. Reciprocity or anti-reciprocity forces the support to have the form
\[
0,\ a,\ b,\ a+b.
\]

The same symmetry forces the signs to satisfy
\[
A(z)=1-sz^a-tz^b+stz^{a+b}.
\]

Hence
\[
A(z)=(1-sz^a)(1-tz^b).
\]

Taking its squared absolute value proves (41). \(\square\)

This is a complete classification. No bound on \(a\) or \(b\) has been assumed.

The first two families are inessential for genuine level two in the simple-pole quadrature construction. We could divide the multiplier by two and obtain a positive element of trace one.

Accordingly, **the only genuinely new level-two multipliers are products of two binomial factors.**

---

# 2. An exact simple-pole criterion

Let
\[
\gamma=\frac{g(R)}{f'(R)}
\]
be a totally positive codifferent element with
\[
\operatorname{Tr}\gamma=2.
\]

For a primitive multiplier
\[
P=(2-sC_a)(2-tC_b),
\qquad a<b,
\]
put
\[
D(z)=(z-z^{-1})\frac{g(x)}{f(x)}.
\]

The reverse quadrature construction from our preceding discussion is
\[
S(z)=\frac{D(z)+E(z)}{P(z)},
\]
where
\[
E(z)=2-2sz^a-2tz^b
+st(z^{a+b}+z^{b-a}).
\]

There is a useful identity:
\[
E(z)+s(z^a-z^{-a})
=(2-sC_a)(1-tz^b).
\]

Let \(U_k\) denote the Chebyshev polynomial of the second kind. Define
\[
H(x)=g(x)-sU_{a-1}(x/2)f(x).
\]

It follows that
\[
\boxed{
S(z)=\frac1{1-tz^{-b}}
+
\frac{(z-z^{-1})H(x)}
{f(x)P(x)}.
}
\tag{42}
\]

This identity determines exactly when the auxiliary poles are simple.

**Theorem 2.** The function \(S\) has at most simple auxiliary poles if and only if the following divisibility requirements hold.

| Auxiliary root \(\zeta\) | Required multiplicity of \(\zeta+\zeta^{-1}\) in \(H\) |
|---|---:|
| Nonreal root of exactly one of \(z^a-s,z^b-t\) | 1 |
| Nonreal root of both binomials | 3 |
| Shared endpoint \(\zeta=\pm1\) | 1 |
| Unshared endpoint | 0 |

An equivalent single polynomial divisibility test is
\[
\boxed{
(z^a-s)(z^b-t)\gcd(z^a-s,z^b-t)
\mid
z^{d+a}(z-z^{-1})H(z+z^{-1}).
}
\tag{43}
\]

Everything in (43) is integral.

The reason is that an unshared binomial root has multiplicity two in the Laurent multiplier, and a shared root has multiplicity four. To leave at most a simple pole, the numerator must cancel respectively one or three orders.

This is considerably easier to test than constructing the rational function and numerically examining all its residues.

---

# 3. The search is finite for every fixed interlacer

There is another useful consequence of (42).

At every nonreal root of \(z^a=s\),
\[
U_{a-1}(x/2)=0.
\]

Consequently \(g\) itself must vanish there.

Thus
\[
z^a-s\mid z^d(z-z^{-1})g(z+z^{-1}).
\]

The polynomial on the right has degree \(2d\), so
\[
\boxed{a\leq2d.}
\]

Similarly, the degree of the polynomial on the right-hand side of (43) is \(2(d+a)\). Therefore
\[
a+b\leq2(d+a),
\]
which implies
\[
\boxed{b\leq2d+a\leq4d.}
\]

This gives an exhaustive search involving only \(O(d^2)\) pairs for a specified level-two interlacer.

There is no longer any uncertainty about very large conductors escaping the search.

---

# 4. A counterexample at the fourth-smallest Salem number

Consider
\[
\lambda=1.202616743688\ldots
\]
with trace polynomial
\[
f(x)=x^7-8x^5+19x^3-12x-1.
\]

Its Salem polynomial is
\[
F(z)=z^{14}-z^{12}-z^7-z^2+1.
\]

Recall from our exact optimization that the optimal polynomial for Problem (9) is
\[
q(x)=2x^5+x^4-8x^3-2x^2+6x+1.
\]

The corresponding objective is
\[
\frac{q(R)}{f'(R)}
=0.698114796701\ldots.
\]

Multiplying by \(x-2\) gives the totally positive level-two interlacer
\[
\begin{aligned}
g(x)&=(x-2)q(x)\\
&=2x^6-2x^5-11x^4+14x^3\\
&\qquad+10x^2-11x-2.
\end{aligned}
\]

I tested it against the complete classification (41), using exact integer polynomial division.

The result is
\[
\boxed{
\text{No admissible primitive constant-four multiplier gives simple auxiliary poles.}
}
\]

### The exhaustive calculation

The first divisibility condition leaves only six possible short binomials.

| \(a\) | \(s\) |
|---:|---:|
| 1 | \(+1\) |
| 1 | \(-1\) |
| 2 | \(+1\) |
| 3 | \(+1\) |
| 3 | \(-1\) |
| 6 | \(+1\) |

Testing the longer binomial leaves four candidates:
\[
(a,s,b,t)=
\begin{cases}
(1,+1,2,+1),\\
(1,-1,2,+1),\\
(3,+1,6,+1),\\
(3,-1,6,+1).
\end{cases}
\]

All four fail the shared-endpoint condition.

Indeed,
\[
f(2)=f(-2)=-1,\qquad
g(2)=0,\qquad g(-2)=12.
\]

For \(s=+1\), the common endpoint \(2\) would require
\[
g(2)=a f(2)=-a,
\]
which is impossible.

For \(s=-1\), since \(a\) is odd, the common endpoint \(-2\) would require
\[
g(-2)=-a f(-2)=a,
\]
which fails for \(a=1,3\).

Finally, the nonprimitive multipliers cannot realize this particular \(\gamma\), because \(g/2\) is not integral.

This completes the exclusion.

It is important to state the quantifier correctly. We have excluded this construction for the **optimal interlacer** of the example. There are other positive codifferent elements in the same field, and the example itself admits level-one interlacers.

---

# 5. Comparison with other small Salem numbers

I repeated the divisibility test for several other previously computed minimizers of Problem (9).

| Salem number | Absolute resultant of \(q\) | Successful primitive multipliers |
|---:|---:|---|
| 1.200027 | 5 | \((2-C_1)(2+C_3)\), \((2-C_1)(2+C_7)\) |
| 1.202617 | 7 | None |
| 1.232614 | 1 | None |
| 1.252776 | 13 | \((2-C_1)(2+C_3)\), \((2-C_1)(2+C_5)\), \((2-C_2)(2+C_4)\) |

There is a useful distinction here.

Even a resultant-one optimal interlacer need not arise from this simple-pole construction. Conversely, an interlacer with resultant 13 can arise from several such constructions.

The two restrictions are genuinely different.

---

# 6. A correction to the earlier record-descent programme

One agent noticed an identity that we should have exploited earlier.

Recall the endpoint condition
\[
\operatorname{Tr}\left(\frac{\gamma}{R+2}\right)=1.
\]

We previously regarded this as an interesting boundary case of the interlacer descent test.

In fact, it already implies the existence of a monic interlacer.

**Theorem 3.** Suppose \(g\in\mathbb Z[x]\) strictly interlaces \(f\), has positive leading coefficient of any size, and satisfies
\[
g(-2)=-f(-2).
\]

Then \(f\) has a monic integral interlacer.

### Proof

Define
\[
h(x)=\frac{f(x)+g(x)}{x+2}.
\]

The endpoint identity ensures that \(h\) is integral.

It is monic and has degree \(d-1\).

At every root \(\rho_i\) of \(f\),
\[
\frac{h(\rho_i)}{f'(\rho_i)}
=
\frac{g(\rho_i)}{(\rho_i+2)f'(\rho_i)}
>0.
\]

Therefore \(h\) strictly interlaces \(f\). \(\square\)

This gives a stronger interpretation of the earlier census calculations: whenever endpoint equality was observed, the existence of a level-one interlacer followed automatically.

There is also a more general statement for the two-binomial construction.

Suppose
\[
a\mid b,\qquad t=s^{b/a}.
\]

Then every zero of the shorter binomial is already a zero of the longer one. The simple-pole criterion implies that
\[
\frac{\gamma}{2-sC_a(R)}
\]
belongs to the codifferent and has trace one.

For \(s=-1\), it is totally positive.

Thus this entire nested family cannot produce genuinely minimum-level-two examples.

---

# 7. A more promising observation — classify arbitrary bounded levels

The proof of Theorem 1 contains a general fact which may be more useful than the level-two classification itself.

**Theorem 4.** Let \(P\) be a globally nonnegative integral Laurent polynomial with cyclotomic lift and constant coefficient \(2j\).

Then
\[
P(z)=cA(z)A(z^{-1}),
\]
where \(A\) is an integral cyclotomic product satisfying
\[
\boxed{
c\sum_k a_k^2=2j.
}
\]

In particular,
\[
\#\operatorname{supp}A\leq2j,\qquad
\|A\|_\infty\leq\sqrt{2j}.
\]

Therefore, **bounded-level globally nonnegative cyclotomic corrections necessarily have bounded sparsity in their spectral factors**.

This connects our current investigation with the earlier sparse-polynomial programme, but now sparsity is derived from the trace bound rather than introduced as a heuristic assumption.

For example:

| Level \(j\) | Maximum number of terms in \(A\) |
|---:|---:|
| 1 | 2 |
| 2 | 4 |
| 3 | 6 |
| 4 | 8 |
| 5 | 10 |

This invites the use of sparse cyclotomic factorization results and theorems about vanishing sums of roots of unity.

There remains a serious limitation: allowing repeated poles in the auxiliary rational function makes these sparse multipliers easy to manufacture from an existing positive codifferent element. Sparsity of this particular multiplier alone cannot prove the gap.

---

# 8. Where I think we should go next

The current programme has accumulated several negative results. We should take them seriously.

| Strategy | Conclusion |
|---|---|
| Small uniform auxiliary polynomials \(H_p\) | Strongly obstructed |
| Universal multiplicative descent | False |
| Resultant-one minimizers | False |
| Arbitrarily long rational contact | Equivalent to the existing arithmetic problem |
| Low-degree sign-changing cyclotomic multipliers | Excluded |
| Constant-four multiplier classification | Complete |
| Simple-pole representation of every optimal interlacer | False |

I would now move away from classifying further auxiliary rational functions.

The most promising remaining problem is still the following arithmetic statement:
\[
\boxed{
\min_{\substack{\gamma\in\mathbb Z[R]^\vee\\
\gamma\gg0}}\operatorname{Tr}\gamma
=o\!\left(\log\frac1{\log\lambda}\right).
}
\]

The important distinction is that we should seek this element **directly in the codifferent**, without requiring it to have a prescribed resultant, a special rational representation, or a particular cyclotomic multiplier.

The next approach I would investigate is the arithmetic of the positive integral quadratic forms
\[
Q_\gamma(a)=\operatorname{Tr}(\gamma a^2),
\qquad a\in\mathbb Z[R].
\]

For a minimum-trace \(\gamma\), they satisfy the unusually strong condition
\[
Q_\gamma(a)\geq Q_\gamma(1)
\qquad(a\ne0).
\]

Moreover, multiplication by \(R\) is integral, self-adjoint, and has exactly one eigenvalue above \(2\).

That combination may contain more information than the ordinary theory of positive codifferent elements or the arbitrary-lattice estimates we have used before. In particular, it does not depend on the existence of an integral symmetric realization in the standard square lattice, which was the obstruction in our earlier matrix programme.

The unrestricted Salem gap remains open. This round completes the level-two classification and provides an exact counterexample to its universality, but it does not establish a new unconditional Mahler-measure lower bound.

The cloud workspace remains unavailable. I performed the exact divisibility tests in the JavaScript execution engine, but could not commit the scripts or proofs to the repository.

---

## 457 · User

Continue with the multi-agent approach. Let us try to exploit the minimality of the quadratic form Q_γ and the Salem signature to bound the minimum trace independently of the degree.

---

## 458 · Assistant

I’ll split the attack between the minimum-vector inequalities, the single exterior eigenvalue, and arithmetic properties of the trace lattice. I’ll check each proposed bound against the obstructions we’ve already found.

---

## 459 · Assistant

All three agents found the same obstruction. Taking \(\gamma=1\) gives a unique shortest pair \(\pm1\) and trace \(d\) for every Salem trace. I’ll focus on comparisons with other codifferent elements, which can distinguish a global minimum from this example.

---

## 460 · Assistant

I found a stronger test for a global minimizer. If its numerator shares too large a factor with the trace polynomial modulo a prime, a short polynomial gives an additive move in the codifferent. I’ll check the constants and compare this with the quadratic-form bound.

---

## 461 · Assistant

The multi-agent attack found a **genuine obstruction to the minimum-vector strategy**, but also a stronger arithmetic consequence of *global* minimality that gives a new descent mechanism.

The distinction between local and global minimality turns out to be essential here.

Let
\[
\mathcal O=\mathbb Z[R],\qquad
\mathcal O^\vee=\frac1{f'(R)}\mathcal O,
\]
and write
\[
j=\min_{\substack{\gamma\in\mathcal O^\vee\\\gamma\gg0}}
\operatorname{Tr}\gamma.
\]

We want to bound \(j\) independently of the degree.

---

# 1. Why the minimum-vector argument alone cannot work

Three agents independently identified the same counterexample.

Take
\[
\gamma=1\in\mathcal O^\vee.
\]

Then
\[
Q_1(a)=\operatorname{Tr}(a^2).
\]

For every nonzero \(a\in\mathcal O\), AM–GM gives
\[
\operatorname{Tr}(a^2)
\geq d|N(a)|^{2/d}
\geq d.
\]

Equality holds only for \(a=\pm1\).

Consequently,
\[
\boxed{
Q_1(1)=\min_{a\ne0}Q_1(a)=d.
}
\]

This quadratic form possesses all the properties we initially intended to exploit:

- It is positive definite and integral.
- Multiplication by \(R\) is self-adjoint.
- Its distinguished shortest vector is \(1\), unique up to sign.
- The operator has exactly one eigenvalue exceeding \(2\).
- The remaining eigenvalues belong to \((-2,2)\).
- The orbit of \(1\) under multiplication by \(R\) generates the entire lattice.

Nevertheless its minimum grows linearly with the degree.

Even requiring primitivity does not generally remove this example. For instance, if \(\operatorname{Tr}R=\pm1\), then the corresponding trace functional is primitive.

**We must exploit comparisons with other elements of the codifferent, beyond multiplication by integral squares.**

---

# 2. Global minimality gives an empty-box theorem

This is the first useful new result.

Among all totally positive codifferent elements attaining the minimum trace \(j\), choose \(\gamma\) with maximal exterior embedding
\[
s=\sigma_R(\gamma).
\]

Such an element exists because the set of positive elements of bounded trace is finite.

Write
\[
\gamma_i=\sigma_i(\gamma)>0.
\]

## Theorem 1 — Global minimality box

There is no nonzero \(\beta\in\mathcal O^\vee\) satisfying
\[
|\sigma_i(\beta)|<\gamma_i
\qquad(1\leq i\leq d).
\]

Moreover, the only nonzero codifferent elements satisfying the corresponding weak inequalities are \(\pm\gamma\).

### Proof

Suppose such a \(\beta\) exists.

Both
\[
\gamma+\beta,\qquad \gamma-\beta
\]
are totally positive codifferent elements.

Minimality gives
\[
j+\operatorname{Tr}\beta\geq j,
\qquad
j-\operatorname{Tr}\beta\geq j.
\]

Hence
\[
\operatorname{Tr}\beta=0.
\]

Both perturbed elements therefore attain the minimal trace.

Since \(\beta\ne0\), its exterior embedding is nonzero. One of the two perturbed elements has exterior embedding strictly larger than \(s\), contradicting our choice of \(\gamma\).

For weak inequalities, equality at even one embedding implies \(\beta=\pm\gamma\), by injectivity of that embedding. \(\square\)

This is a full-dimensional arithmetic restriction on the minimizing element.

## Corollary — A bound on the resultant

Write
\[
\gamma=\frac{g(R)}{f'(R)}.
\]

The covolume of the codifferent lattice is
\[
\operatorname{covol}(\mathcal O^\vee)
=|\operatorname{disc}f|^{-1/2}.
\]

The empty box has volume
\[
2^d N(\gamma).
\]

Minkowski's theorem yields
\[
N(\gamma)\leq|\operatorname{disc}f|^{-1/2}.
\]

Therefore
\[
\boxed{
|\operatorname{Res}(f,g)|
\leq\sqrt{|\operatorname{disc}f|}.
}
\tag{44}
\]

This excludes the counterexample \(\gamma=1\), for which the corresponding resultant is \(|\operatorname{disc}f|\).

It still does not bound the trace. AM–GM controls the trace in the opposite direction to the one needed.

---

# 3. A new modular descent theorem

The arithmetic agent found a way to exploit the special shape of the Salem spectrum and the congruence lattice simultaneously.

This works for any initial positive codifferent element, so it actually supplies a procedure for finding smaller elements whenever its hypotheses are met.

Let
\[
\delta=\frac{h(R)}{f'(R)}\gg0,\qquad
t=\operatorname{Tr}\delta.
\]

Fix a modulus \(m\geq2\) and an integer \(N\leq d\).

Consider the lattice of polynomials
\[
\Lambda_{N,m}(h)=
\left\{
a\in\mathbb Z[x]_{<N}:
ah\equiv0\pmod{m,f}
\right\}.
\]

Let \(I\) be its index in \(\mathbb Z[x]_{<N}\).

Every nonzero member \(a\) gives another totally positive codifferent element
\[
\delta'=\frac{\delta\,a(R)^2}{m}.
\]

Indeed,
\[
\frac{h(R)a(R)}{m}\in\mathcal O,
\]
and multiplication by \(a(R)\) preserves integrality.

Consequently
\[
j\leq\frac{Q_\delta(a)}m.
\]

We can bound the right-hand side using the Salem signature.

## Theorem 2 — Quadratic modular replacement

Let \(\mathfrak h_N\) denote the Hermite constant in dimension \(N\). Then
\[
\boxed{
j(f)\leq
\frac{4\mathfrak h_N\lambda^2t}{m}
I^{2/N}.
}
\tag{45}
\]

### Proof

Use the monic integral Chebyshev basis
\[
1,C_1,\ldots,C_{N-1}.
\]

Its Gram matrix under \(Q_\delta\) is
\[
B_{kl}=\operatorname{Tr}
\bigl(\delta C_k(R)C_l(R)\bigr).
\]

All interior evaluations satisfy
\[
|C_k(\rho_i)|\leq2.
\]

The only exceptional embedding satisfies
\[
|C_k(R)|\leq2\lambda^{N-1}.
\]

Scale just the exterior coordinate by \(\lambda^{-(N-1)}\).

The resulting Gram matrix has diagonal entries at most \(4t\).

Hadamard's inequality and the fact that only one coordinate has been scaled give
\[
\det B\leq (4t)^N\lambda^{2(N-1)}.
\]

The congruence lattice has index \(I\), so its Gram determinant is \(I^2\det B\).

Hermite's theorem supplies a nonzero \(a\in\Lambda_{N,m}(h)\) with
\[
Q_\delta(a)
\leq
4\mathfrak h_Nt\lambda^2I^{2/N}.
\]

Dividing by \(m\) proves the assertion. \(\square\)

The important feature is the exponent of \(\lambda\). A naive application of the supremum bound would have produced \(\lambda^{2N}\). The unique exterior embedding reduces that cost to \(\lambda^2\).

### Prime modulus

For a prime \(p\), define
\[
r_p=d-\deg\gcd(\bar f,\bar h)
\]
over \(\mathbb F_p\).

Multiplication by \(\bar h\) on \(\mathbb F_p[x]/(\bar f)\) has rank \(r_p\). Thus
\[
I\leq p^{r_p}.
\]

Consequently
\[
\boxed{
j(f)\leq
4\mathfrak h_N\lambda^2t\,
p^{-1+2r_p/N}.
}
\tag{46}
\]

If the right-hand side is less than \(t\), we have a strict descent.

This is already stronger than requiring a special small-supremum auxiliary polynomial \(H_p\). The polynomial is obtained by a short-vector argument in a congruence lattice.

---

# 4. A stronger result using the empty box

Combining the modular argument with Theorem 1 substantially strengthens the necessary condition on a global minimizing interlacer.

Instead of looking for an \(a\) satisfying
\[
Q_\gamma(a)<mj,
\]
we can seek
\[
|a(\rho_i)|<m
\]
at every embedding.

Indeed,
\[
\beta=\frac{\gamma a(R)}m
\]
would then be a nonzero codifferent element strictly inside the forbidden box.

We need a volume estimate for the corresponding polynomial body.

## Lemma — A large body of uniformly small polynomials

In the coefficient space of
\[
a(x)=a_0+\sum_{k=1}^{N-1}a_k C_k(x),
\]
let
\[
\mathcal B_N=
\left\{a:
\sup_{[-2,2]}|a(x)|\leq1,\quad
|a(R)|\leq1
\right\}.
\]

Then
\[
\boxed{
\operatorname{vol}(\mathcal B_N)^{1/N}
\gg\frac1{\lambda\sqrt N}.
}
\tag{47}
\]

The implied constant is absolute.

### Proof

Take the \(N\) Chebyshev nodes
\[
x_k=2\cos\frac{(2k-1)\pi}{2N}.
\]

The matrix taking coefficients in the monic Chebyshev basis to values at these nodes has determinant at most
\[
(2\sqrt N)^N
\]
by Hadamard.

Therefore the body of polynomials bounded by one at these nodes has volume at least
\[
N^{-N/2}.
\]

Apply the Fejér multiplier
\[
a_k\longmapsto(1-k/N)a_k.
\]

The resulting polynomial is uniformly bounded by one on the entire interval, by positivity of the discrete Fejér averaging kernel.

The determinant of this multiplier is
\[
\prod_{k=1}^{N-1}(1-k/N)
=\frac{(N-1)!}{N^{N-1}}
\geq e^{-N}.
\]

Finally, the exterior evaluation on the resulting body is bounded by \(\lambda^{N-1}\), by the Chebyshev extremal inequality.

Cutting the centrally symmetric convex body by the additional slab
\[
|a(R)|\leq1
\]
retains at least a fraction \(\lambda^{-(N-1)}\) of its volume, by monotonicity of the central parallel sections.

Combining the estimates proves (47). \(\square\)

## Theorem 3 — Modular rank obstruction for a global minimizer

Choose the extremal minimum-trace element
\[
\gamma=\frac{g(R)}{f'(R)}
\]
as in Theorem 1.

Then for every modulus \(m\) and every \(N\leq d\),
\[
\boxed{
m\ll\lambda\sqrt N\,I^{1/N},
}
\tag{48}
\]
where \(I\) is the index of \(\Lambda_{N,m}(g)\).

### Proof

If
\[
m^N\operatorname{vol}(\mathcal B_N)>2^NI,
\]
Minkowski's theorem gives a nonzero member \(a\) of the congruence lattice satisfying
\[
|a(\rho_i)|<m
\]
at all embeddings.

The element
\[
\frac{\gamma a(R)}m
\]
then contradicts the empty-box theorem.

Substitution of (47) gives the result. \(\square\)

For prime \(p\), this becomes
\[
\boxed{
p\ll\lambda\sqrt N\,p^{r_p/N}.
}
\tag{49}
\]

Taking
\[
N=\lceil2r_p\log p\rceil
\]
whenever this is at most \(d\), we obtain
\[
\boxed{
p^2\ll\lambda^2r_p\log p.
}
\tag{50}
\]

Equivalently, for bounded Salem numbers,
\[
\boxed{
r_p\gg
\frac{\min(p^2,d)}{\log p}.
}
\tag{51}
\]

Here \(r_p=0\) is excluded automatically by primitivity of the minimizing numerator.

This improves the quadratic-form argument's dependence on \(p\) from essentially linear to essentially quadratic.

It is a new restriction on the reductions modulo primes of a globally minimizing interlacer.

---

# 5. A particularly simple exact consequence

Consider a prime \(p\) for which
\[
r_p=1.
\]

Then the monic quotient
\[
\frac{\bar f}{\gcd(\bar f,\bar g)}
\]
has degree one.

Therefore there exists an integer \(a\), chosen with
\[
|a|\leq(p-1)/2
\]
for odd \(p\), such that
\[
(x-a)g\equiv0\pmod{p,f}.
\]

For \(R<3\) and \(p\geq5\),
\[
|\rho_i-a|
\leq R+\frac{p-1}{2}<p.
\]

Thus
\[
\beta=\frac{(R-a)\gamma}{p}
\]
is strictly inside the forbidden box.

This proves the exact statement
\[
\boxed{
R<3,\quad p\geq5
\quad\Longrightarrow\quad
\deg\gcd(\bar f,\bar g)\ne d-1.
}
\]

The argument uses the global minimizing property, integrality, and the bounded Salem spectrum simultaneously.

---

# 6. The Lorentzian approach gives another structural theorem

The signature agent obtained a geometric interpretation which may also be useful.

Extend from
\[
\mathcal O=\mathbb Z[R]
\]
to
\[
\mathbb Z[\lambda]=\mathcal O+\lambda\mathcal O,
\]
with involution
\[
\lambda^*=\lambda^{-1}.
\]

Define
\[
q_\gamma(x)=\operatorname{Tr}_{\mathbb Q(R)/\mathbb Q}
(\gamma xx^*).
\]

For \(x=a+\lambda b\),
\[
q_\gamma(x)
=\operatorname{Tr}\bigl(\gamma(a^2+Rab+b^2)\bigr).
\]

This is an integral quadratic form of signature
\[
(2d-1,1).
\]

Multiplication by \(\lambda\) is an isometry.

Write
\[
s=\sigma_R(\gamma),
\]
and define its positive definite majorants along the invariant axis by
\[
Q_t(x)=
\sum_{i<d}\gamma_i|x(z_i)|^2
+
\frac{s}{2}
\left(
e^{2t}x(\lambda)^2+
e^{-2t}x(\lambda^{-1})^2
\right).
\]

They satisfy
\[
Q_t(\lambda x)=Q_{t+L}(x).
\]

**Theorem 4.** For \(L<1\), putting \(N=\lfloor1/L\rfloor\), one has
\[
\boxed{
\min_{x\ne0}Q_t(x)
\geq\frac{j}{2(1+1/N)}
\qquad\text{for every }t.
}
\tag{52}
\]

### Proof sketch

Put
\[
E=\sum_{i<d}\gamma_i|x(z_i)|^2,
\qquad
A=s|x(\lambda)x(\lambda^{-1})|.
\]

We always have \(Q_t(x)\geq E+A\).

If the exterior product is positive, then \(\gamma xx^*\) is totally positive in the codifferent, and
\[
E+A\geq j.
\]

If it is negative, multiply \(x\) by \(1-\lambda^k\). The exterior product changes sign.

Global minimality supplies
\[
j\leq
\sum_{i<d}\gamma_i|x(z_i)|^2
(2-2\cos k\theta_i)
+
2A(\cosh(kL)-1).
\]

Average over \(1\leq k\leq N\) using triangular Fejér weights. The interior factor is at most \(2(1+1/N)\) on average, while
\[
2(\cosh(kL)-1)\leq2(\cosh1-1)<2.
\]

This proves (52).

The limitation is that its associated determinant bound remains degree-dependent. It does not currently improve the modular result.

---

# 7. The actual remaining obstacle

We now have several precise necessary conditions on a minimizing numerator \(g\).

| Property | Bound |
|---|---|
| Positive trace | \(\operatorname{Tr}\gamma=j\) |
| Integral quadratic-form minimum | \(\min Q_\gamma=j\) |
| Codifferent box | No nonzero interior lattice point |
| Resultant | \(\lvert\operatorname{Res}(f,g)\rvert\leq\sqrt{\lvert\operatorname{disc}f\rvert}\) |
| Modular rank | \(r_p\gg\min(p^2,d)/\log p\) for bounded \(\lambda\) |
| Lorentzian majorants | \(\min Q_t\gtrsim j/2\) |

The modular rank bound cannot by itself force \(j\) to be small.

For instance, if
\[
|\operatorname{Res}(f,g)|=1,
\]
then \(r_p=d\) for every prime. All the modular obstructions are automatically satisfied.

That is a real remaining case. It suggests that the next attack should distinguish minimizing elements by their resultant.

### Case I — Large, highly non-squarefree resultant

The congruence lattice can potentially produce a smaller positive codifferent element. Prime powers, interactions between different primes, and fractional multipliers should be investigated here.

### Case II — Small or squarefree resultant

The quadratic lattice is close to unimodular in determinant, but we have the additional cyclic self-adjoint operator with almost all its spectrum in \([-2,2]\).

This is where one might exploit theta-series identities with harmonic coefficients depending on the operator. Ordinary theta-series estimates only see the rank and determinant. Weighted theta series could also see
\[
Q_\gamma(a),\quad
Q_\gamma(Ra),\quad
Q_\gamma((R^2-2)a),
\]
and the unique exterior embedding.

I consider this second direction worth investigating before spending more time refining modular estimates.

**The unrestricted gap remains unproved.** The substantive gain here is the global empty-box theorem and its modular consequence (50), which survive the elementary counterexample to the original minimum-vector strategy. We now have a genuine arithmetic descent criterion, but no theorem yet forcing its hypotheses for a hypothetical sequence approaching \(1\).

The cloud workspace remains inaccessible. These derivations have not been committed to the repository.

---

## 462 · User

Continue with the multi-agent approach. Let us try the weighted theta series in the small or squarefree resultant case and see whether we can bound the minimum trace independently of the degree.

---

## 463 · Assistant

I’ll split the work across weighted theta identities, the squarefree determinant case, and the extra constraints from the Salem operator. I’ll check which estimates actually give an upper bound on the minimum trace.

---

## 464 · Assistant

The usual weighted theta identity at the self-dual point gives exactly the scalar bound. A different calculation uses the Salem operator to make just one Gaussian coordinate vary. It gives an exponential estimate in \(1/\log\lambda\), and I’ll check whether we can remove all degree dependence from its normalization.

---

## 465 · Assistant

The exponential estimate survives a check of the Gaussian normalization. I also found a way to use the original dual lattice for arbitrary determinant. The remaining issue is cancellation in the signed theta sum. An explicit example shows why the spectrum and unimodularity alone can’t control it.

---

## 466 · Assistant

The multi-agent attack produced a substantially stronger weighted theta-series result than the ordinary modular-form argument. We can exploit the single exterior embedding to obtain **exponential suppression in \(1/\log\lambda\), with an absolute constant independent of the degree**.

There is also a new restriction on the dual lattice when the resultant is squarefree.

We have not obtained the desired degree-independent upper bound on the minimum trace. The remaining obstruction is a cancellation problem in the weighted theta series, and we can now formulate it quite precisely.

# 1. Setup

Let
\[
L=\log\lambda,\qquad R=\lambda+\lambda^{-1},
\]
and let
\[
\gamma=\frac{g(R)}{f'(R)}
\]
be a totally positive element of minimum trace
\[
j=\operatorname{Tr}\gamma.
\]

Consider the lattice
\[
\Lambda=\left(\mathbb Z[R],\,B_\gamma\right),
\qquad
B_\gamma(a,b)=\operatorname{Tr}(\gamma ab).
\]

Its basic invariants are
\[
\min\Lambda=j,\qquad
\det\Lambda=|\operatorname{Res}(f,g)|=:M.
\]

Multiplication by \(R\) gives an integral self-adjoint operator \(T\), with eigenvalues
\[
2\cos\theta_1,\ldots,2\cos\theta_{d-1},2\cosh L.
\]

We use orthonormal coordinates in this eigenbasis.

The distinction that matters here is that \(T\) has exactly one hyperbolic direction. All the other directions are elliptic.

---

# 2. Why the standard weighted theta argument fails

First suppose \(M=1\).

Write
\[
\Theta(Y)=\sum_{x\in\Lambda}
e^{-\pi\langle x,Yx\rangle}
\]
for a positive definite real symmetric matrix \(Y\).

Poisson summation gives
\[
\Theta(Y)=\det(Y)^{-1/2}\Theta(Y^{-1}).
\]

Differentiating at \(Y=I\) in an arbitrary symmetric direction \(A\) gives the exact identity
\[
\boxed{
\sum_{x\in\Lambda}
\langle x,Ax\rangle e^{-\pi Q_\gamma(x)}
=
\frac{\operatorname{Tr}A}{4\pi}\Theta(I).
}
\tag{53}
\]

In particular, the harmonic quadratic weighted theta series vanish at the self-dual point.

Taking \(A\) to be multiplication by arbitrary elements of \(\mathbb Q(R)\) yields the field-valued identity
\[
\sum_{a\in\mathbb Z[R]}
\gamma a^2 e^{-\pi Q_\gamma(a)}
=
\frac{\Theta(I)}{4\pi}\cdot1.
\]

This initially looks promising.

However, if \(u\in\mathbb Z[R]\) is totally positive, global minimality gives
\[
\operatorname{Tr}(\gamma a^2u)\geq j
\qquad(a\ne0).
\]

Consequently,
\[
j\leq
\frac{\Theta(I)}{4\pi(\Theta(I)-1)}
\operatorname{Tr}u.
\]

But
\[
\operatorname{Tr}u\geq d
\]
by AM–GM.

Thus the best estimate in this entire family is obtained by taking \(u=1\).

**All these quadratic weighted tests at the usual self-dual point reduce to the ordinary scalar theta bound.**

We need to move the theta parameter itself in a way that incorporates the Salem operator.

That leads to the main result.

---

# 3. A theta transformation adapted to the Salem signature

Consider the symplectic transformation
\[
\mathcal M=
\begin{pmatrix}
T&-I\\
I&0
\end{pmatrix}.
\]

Its action on the Siegel upper half-space is
\[
Z\longmapsto T-Z^{-1}.
\]

For each interior eigenvalue
\[
\rho_i=2\cos\theta_i,
\]
the corresponding transformation
\[
z\longmapsto\rho_i-\frac1z
\]
has the fixed point
\[
z_i=e^{i\theta_i}.
\]

For the exterior eigenvalue \(R\), the two real fixed points are
\[
\lambda,\qquad\lambda^{-1}.
\]

Define
\[
z(t)=
\frac{\lambda^{-1}+i\lambda e^{2t}}
{1+ie^{2t}},
\]
and
\[
Z(t)=\operatorname{diag}
\bigl(e^{i\theta_1},\ldots,e^{i\theta_{d-1}},z(t)\bigr).
\]

A direct calculation gives
\[
\boxed{
Z(t+L)=T-Z(t)^{-1}.
}
\tag{54}
\]

This is where the Salem condition makes a real difference.

The entire \(d\)-dimensional theta transformation now takes place along a curve on which only **one coordinate varies**, with translation length \(L\).

Furthermore,
\[
z(0)=\cosh L+i\sinh L.
\]

When \(L\) is small, this distinguished Gaussian direction becomes very broad.

---

# 4. The exponential suppression theorem

For clarity, I first state the unimodular version.

Choose a characteristic \(c\in\Lambda/2\Lambda\) satisfying
\[
\langle x,Tc\rangle
\equiv\langle x,Tx\rangle\pmod2
\qquad(x\in\Lambda).
\]

Such a characteristic exists because the quadratic expression on the right becomes linear modulo two and annihilates the kernel of \(T\) modulo two.

Define the theta function
\[
\vartheta_c(Z)=
\sum_{x\in\Lambda+c/2}
e^{\pi i\langle x,Zx\rangle+\pi i\langle x,c\rangle}.
\]

The translation formula and Poisson summation, applied to (54), give a normalized quasiperiodic function
\[
G(t)=
\frac{e^{t/2}}{\sqrt{1+ie^{2t}}}
\vartheta_c(Z(t))
\]
satisfying
\[
\boxed{
G(t+L)=e^{i\phi}G(t),
}
\tag{55}
\]
where
\[
\phi=
\frac12\sum_{i<d}\theta_i
+
\frac{\pi}{4}
\left(
\langle c,Tc\rangle
-2\langle c,c\rangle-d
\right)
\pmod{2\pi}.
\]

The function is holomorphic throughout
\[
|\operatorname{Im}t|<\frac{\pi}{4}.
\]

The width of this strip is independent of \(d\), \(j\), and \(\lambda\).

That uniformity is essential.

## A general analytic lemma

Suppose \(G\) is holomorphic on \(|\operatorname{Im}t|<b_0\) and satisfies (55).

For \(0<b<b_0\), Fourier expansion of the periodic function
\[
e^{-i\phi t/L}G(t)
\]
and contour shifting give
\[
\boxed{
\sup_{t\in\mathbb R}|G(t)|
\leq
\frac{2e^{-b\,\operatorname{dist}(\phi,2\pi\mathbb Z)/L}}
{1-e^{-2\pi b/L}}
\sup_{\substack{0\leq\operatorname{Re}t\leq L\\
|\operatorname{Im}t|\leq b}}|G(t)|.
}
\tag{56}
\]

If the phase is separated from zero, the real-axis value is exponentially small.

There are two complications.

- The phase \(\phi\) could be very close to zero.
- For an odd characteristic, the ordinary theta constant vanishes identically.

The weighted theta series solve both problems.

---

# 5. Removing the phase obstruction using harmonic weights

Let \(x_i\) denote an interior spectral coordinate.

Consider the weighted series with weights
\[
x_i,\qquad x_ix_k\quad(i\ne k),
\]
and
\[
H_i(x)=x_i^2-\frac1{4\pi\sin\theta_i}.
\]

These last polynomials are centered with respect to the corresponding Gaussian.

The Gaussian Fourier transform gives the following phase shifts.

| Weight | New quasiperiodicity phase |
|---|---|
| \(1\) | \(\phi\) |
| \(x_i\) | \(\phi+\theta_i\) |
| \(x_ix_k\) | \(\phi+\theta_i+\theta_k\) |
| \(H_i(x)\) | \(\phi+2\theta_i\) |

For example, the centered quadratic transforms exactly because
\[
\frac{1-e^{2i\theta_i}}{4\pi\sin\theta_i}
=
\frac{e^{i\theta_i}}{2\pi i}.
\]

Thus the constant correction cancels the extra term produced by the second Gaussian derivative.

For a hypothetical sequence of Salem numbers tending to one, Bilu equidistribution ensures that eventually there are interior angles in every fixed nonempty angular interval.

Consequently, we can always choose a weight of degree at most two with
\[
\operatorname{dist}(\phi_{\rm weighted},2\pi\mathbb Z)
\geq\frac{\pi}{4}.
\]

For an odd characteristic we use a linear weight. For an even characteristic we use an ordinary or a quadratic weight.

There is also a nonvanishing argument. The exterior coordinate is an injective real embedding of the number field. Two lattice points have the same squared exterior coordinate only when they are negatives of one another.

Hence the weighted theta function, viewed as a Fourier–Laplace transform in the exterior coordinate, cannot vanish identically when the parity is chosen correctly. The coefficients of the opposite points add, and Fourier uniqueness applies.

Taking \(b=\pi/8\) in (56) gives the exponential factor
\[
\boxed{
\exp\left(-\frac{\pi^2}{32L}\right).
}
\]

This is much stronger in its dependence on \(L\) than the logarithmic estimates we previously obtained from the inverse-different argument.

There is still a normalization to control.

---

# 6. The normalization is independent of the degree

Write
\[
Y(t)=\operatorname{Im}Z(t)
\]
and define the unsigned Gaussian sum
\[
\mathcal E(t)=
\sum_{x\in\Lambda}e^{-\pi\langle x,Y(t)x\rangle}.
\]

For \(|v|\leq\pi/8\), a direct calculation gives
\[
\operatorname{Im}z(t+iv)
\geq c_0\operatorname{Im}z(t)
\]
with
\[
c_0=\frac{\cos(\pi/4)}{1+\sin(\pi/4)}
=\sqrt2-1.
\]

All the interior Gaussian parameters remain unchanged.

For positive definite matrices \(0<Y'\leq Y\), Poisson summation and monotonicity on the dual lattice give
\[
\Theta_\Lambda(Y')
\leq
\sqrt{\frac{\det Y}{\det Y'}}
\Theta_\Lambda(Y).
\]

In our application, passing to the complex strip decreases only the exterior Gaussian parameter by an absolute factor.

A linear or quadratic weight in a central spectral direction can likewise be absorbed by decreasing the Gaussian coefficient in that direction by a fixed factor.

At most three directions have to be changed.

The determinant ratio is therefore bounded independently of \(d\).

The shifted Gaussian sum is also bounded by the unshifted one, by Poisson summation.

We obtain the following result.

## Theorem 5 — Salem-adapted weighted theta suppression

Along any hypothetical sequence \(\lambda\to1\), in the unimodular case there exists a nonidentically-zero theta series \(\mathcal W\), weighted by a polynomial of degree at most two in the interior spectral coordinates, such that
\[
\boxed{
\frac{\displaystyle
\sup_{0\leq t\leq L}|\mathcal W(Z(t))|}
{\displaystyle
\sup_{0\leq t\leq L}\mathcal E(t)}
\leq
C\exp\left(-\frac{\pi^2}{32L}\right).
}
\tag{57}
\]

Here \(C\) is an absolute constant.

In the even-characteristic case there is a stronger dichotomy.

- Either the ordinary theta constant satisfies the exponential estimate;
- or the centered quadratic covariance matrix on the central spectral subspace satisfies it in operator norm.

The latter follows by writing the covariance matrix \(K(t)\) in the form
\[
K(t+L)=e^{iD}K(t)e^{iD}
\]
with the spectrum of \(D\) contained in \([\pi/8,7\pi/8]\), and shifting the Fourier contours of the periodic matrix
\[
e^{-iDt/L}K(t)e^{-iDt/L}.
\]

The operator-norm estimate remains independent of the dimension because testing a quadratic form in a single unit direction changes the Gaussian only in rank one.

### Numerical scale

The exponential factor in (57), before the absolute prefactor, is approximately:

| \(\lambda\) | \(e^{-\pi^2/(32\log\lambda)}\) |
|---:|---:|
| 1.17628 | \(1.49\times10^{-1}\) |
| 1.10 | \(3.93\times10^{-2}\) |
| 1.05 | \(1.80\times10^{-3}\) |
| 1.02 | \(1.72\times10^{-7}\) |
| 1.01 | \(3.46\times10^{-14}\) |
| 1.001 | approximately \(10^{-134}\) |

Thus the hypothetical regime near \(1\) would require exceptionally strong cancellation.

---

# 7. The squarefree resultant case

The second agent obtained a separate arithmetic theorem from the discriminant group.

Suppose
\[
M=|\operatorname{Res}(f,g)|
\]
is squarefree.

The dual lattice is
\[
\Lambda^\#=g(R)^{-1}\mathcal O,
\]
and
\[
\Lambda^\#/\Lambda\simeq\mathcal O/g(R)\mathcal O.
\]

This finite abelian group has squarefree order \(M\), so it is cyclic.

Multiplication by \(R\) therefore acts on it as multiplication by a scalar \(c\bmod M\).

## Theorem 6 — Integral sums on the dual lattice

For any finite collection
\[
x_1,\ldots,x_k\in\Lambda^\#
\]
such that
\[
0<\sum_{\ell=1}^k Q_\gamma(x_\ell)\in\mathbb Z,
\]
we have
\[
\boxed{
\sum_{\ell=1}^k Q_\gamma(x_\ell)\geq j.
}
\tag{58}
\]

### Proof

For every \(P\in\mathbb Z[x]\),
\[
P(T)x_\ell\equiv P(c)x_\ell\pmod\Lambda.
\]

Since \(x_\ell\in\Lambda^\#\),
\[
B_\gamma(x_\ell,P(T)x_\ell)
\equiv P(c)Q_\gamma(x_\ell)\pmod{\mathbb Z}.
\]

Summing gives
\[
\operatorname{Tr}\left(
\gamma\sum_\ell x_\ell^2 P(R)
\right)\in\mathbb Z.
\]

Hence
\[
\gamma\sum_\ell x_\ell^2\in\mathcal O^\vee.
\]

It is totally positive, so global minimality proves (58). \(\square\)

This is stronger than an ordinary shortest-vector condition on \(\Lambda\).

For example, every isotropic gluing of arbitrarily many copies of \(\Lambda\) preserves the minimum \(j\).

In theta-series language, every product of dual-coset theta series has vanishing coefficients at positive **integral quadratic-form exponents** below \(j\).

---

# 8. The dual minimum is bounded below independently of the squarefree resultant

There is another consequence that uses the Salem spectrum directly.

For each prime \(p\mid M\), choose \(\eta_p\in\mathbb F_{p^2}^\times\) satisfying
\[
\eta_p+\eta_p^{-1}=c\pmod p.
\]

Its order divides \(p-1\) or \(p+1\).

Taking a common multiple of these orders, we obtain an \(n\) satisfying
\[
n\leq\prod_{p\mid M}(p+1)
\]
and
\[
C_n(T)\equiv2I
\quad\text{on }\Lambda^\#/\Lambda.
\]

Thus the operators
\[
2-C_{an}(T)
\]
annihilate the discriminant group for every positive integer \(a\).

Take the product of two such operators. It is totally positive on the trace field, because the two negative exterior factors cancel.

For every nonzero \(x\in\Lambda^\#\), global minimality implies
\[
j\leq
\operatorname{Tr}\left(
\gamma x^2
(2-C_{an}(R))(2-C_{bn}(R))
\right).
\]

Averaging independently over \(a,b\) with Fejér weights, as in our earlier argument, gives the following.

**Theorem 7.** If
\[
N=\left\lfloor\frac1{nL}\right\rfloor\geq1,
\]
then
\[
\boxed{
\min(\Lambda^\#)
\geq
\frac{j}{4(1+1/N)^2}.
}
\tag{59}
\]

In particular, for fixed squarefree determinant and \(\lambda\to1\),
\[
\min(\Lambda^\#)\geq(1/4-o(1))j.
\]

Both the primal and dual lattices would therefore have large minimum if \(j\) were unbounded.

This still allows the known linear-in-degree bounds from geometry of numbers, but it gives simultaneous restrictions on all discriminant cosets.

---

# 9. What prevents the exponential estimate from proving the gap?

This is the most important question.

To use (57) to obtain the gap, we would need a lower bound for the weighted theta series relative to its unsigned Gaussian envelope.

For example, if one could show that the relevant normalized quantity is bounded below by
\[
e^{-o(1/L)},
\]
then (57) would give a contradiction.

Unfortunately, nonvanishing by itself is insufficient.

The spectral agent found an instructive obstruction.

Consider the integral unimodular lattice \(\mathbb Z^2\) with operator
\[
T_0=
\begin{pmatrix}
0&1\\
1&0
\end{pmatrix}.
\]

The corresponding fixed Gaussian matrix is
\[
Z_0=\frac12T_0+i\frac{\sqrt3}{2}I.
\]

Its theta sum has phase
\[
(-1)^{xy}.
\]

The ratio of its signed to unsigned theta sums equals
\[
r=
1-2
\left(
\frac{\sum_{n\text{ odd}}e^{-\pi\sqrt3 n^2/2}}
{\sum_{n\in\mathbb Z}e^{-\pi\sqrt3 n^2/2}}
\right)^2,
\]
where \(0<r<1\).

Appending \(k\) orthogonal copies of this block to a Salem realization multiplies the normalized theta series, for weights supported in the original Salem directions, by \(r^k\).

The exterior eigenvalue stays unchanged. Unimodularity is preserved. No additional eigenvalue leaves \([-2,2]\).

Nevertheless, the ratio can become arbitrarily small.

These enlarged examples lose irreducibility and cyclicity. They demonstrate exactly why those arithmetic hypotheses must enter a lower-bound argument.

---

# 10. My assessment

We have obtained three genuinely different types of information.

| Result | Strength | Remaining issue |
|---|---|---|
| Ordinary harmonic theta identities | Exact field-valued formulas | Collapse to scalar bounds |
| Salem-adapted theta transformation | \(e^{-c/L}\) suppression, dimension-independent constants | No matching lower bound |
| Squarefree discriminant gluing | All integral dual sums below \(j\) excluded | Fractional Fourier exponents remain |
| Dual minimum | \(\min\Lambda^\#\geq(1/4-o(1))j\) | Allows growth with degree |

Of these, **I would pursue the Salem-adapted theta transformation further**. It uses the unique exterior conjugate in a way that ordinary lattice estimates do not.

The next natural attack is to combine two facts that the direct-sum counterexample destroys:

1. The lattice is cyclic under an irreducible self-adjoint operator.
2. The exterior projection is a single injective algebraic embedding.

More concretely, the weighted theta function is a Fourier–Laplace transform of an atomic measure supported at
\[
\left\{\sigma_R(\gamma)\sigma_R(a)^2:a\in\mathcal O\right\}.
\]

These frequencies satisfy algebraic norm and discriminant constraints. The question is whether those constraints prevent exponential cancellation throughout the entire interval \(0\leq t\leq L\).

That is now a precise analytic-arithmetic problem. I do not have the required lower bound yet, and the degree-independent bound on \(j\) remains open.

The cloud workspace is still unavailable, so I have not been able to save the proofs to the repository or verify the new theta transformation numerically.

---

## 467 · User

Continue with the multi-agent approach. Let us try to exploit irreducibility and cyclicity to obtain the missing lower bound for the Salem-adapted weighted theta series and close the unrestricted gap.

---

## 468 · Assistant

I’ll split the work between a lower-bound proof, an audit of the theta transformation, and a search for cancellation examples that preserve irreducibility and cyclicity. The last test should tell us whether those two hypotheses are strong enough.

---

## 469 · Assistant

I found a counterexample to the broad lower bound that keeps irreducibility, cyclicity, determinant one, and global minimum trace. It comes from the same family as Lehmer’s number. Its Salem numbers approach the plastic number, so it leaves open a bound specific to \(\lambda\to1\). I’ll check how strong a cancellation estimate the example supports.

---

## 470 · Assistant

We have a decisive result against the proposed lower-bound mechanism. **Irreducibility, cyclicity, unimodularity and global minimum trace are still insufficient to prevent exponential theta cancellation.**

The counterexample is considerably more relevant than the earlier direct-sum construction. It comes from an infinite family containing Lehmer's number itself, with Salem numbers below the plastic number.

There is also a second, independent obstruction to extracting the desired lower bound by isolating algebraic frequencies.

Neither result disproves the Salem gap. They tell us quite precisely why our proposed proof does not work.

# 1. An irreducible, cyclic counterexample

Consider the integral symmetric tridiagonal matrix
\[
T_d=
\begin{pmatrix}
-1&1\\
1&1&1\\
&1&0&1\\
&&1&0&\ddots\\
&&&\ddots&\ddots&1\\
&&&&1&-1
\end{pmatrix}.
\]

All off-diagonal entries along the path are \(1\), and the diagonal is
\[
(-1,1,0,\ldots,0,-1).
\]

Let \(f_d(x)=\det(xI-T_d)\).

## Theorem 1

There are infinitely many arbitrarily large degrees \(d\) for which:

1. \(f_d\) is irreducible.
2. Exactly one eigenvalue \(R_d\) exceeds \(2\), and all other eigenvalues belong to \((-2,2)\).
3. The corresponding Salem number satisfies
   \[
   1<\lambda_d<\theta_0=1.324717957244746\ldots.
   \]
4. The trace lattice is unimodular and cyclic, with globally minimum positive codifferent trace \(j=1\).
5. Nevertheless, the normalized Salem-adapted theta function and its central linear and quadratic weighted versions satisfy
   \[
   \boxed{
   \frac{\sup_{0\leq t\leq L_d}
   |\mathcal W_d(Z_d(t))|}
   {\sup_{0\leq t\leq L_d}\mathcal E_d(t)}
   \leq Ce^{-cd}
   }
   \tag{60}
   \]
   for absolute positive constants \(c,C\), for the normalized weights described below.

In particular, the ratio tends to zero exponentially in the degree despite all four arithmetic properties.

## 2. Identifying the Salem family

The continuant recurrence gives
\[
D_1=x+1,\qquad D_2=x^2-2,
\]
followed by
\[
D_k=xD_{k-1}-D_{k-2}
\]
up to the last vertex, where
\[
f_d=(x+1)D_{d-1}-D_{d-2}.
\]

Putting
\[
A(z)=z^3-z-1,
\]
one obtains
\[
\boxed{
z^d f_d(z+z^{-1})
=
\frac{z^{2d-2}A(z)-A^*(z)}{z-1}.
}
\tag{61}
\]

At \(d=5\), this gives precisely
\[
f_5(x)=x^5+x^4-5x^3-5x^2+4x+3,
\]
the trace polynomial of Lehmer's number.

Furthermore,
\[
f_d(2)=9-2d,\qquad f_d(-2)=(-1)^d.
\]

For \(d\geq5\), the rank-one perturbation at the second vertex shows that there can be at most one eigenvalue above \(2\). The value at \(2\) shows that there is exactly one.

The leading principal minors at \(-2\) show that every eigenvalue is strictly greater than \(-2\).

Since \(A(\theta_0)=0\), equation (61) also gives
\[
\lambda_d<\theta_0,\qquad
\lambda_d\longrightarrow\theta_0.
\]

### Irreducibility in infinitely many degrees

Our previous Mann-theorem argument bounds the orders of the possible cyclotomic roots by \(180\) for this seed.

Choose
\[
d\equiv5\pmod{\operatorname{lcm}(1,2,\ldots,180)}.
\]

Then every root of unity of order at most \(180\) satisfies
\[
\zeta^{2d-2}=\zeta^8.
\]

Consequently the possible cyclotomic roots are the same as for the Lehmer polynomial, apart from the removed root \(1\).

There are none.

The remaining polynomial is irreducible by Kronecker's theorem, since it has only one exterior reciprocal pair.

This gives an infinite sequence of irreducible Salem polynomials.

### Cyclicity and global minimality

Take the last coordinate vector \(e_d\).

Because \(T_d\) is tridiagonal with unit off-diagonal entries,
\[
e_d,T_de_d,\ldots,T_d^{d-1}e_d
\]
form an integral basis of \(\mathbb Z^d\).

Thus the lattice is cyclic over \(\mathbb Z[R_d]\).

Under the corresponding trace-form realization, \(e_d\) represents \(1\), and
\[
\operatorname{Tr}\gamma=Q_\gamma(1)=1.
\]

Since every strictly positive codifferent trace is a positive integer, this is a global minimum.

We have therefore retained all the arithmetic hypotheses that the earlier direct-sum example lacked.

---

# 3. Why cancellation persists despite irreducibility

This is the key analytic observation.

At the midpoint \(t=0\) of the Salem geodesic, the real part of its theta parameter is exactly
\[
\operatorname{Re}Z(0)=\frac12T_d.
\]

Therefore the phase factor contains
\[
\exp\left(\frac{\pi i}{2}x^TT_dx\right).
\]

For integral coordinates, the off-diagonal contribution is
\[
\boxed{
(-1)^{\sum_{k=1}^{d-1}x_kx_{k+1}}.
}
\tag{62}
\]

The diagonal part contributes only individual-coordinate phase factors.

The same mixed parity obstruction persists when the theta function has a half-integral characteristic.

### Local cancellation lemma

Consider two integer variables with independent shifted Gaussian weights. Their combined oscillatory sum has the form
\[
\sum_{m,n\in\mathbb Z}
p_mq_n\,(-1)^{mn}e^{i\alpha_m+i\beta_n},
\]
where \(p_m,q_n\) are normalized Gaussian probabilities.

Provided the Gaussian precision is bounded above by an absolute constant, there exists an absolute \(\eta>0\) such that
\[
\boxed{
\left|
\sum_{m,n}p_mq_n(-1)^{mn}
e^{i\alpha_m+i\beta_n}
\right|\leq1-\eta.
}
\tag{63}
\]

This holds uniformly in the Gaussian centres and the individual phases.

Indeed, select two consecutive integers near each centre. Their four Gaussian probabilities are bounded below uniformly.

The phases on the resulting \(2\times2\) rectangle have multiplicative cross-ratio \(-1\). They cannot all point in the same direction. At least one contributes a definite loss in the triangle inequality.

### Apply the lemma to many edges

The path contains an induced matching of size at least
\[
\lfloor d/3\rfloor.
\]

For example, take the edges
\[
(1,2),\ (4,5),\ (7,8),\ldots.
\]

Conditioning on the remaining coordinates leaves independent pairs, each possessing the parity obstruction (63).

For a product Gaussian this gives a factor
\[
(1-\eta)^{\lfloor d/3\rfloor}
\leq Ce^{-cd}.
\]

The actual Gaussian is not a product Gaussian in the path basis. However, its precision matrix satisfies
\[
0<Y(0)\leq I.
\]

It can therefore be expressed as a positive mixture of translates of a product Gaussian, by Gaussian convolution.

The cancellation estimate holds uniformly for each translate, so it survives the mixture.

### Extending to the entire Salem geodesic

For \(0\leq t\leq L\),
\[
\operatorname{Re}Z(t)=\frac12T_d+\delta(t)ee^T,
\]
where \(e\) is the exterior unit eigenvector.

This additional rank-one phase can be extracted by Fourier transformation of a one-dimensional complex Gaussian. Its \(L^1\) cost is bounded independently of the degree, because
\[
\frac{|\delta(t)|}{\operatorname{Im}z(t)}
=|\sinh(2t)|
\]
is bounded throughout this family.

The Fourier transformation introduces individual-coordinate linear phases, already allowed in (63).

Finally, the linear and quadratic weights are obtained by differentiating a Jacobi parameter in a central spectral direction. The corresponding shifted Gaussian costs are bounded uniformly in \(d\).

This proves (60) for the ordinary theta function, unit-normalized linear weights in the central subspace, and the corresponding quadratic and centered covariance weights.

---

# 4. A more general obstruction for integral symmetric realizations

The preceding proof has a useful generalization beyond the particular path family.

Suppose \(T\) is an irreducible integral symmetric realization with bounded norm
\[
\|T\|<\sqrt5
\]
on the standard unimodular lattice.

Every row has squared length at most four.

For a connected realization of order greater than two, every nonzero off-diagonal entry must equal \(\pm1\), since an entry of absolute value two would isolate its two endpoints.

The underlying graph has bounded degree and at least \(d-1\) edges.

A greedy argument gives an induced matching of size at least
\[
c_0d
\]
for an absolute \(c_0>0\).

Each selected edge contributes exactly the same parity obstruction as in (62).

We therefore obtain the following conclusion.

**Theorem 2.** Throughout this class of standard integral symmetric realizations, the normalized low-degree weighted theta functions exhibit exponential-in-degree suppression:
\[
\boxed{
\frac{\sup|\mathcal W(Z(t))|}
{\sup\mathcal E(t)}
\leq Ce^{-cd}.
}
\tag{64}
\]

The constants depend only on a fixed bound for the exterior eigenvalue.

This is significant because the cancellation occurs in very structured, connected arithmetic lattices. It does not require independent direct-sum components or reducible characteristic polynomials.

---

# 5. A second obstruction — individual algebraic frequencies are too small

Another agent examined the proposal to exploit algebraic separation of the exterior frequencies.

Recall that at \(t=0\),
\[
Y(0)=\operatorname{diag}
(\sin\theta_1,\ldots,\sin\theta_{d-1},\sinh L).
\]

We have the exact determinant identity
\[
\begin{aligned}
\det Y(0)
&=\sinh L\prod_{i<d}\sin\theta_i\\
&=\frac{\sqrt{|f(2)f(-2)|}}{2^d}.
\end{aligned}
\]

Consequently, Poisson summation gives
\[
\boxed{
\mathcal E(0)
\geq
\frac{2^{d/2}}
{\sqrt M\,|f(2)f(-2)|^{1/4}},
}
\tag{65}
\]
where
\[
M=|\operatorname{Res}(f,g)|
\]
is the determinant of the trace lattice.

This lower bound on the unsigned envelope is already exponential.

For bounded Salem numbers of increasing degree, Bilu equidistribution and truncation of the logarithmic endpoint potentials imply
\[
\log|f(2)f(-2)|=o(d).
\]

The arcsine integral responsible for this is
\[
\int_{-2}^2\log(2-x)
\frac{dx}{\pi\sqrt{4-x^2}}=0,
\]
and similarly at \(-2\).

Thus whenever
\[
M=e^{o(d)},
\]
we have
\[
\boxed{\mathcal E(0)\geq2^{d/2-o(d)}.}
\tag{66}
\]

In particular, this holds in the unimodular and fixed-determinant cases.

Now consider the exterior-frequency expansion. Irreducibility ensures that
\[
\sigma_R(a)^2=\sigma_R(b)^2
\quad\Longrightarrow\quad
a=\pm b.
\]

Therefore each individual frequency has multiplicity at most two.

For the bounded central linear and quadratic weights, every single frequency contributes at most an absolute constant to the unnormalized theta sum.

Combining this with (66), its normalized contribution is at most
\[
\boxed{2^{-d/2+o(d)}.}
\]

Even a collection of \(e^{o(d)}\) frequencies has total normalized contribution at most
\[
2^{-d/2+o(d)}.
\]

This comparison is decisive because Voutier gives
\[
\frac1L=O\left(
\frac{\log^3 d}{(\log\log d)^3}
\right)=o(d).
\]

The lower bound we needed was roughly
\[
e^{-o(1/L)}.
\]

Hence individual-frequency isolation operates at a dramatically smaller scale.

**Even perfect algebraic separation and perfect phase alignment of subexponentially many atoms cannot establish the required lower bound through their contribution alone.**

One would have to prove a collective coherence statement involving exponentially many algebraic frequencies.

---

# 6. What remains of the exponential theta theorem?

Our previous upper bound was
\[
\frac{\sup|\mathcal W|}
{\sup\mathcal E}
\leq C\exp\left(-\frac{\pi^2}{32L}\right).
\tag{67}
\]

The new example shows that the left side can be exponentially small in \(d\) while the Salem number approaches the plastic number.

That does not contradict a lower bound specifically conditioned on \(\lambda\to1\).

Indeed, our counterfamily satisfies
\[
\lambda_d\longrightarrow1.324717957\ldots,
\]
rather than \(1\), and has \(j=1\).

But it disproves the possibility of obtaining the required lower bound from irreducibility, cyclicity, unimodularity and global minimality alone, uniformly throughout the bounded Salem regime.

There is another structural difficulty. Along a hypothetical sequence approaching one, our previous results imply
\[
j\gg\log(1/L)\longrightarrow\infty.
\]

Thus the interesting lattices would have growing minimum. The path example belongs to the opposite regime.

A successful rescue of the theta method would have to exploit this growing minimum in an essential way.

---

# 7. A revised direction — remove the unsigned envelope

I think the normalization is now the main issue.

Before we introduced the unsigned Gaussian envelope, the analytic continuation argument gave the intrinsic estimate
\[
\boxed{
\frac{
\sup_{t\in\mathbb R}|G(t)|
}{
\sup_{|\operatorname{Im}t|\leq b}|G(t)|
}
\ll
\exp\left(-\frac{b\,\delta}{L}\right),
}
\tag{68}
\]
where \(\delta\) is a nonresonant phase distance.

This ratio compares the same signed theta function on two different domains.

The counterexample in Sections 1–4 does not establish that this intrinsic ratio is exponentially small in the degree. Its parity cancellation can affect both numerator and denominator.

In particular, the direct-sum obstruction from the preceding round disappears completely under this normalization, because an elliptic block independent of \(t\) multiplies both terms by the same factor.

The new target would be to prove
\[
\log
\frac{\sup_{|\operatorname{Im}t|\leq b}|G(t)|}
{\sup_{t\in\mathbb R}|G(t)|}
=o(1/L).
\]

This is an analytic growth problem for a Salem-adapted theta function. It is still difficult, and quasiperiodicity alone already forces the opposite growth for a nonresonant phase. An independent arithmetic estimate would be essential.

I would give this formulation one further serious attempt, concentrating on whether the large lattice minimum controls the variation in the single exterior Gaussian coordinate.

---

# 8. Assessment

| Proposed ingredient | Outcome |
|---|---|
| Irreducibility | Insufficient for the uniform lower bound |
| Cyclicity | Insufficient |
| Unimodularity | Insufficient |
| Global minimum trace | Insufficient when used without its growth near \(1\) |
| Isolation of individual algebraic frequencies | Exponentially too weak |
| Salem-adapted theta transformation | Remains valid |
| Intrinsic signed-theta growth | Still open |
| Exploiting \(j\to\infty\) | Still open |

The most substantial finding is that the normalized cancellation mechanism persists **inside the irreducible arithmetic family containing Lehmer's number**.

We have therefore identified a concrete reason to abandon the unsigned-envelope lower bound as a general approach. Continuing to sharpen algebraic frequency separation would not address the obstruction.

The unrestricted Salem gap remains open. I would prioritize intrinsic signed-theta growth and the genuinely high-minimum regime in the next attack.

The cloud workspace remains inaccessible. These results were developed mathematically by the agents and have not yet been committed to the repository or independently tested by numerical theta summation.

---

## 471 · User

Continue with the multi-agent approach. Let us try to exploit the growing minimum j to control the intrinsic signed-theta growth and close the unrestricted Salem gap. I would highly stress that we should through good tokens after bad.

---

## 472 · Assistant

I’ll give the signed-theta approach a focused test. The key question is whether a growing minimum controls the ratio between the same signed sum on the real axis and in the complex strip. I’ll ask the agents to look for both a bound and a reason to stop pursuing it.

---

## 473 · Assistant

The growing minimum does carry over to the Gaussian on the Salem geodesic. I also found that averaging over half-characteristics removes cancellation exactly. I’m checking whether that average still controls the nonresonant theta components we need for the gap.

---

## 474 · Assistant

We obtained a genuine improvement in the theta-series approach. **There is a way to control intrinsic signed-theta growth independently of both the degree and the lattice minimum.** It uses all theta characteristics simultaneously and eliminates the cancellation problem through an exact identity.

Unfortunately, the same construction introduces a spectral obstruction. We can quantify it, and irreducibility actually helps explain why it occurs.

I would regard this as the deciding test for whether the theta approach is worth pursuing further.

# 1. The growing minimum survives the Salem deformation

Write
\[
L=\log\lambda,\qquad
\Lambda=(\mathbb Z[R],Q_\gamma),\qquad
\min\Lambda=j.
\]

As before, let \(T\) denote multiplication by \(R\), and consider
\[
Z(t)=\operatorname{diag}
\left(e^{i\theta_1},\ldots,e^{i\theta_{d-1}},
\frac{e^{-L}+ie^{L+2t}}{1+ie^{2t}}\right).
\]

Put \(Y(t)=\operatorname{Im}Z(t)\).

The first question was whether the growing minimum \(j\) remains useful after the deformation from the ordinary lattice metric to \(Y(t)\).

It does.

**Theorem 1.** For sufficiently small \(L\),
\[
\boxed{
\min_{0\ne x\in\Lambda}
\langle x,Y(t)x\rangle
\geq\frac{j}{16\cosh(2L)}
\qquad(0\leq t\leq L).
}
\tag{69}
\]

### Proof

The integral operator
\[
A=4I-T^2
\]
is injective because no conjugate of \(R\) equals \(\pm2\).

Consequently
\[
Q_\gamma(Ax)\geq j
\]
for every nonzero \(x\in\Lambda\).

In the orthonormal eigenbasis of \(T\),
\[
Q_\gamma(Ax)
=
16\sum_{i<d}\sin^4\theta_i\,x_i^2
+
16\sinh^4L\,x_d^2.
\]

On the other hand,
\[
\langle x,Y(t)x\rangle
=
\sum_{i<d}\sin\theta_i\,x_i^2
+
\frac{\sinh L}{\cosh(2t)}x_d^2.
\]

Since \(\sin^4\theta\leq\sin\theta\), comparison gives (69). \(\square\)

The analogous estimate holds throughout any fixed smaller complex strip
\[
|\operatorname{Im}t|\leq b<\pi/4
\]
with a constant depending only on \(b\).

Thus the geodesic lattices genuinely have growing minimum along a hypothetical sequence approaching one.

## 2. Why the minimum still cannot make the shortest shells dominate

We obtained a stronger obstruction than in the previous round.

Let
\[
N_Y(B)=
\#\{x\in\Lambda+c/2:
\langle x,Y(t)x\rangle\leq B\}.
\]

The same integral operator sends these points injectively into an ordinary integral lattice ball:
\[
x\longmapsto 2(4I-T^2)x.
\]

The resulting squared lengths are at most \(CB\), for an absolute \(C\).

Now use the following elementary polynomial argument. If an integral lattice has \(m\) points of squared norm at most \(D\), their pairwise squared distances belong to
\[
\{1,\ldots,\lfloor4D\rfloor\}.
\]

For each point \(y\), the polynomial
\[
P_y(v)=
\prod_{k=1}^{\lfloor4D\rfloor}
\left(1-\frac{\|v-y\|^2}{k}\right)
\]
equals one at \(y\) and zero at all the other points.

These polynomials are linearly independent. Comparing dimensions gives
\[
m\leq
\binom{d+2\lfloor4D\rfloor}{d}.
\]

Therefore
\[
\boxed{
B=o(d)\quad\Longrightarrow\quad
N_Y(B)=e^{o(d)}.
}
\tag{70}
\]

Meanwhile, in the small-determinant regime we established previously that
\[
\mathcal E(0)\geq2^{d/2-o(d)}.
\]

This means that **all sublinear-energy shells combined** contribute an exponentially small proportion of the unsigned Gaussian sum.

Even if \(j\to\infty\), the unsigned sum is dominated by energies of order \(d\), provided \(j=o(d)\).

This closes off the idea that an increasing lattice minimum, by itself, might restore domination by a few arithmetic shells.

We therefore pursued a different way of eliminating cancellation.

---

# 3. Averaging over theta characteristics

This is the principal new result.

For the moment suppose that \(\Lambda\) is unimodular.

For every pair of characteristics
\[
a,b\in\Lambda/2\Lambda,
\]
define
\[
\vartheta_{a,b}(Z)=
\sum_{x\in\Lambda+a/2}
e^{\pi i\langle x,Zx\rangle+\pi i\langle x,b\rangle}.
\]

Collect all \(4^d\) theta functions into the vector
\[
\boldsymbol\vartheta(Z)
=
\bigl(\vartheta_{a,b}(Z)\bigr)_{a,b}.
\]

The crucial advantage is that the squared Euclidean norm of this vector has an exact positive expression.

## Theorem 2 — Cancellation-free theta identity

For \(Z=X+iY\), define
\[
\mathcal Q_Z(v,w)=
\langle v,Yv\rangle+
\langle w-Xv,Y^{-1}(w-Xv)\rangle.
\]

Then
\[
\boxed{
4^{-d}\|\boldsymbol\vartheta(Z)\|_2^2
=
\frac1{\sqrt{\det(2Y)}}
\sum_{v,w\in\Lambda}
e^{-2\pi\mathcal Q_Z(v,w)}.
}
\tag{71}
\]

In particular,
\[
4^{-d}\|\boldsymbol\vartheta(Z)\|_2^2
\geq \det(2Y)^{-1/2}.
\]

### Proof

Expand the square of each theta characteristic.

Averaging over the second characteristic eliminates all pairs of lattice points whose difference does not belong to \(2\Lambda\).

For the remaining pairs, write
\[
x=u+v,\qquad y=u-v,
\]
where \(v\in\Lambda\).

The quadratic exponential becomes
\[
e^{-2\pi(
\langle u,Yu\rangle+\langle v,Yv\rangle)}
e^{4\pi i\langle u,Xv\rangle}.
\]

Averaging over the first characteristic makes \(u\) range over \(\frac12\Lambda\), with the corresponding normalization.

Poisson summation in \(u\), using unimodularity, gives exactly (71). \(\square\)

Every term on the right-hand side is positive. The cancellation which defeated the individual theta estimates has disappeared completely.

---

# 4. A degree-independent intrinsic growth bound

Now introduce the same normalization as in our previous geodesic argument:
\[
G(t)=
\frac{e^{t/2}}{\sqrt{1+ie^{2t}}}
\boldsymbol\vartheta(Z(t)).
\]

For complex \(t+iv\), the exterior Gaussian parameter satisfies
\[
\operatorname{Im}z(t+iv)
=
\frac{\sinh L\cos(2v)}
{\cosh(2t)-\sin(2v)}.
\]

The gauge has squared absolute value
\[
\left|
\frac{e^{(t+iv)/2}}
{\sqrt{1+ie^{2(t+iv)}}}
\right|^2
=
\frac1{\sqrt{2(\cosh(2t)-\sin(2v))}}.
\]

The dependence on \(t\) cancels in the ratio of the gauge and determinant factors in (71).

The remaining quadratic forms differ only in the two-dimensional plane associated with the exterior embedding.

Their relative eigenvalues are
\[
e^{D_v},\qquad e^{-D_v},
\]
where
\[
\cosh D_v=\sec(2v).
\]

All other directions are unchanged.

Poisson summation bounds the increase in the positive theta sum by the square root of the determinant cost from shrinking one of these directions.

Consequently:

**Theorem 3.**
\[
\boxed{
\frac{\|G(t+iv)\|_2^2}{\|G(t)\|_2^2}
\leq
\sqrt{\sec(2v)
\bigl(\sec(2v)+|\tan(2v)|\bigr)}.
}
\tag{72}
\]

This holds for every real \(t\) and \(|v|<\pi/4\).

In particular, at \(b=\pi/8\),
\[
\boxed{
\sup_t\|G(t+ib)\|_2
\leq (2+\sqrt2)^{1/4}
\sup_t\|G(t)\|_2.
}
\tag{73}
\]

The constant is approximately \(1.359\).

It is independent of

- the degree \(d\);
- the Salem number \(\lambda\);
- the minimum \(j\);
- the number of theta characteristics.

This is precisely the type of intrinsic signed-theta estimate we were seeking, but for the full vector of characteristics.

The question is whether the nonresonance argument still applies.

---

# 5. The remaining spectral obstruction

The transformation
\[
Z(t+L)=T-Z(t)^{-1}
\]
now gives
\[
G(t+L)=UG(t)
\]
for a unitary matrix \(U\).

This matrix permutes the theta characteristics, up to complex phases and a common scalar factor arising from the elliptic angles.

Diagonalize \(U\), with eigenvalues \(e^{i\phi}\), and denote its spectral projections by \(\Pi_\phi\).

Each component satisfies
\[
G_\phi(t+L)=e^{i\phi}G_\phi(t).
\]

Hence
\[
G_\phi(t)=
\sum_{k\in\mathbb Z}
c_{\phi,k}
e^{i(2\pi k+\phi)t/L}.
\]

Using Parseval at heights \(0,b,-b\), the intrinsic estimate gives
\[
\boxed{
\frac{
\sum_{\phi,k}
\|c_{\phi,k}\|^2
\cosh\left(\frac{2b(2\pi k+\phi)}L\right)
}{
\sum_{\phi,k}\|c_{\phi,k}\|^2
}
\leq\sqrt{2+\sqrt2}
}
\tag{74}
\]
when \(b=\pi/8\).

This has an important consequence.

For any \(\delta>0\), the proportion of energy carried by eigenphases at distance at least \(\delta\) from \(2\pi\mathbb Z\) satisfies
\[
\boxed{
\frac{
\sum_{\operatorname{dist}(\phi,2\pi\mathbb Z)\geq\delta}
\int_0^L\|G_\phi(t)\|^2dt
}{
\int_0^L\|G(t)\|^2dt
}
\leq
\frac{\sqrt{2+\sqrt2}}
{\cosh(\pi\delta/(4L))}.
}
\tag{75}
\]

Thus a hypothetical sequence \(\lambda\to1\) forces the theta-characteristic vector to concentrate exponentially strongly on nearly resonant spectral components.

For \(\delta=\pi/4\), the right-hand side is
\[
O\left(e^{-\pi^2/(16L)}\right).
\]

Unlike our earlier individual theta estimate, this statement requires no unknown unsigned-envelope comparison.

---

# 6. Can irreducibility exclude the resonances?

Here is where the proof runs into a genuine difficulty.

The action on characteristics is governed, modulo two, by the symplectic matrix
\[
\mathcal M=
\begin{pmatrix}
T&-I\\
I&0
\end{pmatrix}.
\]

Because \(\Lambda\) is cyclic under \(T\), the corresponding operator on the doubled module is cyclic with characteristic polynomial
\[
F(z)=z^d f(z+z^{-1}).
\]

One can see the cyclicity from
\[
\mathcal M+\mathcal M^{-1}
=
\begin{pmatrix}
T&0\\0&T
\end{pmatrix},
\]
together with a cyclic vector for \(T\).

Therefore the order \(r\) of the linear action modulo two satisfies
\[
\bar F(z)\mid z^r-1.
\]

In particular,
\[
\boxed{r\geq2d.}
\]

This is an obstacle rather than an advantage.

The characteristic action can have long permutation cycles. The associated eigenphases of a cycle of length \(r_0\) are evenly spaced, with spacing
\[
\frac{2\pi}{r_0}.
\]

There is therefore no automatic degree-independent separation of these eigenphases from resonance.

We can make this observation more explicit.

### Long cycles already follow from cyclicity

For the linear action modulo two, the number of vectors fixed by \(\mathcal M^k\) is
\[
2^{\deg\gcd(\bar F,z^k-1)}
\leq2^k.
\]

The corresponding affine action on theta characteristics has either no fixed points for that iterate or a coset of this fixed subspace.

Consequently the number of characteristics belonging to cycles of length less than \(d\) is at most
\[
\sum_{k<d}2^k<2^d.
\]

There are \(4^d\) characteristics in total.

Thus almost every characteristic belongs to a cycle of length at least \(d\).

Since Voutier gives
\[
1/L=o(d),
\]
the spectrum of a typical characteristic cycle is much more finely spaced than the resonance window of width \(L\).

The existence of a suitable resonance is entirely compatible with the current estimates.

What is missing is a bound on how much of the theta vector can concentrate in these resonant eigenspaces.

---

# 7. A new interpretation through characteristic correlations

The spectral concentration has a useful equivalent consequence.

From
\[
\cosh x\geq1+\frac{x^2}{2}
\]
and (74), we get
\[
\frac{
\int_0^L\|G'(t)\|^2dt
}{
\int_0^L\|G(t)\|^2dt
}
\leq
\frac{32}{\pi^2}
\left(\sqrt{2+\sqrt2}-1\right).
\]

Using the fundamental theorem of calculus and quasiperiodicity,
\[
\boxed{
\frac{
\int_0^L\|(U-I)G(t)\|^2dt
}{
\int_0^L\|G(t)\|^2dt
}
\ll L^2.
}
\tag{76}
\]

In words, the theta-characteristic vector must become almost invariant under the finite characteristic transformation.

This gives a particularly clean target.

If we could prove that the cyclic, irreducible Salem trace lattices with large minimum satisfy
\[
\frac{
\int_0^L\|(U-I)G(t)\|^2dt
}{
\int_0^L\|G(t)\|^2dt
}
\geq c
\]
for some absolute \(c>0\), then the unrestricted gap would follow in the unimodular case.

But we should be careful. The transformation itself represents movement along a geodesic of length \(L\). Near-invariance is analytically natural. An arithmetic separation theorem would have to distinguish these particular integral theta vectors from arbitrary vectors in the characteristic representation.

There is no such theorem currently established here.

---

# 8. Should we continue investing in this approach?

I share your concern about pursuing one increasingly elaborate reformulation after another.

Here is my assessment.

| Required ingredient | Status |
|---|---|
| Growing minimum under the Salem deformation | Proved |
| Control of all low-energy shells | Proved |
| Elimination of signed cancellation by averaging | Proved |
| Degree-independent intrinsic strip growth | Proved for the full characteristic vector |
| Exponential concentration on resonant eigenspaces | Proved |
| Arithmetic exclusion of resonant concentration | Open |
| Extension to unrestricted determinant | Still required |

The aggregate theta identity is a real improvement. It removes the previous normalization obstruction exactly.

Nevertheless, **I would not currently recommend spending several more rounds sharpening the analytic theta estimates.** The calculations now show quite clearly that the analytic behaviour is compatible with long characteristic cycles, precisely the situation that high-degree cyclic Salem lattices produce.

The only continuation of this direction I would prioritize is arithmetic: investigate the distribution of the actual theta-characteristic vector along the orbits of
\[
\mathbb F_2[z]/(\bar F)
\]
under multiplication by \(z\), with the phase corrections included.

This brings us back to Frobenius arithmetic, but with a new object whose total norm and spectral concentration are rigorously controlled. It offers a concrete test of whether congruences can contradict (75) or (76).

If that fails to supply an independent separation mechanism, I would retire the theta approach and return to the global geometry of totally positive codifferents.

The unrestricted Salem gap is still open. The results above are mathematical derivations from this multi-agent investigation. The cloud workspace remains inaccessible, so they have not been committed or numerically checked in the repository.

---

## 475 · User

Continue with the multi-agent approach. Let us see whether Frobenius arithmetic can exclude the resonant concentration in (75) or (76). If not, let us abandon the theta approach and return to the codifferent.

---

## 476 · Assistant

I’ll test whether Frobenius arithmetic constrains the actual theta weights on long cycles. In parallel, I’ll have agents work on direct codifferent arguments so we can switch immediately if the resonance test fails.

---

## 477 · Assistant

The short-cycle test fails quantitatively for the actual theta functions. Cycles shorter than \(r\) carry at most \(2^{r-d}\) of the total mass. At \(r=O(1/L)\), that’s too little to contradict the resonance estimate. I’ll set theta aside and focus on the codifferent.

---

## 478 · Assistant

The codifferent work has produced a stronger transfer theorem. Along any hypothetical sequence approaching \(1\), the bound for Problem (9) improves from \(O(j^2)\) to \(o(j^2)\). I’m checking the proof, particularly the step that forces many distinct integer moments on a short interval.

---

## 479 · Assistant

The proof checks. It also gives a finite bound from data you can compute for one trace polynomial. If \(r\) distinct moments occur in a block of length about \(1/L\), then \(W\leq Cj^2/r\). The argument proves \(r\to\infty\), but it doesn’t yet give a rate.

---

## 480 · Assistant

We have a substantive new result on the codifferent side. **The quadratic transfer bound for Problem (9) can be improved unconditionally to a strictly subquadratic asymptotic bound.**

The Frobenius investigation also produced a quantitative reason to discontinue the theta approach. I recommend that we do so.

The unrestricted Salem gap remains open.

# 1. Final verdict on the theta approach

The question was whether Frobenius arithmetic could prevent the resonant concentration in (75) and (76).

Two agents independently established the failure of the proposed exact Frobenius symmetry. A third argument gives a stronger quantitative obstruction involving the actual theta functions.

## Theorem 1 — Short characteristic cycles carry exponentially little mass

For every unimodular lattice and every Siegel theta parameter \(Z\), we have
\[
\boxed{
\frac{\max_{a,b}|\vartheta_{a,b}(Z)|^2}
{\sum_{a,b}|\vartheta_{a,b}(Z)|^2}
\leq 2^{-d}.
}
\tag{77}
\]

### Proof

Define
\[
h_p=\sum_{x\in\Lambda+p/2}
e^{2\pi i\langle x,Zx\rangle},
\qquad p\in\Lambda/2\Lambda.
\]

The theta duplication identity gives
\[
\vartheta_{a,b}(Z)^2
=
\sum_p(-1)^{\langle p+a,b\rangle}h_{p+a}h_p.
\]

Cauchy–Schwarz implies
\[
|\vartheta_{a,b}(Z)|^2\leq\sum_p|h_p|^2.
\]

Meanwhile, Walsh–Parseval gives
\[
\sum_{a,b}|\vartheta_{a,b}(Z)|^4
=
2^d\left(\sum_p|h_p|^2\right)^2.
\]

Combining these inequalities yields (77). \(\square\)

Now use cyclicity of the Salem operator. The number of characteristics belonging to cycles of length less than \(r\) is at most \(2^r\), as established previously.

Consequently, their combined theta mass satisfies
\[
\boxed{
\frac{\sum_{\text{cycles of length}<r}
|\vartheta_{a,b}(Z)|^2}
{\sum_{a,b}|\vartheta_{a,b}(Z)|^2}
\leq2^{r-d}.
}
\tag{78}
\]

At the relevant frequency scale
\[
r=O(1/L),
\]
Voutier's bound gives \(r=o(d)\).

Thus the total mass on all these cycles is at most
\[
2^{-d+o(d)}.
\]

This is substantially smaller than the \(e^{-c/L}\) scale required to contradict the exponential suppression theorem.

Even if every short orbit were entirely nonresonant, it would not suffice.

## Why Frobenius doubling fails

When \(\bar F\) is squarefree, Frobenius on
\[
\mathbb F_2[z]/(\bar F)
\]
conjugates multiplication by \(z\) to multiplication by \(z^2\).

However, it does not preserve the corresponding analytic theta weights.

Indeed, the even theta characteristics restricted to the Salem geodesic are linearly independent as functions. This follows from the injectivity of the exterior embedding, uniqueness of Fourier–Laplace transforms, and Walsh inversion within each characteristic coset.

Consequently, the exact Frobenius symmetry needed to redistribute the actual theta mass does not exist.

An approximate correlation theorem is not logically excluded, but we have no independent mechanism producing one.

**I recommend retiring the theta approach here.** We have established both the analytic estimate and a quantitative obstruction to its proposed arithmetic application.

---

# 2. Returning to the codifferent — a new transfer theorem

This is the positive result of the investigation.

Recall
\[
j(f)=
\min_{\substack{\gamma\in\mathbb Z[R]^\vee\\
\gamma\gg0}}\operatorname{Tr}\gamma,
\]
and
\[
W(f)=
\min_q\frac{q(R)}{f'(R)},
\]
where \(q\) satisfies the interlacing conditions of Problem (9).

Previously we proved
\[
\frac{j(f)}{R+2}\leq W(f)\leq4\lambda j(f)^2.
\]

We can now improve this.

## Theorem 2 — Subquadratic transfer

Along every hypothetical sequence of Salem numbers tending to \(1\),
\[
\boxed{
W(f)=o\bigl(j(f)^2\bigr).
}
\tag{79}
\]

More precisely, we obtain an effective inequality
\[
\boxed{
W(f)\leq C\frac{j(f)^2}{r(f)},
}
\tag{80}
\]
where \(r(f)\) is the number of distinct integer Chebyshev moments in a suitable interval of length approximately \(1/L\).

We prove unconditionally that
\[
r(f)\longrightarrow\infty
\qquad(\lambda\longrightarrow1).
\]

The argument combines additive combinatorics with Fourier–Stieltjes compactness. It does not impose any resultant restriction or auxiliary rational-function representation.

---

# 3. The constructive part — exploiting distinct integer moments

Choose a totally positive codifferent element \(\gamma\) of trace \(j\).

Write
\[
s=\sigma_R(\gamma)>0.
\]

Define
\[
m_n=\operatorname{Tr}(\gamma C_n(R))\in\mathbb Z.
\]

Since
\[
C_n(R)=\lambda^n+\lambda^{-n},
\]
we have
\[
m_n=
s(\lambda^n+\lambda^{-n})
+2\sum_{i<d}\gamma_i\cos(n\theta_i).
\]

In particular,
\[
\boxed{
|m_n-s\lambda^n|
\leq 2j+s\lambda^{-n}.
}
\tag{81}
\]

Choose \(n_0\) minimal such that
\[
s\lambda^{n_0}\geq10j.
\]

Take
\[
N=\lfloor1/L\rfloor
\]
and form the set of distinct moments
\[
\mathcal S=
\{m_{n_0},m_{n_0+1},\ldots,m_{n_0+N}\}.
\]

Put
\[
r=|\mathcal S|,\qquad M=\max\mathcal S.
\]

For sufficiently small \(L\), equation (81) gives
\[
8j\leq m_n\leq 32j
\]
throughout this interval.

In particular, \(M\asymp j\).

### The additive-combinatorial step

Let
\[
g=\gcd\{m:m\in\mathcal S\}.
\]

Consider the Cayley graph of the subgroup generated by \(\mathcal S\) in \(\mathbb Z/M\mathbb Z\), using the symmetric generating set \(\pm\mathcal S\).

Its diameter is at most
\[
D=\left\lceil\frac{3M}{r}\right\rceil.
\]

To see this, take a shortest path realizing the diameter. Radius-one neighbourhoods of every third vertex are disjoint, and each contains at least \(r\) vertices. The group has at most \(M\) elements.

Also,
\[
g\leq M/r.
\]

Choose a positive multiple \(h\) of \(g\) satisfying
\[
16D\leq h\leq17D.
\]

Since \(hj\) belongs to the subgroup generated by the moments modulo \(M\), there exists a representation
\[
hj\equiv\sum_{\ell=1}^{k}\epsilon_\ell m_{n_\ell}
\pmod M,
\qquad
k\leq D,
\]
with \(\epsilon_\ell\in\{-1,1\}\).

Correcting by an integral multiple of \(M\), which is itself one of the moments, gives an exact identity
\[
hj=\sum_{\ell=1}^{k'}\epsilon_\ell m_{n_\ell},
\]
where
\[
k'\leq2D+\frac{hj}{M}
\leq2D+\frac h8
\leq\frac h4.
\]

Define the integral polynomial
\[
P(x)=\sum_{\ell=1}^{k'}\epsilon_\ell C_{n_\ell}(x).
\]

Then
\[
\operatorname{Tr}(\gamma P(R))=hj.
\]

On every interior conjugate,
\[
|P(\rho_i)|\leq2k'\leq h/2.
\]

We can therefore construct
\[
\boxed{
\beta=\gamma(P(R)-h).
}
\tag{82}
\]

It satisfies
\[
\operatorname{Tr}\beta=0,
\]
and
\[
\sigma_i(\beta)<0\qquad(i<d).
\]

Its exterior embedding is consequently positive.

We have obtained exactly the sign pattern of Problem (9).

Moreover,
\[
\begin{aligned}
\sigma_R(\beta)
&=\sum_{i<d}\gamma_i(h-P(\rho_i))\\
&\leq \frac32 hj\\
&\ll\frac{j^2}{r}.
\end{aligned}
\]

This proves (80).

The mechanism is explicit. Given one positive interlacer, its integer moments determine a new trace-zero interlacer through a finite shortest-path calculation.

---

# 4. Why the number of distinct moments must diverge

This is the more delicate part.

The statement we need is stronger than observing that \(m_n\) approximately follows an exponential. In principle, the oscillatory contribution could cancel the exponential variation and force the moments to take only finitely many values.

The following compactness lemma rules that out.

## Lemma — Finite-range obstruction

Suppose \(L_\nu\to0\) and on a block of length \(\lfloor1/L_\nu\rfloor\) we have
\[
y_{\nu,n}
=
a_\nu e^{nL_\nu}
+b_\nu e^{-nL_\nu}
+\int_{\mathbb T}z^n\,d\mu_\nu(z),
\]
where
\[
a_\nu\to10,\qquad
0\leq b_\nu\leq1/10,
\qquad
\|\mu_\nu\|_{\rm TV}\leq2.
\]

Then
\[
\boxed{
\#\{y_{\nu,n}:0\leq n\leq1/L_\nu\}
\longrightarrow\infty.
}
\tag{83}
\]

### Proof

Suppose otherwise. Pass to a subsequence along which the number of distinct values is bounded by an absolute integer \(A\).

Choose integers \(N_\nu\) such that
\[
N_\nu L_\nu\to1,
\qquad N_\nu\leq1/L_\nu,
\]
and such that every fixed positive integer eventually divides \(N_\nu\). This is possible by taking suitable multiples of slowly growing factorials.

For every fixed rational \(q\in[0,1]\), the index \(N_\nu q\) is eventually integral.

Let \(X=\widehat{\mathbb Q_{\rm disc}}\) be the compact dual of the discrete additive group of rationals.

Each measure \(\mu_\nu\) induces a complex measure on \(X\) via the characters
\[
q\longmapsto e^{iN_\nu q\theta}.
\]

By weak-* compactness and a subsequence, these measures converge to a finite complex measure \(\mu\) of total variation at most two.

We obtain a limiting function on rational \(q\),
\[
Y(q)=10e^q+be^{-q}+\widehat\mu(q),
\qquad 0\leq b\leq1/10.
\]

Our bounded-cardinality assumption implies that \(Y\) has at most \(A\) values.

The remaining step is to show that this is impossible, even though \(\widehat\mu\) need not be continuous in the usual topology on the rationals.

### Continuous selection

Represent \(\widehat\mu\) as a matrix coefficient
\[
\widehat\mu(q)=\langle U_q\xi,\eta\rangle,
\]
where \(U_q\) is a unitary representation of the discrete rationals and
\[
\|\xi\|\|\eta\|\leq2.
\]

Consider the compact semigroup of weak operator limits of \(U_q\) as rational \(q\to0\).

It is commutative and closed under adjoints. Choose its minimal projection \(P\), equivalently the identity of its minimal compact group.

On the range of \(P\), the limiting operators form a compact abelian group \(G\). This group is divisible, since a sequence \(q_n\to0\) can be replaced by \(q_n/k\) for any positive integer \(k\).

A compact abelian divisible group is connected.

For each fixed rational \(q\) in the interior of the interval, the set
\[
10e^q+be^{-q}
+\{\langle U_q gP\xi,\eta\rangle:g\in G\}
\]
is connected and consists of limits of values of \(Y\).

It belongs to the finite range of \(Y\), hence is a singleton.

It follows that
\[
\widetilde Y(q)
=
10e^q+be^{-q}+\langle U_qP\xi,\eta\rangle
\]
is uniformly continuous on every compact subinterval of \((0,1)\). Indeed, limits of \(U_hP\) as \(h\to0\) lie in \(G\), and their action leaves these matrix coefficients unchanged.

Therefore \(\widetilde Y\) extends continuously to the real interval and still has finite range.

It must be constant.

But
\[
\left|
\widetilde Y(q)-10e^q-be^{-q}
\right|\leq2.
\]

The exterior function varies by at least
\[
10(e-1)-0.1>17
\]
between the two endpoints.

A constant cannot approximate it with uniform error two.

This contradiction proves the lemma. \(\square\)

### Application to the codifferent

Normalize the original moments by \(j\), shift the starting index to \(n_0\), and write
\[
\frac{m_{n_0+n}}j
=
\frac{s\lambda^{n_0}}j e^{nL}
+
\frac{s\lambda^{-n_0}}j e^{-nL}
+
\frac{2}{j}\sum_{i<d}\gamma_i
\cos((n_0+n)\theta_i).
\]

The first coefficient tends to ten.

The second is at most \(1/10\).

The remaining term is a Fourier–Stieltjes transform of total variation at most two.

All the hypotheses of the lemma are satisfied.

Consequently
\[
r(f)\to\infty.
\]

Combining this with the constructive estimate (80) proves
\[
\boxed{W(f)=o(j(f)^2).}
\]

---

# 5. What has actually improved?

Our current bounds are now
\[
\boxed{
\frac{j(f)}{R+2}
\leq W(f)
\leq C\frac{j(f)^2}{r(f)},
\qquad r(f)\to\infty.
}
\tag{84}
\]

The distinction between the previous and current transfer is that we have obtained an asymptotic saving which is forced by the archimedean Salem signature and the integral moment structure.

| Transfer | Upper bound |
|---|---:|
| Previous unconditional construction | \(4\lambda j^2\) |
| New constructive bound | \(Cj^2/r\) |
| New asymptotic consequence | \(o(j^2)\) |
| Desired linear transfer | \(O(j)\) |

There is an important limitation.

Our earlier Fourier lower bound already gives
\[
j(f)\gg\log(1/L).
\]

The subquadratic transfer therefore does not yet contradict the lower bound for \(W\). We still need an independent upper-bound mechanism.

I would not describe this as an improvement to Dobrowolski's bound.

---

# 6. The next direction I would pursue

The new argument suggests concentrating on the additive structure of the integer moment set
\[
\mathcal S=
\left\{
\operatorname{Tr}(\gamma C_n(R)):
n_0\leq n\leq n_0+1/L
\right\}.
\]

The immediate target is
\[
\boxed{|\mathcal S|\gg j.}
\tag{85}
\]

If this holds, the constructive argument gives
\[
W(f)\ll j(f).
\]

More generally, it suffices to show that a bounded-fold signed sumset of \(\mathcal S\) has cardinality comparable to \(j\). This is potentially much easier than (85).

The compactness argument already rules out bounded cardinality. The missing quantitative ingredient is to turn the bounded Fourier–Stieltjes norm of the interior term into a lower bound for the size or additive growth of the integer moment set.

Unlike the theta approach, this has the advantage that every improvement produces an explicit polynomial satisfying Problem (9), rather than another necessary condition on a hypothetical counterexample.

**My recommendation is to continue with the direct codifferent and additive moment approach and abandon the theta programme.** The new subquadratic transfer is the most useful constructive progress of this round. The unrestricted Salem gap remains open.

The cloud workspace remains inaccessible. These proofs have not yet been committed to the repository or tested computationally against the census.

---

## 481 · User

Continue with the multi-agent approach. Let us try to prove (85), or at least that a bounded-fold signed sumset has cardinality comparable to j, and see whether we can use this to close the unrestricted Salem gap.

---

## 482 · Assistant

I’ll split the work between proving moment growth, testing whether the proposed bound can fail, and finding a direct route from the moments to a smaller positive trace. I’ll keep the distinction between a linear transfer and a proof of the gap explicit.

---

## 483 · Assistant

The agents found a counterexample to proving (85) from the short moment window alone. Even on the actual Salem conjugates, truncated moment data can satisfy the low-degree positivity tests while every fixed signed sumset is too small. The construction doesn’t give a globally minimizing codifferent element. I’m checking the quantitative bound that survives this obstruction.

---

## 484 · Assistant

A later block of moments gives a stronger result. Four signed moments produce at least \(c\log(1/L)\) distinct integers in \([0,j]\). That improves the transfer to \(W\ll j^2/\log(1/L)\), and gives a linear transfer when \(j=O(\log(1/L))\). I’ll check the constants and the distinction from the original window in (85).

---

## 485 · Assistant

I’ve also checked a quantitative bound in the original window. It grows more slowly than the four-sum bound from the later window, but it replaces the previous compactness argument with an explicit rate. I’ll state the two results separately so it’s clear which part of (85) remains open.

---

## 486 · Assistant

We have made a quantitative advance. The multi-agent investigation produced two improvements to the moment method, including a bounded-fold signed-sumset theorem in a modified window.

The strongest result is
\[
\boxed{
W(f)\ll\frac{j(f)^2}{\log(1/\log\lambda)}.
}
\]

Previously we had only \(W=o(j^2)\), without an explicit rate.

We also identified why the original formulation of (85) is difficult: even very strong local minimality and moment-integrality conditions admit counterexamples. Global codifferent minimality is indispensable.

Throughout, write
\[
L=\log\lambda,\qquad K=\log(1/L),
\]
and let \(\gamma\) be a totally positive codifferent element with
\[
j=\operatorname{Tr}\gamma,\qquad s=\sigma_R(\gamma).
\]

Define
\[
m_n=\operatorname{Tr}(\gamma C_n(R))\in\mathbb Z.
\]

Recall that
\[
m_n=s(\lambda^n+\lambda^{-n})
+2\sum_{i<d}\gamma_i\cos(n\theta_i).
\]

# 1. The main advance — four signed moments suffice to generate many small integers

The key change is to move the moment window farther along the exponential growth of the exterior conjugate.

In the previous argument, we chose the window where
\[
s\lambda^n\asymp10j.
\]

Instead, put
\[
T=L^{-1/2},
\]
and choose \(n_0\) minimal with
\[
s\lambda^{n_0}\geq Tj.
\]

Let
\[
N=\lfloor1/L\rfloor,\qquad
\mathcal A=\{m_{n_0},\ldots,m_{n_0+N}\}.
\]

## Theorem 1 — Fourfold signed sumset

For every fixed \(B>0\), the normalized signed sumset
\[
\frac{\mathcal A+\mathcal A-\mathcal A-\mathcal A}{j}
\]
is an \(O_B(1/K)\)-net of \([-B,B]\).

In particular,
\[
\boxed{
\left|
(\mathcal A+\mathcal A-\mathcal A-\mathcal A)
\cap[20j,21j]
\right|
\gg K.
}
\tag{86}
\]

The implied constants are independent of the degree, the trace and the Salem number.

This is a genuine bounded-fold additive construction. Four moments, each potentially of size \(j/\sqrt L\), generate many integers of size \(O(j)\).

## 2. Proof of the fourfold theorem

Write the normalized moments as
\[
y_n=\frac{m_n}{j}=X_n+b_n,
\]
where
\[
X_n=\frac{s}{j}(\lambda^n+\lambda^{-n})
\]
and
\[
b_n=\frac2j\sum_{i<d}\gamma_i\cos(n\theta_i).
\]

The interior sequence is a Fourier–Stieltjes transform of a measure of total variation at most two.

Let \(\mu\) be the empirical probability measure of the \(N+1\) normalized moments in the selected window.

We estimate
\[
\widehat\mu(\xi)
=
\frac1{N+1}\sum_{n=n_0}^{n_0+N}
e^{2\pi i\xi y_n}.
\]

### Step 1. The exterior exponential sum

On this window,
\[
X_n\asymp T,\qquad
X_n''\asymp TL^2.
\]

The van der Corput second derivative estimate, uniformly under the addition of an arbitrary linear phase, gives
\[
\sup_{\alpha\in\mathbb R}
\left|
\frac1{N+1}
\sum_n e^{2\pi i(\xi X_n+\alpha n)}
\right|
\ll
L\sqrt{|\xi|T}
+\frac1{\sqrt{|\xi|T}}.
\]

### Step 2. Incorporate all the interior conjugates

Because the Fourier–Stieltjes norm of \(b_n\) is at most two,
\[
\left\|e^{2\pi i\xi b_n}\right\|_{B(\mathbb Z)}
\leq e^{4\pi|\xi|}.
\]

The uniformity in the linear phase therefore yields
\[
\boxed{
|\widehat\mu(\xi)|
\ll
\frac{e^{4\pi|\xi|}}{\sqrt{|\xi|T}}
}
\tag{87}
\]
for
\[
0<|\xi|\leq H,\qquad H=\frac{K}{64\pi},
\]
once \(L\) is sufficiently small.

### Step 3. A fourth-moment estimate

Using the trivial bound \(|\widehat\mu|\leq1\) near zero and (87) elsewhere,
\[
\begin{aligned}
\int_{-H}^{H}|\widehat\mu(\xi)|^4\,d\xi
&\ll
\frac1T+
\frac1{T^2}\int_{1/T}^1\frac{d\xi}{\xi^2}
+\frac{e^{16\pi H}}{T^2}\\
&\ll\frac1T.
\end{aligned}
\]

Indeed,
\[
T=e^{K/2},\qquad e^{16\pi H}=e^{K/4}.
\]

Consequently
\[
\boxed{
\int_{-H}^{H}|\widehat\mu(\xi)|^4\,d\xi
\ll T^{-1}.
}
\tag{88}
\]

### Step 4. Convert Fourier control into additive density

Let
\[
\nu=\mu*\mu*\widetilde\mu*\widetilde\mu,
\]
where \(\widetilde\mu\) is reflection.

Then
\[
\widehat\nu(\xi)=|\widehat\mu(\xi)|^4\geq0.
\]

Use the positive kernel
\[
\mathcal K_H(x)
=
H\left(\frac{\sin(\pi Hx)}{\pi Hx}\right)^2.
\]

Equation (88) gives
\[
(\mathcal K_H*\nu)(x)\ll\frac1T
\]
uniformly in \(x\).

We also have, for every fixed \(B\),
\[
(\mathcal K_H*\nu)(x)\gg_B\frac1T
\qquad(|x|\leq B).
\]

To see the lower bound, note that the support of \(\mu\) has diameter \(O(T)\), so
\[
|\widehat\mu(\xi)|\geq1/2
\]
for \(|\xi|\leq c/T\).

The Fourier integral over this interval contributes \(\gg1/T\). The remainder with nonnegative cosine contributes positively, while the possible negative contribution at frequencies bounded away from zero is \(o(1/T)\) by (87).

Furthermore, the upper bound implies that every interval of length \(1/H\) has \(\nu\)-mass
\[
\ll\frac1{TH}.
\]

The contribution to the smoothed density from points farther than \(A/H\) is therefore
\[
O\left(\frac1{AT}\right).
\]

Taking \(A\) sufficiently large forces the support of \(\nu\) to meet every interval of length \(O_B(1/H)\) in \([-B,B]\).

Since \(H\asymp K\), this proves (86). \(\square\)

---

# 3. A quantitative improvement for Problem (9)

We can now turn the preceding theorem into an integral interlacer.

Let
\[
\mathcal S=
(\mathcal A+\mathcal A-\mathcal A-\mathcal A)
\cap[20j,21j].
\]

Every \(u\in\mathcal S\) has a representation
\[
u=\operatorname{Tr}(\gamma P_u(R))
\]
with
\[
P_u=C_a+C_b-C_c-C_e.
\]

In particular,
\[
\|P_u\|_{[-2,2]}\leq8.
\]

Put
\[
r=|\mathcal S|\gg K,\qquad
M=\max\mathcal S.
\]

We apply the earlier Cayley-graph construction.

The signed generators \(\mathcal S\) modulo \(M\) have diameter at most
\[
D=\left\lceil\frac{3M}{r}\right\rceil
\ll\frac jK.
\]

Let \(g=\gcd\mathcal S\), and choose a multiple \(h\) of \(g\) satisfying
\[
24D\leq h\leq25D.
\]

Represent \(hj\) modulo \(M\) using at most \(D\) signed generators, then correct the multiple of \(M\).

The resulting exact representation uses at most
\[
2D+\frac h{20}
\]
elements of \(\pm\mathcal S\).

Consequently, there exists an integral polynomial \(P\) satisfying
\[
\operatorname{Tr}(\gamma P(R))=hj
\]
and
\[
\|P\|_{[-2,2]}
\leq8\left(2D+\frac h{20}\right).
\]

The displayed choice \(h\ge24D\) alone is slightly insufficient for strict domination here. We can simply choose
\[
40D\leq h\leq41D
\]
instead, which gives
\[
\|P\|_{[-2,2]}\leq\frac45h.
\]

Now put
\[
\boxed{\beta=\gamma(P(R)-h).}
\]

Then
\[
\operatorname{Tr}\beta=0,
\]
and every interior embedding of \(\beta\) is strictly negative.

Thus \(\beta\) gives the polynomial required in Problem (9).

Its exterior weight satisfies
\[
\sigma_R(\beta)
\leq\frac95hj
\ll\frac{j^2}{K}.
\]

We have proved the following.

## Theorem 2 — Quantitative codifferent transfer

\[
\boxed{
\frac{j(f)}{R+2}
\leq W(f)
\ll
\frac{j(f)^2}{\log(1/\log\lambda)}.
}
\tag{89}
\]

This has a particularly useful consequence.

**Corollary.** Along any hypothetical sequence approaching one for which
\[
j(f)=O\bigl(\log(1/\log\lambda)\bigr),
\]
we have
\[
\boxed{W(f)\asymp j(f).}
\]

In the regime where the minimum trace is comparable to the existing signed-mass lower bound, the transfer is now linear.

---

# 4. Progress on the original window in (85)

Another agent independently developed a quantitative local Fourier regularity argument.

For the original window
\[
n_0=\min\{n:s\lambda^n\geq10j\},
\qquad N=\lfloor1/L\rfloor,
\]
write
\[
r_0=\#\{m_{n_0},\ldots,m_{n_0+N}\}.
\]

The previous compactness argument gave only \(r_0\to\infty\).

We can improve this to
\[
\boxed{
r_0\gg
\left(\frac{K}{\log K}\right)^{1/4}.
}
\tag{90}
\]

The mechanism is a local Fourier decomposition using Bohr sets.

### Main argument

On the original interval, the sequence
\[
F(n)=m_{n_0+n}/j
\]
agrees with a Fourier–Stieltjes sequence of bounded norm. The interior part already has norm at most two, and the exterior exponential can be smoothly cut off outside the interval with uniformly bounded Fourier norm.

For a finite set of frequencies \(\Gamma\), define
\[
B(\Gamma,\eta)=
\{h\in\mathbb Z:
|h|\leq\eta N,\ 
\|\alpha h\|_{\mathbb R/\mathbb Z}\leq\eta
\text{ for all }\alpha\in\Gamma\}.
\]

One iteratively decomposes
\[
F=G+H
\]
so that:

- \(G\) varies by at most \(\delta\) under translations in a suitable Bohr set;
- \(H\) has mean square at most \(\delta^2\) on every translate of that set.

If the second requirement fails, expanding the local mean square reveals a cluster of Fourier mass \(\gg\delta^2\). Capture that cluster and refine the Bohr set.

There are at most \(O(\delta^{-2})\) refinement steps.

The final Bohr set has dimension \(O(\delta^{-2})\), with radius satisfying
\[
\log(1/\eta)\ll
\delta^{-2}\log(1/\delta).
\]

It contains a nonzero step whenever
\[
\log N\gg\delta^{-4}\log(1/\delta).
\]

Along the resulting arithmetic progression, \(G\) varies in increments of at most \(\delta\), remains close to actual normalized moment values, and traverses an interval of fixed positive length because of the exterior exponential drift.

Thus
\[
r_0\gg1/\delta.
\]

Taking
\[
\delta\asymp
\left(\frac{\log K}{K}\right)^{1/4}
\]
gives (90).

This is weaker than the fourfold result from the later window, but it does address the original question directly and replaces the qualitative compactness argument by an explicit rate.

---

# 5. Why (85) cannot follow from local minimality alone

The counterexample agent found a significant obstruction.

Suppose we require the following:

- an actual irreducible Salem trace;
- a primitive totally positive codifferent element;
- exact integrality of all the moments;
- \(1\) as a shortest vector of the corresponding quadratic form;
- minimality against multiplication by every nontrivial totally positive algebraic integer.

Even these hypotheses do not imply (85).

## Proposition — An arithmetic counterexample to the relaxed problem

For any Salem trace polynomial \(f\), choose a sufficiently large power \(q=d^k\) and put
\[
\gamma=q+\frac1{f'(R)}.
\]

Choose \(q\) so large that
\[
\left|\frac1{f'(\rho_i)}\right|<\frac q{20}
\]
at every embedding.

Then \(\gamma\) is totally positive, and
\[
j_\gamma=\operatorname{Tr}\gamma=qd.
\]

It is primitive in the codifferent because the numerator
\[
qf'(x)+1
\]
has coprime coefficients.

For every totally positive integral \(u\ne1\), our earlier elementary trace theorem gives
\[
\operatorname{Tr}u\geq(2-\log2)d.
\]

Hence
\[
\operatorname{Tr}(\gamma u)
\geq\frac{19q}{20}(2-\log2)d
>qd.
\]

Thus this element is strictly minimal under all nontrivial totally positive integral multiplications.

Nevertheless, Lagrange interpolation gives
\[
\operatorname{Tr}\frac{C_n(R)}{f'(R)}=0
\qquad(0\leq n\leq d-2).
\]

Therefore
\[
\boxed{
m_n=q\operatorname{Tr}C_n(R)
\qquad(n\leq d-2).
}
\]

The entire original moment window lies in this range for sufficiently large degrees, since
\[
n_0+N=O(\log d/L)=o(d)
\]
by Voutier.

Every moment in the window is consequently divisible by \(q\).

For every fixed \(h\), a signed \(h\)-fold sumset has cardinality at most
\[
O_h(j_\gamma/q)=O_h(d)=o(j_\gamma).
\]

This defeats both (85) and its bounded-fold version under the relaxed assumptions.

Of course, this \(\gamma\) is not globally minimal: the codifferent already contains \(1\), of trace \(d\).

That failure is exactly the point.

**Any proof of (85) must use global comparisons between different codifferent elements.** The quadratic-form minimum, primitivity, exact arithmetic and positivity are insufficient by themselves.

---

# 6. Does the new transfer close the Salem gap?

Unfortunately, there remains a logical obstruction.

We now know
\[
W(f)\gg K,\qquad j(f)\gg K,
\]
from the signed-mass theorem, together with
\[
W(f)\ll j(f)^2/K.
\]

These inequalities are consistent when
\[
j(f)\asymp K,\qquad W(f)\asymp K.
\]

Even proving (85) in full would give
\[
W(f)\ll j(f),
\]
which is still consistent with both quantities growing logarithmically.

Therefore **(85) alone cannot close the unrestricted gap**. It supplies the desired efficient transfer, but we would still need a mechanism forcing the minimum positive trace below the logarithmic threshold.

There is, however, an encouraging structural consequence of the new construction.

The polynomial \(P\) in (82) has controlled Chebyshev coefficient mass. When \(j=O(K)\), it has only a bounded number of terms. Hence the near-minimal regime forces the existence of a bounded-complexity signed Chebyshev multiplier producing an exact trace-zero relation.

This is a much more specific arithmetic condition than mere existence of an interlacer.

---

# 7. Where I would concentrate the next attack

I would divide the problem into two regimes.

| Regime | What we now know | Missing input |
|---|---|---|
| \(j=O(K)\) | Linear transfer and bounded-complexity signed moment relations | Exploit global minimality to contradict such relations |
| \(j/K\to\infty\) | Quantitative subquadratic transfer | Construct a smaller positive codifferent element using the additional trace budget |

The next promising question is whether the moment relations can be combined with **divisibility in the full codifferent**, rather than divisibility of their scalar traces alone.

For example, if
\[
\gamma=\frac{g(R)}{f'(R)}
\]
is globally minimizing and
\[
gP\equiv0\pmod{m,f},
\]
then
\[
\frac{\gamma P(R)}m
\]
is again a codifferent element.

This leads to actual arithmetic descent whenever \(P\) is totally positive and its weighted trace is small enough.

The new theorem supplies many signed moment combinations at the correct scale. The unresolved issue is lifting their scalar trace relations to relations in the full order.

**My recommendation is to pursue that lifting problem rather than spend another round merely improving the exponent in (90).**

This round produced a factor-\(\log(1/L)\) improvement in our unconditional transfer, a bounded-fold density theorem, and a counterexample identifying the necessity of global minimality. It does not yet improve Dobrowolski's lower bound or resolve the Salem gap.

The cloud workspace remains inaccessible, so the proofs have not been committed to the repository or independently tested on the numerical census.

---

## 487 · User

Continue with the multi-agent approach. Let us try to lift the scalar moment relations to divisibility in the full codifferent and exploit global minimality to obtain a genuine descent towards the unrestricted Salem gap.

---

## 488 · Assistant

I’ll have the agents test the lifting step from three sides: the full congruence, the cost of enforcing it, and whether global minimality can turn it into a strict descent. I’ll also check whether the degrees of the moment polynomials already rule out some lifts.

---

## 489 · Assistant

A single scalar relation faces two additional tests. A full lift must satisfy shifted trace congruences, and in a common high-rank case, one balanced lift rules out every independent lift from the same window. I’m now checking which divisibility conditions would actually lower the trace.

---

## 490 · Assistant

I found a stronger descent test. A full lift with small interior values would force every \(k\)-term sum of a block of integer moments to be distinct. Counting those sums gives a contradiction in a wider range than the rank test. I’ll check when the resulting move lowers the trace and when it only improves the tie-breaker.

---

