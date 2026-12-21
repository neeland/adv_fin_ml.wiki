[← Ch. 10](https://github.com/neeland/adv_fin_ml/wiki/Chapter-10-Bet-Sizing) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 12 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-12-Backtesting-through-Cross-Validation)

*Part 3 · Backtesting · Chapter 11 Summary · Audible PDF pp. 94-95*

Even a bug-free backtest is usually wrong because of selection bias under multiple testing; measure PBO via CSCV — and audit code separately for look-ahead bugs.

> **7** Sins of Quant Investing · **Law 2** Snippet 11.1 · **31/31** leaky oracle passes (11x)

Sections: §11.1–11.6 · Snippet 11.1 · Figs. 11.1–11.2 · Notebooks: `11x_leaky_oracle` ✅ · `11_backtest_dangers` 🟡

## Seven Sins, Marcos's Second Law & CSCV / PBO (§11.6)

*Ch. 11 · Core Theory & Equations · §11.1–11.6 · Snippet 11.1 · Figs. 11.1–11.2*

* **Seven Sins (§11.2, Luo et al. 2014):** (1) survivorship bias, (2) **look-ahead bias**, (3) ex-post storytelling, (4) **data mining / snooping**, (5) transaction costs, (6) outliers, (7) shorting/borrow limits.
* **Marcos's Second Law (§11.5, Snippet 11.1):** never research under the influence of a backtest; complete Ch. 1–10 first, model whole universes, bag, log every trial, and discard failed backtests cleanly.
* **CSCV / Probability of Backtest Overfitting (§11.6):** split $`M \in \mathbb{R}^{T \times N}`$ into an even number $`S`$ of contiguous blocks; across all $`|C_S| = \binom{S}{S/2}`$ half-sample splits, find IS winner $`n^*`$, its OOS relative rank $`\bar\omega_c \in (0, 1)`$, and logit $`\lambda_c = \ln\frac{\bar\omega_c}{1-\bar\omega_c}`$:

```math
\text{PBO} = \phi = \int_{-\infty}^{0} f(\lambda)\,d\lambda = \mathbb{P}(\bar\omega_c \le 0.5).
```

## Blind spot exposed on 31 symbol-months (`11x`)

*Ch. 11 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 94-95*

Return-matrix tests (DSR, PBO) catch **Sin #4 (data snooping)**, never **Sin #2 (look-ahead bugs)**:

![11x · DSR & PBO across 31 symbol-months (leaky delay=0 passes 31/31!); 0; Honest winner (DSR); 0.0196; Gross winner (DSR); 0.406; Leaky oracle (DSR); 1; Leaky oracle (PBO); 0](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/11x-dsr-pbo-across-31-symbol-months-leaky-delay-0-passes-31-4ff98af5.png)

**Panel verdict (`11x`):** `ch11-leaky-oracle-passes` ✅ supported — one missing `.shift(1)` (`delay=0`) passes `DSR > 0.95` and `PBO < 0.05` in **31/31 (100%)** months (`min DSR 0.9999`, `max PBO 0.000`), while honest searches pass `0/31`. Shifting 1 bar flips Sharpe `1.05 [0.98, 1.10] → -0.12 [-0.14, -0.10]`.

## Exercises & primary study path (Ch. 11)

*Ch. 11 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 11 Exercises:**
* **Ex 11.1 & 11.2:** Diagnose the exact sin in (a) aligning seasonally adjusted employment data to its reference calendar month, and (b) filling trades at the same bar close used to compute the signal (`delay=0` in `11x`!).
* **Ex 11.3–11.5:** Diagnose spurious correlation (98.5% arcade revenue vs. CS PhDs), September seasonality mining, and Bloomberg P/E quartile survivorship/release-lag traps.

**Action loop:** run `notebooks/11x_leaky_oracle.ipynb` → implement `psr` and an automated `assert_causal` future-perturbation test.

* **YouTube:** [The False Discovery Rate in Finance (2026)](https://www.youtube.com/watch?v=Nw1GsVKN9hc) · [Why Are Most Published Investment Factors…](https://youtu.be/jILpfM5e6RI) · [The Reason Most Quantitative Investment…](https://youtu.be/4oBMvlQ_sxs)
* **Slides:** [ORIE 5256 Lecture 5/10: Backtesting I](https://ssrn.com/abstract=3257497) · [What is the False Discovery Rate in…](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6543458)
* **Code:** [lopezdeprado/FDR-in-Finance (official 2026…](https://github.com/lopezdeprado/FDR-in-Finance) · [CSCV_3.py.txt (seasonal strategy…](https://quantresearch.org/CSCV_3.py.txt)

## Continue

* **Notebooks:** [`11x_leaky_oracle`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/11x_leaky_oracle.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch11-dangers-of-backtesting.html)
* **Exercise:** [bug hunt](https://github.com/neeland/adv_fin_ml/wiki/Bug-Hunts)
* **Practise:** ask Claude Code *"teach me chapter 11"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 10](https://github.com/neeland/adv_fin_ml/wiki/Chapter-10-Bet-Sizing) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 12 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-12-Backtesting-through-Cross-Validation)

---

Source: [`wiki/afml/src/ch11-dangers-of-backtesting.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch11-dangers-of-backtesting.md)
