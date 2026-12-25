# Salem campaign · 12e · Simultaneous congruences and the cost of the number of terms

**Problem.** Can one combine many coefficient congruences in a single expression in powered polynomials to get a large simultaneous divisor at low cost? The following bounds apply to universal prime congruences and the Jensen estimate by the sum of absolute values of terms. Extra input-specific congruences and cancellation below that majorant remain outside the result.

# 1. Necessary form of a universal identity

Let F be monic reciprocal of even degree d ≥ 4 and constant term one. Use Fₐ for the monic polynomial on its powered roots, counting multiplicities. Fix a sum

$$
P_F(X)=\sum_{i=1}^N A_i(X)\prod_{a\le W}F_a(X)^{e_{ia}},
\quad A_i\in\mathbb Z[X]\setminus\{0\},\qquad
e_i\in\mathbb Z_{\ge0}^{W}
$$

with distinct exponent vectors and fixed coefficients independent of F. For a prime p, collapse the index a to its p-free part and add multiplicities at equal indices. Denote the result by Cₚeᵢ.

**Lemma.** Take u ≥ 3 with p to power u/2 greater than 2W, and d ≥ 2u(N−1). The congruence \(P_F\equiv0\pmod p\) for every Salem polynomial F of degree d is equivalent to

$$
\sum_{i:C_p e_i=b}A_i(X)\equiv0\bmod p\qquad\text{for every }b.\tag{1}
$$

**Lifting the reductions.** Every monic reciprocal input of degree d = 2e over the prime field with constant one lifts to a Salem polynomial of the same degree. Express it as Xᵉ times a monic polynomial in X+1/X using reciprocal symmetry. Prescribe this trace polynomial modulo p and prescribe an irreducible monic polynomial of degree e modulo a different prime. The latter exists, for instance by using the minimal polynomial of a generator of the multiplicative group of the degree-e finite field. Fix a monic real polynomial V of degree e−1 with distinct roots in (−2,2). Round the coefficients of (Y−M)V(Y) in the two prescribed residue classes by the Chinese remainder theorem. The errors are bounded independently of M. After division by −M the rounded polynomial tends to V on compact sets. Thus for large M it has e−1 roots in (−2,2), and the remaining real root tends to positive infinity by the penultimate coefficient. It is irreducible by its second reduction. Adjoining a solution of X²−YX+1 at the exterior trace doubles the degree because the discriminant is negative under an ordinary embedding. This gives a Salem lift. It need not have small measure.

**Separating the collapsed powers.** Let α generate the multiplicative group of the finite field of size pᵘ. Form B with roots its Frobenius orbit and their inverses. The B with distinct p-free power indices a ≤ W have degree 2u, simple disjoint root sets and avoid 1. Indeed an intersection requires a pʲ congruent to ±b modulo pᵘ−1. Interchanging the roles and applying inverse Frobenius if needed gives 0 ≤ j ≤ u/2. Then W(p to power u/2 plus 1) is less than pᵘ−1. The only possibility is equality with positive sign, hence j = 0 and a = b. This also verifies the claimed orbit sizes by using the same index twice.

Test the congruence on the following reductions.

$$
F^{(j)}=B^j(X-1)^{d-2uj},\qquad 0\le j<N.
$$

These have Salem lifts by the preceding argument. Taking powers commutes with reduction by symmetric polynomials. In characteristic p the p-power operation permutes the roots with multiplicities. The term of exponent vector eᵢ therefore has product part

$$
(X-1)^{dr_i}V_{C_p e_i}(X)^j,\qquad
r_i=\sum_a e_{ia},\qquad
V_b(X)=\prod_a\left(\frac{B_a(X)}{(X-1)^{2u}}\right)^{b_a}.
$$

These V functions are distinct for distinct collapsed vectors by the disjointness of the roots. The Vandermonde system over the rational function field has full column rank. Since rᵢ is constant on each class, (1) follows. Conversely (1) suffices by the same Frobenius permutation.

