# Salem campaign · 11d · Formal prime-power grids with mixed labels

**Formal comparison.** This variant of [the conjugate grid calculation](11a-simultaneous-interpolation-on-conjugate-grids.md) permits arbitrary prime-power depths and mixed labels. It bounds what follows solely from the local coincidences in a specified model. It does not identify the local valuations of the actual conjugates with those in this model.

# 1. Setup

Let d → ∞, H = log d, h = log H, T = H/h, g = T⁻³. Use any dimension r. Each label v is an r-tuple of positive integer exponents with at most B distinct primes dividing the product of its entries, B fixed. At v take the complete product grid of d distinct powered roots per coordinate and a finite set Jᵥ of Hasse derivative indices closed under coordinatewise decrease. Use finitely many labels and put Jᵥ empty elsewhere. Assume independence on a square monomial selection of maximum individual degrees Dᵢ. Write

$$
W=\sum_v\sum_{\nu\in J_v}(|\nu|+r),\qquad
Z=\sum_v|J_v|\sum_i v_i D_i/d,\qquad M_i=(D_i+1)/d.
$$

For p, group labels by stripping all p factors, writing \(v_i=b_i p^{k_i}\) with p not dividing bᵢ. In each coordinate use a formal chain for each stripped label value and root index. Different chains have distinct reductions. Within a chain use nodes xₖ satisfying

$$
v_p(x_k-x_l)=1+\min(k,l)\quad(k\ne l).
$$

One may take distinct residue representatives in a large enough unramified extension and add p to the power k+1. Let Eₚ be the minimum valuation of a maximal minor of the evaluation map on arbitrary integral polynomial columns over that local ring. Put E = d⁻ʳ Σ Eₚ log p. This tests a bound coming just from these pairwise collision depths and applicable to arbitrary polynomial columns. Different residue tuples split by the Chinese remainder theorem. Indeed powers of the point ideals of tuples distinct modulo p are comaximal, and sufficiently high powers kill all specified derivatives. Thus the cost may be computed separately for each stripped b and choice of root indices.

**Claim.** For every fixed ε > 0,

$$
E\le\epsilon H W+C_{\epsilon,B}g Z.
$$

As in [11a](11a-simultaneous-interpolation-on-conjugate-grids.md), the unrefined row estimate costs at least HW/2 before the LZ term. Consequently this model alone cannot raise the order in that comparison.

# 2. Interpolation

For fixed v,i and complementary orders γ let mᵥ,ᵢ,γ be the number of i-orders in that fiber. With all other label entries and γ fixed, independence of rows at fixed complementary roots gives

$$
\sum_{v_i} m_{v,i,\gamma}\le M_i\le 2D_i/d,\qquad
\sum_{v,i,\gamma}m_{v,i,\gamma}^2
=\sum_{v,\nu\in J_v}(2|\nu|+r)\le2W.\tag{1}
$$

Indeed the projected univariate space has dimension at most Dᵢ+1, and summing 2j+1 over orders from zero to m−1 gives m².

At p in a fixed residue tuple take the parent jets J with label b first, using their translated monomials. In each coordinate order all depth and derivative labels (k,j) by increasing wₖ(j+1), with ties by k then j, where

$$
w_0=1,\qquad w_k=\exp(\eta k)(1+\sqrt{p^k/H^6}),\quad 0<\eta<(\log2)/12\quad(k\ge1).
$$

For every other row (v,ν), take a product of Newton polynomials. In each coordinate include the factor Xᵢ−xₗ once for every preceding label (l,j) in the order, using that coordinate's chain. The product is triangular on these rows in any linear extension of the product order. At an earlier row at least one coordinate has a strictly earlier label, so it vanishes there to sufficient order. At the row itself it has exactly the specified order in each variable and the diagonal entry is a product of the other-node differences. Multiplication by further factors nonzero at this node preserves the argument. The logarithmic cost before imposing the parent conditions is at most

$$
\sum_i(\nu_i+1)w_{k_i}\log p
\sum_{l\ne k_i}\frac{1+\min(k_i,l)}{w_l}.
$$

The inner sum is bounded by a constant by geometric summation. For kᵢ = 0 it is also O(H³/√p), giving a combined coefficient O(h). For positive kᵢ, put x = p to power kᵢ. Uniformly,

