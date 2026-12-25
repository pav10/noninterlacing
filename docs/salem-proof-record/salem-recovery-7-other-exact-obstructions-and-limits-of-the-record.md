# Salem recovery 7 · Other exact obstructions and limits of the record

**Scope.** These are the remaining deductions recoverable from the interrupted run. The [original ledger](smallest-salem-number-proof-ledger.md) and [repository notes](https://github.com/pav10/noninterlacing/tree/d32273890193d17f8e8674f2a088ff06688def1e/notes) contain earlier work. Results cited from those sources were background. No new numerical verification was performed.

# Completed short arguments

## 1. Capacity of the proposed paired cut

Let P be a monic polynomial of degree m ≥ 1 and use the square root tending to one at infinity for √(1−4/P). The compact set E = P⁻¹([0,4]) is an admissible cut and has logarithmic capacity one. In particular P = zᵏF with F Salem and k large does not give a strict saving by using this cut.

**Proof.** The function √(1−4/w) has a single-valued branch on the complement of the segment with the specified normalization. Composition gives the asserted branch. The segment [0,4] has capacity one, as is also seen from the exterior map w ↦ (w−2+√((w−2)²−4))/2 with leading coefficient one. Its Green function composed with P and divided by m vanishes continuously on the preimage, is harmonic off it and behaves as log|z| + o(1) at infinity. There is no bounded component of the complement on which this positive harmonic function could have zero boundary values, by the maximum principle. Hence this is the Green function of E and its constant at infinity gives capacity one.

For the recorded close pair, let ρ = 1/λ as before. At z = λ, P vanishes. At z = λ + c λ⁻ᵏ the value tends to c F′(λ) by Taylor expansion and kλ⁻ᵏ tending to zero. Since F′(λ) > 0, choosing c > 4/F′(λ) brackets a solution of P = 4 at distance O_F(λ⁻ᵏ). Closeness alone did not lower this cut’s capacity. The argument does not assert minimality among every possible cut.

## 2. The factor two fails an integrality test

Let R be an integral formal power series with zero constant coefficient and some odd coefficient. Then √(1−2R) with constant one is not integral, whereas √(1−4R) is integral.

**Proof.** An integral candidate U for the first series would have U² = 1 modulo two. In the formal series domain over the field of two elements this implies U = 1 modulo two. Writing U = 1+2V gives U² = 1 modulo four, contradicting the odd coefficient. For the other series write U = 1−2V. The equation V = R + V² determines integral coefficients successively with V(0) = 0. This test applies at infinity in the variable 1/z when the corresponding expansion of Q/P meets the hypotheses.

## 3. The finite-difference obstruction to cheaper derivative weights

Let w₀,…,w_N be integers, p prime and 1 ≤ r ≤ N. Assume the Newton differences Δʲw₀ are divisible by pʳ for every r ≤ j ≤ N. This is the high-order part of the sufficient modular prescription tested in the run. If 2ʳ max|wᵢ| < pʳ, the values come from a polynomial of degree below r.

**Proof.** Newton expansion gives

$$
\Delta^r w_i=\sum_{l=0}^{i}\binom il\Delta^{r+l} w_0,\qquad 0\le i\le N-r.
$$

Every such difference is divisible by pʳ. The alternating binomial expression bounds its magnitude by 2ʳ max|wᵢ|, so it vanishes. The Newton expansion of wᵢ therefore stops before r.

For clarity, the full sufficient prescription at target pʳ was p raised to min(j,r) dividing Δʲw₀ for every j. If Q = Σ qᵢXⁱ is integral and divisible by Fʳ, weighting by binom(i,j) gives at λᵖ the Hasse derivative times (λᵖ)ʲ. For j < r the derivative contributes pʳ⁻ʲ by [Batch 6](salem-recovery-6-short-multiples-over-the-reals-and-the-integers.md). The Newton coefficient supplies the rest. The proof concerns this prescription only. No necessity for every conceivable weight system was established.

## 4. Reduction of amplitudes and the Hankel ambiguity

Let α range over the conjugates of a Salem unit λ of degree n. For a real sequence

$$
x_m=\sum_{\alpha}\sum_{l=0}^{r-1} c_{\alpha,l}\binom ml\alpha^m,\qquad m\ge0,
$$

assume conjugate coefficients match under complex conjugation. One may subtract exact integral sequences so every ordinary amplitude has modulus at most n, with bound n exp(nL) at the real places, L = log λ.

**Proof.** For each l interpolate the amplitudes by a polynomial of degree below n on the distinct conjugates. Uniqueness and conjugate symmetry make its coefficients real. Round them to integers to obtain Pₗ. Subtract the integral sequence binom(m,l) times the field trace of Pₗ(λ)λᵐ. Each remaining amplitude is bounded by the sum of the first n powers of the modulus of the corresponding root. These subtractions preserve the recurrence annihilated by F(E)ʳ, since applying E−α to a polynomial times αᵐ lowers its polynomial degree.

Here is the recorded obstruction to identifying a recurrence by small rank and modular annihilation alone. For any algebraic integer a in ℚ(λ), put

$$
u_m=p^{-r}\operatorname{Tr}_{\mathbb Q(\lambda)/\mathbb Q}(a\lambda^{pm}).
$$

Its Hankel rank is at most n by its exponential expansion. Also F(E)ʳu is integral term by term because F(λᵖ) is divisible by p in ℤ[λ]. For a = 1 the distinct conjugate powers all occur, so the minimal recurrence is Fₚ by Vandermonde independence. This differs from F by the exterior root. Thus even these exact arithmetic and rank tests do not identify the original spectrum. No stronger claim about simultaneous smallness on arbitrary windows is required for this example.

# Secondary calculations retained with qualifications

## 5. The intermediate size estimate for a changed normal

This calculation in the run used the algebraic-unit gcd estimate from the Subspace Theorem. Its precise external input is that in a fixed number field, for multiplicatively independent units x,y, the log of the absolute norm of the ideal gcd of 1−xᴰ and 1−yᴰ is o(D). This is the S-unit gcd theorem of Corvaja and Zannier. The following deduction is conditional on that quoted input. [Batch 5](salem-recovery-5-opposite-valuation-parities-obstruct-rational-mirrors.md) needs no such estimate.

Use the fixed-N family of [Batch 4](salem-recovery-4-twisted-reflections-signs-and-projection-denominators.md) with positive limiting ordinary weights, and an invariant rational Lorentzian subspace W containing F. Suppose the projection w of g(T)v, g a nonzero integral polynomial of degree k, has a transverse crossing and integral normalized moments. Then with h_g the log coefficient length,

$$
k+n h_g/L\ \ge\ (1/2-1/n)D-o(D).
$$

**Proof.** Put γ = g(λ)g(ρ), nonzero by crossing, and G the absolute norm of γ from the Salem field. Let 2/B(w,w) = a/b in lowest positive terms. On the split plane γ is positive and on ordinary pairs its conjugates are squared moduli. All original F-weights are bounded below by a positive constant for fixed N. Arithmetic-geometric mean applied to their contributions gives B(w,w) ≥ c G¹ᐟⁿ. Applying the numerator evaluation of Batch 4 to the normalized moments now inserts the factor (a/b)γ at λ. Thus b divides γ(1−λᴰ) in the integer ring, and A₊(λ) divides aγ by the coprimality there. Hence a G¹ᐟⁿ ≥ c′λᴰᐟⁿ and b ≥ c″λᴰᐟⁿ.

In the splitting field put Pᵢ = 1−αᵢᴰ and γᵢ = g(αᵢ)g(αᵢ⁻¹) over all n roots. At any prime ideal discard the reciprocal pair maximizing the valuation of Pᵢ. For each of the other n−2 indices the valuation of γᵢ is at least that of b minus that of Pᵢ. Each subtracted valuation is the minimum for a pair of unrelated roots, using one maximizing index as partner. After summing over primes with log norm weights the total loss is o(D) by the quoted estimate and independence of unrelated roots from Batch 4. The product of γᵢ is the rational norm up to sign. Dividing by the splitting field degree gives log G ≥ (n−2) log b − o(D). Finally log G ≤ 2kL + 2n h_g by the two real embeddings and the unit circle bound. This proves the calculation for the specified projections.

# Incomplete arguments and missing derivations

**No unrestricted lower bound.** There is no recovered proof excluding all Salem numbers in the powered interval, no counterexample, and no little-omega improvement over Dobrowolski. The real and integral norms in Batch 6 apply to different classes of multiples. The proposed lower bound for the ratio to an unrestricted constant coefficient is false, as shown there.

**Sketches only.** The record mentions making the real exponent arbitrarily small at larger windows by changing the initial dyadic scale and approximating a real Blaschke factor. It does not preserve a complete uniform statement and proof. The claimed rank reduction from exponentially accurate Hankel approximations was not retained as a fully quantified theorem. Only the exact amplitude and recurrence facts in §4 are recorded as proved. The proposed degree estimates for efficient signed padding and any deduction from the number of negative directions beyond the mixed signs in Batch 4 were not established here.

**Earlier work with missing details.** A surviving summary mentions a prior mod-three mass-two reduction with a parameter bounded by two and failure of universal forcing on Lehmer’s example. Its definitions and derivation were not in the surviving proof notes for this run. It is separate from the fixed-F splitting theorem. A reference to a further saved sign-construction checkpoint did not yield that checkpoint. The sign proof itself survived in the earlier handoff and is written out in Batch 3.

**Sources and scope.** The ledger’s determinant barriers, the previous short-ternary bounds, Chen’s computer-assisted classification and the exponent-two circulant census were cited inputs or comparisons. The run did not independently reproduce their computations. The completed proofs here concern this run’s deductions. They carry no claim of publication priority or formal verification.
