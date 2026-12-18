[← Ch. 11](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 13 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-13-Backtesting-on-Synthetic-Data)

*Part 3 · Backtesting · Chapter 12 Summary · Audible PDF pp. 96-99*

Walk-forward tests only one easily overfit historical sequence and wastes early sample; Combinatorial Purged CV (CPCV) generates an entire distribution of Sharpe ratios across φ[N,k] complete paths.

> **φ[N,k]** complete backtest paths · **N−1** paths at k = 2 · **5** chapter exercises

Sections: §12.1–12.5 · Figs. 12.1–12.2 · Notebooks: `11x_leaky_oracle` ✅ · `12_cpcv` 🟡

## Walk-forward flaws & CPCV combinatorics

*Ch. 12 · Core Theory & Equations · §12.1–12.5 · Figs. 12.1–12.2*

* **Walk-forward information deficiency (§12.2.1):** with warm-up $`t_0`$, the first half of all decisions uses only $`(T + 3t_0)/(4T)`$ of the data on average — and reversing time often flips an overfit WF winner into a loser! *(Note: WF needs purging, not embargoing; CV/CPCV need both.)*
* **CPCV (§12.4, Figs. 12.1–12.2):** split $`T`$ into $`N`$ sequential groups, test all $`\binom{N}{k}`$ combinations of $`k`$ test groups (with `PurgedKFold` + embargo), and stitch forecasts into complete backtest paths:

```math
\varphi[N, k] = \frac{k}{N}\binom{N}{k} = \binom{N - 1}{k - 1}, \qquad \theta_{\text{train}} = 1 - \frac{k}{N}.
```

* **Variance reduction against selection bias (§12.5):** averaging Sharpe across $`\varphi`$ paths with inter-path correlation $`\bar\rho`$ shrinks estimator variance to $`\sigma^2[\bar y] = \sigma^2\big(\bar\rho + \frac{1-\bar\rho}{\varphi}\big) < \sigma^2`$, curbing $`\mathbb{E}[\max_i y_i]`$.

## Walk-Forward vs. Purged CV vs. CPCV

*Ch. 12 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 96-99*

| Paradigm (AFML Ch. 12) | Backtest paths | Warm-up loss | Overfitting resistance |
|---|---|---|---|
| **Walk-Forward (§12.2)** | 1 historical sequence | High ($`(T+3t_0)/4T`$) | Weak — single path easily mined; sensitive to sequence order |
| **Purged CV (§12.3)** | 1 composite path | None (equal train sizes) | Moderate — tests crises (e.g. 2008) but yields only 1 SR estimate |
| **CPCV (§12.4)** | $`\varphi[N,k] = \binom{N-1}{k-1}`$ paths | None ($`\theta = 1 - k/N`$) | **Strong** — full empirical SR distribution; referee picks unseen $`(N,k)`$ |

* **Practical rule of thumb (§12.4.3):** set $`k = 2 \implies \varphi = N - 1`$ (so $`N = \varphi + 1`$, requiring $`\binom{\varphi+1}{2}`$ fits); e.g. $`N = 6, k = 2 \implies 15`$ splits, $`5`$ complete paths.
* **Referee audit (§12.5):** a journal referee choosing an unanticipated $`(N, k)`$ exposes hidden trial mining immediately.

## Exercises & primary study path (Ch. 12)

*Ch. 12 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 12 Exercises:**
* **Ex 12.1:** Is there any mathematical reason to dismiss a time-reversed WF backtest (SR = −1.5) of a momentum rule that posted SR = +1.5 forward?
* **Ex 12.2 & 12.3:** Why does reporting only a short-warm-up WF (SR = 1.5) while hiding a longer-warm-up WF or CV result (SR = 0.7) constitute selection bias?
* **Ex 12.4 & 12.5:** Find $`(N, k)`$ pairs yielding $`\varphi = 1{,}000`$ CPCV paths from $`T = 100{,}000`$ forecasts, and evaluate the scientific ethics of journal shopping after failing a referee's CPCV check.

**Next build:** `notebooks/12_cpcv.py` (`CombinatorialPurgedKFold` + path stitcher on DOGE/USDT).

* **YouTube:** [How Easy Is It to Overfit a Backtest? (Why…](https://youtu.be/7REU98IjHAw)
* **Slides:** [ORIE 5256 Lecture 6/10: Backtesting II](https://ssrn.com/abstract=3261943)
* **Code:** [CSCV_1.py.txt (PBO via Monte Carlo)](https://quantresearch.org/CSCV_1.py.txt) · [CSCV_2.py.txt (PBO via Extreme Value Theory)](https://quantresearch.org/CSCV_2.py.txt)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch12-backtesting-through-cv.html)
* **Practise:** ask Claude Code *"teach me chapter 12"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 11](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting) · [Part 3 · Backtesting and allocation](https://github.com/neeland/adv_fin_ml/wiki/Part-3-Backtesting-and-Allocation) · [Ch. 13 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-13-Backtesting-on-Synthetic-Data)

---

Source: [`wiki/afml/src/ch12-backtesting-through-cv.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch12-backtesting-through-cv.md)
