[← Ch. 15](https://github.com/neeland/adv_fin_ml/wiki/Chapter-15-Understanding-Strategy-Risk) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 17 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-17-Structural-Breaks)

*Part 3 · Backtesting · Chapter 16 Summary · Audible PDF pp. 136-150*

Inverting noisy, correlated covariance matrices triggers Markowitz's curse; Hierarchical Risk Parity (HRP) allocates via tree clustering, quasi-diagonalisation, and recursive bisection — with zero matrix inversion.

> **3** HRP stages (16.1–16.3) · **+31.3%** HRP OOS Sharpe vs CLA · **5** chapter exercises

Sections: §16.1–16.8 · App. 16.A · Snippets 16.1–16.5 · Notebooks: `16_hrp` 🟡

## Markowitz's curse & the 3-stage HRP algorithm

*Ch. 16 · Core Theory & Equations · §16.1–16.8 · App. 16.A · Snippets 16.1–16.5*

* **Markowitz's curse (§16.3):** adding correlated assets spikes covariance condition number $`\kappa = |\lambda_{\max}/\lambda_{\min}|`$ and explodes inversion errors; estimating non-singular $`V`$ requires $`\ge \frac{1}{2}N(N+1)`$ IID obs. A tree replaces $`\frac{1}{2}N(N-1)`$ edges with $`N - 1`$.
* **Stage 1 — Tree Clustering (§16.4.1, Snippet 16.1):** metric $`d_{i,j} = \sqrt{\tfrac{1}{2}(1 - \rho_{i,j})}`$, matrix distance $`\tilde d_{i,j} = \sqrt{\sum_n (d_{n,i} - d_{n,j})^2}`$, single-linkage clustering.
* **Stage 2 — Quasi-Diagonalisation (§16.4.2, Snippet 16.2):** reorder rows/cols of $`V`$ along dendrogram leaves so large covariances hug the diagonal (no basis change).
* **Stage 3 — Recursive Bisection (§16.4.3, Snippet 16.3):** split ordered subset $`L_i = L_i^{(1)} \cup L_i^{(2)}`$, compute bottom-up IVP cluster variances $`\tilde V_i^{(j)}`$, and rescale weights by $`\alpha_i = 1 - \frac{\tilde V_i^{(1)}}{\tilde V_i^{(1)} + \tilde V_i^{(2)}}`$.

## OOS Monte Carlo proof & post-AFML upgrades

*Ch. 16 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 136-150*

* **CLA's three failures (§16.2, Table 16.1):** extreme concentration (92.7% in top-5 holdings, 3 zero weights even at modest $`\kappa = 150.9`$), high turnover, and poor OOS variance.
* **AFML 10,000-run Monte Carlo (§16.6, Snippets 16.4–16.5):**
  * **HRP:** $`\sigma^2 = \mathbf{0.0671}`$ (lowest variance, works even on singular $`V`$!)
  * **IVP:** $`\sigma^2 = 0.0928`$ (`+38.2%` higher variance — ignores correlations during systemic shocks)
  * **CLA:** $`\sigma^2 = 0.1157`$ (`+72.5%` higher variance — even though min-variance is CLA's own objective!)
* **2019–2025 `quantresearch.org` upgrades:** **NCO** (Nested Clustered Optimization, `skfolio`/`Riskfolio-Lib`) and analytical variance proof (Antonov, Lipton & López de Prado, *Risk* 2025).

## Exercises & primary study path (Ch. 16)

*Ch. 16 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 16 Exercises:**
* **Ex 16.1 & 16.2:** Downsample strategy PnL streams to bet frequency and compare HRP, CLA, and IVP weights on a multi-coin Binance perpetual basket.
* **Ex 16.3:** Randomly perturb eigenvalues $`\tilde\Lambda_{n,n} = \Lambda_{n,n}\varepsilon_n`$ ($`\varepsilon_n \sim U[0,1]`$) to test allocator weight stability.
* **Ex 16.4 & 16.5:** Extend HRP to dollar-neutral portfolios ($`\sum w_n = 0, |w_n| \le 1`$) and incorporate expected-return views.

**Next build:** `notebooks/16_hrp.py` (benchmarked against `quantresearch.org/HRP.py.txt` and `skfolio`).

* **YouTube:** [Beyond Markowitz: HRP, NCO and MCOS (2026)](https://youtu.be/M5slyq7w9mw) · [Machine Learning for Portfolio Construction…](https://youtu.be/Dor6umkfBt8) · [Machine Learning for Asset Managers (2020…](https://youtu.be/EufRYULIkvA)
* **Slides:** [ORIE 5256 Lecture 7/10: Machine Learning…](https://ssrn.com/abstract=3266136) · [Machine Learning Asset Allocation: NCO…](https://ssrn.com/abstract=3469964)
* **Code:** [HRP.py.txt (Hierarchical Risk Parity)](https://quantresearch.org/HRP.py.txt) · [HRP_MC.py.txt (HRP vs CLA Monte Carlo)](https://quantresearch.org/HRP_MC.py.txt) · [CLA.py.txt (Critical Line Algorithm)](https://quantresearch.org/CLA.py.txt)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch16-asset-allocation.html)
* **Practise:** ask Claude Code *"teach me chapter 16"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 15](https://github.com/neeland/adv_fin_ml/wiki/Chapter-15-Understanding-Strategy-Risk) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 17 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-17-Structural-Breaks)

---

Source: [`wiki/afml/src/ch16-asset-allocation.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch16-asset-allocation.md)
