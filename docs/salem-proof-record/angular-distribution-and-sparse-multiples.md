# Salem campaign · Angular distribution and sparse multiples

**Completed report.** Neither target follows from the angular and sparse tests below.

# 1. An integral counterexample to the proposed geometric inference

Fix 0 < β < 1 and let M tend to infinity. Set

$$
B=\prod_{M/2<q\le M}\Phi_q,\quad e=\deg B,\quad m=\lfloor M^{2\beta/(1-\beta)}\rfloor,\quad F(X)=B(X^m),\quad d=me.
$$

By the summatory totient estimate e is comparable to M², and m is comparable to dᵝ. The roots are simple roots of unity separated in angle by at least c/d, since reduced fractions of denominators at most M have spacing at least 1/M² modulo one and taking mth preimages divides this by m. The power sums sₖ vanish for m not dividing k by summation on fibers. Yet for

$$
E_n(G)=\sum_{k\ge1}e^{-k/n}|s_k(G)|^2/k
$$

we have E_d(F) ≥ ((1−β)/2−o(1))d log d. Also F divides a nonzero ternary polynomial of degree O(d log d).

**Proof.** Distinct factors in B have resultant modulus one. A prime ℓ dividing it would give a common root modulo ℓ. The roots of Φ_q there have order q with its ℓ-part removed, since Xⁿ−1 is separable for ℓ prime to n and Φ_(nℓ^a) reduces to Φ_n to power φ(ℓᵃ) by the quotient formula for cyclotomic polynomials. Thus two indices would have prime-power ratio, excluded by their interval. Differentiating X^q−1 at primitive roots and dividing the product by the nonzero integral complementary resultant gives |disc Φ_q| ≤ q raised to φ(q). Hence log |disc B| ≤ e log M.

At r = exp(−1/e), expansion gives E_e(B) as the sum of −log |1−r z conjugate(w)| over ordered root pairs. The diagonal gives e log e + O(e). Off diagonal the excess of log distance over the undamped log distance is at most half of log(1+C/j²) at the jth nearest root, since its chordal distance is at least c j/e and

$$
|1-rv|^2=r|1-v|^2+(1-r)^2\quad(|v|=1).
$$

Thus E_e(B) ≥ e log e−log |disc B|−O(e). The identity s_(mk)(F) = m sₖ(B) yields E_d(F) = m E_e(B), proving the estimate.

For binary polynomials of length N, record all coefficient sums in every residue class modulo each q in the product. There are O(e) entries with at most N+1 values each. At N = ⌈C e log e⌉ for sufficiently large C, two distinct words have identical records. Their difference is ternary and divisible by each X^q−1, hence by B. Substitute Xᵐ.

This example lacks a nontorsion factor. It rules out only the inference from spacing, low traces, integrality and short multiples alone.

# 2. Random supports

For any algebraic unit α of degree d and n ≥ d, take a uniform k-element set of positions in [0,n), 1 ≤ k ≤ n/2. The probability that some assignment of signs sums to zero on those powers is at most (Ck/d) raised to k/2.

For Haar χ on the character group of ℤ[α], the phases χ(αⁱ) on any d consecutive sites are independent uniform circle variables because the powers form an integral basis. On a block of b ≤ d sites the real sum has Lᵏ norm at most C√(kb). Indeed each real part has moment generating function bounded by cosh(s) ≤ exp(s²/2) by convexity, giving tail 2 exp(−u²/(2b)) for the absolute sum, then integrate. Partition into at most 2n/d blocks. The triangle inequality bounds the Lᵏ norm of the mean real phase by C′√(k/d).

For independent uniform sites with replacement and independent fair signs, return probability is the integral of the kth power of this real mean by character orthogonality. Conditioning on distinct sites costs at most 2ᵏ, and taking the union over signs another 2ᵏ. This proves the bound after adjusting C. It is useful for k below a small constant times d, whereas k comparable to nL exceeds d in the regime d log n = o(nL).

# 3. Local clusters

For a Salem polynomial of degree d and L = log λ, group disjoint sets of kᵢ ≥ 2 ordinary roots in arcs of lengths δᵢ radians. For any n ≥ d,

$$
\sum_i k_i(k_i-1)\log^+\frac{k_i}{2en\delta_i}\le d\log d+2(d-1)L.
$$

Use the Vandermonde determinant, retaining only groups with positive logarithm. In each replace angular evaluation rows by successive divided differences. This removes a factor of modulus at most δᵢ to power kᵢ(kᵢ−1)/2. The row of order j has norm at most √d dʲ/j! by the simplex integral for divided differences. The product of j! over 1 ≤ j < k is at least (k/(2e)) to power k(k−1)/2 by j! ≥ (j/e)ʲ and convexity of x log x over the k indices 0 through k−1. The exterior row costs an extra exp((d−1)L). Apply Hadamard and the nonzero integral discriminant, then replace d inside the logarithm by n. Thus the indicated Taylor loss is at most order d log d at bounded L, negligible compared with nL in those long intervals.

The period assignment supplied the example, the covering assignment the divided-difference test, and the sparse assignment developed a support estimate simplified by the block proof. [Previous batch](exact-saturation-of-short-modular-representatives.md).
