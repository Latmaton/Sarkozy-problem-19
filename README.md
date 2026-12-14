# On Problem 19(A) of Sárközy’s list

**Yuchen Ding and Honghu Liu** · [Read the paper (PDF)](Ding-Liu-Sarkozy19.pdf) · [ResearchGate](https://www.researchgate.net/publication/419271785_On_Problem_19A_of_Sarkozy's_list)

For $A\subseteq\mathbb N$, let $s(A,n)$ count the ordered pairs $(a,b)\in A^2$ with $ab=n$. Suppose that $A$ has positive lower asymptotic density. In [Problem 19(A) of his 2001 list](https://doi.org/10.1023/A:1015236305093), Sárközy asked whether the sets of $n$ for which $s(A,n+1)>s(A,n)$ and $s(A,n+1)<s(A,n)$ must both have positive lower asymptotic density.

**The answer is no.** For $A=\mathbb N$, increases and decreases each have density $1/2$. By deleting a set of density zero, we can make both lower densities zero.

## Main results

**Theorem 1.1.** For every $0<\delta\le 1$, we construct a single set $A$ of asymptotic density $\delta$ for which increases, decreases and ties each have upper asymptotic density one. Each outcome occurs for a proportion tending to one along a different sequence of intervals $[1,x]$.

**Corollary 1.1.** Let $U_A(x)$ and $V_A(x)$ count increases and decreases, respectively, for $n\le x$. For every set $A$ of positive lower asymptotic density and every $\varepsilon>0$, we have

$$
\min\{U_A(x),V_A(x)\}\gg_{A,\varepsilon}
\frac{x}{(\log x)^{\log 2-1/2+\varepsilon}}.
$$
