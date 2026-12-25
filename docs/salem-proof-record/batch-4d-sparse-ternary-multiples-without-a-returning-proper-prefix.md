# Salem campaign · Batch 4d · Sparse ternary multiples without a returning proper prefix

**Prescribed ends without a vanishing proper prefix.** The point of this refinement of [4c](batch-4c-two-prescribed-ends-with-genuine-ternary-digits.md) is to establish that the sparse relations cannot all be explained by exact returns of disjoint consecutive pieces. It is not a statement of irreducibility of the ternary polynomial.

# 1. Statement

Let λ be a Salem number of degree d, L = log λ → 0, with

$$
L\log d\to0,\qquad d\log(6N)=o(NL).
$$

This includes the hypothetical near-Dobrowolski regime for Salem numbers, for instance with N = d². Fix c > 1, T > 0 and R. Prescribe ternary digits on the first and last ⌊T/L⌋ sites of length N, with at most R nonzero prescriptions and with the two outermost sites nonzero. Then there are at least

$$
\exp\big((c+o(1))NL\log(1/L)\big)
$$

distinct length N ternary polynomials with the prescribed ends, (c+o(1))NL nonzeros and the following two properties. The polynomial vanishes at λ. Every nonempty proper prefix, starting with the constant coefficient, has nonzero value at λ. Equivalently no cut into consecutive pieces gives two returns. We do not exclude a vanishing subcollection of interlaced terms.

# 2. A range of shorter lengths

We first work on scales M satisfying

$$
d\log(6M)=o(ML),\qquad ML^2=o(d),\qquad \log M=o(dL).\tag{1}
$$

Such scales are available under the hypotheses. Indeed the classical Dobrowolski lower bound L ≫ (log log d/log d)³ implies log(1/L) = O(log log d) and log d = o(dL). The first two conditions can be imposed simultaneously by L log d → 0. The final choice relative to N is given in Section 6.

Use independent ternary digits with nonzero probability p = cL and fair signs. For n positions let Zₙ be the probability of vanishing, Aₙ = −log Zₙ, as in 4c. Let Bₙ be the negative log return probability when each digit is instead a difference of two independent Poisson variables of mean p/2 each. Both costs start at zero. From (3) and its iteration in 4c and the matching packing bound there,

$$
A_n=nL+o(ML)\qquad (M/2\le n\le 3M).\tag{2}
$$

Comparison of the one-site characteristic functions gives

$$
B_n\le A_n\le B_n+C n p^2.\tag{3}
$$

Indeed with a = 1−cos θ in [0,2], exp(−pa−Cp²) ≤ 1−pa ≤ exp(−pa). Multiply and integrate. Thus (2) holds for Bₙ too. The sequence Bₙ has nonincreasing increments by the two-copy argument of [4b, Section 2](batch-4b-exact-edge-law-for-salem-relations.md).

# 3. Short prefixes and typical increments

Fix 0 < γ < (c−1)/4. There is a fixed δ > 0 sufficiently small, depending on c,γ, so that with b = ⌊δd/L⌋,

$$
B_i\ge(1+3\gamma)iL\qquad (1\le i\le b).\tag{4}
$$

Indeed partition i consecutive powers into r = ⌈i/d⌉ pieces of length at most d. Within each piece the powers are linearly independent over the rationals, so their phases under Haar probability are jointly uniform on the full product of circles. This follows by checking every nonconstant Fourier coefficient. Apply Hölder with exponent r to the r pieces to obtain

$$
e^{-B_i}\le\left(\int_{\mathbb S^1} e^{-rp(1-\operatorname{Re}z)}\,dz\right)^{i/r},
$$

where the circle has probability measure. The negative log of the integral is rp+O((rp)²) by Taylor expansion and rp ≤ c(δ+L). This proves (4).

Next, uniformly for M/2 ≤ j ≤ 3M, we have

$$
A_{j+1}-A_j\ge (1-o(1))L .\tag{5}
$$

The exact ratio Zⱼ₊₁/Zⱼ is 1−p+p fⱼ(1), by adjoining one site on the side of positive powers in the notation of 4c. The uniform upper estimate (2) of 4c and F꜀(1) = 1−1/c give (5). This uses no monotonicity assertion for the ternary product.

Outside o(M) exceptional n in [M,2M], simultaneously for every 1 ≤ i ≤ b,

$$
A_n-A_{n-i}\le (1+\gamma)iL.\tag{6}
$$

To see this put eⱼ = max(0,Aⱼ−Aⱼ₋₁−L) in the range from ⌊M/2⌋+2 to 2M. Their sum is o(ML), by telescoping (2) and bounding the negative parts by (5). Since b = o(M), a bad n ends an interval of i ≤ b entries with sum exceeding γiL. Select such intervals greedily in decreasing order of length, keeping disjoint intervals. Each rejected interval meets a retained one at least as long, hence is contained in its threefold enlargement. The retained total length is at most Σeⱼ/(γL) = o(M). This bounds the number of bad n as claimed.

# 4. All cuts