$$
w_{k_i}\log p\le x^{1/12}(1+\sqrt{x/H^6})\log x=o(H)+o(g)x.
$$

Through H⁶ the right estimate follows from O(√H h). Above H⁶ divide by x and bound each decreasing term at H⁶. Each row has a positive depth in some coordinate at at most B primes. Using νᵢ+1 ≤ Mᵢ and (1), the total of these costs normalized by dʳ is o(HW)+o(gZ).

# 3. Removing the parent jets

For the row under consideration let S be the set of positive depths and s its cardinality. In each coordinate the Newton polynomial vanishes at depth zero to order at least νᵢ because wₖ > 1 for positive k. Set

$$
t=\min\{j\ge0:\nu+j\mathbf1_S\notin J_b\}.
$$

Multiplying the column by the product of (Xᵢ−x₀)ᵗ for i in S kills the entire parent set. Its additional cost is st log p. Alternatively one may multiply only in coordinate i in S to order equal to the length of the corresponding parent fiber with the other derivative orders fixed. This costs at most Mᵢ log p. If some p to power kᵢ exceeds P = ξ H³/h² for a small fixed ξ > 0, this last bound is O with constant depending on ξ times g vᵢDᵢ/d, since log x divided by x decreases for large x. Summing costs O with constants depending on ξ and B times gZ. It remains to consider active powers at most P.

## Several active coordinates

For s ≥ 2 and a small fixed κ > 0, the rows with st log p ≤ κ H(|ν|+r) together cost at most κ BHW. For the rest, put δ = log p/(κH), so

$$
|\nu|+r<\delta st.
$$

In particular t tends uniformly to infinity. The parent contains the entire cube of increments between 0 and t−1 on S added to ν. Distribute the cost equally among the parent indices u with increments between ceil(t/2) and t−1 on S, at least (t/3)ˢ of them. Each satisfies

$$
st/2\le|u|\le(1+\delta)st,\qquad u_i\ge t/2\quad(i\in S).
$$

At fixed u and s there are at most 2 to power 4s choices of S since all its entries must be at least |u|/(4s). Outside S the child orders are fixed. On S their sum is at most 2δ|u|. Counting nonnegative tuples gives at most (Cδ|u|/s)ˢ choices since δ|u|/s ≥ 1/2. The active depths admit at most (3h/log p)ˢ choices for large d. The stripped label, S and ν determine t, so no further factor arises. Since t is comparable to |u|/s, the total at u for p,s is at most

$$
C|u|\log p\left(\frac{C'h}{\kappa H}\right)^s.
$$

Summing over s ≥ 2 and using the Chebyshev estimate Σₚ≤P log p ≪ P gives at most C″ ξ κ⁻² H|u|. Summing over the parent indices proves the desired estimate for these rows when κ, then ξ, are sufficiently small.

## One active coordinate

Fix b,i and complementary orders γ, with parent length m. Denote child lengths at the i-label bᵢ pᵏ with other coordinates fixed by mₚₖ, including only the primes for which b is stripped and k ≥ 1. The extra cost here is at most

$$
m\sum_{p,k}m_{pk}\log p.
$$

For pᵏ ≤ Y = ζ H²/h with ζ small and fixed, the sum over prime powers of (log p)² is O(ζ H²) by the prime number theorem and the elementary smaller estimate for higher powers. Cauchy first over p,k and then over the fibers, followed by (1), bounds this part by O with constant depending on B times √ζ HW. Each child fiber is used at most B times.

For Y < pᵏ ≤ P set U = Σ mₚₖ in that range. For every fixed τ > 0,

$$
m\sum_{p,k}m_{pk}\log p\le \tau H m^2+C_\tau (h^2/H)U^2,\qquad
g(D_i/d)\sum_{p,k}p^k m_{pk}\ge (\zeta/2)(h^2/H)U^2.
$$

The last inequality uses (1). Thus summing gives at most 2τ HW plus O with constants depending on τ, ζ, B times gZ. Choosing κ, τ and ζ sufficiently small for ε and B, then ξ sufficiently small, proves the claim.

**Scope.** These are formal local minors. The construction is allowed to use all integral polynomial columns, so it places no ceiling on divisibility specific to a selected minor. The restriction B is used when adding the local estimates. The coordinated-powers assignment supplied this extension.
