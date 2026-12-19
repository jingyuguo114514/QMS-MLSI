# Lower bounds for quantum Markov semigroups

How much of the GNS spectral gap survives as a complete modified log-Sobolev constant? This project tracks the dependence of the lower bound on the complete Pimsner–Popa index.

For a finite-dimensional quantum Markov semigroup with faithful asymptotic conditional expectation $E$, write $\lambda=\lambda_{\mathrm{GNS}}(\mathcal L)$ and $C=C_{\mathrm{cb}}(E)$. We normalize the complete modified log-Sobolev constant $\alpha_{\mathrm c}$ by relative entropy decay at rate $e^{-2\alpha_{\mathrm c}t}$ at every matrix level. No detailed balance is assumed.

## Current estimate

$$
\alpha_{\mathrm c}\geq\lambda\beta(C)\geq\frac{\lambda}{\log C+10}\qquad(C\geq2)
$$

The proof compares the reverse entropy of a mixture directly with the forward entropy of the output. Optimizing the mixing parameter gives $\beta(C)^{-1}\leq\log C+3+O(1/\log C)$ as $C\to\infty$. The additive constant is not claimed to be optimal.

## Progress

| Project | Authors | Source |
| --- | --- | --- |
| [001 · BKM coercivity](001-bkm-coercivity/) | *Curated by* Li Gao · Jingyu Guo | [arXiv:2609.15902](https://arxiv.org/abs/2609.15902) |
| [002 · Logarithmic index dependence](002-logarithmic-index/) | *Curated by* Li Gao · Jingyu Guo | [arXiv:2609.24953](https://arxiv.org/abs/2609.24953) |
| [003 · Improved leading constant](003-improved-constant/) | *Curated by* Li Gao · Jingyu Guo | [Raw draft · 4 pp.](003-improved-constant/003-improved-constant-raw-draft.pdf) |

## Comparison

For a positive gap, the three bounds give the following estimates, respectively.

$$
\frac{\alpha_{\mathrm c}}{\lambda}\geq\max\left\{\frac{1}{2C},\frac{1-\log 2}{4(1+\log C)},\beta(C)\right\}.
$$

The first estimate remains useful for small indices. The second establishes logarithmic dependence. The third improves the leading coefficient in the large-index lower bound to one.
