# Salem campaign · 10c · Largest fibers for adaptive vector alphabets

**A vector version of the largest-fiber formula.** This note uses [Kolpakov’s largest-fiber argument](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/the-largest-fiber-after-choosing-the-digits-on-a-random-set.md). His scalar theorem allows adaptive alphabets of fixed size. Here the letters have vector values and arbitrary fixed weights. The answer depends on their largest masses on affine subspaces. The external entropy inputs are specified below. The new calculations concern the vector formula and its application. No priority claim is made.

# 1. Statement

Let α range over nontorsion algebraic units, L = log M(α) → 0, d = deg α, m = nL and d log(6n) = o(m). Let S be uniform on k-subsets of [0,n) with k/m → c > 0. Fix a nonempty finite family of probability laws on a common finite subset of ℤʳ, r fixed. At each retained position i choose any one law πᵢ from this family after seeing S, then draw independent letters Vᵢ from the chosen laws. Write

$$
P(S)=\max_{\{\pi_i\},\,y}\Pr\left\{\sum_{i\in S}V_i\alpha^i=y\right\},\qquad
\rho_j=\max_{\pi,\,E:\dim E=j}\pi(E)\quad(0\le j\le r),
$$

with E a real affine subspace. For each fixed s > 0,

$$
\lim\frac{\log\mathbb E P(S)^s}{m}=
\max_{\substack{z_j\ge0\\\sum z_j=1}}
\left\{c\log\left(\sum_{j=0}^r z_j\rho_j^s\right)-s\sum_{j=0}^r j z_j\right\}. \tag{1}
$$

In particular outside probability exp(−Ω(m)) for every fixed tolerance,

$$
-\frac{\log P(S)}m=\min_{0\le j\le r}\{j-c\log\rho_j\}+o(1). \tag{2}
$$

This statement concerns the largest fiber, whose target may be chosen separately for each S. No cancellation is required at a predetermined target.

# 2. Entropy input and the exchangeable block

We detail the use of the cited estimates. Write Ent for Shannon entropy in nats. For a fixed finite list of integer vector labels, an exchangeable word W of length k has letters (i,v) with all positions distinct. The letter value is vαⁱ in a fixed-dimensional vector space over the number field. Suppose its total value is zero and Ent(W) ≥ k log n−O(m). Additional finite marks are allowed in the letter. For a small cutoff a>0, take a prefix A of length b and let π_A be the conditional law of the next letter. At position i mark the letters with mass at least a/n and let dᵢ be the rational rank of their value vectors v. We use

$$
\operatorname{Ent}(W)\le k\,\mathbb E\operatorname{Ent}(\pi_A)-L\mathbb E\sum_i d_i+\epsilon m+o(m). \tag{3}
$$

For the word W₀ of positions and position marginal ν_A one simultaneously has Ent(W₀) ≤ k E Ent(ν_A)+εm+o(m). The errors can be made arbitrarily small at fixed cutoff, on a further subsequence of any subsequence.

