## Chapters in this part

* [Ch. 1 · Financial Machine Learning as a Distinct Subject](https://github.com/neeland/adv_fin_ml/wiki/Chapter-01-Financial-Machine-Learning-as-a-Distinct-Subject)
* [Ch. 2 · Financial Data Structures](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures)
* [Ch. 3 · Labeling](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling)
* [Ch. 4 · Sample Weights](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights)
* [Ch. 5 · Fractionally Differentiated Features](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features)

*adv_fin_ml · learning wiki · 2 of 6*

**Chapters 2–5** · Bars, CUSUM Event Sampling, Triple-Barrier & Meta-Labelling, Sample Weights, and Fractional Differentiation.

Notebooks: `01_data` · `02a_bars` · `02b_event_sampling` · `03_labelling` · `04_sample_weights` · `05_fractional_differentiation` · Frontier: `03x`, `04x`, `05x`

## Audit first, sample by information, trigger on moves

*Chapter 2 · Financial Data Structures · Audible PDF pp. 13–25*

**Standard vs Information Bars (`02a_bars`):**
* **Time bars** oversample dead hours, undersample bursts.
* **Dollar bars** ($`\sum p_t v_t \ge D`$) stay invariant when price doubles.
* **Imbalance bars** ($`|\sum b_t w_t| \ge \mathbb{E}_0[T]|\mathbb{E}_0[b_t w_t]|`$) suffer **EWMA threshold feedback** — unclipped, they collapse to 1-tick bars on DOGE 2022-10. **Run bars** stay bounded.

**Symmetric CUSUM Filter (`02b_event_sampling`, Snippet 2.4):**

```math
S^+_t = \max(0, S^+_{t-1} + r_t), \quad S^-_t = \min(0, S^-_{t-1} + r_t)
```

* Fires when $`S^+_t > h_t`$ or $`S^-_t < -h_t`$, then resets to $`0`$.
* Unlike Bollinger bands, hovering never triggers duplicate events.
* Scale $`h_t = k\hat\sigma_t`$ so quiet weeks are not starved.

> **Real-data trap (`01_data`):** 29 Oct 2022 is missing from DOGEUSDT 2022-10, ~25% of trades share a millisecond, and 7 panel files had an embedded CSV header row (`data.standardise`).

## Triple-barrier & meta-labelling — honest 31-month test

*Chapter 3 · Labelling · Audible PDF pp. 26–34 · Frontier 03x*

* **Triple barrier** (Snippets 3.1–3.5): first touch of profit-take ($`\pi\sigma`$), stop-loss ($`-\varsigma\sigma`$), or vertical expiry ($`t_1`$) — eliminates fixed-horizon regime drift.
* **Meta-labelling** (Snippets 3.6–3.7): secondary classifier learns *whether* to bet and *size* given primary side.

![03x · Net return per bet after 10 bps taker fees (31 symbol-months, 95% CI); 0; time + next bar; -9.49 bps; time + triple barrier; -6.59 bps; dollar + triple barrier; -8.52 bps; CUSUM + triple barrier; -9.08 bps](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/03x-net-return-per-bet-after-10-bps-taker-fees-31-symbol-mon-671706b7.png)

**Panel verdicts (`03x`):** `ch03-cusum-triple-barrier-wins` ❌ not supported · `ch03-no-basis-for-deployment` ✅ supported. Better bars and labels structure the task cleanly, yet basic bar features never clear 10 bps taker fees (`cusum_tb − time_next = +0.41 bps [-3.23, +3.09]`).

## Overlapping labels manufacture false momentum

*Chapter 4 · Sample Weights · Audible PDF pp. 35–45 · Frontier 04x*

* **Concurrency** $`c_t = \sum_i \mathbf{1}_{t,i}`$ and **average uniqueness** $`\bar u_i = \frac{1}{T_i}\sum_t 1/c_t`$ measure true independent sample size ($`\sum \bar u_i \ll N`$).
* **Sequential bootstrap** (Snippets 4.3–4.5) down-weights redundant draws; **return attribution** (4.10) & **cumulative-uniqueness time decay** (4.11) weight economic impact.

![04x · 5% test false-alarm rate on shuffled noise at look-back L = 48; 0; Overlapping (step=1); 73.9%; Disjoint (step=48); 4.48%; Uniqueness (t / √48); 1.81%](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/04x-5-test-false-alarm-rate-on-shuffled-noise-at-look-back-l-8ce3100b.png)

**Panel verdict (`04x`):** `ch04-overlap-inflates-momentum` ✅ supported — at $`L=48`$, real mean $`|t|`$ drops from `3.65 [2.72, 4.52]` to `0.77 [0.57, 0.95]` (`|t| > 1.96` plunges from `61%` to `6%`).

## Stationarity without amnesia — and rough-volatility error

*Chapter 5 · Fractional Differentiation · Audible PDF pp. 46–56 · Frontier 05x*

* **FFD** (Snippets 5.1–5.4): $`(1-B)^d = \sum w_k B^k`$ with $`w_k = -w_{k-1}\frac{d-k+1}{k}`$, truncated at $`|w_k| < \tau`$. Pick smallest $`d^* < 1`$ passing 5% ADF while keeping high correlation with $`\log p_t`$.
* **Frontier `05x` (Cont & Das 2024):** does $`\log RV_t = \log\sigma_t^2 + \varepsilon_t`$ make *smooth* volatility ($`H = 0.5`$) look rough?

![05x · Hurst exponent H: smooth OU twin vs real 5-min realised variance (31 months); 0; Twin: true spot (OU); 0.486; Twin: realised (30 rets); 0.113; Real crypto data (RV); 0.0931](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/05x-hurst-exponent-h-smooth-ou-twin-vs-real-5-min-realised-v-1336956e.png)

**Panel verdict (`05x`):** `ch05-roughness-is-an-artefact` ⚖️ mixed — estimation error creates nearly all apparent roughness (`H_realised = 0.113 [0.105, 0.121]`, 31/31 `< 0.4`), while real data is slightly rougher still (`data − twin = -0.020 [-0.031, -0.007]`).

---

Source: [`wiki/afml/src/02-part1-data-analysis.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/02-part1-data-analysis.md)
