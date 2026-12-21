[← Ch. 13](https://github.com/neeland/adv_fin_ml/wiki/Chapter-13-Backtesting-on-Synthetic-Data) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 15 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-15-Understanding-Strategy-Risk)

*Part 3 · Backtesting · Chapter 14 Summary · Audible PDF pp. 120-130*

Report every backtest across seven statistical families — bets, TWRR, HHI concentration, DD/TuW, PSR/DSR (with Marcos's Third Law), and 2026 AR(1)+non-Normal/oFDR Sharpe inference.

> **7** stat categories (§14.2) · **Law 3** Snippet 14.5 · **18.3%→5.2%** AR(1) PSR fix (14x)

Sections: §14.1–14.9 · Snippets 14.1–14.5 · Table 14.1 · Notebooks: `14x_sharpe_inference` ✅ · `14_backtest_statistics` 🟡

## HHI concentration, PSR/DSR & 2026 AR(1) inference

*Ch. 14 · Core Theory & Equations · §14.1–14.9 · Snippets 14.1–14.5 · Table 14.1*

* **Bets & HHI concentration (§14.3, §14.5, Snippets 14.1–14.4):** count *bets* (ending on flatten/sign flip), not trades; compute $`h^+, h^-, h^{[t]} \in [0, 1]`$ (`getHHI`) and 95th-percentile **Drawdown & Time under Water**.
* **2026 AR(1)+non-Normal variance factor (`afml.stats`, JPM 2026; $`\rho=0 \implies`$ AFML §14.7.2 PSR):**

```math
v(\rho) = \frac{1+\rho}{1-\rho} - \frac{1+\rho+\rho^2}{1-\rho^2}\,\gamma_3\,\widehat{SR} + \frac{1+\rho^2}{1-\rho^2}\,\frac{\gamma_4 - 1}{4}\,\widehat{SR}^2, \qquad \text{MinTRL} = 1 + v(\rho)\!\left(\frac{Z_{1-\alpha}}{\widehat{SR}-SR^*}\right)^2.
```

* **DSR (§14.7.3, Marcos's Third Law Snippet 14.5) & search-adjusted FDR (`lopezdeprado/FDR-in-Finance`):** deflate against $`SR^*_{\text{luck}}(N_{\text{eff}})`$ and report posterior $`\mathrm{FDR}_{\text{search}}(K) = \frac{\alpha_K \pi_0^K}{\alpha_K \pi_0^K + (1 - \beta_K)(1 - \pi_0^K)}`$ ($`\alpha_K = 1 - (1-\alpha)^K`$; $`K = 1 \implies`$ Bayesian oFDR).

## Pitfalls & 31-month empirical check (`14x`)

*Ch. 14 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 120-130*

* **Scale/kurtosis & $`F_1`$ traps (§14.7–14.8, Table 14.1):** evaluate PSR at **non-annualised** frequency with **raw** $`\gamma_4`$; flip binary labels so negatives are the majority before using $`F_1`$ (else all-1s inflates $`F_1`$).

![14x · 5% false-alarm rate on zero-skill AR(1) crypto returns (31 symbol-months); 0; Naive Normal (ρ=0.5); 18.3%; AFML-2018 iid PSR (ρ=0.5); 18.2%; 2026 AR(1) PSR (ρ=0.5); 5.18%](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/14x-5-false-alarm-rate-on-zero-skill-ar-1-crypto-returns-31-2aa539f5.png)

**Panel verdict (`14x`):** `ch14-sharpe-inference-pitfalls` ⚖️ mixed — AR(1) PSR fixes $`\rho=0.5`$ false alarms (`18.3% → 5.2%`); on liquid crypto ($`\hat\rho \approx 0.016`$), **$`N_{\text{eff}} = 3.63`$ of 48** and **oFDR `43.5%`** (`>50%` in `16`/31 months) dominate.

## Exercises & primary study path (Ch. 14)

*Ch. 14 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 14 Exercises:**
* **Ex 14.2 & 14.3:** Compute the full 12-metric tear-sheet ($`h^+, h^-, h^{[t]}`$, 95th-pct DD/TuW, annualised return/SR, IR, PSR, DSR) on dollar bars and on an even/odd-year long-short rule.
* **Ex 14.4–14.6:** Compute non-annualised SR, Gaussian vs. skewed/fat-tailed PSR ($`\gamma_3=-2.448, \gamma_4=10.164`$), and DSR ($`N=100, V=0.5`$) for a 5-year daily SR = 2.5 strategy.

**Action loop:** run `notebooks/14x_sharpe_inference.ipynb` → implement `min_trl` and audit `HHI` + `oFDR`.

* **YouTube:** [How to Use the Sharpe Ratio: Five Common…](https://youtu.be/c2oMeVytj2c) · [How to Use the Sharpe Ratio: Inference…](https://youtu.be/unhTZMpOtqc) · [The Deflated Sharpe Ratio (2026)](https://youtu.be/jPI1oo_Ss5U)
* **Slides:** [ORIE 5256 Lecture 6/10: Backtesting II](https://ssrn.com/abstract=3261943) · [Sharpe Ratio Inference: A New Standard for…](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5950754)
* **Code:** [lopezdeprado/FDR-in-Finance (official 2026…](https://github.com/lopezdeprado/FDR-in-Finance) · [PSR.py.txt (PSR & MinTRL)](https://quantresearch.org/PSR.py.txt) · [DSR.py.txt (expected max Sharpe & DSR)](https://quantresearch.org/DSR.py.txt)

## Continue

* **Notebooks:** [`14x_sharpe_inference`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/14x_sharpe_inference.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch14-backtest-statistics.html)
* **Practise:** ask Claude Code *"teach me chapter 14"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 13](https://github.com/neeland/adv_fin_ml/wiki/Chapter-13-Backtesting-on-Synthetic-Data) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 15 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-15-Understanding-Strategy-Risk)

---

Source: [`wiki/afml/src/ch14-backtest-statistics.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch14-backtest-statistics.md)
