# Salem campaign · 10a · The signing threshold for Salem powers

**Result.** Take any sequence of Salem numbers λ with L = log λ tending to zero, d = deg λ, m = nL and d log(6n) = o(m). Fix c > 1. Let S contain each position 0 ≤ i < n independently with probability p = cL. Define

$$
A(S)=\#\left\{\sigma\in\{-1,1\}^S:\sum_{i\in S}\sigma_i\lambda^i=0\right\},\qquad f(S)=2^{-|S|}A(S).
$$

Write E(ε) for the event A(S)>0 and ||S|/m−c| ≤ ε. With natural logarithms,

$$
\lim_{\epsilon\downarrow0}\liminf \frac{\log\Pr(E(\epsilon))}{m}
=\lim_{\epsilon\downarrow0}\limsup \frac{\log\Pr(E(\epsilon))}{m}
=-(1-c\log2)_+. \tag{1}
$$

Under independent fair signs conditioned on exact cancellation, the following limits hold in probability with exponentially small tails in m for each fixed tolerance.

$$
\frac{\log A(S)}m\to(c\log2-1)_+,\qquad \frac{|S|}m\to c. \tag{2}
$$

For any returning signing A(S) counts all its vanishing subcollections, by flipping their signs. The transition in (1) is on the exponential scale. A zero exponent does not imply probability tending to one.

The proof needs no critical-pressure theorem. It also works for a nontorsion algebraic unit with log Mahler measure L having a conjugate of log modulus (1+o(1))L, using its modulus below. Inversion covers a dominant contracting conjugate. No existence of a sequence tending to one is asserted.

# 1. A bound on block averages of character values

Take independent Haar characters χ₁,…,χᵣ of the additive group Γ = ℤ[λ]. For any vector v of r integers let χ_v be the product of χᵢ raised to powers vᵢ. Fix a finite list V of nonzero such vectors, a block parameter T > 0 and threshold δ > 0. For each block Iⱼ = [jb,(j+1)b) put

$$
u_{j,v}=b^{-1}\sum_{i\in I_j}\chi_v(\lambda^i).
$$

The length b satisfies bL → T. For the proof take a large fixed integer h, choose N = ⌊exp((h−a)T)⌋ for a sufficiently large fixed a depending on V,T, and b = N⌊T/(LN)⌋. Define

$$
Q_{j,v}=\frac1N\mathbb E_{0\le u<b/N}\left|\sum_{l=0}^{N-1}\chi_v(\lambda^{jb+u+lb/N})\right|^2\ge N|u_{j,v}|^2 . \tag{3}
$$

The average is uniform and the inequality is Jensen. Choose in each block any linearly independent sublist Wⱼ of V, possibly empty. Over any one residue class of j modulo h the integral of the product of all Q indexed by v in Wⱼ is one.

**Proof.** Each surviving term after expansion has vector sum of differences of powers equal to zero by character orthogonality. In the largest block j having a differing pair, remove the common factor λ to power jb. The norm of that block vector is at least κ bL/N, since the exponents of a differing pair are separated by at least b/N and every independent sublist matrix with vectors as columns has smallest singular value bounded below by some κ > 0. The sum of the norms of the earlier blocks after the same division is at most

$$
C_V e^{bL}/(e^{hbL}-1).
$$

The lower bound exceeds this for a sufficiently large fixed a, then h sufficiently large and L sufficiently small. Indeed their limiting ratio is at least κT exp((a−1)T)(1−exp(−hT))/C_V. Use reverse triangle inequality for the single-dominant-embedding extension, with L in the spacing computation replaced by the log modulus and the same limit. Thus no differing pair is possible. Diagonal terms give exactly one.

Let J = ⌊n/b⌋. Prescribing a pattern of active vectors with |u_{j,v}| ≥ δ, of real ranks rⱼ in the blocks, costs probability at most

$$
\exp\left(-\frac{\log(N\delta^2)}h\sum_{j<J}r_j\right). \tag{4}
$$

Choose a basis per block, apply Hölder over h residue classes to the product of the Q’s to power 1/h, and use (3). Different vector choices in different blocks are allowed. Summing over patterns costs at most 2 raised to |V|J. We take T large so J/m → 1/T and at fixed T,δ take h large so log(Nδ²)/h approaches T. All these parameters are fixed before sending L to zero.

# 2. First moment and conditioned block counts

For any fixed c > 1,

$$
\log\mathbb E f=-m+o(m). \tag{5}
$$

For a lower bound realize a ternary digit as the difference of two independent Bernoulli digits with parameter u satisfying 2u(1−u) = p. There are at most exp(m+O(d log(6n))) Bernoulli readings. At each conjugate z each reading has modulus at most n max(1,|z|)ⁿ. Use intervals of length 1/3 in each real coordinate and each real and imaginary component of one representative per complex pair. Distinct algebraic integers in one box would differ by an element of absolute norm below one. Cauchy–Schwarz gives the collision lower bound.

