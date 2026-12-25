# Trace −1 near one

The results below concern a single hypothetical sequence of genuine Salem numbers of trace −1 with $L=\log s\to0$. Write $d$ for the trace degree, $R=2\cosh L$, $f=(T-R)g$ for the monic integral trace polynomial, $K=\mathbb Q(R)$ and $F(z)=z^df(z+z^{-1})$. Northcott's theorem implies $d\to\infty$. The ordinary trace nodes have sum $-1-R$. The entire coefficient list of $f$ is integral. In particular the power sums $P_m$ of $F$ obey $\frac1m\sum_{a\mid m}\mu(m/a)P_a\in\mathbb Z$, as follows from the formal integral Euler product for $F$ at zero.

## Local restrictions on the same trace fields

Write $p\mathcal O_K=\prod_{\mathfrak p}\mathfrak p^{e_{\mathfrak p}}$ and let $f_{\mathfrak p}$ denote residue degree. Filtering $\mathcal O_K/p\mathcal O_K$ by local maximal ideal powers gives
$$-1=\sum_{\mathfrak p\mid p}e_{\mathfrak p}\operatorname{Tr}_{\mathbb F_{p^{f_{\mathfrak p}}}/\mathbb F_p}(\overline R_{\mathfrak p})\quad\text{in }\mathbb F_p.$$
At least one term is nonzero. Its residue degree can grow with $d$.

Let $C_m(z+z^{-1})=z^m+z^{-m}$ and $q=p^r$. The primes with $f_{\mathfrak p}\mid r$ divide $C_q(R)-R$. The ordinary factors of its norm have absolute value at most four and the exterior factor is at most $e^{qL}$. Thus $\sum_{f_{\mathfrak p}\mid r} f_{\mathfrak p}\log p\le (d-1)\log4+qL$.

A bound that includes repeated residual factors follows by writing $\bar f=\prod_h h^{m_h}$ over $\mathbb F_p$ and using a $p$-power $b$. Multiplication by $U=C_{bq}(R)-C_b(R)$ on $\mathbb Z[R]$ reduces to multiplication by $(X^q-X)^b$. The kernel has dimension $\sum_{\deg h\mid r}\deg h\min(b,m_h)$, so its dimension times $\log p$ is bounded above by $\log|N_{K/\mathbb Q}U|$ by Smith normal form. In the Salem field
$$U=s^{-bq}(s^{b(q-1)}-1)(s^{b(q+1)}-1).$$
If $bqL=o(d)$, the powered numbers have height tending to zero. Positive powers preserve Salem degree. By Bilu's theorem and truncation of $\log|z-1|$ from below, each nonzero powered norm has logarithm $o(d)$. The exterior term contributes at most $b(q+1)L=o(d)$ and the circle mean of the truncated logarithm tends to zero as the cutoff is removed. Integrality supplies the lower bound zero for the logarithm of each absolute norm. Hence $\log|N_{K/\mathbb Q}U|=o(d)$.

At fixed $p,r$, take $d\le b<pd$. Then $\sum_{\deg h\mid r}m_h\deg h=o(d)$. In particular for every fixed $p,H$, the sum of $e_{\mathfrak p}f_{\mathfrak p}$ over residue degrees at most $H$ is $o(d)$. Indeed the characteristic polynomial on each local summand of $\mathcal O_K/p\mathcal O_K$ is the corresponding residual minimal polynomial of $R$ raised to the dimension divided by its degree, by the same filtration. The characteristic polynomial is $\bar f$. Take $r=\operatorname{lcm}(1,\ldots,H)$. This argument includes primes dividing the trace-order index. It gives dispersion and does not force a special prime with exceptional concentration.

## Discriminants and endpoint norms

Write $I=[\mathcal O_K:\mathbb Z[R]]$ and $D_K=|\operatorname{disc}K|$. Then
$$\operatorname{disc}f=D_KI^2=\operatorname{disc}(g)g(R)^2.$$
Since $f(2)$ is a nonzero integer, $g(R)\ge g(2)\ge 1/(R-2)$. Truncating $\log(R-2\cos\theta)$ below, applying equidistribution and removing the truncation gives $\log g(R)=o(d)$. The limiting circle mean is zero. Likewise $|f(2)f(-2)|=\exp(o(d))$. The relative quadratic discriminant divides the relative order discriminant $(R^2-4)$, whose absolute norm is $|f(2)f(-2)|$.

