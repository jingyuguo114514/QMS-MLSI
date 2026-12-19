# A logarithmic index bound for complete entropy contraction

*Curated by* Li Gao · Jingyu Guo

[Raw draft · 4 pp.](003-improved-constant-raw-draft.pdf) · [LaTeX](003-improved-constant-raw-draft.tex)

## Theorem 1.1

For a finite-dimensional quantum Markov semigroup with faithful asymptotic conditional expectation $E$, write $\lambda=\lambda_{\mathrm{GNS}}(\mathcal L)$ and $C=C_{\mathrm{cb}}(E)$. We normalize the complete modified log-Sobolev constant $\alpha_{\mathrm c}$ by relative entropy decay at rate $e^{-2\alpha_{\mathrm c}t}$ at every matrix level. No detailed balance is assumed.

$$
\alpha_{\mathrm c}\geq\lambda\beta(C)\geq\frac{\lambda}{\log C+10}\qquad(C\geq2)
$$

The proof compares the reverse entropy of a mixture directly with the forward entropy of the output. Optimizing the mixing parameter gives $\beta(C)^{-1}\leq\log C+3+O(1/\log C)$ as $C\to\infty$. The additive constant is not claimed to be optimal.

[Earlier channel bound](../002-logarithmic-index/) · [BKM criterion](../001-bkm-coercivity/)

## Build

Run `tectonic 003-improved-constant-raw-draft.tex` from this directory. References are included in the source.

**AI statement.** The authors used GPT-6.3 Astra in this work.

[All results](../)
