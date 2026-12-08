# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Oboudi’s Conjecture 3 on lexicographic ordering of starlike trees

## Original statement

    Let $n,k$ be natural numbers and let $a=(a_1,\ldots,a_k)$ and $b=(b_1,\ldots,b_k)$ be weakly decreasing tuples of natural numbers with every entry at least $2$. Let $G=T(a_1,\ldots,a_k)$ and $H=T(b_1,\ldots,b_k)$ be finite simple trees of order $n$ and maximum degree $k$.
    
    Does the following equivalence hold for every such choice?
    $$a\succ_{\rm lex} b \quad\Longleftrightarrow\quad H\succ G.$$
    
    Here $a\succ_{\rm lex} b$ means that at the first coordinate where the tuples differ, $a$ has the larger entry.

## Source or original work

    Mohammad Reza Oboudi, On the largest real root of independence polynomials of graphs, an ordering on graphs, and starlike trees, arXiv:1303.3222v1 (2013), DOI 10.48550/arXiv.1303.3222. §6, Conjecture 3, printed p. 13 (PDF p. 13). The abstract on p. 1 states the same equivalence.

## Definitions and assumptions

    Use the definition of $T(c_1,\ldots,c_k)$ on p. 6. There is a degree-$k$ vertex whose deletion leaves the disjoint union of paths on $c_1-1,\ldots,c_k-1$ vertices. Thus $T(c_1,\ldots,c_k)$ has order $\sum_i c_i-k+1$.
    
    For a graph $U$, let $I(U,x)=\sum_{r=0}^{|V(U)|}s_r(U)x^r$, where $s_r(U)$ counts the independent vertex sets of size $r$, including the empty set when $r=0$. Let $\xi(U)$ be the greatest real root of $I(U,x)$. By §3, $H\succ G$ means that the two polynomials differ and $I(H,x)\le I(G,x)$ for every $x\in[\xi(H),0]$.
