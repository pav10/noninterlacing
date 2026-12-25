# Salem campaign · Batch 1d · An integer obstruction to low-rank approximation

**Proved auxiliary obstruction.** This is an independent test of approximating cyclic shifts of a character by vectors in a common low-dimensional space. It uses exact integrality of a convolution and injectivity at prime period. It covers some larger ranks than the Fourier test when the errors are uniformly tiny, with a weaker energy threshold. It supplies no all-degree exclusion.

# Theorem D

Let F be a Salem minimal polynomial of degree d, λ its exterior root, L = log λ tending to zero, T = log(1/L). Take N prime with d log(6N) ≤ NL². Let S be forward cyclic shift and v ∈ [−1,1]ᴺ a real lift of a nonconstant periodic character, so F(S)v is integral. Form the real matrix C with entries Cᵢⱼ = vᵢ₊ⱼ indexed modulo N. Let U be a real matrix of rank r, where

$$
r=o\left(\frac{NLT}{\log N}\right).
$$

For all sufficiently late inputs it is impossible for every row b of C−U to satisfy both

$$
\|b\|_\infty\le\frac{1}{16T},\qquad \|b\|_2^2\le\frac{1}{4096LT}.
$$

In particular, this applies to v = P+R when the translates of P span a space of dimension r. Use U with entries Pᵢ₊ⱼ. No rank or sparsity is imposed on the errors.

## Lemma D1. Entropy of a random exact return

Put p = 16L. Let Xⱼ and X′ⱼ be mutually independent Poisson variables of mean p/2. Define Qⱼ = Xⱼ−X′ⱼ and Q(X) = Σ Qⱼ Xʲ, using X as the polynomial indeterminate. Set

$$
A=\{Q(\lambda)=0\},\qquad A'=A\cap\{\textstyle\sum_j|Q_j|\le N,\ |\{j:Q_j\ne0\}|\ge Np/4\}.
$$

Eventually ℙ(A′) ≥ ℙ(A)/2 and the entropy of Q under conditioning on A′ is at least 3NLT in natural units.

By Markov's inequality, Σ Xⱼ ≤ Np with probability at least 1/2. On this event Σ Xⱼ λʲ takes at most (6N)ᵈ exp(NL) values. To see it, the embeddings are bounded by N, except for N exp(NL) at λ, since p < 1 eventually. Divide the real coordinates and the real and imaginary parts of one coordinate per complex pair into intervals of width 1/2. Two distinct readings in a common box would give a nonzero algebraic integer of absolute norm less than one. Cauchy–Schwarz on the probabilities of readings restricted to the event yields

$$
\mathbb P(A)\ge\tfrac14(6N)^{-d}e^{-NL}\ge\exp(-(1+o(1))NL).
$$

The failure probability of Σ |Qⱼ| ≤ N is at most exp(−N + Np(e−1)), by the exponential moment of the sum of all the Poisson variables. Independently across indices, Qⱼ is nonzero with probability at least p exp(−p) ≥ 0.9p, by the event of exactly one Poisson arrival in its pair. The negative exponential moment of the count bounds the probability that it is below Np/4 by

$$
\exp(Np/4-0.9Np(1-e^{-1}))\le\exp(-0.3Np).
$$

Both errors are o(ℙ(A)), since NL tends to infinity and p = 16L. Any prescribed nonzero value of Qⱼ has probability at most p by the probability of at least one arrival. Each word in A′ thus has unconditional probability at most p to the power Np/4. The conditional entropy is at least minus the logarithm of the largest conditional atom, hence at least

$$
(Np/4)\log(1/p)+\log\mathbb P(A')\ge3NLT
$$

eventually, proving the lemma.

## Lemma D2. Exact embedding into the integers

Given A, the word Z = CQ = Q(S)v is integral, and Q ↦ Z is injective on the set A.

Indeed Q is divisible by F in ℤ[X] by monic division, so integrality follows from F(S)v integral. Also v is rational since F(S) is an invertible integral matrix, and its coefficient polynomial is nonconstant as a vector of coefficients. Its value at a primitive N-th root is nonzero by the degree and irreducibility of the prime cyclotomic polynomial. If two outputs agree, take the Fourier transform at that frequency. Their polynomial difference must vanish at a primitive root, so it is a scalar multiple of 1+X+⋯+Xᴺ⁻¹. It also vanishes at λ by A, and the geometric sum there is positive. Thus the difference is zero. In particular H(Z | A′) ≥ 3NLT, where the notation means entropy under the conditional law.

## Lemma D3. A conditional exponential moment

For every real row b and scalar s,

$$
\mathbb E[\exp(s b\cdot Q)\mid A']\le 2\exp\left(p\sum_j(\cosh(sb_j)-1)\right).
$$

Represent λʲ in the integral basis of the order ℤ[λ] given by the first d powers. Integrating a character with coordinate phases θⱼ on these elements over the dual torus is Fourier inversion for A. For the tilted expectation multiplied by the indicator of A the integrand is the product over j of exp(p(cos(θⱼ−is bⱼ)−1)). Its modulus is bounded by the untilted positive integrand times the exponential on the right, since

$$
\cos\theta\,\cosh u-1\le\cos\theta-1+\cosh u-1.
$$

Integration gives the stated estimate for A without the factor two. Use A′ contained in A and Lemma D1 to pass to A′.

## Proof of Theorem D

Assume all rows meet the two bounds. The entries of U have modulus at most two, and on A′ the vector UQ belongs to its r-dimensional image with norm at most 2N^{3/2}. A Euclidean 1/8-net in this ball of size at most (1+32N^{3/2})ʳ exists by taking a maximal separated set and comparing disjoint radius-1/16 balls with the enlarged ball. Choose a deterministic nearest net point W.

Encode Z by W and the integer errors Eᵢ = Zᵢ−round(Wᵢ), fixing any tie convention. Since the net displacement in each coordinate is at most 1/8, for the i-th row b of C−U,

$$
|E_i|\ge k\ge1\quad\Longrightarrow\quad |b\cdot Q|\ge k-5/8\ge3k/8.
$$

Use s = 16T, so |sbⱼ| ≤ 1 and cosh(sbⱼ)−1 ≤ s²bⱼ². Then p s²‖b‖₂² ≤ T. Lemma D3 and the two exponential tails imply

$$
\mathbb P(|E_i|\ge k\mid A')\le4\exp(T-6Tk).
$$

The conditional first absolute moment is O(L⁵) by summing the geometric series. Comparing the conditional law with the probability proportional to exp(−2T|m|) on the integers, nonnegative relative entropy gives

$$
H(E_i\mid A')\le 2T\,\mathbb E[|E_i|\mid A']+\log\frac{1+L^2}{1-L^2}=o(L).
$$

Consequently by subadditivity of entropy,

$$
3NLT\le H(Z\mid A')\le r\log(1+32N^{3/2})+o(NL)=o(NLT),
$$

a contradiction. This finishes the proof.

**Scope and attribution.** The distributed-correction check provided the exact return, injection and encoding argument. The matrix formulation follows by using the common image of U in the net step. The [Gaussian Fourier argument](batch-1a-periodic-salem-characters-after-removing-fourier-modes.md) instead allows reduction modulo one after subtracting the approximant and gives the full logarithmic action scale under its stated cost bound.
