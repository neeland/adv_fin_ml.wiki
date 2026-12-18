[← Ch. 12](https://github.com/neeland/adv_fin_ml/wiki/Chapter-12-Backtesting-through-Cross-Validation) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 14 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics)

*Part 3 · Backtesting · Chapter 13 Summary · Audible PDF pp. 100-119*

Avoid historical overfitting altogether when tuning profit-taking and stop-loss corridors: calibrate a discrete Ornstein–Uhlenbeck process and find the Optimal Trading Rule (OTR) across 100,000 synthetic paths.

> **10<sup>5</sup>** synthetic OU paths · **20×20** (SL, PT) rule mesh · **6** chapter exercises

Sections: §13.1–13.7 · Snippets 13.1–13.2 · Table 13.1 · Notebooks: `13_synthetic_backtests` 🟡

## Discrete O–U calibration & Optimal Trading Rules (OTR)

*Ch. 13 · Core Theory & Equations · §13.1–13.7 · Snippets 13.1–13.2 · Table 13.1*

* **Discrete O–U process (§13.4):** with long-run equilibrium $`E_0[P_{i,T_i}]`$ and half-life $`\tau = -\ln 2 / \ln\varphi`$:

```math
P_{i,t} = (1 - \varphi)\,E_0[P_{i,T_i}] + \varphi P_{i,t-1} + \sigma\varepsilon_{i,t}, \qquad \varepsilon_{i,t} \stackrel{\text{i.i.d.}}{\sim} \mathcal{N}(0, 1).
```

* **OLS calibration (§13.5.1):** pool $`X = P_{i,t-1} - E_0`$ and $`Y = P_{i,t} - E_0`$ to estimate $`\hat\varphi = \frac{\mathrm{cov}[Y,X]}{\mathrm{cov}[X,X]}`$ and $`\hat\sigma = \sqrt{\mathrm{cov}[Y-\hat\varphi X, Y-\hat\varphi X]}`$.
* **5-step OTR algorithm (Snippets 13.1–13.2):** (1) calibrate $`(\hat\sigma, \hat\varphi)`$; (2) form $`20\times 20`$ mesh $`\Omega`$ of stop-loss $`\underline\pi < 0`$ and profit-take $`\bar\pi > 0`$; (3) simulate $`10^5`$ paths (`maxHP = 100`); (4) compute non-annualised $`SR_R`$; (5) pick joint $`(\underline\pi^*, \bar\pi^*)`$ or constrained optimum given risk limit.

## Three equilibrium regimes & the random-walk detector

*Ch. 13 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 100-119*

* **Scope (§13.2):** optimises the *exit corridor* for an already-opened position (execution problem), not joint entry+exit.
* **Three equilibrium heatmaps (§13.6, Table 13.1):**
  * **Zero equilibrium ($`E_0 = 0`$, market-maker):** short half-life ($`\tau = 5`$) favours tight PT + wide SL (`SR ≈ 3.2`, "asymmetric payoff dilemma"); tight SL + wide PT is worst.
  * **Positive equilibrium ($`E_0 > 0`$, position-taker):** strong rectangular OTR region (`SR ≈ 12` at $`\tau=5`$) collapses toward `0.32` as $`\tau \to 100`$.
  * **Negative equilibrium ($`E_0 < 0`$, stop-out unwind):** exact rotated photographic negative (`SR ≈ -12`).
* **Random-walk overfit detector:** as $`\tau \to \infty`$ ($`\varphi \to 1`$), the synthetic Sharpe heatmap goes **flat**, proving no OTR exists — whereas historical grid search blindly picks a noise spike!

## Exercises & primary study path (Ch. 13)

*Ch. 13 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 13 Exercises:**
* **Ex 13.1:** Evaluate a client's short-covering rule (entry 100, PT = 90, SL = 105) under O–U vs. alternative dynamics.
* **Ex 13.2–13.4:** Calibrate O–U parameters and OTR heatmaps on dollar bars across assets (e.g., DOGE, BTC, ETH) and test regime stability across pre- vs. post-pump windows.
* **Ex 13.6:** Parallelise the $`20 \times 20 \times 10^5`$ simulation mesh (`Snippets 13.1–13.2`) using Ch. 20 multiprocessing.

**Next build:** `notebooks/13_synthetic_backtests.py` (using official `quantresearch.org/OTR.py.txt`).

* **Slides:** [ORIE 5256 Lecture 6/10: Backtesting II](https://ssrn.com/abstract=3261943)
* **Code:** [OTR.py.txt (Optimal Trading Rule on…](https://quantresearch.org/OTR.py.txt)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch13-synthetic-backtests.html)
* **Practise:** ask Claude Code *"teach me chapter 13"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 12](https://github.com/neeland/adv_fin_ml/wiki/Chapter-12-Backtesting-through-Cross-Validation) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 14 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics)

---

Source: [`wiki/afml/src/ch13-synthetic-backtests.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch13-synthetic-backtests.md)
