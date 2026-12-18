# Noninterlacing Codex chat: messages 308–351

[Archive index](README.md)

## 308 · Assistant

The fixed-cap **gap** survives, but the fixed-cap **finiteness** corollary is false. There is an explicit counterexample even among uncharged trees. It also suggests a stronger consequence of the matrix theorem that does hold: for each fixed cap \(B<B_0\), the realizable Salem numbers have only **finitely many accumulation points**, all algebraic and bounded away from \(1\).

### An infinite family under the fixed cap \(2.02\)

Let \(T_m\) be the tree with one central vertex and three arms of lengths \(1,2,m\), and let \(y_m\) be its adjacency spectral radius. For \(m\ge6\), define \(\lambda_m>1\) by
\[
y_m=\sqrt{\lambda_m}+\frac1{\sqrt{\lambda_m}}.
\]
Then every \(\lambda_m\) is a Salem number, and
\[
\lambda_m\uparrow\theta,\qquad
\theta^3-\theta-1=0,\qquad
\|A(T_m)\|=y_m<\sqrt\theta+\frac1{\sqrt\theta}<2.02.
\]
Thus one fixed cap strictly below \(B_0=\sqrt{2+\sqrt5}\) admits infinitely many distinct Salem numbers in the bipartite mode of the proposed corollary.

**Why the limit is the plastic number.** Write \(h_k(x)\) for the diagonal resolvent at the end of a \(k\)-vertex path. At \(x=2\), \(h_k(2)=k/(k+1)\). Eliminating the three arms gives the central Schur complement
\[
2-\frac12-\frac23-\frac{m}{m+1},
\]
which is negative exactly when \(m>5\). Hence \(y_m>2\) for \(m\ge6\). Extending the last arm strictly increases \(y_m\) by Perron–Frobenius. The limit exists since the maximum degree is three.

Write that limit as \(x=r+r^{-1}\), with \(r>1\). The infinite arm contributes \(r^{-1}\) to the central resolvent equation, so
\[
r=x-r^{-1}=\frac1x+\frac{x}{x^2-1}.
\]
Putting \(t=r^2\) gives
\[
1=\frac1{t+1}+\frac{t+1}{t^2+t+1},
\qquad\text{hence}\qquad t^3-t-1=0.
\]
This gives the claimed limit and norm cap.

**Why every \(\lambda_m\) is Salem.** Deleting the central vertex leaves three paths, all of norm strictly below two. Interlacing and bipartiteness imply that the only adjacency eigenvalues outside \([-2,2]\) are the simple pair \(\pm y_m\). Consequently
\[
R_m=y_m^2-2
\]
is a totally real algebraic integer whose other conjugates lie in \([-2,2]\). Since \(2<R_m<3\), it has degree at least two, and irreducibility excludes \(\pm2\) among its conjugates. At any other embedding, \(R_m^2-4\) is therefore negative. It cannot be a square in the totally real field \(\mathbb Q(R_m)\). Thus \(z^2-R_mz+1\) is irreducible over that field. Its roots above the distinguished embedding are \(\lambda_m,\lambda_m^{-1}\), and its roots above every other embedding lie on the unit circle. This proves the Salem assertion without a census or an irreducibility assumption on a graph characteristic polynomial.

### What the matrix theorem says about *all* accumulation points

Fix \(B<B_0\). By the global structure lemma, any infinite sequence of distinct realized eigenvalues tending to \(x>2\) has a subsequence with two fixed finite ends and a joining path of length \(m\to\infty\). For an end with matrix \(E\) and attachment vertex \(a\), set
\[
t(x)=\frac{x-\sqrt{x^2-4}}2.
\]
At the limit the two ends decouple. Hence at least one end satisfies
\[
\det\!\left(xI-E-t(x)e_ae_a^{\mathsf T}\right)=0.
\]
This gives a finite list **in principle**. Substituting \(x=t+t^{-1}\) and clearing powers of \(t\) gives a polynomial with algebraic coefficients. It is nonzero because the determinant is asymptotic to \(x^{\dim E}\) as \(x\to\infty\). There are finitely many end types, so there are finitely many candidate limits \(x>2\). The gap theorem separately excludes \(x=2\). Applying the direct or bipartite trace transformation gives the corresponding finite list of candidate Salem accumulation points. The tree computation above exhibits one candidate that is actually attained.

For the original project, this distinguishes two goals that have sometimes been treated together. A gap above \(1\) proves that the Salem infimum exceeds \(1\). Proving that a **smallest Salem number exists** also requires showing that the infimum is attained. The bounded-norm theorem excludes accumulation at \(1\) within each fixed-cap class, and the end equations describe where accumulation above \(1\) can occur. Neither result yet supplies a bounded-level interlacer for an arbitrary small Salem trace.

---

## 309 · User

Continue

I have to correct my previous answer: the finiteness corollary was false, and the counterexample is a family I had tabulated myself one round earlier. The family is T(1,2,k) in the bipartite mode, with E_n Salem numbers λ_n increasing to the plastic number θ, all at norm below the plastic threshold a = 2.0198. I had derived "finitely many" from "no accumulation at 2". The correct consequence is: bounded away from 1, with finitely many accumulation points.\
\
Pushing further gives two new results. The fixed-cap gap theorem is close to sharp: explicit caterpillar trees of norm below 2.0840 have eigenvalues 2 + O(1/n²). And those eigenvalues near 2 are never Salem traces, because their irreducible factors have many roots above 2. That gives a sharper target, but not a complete proof. The realization step is still equivalent to the gap.\
\
\## 1. APPROACH REGISTRY\
\
\- \*\*The attachment's counterexample.\*\* [VERIFIED]\
&#x20; \- The Schur value at the centre, 2 − ½ − ⅔ − m/(m+1), is negative exactly when m > 5.\
&#x20; \- The limit equation reduces to t³ − t − 1 = 0, with t = r².\
&#x20; \- The Salem argument is correct: R_m is totally real with other conjugates in [−2, 2], R_m² − 4 is negative at every other embedding, so z² − R_m z + 1 is irreducible over Q(R_m).\
\- \*\*Corrected corollary: finitely many accumulation points.\*\* [VERIFIED]\
&#x20; \- Along a subsequence the core is fixed and the path length m → ∞.\
&#x20; \- The Schur complement K_m(x_m) is singular and converges to K\_∞(x), which splits into one block per end.\
&#x20; \- So some end satisfies det(xI − E − t(x)e_a e_aᵀ) = 0. With x = t + 1/t this is a nonzero Laurent polynomial in t, so it has finitely many roots.\
&#x20; \- Consequence for a fixed cap B < √(2+√5): realizable Salem numbers satisfy\
&#x20;   \- λ ≥ τ(2 + ε(B)) in the direct mode;\
&#x20;   \- λ ≥ τ((2 + ε(B))² − 2) in the bipartite mode;\
&#x20;   \- and they have finitely many accumulation points. These are algebraic; the E_n family shows θ is one.\
\- \*\*Extending the gap theorem beyond √(2+√5).\*\* [BLOCKED at about 2.0840; new]\
&#x20; \- Take caterpillars with a pendant leaf every p path vertices. The Bloch band containing the bound states is:\
\
\| Spacing p | 7 | 8 | 9 | 10 |\
\|---|---|---|---|---|\
\| Band | [1.97382, 2.09118] | [2.000000, 2.083968] | [2.01705, 2.07852] | [2.02852, 2.07431] |\
\
&#x20; \- For finite period-8 caterpillars:\
\
\| Cells | 20 | 40 | 80 |\
\|---|---|---|---|\
\| Order N | 180 | 360 | 720 |\
\| Norm | 2.083649 | 2.083888 | 2.083948 |\
\| Smallest eigenvalue above 2 | 2.000212 | 2.000058 | 2.000015 |\
\
&#x20; \- So the best possible gap threshold B\* satisfies √(2+√5) = 2.05817 ≤ B\* ≤ 2.08397. The fixed-cap theorem cannot be pushed much further for arbitrary eigenvalues.\
&#x20; \- Of all the periodic decorated paths I searched (Bloch search, period at most 5, with pendants and charges), none reaching 2 had a smaller norm. The period-8 caterpillar is from the separate single-pendant scan above.\
\- \*\*Do these near-2 eigenvalues come from Salem numbers?\*\* [NO; new data]\
&#x20; \- I factored the characteristic polynomials of caterpillars with spacing 6–10, every pendant position, and 2–12 cells. The factors with roots outside [−2, 2] have (k, k) roots above 2 and below −2, with k up to 12.\
&#x20; \- Only 40 factors have at most one root above 2, at most one below −2, and none in the wrong place. Those give Salem numbers λ ≥ 1.2673 (one direct case) or λ ≥ 1.3537 (bipartite mode).\
&#x20; \- So bounded-norm families accumulate at 2 only through large Galois orbits above 2, never through Salem traces.\
\
\## 2. STRONGEST RIGOROUS DERIVATION\
\
\*\*Theorem (unchanged).\*\* For 2 < B < √(2+√5) there is ε(B) > 0 such that no integral symmetric H with ‖H‖ ≤ B has an eigenvalue in (2, 2 + ε(B)).\
\
\*\*Corrected corollary.\*\* For fixed B < √(2+√5), the Salem numbers realized at norm at most B, in either mode, are at least τ(2 + ε(B)). Their accumulation points form a finite set, given by the end equations.\
\
\*\*Sharpness proposition.\*\* For every ε > 0 there is a tree with norm below 2.084 and an eigenvalue in (2, 2 + ε). Hence the optimal threshold B\* for the gap lies in [√(2+√5), 2.08397]. Evidence (floating point):\
\- Bloch band [2, 2.083968] for the period-8 caterpillar;\
\- the finite truncations listed above.\
\
\## 3. THE EXACT OBSTRUCTION\
\
1\. \*\*The spectral side is close to optimal.\*\* No cap B ≥ 2.084 can give a gap for all eigenvalues. Any proof of the Salem gap through matrices must therefore either:\
&#x20;  \- (a) realize every sufficiently small Salem trace at a fixed norm below B\* ≤ 2.084, which is equivalent to the gap itself; or\
&#x20;  \- (b) use the Salem condition, that exactly one conjugate lies outside [−2, 2].\
2\. \*\*The surviving formulation, a Salem-type gap at every bounded norm.\*\*\
&#x20;  \- Statement S(B): Salem traces R, or bipartite values y = √(R + 2), occurring as eigenvalues of integral symmetric matrices with ‖H‖ ≤ B are at least 2 + ε(B).\
&#x20;  \- The caterpillar data are consistent with S(B) holding for B well beyond 2.084.\
&#x20;  \- S(B) for some fixed B, together with a realization theorem at norm at most B for every Salem trace, would prove the gap.\
3\. \*\*The proof is not complete.\*\* Both halves are open:\
&#x20;  \- \*\*(i) The Salem-type gap.\*\* The mechanism would be a Galois-orbit principle: eigenvalues near 2 coming from long periodic structures should have many conjugates above 2. No argument currently controls the conjugates of a non-top eigenvalue.\
&#x20;  \- \*\*(ii) Realization at bounded norm.\*\* Salez/Dubickas trees have norm at least √6, and no known construction bounds the norm. The census traces 1.235665 and 1.237505 have no realization at norm ≤ 2.055 through order 19.\
\
&#x20;  The natural next step is (ii) at a large fixed cap, such as B = 3, where the realization question is not trivially false. One would test whether every census trace is realized at norm ≤ 3, and look for a mechanism, for example interlacer level combined with the conjugate-pair rotations, that bounds the norm in terms of the level. If a bounded level gives bounded norm, then (BL_B) together with S(3) would prove the Salem gap.\
\
Scripts: \`periodic_bands.py\` in \`[private workspace]/norm_test/\`. The caterpillar spacing, truncation and factor computations were run inline. Nothing was committed.

---

## 310 · Assistant

There is a Galois argument for the period-eight caterpillars. It proves more than the factorization data suggest: **over all finite lengths, these caterpillars realize only finitely many distinct Salem numbers**, in either the direct or the bipartite mode. The same holds after a bounded number of edge or charge changes. The argument also gives a necessary condition on any proposed norm-\(3\) realization.

### A spectral gap inside \([-2,2]\) constrains the entire Galois orbit

Let \(I\) be a fixed open interval inside \((-2,2)\). Suppose a family of integral symmetric matrices has uniformly bounded norm, and every matrix in the family has at most \(k\) eigenvalues in \(I\), counted with multiplicity. Then the family realizes only finitely many **direct** Salem traces.

To see this, suppose it realizes infinitely many distinct \(R_i=\lambda_i+\lambda_i^{-1}\). The norm cap bounds \(\lambda_i\). Northcott’s theorem then forces their degrees to tend to infinity, and
\[
h(\lambda_i)=\frac{\log\lambda_i}{[\mathbb Q(\lambda_i):\mathbb Q]}\longrightarrow0.
\]
By Bilu’s equidistribution theorem, the conjugates of \(\lambda_i\) become Haar distributed on the unit circle. Pushing forward by \(z\mapsto z+z^{-1}\), the conjugates of \(R_i\) become distributed according to
\[
d\nu(x)=\frac{dx}{\pi\sqrt{4-x^2}},\qquad -2<x<2.
\]
Each conjugate of \(R_i\) occurs in the spectrum of its realizing matrix, by integrality. Thus, writing \(d_i=\deg R_i\), the matrix has at least
\[
                         \bigl(\nu(I)+o(1)\bigr)d_i
\]
eigenvalues in \(I\). Since \(\nu(I)>0\), this contradicts the bound \(k\).

For the bipartite mode, apply the same proof to \(H^2-2I\), which is integral symmetric and has \(R_i\) as an eigenvalue whenever \(H\) realizes \(y_i=\sqrt{R_i+2}\). In particular, if \(H\) has symmetric spectrum and a uniformly bounded eigenvalue count in \(I=(a,b)\subset(0,2)\), then \(H^2-2I\) has a uniformly bounded count in \((a^2-2,b^2-2)\).

### The period-eight caterpillar has exactly the obstruction we need

Eliminate each pendant leaf at spectral parameter \(x\ne0\). The trace of the one-period transfer matrix is
\[
                 F(x)=2T_8(x/2)-\frac{U_7(x/2)}{x},
\]
where \(T_j,U_j\) are the Chebyshev polynomials. On a cyclic chain of \(m\) cells, every nonzero eigenvalue obeys \(F(x)=2\cos(2\pi j/m)\) for some \(j\). Two exact evaluations decide the issue:
\[
                         F(2)=-2,\qquad F'(2)=24.
\]
Consequently there is a fixed \(\delta>0\) such that **no cyclic chain of any length has an eigenvalue in \(I=(2-\delta,2)\)**. At the same time, \(F(x)\) enters \((-2,2)\) immediately to the right of \(2\). This explains why these matrices can have eigenvalues arbitrarily close to \(2\) from above while still excluding high-degree Salem orbits.