Given the whole word vanishes, the probability of a cut at i with both pieces vanishing is exactly ZᵢZₙ₋ᵢ/Zₙ by independence and translation. For d ≤ i ≤ b, equations (3), (4) and (6) show this is at most exp(−2γiL). The same holds at the other end.

For b ≤ i ≤ n/2 consider first

$$
B_i+B_{n-i}-B_n=\sum_{j=1}^i\big((B_j-B_{j-1})-(B_{n-i+j}-B_{n-i+j-1})\big).
$$

Every summand is nonnegative by concavity. In the first b terms the subtracted increments are at most (1+o(1))L, by comparison with the secant between ⌊M/4⌋ and ⌊M/2⌋. Here (2) for B on the slightly larger interval [M/4−1,3M] follows by the identical proof at comparable lengths. Thus (4) gives a lower bound 2γbL for the displayed sum. Passing to A by (3) loses at most Cnp² = o(d) by (1). The resulting cut probability is at most exp(−γ bL) for large d. Use symmetry for i ≥ n/2.

Combining the two ranges and summing over at most 2M cuts, the conditional probability of any cut with both lengths at least d is at most exp(−γ′dL) for some fixed γ′ > 0, by log M = o(dL). At a cut with one length less than d, that shorter piece could vanish only if all its digits were zero, by minimality of the degree. Nonzero outermost digits exclude these cuts.

# 5. Prescriptions survive the cut test

Let m = ⌊T/L⌋. In addition to the exceptional lengths for (6) discard lengths for which n−2m is exceptional in (1) of 4c. This costs o(M) more, by covering the translated interval by finitely many comparable dyadic intervals. For any specified ends in the theorem the free middle cancels their reading with probability at least a constant times Zₙ₋₂ₘ by the two-sided formula, since F꜀ is continuous and strictly positive on a fixed compact set. As Zₙ₋₂ₘ ≥ Zₙ, the conditional probability of these ends given a return is at least a constant times

$$
(p/2)^R(1-p)^{2m}\gg_{c,T,R} L^R.
$$

This dominates exp(−γ′dL). Subtracting the cut bound leaves at least exp(−nL−o(ML)) unconditional probability for returns obeying the prescriptions and having no such cut. All estimates are uniform for the good lengths.

The probability of returns with |K/(nL)−c| ≥ η, where K counts occupied sites and η > 0 is fixed, is exponentially smaller. Indeed for any sufficiently small fixed v of either sign,

$$
\mathbb E_p[1_{\rm return}e^{vK}]=(1-p+pe^v)^n Z_n\left(\frac{pe^v}{1-p+pe^v}\right)=\exp\{[c(e^v-1)-1+o(1)]nL\}.
$$

Here the argument of Z denotes the altered probability of a nonzero digit. Its ratio to L tends to ceᵛ > 1, so (2) applies by the same Riemann sums as in 4c. Markov with the appropriate sign proves the assertion. Taking η slowly down to zero, then dividing by the upper bound (p/2)ᴷ on the probability of one word, proves the claimed count for every good n, uniformly. The same proof allows any fixed larger bound on the number of marks prescribed.

# 6. Reaching every length

Two such words can be joined with a single site of overlap, prescribing +1 at the last site of the first word and −1 at the first site of the next. The overlapping digit becomes zero. The sum still vanishes. At a cut before the shared site the prefix belongs to the first word and cannot vanish. At a cut after that site the suffix belongs to the second word and cannot vanish. These two alternatives cover every cut. The operation is injective for fixed lengths since the original two shared digits are known. Iteration maintains the conclusion.

First this proves the required existence and count for every length n in [M,2M] at any scale (1). Choose two good lengths a,b′ with a+b′ = n+1 near n/2. For example take a in [0.45n,0.55n] and b′ = n+1−a. Only o(M) are excluded for either length by Section 5 at finitely many comparable scales. Give each piece the corresponding outer prescription, the required inner sign, and zeros on its other prescribed inner sites. The counts multiply, and the loss of two marks and one site has negligible effect because ML → ∞.

Finally take

$$
M=\left\lfloor\min\left(\frac N4,\ \frac{d\log d}{L\sqrt{L\log d}}\right)\right\rfloor.
$$

This choice satisfies (1) by the hypotheses and the Dobrowolski lower bound noted in Section 2. Split N−1 into k = ⌈(N−1)/(2M−1)⌉ nearly equal integers between M−1 and 2M−1. This is possible for large M since N ≥ 4M and the average is at least M−1 and at most 2M−1. Take lengths equal to those integers plus one, and join the pieces with one-site overlaps as above. The first and last pieces carry the given outer prescriptions, with fixed signs and zeros on the other ends at the joins. Each piece lies in the range just proved, with uniform errors. The sum of lengths is N+k−1, the loss in weight is 2(k−1), and k = O(N/M) = o(NL). Injectivity proves the count and weight for all N.

**Interpretation.** Exact consecutive splitting alone cannot explain the supply of sparse multiples under the near-Dobrowolski hypothesis. The proof does not rule out splitting with a nonzero intermediate reading or splitting by interlaced supports. Indeed the final joining argument exhibits a known intermediate reading. Neither a Salem gap nor the unrestricted asymptotic improvement follows.
