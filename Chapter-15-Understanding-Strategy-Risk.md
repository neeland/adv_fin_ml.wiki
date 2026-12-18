[← Ch. 14](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 16 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-16-Machine-Learning-Asset-Allocation)

*Part 3 · Backtesting · Chapter 15 Summary · Audible PDF pp. 130-135*

Portfolio volatility does not measure the risk that a strategy fails its Sharpe target; map precision p, bet frequency n, and asymmetric payouts (π+, π−) directly into the probability of strategy failure.

> **5** book code snippets · **p, n, π±** strategy risk levers · **6** chapter exercises

Sections: §15.1–15.4 · Snippets 15.1–15.5 · Notebooks: `15_strategy_risk` 🟡

## Symmetric & asymmetric Sharpe equations and failure risk

*Ch. 15 · Core Theory & Equations · §15.1–15.4 · Snippets 15.1–15.5*

* **Symmetric payouts (§15.2, Snippet 15.1):** $`n`$ IID bets/yr paying $`\pm\pi`$ with precision $`p`$ ($`\pi`$ cancels!):

```math
\theta[p, n] = \frac{2p - 1}{2\sqrt{p(1 - p)}}\sqrt{n}, \qquad p = \frac{1}{2}\!\left(1 + \sqrt{1 - \frac{n}{n + \theta^2}}\right).
```

* **Asymmetric payouts (§15.3, Snippets 15.2–15.4):** outcomes $`\pi_+ > \pi_-`$ yield

```math
\theta[p, n, \pi_-, \pi_+] = \frac{(\pi_+ - \pi_-)p + \pi_-}{(\pi_+ - \pi_-)\sqrt{p(1-p)}}\sqrt{n},
```

  invertible analytically via quadratic formula for **implied precision** `binHR` and **implied frequency** `binFreq`.
* **Probability of strategy failure (§15.4, Snippet 15.5):** estimate $`(\pi_-, \pi_+, n)`$ (or 2-Gaussian EF3M mixture), bootstrap/approximate precision density $`f[p]`$ over $`k`$-year horizon, solve breakeven $`p_{\theta^*}`$, and compute $`\mathbb{P}[p < p_{\theta^*}] = \int_0^{p_{\theta^*}} f[p]\,dp`$.

## Asymmetric cliff-edges & CIO vs. CRO risk

*Ch. 15 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 130-135*

* **Strategy risk $`\ne`$ portfolio risk (§15.1):** a low-volatility fund can still have a near-certain probability of missing its Sharpe hurdle.
* **Precision, not accuracy (§15.2):** passing on trades pays zero, so too-aggressive filtering shrinks $`n`$ and depresses $`\theta`$; conversely, HFT succeeds at $`p \approx 0.5^+`$ because $`n`$ is huge.
* **Asymmetric cliff-edge fragility (§15.3):** with $`n = 260, \pi_- = -1\%, \pi_+ = +0.5\%`$, precision $`p = 0.72`$ achieves $`\theta = 2.0`$, $`p = 0.70`$ drops to $`\theta = 1.17`$, and **$`p = 0.67`$ hits $`\theta = 0`$** — a 3 percentage-point regime slip wipes out all profits!
* **Complement to PSR (Ch. 14):** explicitly separates PM-controlled design knobs $`\{\pi_-, \pi_+, n\}`$ from market-determined precision $`p`$.

## Exercises & primary study path (Ch. 15)

*Ch. 15 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 15 Exercises:**
* **Ex 15.1 & 15.2:** Diagnose a weekly $`p = 0.60, \pm 2\%`$ strategy targeting $`\theta^* = 2`$: compute ceteris-paribus thresholds and 1% sensitivities across $`p, n, \pi_+, \pi_-`$.
* **Ex 15.3–15.5:** Compare `PSR[1]` against `probFailure` (Snippet 15.5) on a 2-Gaussian mixture return process over 2 years of monthly bets.
* **Ex 15.6:** Infer implied precision ranges directly from Chapter 13 OTR heatmaps.

**Next build:** `notebooks/15_strategy_risk.py` (`implied_precision`, `implied_frequency`, `prob_failure`).

* **YouTube:** [Rethinking Portfolio Risk: A Taxonomy for…](https://youtu.be/vQQMe5GH1sM)
* **Slides:** [ORIE 5256 Lecture 6/10: Backtesting II](https://ssrn.com/abstract=3261943)
* **Code:** [EF3M.py.txt (Gaussian mixture & Probability…](https://quantresearch.org/EF3M.py.txt)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch15-strategy-risk.html)
* **Practise:** ask Claude Code *"teach me chapter 15"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 14](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 16 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-16-Machine-Learning-Asset-Allocation)

---

Source: [`wiki/afml/src/ch15-strategy-risk.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch15-strategy-risk.md)