Opening the cyclic chain into a finite caterpillar deletes one edge, a rank-two perturbation. For Hermitian matrices differing by rank \(r\), their eigenvalue counts in an open interval differ by at most \(2r\), by interlacing at its two endpoints. Thus every opened caterpillar has at most four eigenvalues in \(I\), uniformly in its length and in the position of the cut. The trees are bipartite, so the count in \(-I\) has the same bound. The preceding argument now proves finiteness in both modes. Any uniformly bounded number of further edits preserves the conclusion, using both \(I\) and \(-I\) if an edit breaks bipartiteness.

In particular, for **every** sequence of eigenvalues \(x_i>2\) of these caterpillars tending to \(2\), eventually neither \(x_i\) nor \(x_i^2-2\) is a Salem trace. This conclusion covers every length and requires no characteristic-polynomial factorization. It does not assert that every rejected factor has many roots *above* \(2\). The contradiction comes from the positive proportion of conjugates a Salem factor must place *below* \(2\), in the missing interval.

### What this says about realization at norm \(3\)

There is a quantitative obstruction to constructing realizations by modifying a periodic graph. Suppose \(H_i\) realizes a direct Salem trace of degree \(d_i\to\infty\) at norm at most \(3\). Let \(C_i\) be any same-size symmetric comparison matrix with no spectrum in a fixed \(I\subset(-2,2)\). Then
\[
          \liminf_{i\to\infty}
          \frac{\operatorname{rank}(H_i-C_i)}{d_i}
          \ \ge\ \frac{\nu(I)}2.
\]
This follows directly by combining the conjugate count with rank interlacing. The normalization is by **trace degree**. Enlarging the ambient matrix with extra cells does not weaken the bound.

So the period-eight example settles a genuine part of the proposed Galois-orbit principle. More generally, any periodic construction with a fixed open gap inside \((-2,2)\) needs perturbations of rank at least proportional to the trace degree to realize an infinite bounded family of direct Salem traces. For a norm-\(3\) construction, this identifies a concrete requirement: its spectra must accommodate the arcsine proportion of a full Galois orbit in **every** interior interval. A construction whose underlying spectra cover all of \([-2,2]\) remains possible. Neither its existence nor the unrestricted Salem gap follows from this argument.

---

## 311 · User

Continue. See the comments below and see whether we can narrow the unrestricted Salem gap.

