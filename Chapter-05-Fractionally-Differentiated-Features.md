[← Ch. 4](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 6 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-06-Ensemble-Methods)

*Part 1 · Data Analysis · Chapter 5 Summary · Audible PDF pp. 46-56*

Integer differencing (d = 1) buys stationarity at the cost of complete memory loss; Fixed-Width Window Fracdiff (FFD) finds the minimum real d* < 1 passing ADF while preserving level memory.

> **(1−B)<sup>d</sup>** binomial operator · **&lt; 0.6** all 87 futures (Table 5.1) · **6** chapter exercises

Sections: §5.1–5.7 · Snippets 5.1–5.4 · Table 5.1 · Notebooks: `05_fractional_differentiation` · `05x_rough_volatility` ✅

## Binomial weights & Fixed-Width Window Fracdiff (FFD)

*Ch. 5 · Core Theory & Equations · §5.1–5.7 · Snippets 5.1–5.4 · Table 5.1*

* **Stationarity vs. memory dilemma (§5.2–5.3):** prices ($`d=0`$) have memory but drift; returns ($`d=1`$) are stationary but memoryless (possibly biasing academic finance toward EMH). Cointegration is scarce and fragile (§5.7).
* **Weight recursion (§5.4, Snippet 5.1):**

```math
(1 - B)^d = \sum_{k=0}^{\infty} w_k B^k, \qquad w_0 = 1, \qquad w_k = -w_{k-1}\frac{d - k + 1}{k}.
```

  For $`d \in (0, 1)`$, $`-1 < w_k < 0\;\forall k \ge 1`$ and $`w_k \to 0^-`$ algebraically; for $`d \in (1, 2)`$, $`w_1 < -1`$ and $`w_k > 0\;\forall k \ge 2`$.
* **FFD (§5.5.2, Snippet 5.3):** drop lags once $`|w_k| < \tau`$ (e.g., $`10^{-5}`$) so one constant causal kernel runs at every bar $`t \ge K-1`$ — eliminating the **negative drift** of expanding-window fracdiff (§5.5.1, Snippet 5.2).

## Benchmarks, ADF caveats & rough volatility (`05x`)

*Ch. 5 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 46-56*

* **AFML Table 5.1 benchmark (§5.6):** across 87 global futures, $`d=1`$ over-differentiates *every contract*; E-mini S&P 500 passes 5% ADF (`-2.8623`) at **$`d^* \approx 0.35`$** with **0.995 correlation** to log-prices (vs. `0.03` for $`d=1`$).
* **Measurement-error caveat (`05x`, Cont & Das 2024):** additive noise in $`\log RV_t`$ makes smooth OU volatility ($`H=0.5`$) look rough ($`d_{\text{mem}} = H - \tfrac{1}{2} \approx -0.4`$):

![05x · Hurst exponent H: smooth OU twin vs real 5-min realised variance (31 months); 0; Twin: true spot (OU); 0.486; Twin: realised (30 rets); 0.113; Real crypto data (RV); 0.0931](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/05x-hurst-exponent-h-smooth-ou-twin-vs-real-5-min-realised-v-1336956e.png)

**Panel verdict (`05x`):** `ch05-roughness-is-an-artefact` ⚖️ mixed (`H_realised = 0.113 [0.105, 0.121]`, `data − twin = -0.020 [-0.031, -0.007]`).

## Exercises & primary study path (Ch. 5)

*Ch. 5 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 5 Exercises:**
* **Ex 5.1–5.3:** Test ADF on over-differentiated IID noise, build a shifted cumulative sinusoid, and compare sinusoidal $`R^2`$ preserved by FFD($`d^*`$) vs. $`d = 1`$.
* **Ex 5.4:** Test `fracDiff_FFD(fracDiff_FFD(series, d), -d)` and explain why truncation $`\tau > 0`$ breaks exact inversion.
* **Ex 5.5 & 5.6:** Test FFD($`d^*`$) for Engle–Granger cointegration and Jarque–Bera normality (memory retains skew/kurtosis), then feed FFD($`d^*`$) into the Ch. 2–4 pipeline.

**Action loop:** run `05_fractional_differentiation` and `05x_rough_volatility` → implement `ffd_weights`, `frac_diff_ffd`, `hurst`.

* **Slides:** [ORIE 5256 Lecture 3/10: Data Analysis](https://ssrn.com/abstract=3257419)

## Continue

* **Notebooks:** [`05_fractional_differentiation`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/05_fractional_differentiation.ipynb) · [`05x_rough_volatility`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/05x_rough_volatility.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch05-fractional-differentiation.html)
* **Practise:** ask Claude Code *"teach me chapter 5"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 4](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 6 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-06-Ensemble-Methods)

---

Source: [`wiki/afml/src/ch05-fractional-differentiation.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch05-fractional-differentiation.md)
