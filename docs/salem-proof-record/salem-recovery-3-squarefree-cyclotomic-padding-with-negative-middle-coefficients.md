# Salem recovery 3 · Squarefree cyclotomic padding with negative middle coefficients

**Complete recovered construction.** Let F be any Salem minimal polynomial, λ its real root greater than one, ρ = 1/λ, n its degree. For every sufficiently large N there are arbitrarily large even D and squarefree cyclotomic products A, avoiding any prescribed finite list of conductors, such that

$$
Q(z)=F(z)A(z)=1+z^D-\sum_{N<j<D-N} b_j z^j,\qquad b_j=b_{D-j}\in\mathbb Z_{>0}.
$$

All thresholds here may depend on F. This gives no upper bound for D in terms of n alone in the recovered argument.

# Lemma 1. Formal cancellation

Write Tⱼ for the sum of the j-th powers of all roots. Reciprocity gives the following identities in formal series.

$$
F(z)=\prod_{k\ge1}(1-z^k)^{e_k},\quad ke_k=\sum_{d\mid k}\mu(k/d)T_d,\quad H_N=\frac{F}{\prod_{k\le N}(1-z^k)^{e_k}}=1+O(z^{N+1}).
$$

Removing the first nonconstant coefficient successively gives integral exponents. Logarithmic differentiation and Möbius inversion give the displayed formula. Since Tⱼ = λʲ + O_F(1) and proper divisors are at most k/2, one has k eₖ = λᵏ + O_F(k λᵏᐟ²). Only finitely many exponents are negative.

Put Y = H_N/(1−λz), Θ = z d/dz and let uⱼ be the coefficients of Θ log Y, with u₀ = 0. For j ≥ 1,

$$
u_j=\lambda^j-T_j+\sum_{k\le N,\ k\mid j}ke_k=\sum_{k\le N,\ k\mid j}\lambda^k+O_F(N^2\lambda^{N/2}).
$$

For j ≤ N this is exactly λʲ by the first formula. Uniformly in j, uⱼ is bounded below by a fixed negative constant because the negative exponents have finite support. Also |uⱼ| = O_F(λᴺ) by the geometric sum. Whenever a divisor k lies in [N/4,N], the lower bound on all other negative contributions and the estimate for k eₖ give uⱼ−1 ≥ λᵏ/2 for large N.

# Lemma 2. Increasing Taylor coefficients

Set U = (1−z)Y and cⱼ = uⱼ−1 for j ≥ 1. Then

$$
 [z^j]\frac{\Theta^2 U}{U}=j c_j+\sum_{i=1}^{j-1} c_i c_{j-i}.
$$

We check strict positivity. For j ≤ N every term is positive. For N < j ≤ 2N the balanced pair with i = floor(j/2) contributes at least a constant times λʲ. Negative terms together cost O_F(j(1+λʲ⁻ᴺ)), since a negative index exceeds N and its partner is below j−N. For j > 2N the negative cost is O_F(j λᴺ).

Write j = rN+s with 0 ≤ s < N, r ≥ 2. If r+s ≥ N, use the positive summands

$$
j=(r+1-N+s)N+(N-s)(N-1).
$$

The product contributes at least λ²ᴺ⁻¹/4. When j ≥ 4N² there are at least a constant times j/N² representations as aN + b(N−1) with a,b positive. Indeed b runs through one residue class modulo N up to (j−N)/(N−1). Their combined contribution dominates the cost uniformly. For j ≤ 4N² one such term suffices.

If r+s < N, put

$$
v=\max(0,\lceil(N/4-s)/r\rceil),\qquad i=r(N-v),\quad j-i=s+rv.
$$

The second summand lies in [N/4,N]. For v positive this follows by rounding when r ≤ 3N/4, and otherwise v = 1 and r+s < N. Also N−v ≥ 7N/8−1. The product is at least λ raised to 9N/8−1 divided by four, enough since j < N². This covers all cases.

Since U(0)=1 and Θ²U equals U times a series with zero constant and strictly positive other coefficients, induction gives strictly positive coefficients of U. Thus aⱼ = [zʲ]Y satisfies aⱼ−aⱼ₋₁ > 0, with a₋₁ = 0.

# Lemma 3. Negative tail

Let gⱼ = uⱼ−λuⱼ₋₁. Then g₁ = λ and g₂ through g_N vanish. For m > N write r = floor((m−1)/N). The partial sum is

$$
G_m=\sum_{j=N+1}^m g_j=u_m-(\lambda-1)\sum_{j=1}^{m-1}u_j-\lambda.
$$