The attachment is correct; I checked the transfer-matrix values and the eigenvalue counts. Extending it gives a cleaner general theorem, which measures complexity by the number of defects rather than by the norm:\
\- at any fixed norm, matrices with a bounded number of non-plain vertices have a gap above 2;\
\- their eigenvalues above 2 accumulate only at finitely many points.\
\
Combined with the Galois-density principle, this describes everything the matrix method can give. It also shows the method stops here. Every bounded-complexity realization class yields only finitely many accumulation points, all above 1 (Boyd-type behaviour). So realizing every small Salem trace in such a class is again equivalent to the gap. A complete proof still needs the arithmetic input (BL_B), and I do not have it.\
\
\## 1. APPROACH REGISTRY\
\
\- \*\*Galois-density principle.\*\* [VERIFIED]\
&#x20; \- The input is Bilu's theorem for λ_i with bounded λ, degree → ∞ and height → 0. It makes the conjugates of R_i arcsine-distributed, and every conjugate is an eigenvalue of the realizing matrix H_i.\
&#x20; \- For an open interval, a rank-r perturbation changes the eigenvalue count by at most 2r, by interlacing at each endpoint.\
&#x20; \- The bipartite mode follows by applying the argument to H² − 2I.\
\- \*\*Period-8 caterpillar.\*\* [VERIFIED]\
&#x20; \- F(x) = 2T₈(x/2) − U₇(x/2)/x satisfies F(2) = −2 and F′(2) = 24 exactly (sympy). The product of the eight one-site transfer matrices has trace −2.602699, −2 and −0.151105 at x = 1.9, 2 and 2.05, matching F.\
&#x20; \- F < −2 on (1.84775, 2), so δ ≈ 0.152.\
&#x20; \- Open caterpillars with 5, 20 and 60 cells, for each of the 8 pendant positions, have at most 1 eigenvalue in (2 − δ, 2), within the proven bound of 4.\
&#x20; \- Conclusion: these caterpillars give only finitely many Salem numbers, in both modes.\
\- \*\*Generalization: bounded number of defects at any norm.\*\* [NEW, proof below] This uses the same positive-semidefinite correction as the B < √(2+√5) theorem, but with several long paths. The earlier theorem is the special case in which the reductions force the number of defects to be bounded.\
\- \*\*Constructions of bounded complexity for small Salem traces.\*\* [BLOCKED; equivalent to known conjectures] Every class of bounded complexity has finitely many accumulation points (Theorem part (ii) below). So "all sufficiently small Salem traces lie in such a class" amounts to a statement that Salem numbers near 1 do not accumulate, which is Boyd-type and implies the gap. It cannot be proved by construction without first proving the gap.\
\
\## 2. STRONGEST RIGOROUS DERIVATION\
\
\*\*Definition.\*\* A vertex v of an integral symmetric H is \*plain\* if H_vv = 0 and v has exactly two neighbours, each joined by an entry ±1. Write κ(H) for the number of non-plain vertices.\
\
\*\*Theorem (bounded complexity).\*\* Fix B and K. Let 𝓗(B, K) be the class of integral symmetric H with ‖H‖ ≤ B and κ(H) ≤ K. Then:\
\
1\. there is ε(B, K) > 0 such that no H in 𝓗(B, K) has an eigenvalue in (2, 2 + ε) ∪ (−2 − ε, −2);\
2\. the eigenvalues greater than 2 of matrices in 𝓗(B, K) accumulate only at finitely many points, all greater than 2. Each is a root, with x = t + 1/t, of a nonzero Laurent polynomial\
\
&#x20; det(xI − C − t(x)·Σ\_{path ends a} e_a e_aᵀ) = 0,\
\
&#x20; where t(x) = (x − √(x² − 4))/2 and C is one of finitely many core matrices.\
\
\*Proof.\*\
\- \*\*Structure.\*\* Every row has squared length at most B², so degrees and entries are bounded. The non-plain vertices form a core of at most K vertices, with entries in a finite set. Everything else consists of plain paths between core vertices (at most KB²/2 of them, possibly from a vertex back to itself) and plain cycle components, which have norm at most 2.\
\- \*\*Compactness setup.\*\* Suppose x_i ↓ 2, or x_i → x > 2, along a sequence H_i. Pass to a subsequence on which the core, the attachment data and the bounded path lengths are fixed, and every other length m\_{i,j} → ∞.\
\- \*\*Eliminating the long paths.\*\* Eliminate their interiors from xI − H. At x = 2, each long path contributes K\_∞(2) + (1/m)(e_a − σe_b)(e_a − σe_b)ᵀ. When a = b, this term is (1/m)(1 − σ)² e_a e_aᵀ. Both corrections are positive semidefinite.\
\- \*\*Part 1.\*\* The number of eigenvalues above 2 is neg K_m(2) ≤ neg K\_∞(2). For small η and large m, neg K_m(2 + η) ≥ neg K\_∞(2), because K\_∞ is continuous at 2 and K_m(2 + η) → K\_∞(2 + η). Hence there is no eigenvalue in (2, 2 + η]. Finitely many core types give a uniform ε. The case x ↓ −2 is symmetric.\
\- \*\*Part 2.\*\* If x_i → x > 2, then K_m(x_i) is singular and converges to K\_∞(x), so det K\_∞(x) = 0. That determinant is the displayed Laurent polynomial in t. It is nonzero, since it is asymptotic to x^{dim C} as x → ∞, so it has finitely many roots. ∎\
\
\*\*Corollary 1 (Salem numbers).\*\* For fixed (B, K), the Salem numbers realized in 𝓗(B, K), directly or in the bipartite mode:\
\- are at least τ(2 + ε(B, K)), or τ((2 + ε)² − 2) in the bipartite mode;\
\- have finitely many accumulation points, all algebraic and greater than 1.\
\
The E_n family shows the accumulation set can be nonempty (θ).\
\
\*\*Corollary 2 (necessary conditions for a sequence λ_i → 1 realized at bounded norm B).\*\*\
1\. κ(H_i) → ∞, by Theorem part 1.\
2\. For every interval I ⊂ (−2, 2), H_i has at least (ν(I) − o(1))·d_i eigenvalues in I, by Galois density.\
3\. B ≥ √(2+√5), by the earlier theorem.\
\
Conditions 1 and 2 together exclude every bounded-complexity class and every periodic construction with an open gap inside (−2, 2), as with the period-8 caterpillars, unless the perturbation has rank proportional to d_i.\
\
\## 3. THE EXACT OBSTRUCTION\
\
1\. \*\*The matrix method ends here.\*\* Every result has the form: "realizations in a class 𝒞 have a gap and a finite set of accumulation points". The classes are norm below √(2+√5), bounded κ, or bounded-rank perturbations of gapped periodic structures.\
&#x20;  \- A proof of the Salem gap through 𝒞 needs: every Salem number below some λ₀ is realized in 𝒞.\
&#x20;  \- By part (2) of the theorem, that requires Salem numbers near 1 to have no accumulation point, which is the Boyd-type statement (Salem limit points are Pisot, so none lies below θ). It implies the gap.\
&#x20;  \- So for every such 𝒞, the realization statement is at least as strong as the original problem, and fails the project rule.\
2\. \*\*What a successful realization would have to look like.\*\* It would need complexity κ → ∞, and it must not be a bounded-rank perturbation of any structure whose spectrum has an open gap inside (−2, 2). It would also need, by the Galois-density principle, the full arcsine proportion of eigenvalues in every subinterval. No known construction is of this kind.\
3\. \*\*The open input is arithmetic, not spectral.\*\* The remaining route is the bounded-level statement (BL_B): small Salem traces have interlacers of bounded level, or equivalently totally positive codifferent elements of bounded trace.\
&#x20;  \- What could link it to the theorem above is "bounded level ⇒ realization with bounded κ". That link would itself be false, by Corollary 1, unless bounded level already excludes accumulation near 1.\
&#x20;  \- So the matrix route cannot help (BL_B) either. Within this programme, the gap now rests entirely on (BL_B) or an equivalent arithmetic statement, and I have no mechanism for it.\
\
The F(x) and eigenvalue-count checks were run inline in \`[private workspace]/norm_test/\` and not saved. Nothing was committed.

---

## 312 · Assistant

There are two points where we can narrow the argument. First, the bounded-complexity theorem gives a gap, but its finiteness claim fails even for trees with **four** non-plain vertices. Second, on the unrestricted arithmetic side, an integer shift gives a necessary condition on any sequence approaching \(1\). It applies directly to the minimal polynomial, without assuming a matrix realization or an interlacer.

## What bounded complexity actually gives

Consider the three-arm trees \(T(1,k,m)\), with \(k\ge2\). They have four non-plain vertices and norm at most \(3\). For each fixed \(k\) and sufficiently large \(m\), their bipartite Salem numbers increase to a limit \(\theta_k>1\) satisfying
\[
                 \theta_k^{k+2}-\theta_k^{k+1}-\theta_k^k+1=0.
\]
These limits are strictly increasing in \(k\). In fact,
\[
                 \theta_2=1.324717\ldots,\qquad
                 \theta_k\uparrow\frac{1+\sqrt5}{2}.
\]
Thus a single class with \(B=3\) and \(K=4\) already has infinitely many Salem accumulation points, and those points themselves have an accumulation point.

For the calculation, let the \(m\)-arm tend to infinity, write its limiting spectral radius as \(x=r+r^{-1}\), and put \(t=r^2>1\). The length-\(k\) arm contributes \(r(t^k-1)/(t^{k+1}-1)\) to the central resolvent. The central equation becomes
\[
  1=\frac1{t+1}+\frac{t^k-1}{t^{k+1}-1}.
\]
This gives the displayed polynomial. Extending the \(k\)-arm strictly increases its resolvent contribution at fixed \(x>2\), so the limiting spectral radius strictly increases. The polynomial equation gives \(t^2-t-1=-t^{-k}\), yielding the golden-ratio limit. For each finite tree of spectral radius above two, deleting the center and applying interlacing gives the Salem assertion exactly as for \(T(1,2,m)\).

The error in the proposed finiteness proof is at the subsequence step. A bounded path length can be frozen **on one subsequence**, yet its frozen value can be any integer across different subsequences. Here that integer is \(k\). The gap proof at \(2\) survives: a hypothetical sequence descending to \(2\) requires only one subsequence, on which the positive-semidefinite correction gives the contradiction. The limiting end equations give at most **countably many algebraic accumulation points** for fixed \(B,K\). The earlier finite-list result also survives in the special case of uniformly bounded ends joined by a single variable path.

## An unrestricted arithmetic sieve for record-small Salem numbers

Call \(\lambda\) a *degree record* if it is the smallest Salem number among those of degree at most \(\deg\lambda\). If the unrestricted gap fails, there is a sequence of strict degree records decreasing to \(1\). Thus a necessary condition imposed only on records still applies to the unrestricted problem.

Let \(f\) be the monic minimal polynomial of \(R=\lambda+\lambda^{-1}\), of degree \(d\). Its other roots lie in \((-2,2)\). The following dichotomy holds for every degree record:

1. There is a local minimum \(c\) of \(f\) with
   \[
                         -1<f(c)<0;
   \]
   or
2. \(f(2)=-1\), and \(f(x)+1\) has all its roots in \([-2,2]\). In particular,
   \[
           z^d\bigl(f(z+z^{-1})+1\bigr)
   \]
   is a product of cyclotomic polynomials, with multiplicities allowed.

**Proof.** Suppose every local minimum is at most \(-1\). All local maxima of \(f\) are positive, since its roots are real and simple. It follows by following the successive monotonicity intervals that \(f+1\) is real-rooted, counting a double root when a minimum equals \(-1\).

At the left endpoint, \(f(-2)\) is a nonzero integer of sign \((-1)^d\). If \(d\) is odd, \(f(-2)+1\le0\), so the leftmost root of \(f+1\) is at least \(-2\). If \(d\) is even, \(f\) is positive everywhere to the left of its first root, which gives the same conclusion. At the right endpoint, \(f(2)\) is a negative integer. If \(f(2)\le-2\), then \(f+1\) has a root \(R'\in(2,R)\), since \((f+1)(R)=1\). This is its only root above \(2\): the other \(d-1\) roots are accounted for on the earlier monotonicity intervals, with the last minimum lying to the left of \(R'\).

For a record we have \(R<3\), since Lehmer’s number is an available competitor once the degree is at least ten, and in the argument toward \(1\) we may simply restrict to \(R<3\). In that range \(R'\) cannot be an integer. Its minimal polynomial therefore has another conjugate in \((-2,2)\), and all conjugates other than \(R'\) lie there. The quadratic lift of \(R'\) is a Salem number smaller than \(\lambda\), of degree at most \(2d\), contradicting the record. More generally the same contradiction holds without \(R<3\) whenever \(R'\) is nonintegral. Hence for the small records of interest \(f(2)=-1\). Now \(2\) is the rightmost root of \(f+1\): \(f\) has just one root to the right of \(2\), and the last increasing crossing of level \(-1\) occurs no later than \(R\); if the crossing at \(2\) were on the decreasing side of the last minimum, **there would instead be a second crossing in \((2,R)\)**, giving the same smaller Salem number. Thus all roots of \(f+1\) are in \([-2,2]\). Its monic reciprocal lift has all roots on the unit circle, so Kronecker’s theorem gives the cyclotomic factorization. \(\square\)

The precise scope needed here is **degree records with \(R<3\)**. In that range the second branch has an especially simple formulation in terms of the Salem minimal polynomial \(P(z)=z^d f(z+z^{-1})\):
\[
                         P(z)+z^d=\prod_j\Phi_j(z)^{e_j}.
\]
The perturbation is exactly one copy of the middle monomial, and \((z-1)^2\) divides the product. This is stronger than merely having a cyclotomic multiple with bounded coefficients. It is also directly checkable from \(P\).

The remaining unrestricted question is now more specific. A sequence of record Salem numbers tending to \(1\) must either produce infinitely many of these **exact cyclotomic translates**, or produce trace polynomials with a negative well of depth strictly less than one. The shift argument alone gives no uniform lower bound on that depth and no gap for the cyclotomic translates. Its gain is that both alternatives concern the original integer polynomial and follow from record minimality alone.

---

## 313 · User

Continue. Before see comments below.

Both claims in the attachment are correct, and the record lemma extends naturally from shifting by a constant to shifting by any integer interlacer. That extension links the record sieve to the codifferent formulation (BL_B), so the two strands now meet. I checked the census against it: the descent moves are real and land on known smaller Salem numbers. The extension does not close the gap. Its arithmetic condition sits exactly at an AM–GM / discriminant threshold that the census does not decide.\
\
\## 1. APPROACH REGISTRY\
\
\- \*\*T(1,k,m) refutes part (ii) of my bounded-complexity theorem.\*\* [VERIFIED; my error] I froze bounded path lengths on a subsequence, but the frozen values are unbounded across subsequences, so there are infinitely many core types.\
&#x20; \- Numerically, the limit of λ(T(1,k,m)) as m grows matches the largest root θ_k of t^{k+2} − t^{k+1} − t^k + 1:\
\
\| k | 2 | 3 | 4 | 5 | 6 | 7 | 8 |\
\|---|---|---|---|---|---|---|---|\
\| θ_k | 1.324718 | 1.465571 | 1.534158 | 1.570147 | 1.590005 | 1.601347 | 1.607983 |\
\
&#x20;   These increase to the golden ratio φ = 1.618034.\
&#x20; \- Part (i), the gap above 2, survives, because a sequence descending to 2 needs only one subsequence.\
&#x20; \- Corrected statement: for fixed (B, K), the accumulation points are countably many algebraic numbers, and none equals 2.\
\- \*\*The record dichotomy.\*\* [VERIFIED step by step] The points that needed checking:\
&#x20; \- At the end where the leftmost root is ≥ −2, the sign of f(−2) is (−1)^d.\
&#x20; \- R′ > c is a simple root of f + 1, since f′ > 0 beyond the last critical point. It is not an integer, because 2 < R′ < 3.\
&#x20; \- Irreducibility keeps ±2 out of the conjugates of R′, so R′ is a Salem trace of degree at most d.\
&#x20; \- In the case f(2) = −1, a last minimum lying beyond 2 forces a second crossing in (2, R), which gives the same contradiction.\
&#x20; \- Kronecker gives P(z) + z^d = ∏ Φ_j^{e_j}, with (z − 1)² dividing the product.\
\- \*\*Census test (63 numbers, all except Lehmer's are non-records).\*\*\
&#x20; \- f(2) = −1 for 48 of them.\
&#x20; \- 22 are in the second branch, including all 10 smallest. Lehmer: f + 1 = (x + 1)²(x − 1)(x − 2)(x + 2).\
&#x20; \- 32 have a minimum in (−1, 0).\
&#x20; \- 11 satisfy neither branch. This is allowed because they are not records.\
&#x20; \- \*\*Descent check:\*\* every census number with all minima ≤ −1 and f(2) ≤ −2 descends under f ↦ f + 1 to a smaller census Salem number:\
\
\| λ | f(2) | descends to |\
\|---|---|---|\
\| 1.252776 | −5 | 1.230391 |\
\| 1.285099 | −9 | 1.280638 |\
\| 1.292039 | −3 | 1.261231 |\
\| 1.312773 | −4 | 1.280638 |\
\| 1.315914 | −3 | 1.261231 |\
\
\- \*\*Second branch, quantitatively.\*\* Write f + 1 = g = (x − 2)h, where g is a product of real cyclotomic factors Ψ_n. Then R − 2 = 1/h(R) < 1/h(2), and h(2) = ∏ Φ_n(1) over the conductors n ≠ 1, with the factor x + 2 contributing 4.\
&#x20; \- The census values are h(2) ∈ {9, 16, 21, 24, 36}. Lehmer's number has conductors [1, 2, 3, 3, 6], so h(2) = 4·3·3 = 36.\
&#x20; \- So a second-branch sequence λ → 1 needs h(2) → ∞, that is, unboundedly many prime-power conductors among the factors of f + 1.\
&#x20; \- Dobrowolski only limits h(2) to polylogarithmic growth in d.\
\
\## 2. STRONGEST RIGOROUS DERIVATION\
\
\*\*Record descent lemma (interlacer version).\*\* Let λ be a degree record with R < 3 and trace polynomial f of degree d, with roots ρ_1 < … < ρ\_{d−1} < 2 < ρ_d = R. Let g ∈ ℤ[x] have degree at most d − 1 and strictly interlace f, with g(R) > 0. Then at least one of the following holds:\
\
&#x20;(a) (f + g)(2) ≥ 0;\
&#x20;(b) |g(−2)| > |f(−2)|.\
\
\*Proof.\*\
\- The residues w_k = g(ρ_k)/f′(ρ_k) are all positive. So (f + g)(ρ_k) = g(ρ_k) has the sign of f′(ρ_k). Hence f + g, which is monic of degree d, has one root in each interval (ρ\_{k−1}, ρ_k) and one root below ρ_1.\
\- Its largest root R′ lies in (ρ\_{d−1}, R). We have R′ > 2 if and only if (f + g)(2) < 0.\
\- Its smallest root is ≥ −2 if and only if (f + g)(−2) is zero or has the sign of f(−2), that is, |g(−2)| ≤ |f(−2)|.\
\- If both (a) and (b) fail, then R′ ∈ (2, R) ⊂ (2, 3) and all other roots of f + g lie in [−2, 2). Then R′ is the trace of a Salem number smaller than λ, of degree at most 2d. That contradicts the record. ∎\
\
\*\*The same statement in the codifferent.\*\* By Lagrange interpolation, g(x) = Σ_k w_k f(x)/(x − ρ_k). Here g ↔ β = g(ρ)/f′(ρ) is a bijection between ℤ[x]\_{\<d} and ℤ[ρ]^∨ = f′(ρ)⁻¹ℤ[ρ], and strict interlacing corresponds to β being totally positive. So a record admits no totally positive β ∈ ℤ[ρ]^∨ with both\
\
&#x20;(A) Tr(β/(ρ + 2)) ≤ 1, and\
&#x20;(B) σ_R(β)/(R − 2) < 1 + Σ\_{k≠R} σ_k(β)/(2 − ρ_k).\
\
The constant shift in the attachment is the case where the non-totally-positive element 1/f′(ρ) plays the role of β; there, real-rootedness comes from the depth condition instead of from interlacing.\
\
\*\*AM–GM threshold.\*\* For totally positive β ∈ ℤ[ρ]^∨,\
\
&#x20;Tr(β/(ρ + 2)) ≥ d·(|disc f|·|f(−2)|)^{−1/d}.\
\
So (A) is possible only if (|disc f|·|f(−2)|)^{1/d} ≥ d. On the census this ratio, (|disc f|·|f(−2)|)^{1/d}/d, ranges from 1.635 (Lehmer) to 2.38, so the bound never rules out a descent. Heuristically, for arcsine-distributed roots |disc f|^{1/d} ≈ d·e^{o(1)}, which would put a hypothetical sequence λ → 1 exactly at the threshold. This matches the discriminant bound |Δ| ≥ d^d for interlaced polynomials from your [Yat19].\
\
\## 3. THE EXACT OBSTRUCTION\
\
1\. \*\*Two branches, both arithmetic.\*\* A sequence of records λ_i → 1 must, for almost all i, either:\
&#x20;  \- have a shallow well (a local minimum in (−1, 0)) and admit no totally positive codifferent element satisfying (A) and (B); or\
&#x20;  \- be a cyclotomic translate f = (x − 2)h − 1, where h is a product of real cyclotomic factors with h(2) = ∏ Φ_n(1) → ∞.\
\
&#x20;  Neither is ruled out. In the first case, (A) sits exactly at the AM–GM threshold. In the second, all that is needed is an unbounded number of prime-power conductors, together with "all humps of g above 1", and no inequality is known that bounds h(2) under that hump condition.\
2\. \*\*What would close each branch.\*\*\
&#x20;  \- \*\*Shallow-well branch.\*\* An existence theorem: every Salem trace with λ < λ₀ has a totally positive β ∈ ℤ[ρ]^∨ with Tr(β/(ρ + 2)) ≤ 1 and condition (B). This is a sharpened (BL_B): a trace bound weighted by 1/(ρ + 2), plus an inequality at the R-embedding.\
&#x20;  \- \*\*Cyclotomic-translate branch.\*\* An extremal estimate: if g is a product of real cyclotomic factors with g(2) = 0 and every local maximum of g in (−2, 2) exceeds 1, then h(2) = g′(2) ≤ C. This is a Markov-type inequality restricted to cyclotomic polynomials.\
Both computations are done. The striking result is that the cyclotomic-translate branch appears to be finite. Up to trace degree 18 there are exactly 58 Salem traces of the form f = (x − 2)h − 1 with h a product of real cyclotomic factors. None has trace degree above 11, no conductor exceeds 30, and the largest h(2) is 36, attained by Lehmer's number. I also proved a short lemma that reduces finiteness of this branch to bounding the conductors.\
\
The interlacer descent is common on the census: 36 of 63 numbers descend to a known smaller Salem number, every move checked exactly. Every census number that admits no descent satisfies the record dichotomy, consistent with the lemma.\
\
\## 1. APPROACH REGISTRY\
\
\- \*\*Interlacer descent search.\*\* [DONE] For each census trace f, a mixed-integer program (scipy's milp, Chebyshev basis) looks for an integer g of degree d − 1 with leading coefficient ≥ 1 and all residues w_k > 0, subject to:\
&#x20; \- (A) Tr(β/(ρ + 2)) ≤ 1;\
&#x20; \- (B′) (f + g)(2) ≤ −1;\
&#x20; \- |g(−2)| ≤ |f(−2)|.\
\
&#x20; Every solution is then checked exactly in PARI: f + g is real-rooted, its roots lie in [−2, 2) ∪ {R′} with R′ ∈ (2, R), and the resulting λ′ is smaller than λ.\
\
&#x20; \*\*Result.\*\* 36 of 63 numbers descend, all confirmed exactly. All interlacers found have level 2 or 3, and every λ′ is an existing census number. Examples:\
\
\| λ | descends to |\
\|---|---|\
\| 1.219721 | 1.200027 |\
\| 1.235665 | 1.216392 |\
\| 1.237505 | 1.230391 |\
\| 1.276780 | 1.202617 |\
\| 1.298430 | 1.200027 |\
\
&#x20; The other 27 are infeasible; for these the solver proved infeasibility, it did not time out.\
&#x20; \- My first run reported spurious solutions with g = 0, inside the solver's tolerance. Forcing the leading coefficient ≥ 1 removed them.\
\- \*\*The constant shift f ↦ f + 1 on the infeasible ones.\*\* [DONE] It moves three more:\
&#x20; \- 1.252776 → 1.230391;\
&#x20; \- 1.296211 → 1.280638 (f + 1 has the factor x⁴ − 4x² − x + 1);\
&#x20; \- 1.303385 → 1.280638.\
\
&#x20; That leaves \*\*24 census numbers with no descent\*\*. All 24 satisfy the dichotomy:\
&#x20; \- 10 are cyclotomic translates: 1.176281, 1.188368, 1.200027, 1.202617, 1.216392, 1.240726, 1.255094, 1.261231, 1.267296, 1.280638;\
&#x20; \- 14 have a local minimum in (−1, 0), with shallowest minima between −0.011 and −0.635.\
\
&#x20; These numbers are not records, so this does not test the lemma's conclusion. It does confirm the contrapositive used in its proof: whatever fails the dichotomy descends by f + 1.\
\- \*\*Enumeration of cyclotomic translates.\*\* [DONE] Take g = (x − 2)^e ∏ Ψ_n^{m_n} with e ≤ 2. Multiplicities go up to 6 for linear factors, up to 3 for degree 2–3 factors, and up to 2 otherwise. Total degree is at most 18. I kept those g for which g − 1 is irreducible, has one root above 2, and has its other roots in (−2, 2).\
\
\| Maximum trace degree | Candidates tested | Salem traces found |\
\|---|---|---|\
\| 12 | 44,972 | 58 |\
\| 14 | 209,886 | 58 |\
\| 16 (tighter caps) | 431,126 | 58 |\
\| 18 | 2,063,948 | 58 |\
\
&#x20; \- Every run finds exactly the same 58 traces.\
&#x20; \- The largest trace degree among them is 11 (1.235665, 1.260284, 1.276780, all with e = 2). The largest conductor is 30.\
&#x20; \- The largest h(2) at each trace degree is: degree 4 → 15, degree 5 → 36, degree 6 → 18, degree 7 → 24, degree 8 → 15, degree 9 → 24, degree 10 → 9.\
&#x20; \- The 10 smallest, in order: 1.176281, 1.188368, 1.200027, 1.202617, 1.216392, 1.219721, 1.230391, 1.232614, 1.235665, 1.236318. All appear in the Salem census; the enumeration is independent of it.\
\
\## 2. STRONGEST RIGOROUS DERIVATION\
\
\*\*Lemma (degree bound for cyclotomic translates).\*\* Let g ∈ ℤ[x] be monic of degree d, with all roots in [−2, 2], and with exactly r distinct roots. If f = g − 1 has d − 1 roots in (−2, 2), then d ≤ 2r.\
\
\*Proof.\*\
\- Since g is real-rooted, g′ has exactly one zero strictly between each pair of consecutive distinct roots, and a zero of order m − 1 at each root of multiplicity m. That accounts for all d − 1 zeros of g′.\
\- So g is unimodal on each of the r − 1 gaps, and monotone on [−2, y₁).\
\- Hence g = 1 has at most 2(r − 1) + 1 solutions in (−2, 2), and d − 1 ≤ 2r − 1. ∎\
\
\*\*Corollary (reduction for the second branch).\*\* If f + 1 = ∏ Ψ_n^{m_n} is a Salem trace, then\
\
&#x20; d ≤ 2·Σ\_{distinct n} deg Ψ_n.\
\
So the cyclotomic translates are finite in number if and only if the conductors that occur are bounded. Multiplicities alone cannot make the degree large. In the data the slack 2r − d ranges from 1 to 10.\
\
\*\*Consequence for records, if the conductors are bounded.\*\* Every degree record with λ < λ_L would have to lie in the first branch: a local minimum in (−1, 0) and no interlacer descent. Equivalently, no totally positive β ∈ ℤ[ρ]^∨ satisfies (A) and (B).\
\
\## 3. THE EXACT OBSTRUCTION\
\
1\. \*\*Branch 2 (cyclotomic translates).\*\* The data support finiteness: 58 traces, maximum trace degree 11, unchanged from degree 12 through degree 18. To prove it, one needs a bound on the conductors.\
&#x20;  \- The mechanism to formalize: a conductor n puts a root of g at 2cos(2π/n) = 2 − 4π²/n² + O(n⁻⁴). Near x = 2, |g(x)| ≤ |x − 2|·h(x).\
&#x20;  \- The question is whether the humps of g next to 2 can stay above 1 when roots crowd toward 2. This needs control of h near 2 together with the slack 2r − d, which is the step I have not made rigorous.\
&#x20;  \- The enumeration caps multiplicities. The lemma makes large multiplicities costly but does not exclude them.\
2\. \*\*Branch 1 (shallow wells).\*\* Fourteen census numbers that admit no descent lie here, with λ from 1.2601 to 1.3126. Their interlacer programs are infeasible, so neither descent move reaches them. A sequence of records tending to 1 would have to live in this branch, with no totally positive codifferent element satisfying (A) and (B).\
&#x20;  \- This is a sharpened form of (BL_B).\
&#x20;  \- The descents found use interlacers of level 2 or 3. So the natural target is an existence theorem for level-2 or level-3 interlacers with Σ w_k/(ρ_k + 2) ≤ 1.\
3\. \*\*Next steps.\*\*\
&#x20;  \- (i) Prove the conductor bound for branch 2. A Markov or potential-theory estimate near x = 2, using that h has no roots in (y\_{d−1}, 2), looks like the right tool.\
&#x20;  \- (ii) On the 14 branch-1 numbers that admit no descent, compute the minimum of Tr(β/(ρ + 2)) over totally positive codifferent elements of level ≤ 3. This measures how far (A) is from holding.\

---

## 314 · Assistant

I’ll compare the cyclotomic roots just below \(2\) with the Salem trace just above \(2\). That comparison gives a conductor bound without estimating the individual humps. I’ll also check what the weighted trace condition implies about the level of a descent.

---

## 315 · Assistant

**The cyclotomic-translate branch is finite.** In fact, a stronger statement holds: if \(f\) is a Salem trace polynomial of degree \(d\) and its largest critical point is at most \(2\), then \(d<2{,}000{,}000\). This uses the location of one critical point and Voutier’s bound. It requires no enumeration of conductors or multiplicities.

For the unrestricted problem, this eliminates one of the two branches along any sequence of degree records tending to \(1\). There is also an integrality argument showing that, sufficiently near \(1\), **every interlacer satisfying your endpoint condition (A) automatically has level at most three**.

## 1. The derivative bound that eliminates the cyclotomic branch

Write the roots of \(f\) as
\[
-2<\rho_1<\cdots<\rho_{d-1}<2<R,\qquad R=\lambda+\lambda^{-1},
\]
and let \(c\in(\rho_{d-1},R)\) be the largest zero of \(f'\). The logarithmic derivative at \(c\) gives the exact identity
\[
             \frac1{R-c}=\sum_{i=1}^{d-1}\frac1{c-\rho_i}.
\]
Every denominator on the right is strictly less than \(c+2\). Consequently
\[
             R-c<\frac{c+2}{d-1}.
\]
If \(c\le2\), this immediately gives
\[
             R-2<\frac4{d-1},\qquad
             \log\lambda<\frac2{\sqrt{d-1}},
\]
where the second inequality uses \(R-2=2(\cosh(\log\lambda)-1)\ge(\log\lambda)^2\).

Now suppose \(g=f+1\) has all its roots in \([-2,2]\). Since \(g'=f'\), Rolle’s theorem gives exactly the hypothesis \(c\le2\), including when \(g\) has multiple roots. On the other hand, Voutier’s bound in Salem degree \(2d\) gives
\[
 \log\lambda>\frac14
       \left(\frac{\log\log(2d)}{\log(2d)}\right)^3 .
\]
At \(d=2{,}000{,}000\), the upper bound is below \(0.001415\), while the lower bound exceeds \(0.001434\). The contradiction persists for every larger \(d\). Indeed, writing \(u=\log(2d)\), the logarithmic derivative with respect to \(\log d\) of
\(\sqrt{d-1}(\log u/u)^3\) is
\[
 \frac{d}{2(d-1)}+\frac3u\left(\frac1{\log u}-1\right)
 >\frac12-\frac3u>0
\]
throughout that range.

This proves finiteness: there are only finitely many monic integer polynomials of bounded degree with all roots in \([-2,2]\), by the elementary symmetric coefficient bounds. It also proves the requested **conductor bound**. If \(\Psi_n\mid f+1\) for \(n\ge3\), then \(\varphi(n)/2\le d\). The elementary inequality \(\varphi(n)\ge\sqrt{n/2}\) gives \(n\le8d^2\). The degree bound is far too large to certify that the observed 58 examples are the complete list, but it does exclude an infinite family.

This also resolves an issue with the proposed endpoint argument. The inequality \(R-2<1/h(2)\) for \(h(2)>0\) does **not** imply that \(h(2)\to\infty\) when \(R\to2\). And when \((x-2)^2\mid g\), one has \(h(2)=0\). The derivative argument handles both multiplicities at once.

## 2. What a hypothetical record sequence must now do

Take a degree record with \(2<R<3\) and \(d\ge2{,}000{,}000\). Its last critical point satisfies \(c>2\). Since \(f(2)\) is a negative integer and \(f\) is strictly decreasing from \(2\) to \(c\),
\[
                  f(c)<f(2)\le-1.
\]
Thus \(f+1\) has a simple root \(R'\in(c,R)\), regardless of whether \(f(2)=-1\).

There is **exactly one** root of \(f+1\) above \(2\), since \(f+1\le0\) from \(2\) to \(c\) and is strictly increasing thereafter. There is also no root below \(-2\), by the sign and monotonicity on the leftmost interval. Now take the irreducible factor of \(f+1\) containing \(R'\). If that factor were totally real, its other roots would lie in \((-2,2)\). Since \(2<R'<3\), it has degree at least two, and its quadratic lift would give a smaller Salem number of degree at most \(2d\), contradicting the record.

Hence the surviving branch has a stronger necessary condition:

> **For every sufficiently high-degree small record, \(f+1\) has a unique root \(R'>2\), with \(R'<R\), and the irreducible factor containing \(R'\) has a nonreal conjugate.**

In particular, it is insufficient for a shallow well merely to create a nonreal pair somewhere in \(f+1\). That pair must obstruct descent **in the factor containing the new exterior root**. This gives an exact factor-level test for subsequent work.

## 3. Why levels two and three keep appearing

Let \(\beta\) be a totally positive element of \(\mathbb Z[\rho]^\vee\) satisfying
\[
                    \operatorname{Tr}\frac{\beta}{\rho+2}\le1,
\]
and put \(j=\operatorname{Tr}\beta\). Both \(j\) and \(\operatorname{Tr}(\beta\rho)\) are integers by the definition of the codifferent. Strict weighted Cauchy–Schwarz gives
\[
  j^2<
  \operatorname{Tr}\!\bigl(\beta(\rho+2)\bigr)
  \operatorname{Tr}\!\left(\frac{\beta}{\rho+2}\right)
  \le \operatorname{Tr}(\beta\rho)+2j.
\]
Also \(\operatorname{Tr}(\beta\rho)<jR\), so \(j<R+2\). For \(R<3\), only \(j=1,2,3,4\) are possible. If \(j=4\), the displayed inequality forces
\[
               \operatorname{Tr}(\beta\rho)\ge9,\qquad 4R>9.
\]
Therefore **\(R\le9/4\) forces \(j\le3\)**. This covers the entire range relevant to a sequence tending to \(1\). In that range, a search over levels one through three exhausts *all* interlacers satisfying (A). The numerical minima of the weighted trace for the fourteen census cases remain unverified here.

The unrestricted gap is still open. What has changed is that **conductor growth can be removed from the list of outstanding mechanisms**. A sequence of records tending to \(1\) must eventually have a shallow well, must defeat the constant shift through a nonreal conjugate in one specified irreducible factor, and must defeat every endpoint-admissible interlacer descent at levels one through three.

---

## 316 · User

Continue. See also below

The new result is correct. A Salem trace whose largest critical point c is at most 2 has degree below 2·10⁶. That includes every cyclotomic translate, so the cyclotomic-translate branch is finite. The level-≤3 restriction is also correct. One of my own earlier claims was wrong, as the attachment notes: from R − 2 = 1/h(R) one cannot conclude h(2) → ∞.\
\
On the census, the new test (the irreducible factor of f + 1 that contains its root R′ > 2) finds 4 descents I had missed. All 14 numbers that still admit no descent pass every record test so far. That suggests these tests do not by themselves constrain records near 1.\
\- Bound from the critical point. [VERIFIED] \
&#x20; \- Since f′(c) = 0, we have Σ 1/(c − ρ) = 0 over all roots. Every term c − ρ_i lies in (0, c + 2), which gives R − c < (c + 2)/(d − 1).\
&#x20; \- If c ≤ 2, then R − 2 < 4/(d − 1), and since R − 2 = 2cosh L − 2 ≥ L², we get L < 2/√(d − 1).\
&#x20; \- If all roots of f + 1 lie in [−2, 2], then c ≤ 2 by Gauss–Lucas applied to g′ = f′.\
&#x20; \- Voutier's bound log M(α) > ¼(log log D/log D)³ with D = 2d. At d = 2·10⁶ I recomputed 0.0014142 < 0.0014344 in this order: the upper bound from c ≤ 2 is smaller than the lower bound, which is the contradiction. The function stays increasing beyond that, because ½ − 3/u > 0 for u = log 2d > 6.\
&#x20; \- The conductor bound n ≤ 8d² is correct, using φ(n) ≥ √(n/2).\
&#x20; \- This strictly extends the cyclotomic case: 30 of the 63 census traces have c ≤ 2, which is more than the 22 cyclotomic translates.\
\- My earlier claim that branch 2 needs h(2) → ∞. [WITHDRAWN] It argued in the wrong direction. Equality (x − 2)² | g also gives h(2) = 0.\
\- The R′-factor criterion for records with c > 2. [VERIFIED] On (2, c), f is strictly decreasing, because the previous critical point lies below ρ\_{d−1} < 2. Hence f(c) < f(2) ≤ −1, so f + 1 has a unique root R′ above 2, with R′ ∈ (c, R), and no root below −2. If the irreducible factor containing R′ were totally real, it would give a smaller Salem trace. \
&#x20; Census test.\
&#x20; \- 7 traces descend through a totally real R′-factor: 1.285099, 1.286730, 1.296211, 1.299745, 1.303385, 1.304698 and 1.310181. Each lands on 1.280638, 1.240726 or 1.230391.\
&#x20; \- Four of these are new; my earlier constant-shift check only covered f(2) ≤ −2. They are 1.286730 → 1.240726, 1.299745 → 1.230391, 1.304698 → 1.280638 and 1.310181 → 1.280638. Their interlacer descents had already been found.\
&#x20; \- 24 traces have an R′-factor with 2 to 10 nonreal roots, so they pass this record test.\
\- Condition (A) forces level ≤ 3 when R ≤ 9/4. [VERIFIED] \
&#x20; \- Strict Cauchy–Schwarz gives j² < Tr(βρ) + 2j < jR + 2j, where j = Tr β is the level.\
&#x20; \- For j = 4 this forces Tr(βρ) ≥ 9 and so 4R > 9. A by-product: j = 2 requires Tr(βρ) ≥ 1, and j = 3 requires Tr(βρ) ≥ 4.\
\- The (A)/(B) gap on the census. [DONE] This is an exact identity plus a MILP over levels 1–3. \
&#x20; \- Identity. Tr(β/(ρ + 2)) = −g(−2)/f(−2). So (A) says exactly |g(−2)| ≤ |f(−2)|, and the minimal weighted trace is a rational number with denominator |f(−2)|. The values seen include 10/7, 21/19, 6/5 and 30/23.\
&#x20; \- Results for the 14 numbers with no descent, at levels j ≤ 3. \
&#x20;   \- For 1.285199, 1.285235, 1.292419, 1.292901, 1.303283, 1.306474, 1.308071 and 1.308966, condition (A) fails at every level. The minimal ratio is between 1.105 and 2.\
&#x20;   \- For 1.260104, 1.284617, 1.285409, 1.291741, 1.305131 and 1.312567, (A) holds with equality at level 2. But then the minimum of (f + g)(2) is 0, 4 or 8, never ≤ −1, so (B) fails.\
&#x20; \- The five smallest. In every case the minimum of (A) is exactly 1, at level 2 or 3. In each the j-level that satisfies (A) gives (f + g)(2) ≥ 0, so (B) fails. Lehmer's number gives 0, 4 and 84 at levels 1–3.\
Theorem (verified). Let f be the trace polynomial of a Salem number, of degree d, and let c be its largest critical point. Then R − c < (c + 2)/(d − 1). If c ≤ 2, then d < 2·10⁶. In particular, there are finitely many Salem traces with f + 1 a product of real cyclotomic factors, and all their conductors satisfy n ≤ 8d².\
\
Necessary conditions for a degree record with λ < λ_L and d ≥ 2·10⁶.\
1\. c > 2. Quantitatively, c − 2 > L² − (c + 2)/(d − 1) ≥ (1/16)(log log 2d/log 2d)⁶ − 5/(d − 1).\
2\. f + 1 has a unique root R′ ∈ (c, R), and its irreducible factor has a nonreal root.\
3\. No interlacer g with Tr g ≤ 3 satisfies both |g(−2)| ≤ |f(−2)| and (f + g)(2) ≤ −1.\
On the census, all 14 numbers that admit no descent satisfy conditions 2 and 3. In the data, (A) and (B) are each satisfiable on their own but never together: whenever an interlacer meets (A), it also has (f + g)(2) ≥ 0.\
1\. The surviving branch is generic, not exceptional. Nothing in the three conditions above is known to become harder to satisfy as d grows. A heuristic indicates the opposite. \
&#x20;  \- For an interlacer of level j, we have g(−2)/f(−2) = −Σ w_k/(ρ_k + 2), and (B) amounts to 1 + Σ_k w_k/(2 − ρ_k) > 0, where the R-term w_R/(2 − R) is the only negative one.\
&#x20;  \- For roots spread out like the arcsine distribution, both sums diverge unless the weights avoid both ends of [−2, 2]. In addition w_R must be at most about R − 2 ≈ L².\
&#x20;  \- So a descent interlacer needs weights that are both small and placed very precisely. Without descent becoming impossible, records would satisfy conditions 2 and 3 easily, and the record sieve alone cannot give the gap.\
2\. The descent moves can be widened, but have not been yet. \
&#x20;  \- The constant shifts f + k with 1 ≤ k < |f(c)| place one root of f + k in (c, R), plus a second one in (2, c) once k ≥ |f(2)|.\
&#x20;  \- Interlacer shifts can be combined with constant shifts.\
&#x20;  \- Each extra move adds a condition records must satisfy. What is missing is an existence theorem: some move always produces a totally real factor with its other roots in (−2, 2). Proving that would amount to a positive-density statement on how such polynomials factor, and no tool for it is available. This is the arithmetic core of (BL_B), reached here from the record side.\
3\. Next computation. Compute |f(c)| over the census and, for every k < |f(c)|, the factor of f + k containing a root in (2, R). The question is whether the 14 numbers with no descent are caught by some k ≥ 2. If none are, then shifts at depth |f(c)| are as weak as the single shift, and the record approach has run out of descent moves to try.

---

## 317 · Assistant

I’ll look for the census polynomials so I can test the higher shifts exactly. I’ll also check whether the last critical value gives a lower bound on how many shifts a hypothetical high-degree record must survive.

---

## 318 · Assistant

For a hypothetical sequence of Salem numbers tending to \(1\), **the last well becomes exponentially deeper than any integer shift that could produce a Salem descent**. Thus \(|f(c)|\) substantially overstates the number of viable shifts. There is a smaller cutoff, computable exactly from the part of \(f\) on \([-2,2]\).

This also matters for the census test. Once \(k>|f(2)|\), there can be **two** roots of \(f+k\) in \((2,R)\). Either can give a descent if its own irreducible factor has the required signature. Testing only the largest root can miss one.

### An exact cutoff for every degree

Let \(f\) be the trace polynomial, let \(2<R<3\) be its exterior root, and define
\[
             K(f)=\left\lfloor-\min_{-2\le x\le2}f(x)\right\rfloor .
\]
If a positive integer shift \(f+k\) yields a smaller Salem trace in \((2,R)\), then
\[
                              k\le K(f).
\]

Indeed, a root \(R'\in(2,R)\) cannot be an integer. If it is a Salem trace, it has at least one other conjugate \(u\in(-2,2)\). Since \(f(u)+k=0\), the bound follows. It applies even when other factors of \(f+k\) have nonreal roots.

There is a second exact shortcut for a census with known candidate targets. For each smaller trace polynomial \(h\), compute the remainder
\[
                              f\bmod h.
\]
There is a shift landing on \(h\) **if and only if** this remainder is a negative integer constant. Its negative is the unique shift. This tests *all* positive shifts to known targets in one division per pair, including descents through the smaller exterior root. Factoring the shifts up to \(K(f)\) then checks for targets absent from the list.

### How deep the last well must be

Write \(\Delta=R-2\), let \(c\) be the last critical point, and put \(x=2+\Delta/2\). The factorization of \(f\) gives
\[
 \frac{|f(x)|}{|f(2)|}
 =\frac12\prod_{i<d}
       \left(1+\frac{\Delta}{2(2-\rho_i)}\right)
 >\frac12\left(1+\frac{\Delta}{8}\right)^{d-1}.
\]
Here \(-2<\rho_i<2\), and \(|f(2)|\ge1\) by integrality. Since \(c\) minimizes \(f\) between its last two roots,
\[
                     |f(c)|>
                     \frac12\left(1+\frac{\Delta}{8}\right)^{d-1}.
\]
This needs no equidistribution hypothesis. With \(L=\log\lambda\), we have \(\Delta\ge L^2\). Thus along a sequence \(\lambda\to1\),
\[
                         \log |f(c)|\gg dL^2
\]
for sufficiently large \(d\), by Voutier’s lower bound on \(L\).

### How large a viable shift can be

Uniformly for Salem numbers below any fixed upper bound,
\[
                   \log\max\{1,K(f)\}=O(\sqrt d\,\log d).
\]
Here the integrality of the **original** Salem polynomial supplies the estimate.

To see this, write \(n=2d\), let \(z_1,\ldots,z_{n-2}\) be its unit-circle roots, and set \(S_j=\sum_a z_a^j\). The absolute discriminant is at least one. The factors involving either of the two real roots contribute at most \(e^{O(n)}\), so
\[
                 \sum_{a\ne b}-\log|z_a-z_b|\le O(n).
\]
With \(r=1-1/n\), expand the smoothed logarithmic kernel. Using
\(|1-rw|\ge\sqrt r\,|1-w|\) for \(|w|=1\) and keeping the diagonal terms gives
\[
                  \sum_{j\ge1}\frac{r^j|S_j|^2}{j}=O(n\log n).
\]
Cauchy–Schwarz and \(\sum r^j/j=\log n\) now give, uniformly in \(\theta\),
\[
 \log\prod_a|1-e^{-i\theta}z_a|
 \le O(1)+\sum_{j\ge1}\frac{r^j|S_j|}{j}
 =O(\sqrt n\,\log n).
\]
Restoring the two real factors and using
\(\lvert f(2\cos\theta)\rvert=\lvert P(e^{i\theta})\rvert\) proves the claim.

Combining the two bounds with Voutier gives the separation
\[
       \boxed{\displaystyle
       \frac{\log\max\{1,K(f)\}}{\log|f(c)|}\longrightarrow0}
       \qquad(\lambda\to1).
\]
In particular, for **every** fixed \(\eta>0\), eventually every shift capable of descent satisfies \(k<|f(c)|^\eta\). Almost the entire range suggested by the last critical value can be discarded before factoring anything.

For the fourteen census cases, I could not access the trace-polynomial coefficient files because the workspace was offline. The rounded Salem numbers in the message do not determine exact polynomial remainders, so I have no verified count of new \(k\ge2\) descents. The unrestricted obstruction is now sharper: a hypothetical record has an enormous supply of shifts producing an exterior root, but only the bulk range \(1\le k\le K(f)\) can also supply its required conjugates. The argument does not yet force a successful shift in that range.

---

## 319 · User

The published environment changed, so a new draft based on the latest published version is now loaded in this chat. Reapply the environment changes we discussed in this conversation to this new draft, preserving the newer published changes. Ask me if the changes conflict. My unsaved editor changes haven’t been applied to this draft.

---

## 320 · Assistant

I’ll use the cloud environment setup skill to compare the new draft with the setup changes discussed here and check for conflicts before saving.

---

## 321 · Assistant

The new draft already includes `pav10/noninterlacing` on `claude/gracious-bell-dtupae`, the repository and branch requested in this chat. I found no other agreed configuration edits to reapply, so no draft update was needed and there was no conflict. Your unsaved editor changes are outside this comparison.

---

## 322 · User

Everything in the attachment is correct. One step needed a clarification, which I supply below: why the smoothed bound costs only O(1). On the census, the exact shift tests find exactly one descent with k ≥ 2, and nothing outside the census:\
\- 1.291741 descends to Lehmer's number, because Lehmer's trace polynomial divides f + 2.\
\- That leaves 13 census numbers that admit no descent.\
\
The census wells are shallow, with |f(c)| ≤ 44. So the exponential separation proved here is an asymptotic statement and is not yet visible in the data.\
\
\## 1. APPROACH REGISTRY\
\
\- \*\*Cutoff K(f) = ⌊−min\_{[−2,2]} f⌋.\*\* [VERIFIED] A descending root R′ ∈ (2, R) has degree ≥ 2, so it has a conjugate u ∈ (−2, 2) with f(u) = −k.\
\- \*\*Remainder test.\*\* [VERIFIED] h divides f + k exactly when f mod h is the constant −k. Positivity of k is automatic, since f(R_h) < 0 for R_h ∈ (2, R).\
\- \*\*Depth lower bound.\*\* [VERIFIED]\
&#x20; \- At x = 2 + Δ/2 the factor from the exterior root is exactly ½, and each interior factor exceeds 1 + Δ/8 because 2 − ρ_i < 4.\
&#x20; \- The point x lies in (ρ\_{d−1}, R), where c minimizes f. So |f(c)| > ½(1 + Δ/8)^{d−1}|f(2)|.\
&#x20; \- Combined with Voutier's bound, dL² → ∞, so log|f(c)| ≫ dL².\
\- \*\*Upper bound log K(f) = O(√d log d).\*\* [VERIFIED, with one step made explicit]\
&#x20; \- The energy bound follows from |disc| ≥ 1. The smoothing uses |1 − rw| ≥ √r |1 − w|, which gives Σ_j r^j|S_j|²/j = O(n log n) with n = 2d. Cauchy–Schwarz against Σ_j r^j/j = log n then gives the O(√n log n) bound.\
&#x20; \- The step written "O(1) + …" is the maximum modulus principle. The supremum of |P| on |z| = 1 is at most its supremum on |z| = 1/r. There the product equals r^{−n} ∏ |1 − r e^{−iθ} z_a|, and n log(1/r) = O(1).\
&#x20; \- The two real roots contribute a bounded factor, since λ is bounded.\
\- \*\*Census computation.\*\* [DONE] For all 63 traces I computed K(f) and |f(c)|. I then ran the exact remainder test against every smaller census trace, and factored f + k for every 1 ≤ k ≤ K(f), looking for any factor that is a Salem trace with its exterior root in (2, R). This covers both possible exterior roots once k > |f(2)|.\
&#x20; \- \*\*Factor descents (all agree with the remainder test):\*\*\
\
\| λ | k | descends to |\
\|---|---|---|\
\| 1.252776 | 1 | 1.230391 |\
\| 1.285099 | 1 | 1.280638 |\
\| 1.286730 | 1 | 1.240726 |\
\| 1.292039 | 1 | 1.261231 |\
\| 1.296211 | 1 | 1.280638 |\
\| 1.299745 | 1 | 1.230391 |\
\| 1.303385 | 1 | 1.280638 |\
\| 1.304698 | 1 | 1.280638 |\
\| 1.310181 | 1 | 1.280638 |\
\| 1.312773 | 1 | 1.280638 |\
\| 1.315914 | 1 | 1.261231 |\
\| 1.291741 | \*\*2\*\* | 1.176281 (Lehmer) |\
\
&#x20; \- No descent leads to a Salem number outside the census, and no descent uses the smaller exterior root.\
&#x20; \- \*\*Ranges:\*\* K(f) runs from 1 to 41, the largest being 1.286396 with K = 41. |f(c)| runs from 1.00 to 43.98.\
&#x20; \- K(f) often exceeds |f(c)|. For example 1.282496 has K = 21 and |f(c)| = 1.02. So at these degrees the deepest well lies inside (−2, 2), not at c.\
\
\## 2. STRONGEST RIGOROUS DERIVATION\
\
\*\*Proposition (shift separation).\*\* Let λ < λ₀ be a Salem number with trace polynomial f of degree d. Then:\
1\. Every constant shift that produces a descent has 1 ≤ k ≤ K(f) ≤ sup\_{[−2,2]} |f| = e^{O(√d log d)}.\
2\. |f(c)| > ½(1 + Δ/8)^{d−1}, with Δ = R − 2 ≥ L².\
3\. Along any sequence λ → 1, log K(f)/log|f(c)| → 0, by Voutier's bound.\
\
\*\*Updated census picture.\*\* Of the 63 numbers:\
\- 37 descend by an interlacer of level 2 or 3, or by a constant shift with k ≤ 2;\
\- 13 admit neither, at levels ≤ 3 and over the whole range of constant shifts up to K(f): 1.260104, 1.284617, 1.285199, 1.285235, 1.285409, 1.292419, 1.292901, 1.303283, 1.305131, 1.306474, 1.308071, 1.308966 and 1.312567;\
\- the remaining 13 are the smallest numbers and those with c ≤ 2, which descend to nothing in the list.\
\
Every descent found lands on one of the six numbers 1.176281, 1.200027, 1.216392, 1.230391, 1.240726 and 1.280638 (interlacer moves) or 1.261231 (constant shifts).\
\
\## 3. THE EXACT OBSTRUCTION\
\
1\. \*\*The record route now has a complete list of moves but no forcing theorem.\*\* For a record near 1 the possible moves are:\
&#x20;  \- interlacer shifts of level ≤ 3, forced by (A) together with Cauchy–Schwarz;\
&#x20;  \- constant shifts 1 ≤ k ≤ e^{O(√d log d)};\
&#x20;  \- their combinations.\
\
&#x20;  Each move must fail. Failure means the relevant irreducible factor of f + v has a nonreal root, or a root outside [−2, 2].\
2\. \*\*The missing statement is about factorization, not size.\*\* One would need: for f a Salem trace near 1, some f + v in this finite family has an irreducible factor whose roots all lie in [−2, 2], apart from one root in (2, R).\
&#x20;  \- Nothing in the theory of polynomial factorization forces this.\
&#x20;  \- The census suggests it fails often. A third of the numbers below 1.313 admit no descent, and the successful descents always use k ≤ 2 or level ≤ 3.\
&#x20;  \- Proving the forcing statement would itself be a structure theorem for Salem traces near 1, and nothing in the record route supplies one.\
3\. \*\*Conclusion for the record branch.\*\* These sieves give strong necessary conditions:\
&#x20;  \- c > 2;\
&#x20;  \- a nonreal root in the factor of f + 1 that contains R′;\
&#x20;  \- no admissible interlacer of level ≤ 3;\
&#x20;  \- no viable constant shift below e^{O(√d log d)}.\
\
&#x20;  None of these is incompatible with λ → 1. The remaining arithmetic input is the same as before: an existence statement for totally positive codifferent elements with controlled values at ±2, which is (BL_B) in endpoint form.\
\
Script: \`[private workspace]/records/shift_cutoff.py\`. Nothing was committed.

---

## 323 · Assistant

I’ll check the mixed moves on the thirteen traces. A shift \(f+g+k\) can be tested for divisibility by a known smaller trace before factoring, which lets us look for descents that the two separate searches missed.

---

## 324 · Assistant

I found a level-two or level-three witness with \(k=1\) for each of the thirteen traces. I’ll independently verify the identities and root ordering, and check \(k=0\) under the same factor-based rule so the two effects can be distinguished.

---

## 325 · Assistant

**All thirteen traces on the no-descent list admit a descent.** For every one, I found an integer polynomial \(g\) of level two or three that strictly interlaces \(f\), such that \(f+g\) has a smaller Salem trace as an irreducible factor. I also found a separate witness for \(f+g+1\) in all thirteen cases. All 26 certificates passed exact verification.

The distinction is the endpoint condition **(A)**. It controls the smallest root of the *whole polynomial* \(f+g\). In every one of the thirteen unshifted certificates, \(f+g\) has a root below \(-2\), but that root belongs to the cofactor. The factor containing the exterior root \(R'\in(2,R)\) has exactly the required Salem signature. This explains why the earlier infeasibility results and the new descents agree.

### The thirteen unshifted descents

| Source \(\lambda\) | Smaller Salem number | Level of \(g\) |
|---:|---:|---:|
| 1.260104 | 1.176281 | 3 |
| 1.284617 | 1.176281 | 2 |
| 1.285199 | 1.176281 | 3 |
| 1.285235 | 1.176281 | 2 |
| 1.285409 | 1.176281 | 2 |
| 1.292419 | 1.176281 | 2 |
| 1.292901 | 1.188368 | 3 |
| 1.303283 | 1.176281 | 2 |
| 1.305131 | 1.176281 | 3 |
| 1.306474 | 1.176281 | 3 |
| 1.308071 | 1.200027 | 3 |
| 1.308966 | 1.176281 | 2 |
| 1.312567 | 1.176281 | 3 |

For example, take the trace polynomial \(f\) of \(1.284616550926\ldots\), and let \(h\) be Lehmer’s trace polynomial. Put
\[
 q=x^4+x^3-4x^2+1,\qquad g=hq-f.
\]
Then \(g\) has level two and strictly interlaces \(f\). The endpoint tests give
\[
 -\frac{g(-2)}{f(-2)}=8,\qquad (f+g)(2)=-9.
\]
Condition (A) fails by a factor of eight, yet \(f+g=hq\) gives the descent to Lehmer. The same phenomenon occurs across the table.

I used Mossinghoff’s published coefficients. The numerical search proposed witnesses, and a separate verifier checked the polynomial identities over \(\mathbb Z\), irreducibility of the source and target, strict interlacing by rational root isolation, and the ordering and signatures of their exterior roots. The coefficients and verifier are available here. [Certificates](/workspace/shared/record-descents/certificates.json) · [Exact verifier](/workspace/shared/record-descents/verify.py) · [Source polynomials](https://github.com/mossinghoff/Mahler-Measure-Database/blob/598fbc5ba96de6094a67e9a928a6f48f4055e02c/SalemList.txt)

### An exact criterion when the level is unrestricted

There is a theoretical consequence that removes the cofactor search altogether. Let \(f\) have roots \(\rho_1<\cdots<\rho_d=R\). Fix a smaller Salem trace polynomial \(h\) of degree \(e<d\), with exterior root \(R'\in(2,R)\). Then the following are equivalent:

1. Some positive-leading integer \(g\) strictly interlaces \(f\), and \(h\mid f+g\).
2. The roots of \(h\) occupy distinct slots among
   \[
   (-\infty,\rho_1),\quad(\rho_1,\rho_2),\quad\ldots,\quad(\rho_{d-1},R).
   \]

Necessity follows because \(f+g\) has exactly one root in each of these slots. For sufficiency, there is a small distinction according to the first slot.

If \(h\) leaves the first slot empty, choose a rational point in each unused *bounded* slot and let \(u\) be the monic polynomial with those points as roots. Then \(hu\) has one root in every bounded gap of \(f\), so \(hu(\rho_i)\) has the sign of \(f'(\rho_i)\). Put \(s=d-e\) and choose a sufficiently large positive integer \(N\) clearing the denominators of \(u\). The polynomial
\[
             q=x^s+Nu,\qquad g=hq-f
\]
is integral, and \(g(\rho_i)\) has the sign of \(f'(\rho_i)\) for every \(i\). Hence \(g\) strictly interlaces \(f\), and \(f+g=hq\).

If \(h\) occupies the first slot, its roots leave \(s\) bounded slots empty. In that case the slot condition alone does **not** give the same construction: \(q\) must be monic of degree \(s\) with all its roots in those prescribed bounded intervals, and rounding need not preserve them. Thus the equivalence as stated requires the additional hypothesis that \(h\) leaves the first slot empty. Without it, condition 2 is necessary, and existence of that monic integer \(q\) is the remaining requirement.

For the unrestricted Salem problem, the clean sufficient criterion is therefore this: **a smaller Salem trace factor whose conjugates occupy distinct bounded gaps of \(f\) can always be completed to an integer interlacer descent.** Once such a factor is available, neither endpoint admissibility nor a separate integral factorization argument is needed. The construction gives no uniform level bound. The thirteen certificates show that levels two and three already suffice for these examples, even where endpoint admissibility excludes every descent.

What remains open is the existence of the smaller factor for a hypothetical record near \(1\). The computation removes the thirteen reported obstructions to factor-based descent. It does not show that compatible smaller Salem factors must exist in high degree.

---

## 326 · User

# Files pasted by the user:

Uploaded pasted text: {"pointer":"sediment://file_00000000217082109a8796e7e0228e15","fileName":"Pasted text.txt","preview":"All 26 certificates pass exact verification, so my claim that 13 census numbers…"}

## My request:
Continue

---

## 327 · Assistant

I’ll read the new verification and check what the slot criterion can tell us about finding a smaller factor without choosing one in advance.

---

## 328 · Assistant

The search has already found descents by prescribing the factor with a root below \(-2\), using only the source polynomial as input. I’ll finish checking which of the thirteen admit this construction with a linear, quadratic, or cubic prescribed factor.

---

## 329 · Assistant

**Ten of the thirteen traces admit an intrinsic descent that does not take a smaller Salem number as input.** The search prescribes a quadratic or cubic factor \(q\) that carries the unwanted root below \(-2\). It then constructs a monic quotient \(H\) and extracts the smaller Salem trace from \(H\). There is also a signed-codifferent formulation that dispenses with \(q\) altogether. In that formulation, one can exhibit a rational solution for every hypothetical sequence tending to \(1\). The unresolved step is integrality.

### Constructing the quotient before knowing the target

Given the source polynomial \(f\), choose a monic \(q\) with one root below \(-2\) and all its other roots in \((-2,2)\). Search for a monic integer \(H\) of degree \(d-\deg q\) satisfying
\[
  \operatorname{sgn}\bigl(q(\rho_i)H(\rho_i)\bigr)
       =\operatorname{sgn} f'(\rho_i)\quad(1\le i\le d),
  \qquad H(2)\le-1.
\]
These are linear inequalities in the coefficients of \(H\). The signs put one root of \(qH\) below \(\rho_1\) and one in every successive gap of \(f\). The prescribed \(q\) takes the leftmost root. Since \(H(2)<0\), \(H\) takes a root in \((2,R)\), and all its other roots lie in \((-2,2)\). For \(R<3\), the exterior root is nonintegral, so its irreducible factor gives a smaller Salem number. Factorization identifies the target **after** the inequalities have guaranteed its signature.

For example, the source \(1.284616550926\ldots\) gives
\[
\begin{aligned}
 q&=x^2+3x+1,\\
 H&=x^7-x^6-6x^5+5x^4+9x^3-5x^2-3x+1\\
  &=(x^2-x-1)(x^5-5x^3+4x-1).
\end{aligned}
\]
Here \(H(2)=-1\), \(qH-f\) strictly interlaces \(f\) at level two, and the quintic gives \(1.216391661\ldots\).

| Source | Recovered target | \(\deg q\) |
|---:|---:|---:|
| 1.260104 | 1.240726 | 2 |
| 1.284617 | 1.216392 | 2 |
| 1.285235 | 1.284617 | 2 |
| 1.285409 | 1.267296 | 2 |
| 1.292419 | 1.230391 | 3 |
| 1.303283 | 1.176281 | 2 |
| 1.305131 | 1.216392 | 2 |
| 1.306474 | 1.256221 | 3 |
| 1.308966 | 1.230391 | 3 |
| 1.312567 | 1.252776 | 2 |

I verified all ten identities, strict interlacings, irreducible target factors, and root orderings exactly. The bounded search left \(1.285199\), \(1.292901\), and \(1.308071\) unresolved by this construction. Those three outcomes are not infeasibility certificates. [Exact certificates](/workspace/shared/left-factor-descents/certificates.json) · [Independent verifier](/workspace/shared/left-factor-descents/verify.py)

### A signed-codifferent criterion with no prescribed factor

The quadratic case yields a simpler arithmetic statement. Write \(\rho=\lambda+\lambda^{-1}\), and order the embeddings by \(\rho_1<\cdots<\rho_d\). Seek \(\gamma\in\mathbb Z[\rho]^\vee\) satisfying
\[
 \operatorname{Tr}\gamma=0,\qquad
 \operatorname{Tr}(\rho\gamma)=1,\qquad
 \operatorname{Tr}\!\left(\frac{\gamma}{2-\rho}\right)>0,
\]
with exactly one sign change in the ordered embeddings of \(\gamma\).

**Such a \(\gamma\) gives a descent.** Indeed, form
\[
 H(x)=f(x)\sum_i\frac{\gamma_i}{x-\rho_i}.
\]
Codifferent membership gives integral coefficients. The first two moments make \(H\) monic of degree \(d-2\). At each source root, \(H(\rho_i)=\gamma_i f'(\rho_i)\). Across each gap where \(\gamma_i\) keeps its sign, \(H\) changes sign. There are exactly \(d-2\) such gaps, accounting for every root of \(H\). Finally, \(f(2)<0\) and the third trace inequality give \(H(2)<0\). Its exterior root therefore supplies the desired factor.

In particular, for a small degree record, **every** codifferent element with these first two moments and one sign change must have endpoint trace at most zero. Equivalently, every associated monic \(H\) has all roots in \([-2,2]\) and its reciprocal lift is cyclotomic. This condition refers only to the source order.

### The real inequalities can be satisfied explicitly

Put \(m=\operatorname{Tr}(\rho)/d\), \(V=\sum_i(\rho_i-m)^2\), and take
\[
                         \gamma_0=\frac{\rho-m}{V}.
\]
Its first two moments are exactly \(0,1\), and its embeddings have exactly one sign change. Along **every** hypothetical Salem sequence \(\lambda\to1\), it eventually satisfies the endpoint inequality as well. To see the sign, use
\[
 (2-m)V\operatorname{Tr}\!\left(\frac{\gamma_0}{2-\rho}\right)
   =\sum_i\frac{(\rho_i-m)^2}{2-\rho_i}
   \ \ge\
   \frac{V-(R-m)^2}{4}-\frac{(R-m)^2}{R-2}.
\]
Arcsine equidistribution gives \(m\to0\) and \(V/d\to2\). Voutier gives \(d(R-2)\to\infty\). The positive term is therefore of order \(d\), and the negative term is \(o(d)\).

The associated monic polynomial is explicitly
\[
                      H_0(x)=\frac{(x-m)f'(x)-df(x)}{V}.
\]
Thus the required root configuration already occurs over \(\mathbb Q\), with a denominator dividing the explicit integer \(dV=d\operatorname{Tr}(\rho^2)-(\operatorname{Tr}\rho)^2\). I tested the canonical numerator on Mossinghoff’s 72 listed polynomials. It was negative at \(2\) in 31 cases; none of those 31 yielded a monic exterior factor. [Canonical polynomial calculation](/workspace/shared/left-factor-descents/variance.py)

The arithmetic question is now narrower than forcing a favorable factorization: **does the region containing \(\gamma_0\) contain a codifferent point with the same two moments, one sign change, and positive endpoint trace?** An affirmative answer for all sufficiently small Salem traces would rule out a sequence of degree records tending to \(1\). The ten certificates establish that this style of construction can recover a smaller trace from the source alone. They do not establish that lattice-point assertion in high degree.

---

## 330 · User

Continue, perhaps focusing on the arithmetic question.

---

## 331 · Assistant

I’ll work on the integral moment conditions directly, especially whether arithmetic in a subfield can obstruct a sign-change pattern even when the rational candidate satisfies every inequality.

---

## 332 · Assistant

The arithmetic test shows two different outcomes. For one degree-22 source, no integral point gives descent in any one-sign-change chamber. For a degree-23 source, exactly one chamber works, and it differs from the canonical one. I’ll check the enumeration across the full range where the published Salem list is complete.

---

## 333 · User

Continue and see whether this is at all related to us [https://arxiv.org/pdf/1304.4132](https://arxiv.org/pdf/1304.4132)

---

## 334 · Assistant

I’ll read the paper and check its hypotheses against the signed-codifferent problem, including the degree-22 example where the one-sign-change condition fails.

---

## 335 · Assistant

Yes. Marcus, Spielman and Srivastava’s *Interlacing Families I* applies directly to the **real-rooted selection** part of our problem. In fact, our canonical rational polynomial is the average of an explicit interlacing family. The arithmetic issue is whether one can choose **integral** members of such a family. For one of our census examples, I can now prove that this replacement is impossible in every one-sign-change chamber. [MSS, §§3–5](https://arxiv.org/pdf/1304.4132)

### The interlacing family behind our rational witness

Write the roots of the trace polynomial as \(\rho_1<\cdots<\rho_d=R\). Suppose the conjugates of \(\gamma\) change sign across one gap and satisfy
\[
\sum_i\gamma_i=0,\qquad \sum_i\rho_i\gamma_i=1.
\]
The negative conjugates are on the left and the positive ones on the right, by the second identity. Match the negative mass to the positive mass: choose \(a_{ij}\ge0\), from left indices \(i\) to right indices \(j\), with row sums \(-\gamma_i\) and column sums \(\gamma_j\). Then
\[
 H_\gamma(x)=f(x)\sum_i\frac{\gamma_i}{x-\rho_i}
 =\sum_{i,j}a_{ij}(\rho_j-\rho_i)
       \frac{f(x)}{(x-\rho_i)(x-\rho_j)}.
\]
The coefficients on the right sum to one. Thus \(H_\gamma\) is a convex combination of the polynomials obtained by deleting one root on each side of the gap.

**These deletion polynomials have a common interlacing.** Every convex combination has residues of the same weak sign pattern. For strictly signed residues, the gap argument gives all \(d-2\) real roots. The boundary cases follow by continuity. This is precisely the common-interlacing criterion in MSS Lemma 4.5. It applies in particular to our canonical choice \(\gamma_i=(\rho_i-m)/V\). [MSS, Lemmas 4.2 and 4.5](https://arxiv.org/pdf/1304.4132)

There is an important difference at the selection step. If \(H_\gamma(2)<0\), averaging already gives a deletion polynomial negative at \(2\). But that leaf simply **retains \(R\)**, together with a proper subset of its conjugates. Its coefficients cannot all be rational, by irreducibility of \(f\). In MSS the leaves are characteristic polynomials of signed integer matrices, so integrality is built in before selection. For us, constructing integral leaves with the required root locations is the arithmetic problem. Also, a graph \(2\)-lift retains the old spectrum, so the signing theorem controls the new eigenvalues without moving an existing Salem trace downward. [MSS, §2.2 and Theorems 5.2–5.3](https://arxiv.org/pdf/1304.4132)

### An exact arithmetic obstruction at degree 22

For the Salem number \(1.285199179206\ldots\), the canonical rational polynomial satisfies
\[
                         H_0(2)=-\frac{12158}{989}.
\]
Yet **no integral signed-codifferent element gives a descent with one sign change, in any gap**. Thus even a rational witness this far below zero at the endpoint can lie outside the convex hull of all admissible monic integral polynomials. Changing the averaging weights cannot repair that example.

The exhaustive check uses an arithmetic feature of the quotient. A successful monic \(H\) of degree \(d-2\) has one root in \((2,R)\), and all its other roots lie in distinct source gaps inside \((-2,2)\). Therefore
\[
                           H=h\prod_{n\in S}\Psi_n,
\]
where \(h\) is the minimal polynomial of a smaller Salem trace and the remaining factors are distinct real cyclotomic polynomials, by Kronecker. To test existence, place the roots of \(h\) in the source gaps and ask whether whole cyclotomic factors can fill all but one gap without overlap. This is a finite exact calculation. For this source the target Salem degree is at most \(40\), within the published completeness range below \(1.3\). I used rational root isolation for the comparisons. [Mossinghoff’s table and completeness statement](https://github.com/mossinghoff/Mahler-Measure-Database/blob/598fbc5ba96de6094a67e9a928a6f48f4055e02c/SalemList.txt) · [Enumeration code](/workspace/shared/signed-moments/chambers.py) · [Results](/workspace/shared/signed-moments/results.json)

The obstruction is sharp in its number of sign changes. For the same source, **two** omitted gaps suffice:
\[
 H=h_{1.202616743689\ldots}\,
       \Psi_3\Psi_5\Psi_6\Psi_8\Psi_9\Psi_{18}.
\]
This polynomial has degree \(19\), satisfies \(H(2)=-90\), and omits exactly gaps \(10\) and \(19\), numbered from the left. I independently checked both sign changes at the isolated source roots.

The degree-23 source \(1.292900721780\ldots\) gives a different outcome. Its canonical sign change is in gap \(12\), but the **only** gap admitting an integral one-sign-change descent is gap \(14\). A witness is Lehmer’s trace polynomial multiplied by \(\Psi_4\Psi_{18}\Psi_{90}\), with \(H(2)=-2\). Across the 47 listed sources below \(1.3\), 19 have \(H_0(2)<0\). Of those 19, only **three** admit an integral descent in the canonical gap, while **eighteen** admit one somewhere. These negative results use the published degree-bounded completeness of the table. [Exact chamber results](/workspace/shared/signed-moments/results.json)

The implication for the unrestricted problem is specific. **Rounding in the canonical chamber loses genuine arithmetic solutions, and allowing every one-sign-change chamber can still be insufficient.** MSS explains why real-rootedness survives averaging. The degree-22 example identifies what a stronger arithmetic construction must accommodate: an integral quotient can require an additional sign change even when the real one-sign-change problem has ample endpoint margin. Whether a bounded number of sign changes suffices for all sufficiently small non-records, or yields a contradiction for hypothetical records approaching \(1\), remains open.

---

## 336 · User

Continue

---

## 337 · Assistant

I’ll work out exactly what a fixed subfield can obstruct in the signed moment equations, and test the result on the repository’s real cyclotomic field of conductor 21.

---

## 338 · Assistant

There is an exact arithmetic obstruction to rounding the canonical signed-codifferent witness. It comes from taking the trace down to a subfield. For the real cyclotomic field of conductor \(21\), it **rules out every sign-change gap containing an integer**, even before imposing the endpoint inequality at \(2\). I verified a degree-48 Salem trace where the rational witness satisfies that inequality strictly, yet its entire sign-change chamber contains no integral witness.

### What a subfield can detect

Let \(K=\mathbb Q(\rho)\), \(O=\mathbb Z[\rho]\), and suppose \(F\subset K\) with \(\mathcal O_F\subset O\). Assume \([K:F]\ge2\). An integral witness \(\gamma\in O^\vee\) must satisfy
\[
             \operatorname{Tr}\gamma=0,\qquad
             \operatorname{Tr}(\rho\gamma)=1.
\]
If its embeddings change sign across a gap \(I\), then \((\rho-t)\gamma\) is positive at every embedding for every real \(t\in I\). Put
\[
 V=\operatorname{Tr}_{K/F}\gamma,\qquad
 U=\operatorname{Tr}_{K/F}(\rho\gamma).
\]
Both belong to \(\mathcal O_F^\vee\), their absolute traces are \(0\) and \(1\), and
\[
                       U-tV>0
\]
coordinatewise at every embedding of \(F\), throughout \(I\).

Write \(S_F\) for the positive integers occurring as traces of totally positive elements of \(\mathcal O_F^\vee\). Then the projected condition admits an exact classification **at a single cut \(t\)**:

| Cut | When a projected pair \(U,V\) exists |
|---|---|
| \(t=p/q\) in lowest terms, \(q>0\) | Exactly when \(q\in S_F\) |
| \(t\) irrational | Always |

For the rational case, \(qU-pV\) is totally positive of trace \(q\). Conversely, given such an element \(W\), fix any codifferent element \(U_0\) of trace one and let \(L\) be the trace-zero lattice. Since \(W-qU_0\in L\) and \(\gcd(p,q)=1\), it can be written \(qA-pV\) with \(A,V\in L\). Taking \(U=U_0+A\) gives \(U-tV=W/q>0\). For irrational \(t\), the group \(L+tL\) is dense in the real trace-zero hyperplane, so \(U_0+L+tL\) meets the open positive simplex.

There is no additional divisibility constraint on lifting the **pair of moments**: \(O=\mathcal O_F[\rho]\) has relative basis \(1,\rho,\ldots,\rho^{[K:F]-1}\), so an integral linear functional can prescribe its first two relative trace coordinates independently. Positivity at the individual embeddings upstairs is the extra condition. Also, a whole gap requires the **same pair** \(U,V\) to work for every \(t\in I\).

### An exact example at conductor \(21\)

For \(F=\mathbb Q(\zeta_{21}+\zeta_{21}^{-1})\), I obtain
\[
                            S_F=\{2,3,4,\ldots\}.
\]
I verified absence of level one by exhausting the possible squarefree real cyclotomic interlacers. For levels two and three, exact interlacing witnesses for \(\Psi_{21}\) are
\[
\begin{aligned}
 g_2(x)&=2x^5-x^4-9x^3+4x^2+8x-3,\\
 g_3(x)&=3x^5-15x^3+2x^2+16x-5.
\end{aligned}
\]
Addition gives every higher level. Thus the forbidden individual cuts for this subfield are **precisely the integers**.

Now take \(k=8\) in the repository’s conductor-21 Salem construction. I verified that the trace polynomial \(f\) is irreducible of degree \(48\), with 47 roots in \((-2,2)\) and one above \(2\). Its mean root is exactly \(m=1\), and \(f(1)=1\), so \(1\) lies strictly inside the canonical sign-change gap. For the canonical rational quotient \(H_0\), its positive-denominator numerator satisfies
\[
 \left[(48x-48)f'(x)-48^2 f(x)\right]_{x=2}=-397824.
\]
Hence \(H_0(2)<0\). But an integral witness in that gap would make \(U-V\) a totally positive element of \(\mathcal O_F^\vee\) of trace one. This is impossible. The obstruction uses the subfield alone and requires no smaller-Salem-number census. [Exact verification](/workspace/shared/signed-moments/trace_down.py) · [Repository construction](/workspace/noninterlacing/notes/noncyclotomic.md)

### Why this persists in high degree

There is a quantitative consequence even when the mean is close to an integer without equalling it. If \(1\notin S_F\), the trace-one codifferent lattice in \(F\) has a positive \(\ell^1\)-distance \(\delta_F\) from the **closed** positive trace-one simplex. This follows from discreteness and compactness: a nonzero field element cannot have a zero embedding, so a lattice point on that simplex would already be totally positive.

For any integer \(a\), \(U-aV\) lies in that trace-one lattice, whereas \(U-tV\) lies in the simplex. Therefore every full integral witness satisfies
\[
              \delta_F\le |t-a|\,\|V\|_1
                         \le |t-a|\,\|\gamma\|_1 .
\]
Apply this to the repository’s unbounded-degree conductor-21 family. Its Salem numbers are bounded, so the trace conjugates become arcsine-distributed. Their mean \(m\) tends to zero and their variance tends to \(2\). The canonical rational witness consequently has bounded \(\ell^1\)-norm. But **any integral witness in its chamber must have \(\|\gamma\|_1\ge\delta_F/|m|\)** when \(m\ne0\); when \(m=0\), the chamber is impossible outright. Thus the distance one must move from the canonical witness can grow without bound.

This family has Salem numbers converging to a value above \(1\), so it does not decide the unrestricted gap. It does settle a narrower methodological question: bounded Mahler measure, high degree, arcsine distribution, and a successful rational endpoint test together cannot justify bounded-error rounding in the canonical chamber. For the descent argument, changing the sign-change gap can be arithmetically necessary.

---

## 339 · User

Continue

---

## 340 · Assistant

I’ll work on the whole-gap condition. Near a forbidden rational cut, the two endpoints constrain the same pair of relative traces. That gives a sharper question: how wide can a feasible gap be compared with its distance from the rational?

---

## 341 · Assistant

A fixed subfield can exclude an entire sign-change gap even when **every individual cut in that gap is admissible**. I obtained a sharp threshold for this phenomenon. I also found a limitation relevant to the Salem problem: for a fixed subfield \(F\) and a fixed bound on the Salem number, its projected trace test excludes at most \(O_F(\sqrt d)\) of the \(d-1\) gaps. Thus fixed-subfield arithmetic alone leaves a proportion tending to one available for descent.

### The sharp whole-gap threshold

Let \(D_F^\vee\) be the codifferent of \(F\). Recall that a signed witness upstairs gives \(U,V\in D_F^\vee\) with traces \(1,0\), respectively, such that \(U-tV\) is totally positive throughout the chosen gap.

Suppose \(a=p/q\) is a forbidden cut in lowest terms, so \(D_F^\vee\) has no totally positive element of trace \(q\). Define the **minimum negative mass** at that trace by
\[
 \nu_F(q)=
 \min_{\substack{W\in D_F^\vee\\\operatorname{Tr}W=q}}
 \sum_{\sigma:F\hookrightarrow\mathbb R}\max(0,-\sigma W).
\]
This minimum is attained and positive. At fixed trace, a bound on negative mass bounds every coordinate, so only finitely many lattice points enter the minimization.

Consider the interval with endpoints \(a+\varepsilon\) and \(a+C\varepsilon\), where \(C>1\). Its critical endpoint ratio is
\[
                  \boxed{C_F(q)=1+\frac q{\nu_F(q)}.}
\]

- If \(C>C_F(q)\), no projected pair works throughout the interval, for any \(\varepsilon>0\).
- If \(1<C<C_F(q)\), a projected pair works throughout the closed interval for every sufficiently small \(\varepsilon>0\).

The same threshold holds on the other side of \(a\). These assertions leave equality open.

**Proof.** Put \(W=qU-pV\), and denote the endpoint vectors by \(Y_1=U-(a+\varepsilon)V\) and \(Y_2=U-(a+C\varepsilon)V\). Both have trace one, and
\[
                \frac Wq=\frac{CY_1-Y_2}{C-1}.
\]
If both vectors are nonnegative, the negative mass on the right is at most \(1/(C-1)\). This proves the exclusion, including for an open gap by taking endpoint limits.

Conversely, take a minimizing \(W\). When \((C-1)\nu_F(q)<q\), one can choose strictly positive trace-one vectors \(Y_1,Y_2\) satisfying the displayed identity: take the positive and negative parts of \((C-1)W/q\) and add the same strictly positive remainder to both sides. The integral solutions of \(qU-pV=W\) allow \(V\) to range over a coset of \(qL\), where \(L\) is the trace-zero codifferent lattice. After multiplication by \(\varepsilon\), this coset approximates any prescribed trace-zero vector with error \(O_F(q\varepsilon)\). For sufficiently small \(\varepsilon\), both endpoint vectors remain positive. Affine dependence on \(t\) then gives positivity throughout the interval.

### The conductor-21 obstruction is explicit

For \(F=\mathbb Q(\zeta_{21}+\zeta_{21}^{-1})\), the forbidden cuts are precisely the integers. I computed
\[
       \nu_F(1)=0.01069720267465\ldots,\qquad
       C_F(1)=94.48238323739\ldots .
\]
In particular, every point of \((0.001,0.100)\) passes the individual projected test, but **no single pair \(U,V\) works throughout that interval**. Its endpoint ratio is \(100\).

The numerical threshold has an exact certificate. If a trace-one element has negative mass below \(0.011\), its embedding \(\ell^1\)-norm is below \(1.022\). Pairing it with each of the five nonconstant real cyclotomic basis elements therefore gives an integer in \(\{-2,-1,0,1,2\}\). Exhausting the resulting \(5^5=3125\) moment vectors leaves six minimizers. Each has one negative conjugate, and that conjugate is the unique negative root of
\[
 453789y^6-453789y^5+172872y^4-30870y^3+2499y^2-63y-1.
\]
I verified the enumeration with rational error bounds and exact characteristic polynomials. [Verification script](/workspace/shared/signed-moments/negative_mass.py)

### How many Salem gaps can a fixed subfield exclude?

Fix \(F\) and an upper bound on the Salem trace \(R\). There are only finitely many forbidden rationals in the bounded root interval: their denominators are missing positive trace levels of \(F\), and that set of levels is cofinite. Away from neighborhoods of these rationals, every point has a projected pair that stays positive on an open neighborhood. Compactness gives a uniform length below which a gap in that region passes the test. Only boundedly many disjoint gaps there can fail.

Near a forbidden \(a=p/q\), choose any \(1<C<C_F(q)\). The threshold theorem shows that sufficiently close excluded gaps on one side must have outer-to-inner endpoint ratio greater than \(C\). For \(k\) disjoint excluded gaps, their inner endpoints are thus \(k\) distinct roots whose distances from \(a\), ordered from outside inward, decrease at least geometrically. Their product is at most
\[
                         \delta^k C^{-k(k-1)/2}
\]
in a neighborhood of radius \(\delta\). But the monic irreducible trace polynomial satisfies \(|f(p/q)|\ge q^{-d}\), and each remaining root contributes at most a fixed constant to that product. Taking logarithms gives \(k^2=O_{F,R}(d)\). Summing over the finitely many forbidden cuts proves the claimed \(O_{F,R}(\sqrt d)\) bound.

For the unrestricted problem, this separates two arithmetic questions. A fixed subfield can defeat canonical rounding and can rule out nearby chambers quantitatively. But in high degree, **almost every chamber still admits the projected pair of moments**. The remaining obstruction is upstairs: whether a lift has the prescribed signs at the individual embeddings and satisfies the endpoint inequality at \(2\). The count does not establish such a lift or a Salem gap.

---

## 342 · User

Continue with unrestricted problem.

---

## 343 · Assistant

I’ll work directly with the minimal polynomial, without assuming a subfield or a matrix realization. I’ll look at where the nonreal conjugates can lie when they obstruct descent through \(f+1\), and what that forces about the degree of the obstructing factor.

---

## 344 · Assistant

For an arbitrary Salem trace polynomial \(f\), the conjugates of the exterior root of \(f+1\) satisfy a stronger restriction than we had before. **If a sequence of Salem numbers approaches \(1\) at the scale of Dobrowolski’s bound, the irreducible factor of \(f+1\) carrying that root must have degree polynomially large in \(\deg f\).** Thus a low-degree factor with a nonreal pair cannot explain the failure of descent along such a sequence. This uses no subfield, interlacer, matrix realization, or census assumption.

### The degree restriction

Write \(d=\deg f\), \(L=\log\lambda\), \(R=2\cosh L\), and
\[
D(n)=\left(\frac{\log\log n}{\log n}\right)^3.
\]
Let \(R_1\) be the largest real root of \(f+1\), and let \(e=[\mathbb Q(R_1):\mathbb Q]\). For all sufficiently large \(d\), \(2<R_1<R\). Along any sequence satisfying \(L\le A D(2d)\) for a fixed \(A\),
\[
\boxed{\displaystyle
\liminf_{d\to\infty}\frac{\log e}{\log d}
\;\ge\;
\min\!\left\{\frac12,(4A)^{-1/3}\right\}.}
\]

There is a converse worth distinguishing from the unrestricted claim. If \(e\le(\log d)^B\) for a fixed \(B\), then
\[
 \log\lambda\gg_B
 \left(\frac{\log\log\log d}{\log\log d}\right)^3.
\]
That is an **asymptotic improvement** over Dobrowolski on this factor-degree class. The proof does not give a reason for \(f+1\) to have such a factor in general.

### Why the conjugates of \(R_1\) are constrained

Put \(E_d=\sqrt d\,\log d\). For \(x=z+z^{-1}\) with \(|z|=e^u>1\), the unit-circle conjugates \(w_a\) of \(\lambda\) give the exact factorization
\[
 \frac{f(x)}{x-R}=z^{d-1}\prod_a(1-w_a/z).
\]
The discriminant energy estimate from the earlier argument, followed by Cauchy–Schwarz on the logarithm series, gives the **two-sided** bound
\[
 \log\left|\frac{f(x)}{x-R}\right|=(d-1)u+O(E_d),
 \qquad u\ge 1/d.
\]
The lower bound here is what lets us locate the nonreal roots.

Take \(b_d=C\log d/\sqrt d\) for a sufficiently large constant \(C\). On the ellipse \(x=z+z^{-1}\), \(|z|=e^{b_d}\), Voutier gives \(L\gg b_d\). Hence the distance from the ellipse to \(R\) is at least a constant times \(L^2\), and the displayed estimate gives \(|f|>1\) on the entire boundary. Rouché’s theorem puts exactly \(d-1\) roots of \(f+1\) inside. The remaining root is real and lies between \(2\cosh(L/2)\) and \(R\), as one sees by evaluating \(f+1\) at those two points. In fact,
\[
                     \log(R-R_1)=-(d-1)L+O(E_d).
\]

Thus **every conjugate of \(R_1\) except \(R_1\) itself lies in the thin ellipse**, including any nonreal pair that prevents a Salem descent.

Let \(h\) be the minimal polynomial of \(R_1\). Its monic reciprocal lift \(z^e h(z+z^{-1})\) has log Mahler measure at most
\[
                              L+(e-1)b_d.
\]
Indeed, \(R_1\) contributes less than \(L\), and each of the other \(e-1\) conjugates contributes at most \(b_d\). Applying Voutier to the exterior lift of \(R_1\), whose degree is at most \(2e\), gives for large \(e\)
\[
                     \tfrac14D(2e)\le L+(e-1)b_d.
\]
If \(e\le d^\alpha\) for a fixed \(\alpha<1/2\), then \(e b_d=o(D(2d))\), while \(D(2d^\alpha)/D(2d)\to\alpha^{-3}\). This proves the boxed restriction. The polylogarithmic-degree conclusion follows from the same inequality.

The localization also holds uniformly for all positive constant shifts up to the previously proved viable cutoff \(K(f)\), with \(C\) enlarged. In particular, if \(f+k\) has a second real root above \(2\), that root lies below \(2\cosh b_d\). **In sufficiently high degree it cannot be a Salem trace**: its putative Salem number would have log below \(b_d\) and degree at most \(2d\), contradicting Voutier. Only the root exponentially close to \(R\) can produce a constant-shift descent. [Full derivation](/workspace/shared/salem-shifts/localization.md)

For the unrestricted problem, the remaining case is precise. A hypothetical sequence near the Dobrowolski scale can survive this argument if the exterior root of \(f+1\) belongs to a large-degree factor whose remaining conjugates lie in the shrinking ellipse. Irreducibility of \(f+1\) itself is already such a possibility. Ruling out that configuration, or extracting arithmetic information from its many nearly real conjugates, is what would turn this degree restriction into an unrestricted improvement.

---

## 345 · User

Continue

---

## 346 · Assistant

I’ll examine the other irreducible factors of \(f+1\). Their roots all lie in the thin ellipse, so a Mahler-measure lower bound can test which factors are possible. I’ll also check how the previous degree bound changes when only a few conjugates of the exterior root are nonreal.

---

## 347 · Assistant

I found a different descent that can be tested without predicting a factor. A perturbation of the form \((x^2-4)q(x)^2\) lowers the polynomial throughout \([-2,2]\) and raises it at \(R\). This makes the positive local maxima, rather than the negative wells, the constraints to check. I’ll test it with exact root counts.

---

## 348 · Assistant

There is a new intrinsic descent for the unrestricted problem. It gives a quantitative condition on the **positive** local maxima of every degree-record Salem trace. The earlier constant-shift test constrained the negative minima. The two conditions apply simultaneously, and the new one requires no subfield, matrix realization, or prediction about how a polynomial factors.

### A square perturbation

Let \(f\) be the degree-\(d\) minimal polynomial of \(R=\lambda+\lambda^{-1}\), with \(2<R<3\). Write \(c_1,\ldots,c_s\) for its positive local maxima, where \(s=\lfloor(d-1)/2\rfloor\). All lie in \((-2,2)\).

**Descent lemma.** If a nonzero \(q\in\mathbb Z[x]\) of degree less than \(s\) satisfies
\[
                 (4-c_i^2)q(c_i)^2<f(c_i)
                 \qquad(1\le i\le s),
\]
then
\[
                        F(x)=f(x)+(x^2-4)q(x)^2
\]
produces a smaller Salem number of degree at most \(2d\).

The sign argument is the useful part. The perturbation is nonpositive throughout \([-2,2]\), so every negative minimum there stays negative. The displayed inequalities keep the positive maxima positive. In the last gap, use \(F(2)=f(2)<0\) as the negative test value. At the exterior root,
\[
                         F(R)=(R^2-4)q(R)^2>0,
\]
since \(\deg q<d\) and \(f\) is irreducible. Starting at \(-2\), these tests give \(d+1\) successive alternating signs. Consequently \(F\) has \(d-1\) roots in \((-2,2)\) and one in \((2,R)\). It is monic, and its exterior root is nonintegral because \(R<3\). Its irreducible factor therefore lifts to a smaller Salem number. **Real-rootedness and descent are guaranteed before factoring.**

### What this forces on a hypothetical record

Take \(q(x)=U_{n-1}(x/2)\). At \(x=2\cos\theta\), the perturbation becomes \(-4\sin^2(n\theta)\). Every maximum of height greater than four survives automatically. For each remaining maximum, set
\[
            w_i=\frac1\pi\arcsin\!\left(\frac{\sqrt{f(c_i)}}2\right).
\]
Simultaneous approximation gives the following necessary condition for a degree record:
\[
 \boxed{\displaystyle
       \prod_{\,i:\,f(c_i)\le4} w_i\ \le\ \frac{2}{d}.}
\]

Indeed, write \(c_i=2\cos\theta_i\). It suffices to find \(0<n<d/2\) with \(\|n\theta_i/\pi\|_{\mathbb R/\mathbb Z}<w_i\) for all the indicated maxima. The lattice of vectors \((n,(n\theta_i/\pi-m_i)_i)\) has determinant one. Minkowski’s theorem applied to the open box with half-widths \(d/2,w_1,\ldots,w_k\) gives the required point whenever \((d/2)\prod_iw_i>1\). A nonzero point in this box must have \(n\ne0\).

This has a concrete asymptotic consequence. **If the positive maxima of a record are uniformly bounded below by \(h>0\), then at least a constant times \(\log d\) of them must have height at most four.** Conversely, if only a fixed number \(k\ge1\) have height at most four, at least one of those maxima must have height \(O_k(d^{-2/k})\). Thus a hypothetical sequence of records tending to one must develop either many moderately low positive peaks or exceptionally low ones. A single shallow *negative* well no longer describes the full obstruction.

### What the negative wells say about factorization

There is also a refinement of the previous thin-ellipse result. Let \(s_-\) count the local minima with \(-1<f(c)<0\). Counting crossings of the level \(-1\) shows that \(f+1\) has exactly \(s_-\) nonreal conjugate pairs. A minimum equal to \(-1\) gives a double real root and is excluded from this count.

For large \(d\), let \(b=C\log d/\sqrt d\) be the ellipse parameter from the localization estimate. Consider an irreducible factor of \(f+1\) away from its unique exterior root. Its real conjugates are in \([-2,2]\), contributing zero to the log Mahler measure of its reciprocal lift. If it has \(p\) nonreal pairs, the lift has log measure at most \(2pb\). Voutier therefore forces every such noncyclotomic factor to have
\[
                 p\gg
                 \frac{\sqrt d\,(\log\log d)^3}{(\log d)^4}.
\]
In particular, **if \(s_-\) is bounded, all nonreal pairs must eventually belong to the single irreducible factor carrying the exterior root**. Every other factor is a real cyclotomic trace factor, allowing \(x\pm2\). The error term in the exterior factor’s log Mahler estimate is then \(2s_-b\), improving the previous estimate that charged every conjugate for the ellipse width. [Full proofs](/workspace/shared/salem-shifts/square_descent.md)

I checked the square shifts \(C_{2n}-2\) over all admissible \(n\) on Mossinghoff’s 72 listed polynomials. Three gave whole-polynomial descents, each verified by exact factorization and real-root counts. A bounded search using more general \(q\) found the same three.

| Source | \(q(x)\) | Smaller Salem number |
|---:|---|---:|
| 1.263038139930 | \(x^2-1\) | 1.188368147508 |
| 1.281691371528 | \(x^2-1\) | 1.267296442523 |
| 1.293485953125 | \(1\) | 1.261230961137 |

Separately, 46 of the 72 shifted polynomials \(f+1\) have a root above two. In all 46, every nonreal pair belongs to its exterior factor, including all 33 cases where nonreal pairs occur. This is a finite census observation. [Square-shift results](/workspace/shared/salem-shifts/square_shifts.json) · [Factor counts](/workspace/shared/salem-shifts/shallow_wells.json)

The unrestricted gap remains open. The new arithmetic target is explicit: show that some integer \(q\) preserves the positive peaks of every sufficiently small candidate. The product bound identifies two ways that forcing argument can fail, and neither has yet been excluded.

---

## 349 · User

# Response annotations:
Each item contains text selected from an earlier Codex response and may include a user comment. Treat items as Annotation 1, Annotation 2, and so on in array order. Use every selection as context and address every comment. For every annotation you address, include `:codex-annotation{index="N" id="ID"}`, where N is its one-based array position and ID is its exact id (omit the id attribute if absent). Do not use unstructured annotation labels.
<response-annotations>
[{"id":"a26bfa66-ff6a-47c7-82f4-d70e1e6481ce","text":"The unrestricted gap remains open. The new arithmetic target is explicit: show that some integer \\(q\\) preserves the positive peaks of every sufficiently small candidate. The product bound identifies two ways that forcing argument can fail, and neither has yet been excluded.","source":{"bodyOffsets":{"startOffset":5584,"endOffset":5857},"messageId":"msg_00e89dc96362107a016b124b21e82c87d2992ad9c0ba6a20ae","turnId":"01a23f70-1a23-72f6-b88d-c76525b1f3f9","startOffset":5584,"endOffset":5857}}]
</response-annotations>

## My request:
Go ahead with that.

---

## 350 · Assistant

I’ll test whether the square descent fails because the search missed a large \(q\), or because no integer \(q\) can work. A square identity in a candidate factor’s number field gives a way to distinguish those cases, independent of coefficient size.

---

## 351 · Assistant

The exact checks found a distinction the earlier search missed. Only one of the 72 sources admits a \(q\) that preserves every original positive maximum. Two more admit a square descent because positivity survives elsewhere in the same gaps. I also obtained a stronger forcing inequality by combining Chebyshev frequencies.

---

