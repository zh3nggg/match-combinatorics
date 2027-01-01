# Signed counts and starting lists for prescribed pairs in odd cyclic groups

By [zh3nggg](https://github.com/zh3nggg), assisted by GPT (OpenAI). A separate AI reviewer checked the written argument. It has had no external human peer review. The full paper has no Lean certificate.

## Abstract

For $n=2r+1$, consider labelled pairs $(x_i,x_i+d_i)$ with all endpoints distinct in $\mathbb Z/n\mathbb Z$. At odd prime-power order we prove a sharp congruence for the signed count with one fixed uncovered vertex, after division by $r!$. It gives exact valuations for unit differences and for certain lists containing nonunits. With one uncovered vertex, allowing two forbidden starts per label follows by translation from ordinary existence, which is covered by Graham's preprint. With three or five uncovered vertices, the same argument can fail for every translate of a given packing. In these two cases we characterize, at every odd order and for at most two cyclic distances, when every family of starting lists of size $2k-1$ admits a packing of the $k$ pairs. The proofs use a common Vandermonde coefficient. We estimate the normalized permanent by a cycle expansion in the first problem and use two Galois conjugates and real-rootedness in the second. A further identity detects prescribed pairs at restricted positions even when the total signed count vanishes.

## 1. Statements and context

Write $G=\mathbb Z/n\mathbb Z$, where $n=2r+1\ge3$, and fix $1\le k\le r$. A **packing** of $d_1,\dots,d_k\in G\setminus\{0\}$ is a sequence of ordered pairs $(x_i,x_i+d_i)$ with all entries distinct. The labels are distinct even when the differences coincide. Write $\mathcal L(d_1,\dots,d_k)$ for the assertion that **every** family $L_1,\dots,L_k\subseteq G$ with $|L_i|\ge2k-1$ admits a packing with $x_i\in L_i$ for all $i$.

Replacing $d_i$ by $-d_i$ and $L_i$ by $L_i+d_i$ reverses the $i$th pair. Multiplication by a common unit transports a packing and its lists bijectively. Thus $\mathcal L$ is invariant under either operation. The cyclic distance $|d|_n$ is the unique member of $\{1,\dots,r\}$ congruent to $d$ or $-d$. We put $|0|_n=0$.

We consider two questions. How much cancellation occurs when matchings with one fixed uncovered vertex are counted with signs? When several vertices are uncovered, which multisets of distances admit packings against independent restrictions on the starting points?

**Translation observation.** For $k=r$, $\mathcal L$ is equivalent to ordinary existence. Indeed, take one packing with starts $x_i$. For label $i$, exactly $n-|L_i|$ common translations $y$ fail $x_i+y\in L_i$. The total number of excluded translations is at most $2r=n-1$. The converse follows by taking all lists equal to $G$. Any desired uncovered vertex can also be obtained by translation in the unrestricted problem. Thus the general criterion in [Graham's preprint](https://hexagonmath.org/2612.11379v1) immediately gives the full $k=r$ list criterion.

For $s=r-k\ge1$ and $k\ge2$ every orbit of a fixed packing can instead be blocked. Since $k(2s+2)\ge n$, partition $G$ into sets $T_i$ of size at most $2s+2$ and take $L_i=G\setminus(x_i+T_i)$. Each list has size at least $2k-1$ and every translate violates a list. A packing outside this orbit may still succeed.

For $k=r$, denote by $S(d_1,\dots,d_r)$ the signed count with the single uncovered vertex fixed at $0$ and all starts otherwise unrestricted. Each packing contributes the sign of

$$
(x_1,x_1+d_1,\dots,x_r,x_r+d_r)
$$

as a permutation of $1,\dots,2r$. Reordering whole pairs preserves this sign. In statements involving products of integers, take $1\le d_i<n$.

**Theorem 1 (signed count at prime-power order).** Suppose $n=p^a$ for an odd prime $p$, $a\ge1$, and $k=r$. Put $h=\#\{i:d_i\ne1\}$ and $W=\sum_i(d_i-1)$. If $h=0$ then $S=r!$. Otherwise put

$$
\delta=\lfloor\log_p\min\{2h-1,W\}\rfloor,\qquad \lambda=a-\delta .
$$

In the local ring $\mathbb Z_{(p)}$,

$$
\frac{S(d_1,\ldots,d_r)}{r!}
\equiv \prod_{i=1}^{r}d_i \pmod{p^\lambda}.
\tag{1}
$$

In particular, if $\sum_i v_p(d_i)<\lambda$, then

$$
v_p(S)=v_p(r!)+\sum_i v_p(d_i).
$$

The case $h=0$ is immediate. Otherwise $\lambda\ge1$, so all unit differences qualify. For each $0\le j<a$ the example with $p^j$ copies of $2$ and all other differences $1$ has error of valuation exactly $a-j$ in (1).

For example, take $n=81$ and differences consisting of thirty-six copies of $1$ together with $3,5,6,7$. Here $\lambda=3$ and the sum of the valuations is $2$. Since $v_3(40!)=18$, the signed count has valuation exactly $20$. A common unit multiplier merely permutes the nonzero vertices and changes all signs by the same factor. One may therefore normalize a frequently occurring unit distance to $1$ and reverse individual pairs before applying the valuation conclusion.

**Theorem 2 (independent lists for two distances).** Let $n$ be any odd order, $s\in\{1,2\}$ and $k=r-s\ge1$. Suppose the $d_i$ have at most two distinct cyclic distances. Then $\mathcal L(d_1,\dots,d_k)$ holds if and only if

$$
N_e:=\#\{i:e\mid d_i\}\le\frac{n-e}{2}-s
\qquad\text{for every }e\mid n,\quad e<n .
\tag{2}
$$

The omissions of four starts per label when $s=1$, or six when $s=2$, may be chosen independently. For instance, at $n=45$ and $s=2$, two differences of length $3$ and eighteen of length $5$ work for every such family. Replacing a single $3$ by a $5$ violates the bound for $e=5$.

The uniform list size $2k-1$ is sharp. If all $d_i=1$ and all lists consist of the same $2k-2$ consecutive starts, their endpoints occupy at most $2k-1$ vertices. For $k=1$ the smaller list is empty.

### Previous work

[Preissmann and Mischler](https://doi.org/10.1080/00029890.2009.11920936) proved the prime-order seating theorem. [Karasev and Petrov, Theorem 2](https://arxiv.org/pdf/1005.1177#page=2) already give $\mathcal L$ for every $k\le r$ at prime order. Apply their packing theorem in $\mathbb F_p$ to the sets $\{0,d_i\}$ with parameter $2$ and translation lists $L_i$. In [Section 6, Conjecture 1 and equation (3)](https://arxiv.org/pdf/1005.1177#page=8) they discuss the unit-difference problem for odd cyclic groups and derive the coefficient used below. The unit case is also attributed to Bacher by [Kohen and Sadofschi](https://arxiv.org/pdf/1006.2571#page=1).

For unrestricted starts with one prescribed uncovered vertex, [Pasotti and Pellegrini, Propositions 1 and 14](https://arxiv.org/pdf/1404.3890#page=7) proved the necessity of the divisor bounds $N_e\le(n-e)/2$ and their sufficiency for two distances. [Kovács, Conjecture 1.4](https://arxiv.org/pdf/2310.17433v2#page=2) records the difference formulation. [Graham's preprint of 29 December 2026](https://hexagonmath.org/2612.11379v1) reports a proof of the full unrestricted criterion, accompanied by [Lean sources](https://github.com/6/clank-lab/tree/3a78042c0289c4c0a2c306cae68a763cf98a7f0e/results/pasotti-pellegrini). By the translation observation this covers arbitrary independent lists of size $n-2$ with one uncovered vertex, including all unit and nonunit cases satisfying the ordinary divisor bounds. Our proofs of the signed congruence and the list criteria with more uncovered vertices are independent of that result.

There is also a direct algebraic precedent. [Sun, Theorem 1.6](https://arxiv.org/pdf/2108.07723v7#page=5) studies the normalized sine permanent with differences $1,\dots,r$. The [trureturing library's sine columns](https://github.com/the-omega-institute/trureturing/blob/a80e893e7d2127d2ec86ac724d290dfcbf6758ce/D5/S3/Combinatorics/Permanental/SunTrigonometric/OddCyclicTrigColumns.lean#L57-L76) give the inversion-invariant Laurent polynomials used below, with the same evaluations at $1$. Its [work on Sun's Conjecture 4.6(i)](https://www.trureturing.org/research/sun-2108-conjecture-4-6-i/) treats the special sequence $1,\dots,r$. The more general [theorem `permanent_evaluate_positive`](https://github.com/the-omega-institute/trureturing/blob/a80e893e7d2127d2ec86ac724d290dfcbf6758ce/D5/S3/Combinatorics/Permanental/SunTrigonometric/OddCyclicPermanent.lean#L138-L168) gives a congruence for general inversion-invariant integral columns. Applied to the columns in Section 3, it implies

$$
S\equiv r!\prod_i d_i\pmod n .
\tag{3}
$$

We use its half-character sum and the same signed cycle expansion. We keep track of the denominators after division by $r!$. For example, at $n=27$, (1) always gives a congruence on $S$ modulo $3^6$, whereas (3) gives modulus $3^3$. For primes and for $n=9$ the basic exponent $v_p(r!)+1$ agrees with $a$.

Related uses of character sums and partition inversion occur in [Thomas's work on circulants](https://arxiv.org/abs/math/0301048) and [Wang and Zhang, Theorem 2.1](https://arxiv.org/pdf/2605.05117#page=4). A signed Pfaffian count with a valuation argument also appears in [Zabokritskiy, Section 2](https://arxiv.org/pdf/2611.32557#page=2), for prescribed differences in elementary abelian $2$-groups.

## 2. One coefficient for all list sizes

Fix $\zeta=\exp(2\pi i/n)$ and put

$$
U_b(X)=\sum_{m=0}^{b-1} X^{b-1-2m},\qquad
P_s(d_1,\dots,d_k)=
\operatorname{per}\left[U_{d_i}(\zeta^j)\right]_
 {1\le i\le k,\ s+1\le j\le r},
\quad s=r-k .
$$

The permanent is the sum over bijections from the labels to the indicated frequencies of the products of the chosen entries. For $X\in\mathbb C^\times$ with $X\ne\pm1$ we have $U_b(X)=(X^b-X^{-b})/(X-X^{-1})$.

**Lemma 3.** If $P_s\ne0$, then $\mathcal L(d_1,\dots,d_k)$ holds.

*Proof.* Set $w_i=\zeta^{d_i}$, $Z=(X_1,w_1X_1,\ldots,X_k,w_kX_k)$, and

$$
F(X_1,\dots,X_k)=
\frac{\prod_{u<v}(Z_v-Z_u)}{\prod_{i=1}^k(w_i-1)X_i}.
$$

The denominator removes precisely the within-pair differences. The resulting homogeneous polynomial has degree $2k(k-1)$. In the Vandermonde determinant, the coefficient of $\prod_i X_i^{2k-1}$ before division uses complementary pairs of exponents $(m,2k-1-m)$, $0\le m<k$. Exchanging whole exponent pairs preserves the sign. Interchanging the exponents within a pair reverses it. Up to a common sign the factor for label $i$ is

$$
w_i^m-w_i^{2k-1-m}
=w_i^{-s-1}(w_i^{m+s+1}-w_i^{-m-s-1}),
$$

since $2k-1=n-2s-2$. Thus the coefficient of $\prod_i X_i^{2k-2}$ in $F$ is

$$
\pm P_s
\left(\prod_i\frac{w_i^{-s-1}}{w_i-1}\right)
\prod_{j=s+1}^r(\zeta^j-\zeta^{-j}).
\tag{4}
$$

All factors outside $P_s$ are nonzero. This is the Karasev–Petrov computation with $s$ frequencies deleted.

Choose $2k-1$ points from each $\{\zeta^x:x\in L_i\}$ to form $T_i$. The functional

$$
g\ \longmapsto\ \sum_{z\in T_i}\frac{g(z)}
 {\prod_{y\in T_i\setminus\{z\}}(z-y)}
$$

kills powers of degree less than $2k-2$ and takes the value $1$ on $X_i^{2k-2}$, by Lagrange interpolation. Applied in all variables to $F$, these functionals extract exactly (4), since every other monomial has at least one exponent too small. Hence $F$ is nonzero at some grid point. Its $2k$ coordinates in $Z$ are distinct, as required. $\square$

## 3. Signed counts and injections

**Lemma 4.** For every odd $n$ one has $P_0(d_1,\dots,d_r)=S(d_1,\dots,d_r)$.

*Proof.* Let $(e_x)_{x\in G}$ be the ordered standard basis starting at $0$. Put $f_j=\sum_x\zeta^{jx}e_x$. Fourier inversion gives

$$
\Omega_b=\sum_x e_x\wedge e_{x+b}
 =\frac1n\sum_{j=1}^r
   (\zeta^{jb}-\zeta^{-jb})f_j\wedge f_{-j}.
$$

In $e_0\wedge\Omega_{d_1}\wedge\cdots\wedge\Omega_{d_r}$ the coefficient of $e_0\wedge\cdots\wedge e_{n-1}$ is $S$. In the Fourier basis each frequency pair $\{j,-j\}$ must occur once, and $e_0$ contributes $f_0/n$. Two-forms commute. Dividing each frequency factor by its value at $b=1$ leaves $U_b(\zeta^j)$. The common multiplier is $1$, since for all differences $1$ there is exactly one unlabelled matching on the path obtained by removing $0$ from the cycle. All $r!$ labellings have positive sign, and there are also $r!$ assignments of frequencies. $\square$

In particular $S/\prod_b m_b!$ is an integer whenever $m_b$ is the multiplicity of the directed difference $b$. Under the strict valuation hypothesis of Theorem 1 its valuation is $v_p(r!)-\sum_b v_p(m_b!)+\sum_i v_p(d_i)$. Thus the number of packings with labels forgotten but each pair still ordered is at least $p$ to that power, since the absolute signed count is at most the ordinary count. To count unordered pairs as well, first reverse the labels with $d_i>r$. This changes $S$ only by a sign. Then divide by the factorials of the combined multiplicities $m_b+m_{n-b}$ for $1\le b\le r$, since a pair of distance $b$ has a unique orientation with difference $b$.


Write $I=\{i:d_i\ne1\}$, $h=|I|$ and $D_B=\prod_{i\in B}d_i$ for $B\subseteq I$. Put $D=D_I$. The following decomposition separates the constant rows from those with vanishing sum of coefficients. For $i\in I$ let

$$
V_i(X)=d_i-U_{d_i}(X).
$$

For nonempty $B\subseteq I$ let $H_B$ be the sum of coefficients at exponents divisible by $n$ in $\prod_{i\in B}V_i(X)$. Since $V_i(1)=0$ and $V_i(X)=V_i(X^{-1})$, character orthogonality gives

$$
\sum_{j=1}^r\prod_{i\in B}V_i(\zeta^j)=\frac{n}{2}H_B .
\tag{5}
$$

This is the zero-augmentation case of [the half-character identity](https://github.com/the-omega-institute/trureturing/blob/a80e893e7d2127d2ec86ac724d290dfcbf6758ce/D5/S3/Combinatorics/Permanental/SunTrigonometric/OddCyclicPermanent.lean#L138-L157). In fact $H_B$ is even, as the remaining coefficients pair under inversion and all coefficients sum to zero.

For $1\le\ell\le r$ let $(r)_\ell=r(r-1)\cdots(r-\ell+1)$. Write $\Pi(A)$ for the set of unordered partitions of $A$ into nonempty blocks.

**Lemma 5.** The following identity is exact over the rationals.

$$
\frac S{r!}-D=
\sum_{\varnothing\ne A\subseteq I}
\frac{D_{I\setminus A}}{(r)_{|A|}}
\sum_{\pi\in\Pi(A)}
 \left(-\frac n2\right)^{|\pi|}
 \prod_{B\in\pi} (|B|-1)!\, H_B .
\tag{6}
$$

*Proof.* By Lemma 4, $S/r!$ is an average over bijections from labels to frequencies. Expand $U_{d_i}=d_i-V_i$ on each active row. Choosing $-V_i$ on exactly the rows in $A$, where $\ell=|A|$, contributes $(-1)^\ell D_{I\setminus A}$ times the average over injections $\sigma:A\to\{1,\dots,r\}$ of $\prod_{i\in A} V_i(\zeta^{\sigma(i)})$. The number of injections is $(r)_\ell$.

The sum over these injections equals

$$
\sum_{\pi\in\Pi(A)}
\prod_{B\in\pi}\left((-1)^{|B|-1}(|B|-1)!
\sum_{j_B=1}^{r}\prod_{i\in B}V_i(\zeta^{j_B})\right),
$$

where the sum over $j_B$ is taken separately in each factor of the product. Indeed, a block of size $c$ supports $(c-1)!$ cycles, each of sign $(-1)^{c-1}$. A fixed map therefore receives the product over its fibres of the sums of permutation signs on those fibres. This is $1$ for an injection and $0$ otherwise. Applying (5) and including the sign $(-1)^\ell$ yields (6). $\square$

## 4. The prime-power congruence

Suppose $h>0$ and $n=p^a$. First set

$$
b=\lfloor\log_p(2h-1)\rfloor,\qquad q=p^b,\qquad m=(q-1)/2.
$$

We prove (1) with exponent $a-b$ before using $W$. For $\ell=|A|$, every factor in $(r)_\ell$ has

$$
v_p(r+1-i)=v_p(2i-1)\le b,\qquad 1\le i\le\ell,
$$

because $2(r+1-i)=n-(2i-1)$ and $1\le 2i-1<n$. At a fixed level $1\le e\le b$, at most $\lceil\ell/p^e\rceil$ of these consecutive factors are divisible by $p^e$. On the other hand, with $t=|\pi|$,

$$
\left\lceil\frac{\ell}{p^e}\right\rceil
\le \sum_{B\in\pi}\left\lfloor
                  \frac{|B|-1}{p^e}\right\rfloor+t ,
$$

by summing $|B|\le p^e(1+\lfloor(|B|-1)/p^e\rfloor)$. Legendre's formula shows that the denominator costs at most $bt$ powers of $p$ beyond those supplied by the block factorials. Thus each term in (6) belongs to $p^{(a-b)t}\mathbb Z_{(p)}$. As $a-b\ge1$, only single-block partitions can contribute to the first digit of the error. Explicitly,

$$
\frac{S/r!-D}{p^{a-b}}\equiv
\sum_{\varnothing\ne A\subseteq I}
 \gamma_{|A|}D_{I\setminus A} H_A\pmod p,
\qquad
\gamma_\ell=-\frac{q(\ell-1)!}{2(r)_\ell}\in\mathbb Z_{(p)} .
\tag{7}
$$

### 4.1. The extra digit

The only remaining case is $W<q$. Indeed $W\ge h\ge(q+1)/2$, so replacing $2h-1$ by $\min(2h-1,W)$ lowers the integer part of the logarithm by at most one. We also evaluate the first error term at $W=q$ to show sharpness.

**Lemma 6.** If $W\le q$, then

$$
\frac{S/r!-D}{p^{a-b}}\equiv
\begin{cases}
0,& W<q,\\[2mm]
2(-1)^m\binom{h-1}{m},& W=q
\end{cases}
\pmod p .
\tag{8}
$$

*Proof.* If $1\le\ell\le m$, all factors in $(r)_\ell$ have valuation at most $b-1$. The preceding estimate for one block gives $\gamma_\ell\equiv0\bmod p$. For $\ell>m$ consider $A$ of size $\ell$. Each $V_i$ has a double zero at $1$, by inversion symmetry and $V_i(1)=0$. Consequently in $\mathbb F_p[X,X^{-1}]$,

$$
(X^q-1)=(X-1)^q\ \text{divides}\ \prod_{i\in A}V_i(X),
$$

since $2\ell\ge q+1$. The sum of coefficients at exponents divisible by $q$ is therefore zero modulo $p$.

All exponents lie in $[-W,W]$, with $W\le q<n$. Thus $H_A$ is the ordinary constant term. It vanishes modulo $p$ if $W<q$, or if $W=q$ and $A\ne I$, since each omitted active row lowers the width. When $W=q$ and $A=I$, only the exponents $\pm q$ accompany zero in its residue class, both with coefficient $(-1)^h$. Hence

$$
H_I\equiv -2(-1)^h\pmod p .
$$

To compute $\gamma_h$, note that the central factor in $(r)_h$ at position $m+1$ equals $z=(n-q)/2$. The surrounding factors are $z+i$ for $1\le i\le m$ and $z-i$ for $1\le i\le h-m-1$. All these $i$ are less than $q$ because $h\le W=q$. Thus $(z\pm i)/(\pm i)\equiv1\bmod p$ in $\mathbb Z_{(p)}$, while $-q/(2z)\equiv1\bmod p$. It follows that

$$
\gamma_h\equiv (-1)^{h-m-1}\binom{h-1}{m}\pmod p .
$$

The formula includes $q=h=1$ with no surrounding factors. Inserting this value in (7) proves (8). $\square$

*Conclusion of Theorem 1.* If $W<q$, Lemma 6 supplies the extra power of $p$. Otherwise $a-b$ already equals $\lambda$. If the valuation of $D$ is less than $\lambda$, (1) forces the asserted valuation of $S$. In particular Lemma 4 identifies a nonzero Karasev–Petrov coefficient in this range.

For $0\le j<a$ take $h=p^j$ copies of $2$ and fill the remaining positions with $1$. We have $h\le r$ and $q=h=W$. In $\mathbb F_p[X]$ the identity $(1+X)^q=1+X^q$ gives $\binom{q-1}{m}\equiv(-1)^m\bmod p$. The right side of (8) is therefore $2\bmod p$, proving sharpness. $\square$

## 5. Two distances with three or five uncovered vertices

We prove Theorem 2. Reverse labels as needed to work with positive distances at most $r$. For $d$ in this range put $Z_d=(\gcd(n,d)-1)/2$. For one distance $b$, (2) is equivalent to $\gcd(n,b)=1$. For two distances $b<c$ occurring $A,B>0$ times, respectively, it is equivalent to

$$
\gcd(n,b,c)=1,\qquad A\le k-Z_b,\qquad B\le k-Z_c .
\tag{9}
$$

Indeed a common divisor greater than $1$ makes $N_e=k$ too large. Among divisors of just one distance, the strongest bound is at its gcd with $n$. A proper divisor dividing neither distance has nonnegative right side in (2), since $e\le n/3$ and $n\ge2s+3$.

### 5.1. Lists witnessing failure

For a fixed distance $d$, the graph of its allowed edges before any restrictions is a union of $g=\gcd(n,d)$ odd cycles of size $n/g$. Its maximum matching has size $(n-g)/2=r-Z_d$. When $g>1$, we can reduce this capacity by at least $s$ by forbidding at most $2s+2$ starts on each label of distance $d$.

If a cycle has size at least $2s+1$, delete $2s+1$ consecutive edges by forbidding their starts. This either deletes the entire cycle or isolates at least $2s$ vertices of that cycle. In both cases its capacity drops by at least $s$. The only remaining case is $s=2$ and cycle size $3$. Delete all six edges of two triangles, possible because $g\ge3$. Thus the individual multiplicity bounds are necessary. When $g=1$ the individual bound is just $k$.

Suppose two distances have $g=\gcd(n,b,c)>1$. All edges stay inside residue classes modulo $g$, each of odd size. Consequently the capacity is at most $(n-g)/2$. For $s=1$, choose two vertices in one class and forbid every start that would meet either vertex. This uses at most four forbidden starts per label and reduces the bound by one. For $s=2$, take the four distinct vertices

$$
T=\{0,b,c,b+c\}
$$

of one class. For each label of distance $d\in\{b,c\}$ forbid $T\cup(T-d)$. There are at most six such starts, since $T$ overlaps each of $T-b,T-c$ in at least two points. The resulting bound drops by two. In either case it is strictly below $k$.

### 5.2. Distinguishing two frequencies

For the rest of the proof assume (2). In the single-distance case every entry of its row in $P_s$ is nonzero and the permanent is $k!$ times the product of those entries. Thus we may suppose (9). Let

$$
u_j=\sin(2\pi jb/n),\qquad v_j=\sin(2\pi jc/n),\qquad
\Lambda_j(X,Y)=u_jX+v_jY .
$$

The next fact concerns the ratios at frequencies coprime to $n$.

**Lemma 7.** If $\gcd(t,n)=1$ and $u_t/v_t=u_1/v_1$, then $t\equiv\pm1\bmod n$.

*Proof.* The ratio is a quotient of two differences of powers of $\zeta$. By Galois conjugacy, $u_{tj}/v_{tj}=u_j/v_j$ for every unit $j$.

First suppose $c$ is a unit. Put $d=|bc^{-1}|_n$, so $2\le d\le r$. Up to a fixed sign, the ratio at $j$ is

$$
U_d(\zeta^{jc})=\sum_{a=0}^{d-1}\zeta^{jc(d-1-2a)} .
$$

Among sums of $d$ distinct $n$th roots of unity, the maximum modulus occurs precisely for $d$ consecutive roots. To see this, project onto the direction of a maximizing sum, which is nonzero since a consecutive sum is nonzero. Any omitted root with a larger projection than a chosen root would improve the sum. The $d$ largest projections form a consecutive arc, with any tie at the cutoff allowing a choice of endpoint. All such arcs give the same modulus.

Choose $j$ with $2jc\equiv1\bmod n$. The sum is maximal, so the sum at $tj$ is also maximal. Its exponent set is a progression of step $\pm t$ and is consecutive as an unordered set. Translation by $t$ therefore overlaps that set in at least $d-1$ places. For a consecutive interval of size $d\le r$ the overlap is $\max(0,d-|t|_n)$, forcing $|t|_n=1$.

Now suppose $c$ is a nonunit and take a prime $\ell\mid\gcd(n,c)$. Then $\ell\nmid b$. Of the indices $j_a=1+an/\ell$ for $0\le a<\ell$, at most one fails to be a unit, since every prime divisor of $n$ other than $\ell$ divides $n/\ell$. For the unit indices, $v_{j_a}=v_1$ and $v_{tj_a}=v_t$ give

$$
u_{tj_a}=(v_t/v_1)u_{j_a}.
$$

Each side sums to zero over all $a$, by summing equally spaced phases. Thus the possible exceptional index also satisfies the equality. The sums of squares of $u_{tj_a}$ and $u_{j_a}$ both equal $\ell/2$, since $\ell$ is odd and divides neither $b$ nor $t$. Hence $v_t/v_1=\epsilon\in\{1,-1\}$ and $u_t=\epsilon u_1$. For odd $n$, equality of sines at two $n$th-root arguments implies equality of the residues, since the supplementary angle would require a half-integer residue. Applying this also with one argument negated gives $tb\equiv\epsilon b$ and $tc\equiv\epsilon c\bmod n$. The common gcd in (9) is $1$, so $t\equiv\epsilon\bmod n$. $\square$

### 5.3. Two deletions and real-rootedness

The permanent $P_s$ vanishes if and only if

$$
[X^A Y^B]\prod_{j=s+1}^r \Lambda_j(X,Y)=0.
\tag{10}
$$

Indeed, multiplying out the column denominators replaces the entries by root differences, which are $2\mathrm i$ times the indicated sines. The coefficient is then multiplied by $A!B!$ to assign the labels.

Assume (10). Apply the automorphism $\zeta\mapsto\zeta^2$ to the root differences. This permutes the nonzero frequencies modulo sign, and replacing a representative by its negative only changes a common sign. The original and transformed products omit $\{1\}$ and $\{2\}$ when $s=1$, or $\{1,2\}$ and $\{2,|4|_n\}$ when $s=2$.

Let $j=2$ if $s=1$ and $j=|4|_n$ if $s=2$. In either case $j\ne1$, since $n\ge5$ in the first case and $n\ge7$ in the second. Write $G_0$ for the product of the linear forms indexed outside the union of the two omission sets. Both $\Lambda_1G_0$ and $\Lambda_jG_0$ have zero coefficient at $X^AY^B$. By Lemma 7 the two linear forms are independent. Hence

$$
[X^{A-1}Y^B]G_0=[X^A Y^{B-1}]G_0=0 .
\tag{11}
$$

No form is identically zero by (9). Exactly $Z_b$ of the $u_i$ and $Z_c$ of the $v_i$ vanish over $1\le i\le r$, and all omitted frequencies are units. Thus

$$
G_0=X^{Z_c}Y^{Z_b}H,\qquad
\alpha=A-Z_c,\quad\beta=B-Z_b,\quad
\alpha+\beta=\deg H+1 .
$$

By (9), $\alpha,\beta\ge0$. Every factor of $H$ has both coefficients nonzero, so $H(X,1)$ is real-rooted with nonzero constant and leading coefficients. If $\alpha=0$ or $\beta=0$, (11) forces one of these end coefficients to vanish. If both are positive, it forces two adjacent coefficients to vanish.

For completeness, a real-rooted polynomial with nonzero constant term cannot have two consecutive zero coefficients between its ends. Every derivative is real-rooted by Rolle's theorem. For any nonconstant such polynomial $Q$ with $Q(0)\ne0$,

$$
(Q'/Q)'(0)=-\sum_{\rho:\ Q(\rho)=0}\rho^{-2}<0,
$$

where roots are counted with multiplicity. Therefore $Q'(0)=Q''(0)=0$ implies $Q(0)=0$. Starting at two consecutive vanishing derivatives of $H(X,1)$ at $0$ and applying this implication downwards would force its constant term to vanish. This contradiction proves $P_s\ne0$. Lemma 3 completes the proof of Theorem 2. $\square$

## 6. Tracking one pair and deleting more frequencies

The coefficient in (4) also gives information about the location of one pair. This gives a list condition valid at every odd order that allows the number of distinct distances to grow with $n$.

Designate one difference $1\le d<n$ as special. The other $r-1$ differences are $b_i\in\{1,\dots,r\}$. As in Section 3, fix the hole at $0$. Let $S_x$ be the signed count with the special start fixed at $x$. In this section put

$$
I=\{i:b_i>1\},\qquad h=|I|,\qquad
W=\sum_i(b_i-1),\qquad g=\gcd(n,d).
$$

Take $c=2$ if all ordinary $b_i$ are odd and $c=1$ otherwise, so $c\mid W$.

**Theorem 8 (a marked pair).** Suppose $2W/c<n-g$. Let $J$ be the first positive integer such that

$$
|W/c+Jc^{-1}d|_n>W/c.
$$

Here $c^{-1}$ is taken modulo $n$. Then $J$ exists and

$$
\sum_{j=0}^{J-1}\big(S_{W+jd-1}-S_{W+jd+1}\big)
=(-1)^{h+1}h!(r-1-h)! .
\tag{12}
$$

In particular there are at least $h!(r-1-h)!$ labelled packings with hole $0$ and special start in the indicated set of positions.

*Proof.* With indeterminates $T_i$ for $i\in I$, write

$$
B(X)=1+\sum_{i\in I}T_iU_{b_i}(X),\qquad T_I=\prod_{i\in I}T_i,
\qquad
M(X)=(r-1-h)!\,[T_I]\,
 \frac{\prod_{u=1}^{r}B(\zeta^u)}{B(X)} .
$$

The reciprocal is a formal power series in the $T_i$. The numerator has integer coefficients, since they are algebraic integers and inversion symmetry makes every cyclotomic automorphism permute the factors. Thus $M$ is an integral Laurent polynomial supported on $c\mathbb Z\cap[-W,W]$. Its coefficient at $W$ is $(-1)^h h!(r-1-h)!$. Indeed each active label must come from the reciprocal with the highest possible power of $X$. For $h=0$ the same conclusion follows from the empty product.

At $X=\zeta^a$ with $a\ne0$ in $G$, the denominator cancels precisely the factor indexed by $|a|_n$. Hence $M(\zeta^a)$ is the permanent for the ordinary labels with that frequency deleted. Extracting $T_I$ assigns the active labels injectively and the factorial assigns the remaining unit steps of size $1$.

We claim that in $\mathbb Z[X,X^{-1}]/(X^n-1)$,

$$
(X-X^{-1})\sum_{x\in G}S_xX^x=(X^{-d}-1)M(X).
\tag{13}
$$

In Lemma 4 replace the two-form for the special label by

$$
\sum_x\zeta^{ax}e_x\wedge e_{x+d}
=\frac1n\sum_{u\in G}\zeta^{-(a-u)d} f_u\wedge f_{a-u}.
$$

For $a\ne0$, the ordinary labels leave three frequencies $0,v,-v$. The two frequencies for the special label must sum to $a$, so they are $0,a$, leaving $-a$ for the hole. The coefficient on $f_0\wedge f_a$ is $(\zeta^{-ad}-1)/n$. Moving $(-a,0,a)$ to $(0,a,-a)$ is an even permutation. Comparing with Lemma 4, using the same ordering for the pair $a,-a$ in the denominator, now gives

$$
\sum_x S_x\zeta^{ax}=\frac{\zeta^{-ad}-1}{\zeta^a-\zeta^{-a}}M(\zeta^a).
$$

After clearing the denominator this also holds for $a=0$. Evaluation at the $n$ distinct roots proves (13).

Write $M_w$ for the coefficient with exponents reduced modulo $n$. Then

$$
S_{w-1}-S_{w+1}=M_{w+d}-M_w .
$$

Multiplying exponents by $c^{-1}$ sends the possible support into $[-W/c,W/c]$ modulo $n$. Its complement has at least $g$ consecutive residues, and therefore meets every coset of the subgroup generated by $c^{-1}d$. This proves the existence of $J<n/g$. No other exponent folds onto $W$ since $2W/c<n$. Telescoping now gives (12). Each of the two sequences of starts has no repeats, so every packing has weight of absolute value at most one in (12). $\square$

For example, at $n=9$ take ordinary differences $1,1,2$ and special difference $3$. Here $W=h=J=1$, and $S_0-S_2=2$. In fact $S_0=0$ because the hole is fixed. Direct enumeration gives

$$
(S_0,\dots,S_8)=(0,0,-2,0,-2,0,0,2,2).
$$

The total signed count is zero, yet the pair $(2,5)$ occurs in at least two labelled matchings.

**Corollary 9 (many distances).** Let $1\le k<r$, $s=r-k$, and $b_1,\dots,b_k\in\{1,\dots,r\}$, with $I,h,W,c$ defined from these $k$ differences. If $2sW/c<\varphi(n)$, where $\varphi$ is Euler's totient, then $\mathcal L(b_1,\dots,b_k)$ holds.

*Proof.* Define $B$ as before, and use

$$
M_s(X)=(k-h)!\,[T_I]\,
\frac{\prod_{u=1}^{r}B(\zeta^u)}
     {\prod_{a=1}^s B(X^a)} .
$$

This has integer coefficients and support in $c\mathbb Z\cap[-sW,sW]$. The coefficient at $sW$ is $(-1)^h h!(k-h)!$, since each active label must arise from $1/B(X^s)$ at its highest exponent. Therefore $X^{sW}M_s(X)=Q(X^c)$ for a nonzero polynomial $Q$ of degree $2sW/c$. The root $\zeta^c$ is primitive, so its minimal polynomial has degree $\varphi(n)$. The assumed inequality gives $M_s(\zeta)\ne0$. At this evaluation the denominators cancel exactly frequencies $1,\dots,s$, giving $M_s(\zeta)=P_s$. Apply Lemma 3. $\square$

For example, at $n=27$ one can take nine copies of $1$ and one each of $3$ and $5$. Here $s=2$, $c=2$, and $2sW/c=12<18=\varphi(27)$. For any fixed $s$ and $m\ge3$, sufficiently large powers of $3$ admit the same construction with one copy each of $2,3,\dots,m$ and the remaining differences $1$, since $s m(m-1)<\varphi(n)$ eventually.

## 7. Counting and limitations

### 7.1. Lists with one uncovered vertex

Let $M_0$ count unrestricted labelled packings with hole $0$ without signs. Each translation orbit has exactly one such representative, since translating a packing translates its unique hole. For any lists $L_i$ the number of labelled packings using them is at least

$$
\max\left(0,n-\sum_{i=1}^{r}(n-|L_i|)\right)M_0.
$$

This follows by applying the translation observation to each orbit separately. Theorem 1 gives quantitative information about $M_0$. If $h=0$ or the strict valuation hypothesis holds, put $v=v_p(r!)+\sum_i v_p(d_i)$ and $F_*=\prod_{b=1}^{r}(\#\{i:|d_i|_n=b\})!$. Then

$$
M_0\ \ge\ |S|\ \ge\ F_*\,p^{\,v-v_p(F_*)}.
$$

Indeed $F_*$ divides $S$, as explained after Lemma 4. In the example at $n=81$, the bound on $M_0$ is $36!\cdot3^3$. For all differences $1$ and lists $G\setminus\{0,-1\}$, both bounds are attained and the number of labelled packings is $r!$.

### 7.2. Several uncovered vertices

Put $s=r-k$. If $\mathcal L$ holds, any prescribed set $T$ of $s+1$ vertices can be left uncovered. Take $L_i=G\setminus(T\cup(T-d_i))$, so $|L_i|\ge n-2(s+1)=2k-1$. Consequently there are at least

$$
\left\lceil
\binom n{s+1}\bigg/\binom{2s+1}{s+1}
\right\rceil
$$

different sets of uncovered vertices. This follows by covering every $(s+1)$-set by the possible $(2s+1)$-sets. With unrestricted starts each such set supports at least $\prod_{b=1}^{r}(\#\{i:|d_i|_n=b\})!$ labelled packings, by permuting the labels of each distance and orienting each pair as required.

There is also a quantitative bound for larger lists. If $P_s\ne0$ and $a_i=|L_i|\ge2k-1$, the number of labelled packings with those lists is at least

$$
\min\left\{\prod_i y_i:
 1\le y_i\le a_i,\quad y_i\in\mathbb Z,\quad
 \sum_i y_i=\sum_i a_i-2k(k-1)\right\}.
\tag{14}
$$

Indeed $F$ from Section 2 is nonzero somewhere on this grid by Lemma 3, and its nonzero values are precisely the packings. Equation (14) is the [Alon–Füredi bound, as stated by Bishnoi, Clark, Potukuchi and Schmitt, Theorem 1.1](https://arxiv.org/pdf/1508.06020#page=3). Here is a short proof in this setting.

Reduce $F$ in each variable modulo the monic polynomial vanishing on its grid, $\prod_{x\in L_i}(X_i-\zeta^x)$. The resulting polynomial agrees with $F$ on the grid, has total degree at most $2k(k-1)$, and has degree less than $a_i$ in each $X_i$. Let $(e_1,\dots,e_k)$ be the exponent vector of its lexicographically leading monomial, with $X_1$ first. Induction on the number of variables gives at least $\prod_i(a_i-e_i)$ nonzero values. Indeed, the leading coefficient in $X_1$ has leading exponents $(e_2,\dots,e_k)$, and wherever this coefficient is nonzero at least $a_1-e_1$ choices of $X_1$ work, by the univariate root bound. Since $\sum_i(a_i-e_i)\ge\sum_i a_i-2k(k-1)\ge k$, decreasing the positive factors to the prescribed sum proves (14).

When all $a_i=n$ a minimizing tuple has at most one coordinate strictly between $1$ and $n$, since transferring one unit from the smaller of two interior coordinates to the larger decreases their product. For $s=1$ the result is $n(n-4)$, and for $s=2$ and $n\ge13$ it is $n^2(n-12)$. For $s=2$ and $n=7,9,11$ the respective bounds are $7,45,99$.

### 7.3. Limits of the coefficient test

Finally, nonvanishing of the full permanent has genuine restrictions. At $n=9$ the differences $2,2,3,4$ have one nonunit and give four positive and four negative labelled matchings with hole $0$. At $n=15$ the differences $2,2,4,4,4,7,7$ are all units and give $480$ matchings of each sign. These counts can be reproduced by the following recursion, starting with $i=1$ and $R=G\setminus\{0\}$. For a chosen pair, the number of inversions between its entries and the unused vertices determines the sign together with the order inside the pair.

```text
count(i, R):
    if R is empty: return (1, 0)
    answer = (0, 0)
    for x in R:
        y = (x + d[i]) mod n
        if y is not in R: continue
        T = R minus {x,y}
        e = [x > y] + sum([x > z] + [y > z] for z in T)
        (positive, negative) = count(i+1, T)
        if e is odd: swap positive and negative
        answer += (positive, negative)
    return answer
```

By Lemma 4, $P_0$ vanishes in both examples. Each example nevertheless has a packing, so the translation observation gives $\mathcal L$ in both cases. Thus the converse to Lemma 3 fails even for $s=0$.

All general statements above follow from the proofs. The finite counts illustrate the distinction between an ordinary packing and a nonzero signed count.
