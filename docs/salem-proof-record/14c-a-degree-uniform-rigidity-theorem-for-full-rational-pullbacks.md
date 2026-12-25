# Salem campaign · 14c · A degree-uniform rigidity theorem for full rational pullbacks

**Theorem on full rational pullbacks.** Fix a bound Λ on the Salem numbers. Let f be the trace polynomial of a Salem number λ ≤ Λ of degree 2n. Write tᵢ for the n roots of f. Let h = P/Q be a nonconstant rational function over the rationals in lowest terms, of degree k = max(deg P,deg Q). Let a and b be the coefficients of degree k respectively. The normalized pullback is

$$
A(X)=\prod_{i=1}^n A_i(X),\qquad A_i(X)=\frac{P(X)-t_i Q(X)}{a-t_i b}.
$$

Assume A has integral coefficients. This permits the original homogeneous pullback to have arbitrary content. Set

$$
J(z)=z+z^{-1},\qquad
M_i=\sum_{\substack{h(J(z))=t_i\\0<|z|<1}}\log(1/|z|),\qquad
M=\sum_i M_i=\log M_{\rm Mahler}\big(z^{nk}A(J(z))\big),
$$

counting multiplicities. The identity follows by pairing the reciprocal lifts of each trace root. Since tᵢ is irrational, no leading denominator vanishes.

**Conclusion.** For n sufficiently large, with constants depending only on Λ, one of the following holds.

**(i)** h = ±Cₖ where Cₖ(J(z)) = J(zᵏ), and M = log λ.

**(ii)** M ≥ c n/√k for a positive c.

There is a second conclusion with no k dependence. If h(J) omits all but o(n) ordinary target levels in the open disk and M = o(n), then along any such sequence with n growing only (i) occurs eventually. In particular a full pullback with just one pair off the unit circle and bounded Mahler measure forces k = 1 and gives no reduction.

The proof uses [finite omission rigidity](14a-rigidity-from-finitely-many-omitted-trace-levels.md) and the [Fejér and slit lemmas](14b-a-feje-r-estimate-for-almost-omitted-values-at-arbitrary-order.md).

# 1. Two elementary integrality facts

Every coefficient of each Aᵢ is an algebraic integer. Indeed each Aᵢ is monic and its roots are roots of the monic integral A. This observation bypasses any primitive-content restriction.

Write D = |disc f|. We have

$$
1\le D\le\exp(O_\Lambda(n\log n)),\qquad D^{-1/(n(n-1))}=1-o(1).
$$

For the upper bound use the Vandermonde in the monic basis 1,C₁,…,Cₙ₋₁. Ordinary rows have norm at most 2√n. The one exterior row has norm at most 2√n Λⁿ. Apply Hadamard and square.

For any rational numbers u,v with u+v tᵢ an algebraic integer, v must be integral for large n. Otherwise subtract an integer multiple of tᵢ to get 0 < |v′| ≤ 1/2. The n distinct conjugates of the result have positive integral absolute discriminant |v′| to the power n(n−1) times D, which is impossible. Then u is also integral.

# 2. Omitting a dense set with a small change of variable

Argue by contradiction along a sequence n → ∞ of failures of (i) with M√k/n → 0, or under the second conclusion's hypotheses. Put H = h ∘ J. In both settings M = o(n). We can find univalent self-maps ϕ of the disk, fixing zero, with

$$
\phi'(0)>0,\qquad \phi'(0)^k\to1,
$$

such that H ∘ ϕ omits finite ordinary target sets E whose mesh in [−2,2] tends to zero.

