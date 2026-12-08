# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Nathanson’s Problem 12(1) on the weak inequality for additive h-bases

## Original statement

    For a finite set $A\subseteq\mathbb Z$ and a positive integer $h$, let $hA$ be the set of sums of exactly $h$ elements of $A$, with repetitions allowed. Write $[0,n]$ for the integers from $0$ through $n$. If $0\in hA$, let $\ell_h(A)$ be the largest nonnegative integer $n$ with $[0,n]\subseteq hA$. Let $n_h^{\flat}(k)$ be the largest nonnegative integer $n$ with $[0,n]\subseteq hB$ for some $k$-element set $B$ of nonnegative integers.
    
    For all integers $h\ge2$ and $k\ge2$, does every $k$-element set $A\subseteq\mathbb Z$ with $\min A<0$ and $0\in hA$ satisfy the following weak inequality?
    
    $$\ell_h(A)\le n_h^{\flat}(k)$$

## Source or original work

    Melvyn B. Nathanson, Problems in additive number theory, VII: The structure of additive h-bases for n, arXiv:2605.26425v3 (2026), §3, Problem 12(1), p. 9. The same comparison appeared as Problem 5(1) in v1 and Problem 7(1) in v2. Alter and Barnett reported Henrici’s earlier signed example at h = 2 and k = 11. Their Table 1 gives the corresponding nonnegative benchmark 46.

## Definitions and assumptions

    The generators are distinct elements of a finite set. Each sum uses exactly h terms and may reuse any generator. The hypothesis that the sumset contains 0 is the domain condition for the initial segment endpoint.