# 2. Counting simultaneous primes

Let Q be squarefree and positive, with (1) for every prime divisor of Q. Use m for logarithmic Mahler measure and take 0 < L < 1/e, using Euler's number in this inequality. Define

$$
W_i=\sum_a a e_{ia},\quad r=\max_i r_i,\qquad
\mathcal B=\log Q-\log\sum_i\exp(m(A_i)+LW_i).
$$

**Theorem.**

$$
\mathcal B\le\min\{r,\log_2 N\}\,(\log(1/L)-1).\tag{2}
$$

First choose a vector maximizing the product of all its indices with multiplicities. If p dividing Q is absent from this product, every distinct vector with the same collapse would have to raise some index by a positive power of p, contradicting maximality. Thus p divides Aᵢ coefficientwise by (1). Consequently Q divides Aᵢ times this product. The Mahler measure dominates integral content. It follows that

$$
\mathcal B\le\sum_a e_{ia}(\log a-La)\le r(\log(1/L)-1).
$$

For the support estimate build a binary decision tree. At any node with several vectors take the largest index a where their entries differ. Choose a positive multiplicity occurring on a proper nonempty subset and split off this subset as the positive branch. Mark every yet unmarked prime common to a and Q. Let c be the sum of logarithms of newly marked primes. Both children inherit the marks on that path.

At a singleton leaf i every still unmarked prime p dividing Q must divide Aᵢ. Indeed any vector with the same p-collapse would follow the same path. At each test p does not divide a and all higher entries are common among the current vectors, so the collapsed entry at a determines the original one. This proves, by (1),

$$
\log Q-m(A_i)\le\sum_{\rm path}c,\qquad
W_i\ge\sum_{\rm positive\ branches\ on\ path,\ c>0}\exp c.
$$

For the second inequality, each positive test ensures an occurrence of its index. If tested repeatedly the newly marked products are coprime and their product divides this index. Their sum is at most this product, since each is at least two.

Choose a random path by a fair independent coin at each step. If π is the distribution on leaves and D the expected path length, its entropy is D log 2 ≤ log N. By the log-sum inequality the logarithm of the exponential sum in the definition of the budget is at least the expected exponent plus this entropy. Hence the budget is at most the expected sum of charges per visited node

$$
c-\tfrac12 L e^c-\log 2\quad(c>0),\qquad -\log2\quad(c=0).
$$

The first expression is maximized at exp c = 2/L and both are at most log(1/L)−1. This proves (2).

# 3. Sharp support requirement for an individual ratio

For two terms with coefficients 1,−1, assume the collapses agree at s ≥ 1 distinct primes. The largest index where the vectors differ is divisible by all s primes, since otherwise that index would survive the respective collapse. Each term has at least 2 to power s−1 factors. Indeed the difference array on the s prime valuations and the remaining prime-free index has zero marginal sums along every valuation coordinate. A nonzero such integer array has absolute sum at least 2ˢ, by slicing in the last coordinate and observing that at least two slices are nonzero and satisfy the remaining conditions. The positive and negative masses agree. Equality is attained by separating the squarefree divisors of the product of the s primes according to parity of the number of prime factors.

# 4. Interpretation

If L = m(F), then m(Fₐ) = aL. Convexity of the logarithm of a sum of exponentials gives

$$
\int_{\mathbb T}\log\left(\sum_i |A_i|\prod_a |F_a|^{e_{ia}}\right)
\ge \log\sum_i\exp(m(A_i)+LW_i).
$$

The net gain from log Q after subtracting this absolute termwise bound is therefore no larger than (2). If L is comparable to (log log d / log d)³ and N is bounded by a fixed power of log d, (2) is O((log log d)²), smaller than log d in order. This applies directly to formal collapse congruences, and to input-independent identities holding on all degree-d Salem polynomials in the range of the lemma. The argument leaves open both cancellations and additional congruences on small-measure inputs. The simultaneous-congruence assignment supplied the lifting and counting arguments.
