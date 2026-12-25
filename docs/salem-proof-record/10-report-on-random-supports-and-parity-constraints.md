# Salem campaign · 10 · Report on random supports and parity constraints

**Completed report · 22 December 2026. Neither Lehmer minimality among Salem numbers nor an unrestricted improvement over Dobrowolski is proved.** The test was whether many exact signings of the same random support force an arithmetic constraint costly enough to rule out log Mahler measure L on the scale g(d) = (log log d/log d)³. The most precise conclusions concern the signings themselves.

# What would suffice

Let n = d², K = c n g(d), and sample each exponent independently with probability K/n. A [previous reduction](random-supports-and-all-vanishing-subcollections.md) shows that exponential scarcity in K of signable supports with size between K/2 and 2K for every fixed c > 0 would imply the unrestricted improvement. Here a signable support admits at least one exact cancellation with a choice of signs. The tests below quantify the structure which scarcity would have to exclude.

# Findings

**[10a. The sharp signing transition for Salem numbers](10a-the-signing-threshold-for-salem-powers.md)**

Write m = nL with d log(6n) = o(m). Sample each exponent with probability cL, c > 1 fixed. For S of size within a slowly shrinking relative window about cm, the unconditional probability of the window and signability is

$$
\exp\{-(1-c\log 2)_+m+o(m)\}.
$$

Under fair signs conditioned on exact cancellation, the number A of possible returning signings on the same support satisfies log A/m → (c log 2−1)₊ in probability with exponential tails at fixed tolerances. A also counts all returning subcollections of any one returning word on the support. The direct proof uses spaced samples from short blocks, then character orthogonality. It is independent of the external pressure theorem. This is an exponential rate, not a claim of probability tending to one.

**[10b. Sharp even Walsh moment rates](10b-exact-walsh-moment-rates-of-the-signing-set.md)**

Let μ be uniform on the returning signings under the conditioned support law, and Mᵣ the sum of the rth powers of the absolute Boolean Fourier coefficients of μ. For c ≥ 1/log 2 and fixed even r ≥ 6, in probability,

$$
\frac{\log M_r}{m}\to\max\{0,r/2-(r/2-1)c\log2\}.
\qquad
\frac{\log M_4}{m}\to\max\{0,2-c\log2,1-c\log(4/3)\}.
$$

The extra fourth-order contribution comes from pairs of equal ordinary differences. For c > 1/log 2, no subfamily retaining an exp(−o(m)) fraction of the signings can satisfy a number of independent parity constraints proportional to the support size. This follows by taking a sufficiently large fixed even r. A mod-two test alone gives at most d independent constraints, which is too few.

**[10c. Largest fibers for weighted vector alphabets](10c-largest-fibers-for-adaptive-vector-alphabets.md)**

For a uniform k-set with k/m → c > 0 let P be the largest point probability of a sum of independent vector digits times the selected powers. The digit law at every site may be chosen after seeing the support from a fixed finite family. If ρⱼ is the largest mass assigned by any allowed law to an affine j-plane, then −log P/m converges to the minimum of j−c log ρⱼ. A variational formula gives every fixed positive moment. This generalizes the cited scalar argument using its independent-probe inputs.

**[10d. All-unit transfer and source comparison](10d-all-unit-transfer-of-the-signing-and-walsh-rates.md)**

The rates in 10a and 10b extend to arbitrary nontorsion algebraic units with L → 0 under the cited pressure and conditional entropy estimates. [Kolpakov’s balanced-signing theorem](https://github.com/sashakolpakov/lehmer/blob/49c9d4ebe0ca9f0aeaa6261c98c4173b24ff0f21/notes/2026-12-20/counting-signable-sets-between-the-first-two-moment-thresholds.md) already gives this transition for fixed even sizes with a balance condition. The related results are identified in the proofs. No independent certification of the external manuscripts is asserted.

**[10e. Joint lifts and large power dilations](10e-the-cost-of-a-joint-lift-on-nearly-the-same-support.md)**

For Salem λ and any fixed κ in (0,1), passing from λ to λᵖ with p ≥ L to power −κ makes a return with polynomially bounded nonzero digits on a uniform k-set of order m, even with a small fixed fraction of added sites, cost exp(−Ω(k log(1/L))) in probability. The proof also gives the exact covolume of the natural simultaneous lifting lattice.

# Decision

The support method reveals a strong restriction on any near-Dobrowolski sequence. To get the desired contradiction from parity, one would need many more independent constraints than reduction in the power basis supplies. Lifting on the same short support has the opposite probability behavior to that required. No proof forces either missing condition. The results are analytical derivations without numerical testing or external peer review.