Each k ≤ N occurs at least r times in the divisor main terms of that sum, giving a lower bound r times the sum of λᵏ over k ≤ N, less O_F(m N² λᴺᐟ²). For uₘ the divisors above N/2 are separated by at least N²/(4m), since the integers m/k differ by at least one. As m ≤ (r+1)N, their geometric sum is at most

$$
\frac{\lambda^N}{1-\exp(-N\log\lambda/(4(r+1)))}\le \lambda^N\left(1+\frac{4(r+1)}{N\log\lambda}\right).
$$

Smaller divisors contribute O_F(N λᴺᐟ²). Hence

$$
G_m/\lambda^N\le 1-r\lambda+O_F((r+1)/N+rN^3\lambda^{-N/2})<0
$$

uniformly for r ≥ 1 when N is large. Differentiating H_N = (1−λz)Y cancels the term g₁z and gives ΘH_N = Y times the series of gⱼ for j > N. Summing by parts gives

$$
m[z^m]H_N=\sum_{j=N+1}^{m}G_j(a_{m-j}-a_{m-j-1})<0.
$$

These coefficients are integral. The pole of H_N at one has order equal to the sum of eₖ through N. Every other pole misses at least one of the contributions from N and N−1, which eventually exceed the fixed total negative contribution. Thus one is uniquely dominant in pole order. Its leading constant is negative since F(1) < 0 by the real pair and conjugate pairs. Partial fractions give coefficients tending to negative infinity.

# Lemma 4. Clearing the negative exponents

List each negative eⱼ with multiplicity −eⱼ, with v entries in all. For each choose two new distinct odd primes p,q greater than N and all earlier primes. Take jp,jq beyond a cutoff where every coefficient of H_N is less than −v−1. Multiply H_N for this entry by

$$
\frac{1-z^{jpq}}{(1-z^{jp})(1-z^{jq})}.
$$

Its coefficients are zero or one, by taking the coefficient of jp in a representation by jp and jq between 0 and q−1. The resulting representations are unique by coprimality. Each multiplication keeps the initial gap and increases any tail coefficient by at most one, since only the initial constant can contribute positively besides the unchanged old coefficient. Induction therefore preserves strict negativity.

Together with the existing factor 1−zʲ this ratio gives Φₚᵩ(zʲ), where the subscript means the product pq. Its roots are simple, with orders pq times divisors of j. Fresh primes make the products disjoint. Call their product A₋. List the positive exponents with repetitions as j₁,…,j_b. The resulting series is

$$
J(z)=\frac{F(z)A_-(z)}{\prod_{i=1}^b(1-z^{j_i})},\qquad [z^k]J=-c k^{b-1}+O((k+1)^{b-2}),\quad c>0.
$$

Here b ≥ 2 and the asymptotic follows by partial fractions, since only one has pole order b and its leading constant is F(1)A₋(1) divided by the product of the jᵢ. All choices to this point are now fixed.

# Lemma 5. Clearing the positive exponents

Take distinct fresh primes Pᵢ in [P,2P] and put Lᵢ = jᵢPᵢ. Such choices exist for arbitrarily large P by the prime number theorem. Set

$$
Q=J\prod_i(1-z^{L_i})=F A_- A_+,\quad A_+=\prod_i\Phi_{P_i}(z^{j_i}),\quad D=\sum_iL_i+C,\quad C=n+\deg A_--\sum_i j_i.
$$

Each new factor has simple roots of orders Pᵢ times divisors of jᵢ. These are pairwise disjoint and avoid all old orders by freshness. All added orders can exceed any fixed cutoff. All factors are reciprocal of even degree. For k < P the coefficients agree with J. For P ≤ k ≤ D−P put x = k/P and lᵢ = Lᵢ/P. Inclusion and exclusion in the product and Lemma 4 give

$$
[z^k]Q=-cP^{b-1}\sum_{I\subseteq\{1,\ldots,b\}}(-1)^{|I|}\left(x-\sum_{i\in I}l_i\right)_+^{b-1}+O(P^{b-2}).
$$

The sum is (b−1)! times the convolution of the indicators of [0,lᵢ] evaluated at x. This follows by inclusion and exclusion on the volume of the simplex with upper coordinate bounds and differentiation in x. The convolution is continuous and positive strictly between zero and the sum of the lengths, since the slice then meets the interior of the box. Here all lengths lie in [1,2N] and x stays at least 1/2 from both ends for large P. Compactness gives a positive uniform lower bound. The error is uniform because b is fixed. Reciprocity covers the remaining indices. This proves the claimed sign pattern.
