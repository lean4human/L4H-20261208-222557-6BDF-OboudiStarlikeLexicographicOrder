# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Oboudi’s Conjecture 3 on lexicographic ordering of starlike trees

## Original statement

    Let $n,k$ be natural numbers and let $a=(a_1,\ldots,a_k)$ and $b=(b_1,\ldots,b_k)$ be weakly decreasing tuples of natural numbers with every entry at least $2$. Let $G=T(a_1,\ldots,a_k)$ and $H=T(b_1,\ldots,b_k)$ be finite simple trees of order $n$ and maximum degree $k$, with each arm attached to the center at an endpoint as specified below.
    
    Does the following equivalence hold for every such choice?
    $$a\succ_{\rm lex} b \quad\Longleftrightarrow\quad H\succ G.$$
    
    Here $a\succ_{\rm lex} b$ means that at the first coordinate where the tuples differ, $a$ has the larger entry.

## Source or original work

    Mohammad Reza Oboudi, On the largest real root of independence polynomials of graphs, an ordering on graphs, and starlike trees, arXiv:1303.3222v1 (2013), DOI 10.48550/arXiv.1303.3222. §6, Conjecture 3, printed p. 13 (PDF p. 13). The abstract on p. 1 states the same equivalence.

## Definitions and assumptions

    Use the construction of $T(c_1,\ldots,c_k)$ on p. 6, in Figure 3 and in the proof of Theorem 9. There is a degree-$k$ center whose deletion leaves the disjoint union of paths on $c_1-1,\ldots,c_k-1$ vertices. Number the vertices of each path consecutively starting at zero, so the center is adjacent to a vertex of that path exactly when its position is zero. Thus $T(c_1,\ldots,c_k)$ has order $\sum_i c_i-k+1$.
    
    For a graph $U$, let $I(U,x)=\sum_{r=0}^{|V(U)|}s_r(U)x^r$, where $s_r(U)$ counts the independent vertex sets of size $r$, including the empty set when $r=0$. Let $\xi(U)$ be the greatest real root of $I(U,x)$. By §3, $H\succ G$ means that the two polynomials differ and $I(H,x)\le I(G,x)$ for every $x\in[\xi(H),0]$.

## Source attribution

Authors: Mohammad Reza Oboudi

Location: §6, Conjecture 3, printed p. 13 (PDF p. 13). The abstract on p. 1 states the same equivalence.

Mohammad Reza Oboudi posed the conjecture in the fixed 2013 preprint. Theorem 14 gives the comparison under majorization. TrureTuring gives a ten-vertex counterexample with tuples (6,3,3) and (5,5,2) and a Lean refutation at commit e1232e1d7d19b06c360ba2a2ced25cdf56be908e.

Previous manuscript commit: `ba3592386328f29eb8588cae6d8da959abc3142c`

## 中文题面

设 $n,k$ 为自然数，$a=(a_1,\ldots,a_k)$ 和 $b=(b_1,\ldots,b_k)$ 为两个弱递减的自然数元组，每个分量至少为 $2$。设 $G=T(a_1,\ldots,a_k)$ 与 $H=T(b_1,\ldots,b_k)$ 均为 $n$ 阶且最大度为 $k$ 的有限简单树，且每条臂均按下述方式以端点连接中心。

对所有满足这些条件的选取，以下等价关系是否成立？
$$a\succ_{\rm lex} b \quad\Longleftrightarrow\quad H\succ G.$$

这里 $a\succ_{\rm lex} b$ 表示在两个元组第一个不同的位置，$a$ 的分量较大。

## 中文假设

采用原文第 6 页、图 3 及定理 9 证明中的 $T(c_1,\ldots,c_k)$ 构造。存在一个度为 $k$ 的中心，删去它后得到顶点数分别为 $c_1-1,\ldots,c_k-1$ 的路径的不交并。沿每条路径从零开始依次编号，使得该路径上的顶点与中心相邻当且仅当它位于第零位置。因此 $T(c_1,\ldots,c_k)$ 的阶为 $\sum_i c_i-k+1$。

对图 $U$，令 $I(U,x)=\sum_{r=0}^{|V(U)|}s_r(U)x^r$，其中 $s_r(U)$ 是大小为 $r$ 的独立顶点集数，$r=0$ 时计入空集。记 $\xi(U)$ 为 $I(U,x)$ 的最大实根。依原文第 3 节，$H\succ G$ 表示两个多项式不同，且对每个 $x\in[\xi(H),0]$ 均有 $I(H,x)\le I(G,x)$。