Orthogonality writes E f as the integral of the product of 1−p+p Re χ(λⁱ). Every factor is positive and at most one. Each block of mean modulus below δ contributes at most exp(−pb(1−δ)). Each remaining block incurs (4). Thus the integral is at most

$$
2^J\exp\left(-J\min\left\{pb(1-\delta),\frac{\log(N\delta^2)}h\right\}\right).
$$

Take δ with c(1−δ)>1, then T large, h sufficiently large and L small to prove (5). The omitted final incomplete block costs at most one.

Let Q denote the support law conditioned on exact return, with density f/E f. For any deterministic set U of positions and small fixed real v, exponential tilting changes the inclusion probability on U to p′ = p exp(v)/(1−p+p exp(v)). The integral factors decrease in each probability in this range. Apply (5) at a fixed parameter strictly between 1 and min(c,c exp(v)) to obtain uniformly

$$
\mathbb E_Q \exp(v|S\cap U|)\le (1-p+p e^v)^{|U|}\exp(o(m)). \tag{6}
$$

This gives exponential tails for |S|/m away from c. Fix small η > 0. Call a block regular when its count differs from cT by at most ηT. Except with Q-probability exp(−Ω(m)), at least (1−η)J blocks are regular for sufficiently large fixed T. Otherwise at least ηJ/2 blocks deviate in the same direction. Apply (6) to their union with v of the corresponding sign and small enough in terms of η,c. The binomial Chernoff exponent saves a fixed multiple of m since bL → T. At most 2 times 2ᴶ choices are absorbed by taking T large. The o(m) error is uniform in the chosen union.

# 3. A second moment with regular counts

Let G be the event with at least (1−η)J regular blocks. For any ξ>0 the parameters can be chosen so that

$$
\mathbb E[1_G f^2]\le\exp\{[-\min(2,1+c\log2)+\xi]m\}. \tag{7}
$$

Use two independent Haar characters for the two signings. At an occupied site the integrand after averaging the signs is the product of two cosines. By the sum and difference identities this equals half the sum of the real parts of two new characters at that site. These new characters are again independent Haar since the sum and difference map is surjective on the product of tori.

Condition on the count k in each block, including the incomplete one. Within a regular block the conditional mean of the product at the chosen sites is bounded in modulus by

$$
\left|\frac{\Re u_{j,1}+\Re u_{j,2}}2\right|^k+\frac{k(k-1)}b .
$$

Here 1,2 denote coordinate vectors. Sampling with replacement gives the first term in modulus, and the chance of a collision is at most k(k−1)/(2b), with the product bounded by one. This justifies using genuine subsets. The error tends to zero at fixed T,h. Different blocks are independent given the counts.

If exactly l of the two means have modulus ≥ δ, the bound in each regular block is at most min(1,l/2+δ) raised to k, plus the error. Apply (4) with rank l. The negative log cost per regular block divided by T, up to arbitrarily small error for large h and small L, is at least

$$
\min_{l=0,1,2}\{l-(c-\eta)\log\min(1,l/2+\delta)\} .
$$

For l = 0 use the positive cap δ, so the additive sampling error can be absorbed even at this value by taking L sufficiently small. Irregular blocks cost at most one before taking negative logs. The number of patterns is at most 4ᴶ. First take η and δ small, then T large to absorb the pattern count and obtain Section 2, then h large and L small. This gives (7) uniformly in the conditioned counts and hence after averaging.

# 4. Consequences

Write a = min(1,c log 2). From (5) and (7),

$$
\Pr_Q(G,\ f\ge e^{(-a+\epsilon)m})\le e^{(a-\epsilon)m}\frac{\mathbb E[1_G f^2]}{\mathbb E f}\le e^{(-\epsilon+\xi+o(1))m} .
$$

Under Q the lower bound f ≥ 2 raised to −|S| always holds. Also Q(f ≤ exp(−(1+ε)m)) ≤ exp(−εm+o(m)) by (5). Together with (6) and ξ < ε/2 these give log f/m → −a with exponential tails. This proves (2).

On E(ε), 1 ≤ 2 raised to (c+ε)m times f. Thus (5) and probability at most one give the upper bound in (1). For the lower bound restrict to E(ε) and f ≤ exp((−a+ε)m). Its Q-probability tends to one. Undo the density f/E f to get original probability at least exp((a−1−ε+o(1))m). Decreasing ε gives (1).

# 5. Scope

The [earlier all-unit test](random-supports-and-all-vanishing-subcollections.md) required c ≥ 2 for this conclusion about the number of signings. Here the law holds down to every fixed c > 1 for Salem inputs. In particular, throughout 1 < c < 1/log 2 the number of returning subsets in a typical returning word is subexponential in m. Above the threshold an exponentially large number is typical even for c below 2. No bounded number of such subcollections is asserted below threshold.

The block construction came from the joint-signing assignment. The regular-count bound uses monotonicity and the embedding boxes. The proof gives no contradiction at the scale L comparable to (log log d/log d)³. It describes what would have to happen along such a sequence and cannot by itself exclude individual Salem numbers in a fixed interval.
