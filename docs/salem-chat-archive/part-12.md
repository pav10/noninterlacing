# Noninterlacing Codex chat: messages 610–653

[Archive index](README.md)

## 610 · Assistant

The multi-agent investigation has produced a new global arithmetic result. This time it uses the actual Salem order, its codifferent, and the simultaneous divisibility of progression conductor quotients.

**The main result is an exponential amplification theorem for common denominators.** A denominator occurring simultaneously in \(r\) pairwise coprime progression orders forces divisibility by a power of order \(4^r\) in the combined progression index.

We also obtained a sharp reconstruction theorem and examples showing that its exponential threshold is attained by genuine irreducible Salem polynomials.

The unrestricted Salem gap remains open. I consider this direction worth pursuing further because it introduces constraints that are absent from the previous scalar resultant and positive-energy arguments.

# 1. The global arithmetic setting

Let \(\lambda\) be a Salem number of degree \(n=2d\), with minimal polynomial \(F\), and write
\[
K=\mathbb Q(\lambda),\qquad A=\mathbb Z[\lambda].
\]

For each positive integer \(m\), put
\[
A_m=\mathbb Z[\lambda^m],\qquad
I_m=[A:A_m].
\]

All these orders have rank \(n\), since distinct conjugates of a Salem number remain distinct under powering.

Write \(F_m\) for the minimal polynomial of \(\lambda^m\).

