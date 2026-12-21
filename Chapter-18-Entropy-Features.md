[← Ch. 17](https://github.com/neeland/adv_fin_ml/wiki/Chapter-17-Structural-Breaks) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 19 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features)

*Part 4 · Useful Financial Features · Chapter 18 Summary · Audible PDF pp. 167-179*

Shannon, plug-in, and Kontoyiannis Lempel–Ziv entropy quantify market efficiency, adverse selection, and portfolio concentration — and reveal that fine-scale tape order disappears within 256 trades.

> **4** book code snippets · **3** encoding schemes (§18.5) · **31/31** decay confirmed (18x)

Sections: §18.1–18.8 · Snippets 18.1–18.4 · Notebooks: `18x_entropy_of_the_tape` ✅ · `18_entropy` 🟡

## Plug-in, Kontoyiannis LZ, encodings & Gaussian benchmark

*Ch. 18 · Core Theory & Equations · §18.1–18.8 · Snippets 18.1–18.4*

* **Plug-in MLE (§18.3, Snippet 18.1):** $`\widehat{\mathbb{H}}_w = -\frac{1}{w}\sum_{y\in\mathcal{A}^w}\hat p_w(y)\log_2\hat p_w(y) = 1 - \frac{1}{w}D_{\mathbb{KL}}(\hat p_w \| \mathrm{Unif})`$; subtract from 20 shuffles to cancel finite-sample bias and drift (`afml.entropy.predictability`).
* **Kontoyiannis LZ (§18.4, Snippets 18.3–18.4):** using longest prior match $`L_i^n`$, Doeblin-free reciprocal form:

```math
\tilde H_{n,k} = \frac{1}{k}\sum_{i=1}^k \frac{\log_2 n}{L_i^n}, \qquad \text{optimal window: } N \approx n + (\log_2 n)^2.
```

* **Encodings (§18.5):** *binary* (signs), *quantile* (in-sample uniform codes → higher mean entropy), *sigma* (fixed $`\sigma`$ bins → lower mean, spikes on rare extremes).
* **Gaussian differential entropy (§18.6):** $`H = \frac{1}{2}\ln(2\pi e\sigma^2) \approx 1.42`$ nats (note nats vs. discrete bits!). **Meucci concentration (§18.8.3):** $`H_{\text{conc}} = 1 - \frac{1}{N}\exp(-\sum_i \theta_i \ln\theta_i)`$ on PCA risk shares.

## Kontoyiannis caveats & 31-month empirical check (`18x`)

*Ch. 18 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 167-179*

* **Three Kontoyiannis traps (§18.4):** (1) short strings are non-monotonic; (2) expanding mode needs **even** length $`N`$; (3) trailing bits can become invisible → reverse string `konto(msg[::-1])`. **Adverse selection (§18.8.4):** high VPIN $`|OI_\tau|`$ hurts market makers only when order flow is *high-entropy* (unpredictable).

![18x · Shuffle-corrected predictability (bits/symbol) by transaction-time aggregation; 0; k = 1 trade; 0.0789; k = 4 trades; 0.0136; k = 16 trades; 0.0011; k = 64 trades; 0.000173; k = 256 trades; 0.00017](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/18x-shuffle-corrected-predictability-bits-symbol-by-transact-86b50eed.png)

**Panel verdict (`18x`):** `ch18-randomness-grows-with-aggregation` ✅ supported (`pred_1 − pred_256 = +0.0787 [+0.0519, +0.1119]` bits/symbol, **31/31 > 0**; 17/31 bid–ask bounce vs. 14/31 sweeps).

## Exercises & primary study path (Ch. 18)

*Ch. 18 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 18 Exercises:**
* **Ex 18.1 & 18.2:** Compare plug-in vs. Kontoyiannis ($`n=100`$) across binary, 10-letter quantile, and $`1\sigma`$ encodings on dollar bars, plus consecutive sign-agreement blocks.
* **Ex 18.3 & 18.4:** Benchmark 1,000 $`\mathcal{N}(0, 1)`$ draws vs. AR(1) $`y_t = 0.5y_{t-1} + x_t`$ in 8 quantiles under plug-in vs. Kontoyiannis ($`n=10, 100`$).
* **Ex 18.5:** Compute Meucci portfolio entropy across uniform vs. unequal PC risk-share schedules.

**Action loop:** run `notebooks/18x_entropy_of_the_tape.ipynb` → implement `block_entropy` and Kontoyiannis `konto(msg[::-1])`.

* **Slides:** [ORIE 5256 Lecture 8/10: Useful Financial…](https://ssrn.com/abstract=3270269) · [Statistical Association…](https://ssrn.com/abstract=3512994)

## Continue

* **Notebooks:** [`18x_entropy_of_the_tape`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/18x_entropy_of_the_tape.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch18-entropy-features.html)
* **Practise:** ask Claude Code *"teach me chapter 18"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 17](https://github.com/neeland/adv_fin_ml/wiki/Chapter-17-Structural-Breaks) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 19 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features)

---

Source: [`wiki/afml/src/ch18-entropy-features.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch18-entropy-features.md)