In the second setting use the identity. In the first, for any fixed mesh requirement take finitely many disjoint open intervals in (−2,2) such that one point from each suffices. The arcsine equidistribution in [14a](14a-rigidity-from-finitely-many-omitted-trace-levels.md) supplies a positive proportion of all n roots in each interval. Choose one tᵢ in each with Mᵢ ≤ C M/n, with C depending on the fixed mesh. Remove all their preimages by [14b, Lemma 3](14b-a-feje-r-estimate-for-almost-omitted-values-at-arbitrary-order.md). The logarithmic loss in the derivative is at most C′(M/n)², since a sum of squares is bounded by the square of the sum. For each fixed mesh the loss times k tends to zero. Taking finer meshes sufficiently slowly proves the assertion.

We will repeatedly use the following consequence of Montel's theorem. For meromorphic maps into the sphere omitting these E, whose base values stay in a compact subset of the complement of [−2,2], the universal covers centered at the base values have limiting first derivatives bounded by that of the slit-sphere cover. To see this, pass to any convergent subsequence of base values and take a normal limit of the covers as in [14a](14a-rigidity-from-finitely-many-omitted-trace-levels.md). A constant limit has zero derivative in a local coordinate. A nonconstant limit omits [−2,2] by Hurwitz. Compose with the inverse of J and apply Schwarz–Pick. For real limiting base value x outside the interval, set q = (|x|+√(x²−4))/2. The derivative bound in the target coordinate X is

$$
|J'(\pm1/q)|(1-1/q^2)=(q^2-1)(1-1/q^2)
=\frac{(q^2-1)^2}{q^2}.
$$

At infinity the derivative bound in coordinate 1/X is one. For a map whose first variation is at order r, the same bounds hold in the limit for the first varied coefficient, even for growing r. Indeed lift the map through the centered cover with lift fixing zero. The lift has first varied coefficient at order r of modulus at most one by Schwarz's lemma. Composition multiplies by the derivative of the cover.

# 3. A pole at infinity

Suppose b = 0. Scale a to one. The integrality facts in §1 show that P,Q now have integer coefficients. Write r = k−deg Q. Then H has a pole of order r and 1/H has leading coefficient B, the leading coefficient of Q.

Lift H ∘ ϕ through the normalized cover π of [14a](14a-rigidity-from-finitely-many-omitted-trace-levels.md) for E. The leading coefficient of the lift is RB ϕ′(0)ʳ, with R → 1. It has modulus at most one, so B = ±1 eventually. Compare with the lift of J(B ϕ(z)ʳ). Both lifts have the same leading coefficient, of modulus tending to one. By Parseval all other coefficients in either lift are uniformly o(1).

If H differs from J(B zʳ), the first difference of the germs 1/H and 1/J(B zʳ) has integral nonzero coefficient at some order j ≤ 2k. The reciprocal difference equals

$$
\frac{Q}{P}-\frac{1}{B C_r}
=\frac{B C_r Q-P}{B C_r P}.
$$

Its nonzero numerator has degree at least zero and its denominator degree k+r. Substituting J proves j ≤ k+r. The difference of the two lifts at order j thus has modulus at least R ϕ′(0)ʲ, tending to one. Here the local change from coordinate 1/X to the cover coordinate has derivative R. This contradicts Parseval. Therefore h = ±Cᵣ, forcing k = r by coprimality.

# 4. Finite base values and a lower bound from the discriminant

Now b ≠ 0. Write x = a/b and

$$
H(z)=x+c z^r+O(z^{r+1}),\quad c\ne0,\quad 1\le r\le k.
$$

Let p and q₁ be the coefficients of degree k−r in P and Q. Since P−xQ has degree k−r, c = (p−xq₁)/b. The coefficients at this index in Aᵢ are the algebraic integers

$$
v_i=\frac{q_1}b+\frac{c}{x-t_i}.
$$

These are distinct conjugates. Their absolute discriminant is at least one. Computing pairwise differences gives

$$
|c|\ge D^{-1/(n(n-1))}\left(\prod_i|x-t_i|\right)^{2/n}.\tag{1}
$$

Consider first x in any bounded set. The following separation bound holds uniformly,

$$
|x-t_i|\ge c_0\min(1,|c|^2)\exp(-2M_i)\quad\text{for every }i.\tag{2}
$$