Here are the dependencies and proof. Use the [independent probe rank bound (3) and transfer to a short block (7)](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/the-largest-fiber-after-choosing-the-digits-on-a-random-set.md#changing-directions-of-independent-probes), together with the [dummy-slot comparison (4)–(9)](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/transferring-independent-probes-to-two-coloured-signings.md#leaving-a-slot-available). These inputs use the [conditional sparse entropy theorem](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/sparse-entropy-after-revealing-the-available-positions.md#the-entropy-bound).

Conditional next-letter entropies decrease by exchangeability and conditioning. Through k/2 they lie within a constant of log n because the total deficit from k log(n times the fixed alphabet size) is O(m). Choose a following block D of length t with b ≤ κt, b+t ≤ k/2 and t/m = θ bounded below for fixed κ, on which the decrease is at most κ. This is possible by taking more successive intervals than the constant variation divided by κ, at endpoints growing by a fixed factor greater than 1+1/κ. The upper endpoint can instead be any fixed positive fraction of m below k/2. The divergence of the block given A from t independent samples of π_A is at most κt on average, by the entropy chain rule. Given A both D and the remaining suffix determine the sum Y of values in D, so their conditional mutual information is at least Ent(Y|A). Counting prefix and individual-letter entropies now gives

$$
\operatorname{Ent}(W)\le k\mathbb E\operatorname{Ent}(\pi_A)-\operatorname{Ent}(Y\mid A)+O(b).
$$

The position version follows by revealing the full prefix and discarding this subtraction. The sum entropy is O(m) by the same inequality.

To see precisely how the transfer applies, choose one marked letter per distinct nonzero vector at each site. For these vectors the cited rank bound gives probe entropy at least L E Σ dᵢ−ε′m−o(m), conditional on prefix and availability. At each chosen letter the number of available copies is independent Poisson of mean δL/p₀ and each is used independently with probability p₀ = exp(−C₀/δ). The constant C₀ comes from that rank bound at error ε′. The cited dummy-slot inequalities apply to arbitrary abelian-group values and cost at most

$$
\operatorname{Ent}(Y\mid A)+m\left[\kappa\theta+O\left(\frac{\delta/\theta+C_0\sqrt\kappa}{a}\right)+o(1)\right]
$$

as an upper bound on the same entropy. In that calculation the cutoff a/n converts a next-letter weighted sum into an unweighted sum, a dummy slot probability 1/2 gives the comparison of translated laws, and one multiplies the resulting sum of coin gains by δL/p₀. The required entropy bound for the random partial sum is O(m) since revealing the complementary block costs mutual information at most κt and the length costs log(t+1). Take ε′ small, then κ small for a,C₀, then δ small given the resulting lower bound on θ. This proves (3) with its stated external inputs.

# 3. Application to adaptive vector letters

Put U = Σ over k-sets of P(S)ˢ. Draw S proportional to P(S)ˢ and fix one maximizing choice of laws and target. Draw q independent words from their law conditioned on that target, with integer q > max(1,s). Order the positions uniformly and jointly, and let W carry at each position the chosen law label and the q letter values. The site contributes a vector of q−1 differences from the first value, times αⁱ, so W has total zero. Put τ = s/q. Let R be the sum of the logs of all chosen one-letter probabilities across the q words. The exact identity is

$$
\log(k!U)=(1-\tau)\operatorname{Ent}(W_0)+\tau\left(\operatorname{Ent}(W)+\mathbb E R\right). \tag{4}
$$

Indeed the conditional entropy of W given W₀ is q E log P(S)−E R, while Ent(W₀) = log(k!U)−s E log P(S). Since the smallest positive alphabet mass is fixed, P(S) ≥ exp(−O(k)); hence Ent(W) ≥ Ent(W₀) ≥ k log n−O(m). Here log of the falling factorial of length k is k log n+o(m) since k/n tends to zero.

For each prefix use (3) on the differences and let dᵢ be the rank at site i. All marked q-tuples at that site have their differences in one linear subspace of dimension dᵢ. The inverse image of this subspace in the original tuples has dimension dᵢ+r. With t₀ laws, the sum over the laws of their q-fold product masses on the marked tuples carrying that law is bounded by the quantity Wᵢ defined by

$$
W_i= t_0\max_{\ell_1+\cdots+\ell_q\le d_i+r}
                        \prod_{j=1}^q \rho_{\ell_j},\qquad 0\le\ell_j\le r.
$$

To prove this project the inverse-image subspace onto its first j coordinates in succession, where each coordinate is an r-vector. The dimension increments ℓⱼ sum to at most dᵢ+r. With preceding coordinates fixed the next coordinate lies on an affine space of dimension ℓⱼ. Independence bounds successive conditional probabilities of satisfying these necessary projection conditions by ρ at the corresponding dimension.

At fixed q the conditional mass of unmarked letters is O_q(a). Given a site, the conditional entropy of the remaining marks plus their mean log product weight is bounded by the log of their total weight by the Gibbs inequality. Applying this separately to marked and unmarked letters, and optimizing the position law, gives

$$
(1-\tau)\operatorname{Ent}(\nu_A)+\tau(\operatorname{Ent}(\pi_A)+\mathbb E[R_1\mid A])
\le \log\left(\sum_i W_i^\tau\right)+O_q(a\log(1/a)).
$$

Here R₁ denotes the log product weight of the next letter. In detail, reveal the marked flag at binary entropy cost O_q(a log(1/a)); conditional on either flag apply the position entropy bound with weights Wᵢ to power τ or, for the discarded flag, t₀ to power τ. Since Wᵢ ≥ t₀ ρ₀^q for every i, the discarded flag changes the upper bound by O_q(a) beyond the flag entropy. By exchangeability E R = k E R₁.

Take a maximizing tuple of increments for each i, and let zⱼ be the proportion of all nq increments equal to j. Arithmetic-geometric mean and the dimension constraint yield

$$
\sum_i W_i^\tau\le n t_0^\tau\sum_j z_j\rho_j^s,\qquad
\tau L\sum_i d_i\ge sm\sum_j jz_j-srm/q.
$$

Combine with (3)–(4). Bound by the maximum over z before averaging over the prefix. Subtract log(k! binom(n,k)) = k log n+o(m). First let entropy errors and a tend to zero for fixed q, then q grow to infinity, removing the terms srm/q and kτ log t₀. The subsequence version of (3) suffices since any violation survives passage to a further subsequence. This proves the upper bound in (1).

# 4. Lower bound and concentration

Partition [0,n) into consecutive intervals of asymptotic length fractions zⱼ, omitting zero fractions. In interval j choose the law and affine space giving ρⱼ and require every letter there to be in that space. Given S this costs a probability factor ρⱼ for each such site. Subtract a fixed letter in that space at every retained site. The differences occupy a rational span of dimension at most j because the alphabet is integral. Projection to at most j coordinate axes is injective on that span even after scalar extension to the field of α. Each projected sum on an interval of length b has at most exp(bL+O(d log(6n))) possible values by the embedding boxes of 10a, after dividing out the initial power of the unit. The fixed coefficient bound changes the O constant only. Consequently the largest conditional fiber has mass at least exp(−m Σ jzⱼ−o(m)), by counting independently across the intervals.

Raise this bound with the letter probabilities included to power s and average over S. The expectation of the product of weights ρⱼˢ at the k sampled sites is exp(o(m)) times (Σ zⱼ ρⱼˢ)ᵏ. Indeed all nonempty blocks have positive limiting fraction, so sampling without replacement changes each membership pattern probability from that with replacement by exp(O_z(k²/n)), up to exp(o(k)) for rounding. This proves (1).

For (2) put all mass on a single minimizing j for the deterministic lower bound on P. For the upper bound expand the right side of (1) for s decreasing to zero. Since all ρⱼ are positive the expansion is uniform and gives −s minⱼ(j−c log ρⱼ)+O(s²). Markov with a sufficiently small fixed s proves exponential concentration.

**Use and limits.** As one example take the uniform law on even-parity columns of signs. Intersections with affine subspaces then control high Boolean Fourier moments for typical supports. This application is worked out separately. The proof depends on the cited independent-probe estimates for general units. It gives a leading exponential rate, with no positive lower bound on L beyond the input results.