The identity $|\operatorname{disc}F|=(\operatorname{disc}f)^2 |f(2)f(-2)|$, Hadamard's bound on the Salem Vandermonde, and Minkowski give
$$e^{2-o(1)}\le D_K^{1/d}\le(\operatorname{disc}f)^{1/d}\le(2+o(1))d.$$
The sharper ceiling $(32/(\pi^2e)+o(1))d$ additionally requires $L\log\log d\to0$. The exterior factor contributes only $o(d)$ to the logarithm of the polynomial discriminant regardless of this additional assumption. The lower bound from local ramification is $v_p(D_K)\ge\sum_{\mathfrak p}(e_{\mathfrak p}-1)f_{\mathfrak p}$. The local constraints permit high-degree unramified components carrying the residual trace, and give no lower bound on total ramification or index that exceeds either ceiling.

## Obstruction to the fractional-moment mechanism

The proposed estimate was
$$\int_{\mathbb T}(|F|^{\sqrt L}+|F|^{-\sqrt L})=o(\log(1/L))$$
with normalized circle measure. Since $e^x+e^{-x}\ge x^2$, it would imply $\|\log|F|\|_2=o(\sqrt{\log(1/L)/L})$. The lift $(1-z^{2d-1})/(1-z)$ of the full odd grid has logarithmic norm $O(1)$. Parseval applied to the signed reciprocal root measure shows that the associated angular discrepancy is bounded by a constant times $1+\|\log|F|\|_2$. Folding the exterior pair contributes the sequence $2e^{-kL}/k$, of bounded $\ell^2$ norm. The proposed estimate would therefore contradict the existing whole-orbit lower bound.

Trace, angular regularity and the scalar discriminant bounds alone cannot give this estimate. Put $n=d-1$, $L=1/\log d$, $R=2\cosh L$ and
$$x_i=2\cos((2i-1)\pi/(2n)),\qquad y_i=x_i+(4-x_i^2)(ax_i/\sqrt n+b/n),$$
with $a=-1/2$ and $b=(-1-R)/2$. For $f_*=(T-R)\prod_i(T-y_i)$ the trace is exactly $-1$ by $\sum x_i=\sum x_i^3=0$ and $\sum x_i^2=2n$. The change of variable fixes the endpoints. Its derivative is $1+O(n^{-1/2})$, with angular derivative also $1+O(n^{-1/2})$ because the displacement contains $4-x^2$. Thus all ordinary roots are simple, angular gaps are $O(1/n)$ and normalized angular discrepancy is $O(n^{-1/2})$.

The difference quotient is $1+aA_{ij}/\sqrt n-b(x_i+x_j)/n$, where $A_{ij}=4-x_i^2-x_ix_j-x_j^2$. The Chebyshev moments through order four give $\sum_{i\ne j}A_{ij}=2n$ and $\sum_{i\ne j}A_{ij}^2=8n^2+O(n)$. Expanding the logarithm and using the original Chebyshev discriminant $2^{n-1}n^n$ gives
$$\log\operatorname{disc}(f_*)=n\log n+(\log2-4a^2)n+o(n).$$
For the exterior contribution, each $(R-y_i)/(R-x_i)$ differs from one by $O(n^{-1/2})$ since $4-x_i^2\le4(R-x_i)$. The original product at $R$ is $2\cosh(nL)$, so the contribution is $o(n)$. The normalized discriminant tends to $2/e$, below $32/(\pi^2e)$, and the extra hypothesis $L\log\log d\to0$ holds.

For $x=2\cos\theta$ and its image $y=y(x)$, summing the same logarithmic quotient against all nodes yields
$$\prod_i|y-y_i|=|2\cos(n\theta)|\exp(a\sqrt n(2-x^2)+O(1)).$$
This uses $\sum_i (4-x^2-xx_i-x_i^2)=n(2-x^2)$. Fix interior arcs with $x^2>3$ and with $x^2<1$. Restrict to $|\cos(n\theta)|\ge1/2$, retaining positive measure on both arcs uniformly. The exterior factor is bounded away from zero and infinity there, and the angular change of variables has bounded Jacobian in both directions. Hence for $F_*(z)=z^df_*(z+z^{-1})$ both fractional moments are at least $\exp(c\sqrt{n/\log n})$ for some absolute $c>0$.

This real-polynomial model tests only the scalar implication. Full coefficient integrality and trace-field splitting and ramification are absent. The unsettled step is using that full arithmetic to constrain logarithmic fluctuations. The restricted whole-orbit gap has no extension to the unrestricted trace −1 family here.
