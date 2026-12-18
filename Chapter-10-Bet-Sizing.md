[← Ch. 9](https://github.com/neeland/adv_fin_ml/wiki/Chapter-09-Hyper-Parameter-Tuning-with-Cross-Validation) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 11 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting)

*Part 3 · Backtesting · Chapter 10 Summary · Audible PDF pp. 86-93*

Getting direction right is worthless if poor sizing forces deleveraging on path drawdowns; convert calibrated probabilities into averaged, discretised, and dynamic limit-priced sizes.

> **2Z[z]−1** probability → size · **4** book code snippets · **7** chapter exercises

Sections: §10.1–10.6 · Snippets 10.1–10.4 · Notebooks: `10_bet_sizing` 🟡

## From calibrated probabilities to dynamic limit sizes

*Ch. 10 · Core Theory & Equations · §10.1–10.6 · Snippets 10.1–10.4*

* **Concurrency sizing (§10.2):** from net active bets $`c_t = c_{t,l} - c_{t,s}`$, size via 2-Gaussian EF3M CDF or budgeting $`m_t = c_{t,l}/\bar c_l - c_{t,s}/\bar c_s`$.
* **Probability $`\to z \to`$ size (§10.3, Snippet 10.1):** for $`\|X\| \ge 2`$ classes with $`\tilde p = \max_i p_i`$ on predicted label $`x`$:

```math
z = \frac{\tilde p - 1/\|X\|}{\sqrt{\tilde p(1 - \tilde p)}}, \qquad m = x\big(2Z[z] - 1\big) \in [-1, 1].
```

* **Averaging & discretisation (§10.4–10.5, Snippets 10.2–10.3):** average $`m`$ across all concurrently active spans $`[t_{i,0}, t_{i,1}]`$, then step-round $`\bar m = \mathrm{round}[m/d]\,d`$ to cut churn.
* **Dynamic sigmoid sizing & breakeven limit price (§10.6, Snippet 10.4):** for divergence $`x = f_i - p_t`$:

```math
m[\omega, x] = \frac{x}{\sqrt{\omega + x^2}}, \qquad \tilde q_t = \mathrm{Int}\!\big[m[\omega, f_i - p_t]\,Q\big], \qquad L[f_i, \omega, m] = f_i - m\sqrt{\frac{\omega}{1 - m^2}}.
```

## Poker vs. chess, cash reserves & turnover control

*Ch. 10 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 86-93*

* **Poker vs. chess analogy (§10.1):** on price path $`[1, 0.5, 1.25]`$, sizing $`[0.5, 1, 0]`$ earns $`+0.5`$, whereas starting full and deleveraging on the dip $`[1, 0.5, 0]`$ *loses* $`-0.125`$ despite the identical correct forecast!
* **Cash-reserve discipline (§10.2):** never deploy 100% size on the first signal; keep dry powder to scale into stronger divergence.
* **Turnover suppression (§10.4–10.5):** overwriting active bets creates whipsaw fees; averaging concurrent bets and discretising step size $`d`$ keeps execution costs contained.
* **Power alternative (§10.6):** $`m[\omega, x] = \mathrm{sgn}[x]|x|^\omega`$ reaches exact $`\pm 1`$ and turns flat near $`x = 0`$ for $`\omega > 1`$.

## Exercises & primary study path (Ch. 10)

*Ch. 10 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 10 Exercises:**
* **Ex 10.1 & 10.5:** Plot $`m(\tilde p)`$ for $`\|X\| = 2,\dots,10`$ classes and measure turnover reduction across discretisation steps $`d \in \{0.01, 0.05, 0.10\}`$.
* **Ex 10.2–10.4:** Simulate 10,000 probabilities $`U[0.5, 1]`$ with random holding spans $`U[1, 25]`$; compare active-bet averaging, budgeting, and 2-Gaussian EF3M sizing.
* **Ex 10.6 & 10.7:** Re-derive §10.6 dynamic limit-price formulas for the power sizing function $`m[\omega, x] = \mathrm{sgn}[x]|x|^\omega`$.

**Next build:** `notebooks/10_bet_sizing.py` (`bet_size`, `avg_active_signals`, `discrete_signal`, dynamic limit prices).

* **YouTube:** [Meta-Labeling (2026)](https://youtu.be/XkchUyk6eOI)
* **Slides:** [ORIE 5256 Lecture 5/10: Backtesting I](https://ssrn.com/abstract=3257497)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch10-bet-sizing.html)
* **Practise:** ask Claude Code *"teach me chapter 10"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 9](https://github.com/neeland/adv_fin_ml/wiki/Chapter-09-Hyper-Parameter-Tuning-with-Cross-Validation) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 11 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting)

---

Source: [`wiki/afml/src/ch10-bet-sizing.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch10-bet-sizing.md)
