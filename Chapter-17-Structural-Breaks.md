[← Ch. 16](https://github.com/neeland/adv_fin_ml/wiki/Chapter-16-Machine-Learning-Asset-Allocation) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 18 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features)

*Part 4 · Useful Financial Features · Chapter 17 Summary · Audible PDF pp. 156-166*

Regime shifts break static models and offer the richest alpha; detect mean shifts via CUSUM tests and explosive bubbles via backwards-expanding SADF, QADF, CADF, and martingale tests.

> **O(T³)** SADF compute wall · **4** book code snippets · **5** chapter exercises

Sections: §17.1–17.4 · Snippets 17.1–17.4 · Table 17.1 · Notebooks: `17_structural_breaks` 🟡

## CUSUM break tests, Chow DF, SADF & SMT

*Ch. 17 · Core Theory & Equations · §17.1–17.4 · Snippets 17.1–17.4 · Table 17.1*

* **CUSUM break tests (§17.3):** *Brown–Durbin–Evans* recursive OLS residuals ($`\omega_t`$); *Chu–Stinchcombe–White* levels test $`S_{n,t} = \frac{y_t - y_n}{\hat\sigma_t\sqrt{t-n}}`$ vs. $`c_\alpha = \sqrt{4.6 + \ln(t-n)}`$.
* **Chow-type DF (§17.4.1):** $`\Delta y_t = \delta y_{t-1}\mathbf{1}[t \ge \tau^* T] + \varepsilon_t`$; unknown break $`\text{SDFC} = \sup_{\tau^*} (\hat\delta/\hat\sigma_{\hat\delta})`$ (assumes a *single* break lasting to $`T`$).
* **SADF (§17.4.2, Snippets 17.1–17.4):** fit $`\Delta y_t = \alpha + \beta y_{t-1} + \sum_{l=1}^L \gamma_l \Delta y_{t-l} + \varepsilon_t`$ on **log-prices** over backwards-expanding windows $`t_0 \in [1, t-\tau]`$:

```math
\text{SADF}_t = \sup_{t_0 \in [1, t-\tau]} \left\{\frac{\hat\beta_{t_0, t}}{\hat\sigma_{\hat\beta_{t_0, t}}}\right\}, \qquad \text{SMT}_t = \sup_{t_0 \in [1, t-\tau]} \left\{\frac{|\hat\beta_{t_0, t}|}{\hat\sigma_{\hat\beta_{t_0, t}}\,(t - t_0)^\phi}\right\}.
```

  Steady ($`\beta < 0`$), Unit-root ($`\beta = 0`$), Explosive ($`\beta > 0`$). **QADF** ($`q`$-quantile) & **CADF** (tail mean) tame outlier spikes in $`\sup`$.

## Log-price necessity, outlier spikes & the O(T³) wall

*Ch. 17 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 156-166*

* **Raw vs. log prices (§17.4.2.1):** running ADF on raw prices injects heteroskedasticity when return vol is level-invariant; log-prices make scaling shift only the intercept.
* **Single-bubble blindness (§17.4.1):** periodically collapsing bubbles look stationary to single-break Chow DF tests — backwards-expanding SADF catches multiple bubbles in real time.
* **Outlier bias in $`\sup`$ (§17.4.2.4–5):** one bad timestamp print spikes $`\text{SADF}_t`$; QADF and CADF measure bulk tail shift vs. isolated outliers.
* **Compute wall (§17.4.2.2, Table 17.1):** $`\frac{1}{2}(T-\tau)(T-\tau+1)`$ regressions cost **~242 PFLOPs** across 356k E-mini dollar bars → directly motivates Ch. 20 `nestedParts` parallelisation!

> **Repo link (`05_fractional_differentiation`):** DOGEUSDT 2022-10's Twitter-takeover pump is an ideal real-world SADF testbed.

## Exercises & primary study path (Ch. 17)

*Ch. 17 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 17 Exercises:**
* **Ex 17.1:** Apply BDE and CSW CUSUM tests to dollar bars (e.g., DOGEUSDT 2022-10 pump).
* **Ex 17.2 & 17.3:** Compute SDFC, SADF, QADF, and CADF on dollar bars and classify Steady / Unit-Root / Explosive bars.
* **Ex 17.4 & 17.5:** Compare `SM-Poly1/2`, `SM-Exp`, and `SM-Power` across $`\phi \in \{0.5, 1\}`$, and check whether reciprocal prices $`\{y_t^{-1}\}`$ are needed to flag crashes.

**Next build:** `notebooks/17_structural_breaks.py` (`sadf`, `qadf`, `cadf` on DOGEUSDT 2022-10).

* **Slides:** [ORIE 5256 Lecture 8/10: Useful Financial…](https://ssrn.com/abstract=3270269)
* **Code:** [KCA_1.py.txt (Kinetic Component Analysis)](https://quantresearch.org/KCA_1.py.txt)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch17-structural-breaks.html)
* **Practise:** ask Claude Code *"teach me chapter 17"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 16](https://github.com/neeland/adv_fin_ml/wiki/Chapter-16-Machine-Learning-Asset-Allocation) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 18 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features)

---

Source: [`wiki/afml/src/ch17-structural-breaks.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch17-structural-breaks.md)