The codifferents are
\[
A^\vee=\frac1{F'(\lambda)}A,\qquad
A_m^\vee=\frac1{F_m'(\lambda^m)}A_m.
\]

The conductor quotient
\[
C_m=\frac{F_m'(\lambda^m)}{F'(\lambda)}
\]
is an algebraic integer satisfying
\[
C_m A\subseteq A_m,\qquad
|N_{K/\mathbb Q}C_m|=I_m^2.
\tag{391}
\]

In fact,
\[
(A_m:A)=C_mA.
\]

The essential new object is the additive lattice
\[
B=A_{m_1}+\cdots+A_{m_r},
\]
where the integers \(m_i>1\) are pairwise coprime.

Its dual is
\[
B^\vee=\bigcap_{i=1}^r A_{m_i}^\vee.
\tag{392}
\]

Thus a single element of \(B^\vee\) satisfies all the integral trace conditions
\[
\operatorname{Tr}_{K/\mathbb Q}(\beta\lambda^{m_i j})
\in\mathbb Z
\]
simultaneously.

This is where the global compatibility enters.

# 2. The main theorem — exponential denominator amplification

Let
\[
M=\prod_{i=1}^r m_i.
\]

For \(\beta\in B^\vee\), define its denominator relative to the original codifferent by
\[
b(\beta)=\min\{b\ge1:b\beta\in A^\vee\}.
\]

Also define its full denominator ideal
\[
\mathfrak d_\beta
=\{a\in A:a\beta\in A^\vee\},
\qquad
D_\beta=[A:\mathfrak d_\beta].
\]

The distinction between \(b(\beta)\) and \(D_\beta\) is important. The first is a scalar denominator; the second records its complete arithmetic structure.

## Theorem 1

For every \(\beta\in B^\vee\),
\[
\boxed{b(\beta)^{2^r}\mid D_\beta}
\tag{393}
\]
and
\[
\boxed{D_\beta^{\,2^r-1}\mid I_M^2.}
\tag{394}
\]

Consequently,
\[
\boxed{
b(\beta)^{\binom{2^r}{2}}\mid I_M.
}
\tag{395}
\]

The exponent grows as follows.

| Number of independent progressions \(r\) | Forced exponent of \(b(\beta)\) in \(I_M\) |
|---:|---:|
| 1 | 1 |
| 2 | 6 |
| 3 | 28 |
| 4 | 120 |
| 5 | 496 |
| 6 | 2,016 |
| 10 | 523,776 |

This is substantially stronger than multiplying the ordinary conductor divisibilities.

The theorem applies at ramified primes as well as unramified primes.

## 3. Proof of the amplification theorem

### 3.1. Primitive conductor factors

Let the conjugates of \(\lambda\) be \(\alpha_1,\ldots,\alpha_n\).

Using the homogeneous cyclotomic polynomials, define
\[
J_q=
\left|
\prod_{i<j}\Phi_q(\alpha_i,\alpha_j)
\right|,
\qquad q>1.
\]

These are nonzero integers, and
\[
I_m=\prod_{\substack{q\mid m\\q>1}}J_q.
\tag{396}
\]

For each nonempty subset \(S\subseteq\{1,\ldots,r\}\), group the primitive factors according to which of the pairwise coprime integers \(m_i\) divide their support:
\[
J_S=
\prod_{\substack{q\mid M\\
\{i:\gcd(q,m_i)>1\}=S}}
J_q.
\]

We then have the factorization
\[
I_M=\prod_{\varnothing\ne S\subseteq[r]}J_S.
\tag{397}
\]

The stronger assertion underlying (394) is
\[
\boxed{D_\beta\mid J_S^2
\quad\text{for every nonempty }S.}
\tag{398}
\]

There are \(2^r-1\) independent factors on the right-hand side of (397).

### 3.2. Why a common denominator needs \(2^r\) directions

Fix a rational prime \(\ell\).

First suppose \(\ell\nmid M\). Work over a sufficiently large unramified extension of \(\mathbb Z_\ell\) so that the residue roots split.

Group the residue roots according to their common \(M\)-th power.

Within each group, the possible ratios of roots belong to
\[
\mu_M\simeq
\mu_{m_1}\times\cdots\times\mu_{m_r}.
\]

Thus we can label each occupied residue cell by \(r\) coordinates.

Passing from \(\lambda\) to \(\lambda^{m_i}\) forgets coordinate \(i\).

Now suppose \(\ell^u\) is the exact \(\ell\)-part of \(b(\beta)\). The element
\[
\ell^{u-1}\beta\bmod A^\vee
\]
defines a nonzero linear functional modulo \(\ell\) annihilating the images of every \(A_{m_i}\).

Its components therefore have zero sums along every coordinate line.

A nonzero array with zero sums along every coordinate line requires at least \(2^r\) occupied positions.

Indeed, choose a nonzero entry. Its first coordinate line needs another nonzero entry. Each of these two entries requires a second entry along its next coordinate line. Continuing inductively doubles the required support at each step.

This argument applies to the local functional spaces even when the polynomial has repeated roots modulo \(\ell\).

If \(\ell\mid M\), at most one progression integer is divisible by \(\ell\). The other \(r-1\) coordinates still force \(2^{r-1}\) occupied positions.

For the remaining coordinate, either two distinct residue layers are occupied, or the functional must annihilate constants inside each occupied local algebra. In the latter case each such local functional generates a module of dimension at least two.

The same lower bound \(2^r\) follows.

Finally,
\[
A/\mathfrak d_\beta
\simeq A\beta\pmod{A^\vee}.
\]

The preceding argument shows that at least \(2^r\) of its \(\ell\)-primary Smith factors have length \(u\). Hence
\[
v_\ell(D_\beta)\ge2^r u.
\]

This proves (393).

### 3.3. Why every mixed conductor factor pays for the denominator

For the unramified case, denote the local components of the functional by \(\beta_v\), indexed by the occupied cells.

The zero-sum identities along the coordinate lines imply, by iteration, that for every nonempty \(S\),
\[
\beta_v=(-1)^{|S|}
\sum_{\substack{w:\,w_i\ne v_i\ (i\in S)\\
w_i=v_i\ (i\notin S)}}
\beta_w.
\tag{399}
\]

This is an exact identity of functionals.

Let \(f_w(t)\) be the local characteristic polynomial of \(t=\lambda^M\) in cell \(w\).

Equation (399) implies that the polynomial
\[
\prod_{\substack{w:\text{ differing from }v\\
\text{ in exactly }S}}
f_w(t)
\]
annihilates \(\beta_v\).

The index of the resulting principal ideal is a product of local resultants between cells differing in exactly those coordinates.

Multiplying over all cells counts both orientations of each pair. Consequently,
\[
v_\ell(D_\beta)\le2v_\ell(J_S).
\]

For the ramified case, suppose \(\ell\mid m_1\) and put
\[
x=\lambda^{M/m_1},\qquad t=x^{m_1}.
\]

Group by the remaining good coordinates.

On each resulting fiber \(v\), let \(f_v\) and \(\psi_v\) be the characteristic polynomials of \(x\) and \(t\), respectively. The polynomial
\[
G_v(X)=\frac{\psi_v(X^{m_1})}{f_v(X)}
\]
is integral.

The local conductor identity shows that multiplication by \(G_v(x)\) sends the fiber order into the order generated by \(t\). Hence it annihilates the corresponding functional.

For a nonempty subset of the good coordinates, equation (399) now gives two annihilators:
\[
\prod_w f_w(x)
\qquad\text{and}\qquad
\prod_w G_w(x).
\]

Their norms give precisely the bounds associated with \(J_S^2\) and \(J_{S\cup\{1\}}^2\).

The remaining singleton \(\{1\}\) follows directly from (391).

Thus (398) holds at every rational prime. Multiplying it over all nonempty subsets proves (394), and combining (393) with (394) proves (395). \(\square\)

---

# 4. An exact reconstruction theorem for Salem orders

There is a particularly clean consequence which does not require the assumption that \(\lambda\) is small.

## Theorem 2 — reconstruction from coprime powers

Let \(\lambda\) be a Salem number of degree \(n\). If \(m_1,\ldots,m_r>1\) are pairwise coprime and
\[
2^r>n,
\]
then
\[
\boxed{
\mathbb Z[\lambda]
=
\mathbb Z[\lambda^{m_1}]
+\cdots+
\mathbb Z[\lambda^{m_r}].
}
\tag{400}
\]

Equivalently,
\[
\boxed{
A^\vee=\bigcap_{i=1}^r A_{m_i}^\vee.
}
\tag{401}
\]

### Proof

If the sum were a proper additive sublattice, some nonzero functional modulo a prime \(\ell\) would annihilate every progression order.

The support argument above requires its cyclic module to have dimension at least \(2^r\).

But the entire residue algebra has dimension \(n\).

This is impossible. \(\square\)

In particular, for degree \(n=1000\), any ten pairwise coprime progression steps reconstruct the entire order additively.

The theorem also gives a trace-integrality criterion:
\[
\operatorname{Tr}(\beta\lambda^{m_i j})\in\mathbb Z
\quad\text{for all }i,\ j\ge0
\]
already implies
\[
\operatorname{Tr}(\beta\lambda^j)\in\mathbb Z
\quad\text{for all }j\ge0
\]
as soon as \(2^r>n\).

This is a genuine constraint on the individual arithmetic elements. Ordinary discriminant and resultant inequalities cannot express it.

# 5. Sharpness within genuine Salem orders

One important question was whether the Salem signature allows an improvement of the exponential bound.

We constructed examples showing that it does not, at least without using the smallness of \(\lambda\).

Take
\[
n=2^r,\qquad M=\prod_i m_i,
\]
and choose a sufficiently large prime
\[
\ell\equiv1\pmod{2M}.
\]

In \(\mathbb F_\ell^\times\), choose primitive \(2m_i\)-th roots \(\xi_i\). Consider the \(2^r\) residues
\[
\alpha_{\boldsymbol\sigma}
=
\prod_{i=1}^r\xi_i^{\sigma_i},
\qquad
\sigma_i\in\{-1,1\}.
\]

They are distinct and closed under inversion.

Raising them to their \(m_i\)-th powers identifies the two entries differing only in coordinate \(i\).

Consequently, the alternating functional
\[
c_{\boldsymbol\sigma}=\prod_i\sigma_i
\]
annihilates every powered order modulo \(\ell\).

Choose reciprocal lifts modulo \(\ell^2\) so that every pair of distinct \(M\)-th powers separates at precisely the next \(\ell\)-adic level.

This gives
\[
v_\ell(I_M)=\binom{2^r}{2}.
\]

The local denominator is \(\ell\), so equality holds in (395).

These local specifications can be realized by irreducible Salem polynomials. Write \(d=n/2\), impose the prescribed trace polynomial modulo \(\ell^2\), and impose Eisenstein conditions at another prime by CRT.

Then take
\[
f_T(x)=g(x)-T C_{d-1}(x),
\]
where \(g\) is a fixed monic lift and
\[
C_j(2\cos\theta)=2\cos(j\theta).
\]

For sufficiently large admissible \(T\), there are \(d-1\) simple roots near the interior roots of \(C_{d-1}\) and one real root greater than \(2\).

The reciprocal lift
\[
F_T(z)=z^d f_T(z+z^{-1})
\]
is an irreducible Salem polynomial.

Thus the reconstruction threshold and denominator exponent are sharp even within the class of genuine Salem orders.

**The limitation of these examples is important:** their Salem numbers are large. They leave open a substantially stronger theorem for Salem numbers approaching one.

---

# 6. Consequences at the Dobrowolski scale

We can now connect the new arithmetic theorem to the earlier determinant argument.

Let
\[
H=\log n,\qquad h=\log H,
\]
and suppose
\[
L=\log\lambda\le C(h/H)^3.
\]

The earlier Gibbs lower bound implies a polynomial discriminant deficiency.

Indeed, write \(W_N\) for the rectangular Vandermonde matrix of the conjugates. Then
\[
W_N=W_nV_N.
\]

Hence
\[
D(N)=\log\det(W_NW_N^*)-\log|\operatorname{disc}F|.
\]

Hadamard gives
\[
D(N)\le n\log N+2NL-\log|\operatorname{disc}F|.
\]

Taking \(N\asymp nH/h\) and using the previously obtained lower bound \(D(N)\gg_C nH\), we obtain some \(\kappa=\kappa(C)>0\) such that
\[
\boxed{
|\operatorname{disc}F|
\le n^{(1-\kappa)n}.
}
\tag{402}
\]

This is substantially stronger than the bare discriminant upper bound.

## 6.1. Every nonzero codifferent element has polynomially large mass

For \(\beta\in A^\vee\setminus\{0\}\), write
\[
\beta=\frac{g(\lambda)}{F'(\lambda)}.
\]

Then
\[
|N\beta|\ge\frac1{|\operatorname{disc}F|}.
\]

By AM–GM,
\[
\sum_\sigma|\sigma\beta|
\ge n|\operatorname{disc}F|^{-1/n}.
\]

Thus (402) implies
\[
\boxed{
\min_{0\ne\beta\in A^\vee}
\sum_\sigma|\sigma\beta|
\ge n^\kappa.
}
\tag{403}
\]

This improves the previous logarithmic inverse-different obstruction to a polynomial obstruction in the specific regime where we are trying to improve Dobrowolski.

## 6.2. Even simultaneous fractional relaxation is expensive

Now allow
\[
0\ne\beta\in\bigcap_{i=1}^r A_{m_i}^\vee.
\]

Since \(F'(\lambda)\beta\) has denominator ideal \(\mathfrak d_\beta\), its norm is at least \(D_\beta^{-1}\).

Consequently
\[
\sum_\sigma|\sigma\beta|
\ge
n|\operatorname{disc}F|^{-1/n}D_\beta^{-1/n}.
\]

Theorem 1 yields
\[
\boxed{
\sum_\sigma|\sigma\beta|
\ge
n|\operatorname{disc}F|^{-1/n}
I_M^{-2/[n(2^r-1)]}.
}
\tag{404}
\]

Put
\[
\mu=n|\operatorname{disc}F|^{-1/n}.
\]

Since
\[
I_M^2
=\frac{|\operatorname{disc}F_M|}
{|\operatorname{disc}F|}
\le \mu^n e^{2(n-1)ML},
\]
we conclude that
\[
\boxed{
\sum_\sigma|\sigma\beta|
\ge
\mu^{\,1-1/(2^r-1)}
\exp\left(-\frac{2ML}{2^r-1}\right).
}
\tag{405}
\]

This is a useful quantitative form of the global compatibility theorem.

For example, when \(ML=O(1)\), the lower bounds become

| Number of coprime progression conditions | Lower bound, up to constants |
|---:|---:|
| 2 | \(\mu^{2/3}\) |
| 3 | \(\mu^{6/7}\) |
| 4 | \(\mu^{14/15}\) |
| 5 | \(\mu^{30/31}\) |

At the hypothetical Dobrowolski scale, \(\mu\ge n^\kappa\).

Thus even relaxing integrality to just a handful of independent progression orders leaves almost the entire polynomial obstruction intact.

The same conclusion passes to the totally real trace order through the relative trace map.

# 7. A second result — why direct conductor corrections fail

We also investigated the most natural attempt to manufacture short totally positive codifferent elements directly from the different generators.

Write
\[
R=\lambda+\lambda^{-1},\qquad
R_m=\lambda^m+\lambda^{-m},
\]
and let \(f_m\) be the trace polynomial of \(R_m\).

Put
\[
c_m=\frac{f_m'(R_m)}{f'(R)},
\qquad
U_m=\frac{\lambda^m-\lambda^{-m}}{\lambda-\lambda^{-1}}.
\]

The element
\[
\beta_m=\frac{U_mc_m}{f'(R)}
\]
belongs to the trace codifferent.

The attraction of this construction is that its interior signs can be corrected by choosing \(m\). Indeed, the unit-conjugate arguments of an irreducible Salem polynomial are rationally independent modulo \(2\pi\), after choosing one member of each conjugate pair. The sign patterns of the \(U_m\) therefore exhibit substantial freedom.

However, at the distinguished exterior embedding,
\[
\log f_m'(R_m)
=(d-1)mL+O(\sqrt d\log d),
\]
uniformly in the relevant ranges, by the smoothed potential estimate.

It follows that
\[
\log|\beta_m(R)|
\ge
(d-1)(m-2)L-O(\sqrt d\log d).
\]

Since Dobrowolski already gives
\[
dL\gg\sqrt d\log d,
\]
every \(m\ge3\) for which \(\beta_m\) is positive satisfies
\[
\boxed{
\operatorname{Tr}\beta_m
\ge \exp((1-o(1))dL).
}
\tag{406}
\]

For \(m=2\), positivity reduces to reflected interlacing between \(f(x)\) and \(f(-x)\). In that case the trace is bounded, so the earlier codifferent obstruction already excludes it along a hypothetical sequence approaching one.

The same exterior-growth argument applies to products of primitive conductor factors of total totient weight at least two.

This closes off a natural family of direct positive corrections. Their sign flexibility is genuine, but their exterior growth is prohibitive.

# 8. Where I think the genuine opportunity now lies

The new results change the arithmetic question.

Previously we were trying to construct an element of small mass in
\[
A^\vee=\frac1{F'(\lambda)}A.
\]

Theorem 1 gives a way to relax the problem while retaining a strong contradiction.

For example, fix two coprime integers \(p,q\). It would suffice, for an asymptotic improvement over Dobrowolski, to construct a nonzero element
\[
\beta\in
\frac1{F_p'(\lambda^p)}A_p
\cap
\frac1{F_q'(\lambda^q)}A_q
\]
such that
\[
\boxed{
\sum_\sigma|\sigma\beta|=n^{o(1)},
\qquad pqL=o(\log n).
}
\tag{407}
\]

By (405), this would contradict (402).

There is a particularly concrete reformulation. Define the integer moment sequence
\[
a_j=\operatorname{Tr}(\beta\lambda^j).
\]

We only need to arrange that
\[
a_{pj},a_{qj}\in\mathbb Z
\quad\text{for every }j,
\]
while keeping the total variation of the spectral coefficients subpolynomial.

The intermediate moments are allowed to be nonintegral.

The exact denominator amplification would then supply the missing global restriction.

This is a more flexible problem than constructing a bounded-level integral interlacer directly, although we have not established the necessary existence theorem.

---

## Assessment

I would distinguish three outcomes from this investigation.

- **Established arithmetic structure.** The exponential common-denominator theorem, the \(2^r\) reconstruction threshold, and their sharpness for genuine Salem orders.
- **New obstruction at the Dobrowolski scale.** Polynomially large signed codifferent mass survives simultaneous relaxation to several coprime progression orders.
- **Still missing.** A mechanism producing a small common codifferent element, or otherwise exploiting the unique exterior pair to contradict these arithmetic restrictions.

The result I would prioritize for a standalone write-up is Theorem 1, including the sharp binary-cube construction. It is an exact global arithmetic assertion independent of the earlier analytic conjectures. Its novelty and proof should receive a separate literature and correctness audit.

We have not closed the unrestricted Salem gap. The cloud executor is still unavailable, so these mathematical results have not been added to the repository.

---

## 611 · User

Continue with the multi-agent approach. Let us try to construct a small common codifferent element satisfying (407), exploiting the unique exterior pair and the simultaneous integrality of the two progression moment sequences.

---

## 612 · Assistant

I’ll split the search between explicit constructions, the two moment recurrences, and a check of whether relaxing to two progressions really gives us more room. I’ll also ask for an independent audit of the denominator theorem that makes (407) useful.

---

## 613 · Assistant

For steps \(2\) and an odd \(q\), we’ve identified the exact finite ring that controls the extra fractional elements. In some cases the two progressions give no extra freedom at all. I’m now testing whether the cases with extra freedom can yield a smaller element in the archimedean norm.

---

## 614 · Assistant

I found an explicit construction for an infinite Salem family approaching the plastic number from below. A factor modulo \(2\) gives a genuinely fractional element whose moments are integral on both the \(3\)- and \(5\)-progressions. I’m checking that the factor survives removal of the cyclotomic roots and that the total mass is \(O(\log n)\). This family stays away from \(1\), so the construction is a test of the method.

---

## 615 · Assistant

I checked the moment pattern exactly modulo \(2\) at four degrees. The nonintegral moments occur precisely at indices coprime to \(15\). I also found a second Salem family where the relaxation provably reduces the minimum mass by a factor asymptotic to a chosen parameter. Its exterior root grows with that parameter, which limits what it tells us near \(1\).

---

## 616 · Assistant

We have succeeded in constructing **genuinely fractional common codifferent elements satisfying (407) for an infinite family of Salem numbers below the plastic number**.

We also found a second family where the two-progression relaxation provably improves the minimum over the ordinary codifferent by an arbitrarily large factor.

Neither family approaches \(1\), so the unrestricted gap remains open. But these are positive constructions, and they establish that the relaxation we introduced is capable of producing genuinely smaller elements.

The multi-agent investigation also produced a quantitative theorem identifying when the relaxation is essentially equivalent to the original problem.

# 1. An explicit construction below the plastic number

Let
\[
A(z)=z^3-z-1,\qquad A^*(z)=1-z^2-z^3,
\]
and write \(\theta=1.324717957\ldots\) for the plastic number.

Consider the Salem construction
\[
P_k(z)=z^kA(z)-A^*(z),
\qquad k\equiv21\pmod{30}.
\tag{408}
\]

For sufficiently large \(k\), write
\[
P_k=Q_kF_k,
\]
where \(Q_k\) is the cyclotomic part and \(F_k\) is the irreducible Salem factor.

Its Salem number satisfies
\[
1<\lambda_k<\theta,\qquad \lambda_k\longrightarrow\theta.
\]

Put
\[
n=\deg F_k,\qquad
\mathcal O=\mathbb Z[\lambda_k],\qquad
\mathcal O_m=\mathbb Z[\lambda_k^m].
\]

### Theorem 1

There are explicitly constructible elements \(\beta_k\) such that

\[
\boxed{
\begin{aligned}
\beta_k&\in\mathcal O_3^\vee\cap\mathcal O_5^\vee,\\
\beta_k&\notin\mathcal O^\vee,\\
2\beta_k&\in\mathcal O^\vee,\\
\sum_\sigma|\sigma\beta_k|&=O(\log n).
\end{aligned}}
\tag{409}
\]

In particular, they satisfy the two requirements of (407):
\[
\sum_\sigma|\sigma\beta_k|=n^{o(1)},
\qquad
15\log\lambda_k=o(\log n).
\]

Moreover, the moment sequence has an exact fractional pattern:
\[
\boxed{
\operatorname{Tr}(\beta_k\lambda_k^j)
\equiv
\begin{cases}
0\pmod{\mathbb Z},&3\mid j\text{ or }5\mid j,\\[2mm]
\frac12\pmod{\mathbb Z},&(j,15)=1.
\end{cases}}
\tag{410}
\]

This is precisely the kind of simultaneous moment construction we wanted.

## 2. How the construction works

The arithmetic input is the following identity:
\[
P_6(z)=(z-1)\Phi_{30}(z).
\]

For \(k\equiv21\pmod{30}\), we have
\[
P_k(z)\equiv -2A^*(z)\pmod{\Phi_{30}(z)}.
\tag{411}
\]

Consequently,
\[
\Phi_{15}\mid\overline{P_k}
\qquad\text{over }\mathbb F_2,
\]
since \(\overline{\Phi_{30}}=\overline{\Phi_{15}}\).

The crucial point is that this modular factor survives removal of the cyclotomic factors.

### Step 1. The factor survives in the irreducible Salem polynomial

For odd \(k\), differentiation modulo \(2\) gives
\[
\overline{P_k}'(z)=z^{k-1}+z^2.
\]

At a primitive fifteenth root \(u\) in characteristic two,
\[
u^{k-1}+u^2=u^5+u^2\ne0.
\]

Hence \(\Phi_{15}\) occurs with multiplicity exactly one modulo \(2\).

The only characteristic-zero cyclotomic factors whose reductions could contain these primitive fifteenth roots have conductors \(15\cdot2^a\).

The cases \(a=0,1\) are excluded by (411) and the identity for \(P_6\). The cases \(a\ge2\) would produce multiplicity at least two modulo \(2\).

Therefore
\[
\boxed{\Phi_{15}\mid\overline{F_k}}
\tag{412}
\]
with multiplicity exactly one.

### Step 2. Construct the codifferent numerator

Perform ordinary integral polynomial division:
\[
F_k(z)=\Phi_{30}(z)H_k(z)+2R_k(z),
\qquad \deg R_k<8.
\]

Define
\[
\boxed{
\beta_k=
\frac{H_k(\lambda_k)\Phi_{30}'(\lambda_k)}
{2F_k'(\lambda_k)}.
}
\tag{413}
\]

Clearly \(2\beta_k\in\mathcal O^\vee\).

To determine its exact denominator, use the standard residue identity
\[
\operatorname{Tr}
\left(\frac{g(\lambda)}{F'(\lambda)}\right)
=[z^{n-1}](g\bmod F).
\]

Reduction modulo \(2\), together with (412), gives
\[
\operatorname{Tr}(2\beta_k\lambda_k^j)
\equiv
\sum_{\substack{u^{15}=1\\ \operatorname{ord}(u)=15}}u^j
\pmod2.
\]

The right side is the Ramanujan sum \(c_{15}(j)\) modulo \(2\).

Its values are
\[
c_{15}(j)=
\begin{cases}
1,&(j,15)=1,\\
-2,&(j,15)=3,\\
-4,&(j,15)=5,\\
8,&15\mid j.
\end{cases}
\]

This proves (410).

In particular, integrality holds on both required progressions, while the first moment is a half-integer.

### Step 3. Bound the archimedean mass

At each conjugate \(u\) of \(\lambda_k\), the defining equation gives
\[
H_k(u)=-\frac{2R_k(u)}{\Phi_{30}(u)}.
\]

Hence
\[
\beta_k(u)=
-\frac{R_k(u)}{F_k'(u)}
\frac{\Phi_{30}'(u)}{\Phi_{30}(u)}.
\tag{414}
\]

The logarithmic derivative decomposes into eight simple poles:
\[
\frac{\Phi_{30}'(z)}{\Phi_{30}(z)}
=\sum_{\substack{\zeta^{30}=1\\\operatorname{ord}(\zeta)=30}}
\frac1{z-\zeta}.
\]

The Salem construction supplies three useful uniform bounds.

- Its unit-circle roots have angular spacing comparable to \(1/k\).
- Every unit root \(u\) of \(P_k\) satisfies \(|P_k'(u)|\gg k\).
- The cyclotomic cofactors \(Q_k\) belong to a fixed finite set.

For the third assertion, if a root of unity \(\zeta\) satisfies \(P_k(\zeta)=0\), then \(A(\zeta)\) is a unit, because \(A\) and \(A^*\) have resultant of absolute value one. On the other hand,
\[
|\operatorname{Res}(A,\Phi_m)|
=\exp(\varphi(m)\log\theta+O(1)),
\]
so the possible conductors are bounded.

It follows that \(\deg F_k=k+O(1)\), that \(R_k\) has bounded coefficients, and that
\[
\frac1{|F_k'(u)|}\ll\frac1k.
\]

Equation (411) keeps the roots of \(P_k\) at distance \(\gg1/k\) from each primitive thirtieth root.

Thus
\[
\begin{aligned}
\sum_{|u|=1}|\beta_k(u)|
&\ll
\frac1k\sum_{\zeta}
\sum_{|u|=1}\frac1{|u-\zeta|}\\
&\ll
\frac1k\sum_{\zeta}\sum_{j=1}^k\frac{k}{j}\\
&\ll\log k.
\end{aligned}
\]

The exterior root and its reciprocal contribute \(O(1)\).

This establishes (409). \(\square\)

### Exact arithmetic checks

I checked the underlying polynomial division and the modular moment identity directly for four members of the family.

| \(k\) | \(\deg P_k\) | Remainder modulo \(\Phi_{30}\) | Fractional indices modulo 15 |
|---:|---:|---|---|
| 21 | 24 | \(2z^3+2z^2-2\) | \(1,2,4,7,8,11,13,14\) |
| 51 | 54 | Same | Same |
| 81 | 84 | Same | Same |
| 111 | 114 | Same | Same |

These checks were performed on \(P_k\) before cyclotomic removal. The argument in Step 1 justifies the transfer to its irreducible Salem factor.

---

# 3. The general construction behind this example

The important part of the preceding theorem is that the numerator was manufactured using a modular polynomial factor.

It suggests the following more general framework.

Suppose that, for a prime \(\ell\), we have
\[
F=GH+\ell R
\]
with \(G,H,R\in\mathbb Z[z]\), \(G\) monic, and \(\overline G\) squarefree.

Set
\[
\boxed{
\beta_G=
\frac{H(\lambda)G'(\lambda)}
{\ell F'(\lambda)}.
}
\tag{415}
\]

Then
\[
\operatorname{Tr}(\ell\beta_G\lambda^j)
\equiv
\sum_{\overline G(u)=0}u^j
\pmod\ell.
\tag{416}
\]

Thus, whenever the modular root set of \(G\) has zero power sums on the two prescribed progressions, we obtain
\[
\beta_G\in A_p^\vee\cap A_q^\vee.
\]

Furthermore, its exact archimedean mass is
\[
\boxed{
\|\beta_G\|_1
=
\sum_{F(u)=0}
\frac{|R(u)|}{|F'(u)|}
\left|\frac{G'(u)}{G(u)}\right|.
}
\tag{417}
\]

This is an explicit construction exploiting three ingredients simultaneously:

- the global different generator;
- a finite-field factor of \(F\);
- controlled archimedean behavior of the lifted factor and its remainder.

The last ingredient is the difficult one for general Salem polynomials.

There is also a totally real version. Writing \(F(z)=z^d f(z+z^{-1})\), replace \(\Phi_{30}\) by its real cyclotomic trace polynomial \(\Psi_{30}\). If
\[
f=\Psi_{30}h+2r,
\]
then
\[
\beta^+=
\frac{h(R)\Psi_{30}'(R)}{2f'(R)}
\]
has integral trace moments on the third and fifth Chebyshev progressions. The same argument gives the logarithmic mass bound for the family above.

So the construction does not rely on leaving the totally real setting.

# 4. Does the relaxation actually improve the minimum?

The previous construction establishes existence but does not establish that the ordinary codifferent lacks an equally small element.

We can answer that separate question with another family.

For integers \(a\ge3\) and \(n\) divisible by \(6\), consider
\[
F_{n,a}(z)=z^n-az^{n-1}-az+1.
\tag{418}
\]

For sufficiently large \(n\), this is a Salem polynomial. Its exterior root satisfies
\[
\lambda_{n,a}\longrightarrow a.
\]

There are no cyclotomic factors. Indeed, a cyclotomic root would imply
\[
2\cos(d\theta)=2a\cos((d-1)\theta),
\qquad n=2d.
\]

Every conjugate of the algebraic integer \(2\cos((d-1)\theta)\) would have absolute value at most \(2/a<1\). This forces it to vanish, which is incompatible with the simultaneous vanishing of the adjacent cosine.

Define
\[
s_A=\min_{0\ne\beta\in A^\vee}\|\beta\|_1,
\qquad
s_{2,3}=\min_{0\ne\beta\in A_2^\vee\cap A_3^\vee}\|\beta\|_1.
\]

### Theorem 2

For this family,
\[
\boxed{
s_A\ge\frac1{a+1},
\qquad
s_{2,3}\le\frac{1+o(1)}{a(a-1)}.
}
\tag{419}
\]

Indeed,
\[
\beta=\frac{\lambda^6}{aF_{n,a}'(\lambda)}
\tag{420}
\]
is an explicit common codifferent element.

The key congruence is
\[
F_{n,a}(z)\equiv z^n+1\pmod a.
\]

The coefficient-of-\(z^{n-1}\) residue identity shows that its only possible nonintegral moments have indices
\[
j\equiv-7\pmod n.
\]

None of these is divisible by \(2\) or \(3\).

On the unit circle,
\[
|F_{n,a}'(u)|\ge(n-3)(a-1),
\]
and the two real contributions in (420) are negligible as \(n\to\infty\).

This gives the upper bound in (419).

For the lower bound on \(s_A\), suppose that
\[
\beta\in A^\vee,\qquad
\|\beta\|_1<\frac1{a+1}.
\]

Write \(t_j=\operatorname{Tr}(\beta\lambda^j)\in\mathbb Z\).

For \(0\le j\le n-2\), every unit conjugate satisfies
\[
|u^j(u-a)|\le a+1.
\]

At the exterior embedding,
\[
\lambda^{n-1}(\lambda-a)=a\lambda-1,
\]
so
\[
\lambda^j|\lambda-a|<a
\qquad(0\le j\le n-2).
\]

The reciprocal embedding satisfies the same required bound.

Consequently
\[
|t_{j+1}-at_j|<1.
\]

These are integers, hence all vanish. Since \(|t_0|<1\), we obtain
\[
t_0=t_1=\cdots=t_{n-1}=0.
\]

Nondegeneracy of the trace pairing forces \(\beta=0\), a contradiction.

We conclude that
\[
\frac{s_A}{s_{2,3}}
\ge(1-o(1))\frac{a(a-1)}{a+1}.
\]

This grows without bound with \(a\).

In fact, the congruence relations in this family also imply
\[
aA\subseteq A_2+A_3,
\]
so the improvement factor is at most \(a\). Hence the construction is asymptotically optimal as \(a\to\infty\).

**This proves that simultaneous progression integrality can genuinely reduce the minimum by an unbounded factor.**

The problem is that this particular improvement comes from a large exterior root.

---

# 5. A reverse theorem exploiting the unique exterior pair

Another agent found an important result in the opposite direction.

Let
\[
M=pq,\qquad
B=A_p+A_q,
\]
and suppose \(\beta\in B^\vee\).

Define
\[
h_\beta=
\left|
\frac{A_M\beta+A^\vee}{A^\vee}
\right|.
\]

This is the size of the additive orbit of \(\beta\) under multiplication by the entire progression order \(A_M\), measured modulo the original codifferent.

It can be substantially larger than its scalar denominator.

### Theorem 3 — reverse transfer

Provided \(\log h_\beta\le n-3\), one has
\[
\boxed{
s_A\ll e^{ML}\sqrt{1+\log h_\beta}\,\|\beta\|_1.
}
\tag{421}
\]

### Proof

Choose integer polynomials
\[
P(z)=\sum_{j=0}^{t-1}c_jz^j,
\qquad |c_j|\le K,
\]
with independent centered coefficients.

For every unit-circle conjugate \(u\),
\[
\mathbb E|P(u^M)|\ll K\sqrt t.
\]

The reciprocal real embedding satisfies the same bound.

Consequently, a positive proportion of these polynomials satisfy
\[
\sum_{\sigma\ne\sigma_\lambda}
|\sigma(\beta)P(\sigma(\lambda)^M)|
\ll K\sqrt t\,\|\beta\|_1.
\]

Partition these good polynomials according to

1. their residue class \(P(\lambda^M)\beta\bmod A^\vee\);
2. a unit-length interval containing \(P(\lambda^M)\).

There are at most
\[
O(h_\beta Kt e^{tML})
\]
classes.

Choose \(K\asymp e^{ML+4}\) and \(t\asymp1+\log h_\beta\). There are then more good polynomials than classes.

Subtract two polynomials in the same class. Their difference \(Q\) satisfies
\[
Q(\lambda^M)\beta\in A^\vee,\qquad
|Q(\lambda^M)|\le1.
\]

Its degree is below \(n\), so \(Q(\lambda^M)\ne0\).

The weighted unit-circle estimate gives (421). \(\square\)

### Consequence

If
\[
pqL=o(\log n)
\]
and
\[
\log h_\beta=n^{o(1)},
\]
then a solution of (407) immediately produces a solution of the original signed codifferent problem:
\[
s_A=n^{o(1)}.
\]

Thus a successful construction could proceed through small orbits. A genuinely different mechanism involving large orbits would have to overcome the denominator amplification from the preceding round.

# 6. A stronger denominator theorem

The previous amplification theorem can itself be strengthened.

For \(r\) pairwise coprime progressions, let
\[
h_\beta=
\left|
\frac{A_M\beta+A^\vee}{A^\vee}
\right|,
\qquad M=\prod_i m_i.
\]

The result is
\[
\boxed{
h_\beta^{2^r}\mid D_\beta,\qquad
h_\beta^{\binom{2^r}{2}}\mid I_M.
}
\tag{422}
\]

Previously the same statement was obtained for the scalar denominator \(b(\beta)\).

The improvement matters because an element can have denominator two while its orbit has exponentially many residue classes.

The proof uses the finite ring
\[
\mathcal R=A/\mathfrak d_\beta
\]
with the perfect pairing
\[
(x,y)\longmapsto
\operatorname{Tr}(\beta xy)\pmod{\mathbb Z}.
\]

Filter this ring by the images of the \(2^r\) complementary progression orders. Every successive quotient is a faithful module over the image of \(A_M\).

A finite monogenic ring has cardinality dividing the cardinality of every faithful finite module over it. Applying this to each quotient supplies all \(2^r\) factors of \(h_\beta\).

For two progressions this gives
\[
h_\beta^6\mid I_{pq}.
\]

The earlier mixed conductor divisibility can also be proved directly by an integral polynomial identity, without the lengthy local analysis. This is worth incorporating into the eventual write-up.

---

# 7. What remains for the unrestricted problem

The construction in (415) suggests a more concrete arithmetic objective.

Let \(G\) be a monic integral polynomial satisfying
\[
F=GH+\ell R
\]
and suppose its modular root sums vanish on the desired progressions.

Then we need to establish
\[
\boxed{
\sum_{F(u)=0}
\frac{|R(u)|}{|F'(u)|}
\left|\frac{G'(u)}{G(u)}\right|
=n^{o(1)}.
}
\tag{423}
\]

For our plastic-limit family this is achieved using \(G=\Phi_{30}\).

The difficulty for the unrestricted problem is that neither of the following has been established:

- Every sufficiently small Salem number admits a suitable modular factor with useful vanishing moments.
- Such a factor has an integral lift with sufficiently controlled remainder and archimedean values.

In fact, the first condition can fail for general Salem orders. For instance, if
\[
A_p+A_q=A,
\]
there is no genuinely fractional element for those progressions.

The new theorem on the actual need for a fractional element is therefore important. A possible proof must handle both the case where the progression relaxation provides additional elements and the case where the ordinary codifferent is already forced.

## My recommendation

I would concentrate the next investigation on **constructing the modular factor and its integral lift simultaneously**, allowing the progression steps and the modulus to vary with \(F\).

The specific advantage of this approach is that we now have an explicit formula, a nontrivial infinite Salem family on which it works, and an exact expression for the quantity that has to be bounded.

I would also investigate whether the residue numerator
\[
H(z)G'(z)
\]
can be replaced by an optimized linear combination of several such numerators, exploiting cancellation at precisely those embeddings with exceptionally small derivatives.

That would use the arithmetic freedom of the codifferent to address the inverse-derivative obstruction directly.

**The unrestricted gap has not been proved.** The positive constructions above establish that the proposed mechanism works in genuine Salem orders, including an infinite family below the plastic number. Extending it to a hypothetical sequence approaching one remains the central difficulty.

The modular polynomial checks were executed directly in this session. The cloud workspace remains unavailable, so the complete mathematical write-up has not been added to the repository.

---

## 617 · User

Continue with the multi-agent approach. Let us try to construct the modular factor and its integral lift simultaneously, exploiting cancellation between several residue numerators to prove (423) and close the unrestricted Salem gap.

---

## 618 · Assistant

I’ll split the work between finding modular factors, optimizing their lifts, and testing whether cancellation can actually reduce the mass in (423). I’ll also check the earlier construction for any hidden dependence on the choice of lift.

---

## 619 · Assistant

The agents found a way to test cancellation across many primes at once. I’m checking the resulting bound against an explicit Salem family, where we can tell whether a small lift really uses both progressions.

---

## 620 · Assistant

I found a signed combination of four residue numerators modulo 239. Each one fails the progression tests on its own. Together they pass both tests, and the lift has mass \(O(\log n)\). The family tends to the plastic number, so I’m checking which parts of the construction could survive as \(\lambda\) tends to 1.

---

## 621 · Assistant

The four lifts can be chosen so their large derivative terms cancel exactly over \(\mathbb Z[z]\). This removes the need to add a separate codifferent correction. I’m now checking the coefficient construction and how much freedom it leaves to minimize the mass.

---

## 622 · Assistant

I checked the polynomial identities with exact arithmetic at five degrees from 180 to 1,138. The combined numerator stayed small even when individual lifts had coefficients above 500,000. I also found a restriction for the unrestricted problem that applies even when the four-term construction is replaced by arbitrarily many signed terms.

---

## 623 · Assistant

The general calculation separates two issues. Signed lifts can reach every representative of a modular class once one auxiliary prime is allowed. At the Dobrowolski scale, a small representative would still need a large contribution from residue roots of high order. I’m checking the precise threshold and the assumptions behind it.

---

## 624 · Assistant

We obtained a genuine simultaneous construction. **Four individually inadmissible modular factors can be lifted so that their derivative numerators cancel exactly over \(\mathbb Z[z]\).** The resulting common codifferent element has mass \(O(\log n)\) on an infinite family of irreducible Salem polynomials.

There are also two general results which substantially delimit the unrestricted problem.

| Result | Scope |
|---|---|
| Exact four-term cancellation | An infinite Salem family, with genuinely fractional witnesses |
| Complete freedom to adjust integral lifts | Every Salem polynomial, allowing one auxiliary prime |
| Exclusion of low-order and sufficiently dense modular supports | Unrestricted, at the Dobrowolski scale |

The unrestricted Salem gap remains open. The construction identifies where the arithmetic difficulty actually lies.

## 1. Simultaneous construction of the factors and lifts

Write
\[
F(z)=z^n+f_1z^{n-1}+\cdots,\qquad
A=\mathbb Z[\lambda],\qquad A_p=\mathbb Z[\lambda^p].
\]

Recall the construction from (415). Given a monic polynomial \(G\) and a prime \(\ell\), write its Euclidean division as
\[
F=GH+\ell R,\qquad \deg R<\deg G.
\]
The associated element is
\[
\beta_G=\frac{H(\lambda)G'(\lambda)}
{\ell F'(\lambda)}.
\]

We now choose several such divisions simultaneously.

### Theorem 1 — Exact cancellation

Suppose \(t_1,\ldots,t_s\) are integer representatives of distinct roots of \(F\bmod\ell\). Let \(c_i\in\{1,-1\}\) satisfy
\[
\sum_i c_i=0,\qquad
\gcd_{i>1}(t_i-t_1)=1.
\]

Define
\[
\overline S=\sum_i c_i\frac{\overline F}{z-\bar t_i}
\quad\text{over }\mathbb F_\ell.
\]

Choose **any** integral lift \(S\) of this polynomial subject to the three leading coefficient conditions
\[
\begin{aligned}
[z^{n-1}]S&=0,\\
[z^{n-2}]S&=\sum_i c_it_i,\\
[z^{n-3}]S&=\sum_i c_it_i(f_1+t_i).
\end{aligned}
\]

Then there exist monic integral \(G_i\) of degree \(n-1\), with Euclidean quotients \(H_i=z-t_i\), for which
\[
\boxed{\displaystyle
\sum_i c_i\beta_{G_i}
=-\frac{S(\lambda)}{\ell F'(\lambda)}.
}\tag{424}
\]

In particular, every lower coefficient of the combined numerator can be chosen independently within its prescribed residue class.

**Proof.** We impose the two polynomial identities
\[
\sum_i c_iG_i=S,\qquad
\sum_i c_it_iG_i=zS.
\tag{425}
\]

Modulo \(\ell\), these hold because \(\sum c_i=0\). The leading coefficients are compatible precisely by the three conditions above.

For each remaining coefficient, the integral correction problem is governed by the matrix
\[
\begin{pmatrix}
c_1&\cdots&c_s\\
c_1t_1&\cdots&c_st_s
\end{pmatrix}.
\]
Its maximal minors have gcd one. Thus it maps \(\mathbb Z^s\) onto \(\mathbb Z^2\), and we can make the corrections coefficient by coefficient.

Equations (425) give
\[
\sum_i c_i(z-t_i)G_i=0.
\]
Differentiating yields
\[
\sum_i c_i(z-t_i)G_i'=-S,
\]
which proves (424). ∎

This resolves a difficulty in the earlier construction. The large derivatives of the modular factors need never be estimated separately.

## 2. A genuinely fractional infinite family

Take
\[
P_k(z)=z^k(z^3-z-1)-(1-z^2-z^3)
\]
and its Salem factor \(F_k\), with
\[
k\equiv186\pmod{238}.
\]

The corresponding Salem numbers approach the plastic number.

For this family, I found the following exact rectangle modulo \(239\).

| Residue \(t\) | Sign | \(t^7\bmod239\) | \(t^{17}\bmod239\) |
|---:|---:|---:|---:|
| 126 | \(+1\) | 73 | 229 |
| 184 | \(+1\) | 203 | 215 |
| 209 | \(-1\) | 203 | 229 |
| 231 | \(-1\) | 73 | 215 |

All four are roots of \(P_k\bmod239\), of multiplicative order \(238\).

They survive the removal of cyclotomic factors. Indeed, any cyclotomic factor containing one of these residues would also contain every primitive order-\(238\) residue upon reduction. But \(7\) has order \(238\) and
\[
P_k(7)\equiv3\pmod{239}.
\]

The signed rectangle gives
\[
\sum_i c_it_i^{7j}
=\sum_i c_it_i^{17j}=0\pmod{239}
\]
for every integer \(j\), while
\[
\sum_i c_it_i\equiv109\ne0\pmod{239}.
\]

Consequently the element from (424) satisfies
\[
\boxed{
\beta_k\in A_7^\vee\cap A_{17}^\vee
\setminus A^\vee.
}\tag{426}
\]

The fractional part is essential here. Each of the four individual factors fails the progression tests.

### Choosing particularly small combined coefficients

Use the integer lifts
\[
(t_1,t_2,t_3,t_4)=(604,1379,926,1187).
\]

These have the useful properties
\[
\sum c_it_i=-130,\qquad
\sum c_it_i^2=12.
\]

Thus the prescribed top coefficients of \(S\) are simply
\[
0,\quad -130,\quad 12-130f_1.
\]

Choose every remaining coefficient in the centered interval \([-119,119]\).

I verified the construction using exact integer polynomial arithmetic at five degrees.

| \(k\) | Salem degree \(n\) | Largest absolute coefficient among the four \(G_i\) | Combined mass, numerical |
|---:|---:|---:|---:|
| 186 | 180 | 532,757 | 4.2052 |
| 424 | 420 | 628,888 | 5.1270 |
| 662 | 660 | 692,738 | 6.1477 |
| 900 | 902 | 615,996 | 5.7871 |
| 1138 | 1138 | 670,487 | 7.7957 |

All five polynomial cancellation identities hold exactly. The mass column uses numerical evaluation.

### Theorem 2 — The combined mass is logarithmic

For this construction,
\[
\boxed{\displaystyle
\left\|\sum_{i=1}^{4}c_i\beta_{G_i}\right\|_1
=O(\log n).
}\tag{427}
\]

**Proof.** Write \(P_k=F_kQ_k\). The cyclotomic factors \(Q_k\) belong to a fixed finite collection.

For completeness, this follows because a torsion zero \(\zeta\) of \(P_k\) forces \(A(\zeta)\) to be a unit, where \(A=z^3-z-1\). The polynomials \(A,A^*\) have resultant of absolute value one. On the other hand,
\[
\log|\operatorname{Res}(A,\Phi_m)|
=\varphi(m)\log\theta+O(1),
\]
where \(\theta\) is the plastic number. Hence the conductors are bounded.

Over \(\mathbb F_{239}\), away from a bounded number of endpoint coefficients, the coefficients of \(S\) are periodic with a bounded period \(M\). This follows by expanding the fixed rational functions
\[
-\frac{A^*(z)}{Q_k(z)(z-t_i)}
\]
at zero.

Centered lifting preserves that periodicity. Therefore
\[
|S(u)|\ll\min\left(n,\frac1{|1-u^M|}\right),
\qquad |u|=1.
\]

The unit conjugates of the Salem factor are separated by \(\gg 1/n\), and
\[
|F_k'(u)|\gg n.
\]
Both estimates follow from the argument derivative of \(z^kA/A^*\).

Summing over the unit conjugates gives a harmonic sum,
\[
\sum_{|u|=1}\frac{|S(u)|}{239|F_k'(u)|}
\ll\log n.
\]

The two real conjugates contribute \(O(1)\), completing the proof. ∎

Thus we have achieved the signed version of the mass target in (423) on an infinite family. The limitation is that this family has \(\lambda_k\to1.324717\ldots\), whereas the unrestricted problem requires control as \(\lambda\to1\).

## 3. A general theorem on the freedom of integral lifting

One of the other agents obtained a useful structural result which I checked.

**Theorem 3.** For every Salem polynomial \(F\), there exists an auxiliary prime \(r\) such that signed integer combinations of Euclidean residue numerators at \(r\), with zero combined fractional part, generate the entire ordinary codifferent \(A^\vee\).

Consequently, once a modular class has been constructed, **every representative of that class can be obtained through exact signed Euclidean lifts**, allowing this auxiliary prime.

Here is the proof.

Choose a prime \(r\) for which \(F\bmod r\) has two distinct nonzero roots. Such a prime exists by Schur's theorem applied to values of \(F\), together with reciprocity, after excluding primes dividing \(F(1)F(-1)\operatorname{disc}F\).

Take
\[
H=z-t,\qquad G=\left\lfloor\frac{F}{z-t}\right\rfloor.
\]

Replacing \(G\) by \(G+rz^j\), for \(1\le j\le n-3\), changes the numerator after division by \(r\) by
\[
j(z-t)z^{j-1}.
\]

Using different integer lifts of the two modular roots, whose differences generate \(\mathbb Z\), we generate
\[
jz^{j-1},\qquad jz^j.
\]

Consecutive integers are coprime. Hence all monomials through degree \(n-4\) are generated, together with \((n-3)z^{n-3}\).

Next, replacing \(t\) by \(t+r\) and recomputing \(G\) changes the two leading surviving coefficients by
\[
-1,\qquad -f_1-2t-r.
\]

Differences between these moves generate \(2z^{n-3}\) modulo lower terms. Since \(n\) is even, \(n-3\) is odd, which gives \(z^{n-3}\) and then \(z^{n-2}\).

Finally, a linear modular factor provides a monic numerator of degree \(n-1\) after multiplication by \(r\).

We have therefore generated every integral numerator of degree below \(n\). ∎

This settles the algebraic lifting question quite broadly. The outstanding problem is quantitative. We need a modular class whose shortest representative is sufficiently small.

## 4. An unrestricted obstruction to the construction

Here the investigation produced a less optimistic but important result.

Put
\[
H=\log n,\qquad h=\log H,\qquad
L=\log\lambda,\qquad
\mu=\frac{n}{|\operatorname{disc}F|^{1/n}}.
\]

For each prime \(\ell\) and integer \(m\) coprime to \(\ell\), let
\[
b_{\ell,m}
=\#\{u:\overline F(u)=0,\ \operatorname{ord}(u)=m\},
\qquad
\delta_{\ell,m}=\frac{b_{\ell,m}}{\varphi(m)}.
\]

These count distinct residue roots.

### Theorem 4 — Dense modular supports have insufficient denominator

Suppose
\[
L\le C\left(\frac hH\right)^3.
\]

Then, for an absolute sufficiently large \(C_0\),
\[
\boxed{\displaystyle
\sum_{\delta_{\ell,m}\ge C_0h^2/H^2}
b_{\ell,m}\delta_{\ell,m}\log\ell
\ll_C\frac{nh^2}{H}.
}\tag{428}
\]

**Proof.** Choose the primes \(r\) in
\[
[X,2X],\qquad X=\frac{H^2}{h},
\]
and let their number be \(K\asymp H^2/h^2\).

Let \(F_r\) denote the minimal polynomial of \(\lambda^r\). The Vandermonde determinant on the combined roots of the \(F_r\) gives
\[
\sum_{r<s}\log|\operatorname{Res}(F_r,F_s)|
\le
\frac{nK}{2}\log(nK)+nKL\sum_r r
\ll_C nKH.
\tag{429}
\]

Now fix \(\ell,m\), and let \(U\) denote the corresponding set of \(b=b_{\ell,m}\) residue roots.

For all selected primes \(r\nmid m\), the sets \(U^r\) have size \(b\) inside a universe of size \(\varphi(m)\).

If \(\delta=b/\varphi(m)\ge4/K\), then \(\varphi(m)\le nK\), so only \(o(K)\) of the selected primes divide \(m\).

Cauchy–Schwarz therefore gives
\[
\sum_{r<s}|U^r\cap U^s|\gg K^2 b\delta.
\]

Each common residue root contributes at least one factor of \(\ell\) to the corresponding resultant. Distinct orders give disjoint contributions.

Summing and applying (429) proves (428). ∎

### Consequence for arbitrary signed cancellation

Define the denominator index
\[
D_\beta=[A:\{a\in A:a\beta\in A^\vee\}].
\]

The norm inequality gives
\[
\|\beta\|_1\ge\mu D_\beta^{-1/n}.
\tag{430}
\]

For combinations of the derivative numerators under consideration, the logarithm of this denominator index is at most the sum of \(b_{\ell,m}\log\ell\) over the supported residue orders.

Indeed, the modular functionals are weighted evaluations at residue roots. Each distinct supported root contributes at most one dimension, including when \(\overline F\) has repeated roots.

Consequently, if every supported order satisfies \(\delta_{\ell,m}\ge\eta\), then
\[
\boxed{\displaystyle
\|\beta\|_1\ge
\mu\exp\left(-O_C\left(\frac{h^2}{\eta H}\right)\right).
}\tag{431}
\]

This permits arbitrary signed combinations and arbitrary ordinary codifferent corrections.

For complete cyclotomic residue supports, \(\eta=1\), giving
\[
\|\beta\|_1\ge(1-o(1))\mu.
\]

At the hypothetical Dobrowolski scale, the discriminant deficiency gives \(\mu\ge n^{\kappa_C}\) for some \(\kappa_C>0\). One can also derive this directly by giving the roots of \(F\) multiplicity \(\lfloor H/h\rfloor\) in a confluent Vandermonde determinant and adjoining the \(F_r\) for primes \(r\asymp aH^2/h\), with \(a>0\) sufficiently small.

Thus even unlimited cancellation among complete cyclotomic modular factors cannot provide the proposed subpolynomial mass.

## 5. The residue orders must also be very large

There is a second, independent restriction.

Write
\[
B_m=\sum_\ell b_{\ell,m}\log\ell,\qquad
D_j=|\operatorname{Res}(F,z^j-1)|.
\]

Reduction modulo primes gives
\[
\log D_j\ge\sum_{m\mid j}B_m.
\]

Fejér positivity applied to the logarithmic expansion of the unit conjugates yields
\[
\sum_{j<X}\left(1-\frac jX\right)\log D_j
\le
\frac{LX^2}{6}+\frac n2\log X+O(n).
\]

For \(Y\le X/2\), each \(m\le Y\) occurs with total weight \(\gg X/Y\). Choosing \(X\asymp\sqrt{nH/L}\) gives
\[
\boxed{\displaystyle
\sum_{m\le Y}B_m\ll Y\sqrt{nLH}.
}\tag{432}
\]

In particular, supports confined to orders
\[
m=o\left(\sqrt{\frac{n\log n}{L}}\right)
\]
have logarithmic denominator \(o(n\log n)\).

At the Dobrowolski scale, this forces any successful construction to use orders at least comparable to
\[
\frac{\sqrt n\,(\log n)^2}
{(\log\log n)^{3/2}}.
\]

Our order-\(238\) construction illustrates exactly why the fixed-period mechanism cannot simply be transplanted to the unrestricted case.

## 6. Where this leaves the unrestricted problem

The most useful outcome is the combination of (424), (428) and (432).

We now know that a successful modular construction at the hypothetical Dobrowolski scale would require all three properties simultaneously.

1. **Genuine signed cancellation.** The individual modular functionals may fail the progression conditions, while their sum satisfies them.
2. **Large multiplicative orders.** A substantial fraction of the denominator contribution must come from orders at least \(c\sqrt{n\log n/L}\).
3. **Sparse occupancy of primitive roots.** Those orders must typically satisfy
   \[
   \frac{b_{\ell,m}}{\varphi(m)}
   \ll_C\frac{(\log\log n)^2}{(\log n)^2}.
   \]

The new lifting theorem removes the need to keep searching for algebraic tricks to combine Euclidean numerators. We have complete freedom to realize representatives once an appropriate modular class is available.

**My recommendation is to concentrate on the large-order, sparse-support case exclusively.** The next meaningful question is whether the unique exterior pair forces an unusually short representative for a signed residue rectangle of this kind. Further optimization of fixed-period constructions cannot resolve the unrestricted problem.

I have not proved that such a representative exists, or improved Dobrowolski asymptotically. The cloud workspace was unavailable during this round, so the exact computations were performed in the available JavaScript runtime and no repository files were changed.

---

## 625 · User

Go ahead with you recommendation.

---

## 626 · Assistant

I’ll split the work across three questions. Can the Salem signature force a large-order rectangle, can its lift be short, and can we prove that the proposed mechanism fails? I’ll also check the previous bounds against the repository.

---

## 627 · Assistant

The workspace failed to start, so I’ll use the cloud runtime skill to check whether the repository is reachable. The mathematical work can continue independently.

---

## 628 · Assistant

We found an infinite family with residue orders tending to infinity and lifts of bounded mass. That rules out a general claim that high order alone makes the lifts expensive. I’m checking how the denominator grows and whether the same mechanism can work when the Salem numbers approach 1.

---

## 629 · Assistant

The new family has a particularly simple certificate. Its denominator is a Fibonacci number, and the fractional moments vanish on multiples of both 2 and 3. I get a limiting mass of about \(0.7818\). I’m checking that formula numerically and verifying that the high-order residues survive removal of the cyclotomic factors.

---

## 630 · Assistant

I found a stronger lift by cancelling the common factor \(z-1\) before taking traces. Its limiting mass drops to \(0.51230\), and a separate argument gives a lower bound of \(0.52\) for every nonzero ordinary codifferent element in this family. This proves that the two progression conditions can give a strict advantage even after optimizing over all ordinary lifts.

---

## 631 · Assistant

The exact trace checks passed through degree 1,212. I also found a restriction that applies to any lift with periodic fractional moments. It explains why these examples succeed at a fixed Salem limit and why a candidate near 1 would need a much longer period.

---

## 632 · Assistant

We have a substantially better result this round. **The large-order, sparse-support construction works on an infinite family, and it strictly improves upon the minimum of the entire ordinary codifferent.**

This answers a question that had remained unresolved throughout the modular lifting investigation. The additional freedom obtained by requiring integrality on two progressions can genuinely reduce the minimum mass, even after optimizing over all ordinary codifferent elements.

We also obtained a stronger obstruction for the unrestricted problem. It shows precisely why the new construction still falls short of resolving the Salem gap.

## 1. Main result

Write
\[
A=\mathbb Z[\lambda],\qquad A_j=\mathbb Z[\lambda^j],
\qquad S(\beta)=\sum_\sigma|\sigma(\beta)|.
\]

Define
\[
s_1(\lambda)=\min_{0\ne\beta\in A^\vee}S(\beta),
\]
and
\[
s_{p,q}(\lambda)=
\min_{0\ne\beta\in A_p^\vee\cap A_q^\vee}S(\beta).
\]

**Theorem.** There is an infinite sequence of Salem numbers \(\lambda_K\), of degrees \(n=12K\), and explicit elements
\[
\beta_K\in A_2^\vee\cap A_3^\vee\setminus A^\vee
\]
satisfying
\[
\boxed{
\begin{aligned}
S(\beta_K)&\longrightarrow\frac{\log5}{\pi}
=0.5122999987\ldots,\\
s_1(\lambda_K)&>0.52
\quad\text{for all sufficiently large }K.
\end{aligned}}
\tag{433}
\]

Moreover, the scalar denominator of \(\beta_K\) is the Fibonacci number \(\operatorname{Fib}_{2K}\), and its denominator ideal has index
\[
D_{\beta_K}=\operatorname{Fib}_{2K}^{12}.
\]

For prime \(K\to\infty\), the supporting modular roots have multiplicative orders tending to infinity and occupy a proportion \(O(1/n)\) of the corresponding primitive roots.

In particular,
\[
\boxed{
s_{2,3}(\lambda_K)<s_1(\lambda_K).
}
\]

The limitation is that \(\lambda_K\) approaches \(1.983861396\ldots\), a Pisot number.

## 2. The construction

Take
\[
A(z)=z^7-2z^6+z-1,
\]
with reciprocal polynomial \(A^*\), and put
\[
G(z)=z^{12}+3z^6+1.
\]

The essential identity is
\[
\boxed{A(z)-z^6A^*(z)=(z-1)G(z).}
\tag{434}
\]

Set
\[
k=12K-6,\qquad
P_K(z)=z^kA(z)-A^*(z).
\]

The polynomial \(A\) is Pisot. Indeed, on the circle,
\[
|z-2|^2-|z-1|^2=3-2\cos t>0.
\]
Rouché's theorem applied to
\[
A(z)=z^6(z-2)+(z-1)
\]
gives six interior roots and one exterior root.

The usual Boyd construction gives the Salem polynomial
\[
F_K(z)=\frac{P_K(z)}{z-1},
\qquad \deg F_K=12K
\]
for sufficiently large \(K\).

I checked the cyclotomic removal explicitly. To make that check exhaustive, a torsion zero \(\zeta\) of order \(v\) implies
\[
|\operatorname{Res}(A,\Phi_v)|
\le |\operatorname{Res}(A,A^*)|.
\]
The six interior roots of \(A\) have moduli at most \((2/3)^{1/6}\). The cyclotomic resultant formula consequently bounds \(\varphi(v)\le260\). Exact polynomial division over all 508 possible conductors gives the following possibilities for \(\Phi_v\mid z^kA-A^*\).

| \(v\) | Necessary \(k\bmod v\) |
|---:|---:|
| 1 | 0 |
| 2 | 1 |
| 4 | 3 |
| 10 | 5 |
| 12 | 7 |

Since \(k=12K-6\) is even, only \(v=1\) survives.

### The Fibonacci denominator

Put \(y=z^6\). Modulo \(G\),
\[
y+y^{-1}=-3.
\]

Consequently
\[
y^K-y^{-K}=D_K(y-y^{-1}),
\]
where
\[
D_K=(-1)^{K-1}\operatorname{Fib}_{2K}.
\]

By (434),
\[
\begin{aligned}
P_K(z)
&\equiv (z^{12K-6}-z^{-6})A(z)\\
&=z^{6K-6}(y^K-y^{-K})A(z)
\pmod G.
\end{aligned}
\]

Cancelling the factor \(z-1\) gives the exact integral identity
\[
F_K=G N_K+D_K R_K,
\tag{435}
\]
where
\[
R_K=z^{6K-12}(1+z+\cdots+z^{11})A(z)
\]
and \(N_K\in\mathbb Z[z]\).

Here the factor and the integral lift have been constructed simultaneously.

Define
\[
\boxed{
\beta_K=
\frac{N_K(\lambda_K)}{D_K F_K'(\lambda_K)}
=
-\frac{R_K(\lambda_K)}
{G(\lambda_K)F_K'(\lambda_K)}.
}
\tag{436}
\]

The first expression controls the arithmetic. The second controls the Archimedean mass.

## 3. Exact simultaneous progression integrality

The standard trace-coefficient identity gives
\[
D_K\operatorname{Tr}(\beta_K\lambda_K^j)
=
[z^{n-1}](z^jN_K\bmod F_K).
\]

Reducing (435) modulo \(D_K\), and using that \(G,N_K\) are monic, yields
\[
\boxed{
D_K\operatorname{Tr}(\beta_K\lambda_K^j)
\equiv[z^{11}](z^j\bmod G)
\pmod{D_K}.
}
\tag{437}
\]

Because \(G\) is a polynomial in \(z^6\), the right side vanishes unless
\[
j\equiv5\pmod6.
\]

In particular it vanishes whenever \(2\mid j\) or \(3\mid j\).

However, at \(j=11\), the coefficient is exactly one. Hence
\[
\beta_K\in A_2^\vee\cap A_3^\vee,
\qquad
\operatorname{Tr}(\beta_K\lambda_K^{11})=\frac1{D_K}.
\]

This proves genuine fractionality and the exact scalar denominator.

Furthermore, the annihilator of the fractional class is
\[
\{a\in A:a\beta_K\in A^\vee\}
=(D_K,G(\lambda_K)).
\]
Indeed, modulo \(D_K\), the condition is precisely that \(G\) divides the polynomial representing \(a\).

Therefore
\[
D_{\beta_K}=|D_K|^{12}.
\]

In particular, writing \(\theta=(3+\sqrt5)/2\),
\[
\frac{\log D_{\beta_K}}{n}\longrightarrow
\log\theta=0.96242365\ldots.
\]

The denominator index grows exponentially in the degree, while the mass stays bounded.

## 4. These really are large-order, sparse modular supports

Let \(K>5\) be prime and let \(\ell\mid D_K\).

The roots \(u\) of \(\bar G\) satisfy
\[
(u^6)^K=(u^6)^{-K}.
\]

The orders of \(u^6\) are \(K\) or \(2K\). The exceptional characteristics \(2,3,5\) do not divide \(D_K\) for these \(K\).

Consequently
\[
K\le\operatorname{ord}(u)\le12K.
\]

Moreover, for any such order \(r\), all order-\(r\) roots of \(\overline F_K\) must satisfy \(\bar G(u)=0\). This follows from
\[
z^6P_K=(z^{12K}-1)A+(z-1)G.
\]

There are at most twelve of them, so
\[
\boxed{
\delta_{\ell,r}
=\frac{\#\{u:\overline F_K(u)=0,\ \operatorname{ord}(u)=r\}}
{\varphi(r)}
\le\frac{12}{K-1}.
}
\tag{438}
\]

Thus this family escapes the dense modular-support obstruction (428).

It also escapes the earlier fixed-period limitation of the order-\(238\) example.

## 5. Computing the mass

Let \(u=e^{it}\) be a unit conjugate of \(\lambda_K\).

The Boyd derivative identity gives
\[
|P_K'(u)|
=|A(u)|(k+O(1)),
\]
uniformly on the circle.

Using (436) and \(P_K=(z-1)F_K\), we obtain
\[
|\sigma_u(\beta_K)|
=
\frac{2|\sin6t|}
{(3+2\cos6t)(k+O(1))}.
\]

The two real embeddings contribute exponentially little, owing to the centered exponent \(6K-12\) in \(R_K\).

The unit conjugates are asymptotically uniformly distributed. Hence
\[
\begin{aligned}
S(\beta_K)
&\longrightarrow
\frac1{2\pi}\int_0^{2\pi}
\frac{2|\sin t|}{3+2\cos t}\,dt\\
&=\boxed{\frac{\log5}{\pi}}.
\end{aligned}
\]

The numerical convergence is quite rapid.

| Degree | Scalar denominator | Unit-circle mass |
|---:|---:|---:|
| 84 | 377 | 0.5120350 |
| 132 | 17,711 | 0.5123352 |
| 156 | 121,393 | 0.5123500 |
| 204 | 5,702,887 | 0.5123476 |
| 372 | 4,052,739,537,881 | 0.5123223 |
| 732 | 26 digits | 0.5123070 |
| 1,212 | 42 digits | 0.5123027 |
| 6,036 | 210 digits | 0.5123001 |

I separately verified (435) and the progression congruences using exact integer arithmetic through degree 1,212.

## 6. Proving that this beats the ordinary codifferent

This is important because otherwise the fractional construction might merely reproduce a witness already available in \(A^\vee\).

**Lemma.** For every Salem number with
\[
0.503\le\lambda^{-1}\le0.505,
\]
every nonzero \(\beta\in A^\vee\) satisfies
\[
S(\beta)>0.52.
\]

**Proof.** Suppose \(S\le0.52\). Write \(s=\lambda^{-1}\) and
\[
t_i=\operatorname{Tr}(\beta\lambda^i)\in\mathbb Z.
\]

Then \(t_0=0\). Choose the least \(j\ge1\) with either \(t_j\) or \(t_{-j}\) nonzero. After inversion and a sign change, assume \(t_j\ge1\).

Write \(c=|\sigma_\lambda\beta|\). The exterior contribution gives
\[
c\ge\frac{(1-S)s^j}{1-s^j}.
\]

Consider the circle filter
\[
V(w)=\frac{s-w}{1-sw}\frac{1-aw^{-1}}{1-aw}
=\sum_{i\ge-1}v_iw^i.
\]
It has modulus one on the circle and vanishes at \(s\).

Truncate at \(i<2j\) and pair with the integer moments. By the minimality of \(j\), only two terms survive:
\[
v_0t_j+v_{-1}t_{j+1}.
\]

For \(j=1,\ldots,4\), take \(a=0\). Put
\[
T=(1+s)s^{2j-1},\qquad C=s^{3j-1}.
\]
The truncated filter gives
\[
s\le(1+T)S-(1+T-C)c.
\]
The upper bounds for the right side over the stated range of \(s\) are respectively
\[
0.187,\quad0.433,\quad0.473,\quad0.494,
\]
all below \(s\).

For \(j\ge5\), choose the better sign of \(a=\pm1/5\). The surviving expression has absolute value at least
\[
s\left(\frac{24}{25}t_j+
\frac15\left|(s^{-1}-s)t_j-t_{j+1}\right|\right).
\]

If \(t_j\ge2\) this exceeds \(0.96\). If \(t_j=1\), integrality of \(t_{j+1}\) makes it greater than \(0.5306\).

On the other hand, the geometric expansion gives
\[
|v_i|\le2.6s^i,
\]
so the omitted tail is at most \(2.6s^{2j}/(1-s)\). The truncated filter is bounded by one at both real embeddings for \(j\ge5\). Its pairing is therefore at most
\[
0.52\left(1+\frac{2.6s^{2j}}{1-s}\right)
<0.523.
\]
This is a contradiction. ∎

Since the Pisot limit of our construction has reciprocal \(0.50406747\ldots\), the lemma establishes (433).

**The progression construction has demonstrably produced something inaccessible to the ordinary codifferent.**

## 7. What this tells us about the unrestricted problem

There is a stronger obstruction than the previous order cutoff (432) when the fractional moments share a common period.

### Theorem 5 — Period versus mass

Suppose
\[
\operatorname{Tr}(\beta\lambda^{j+T})
\equiv\operatorname{Tr}(\beta\lambda^j)\pmod1
\]
for every integer \(j\).

Then
\[
\boxed{
S(\beta)\ge
\frac{\mu}{2}\exp\left(-\frac{TL}{n}\right),
\qquad
\mu=\frac{n}{|\operatorname{disc}F|^{1/n}}.
}
\tag{439}
\]

**Proof.** The periodicity condition is exactly
\[
(\lambda^T-1)\beta\in A^\vee.
\]
Thus
\[
D_\beta\le|N(\lambda^T-1)|
\le2^{n-2}e^{TL}.
\]
Apply the denominator inequality
\[
S(\beta)\ge\mu D_\beta^{-1/n}.
\]
∎

At the hypothetical Dobrowolski scale,
\[
L\le C\left(\frac{\log\log n}{\log n}\right)^3,
\]
the discriminant deficiency established previously gives \(\mu\ge n^{\kappa_C}\).

Therefore every subpolynomial-mass witness must satisfy
\[
\boxed{
T\ge(\kappa_C-o(1))\frac{n\log n}{L}.
}
\tag{440}
\]

In particular,
\[
T\gg_C
\frac{n(\log n)^4}{(\log\log n)^3}.
\]

This is substantially stronger than the previous square-root threshold for a single residue orbit.

Our new construction has period dividing \(12K=n\). Its exponential denominator is sufficient at a fixed Pisot limit, and insufficient for the unrestricted problem.

## 8. My assessment and recommendation

The multi-agent investigation has now established three distinct facts.

- **Cancellation works.** The simultaneous modular factor and integral lift can produce a bounded-mass element.
- **It has a genuine arithmetic advantage.** The resulting mass can beat the global ordinary codifferent minimum.
- **Linear periods are insufficient near the Dobrowolski scale.** Even large, sparse residue orders proportional to the degree cannot supply the necessary denominator.

The most promising remaining question is whether one can replace the fixed quadratic recurrence
\[
y^2+3y+1
\]
underlying (435) by a varying recurrence whose modular periods are superlinear in the Salem degree, while retaining the centered numerator and bounded circle integral.

More explicitly, I would attack the existence of integral decompositions
\[
F=G N+D R,
\]
where \(G\) is supported on powers divisible by \(pq\), satisfying simultaneously
\[
\begin{aligned}
\deg G\cdot\log D&\gg n\log n,\\
\operatorname{period}(G\bmod D)&\gg n\log n/L,\\
\sum_{F(u)=0}\frac{|R(u)|}{|G(u)F'(u)|}&=n^{o(1)}.
\end{aligned}
\]

The new example supplies a concrete model for all three quantities and shows exactly which scales must change.

I regard the strict separation in (433) as the most encouraging development in this direction so far. It gives a reason to continue investigating the progression codifferent. It does not yet improve Dobrowolski asymptotically or establish the unrestricted Salem gap.

The cloud environment failed to start again. All computations reported above were performed in the available JavaScript runtime, and no repository files were changed.

---

## 633 · User

Continue with the multi-agent approach. Let us try to construct the varying recurrence with sufficiently large modular periods and denominators while retaining the bounded mass, and see whether we can close the unrestricted Salem gap.

---

## 634 · Assistant

I’ll split the work between constructing varying recurrences, checking the denominator and mass together, and looking for an obstruction that would rule out the proposed construction. I’ll also check whether the workspace is available for recording the proofs and computations.

---

## 635 · Assistant

The agents found a construction with superlinear periods and a separate bound that limits how large its denominator can be. I’m checking both. The workspace is still offline, so I’ll run the exact computations in the available JavaScript runtime.

---

## 636 · Assistant

The construction now gives a period at least quadratic in the degree. It can also reach the requested denominator scale, but only when the Salem number grows. I found a general inequality explaining that tradeoff, including for sums of lifts with overlapping denominators.

---

## 637 · Assistant

The exact checks passed for the trace congruences and denominator formula through degree 378. I also found a way to remove the lift from a possible gap criterion. It uses the increase in the discriminant when we replace a Salem number by a power. I’m checking the quantifiers, since the argument needs to work at every step.

---

## 638 · Assistant

I independently checked the sixth-power index by computing its change-of-basis determinant. It matches the predicted formula in all seven cases tested. The power argument also checks out and gives a weaker sufficient condition for the gap involving only the resultant of the even and odd parts of \(F\). That lower bound remains unproved.

---

## 639 · Assistant

We obtained a construction with **quadratic or longer modular periods, exponentially growing denominators and bounded mass**. By varying a parameter, it even achieves the proposed \(n\log n\) logarithmic denominator target, with mass tending to zero.

However, we also proved a general obstruction. It explains why these three properties cannot coexist within this recurrence construction when \(\lambda\) approaches 1.

The most promising development for the unrestricted problem is a separate argument using repeated powering. It removes the short-lift requirement entirely from a new sufficient criterion for the Salem gap.

## 1. Main results

Write \(n=\deg F\), \(L=\log\lambda\), \(A=\mathbb Z[\lambda]\), and
\[
D_\beta=[A:\{a\in A:a\beta\in A^\vee\}].
\]

The multi-agent investigation produced four results.

| Question | Result |
|---|---|
| Can the modular period substantially exceed the degree? | Yes, we construct periods \(\gg n^2\). |
| Can the denominator index reach \(\exp(cn\log n)\) while the mass stays bounded? | Yes, with growing Salem height. |
| Can this same recurrence mechanism achieve that scale for bounded Salem height? | No, by a general index inequality proved below. |
| Can we replace the construction problem with a weaker arithmetic question? | Yes, by accumulating discriminant gains across powers. |

The distinction concerning height is decisive.

## 2. A new varying recurrence

Choose integers
\[
T\ge12,\qquad K\ge2,\qquad 5\nmid K.
\]

Put
\[
y=z^6,\qquad
A_T(z)=z(y-3)+1-Ty
\]
and
\[
P_{K,T}(z)=z^{12K}A_T(z)-A_T^*(z).
\]

The polynomial
\[
F_{K,T}(z)=\frac{P_{K,T}(z)}{z-1}
\]
is an irreducible Salem polynomial of degree
\[
n=12K+6.
\]

Its Salem root satisfies
\[
T<\lambda_{K,T}<T+1.
\]

Indeed, \(A_T\) is Pisot by Rouché's theorem, comparing \(z^6(z-T)\) with \(1-3z\).

For cyclotomic removal, a torsion zero \(\zeta\) of \(P_{K,T}\) must satisfy
\[
\zeta^{12K+5}=1.
\]
Otherwise the dominant term
\[
-T(z^{12K+6}-z)
\]
cannot be cancelled at every conjugate of \(\zeta\), since the remaining coefficient mass is at most 10.

Substitution then gives
\[
(\zeta-\zeta^6)
\bigl(\zeta^7+1-3(\zeta+\zeta^6)\bigr)=0.
\]
The second factor is impossible by taking conjugates and using the norm of \(1+\zeta^5\). The first forces \(\zeta^5=1\), hence \(\zeta=1\) because \(5\nmid K\).

### The auxiliary polynomial

Set
\[
\boxed{G_T(z)=z^{12}-(T+3)z^6+1.}
\tag{441}
\]

Let \(\theta>1\) satisfy
\[
\theta+\theta^{-1}=T+3.
\]

Define the integer recurrence
\[
D_K=(\theta-3)\theta^K+
(\theta^{-1}-3)\theta^{-K}.
\]

Equivalently,
\[
D_0=T-3,\qquad
D_1=(T+3)^2-3(T+3)-2,
\]
and
\[
D_{K+2}=(T+3)D_{K+1}-D_K.
\]

Modulo \(G_T\), we have the two simultaneous factorizations
\[
A_T=(z-y)(y-3),
\]
\[
A_T^*=(z-y)(y-T).
\]

It follows that
\[
\boxed{
F_{K,T}=G_TN_K+D_KR_K,
}
\tag{442}
\]
where
\[
R_K=z^{6K}\frac{z-z^6}{z-1}
=-z^{6K+1}(1+z+\cdots+z^4)
\]
and \(N_K\) is integral and monic.

This is precisely the desired construction of a modular factor and its integral lift.

The corresponding witness
\[
\beta_0=\frac{N_K(\lambda)}{D_KF'(\lambda)}
=-\frac{R_K(\lambda)}{G_T(\lambda)F'(\lambda)}
\]
belongs to
\[
A_2^\vee\cap A_3^\vee.
\]

Its fractional moments are supported on \(j\equiv5\pmod6\), as in the previous Fibonacci construction.

## 3. The modular period is genuinely superlinear

This is where the new recurrence differs substantially from the previous one.

In the quadratic ring \(\mathbb Z[\theta]\), we have
\[
(\theta-3)\theta^{2K}\equiv\theta-T\pmod{D_K}.
\]

Define
\[
u=\frac{\theta-T}{\theta-3}.
\]

Then \(u\) has norm one and
\[
\operatorname{Tr}(u)=2+\frac{(T-3)^2}{3T-1}.
\]

For \(T\ge12\), this trace is nonintegral. In particular, \(u\) is not an algebraic unit.

This prevents the modular relation from collapsing to a fixed power identity.

**Theorem.** The multiplicative order \(J\) of \(\theta\bmod D_K\) satisfies
\[
\boxed{J\gg K^2}
\tag{443}
\]
with an absolute implied constant.

**Proof.** Write
\[
J=2Kq+r,\qquad |r|\le K.
\]

Then
\[
E=(\theta-T)^q\theta^r-(\theta-3)^q
\]
is divisible by \(D_K\) in \(\mathbb Z[\theta]\).

It is nonzero, since otherwise \(u^q\theta^r=1\), contradicting the nonunit property.

Consequently
\[
D_K^2\le |N(E)|
\le4(\theta-3)^{2q}\theta^{|r|}.
\]

But \(D_K\ge\theta^K\). Taking logarithms gives \(q\gg K\), and hence \(J\gg K^2\). ∎

The fractional period of \(\beta_0\) is \(6J\). We have therefore escaped the linear-period obstruction of the earlier construction.

## 4. A stronger lift that uses the entire available denominator

There is a further improvement. We can replace the original lift by a generator associated with the entire common denominator ideal.

Write
\[
\begin{aligned}
B(y)&=y^{2K}(y-3)-y+T,\\
C(y)&=y^{2K}(1-Ty)-1+3y,\\
U(y)&=\frac{B(y)+C(y)}{y-1},\\
V(z)&=1+z+\cdots+z^5.
\end{aligned}
\]

Then, exactly,
\[
F(z)=B(z^6)+V(z)U(z^6).
\tag{444}
\]

Consider
\[
\boxed{
\beta=
\frac{\lambda^{6K}}
{U(\lambda^6)F'(\lambda)}.
}
\tag{445}
\]

### Progression integrality

For \(j=6a+b\), \(0\le b<6\), reduce \(y^{a+K}\) modulo the monic polynomial \(B\):
\[
y^{a+K}=r(y)+B(y)w(y).
\]

By Bézout, write
\[
r=uU+vB,
\]
with
\[
\deg u\le2K,\qquad \deg v\le2K-1.
\]

Using \(B(\lambda^6)=-V(\lambda)U(\lambda^6)\), we get
\[
\frac{\lambda^j\lambda^{6K}}{U(\lambda^6)}
=
\lambda^b\bigl(u-vV-wV\bigr).
\]

The \(wV\) term contributes an integer to the trace after division by \(F'(\lambda)\). The \(vV\) term has degree below \(n-1\). The remaining term can reach degree \(n-1\) only when \(b=5\).

Therefore
\[
\operatorname{Tr}(\beta\lambda^j)\in\mathbb Z
\qquad(j\not\equiv5\bmod6).
\]

In particular,
\[
\beta\in A_2^\vee\cap A_3^\vee.
\]

### Exact denominator index

The annihilator ideal of this \(\beta\) is \(U(\lambda^6)A\). Thus
\[
D_\beta=|\operatorname{Res}(B,U)|^6.
\]

The identity
\[
(y-3)C-(1-Ty)B
=(3-T)(y^2-(T+3)y+1)
\]
allows the resultant to be evaluated explicitly.

The answer is
\[
\boxed{
D_\beta=(T-3)^{6(2K-1)}D_K^{12}.
}
\tag{446}
\]

This improves the previous denominator \(D_K^{12}\) by another exponential factor.

The fractional period remains at least \(6J\), because the quotient by this annihilator maps onto the quadratic recurrence quotient in Section 3.

### Mass

At a unit conjugate \(z=e^{it}\), we have
\[
|\sigma_z(\beta)|
=
\frac{2|\sin3t|}
{(T-3)(T+3-2\cos6t)(12K+O(1))}.
\]

The centered exponent \(6K\) makes the two real contributions exponentially small.

Consequently, for fixed \(T\),
\[
\lim_{K\to\infty}S(\beta)
=
\frac{2}{\pi(T-3)\sqrt{T+5}}
\operatorname{arctanh}\left(\frac2{\sqrt{T+5}}\right).
\]

In particular, as both parameters grow,
\[
\boxed{
S(\beta)\sim\frac4{\pi T^2}.
}
\tag{447}
\]

### Numerical verification

I checked the polynomial identities, resultant formula and trace congruences using exact integer arithmetic on examples through degree 1,218.

| Degree | \(T\) | Digits in \(D_\beta\) | Numerical unit-circle mass |
|---:|---:|---:|---:|
| 30 | 12 | 59 | 0.00899888 |
| 78 | 12 | 161 | 0.00907690 |
| 138 | 12 | 289 | 0.00908311 |
| 162 | 13 | 351 | 0.00767940 |
| 210 | 17 | 507 | 0.00441554 |
| 378 | 31 | 1,118 | 0.00131329 |
| 1,218 | 101 | 4,871 | 0.00012415 |

At degree 12,018, the numerical value of \(T^2S(\beta)\), ignoring the negligible real contributions, was approximately \(1.27241\), compared with \(4/\pi=1.27324\ldots\).

## 5. We have attained the requested scales, except for height

Take \(T=\lfloor K^a\rfloor\) for any fixed \(a>0\).

The preceding results give
\[
\begin{aligned}
\log D_\beta&\sim 2a\,n\log n,\\
\operatorname{period}(\beta)&\gg n^2,\\
S(\beta)&\asymp n^{-2a}.
\end{aligned}
\]

Moreover, the improvement over the ordinary codifferent grows without bound.

Indeed, every nonzero \(\gamma\in A_p^\vee\) satisfies
\[
S(\gamma)\ge\frac1{1+\lambda^p}.
\]

To prove this, choose the first nonzero integer moment
\[
t_j=\operatorname{Tr}(\gamma\lambda^{pj}).
\]
If \(j>0\), subtract \(\lambda^pt_{j-1}=0\). The exterior contribution cancels, leaving
\[
1\le |t_j|\le(1+\lambda^p)S(\gamma).
\]

Hence our construction satisfies
\[
s_1(\lambda)\ge(1+o(1))T^{-1},
\]
whereas
\[
s_{2,3}(\lambda)\le
\left(\frac4\pi+o(1)\right)T^{-2}.
\]

The new witness is within a factor \(4/\pi+o(1)\) of the universal lower bound for the progression minimum.

Unfortunately,
\[
\log\lambda\sim a\log n.
\]

We now have a proof that this growth in height is inherent in the proposed denominator mechanism.

---

## 6. General obstruction for varying recurrences

I consider this the most consequential result of the investigation.

Let \(F\) be an arbitrary Salem polynomial of degree \(n\). Fix \(m\ge3\), and decompose
\[
F(z)=\sum_{j=0}^{m-1}z^jF_j(z^m).
\]

Define
\[
\mathcal C_m=\mathbb Z[y]/(F_0,\ldots,F_{m-1}),
\qquad
D_m^*=|\mathcal C_m|^m
\]
and
\[
I_m=[\mathbb Z[\lambda]:\mathbb Z[\lambda^m]].
\]

**Theorem.**
\[
\boxed{
(D_m^*)^{m-1}\mid I_m^2.
}
\tag{448}
\]

Furthermore, every combination of integral lifts arising from modular recurrences
\[
F=H(z^m)N+D R
\]
has denominator index dividing \(D_m^*\). This includes overlapping moduli, repeated modular factors and arbitrary ordinary codifferent corrections.

### Proof

Let
\[
\mathfrak J=(F_0(\lambda^m),\ldots,F_{m-1}(\lambda^m))A.
\]

Then
\[
[A:\mathfrak J]=|\mathcal C_m|^m.
\]

For every nontrivial \(m\)-th root of unity \(\zeta\), consider
\[
T_\zeta(z)=\frac{F(z)-F(\zeta z)}{1-\zeta}.
\]

Its decomposition gives
\[
T_\zeta(\lambda)
=
\sum_{j=0}^{m-1}
(1+\zeta+\cdots+\zeta^{j-1})
\lambda^jF_j(\lambda^m).
\]

Therefore multiplication by \(T_\zeta(\lambda)\) has image inside the extension of \(\mathfrak J\). Its determinant is divisible by \(D_m^*\) in \(\mathbb Z[\zeta]\).

Multiplying over all \(\zeta\ne1\) gives
\[
(D_m^*)^{m-1}
\mid
\prod_{\zeta^m=1,\ \zeta\ne1}
N(T_\zeta(\lambda)).
\]

The product on the right, up to sign, is exactly
\[
\prod_{i<j}
\left(\frac{\alpha_i^m-\alpha_j^m}
{\alpha_i-\alpha_j}\right)^2
=I_m^2.
\]

Finally, if \(F=H(z^m)N+D R\), each \(F_j\) belongs to the ideal \((H,D)\). Hence \(\mathfrak J\) annihilates the corresponding fractional class, and likewise any sum of such classes. ∎

### Consequence for the Salem problem

Combining (448) with
\[
|\operatorname{disc}F_m|
=I_m^2|\operatorname{disc}F|
\]
and the norm lower bound
\[
S(\beta)^n\ge
\frac{n^n}{|\operatorname{disc}F|D_\beta}
\]
gives the universal inequality
\[
\boxed{
(m-2)\frac{\log D_\beta}{n}
\le 2mL+\log S(\beta).
}
\tag{449}
\]

Thus for **every** \(m\ge3\), even one growing with the degree,
\[
L=o(1),\quad S(\beta)=n^{o(1)}
\quad\Longrightarrow\quad
\log D_\beta=o(n\log n).
\]

This rules out forcing the original \(n\log n\) denominator target through these recurrences while retaining small mass at a hypothetical small Salem number.

The divisibility estimate is particularly sharp. For our constructed family,
\[
I_6^2=D_\beta^5(T-3)^{20}.
\]
I verified this independently by computing the determinant of the change of power basis at seven degrees between 30 and 162.

## 7. A new route toward the unrestricted gap

The denominator obstruction suggests using the discriminant gain directly, eliminating the need to construct a short lift.

Put
\[
t=\log(1/L),\qquad H=\log n.
\]

**Theorem — Iterated discriminant criterion.**

Suppose there exists an absolute \(c>0\) such that every sufficiently small Salem number admits an integer
\[
2\le m\le e^{t/2}
\]
satisfying
\[
\boxed{
2\log I_m
\ge
c\,nH\frac{\log m}{t\log t}.
}
\tag{450}
\]

Then the unrestricted Salem gap holds.

**Proof.** Replace \(\lambda\) successively by \(\lambda^m\).

The degree remains unchanged. Each step decreases \(t\) by \(\log m\) and increases the logarithmic discriminant by \(2\log I_m\).

Since the new \(t\) is at least half the old one, condition (450) gives a discriminant increase of at least
\[
c' nH\int_{t-\log m}^{t}\frac{ds}{s\log s}.
\]

Iterate until \(t\) falls below a sufficiently large fixed threshold. The total increase is at least
\[
c'nH\bigl(\log\log t_{\rm initial}-O(1)\bigr).
\]

But the final discriminant satisfies the Hadamard bound
\[
\log|\operatorname{disc}F_{\rm final}|
\le n(H+2).
\]

As \(t_{\rm initial}\to\infty\), these bounds contradict each other. ∎

This is an important relaxation. We no longer require a large denominator and a short Archimedean lift simultaneously.

### An especially simple arithmetic target

Write
\[
F(z)=E(z^2)+zO(z^2).
\]

Projecting \(\mathbb Z[z]\) onto its odd part gives
\[
\mathbb Z[\lambda]/\mathbb Z[\lambda^2]
\cong\mathbb Z[y]/(E,O)
\]
as additive groups. Consequently
\[
I_2=|\operatorname{Res}(E,O)|.
\]

It therefore suffices to prove
\[
\boxed{
\log|\operatorname{Res}(E,O)|
\ge
c\,\frac{n\log n}
{\log(1/L)\,\log\log(1/L)}
}
\tag{451}
\]
for every sufficiently small Salem number.

This involves only the even and odd parts of the original polynomial.

No modular factor needs to be selected. No candidate codifferent element needs to be constructed. No bound on a lifted numerator is required.

## 8. My assessment

We have established that the varying recurrence idea is mathematically viable, including the superlinear period, large denominator and strong cancellation. We have also discovered a precise obstruction to obtaining these properties simultaneously near 1.

**I recommend moving the main effort to (450)–(451).** The discriminant accumulation argument offers an unbounded reduction in the required arithmetic gain. It also permits different progression indices at successive steps and can aggregate contributions across unrelated primes.

The central unresolved question is now whether the Salem signature forces sufficient growth of the power-order indices. I have not proved that lower bound, and the unrestricted Salem gap remains open.

The cloud workspace was still unavailable. I performed the independent exact arithmetic and numerical checks in the available JavaScript runtime. No repository files were changed.

---

## 640 · User

Go ahead with the recommendation.

---

## 641 · Assistant

I’ll attack the power-index criterion from both sides. I’ll look for a lower bound using the Salem signature and test whether small-index examples expose a flaw in the proposed argument. I’ll also check whether the workspace is available to record the results.

---

## 642 · Assistant

The workspace is still offline. We found an infinite family approaching the plastic number with \(I_2=1\), so squaring can preserve the entire order even at high degree. I’m checking how many other powers can stay small simultaneously and what this says about the criterion near 1.

---

## 643 · Assistant

I found a way to strengthen the argument when the polynomial has repeated roots modulo a prime. Comparing a whole sequence of prime powers lets each pair contribute to the discriminant estimate. I’m checking how much this improves the bound and what happens when the reductions are squarefree.

---

## 644 · Assistant

The prime-power calculation gives a conditional improvement over Dobrowolski when enough roots coalesce modulo a fixed prime. I also found a sharp contrast in the plastic-number family. The indices through power 6 can all stay small along one subsequence, while the seventh-power index grows exponentially. I’m verifying the exact identities behind that comparison.

---

## 645 · Assistant

An exact check found a smaller test case. At \(\lambda=1.1883681475\ldots\), both \(I_2\) and \(I_3\) equal 1. I have a short Bézout identity certifying \(I_2=1\). This limits where the proposed lower bound could start, while leaving its asymptotic form open.

---

## 646 · Assistant

I checked the new local bound against the degree-18 example. Modulo 2 its roots are distinct, but raising them to the 73rd power groups them into triples. The measured valuations of the cross-resultants rise from 18 to 54 and from 36 to 108, exactly as the argument predicts.

---

## 647 · Assistant

We obtained a stronger result than the original power-index estimate in one substantial arithmetic regime. **Simultaneously considering all the powers in a Frobenius sequence gives an asymptotic improvement over Dobrowolski for sufficiently concentrated reductions modulo a fixed prime.**

We also found some surprisingly strong counterexamples to natural approaches toward (451).

The unrestricted gap remains open. The new results separate a regime where the power-index approach works from one where an additional arithmetic argument is essential.

## 1. Main result — amplifying the power-index argument

Let \(F\) be a Salem polynomial of degree \(n\), and put
\[
L=\log\lambda,\qquad H=\log n,\qquad h_0=\log H.
\]

Fix a prime \(p\). Write the reduction of \(F\) over \(\overline{\mathbb F}_p\) as
\[
\overline F(X)=\prod_u(X-u)^{e_u}.
\]

For any positive integer \(h\), define
\[
V_h=\frac1n\sum_u e_u\min(e_u,h).
\]

This measures the average multiplicity experienced by a root, truncated at \(h\).

For example, a squarefree reduction gives \(V_h=1\). If a proportion \(\eta\) of the roots, counted with multiplicity, belongs to factors of multiplicity at least \(h\), then \(V_h\ge\eta h\).

**Theorem.** For every fixed prime \(p\),
\[
\boxed{
L\gg_p
\frac{V_h}{h}
\left(1+\sqrt{\frac{H}{V_h}}\right)
\exp\left(-\frac{\pi}{2}
\sqrt{\frac{H\log p}{V_h}}\right).
}
\tag{452}
\]

The constant is effective.

The stronger version replaces \(H\) by the actual discriminant deficiency
\[
E=\max\left(1,\log n-\frac1n\log|\operatorname{disc}F|\right).
\]

### Consequence 1 — A uniform gap in a ramified regime

Suppose that, for a fixed prime \(p\), a positive proportion of the roots of \(\overline F\) belong to factors of multiplicity at least \(c\log n\), with \(c>0\) fixed.

Then
\[
\boxed{\log\lambda\ge c'>0.}
\]

The lower bound is independent of the degree.

### Consequence 2 — An asymptotic improvement over Dobrowolski

Suppose
\[
V_h\ge\gamma\frac{\log n}{(\log\log n)^2},
\qquad h=O(V_h).
\]

Then (452) gives
\[
L\gg
(\log\log n)
(\log n)^{-\frac{\pi}{2}\sqrt{\log p/\gamma}}.
\]

This improves asymptotically on the Dobrowolski order whenever
\[
\boxed{\gamma>\frac{\pi^2\log p}{36}.}
\tag{453}
\]

For the first few primes, the thresholds are

| \(p\) | Threshold for \(\gamma\) |
|---:|---:|
| 2 | 0.19003 |
| 3 | 0.30119 |
| 5 | 0.44123 |
| 7 | 0.53347 |

Consequently, a hypothetical sequence satisfying
\[
L=O\left(\left(\frac{\log\log n}{\log n}\right)^3\right)
\]
necessarily satisfies
\[
\boxed{
V_h\le
\left(\frac{\pi^2\log p}{36}+o(1)\right)
\frac{\log n}{(\log\log n)^2}
}
\tag{454}
\]
for every fixed \(p\) and every cutoff \(h=O(\log n/(\log\log n)^2)\).

This is a restriction on the actual arithmetic of any potential counterexample.

## 2. Proof of the amplification theorem

The main improvement comes from using the pairwise interactions between different powers of \(\lambda\).

Previously, the power-index argument examined
\[
I_m=[\mathbb Z[\lambda]:\mathbb Z[\lambda^m]]
\]
one exponent at a time.

We now use the entire collection
\[
\lambda^{p^a},\lambda^{p^{a+1}},\ldots,
\lambda^{p^{a+J-1}}
\]
simultaneously.

### Step 1. Persistence of modular collisions

Normalize the \(p\)-adic valuation by \(v_p(p)=1\).

If \(\alpha\) is a root of \(F\) reducing to \(u\), and \(\widetilde u\) is its Teichmüller lift, then
\[
v_p(\alpha-\widetilde u)\ge\frac1{e_u}.
\]

This follows by expanding \(F(\widetilde u+X)\). All coefficients below degree \(e_u\) vanish modulo \(p\).

Furthermore, for \(p\)-adic units \(x,y\),
\[
v_p(x^p-y^p)\ge
\min\{p\,v_p(x-y),1+v_p(x-y)\}.
\]

Choose \(a=\lceil\log_p h\rceil\). Iteration gives
\[
v_p\left(\alpha^{p^{a+i-1}}
-\widetilde u^{p^{a+i-1}}\right)
\ge i\min\left(1,\frac{h}{e_u}\right).
\]

Frobenius permutes the residue roots while preserving multiplicities.

Therefore, if \(F_r\) denotes the minimal polynomial of \(\lambda^r\), for \(i<j\) we obtain
\[
\boxed{
v_p\left(
\operatorname{Res}
(F_{p^{a+i-1}},F_{p^{a+j-1}})
\right)
\ge nV_h\,i.
}
\tag{455}
\]

The factor \(V_h\) comes from counting all \(e_u^2\) pairs between corresponding clusters.

The analogous direct power-index inequality is
\[
2\log I_{p^{a+j}}
\ge n(V_h-1)j\log p.
\]

The cross-resultants in (455) are stronger because we can use all pairs simultaneously.

### Step 2. Confluent Vandermonde determinant

Give the roots of the \(i\)-th polynomial multiplicity \(r_i\), and let
\[
R=\sum_{i=1}^{J}r_i.
\]

The confluent Vandermonde determinant has size \(nR\).

The arithmetic lower bound from (455), together with Hadamard's inequality, gives
\[
\begin{aligned}
V_h\log p
\sum_{i\ne j}\min(i,j)r_ir_j
\le{}&
(E+\log R)\sum_i r_i^2\\
&+2LR\sum_i p^{a+i-1}r_i.
\end{aligned}
\tag{456}
\]

All the divisions and resultant bounds here are exact. We use \(|\operatorname{disc}F_{p^j}|\ge|\operatorname{disc}F|\) for the diagonal contribution.

### Step 3. Optimizing the multiplicities

The matrix
\[
M_{ij}=\min(i,j)
\]
has largest eigenvalue
\[
\lambda_{\max}(M)
=\frac1{4\sin^2(\pi/(4J+2))}
\sim\frac{4J^2}{\pi^2}.
\]

Its positive eigenvector is proportional to
\[
v_i=\sin\left(\frac{i\pi}{2J+1}\right).
\]

Choose
\[
r_i=\left\lceil Jv_i\right\rceil.
\]

The rounding changes the Rayleigh quotient by at most an absolute constant. Removing the diagonal costs at most \(J\). Hence
\[
\frac{\sum_{i\ne j}\min(i,j)r_ir_j}
{\sum_i r_i^2}
\ge \frac{4J^2}{\pi^2}-J-2.
\]

The height contribution satisfies
\[
\frac{2LR\sum_i p^{a+i-1}r_i}{\sum_i r_i^2}
\ll_p Lh p^J.
\]

Taking
\[
J=\left\lceil
\frac{\pi}{2}\sqrt{\frac{E}{V_h\log p}}
\right\rceil+16
\]
in (456) proves (452).

The gain is the quadratic dependence on \(J\). A single power-index comparison produces only linear dependence.

## 3. The method also detects squarefree reductions

We can extend the theorem to clusters that appear only after taking a power.

For an integer \(b\ge1\), put
\[
V_{p,b,h}=
\frac1n
\sum_{\substack{u,v\\u^b=v^b}}
e_ue_v
\min\left(1,\frac h{e_u},\frac h{e_v}\right).
\]

The same proof, applied to the powers \(bp^{a+i-1}\), gives
\[
\boxed{
L\gg_p
\frac{V_{p,b,h}}{bh}
\left(1+\sqrt{\frac H{V_{p,b,h}}}\right)
\exp\left(
-\frac{\pi}{2}
\sqrt{\frac{H\log p}{V_{p,b,h}}}
\right).
}
\tag{457}
\]

In the squarefree case, with \(h=1\), this simplifies to
\[
V_{p,b,1}=\frac1n\sum_w
\#\{u:\overline F(u)=0,\ u^b=w\}^2.
\]

Thus sufficiently many finite-field power collisions give the same improvement, even when \(F\bmod p\) is squarefree.

In particular, for a sequence at the Dobrowolski scale, (454) continues to hold with \(V_{p,b,h}\) in place of \(V_h\), uniformly whenever \(bh=O(\log n)\).

### Exact check on the second-smallest known Salem number

Take the degree-18 polynomial of the Salem number \(1.1883681475\ldots\):
\[
\begin{aligned}
F(x)={}&x^{18}-x^{17}+x^{16}-x^{15}-x^{12}
+x^{11}-x^{10}+x^9\\
&-x^8+x^7-x^6-x^3+x^2-x+1.
\end{aligned}
\]

Its reduction modulo 2 has distinct roots of order 511. Raising to the 73rd power groups these roots into triples.

I computed the exact resultant valuations using integer arithmetic.

| \(b\) | \(v_2\operatorname{Res}(F_b,F_{2b})\) | \(v_2\operatorname{Res}(F_b,F_{4b})\) | \(v_2\operatorname{Res}(F_{2b},F_{4b})\) |
|---:|---:|---:|---:|
| 1 | 18 | 18 | 36 |
| 7 | 18 | 18 | 36 |
| 73 | 54 | 54 | 108 |

The factor of three predicted by the collision calculation is exact in this example.

## 4. A serious obstruction to the even–odd resultant approach

Recall our previous proposed target
\[
\log|\operatorname{Res}(E,O)|
\gg\frac{n\log n}{t\log t},
\qquad F(z)=E(z^2)+zO(z^2).
\tag{451}
\]

Here \(t=\log(1/L)\).

The low-degree evidence is considerably worse than I expected.

I recomputed the power indices using exact determinants of the change-of-basis matrices.

| Salem number | Degree | \(I_2\) | \(I_3\) | \(I_4\) | \(I_5\) | \(I_6\) |
|---:|---:|---:|---:|---:|---:|---:|
| 1.176281 | 10 | 3 | 1 | 3 | 1 | 9 |
| 1.188368 | 18 | 1 | 1 | 7 | 1 | 13 |
| 1.200027 | 14 | 1 | 5 | 1 | 1 | 5 |
| 1.202617 | 14 | 1 | 1 | 7 | 11 | 1 |
| 1.216392 | 10 | 1 | 1 | 7 | 11 | 11 |
| 1.219721 | 18 | 1 | 5 | 1 | 1 | 51,005 |
| 1.230391 | 10 | 1 | 1 | 1 | 5 | 625 |

Six of these seven examples have \(I_2=1\).

For \(1.188368\ldots\), there is even a particularly short certificate:
\[
\boxed{
(X^5-X)E(X)+(X^6-X^2-1)O(X)=1.
}
\]

Thus the order generated by the Salem number and the order generated by its square coincide exactly.

These examples do not disprove (451) for sufficiently small \(\lambda\), since that assertion allows a smaller cutoff.

## 5. Infinite families with small indices and a transition at power seven

The obstruction persists at arbitrarily large degrees.

Consider again the plastic-number family
\[
P_k(z)=z^k(z^3-z-1)-(1-z^2-z^3),
\]
and let \(F_k\) be its Salem factor.

For \(k\equiv31\pmod{360}\), we obtained
\[
\boxed{
(I_2,I_3,I_4,I_5,I_6)
=
\left(2,\frac{k+2}{3},4,1,\frac{2(k+2)}3\right).
}
\tag{458}
\]

Consequently
\[
\max_{2\le m\le6}\log I_m=O(\log n)
\]
along this infinite sequence.

There are also infinitely many examples with
\[
I_2=I_4=1,
\]
so even two consecutive squarings can leave the entire order unchanged.

However, we found the following positive result for the same plastic family.

**Theorem.** For all sufficiently large \(k\),
\[
\boxed{\log I_7(F_k)>0.15\,\deg F_k.}
\tag{459}
\]

### Proof outline

Put \(A=z^3-z-1\). For a primitive seventh root of unity \(\zeta\), form the integral polynomial
\[
T_{7,r}(z)=
\prod_{\substack{\zeta^7=1\\\zeta\ne1}}
\frac{\zeta^rA(\zeta z)A^*(z)
      -A(z)A^*(\zeta z)}
{\zeta-1},
\qquad r=k\bmod7.
\]

The identity
\[
A(\lambda)P_k(\zeta\lambda)
=
\zeta^kA(\zeta\lambda)A^*(\lambda)
-A(\lambda)A^*(\zeta\lambda)
\]
expresses the power index in terms of these fixed polynomials.

The cyclotomic cofactors contribute \(O(\log n)\), and \(A(\lambda)\) is a unit. The standard fixed-algebraic-number lower bound for nonzero linear forms in logarithms controls evaluation at non-torsion unit roots of \(T_{7,r}\).

It follows that
\[
2\log I_7=n\log M(T_{7,r})+O(\log n).
\]

I computed the following exact Newton sums of the seven auxiliary polynomials, after removing monomial factors.

| \(r\) | Degree | Newton-sum index \(j\) | \(S_j(T_{7,r})\) |
|---:|---:|---:|---:|
| 0 | 24 | 7 | 72 |
| 1 | 36 | 28 | 7,564 |
| 2 | 36 | 7 | −352 |
| 3 | 36 | 7 | 412 |
| 4 | 36 | 14 | 1,936 |
| 5 | 36 | 9 | −918 |
| 6 | 36 | 7 | −238 |

For a monic polynomial \(T\) of degree \(d\),
\[
|S_j(T)|\le d-1+M(T)^j.
\]

Every row therefore gives
\[
\log M(T_{7,r})\ge0.3188\ldots,
\]
proving (459).

This establishes a real transition in this particular family. The first six indices can simultaneously have negligible logarithmic growth, while the seventh necessarily grows exponentially in the degree.

The family approaches the plastic number, so it remains outside the hypothetical regime \(\lambda\to1\).

## 6. Where the unrestricted problem stands

The amplification theorem gives us a more concrete arithmetic objective.

A hypothetical counterexample to the Salem gap must satisfy, for every fixed prime \(p\) and fixed \(C>0\),
\[
\boxed{
\max_{bh\le C\log n}
V_{p,b,h}=o(\log n).
}
\tag{460}
\]

Otherwise (457) gives a uniform gap.

At the Dobrowolski scale, the bound is sharper, of order
\[
\frac{\log n}{(\log\log n)^2}
\]
with the explicit constant in (454).

The difficulty is forcing these collisions. A reciprocal irreducible polynomial over \(\mathbb F_2\) can have roots of order \(2^{n/2}+1\), with every small power acting injectively on its roots. Similar constructions work at any prescribed finite collection of primes.

Thus reciprocity and modular irreducibility alone cannot finish the argument.

**My recommendation is to pursue the interaction between different residue characteristics in the amplified determinant.** Specifically, we should allow many exponents \(b\) in addition to the Frobenius powers and exploit the full matrix of cross-resultant valuations. The objective would be an improvement over the single-prime threshold even when every individual reduction is nearly squarefree.

The advantage of this direction is that we already have a rigorous mechanism converting additional arithmetic information into an asymptotic improvement. The remaining question is whether the Salem signature supplies enough of that information universally.

I have not proved the unrestricted bound or resolved the Salem gap. The cloud workspace remained unavailable, so the exact calculations were performed in the available JavaScript runtime and no repository files were changed.

---

## 648 · User

Continue with the multi-agent approach. Let us exploit the interaction between different residue characteristics in the amplified determinant and see whether we can improve Dobrowolski asymptotically in the unrestricted case.

---

## 649 · Assistant

I’ll split the work between proving a gain from interactions across primes and testing how far the determinant can go with Frobenius congruences alone. The distinction matters for deciding whether this route can improve Dobrowolski’s bound in the unrestricted case.

---

## 650 · Assistant

Two independent calculations give the same ceiling for the forced congruences. Even with arbitrary powers and multiplicities, the leading constant is \(9/4\), the classical value. I’m checking whether extra collisions across primes can beat that ceiling, and whether genuine Salem polynomials can avoid them simultaneously. The cloud workspace failed to start, so I’m working through the proofs here.

---

## 651 · Assistant

We found a way to test the ceiling on actual Salem polynomials. In the family approaching the plastic number, the extra contributions from many primes appear negligible even when counted together. I’m checking the discriminant terms too, since they could otherwise hide a gain. This family stays away from \(1\), so it tests the method’s limits without settling the small-height case.

---

## 652 · Assistant

The discriminant check works with a separate argument. An unusually deep divisibility forces a critical point to be very close to a root in the \(p\)-adic metric. Two such events in the same residue class would contradict the valuation of a difference of powers. This lets us control the diagonal and cross terms together on one family.

---

## 653 · Assistant

There’s also a positive result. Selecting conjugates in groups determined by a Galois subfield gives a factor of \(D/J^3\) over the usual bound, where \(D\) is the subfield degree and \(J\) its largest conjugacy class size. I’ll give the proof and spell out why this factor can stay bounded in the unrestricted case.

---

