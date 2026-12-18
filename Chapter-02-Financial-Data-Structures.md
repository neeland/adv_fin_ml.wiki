[← Ch. 1](https://github.com/neeland/adv_fin_ml/wiki/Chapter-01-Financial-Machine-Learning-as-a-Distinct-Subject) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 3 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling)

*Part 1 · Data Analysis · Chapter 2 Summary · Audible PDF pp. 13-25*

Replace arbitrary clock-time slices with activity/information clocks, handle multi-product rolls cleanly via the ETF trick, and sample structural events with CUSUM.

> **4** data categories (§2.2) · **6** bar families (§2.3) · **5** chapter exercises

Sections: §2.1–2.5 · Snippets 2.1–2.4 · Notebooks: `01_data` · `02a_bars` · `02b_event_sampling` ✅

## Information-driven bars, ETF trick & CUSUM

*Ch. 2 · Core Theory & Equations · §2.1–2.5 · Snippets 2.1–2.4*

* **Four data types (§2.2, Table 2.1):** *Fundamental* (release lag ~1.5 mo, backfill, revisions), *Market* (>10 TB/day FIX), *Analytics*, *Alternative* (primary, costly, privacy-sensitive).
* **Imbalance bars (§2.3.2.1–2):** close at first $`T^*`$ where $`|\theta_{T^*}| = |\sum_{t=1}^{T^*} b_t w_t| \ge \mathbb{E}_0[T]\,|\mathbb{E}_0[b_t w_t]|`$. **Runs bars (§2.3.2.3–4)** track $`\max\{\sum_{b_t=1} w_t,\; \sum_{b_t=-1} w_t\}`$ without netting.
* **ETF trick & PCA weights (§2.4.1–2, Snippet 2.1):** virtual \$1 basket $`K_t = K_{t-1} + \sum_i h_{i,t-1}\varphi_{i,t}(\delta_{i,t}+d_{i,t})`$ (keep rebalance cost $`c_t`$ *outside* $`K_t`$); PCA risk weights $`\beta_n = \sigma\sqrt{R_n / \Lambda_{n,n}}`$, $`\omega = W\beta`$.
* **Symmetric CUSUM filter (§2.5.2.1, Snippet 2.4):**

```math
S_t^+ = \max(0, S_{t-1}^+ + r_t), \quad S_t^- = \min(0, S_{t-1}^- + r_t), \quad \text{fire and reset when } \max(S_t^+, -S_t^-) \ge h_t.
```

## Key pitfalls & real DOGE/USDT diagnostics

*Ch. 2 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 13-25*

* **Why clock time fails (§2.3.1.1):** oversamples quiet hours and undersamples bursts, injecting serial correlation, heteroskedasticity, and fat tails. **Dollar bars** stay invariant to 2× price swings and share buybacks.
* **Imbalance-bar instability (`02a_bars`):** AFML omits EWMA bounds on $`\mathbb{E}_0[T]`$; unclipped tick imbalance bars suffer positive-feedback collapse to 1-tick bars on DOGE 2022-10. **Run bars** stay bounded.
* **Futures roll traps (§2.4.3, Snippets 2.2–2.3):** use *rolled* prices for PnL but *raw* prices for position sizing/capital; use ratio-rolled \$1 index (Snippet 2.3) when subtractive gaps turn prices negative.
* **CUSUM vs. Bollinger bands (§2.5.2.1, `02b_event_sampling`):** resetting $`S_t^\pm \to 0`$ prevents hover bursts; scale $`h_t = k\hat\sigma_t`$ so quiet days are not starved.

## Exercises & primary study path (Ch. 2)

*Ch. 2 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 2 Exercises:**
* **Ex 2.1 & 2.2:** Compare weekly count stability, serial correlation, variance-of-variances, and Jarque–Bera normality across tick, volume, dollar, and dollar-imbalance bars (`02a_bars`).
* **Ex 2.3:** Compute §2.4.2 PCA weights on a two-asset pair (e.g. DOGE/ETH), build the ETF-trick spread, and test ADF stationarity.
* **Ex 2.4 & 2.5:** Contrast 5% Bollinger breakouts vs. signed-return CUSUM and absolute-return CUSUM on event counts and heteroskedasticity (`02b_event_sampling`).

**Action loop:** run `01_data`, `02a_bars`, `02b_event_sampling` → implement `tick_rule`, `dollar_bars`, `cusum_filter`.

* **YouTube:** [Rolling WTI Crude Oil Futures (AFML §2.4.3…](https://youtu.be/uNgQ92EEOrQ) · [Rolling Henry Hub Natural Gas Futures (AFML…](https://youtu.be/9v2mM4OSR_A) · [Trading Dynamics: WTI Crude Oil vs. RBOB…](https://youtu.be/yS_Ja1V8xFo)
* **Slides:** [ORIE 5256 Lecture 3/10: Data Analysis](https://ssrn.com/abstract=3257419)

## Continue

* **Notebooks:** [`02a_bars`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/02a_bars.ipynb) · [`02b_event_sampling`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/02b_event_sampling.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch02-financial-data-structures.html)
* **Practise:** ask Claude Code *"teach me chapter 2"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 1](https://github.com/neeland/adv_fin_ml/wiki/Chapter-01-Financial-Machine-Learning-as-a-Distinct-Subject) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 3 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling)

---

Source: [`wiki/afml/src/ch02-financial-data-structures.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch02-financial-data-structures.md)