To prove this choose three omitted points from E separated from each other and from x by fixed positive distances. Möbius normalize this triple to 0,1,∞ and lift H ∘ ϕ to the disk through the cover of the thrice punctured sphere, with the lift g based at zero. The modulus of the coefficient of order r of g is at least c₁|c| since ϕ′(0)ʳ → 1. For tᵢ close enough to x a lift wᵢ of the normalized tᵢ satisfies 0 < |wᵢ| ≤ c₂|x−tᵢ| ≤ 1/2. The constants are uniform because the normalized base values are in a compact subset of the punctured sphere. Cover this compact set by finitely many smaller inverse charts of the covering, with the closures of their lifts compact in the disk. The chart derivatives and subsequent recentering derivatives are bounded above and away from zero, as are the derivatives of the Möbius normalizations near x.

The preimages of wᵢ under g have total Jensen mass at most Mᵢ by univalence of ϕ and Schwarz. Lemma 2 of [14b](14b-a-feje-r-estimate-for-almost-omitted-values-at-arbitrary-order.md) bounds |c| by a constant times exp(Mᵢ)√|x−tᵢ|, using v(1+2 log(1/v)) ≪ √v. For distant points (2) is immediate after decreasing c₀.

By compactness and non-atomicity of the arcsine limit, a sufficiently small fixed interval about x contains at most n/8 roots for large n, uniformly in bounded x. Use (2) on these roots, and a positive constant on the others. Inserting the resulting product into (1) yields

$$
|c|\gg \min(1,|c|^{1/2})\exp(-4M/n).
$$

Thus |c| is bounded below. It follows from (2) that the negative tails of log|x−tᵢ| have vanishing average in the limit as the cutoff tends to infinity. Indeed each negative part is bounded by a constant plus 2Mᵢ, with Σ Mᵢ = o(n), and the proportion of points in shrinking intervals tends uniformly to zero.

# 5. Contradictions at finite and escaping base values

Pass to a subsequence with x tending to a finite x₀. The derivative bound using three omitted points also bounds |c| above. If x₀ lies in [−2,2], universal covers centered at x omitting E can have only constant normal limits by Hurwitz. Their derivatives tend to zero, contradicting the lower bound for |c| by the lift argument of §2.

For |x₀| > 2 the tail bound and equidistribution give

$$
\frac1n\sum_i\log|x-t_i|\to\int_{-2}^2\log|x_0-t|\frac{dt}{\pi\sqrt{4-t^2}}
=\log q,\quad q=(|x_0|+\sqrt{x_0^2-4})/2.
$$

The integral follows by substituting t = 2 cos θ and applying Jensen to the quadratic with reciprocal roots. Now (1) gives lim inf |c| ≥ q², whereas §2 bounds lim sup |c| by (q²−1)²/q² < q².

Finally suppose |x| → ∞ with b still nonzero. Equation (1) gives lim inf |c|/x² ≥ 1. At the base point use coordinate 1/X and §2 to obtain lim sup |c|/x² ≤ 1. Passing to a subsequence c/x² tends to a sign σ. Uniformly in the bounded tᵢ, we then have

$$
v_i-\sigma t_i=\frac{q_1}b+\frac cx+o(1).
$$

Thus the algebraic integers vᵢ−σ tᵢ have diameter tending to zero. If there is more than one distinct value, the absolute discriminant of the distinct conjugates is a nonzero integer less than one. Hence they are all equal. The rational function q₁/b+c/(x−T)−σT cannot be constant on three distinct tᵢ since after clearing the denominator the difference from a constant is quadratic with nonzero leading coefficient. This is the last contradiction.

For (i), ordinary roots give no exterior mass and the k reciprocal pairs above the exterior trace level each give log λ divided by k. This also proves that just one exterior pair in (i) requires k = 1.

**Scope.** All factors in A are essential in this proof. The theorem does not imply such a lower bound for an individual irreducible factor.
