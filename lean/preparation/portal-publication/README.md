# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Andrews–Curtis conjecture for finite-rank free groups

## Original statement

    For every finite rank $n$ and every $n$-tuple $r=(r_1,\ldots,r_n)$ of elements of the free group $F_n$ with fixed free basis $(x_1,\ldots,x_n)$, suppose the normal closure of the entries of $r$ in $F_n$ is $F_n$. Then a finite sequence of elementary Andrews–Curtis moves transforms $r$ into $(x_1,\ldots,x_n)$. The sequence stays in the same free group with the same number of entries. Its length may depend on the tuple.

## Source or original work

    J. J. Andrews and M. L. Curtis, Free groups and handlebodies, Proceedings of the American Mathematical Society 16 (1965), 192–195, Section 1. See also A. D. Myasnikov, A. G. Myasnikov and V. Shpilrain, On the Andrews-Curtis equivalence, arXiv v1 (2003), Section 1.

## Definitions and assumptions

    The normal closure of the entries is the smallest normal subgroup of $F_n$ containing every $r_i$. Equivalently, the presentation on the fixed basis with those $n$ relators presents the trivial group.
    
    The elementary moves are inversion $r_i\mapsto r_i^{-1}$, interchange $r_i\leftrightarrow r_j$, right multiplication $r_i\mapsto r_i r_j$ for $i\ne j$, and conjugation $r_i\mapsto g r_i g^{-1}$ for any $g\in F_n$. Each move fixes all entries outside the indices it changes.
