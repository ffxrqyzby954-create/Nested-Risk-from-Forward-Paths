# How much can forward paths certify about nested portfolio risk?

**Zhouding Liu · Preliminary research draft · 30 December 2026**

[Paper (PDF)](Nested_Risk.pdf) · [Self-contained LaTeX source](Nested_Risk.tex)

An investor averages the worst outcomes at each date. How conservative must an upper confidence bound be if a risk manager sees only independent simulated paths and the terminal loss on each path? With two upper-half averages and losses in the unit interval, the sharp worst-case excess in the large-sample limit is 4 − 2√3, about 0.536.

## Source question

[C. Füllner and S. Rebennack, SIAM Review 67 (2025), 415–539](https://doi.org/10.1137/23M1575093), Section 22, item 2 and the portfolio application in Section 9.3. This paper studies the statistical upper-bound problem under a specified information constraint. The broader questions about preference modelling and SDDP algorithms remain open here.

## Scope and comparisons

The policy is fixed before validation. The evaluator has no conditional simulation facility, policy code or regularity assumption. At each sample size the guarantee must hold for every Borel loss function on the continuous innovation space. The worst policy may vary with the sample size.

- For nested spectral risk, sorting the product of independent spectral weights gives the sharp upper bound determined by the terminal loss law.
- Random rearrangements of histories reduce the minimax confidence problem at every sample size to one with scalar observations.
- For nested expected shortfall, binary losses attain the exact worst additive excess. Equal stage tail probabilities minimise it at a fixed product.

The static product-level bound for expected shortfall is classical. See [Xin and Shapiro (2012)](https://doi.org/10.1016/j.orl.2012.09.002) and the related multiplicative comparisons in [Iancu, Petrik and Subramanian (2015)](https://arxiv.org/abs/1106.6102).

Compile twice with `pdflatex Nested_Risk.tex`. Both figures are drawn in TikZ.

This research draft has not been peer reviewed. The proofs and priority assessment remain open to independent scrutiny.

**Keywords** · portfolio risk · nested expected shortfall · spectral risk · policy evaluation · risk-averse SDDP · confidence bounds
