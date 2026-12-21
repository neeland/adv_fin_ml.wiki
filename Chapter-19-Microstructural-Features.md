[← Ch. 18](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 20 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-20-Multiprocessing-and-Vectorization)

*Part 4 · Useful Financial Features · Chapter 19 Summary · Audible PDF pp. 180-186*

Three generations of microstructure features — price spreads, strategic impact lambdas (as t-values), and sequential VPIN/order-flow toxicity — decode institutional footprints hidden in the tape.

> **3** feature generations · **4** predatory HFT types · **30/31** persistent flow (19x)

Sections: §19.1–19.7 · Snippets 19.1–19.2 · Notebooks: `19x_order_flow_memory` ✅ · `19_microstructure` 🟡

## Three generations of microstructure features

*Ch. 19 · Core Theory & Equations · §19.1–19.7 · Snippets 19.1–19.2*

* **1st Gen — Price sequences (§19.3):** Tick rule (+ 5 transforms: Kalman $`\mathbb{E}_t[b_{t+1}]`$, breaks, entropy, runs, FFD of $`\sum b_t`$); **Roll spread** $`c = \sqrt{\max(0, -\mathrm{Cov}[\Delta p_t, \Delta p_{t-1}])}`$; Parkinson/Beckers High–Low vol; **Corwin–Schultz spread & Becker–Parkinson vol** (Snippets 19.1–19.2, vital in OTC/bond markets).
* **2nd Gen — Strategic trade (§19.4, use regression *t-values*, not raw $`\hat\lambda`$!):**

```math
\text{Kyle: } \Delta p_t = \lambda(b_t V_t) + \varepsilon_t \;\Big(\lambda = \tfrac{1}{2}\sqrt{\Sigma_0/\sigma_u^2}\Big), \quad \text{Amihud: } |\Delta\ln\tilde p_\tau| \propto \sum p_t V_t, \quad \text{Hasbrouck: } \Delta\ln\tilde p_\tau \propto \sum b_t\sqrt{p_t V_t}.
```

* **3rd Gen — Sequential trade & footprints (§19.5–19.7):** EKOP **PIN**, volume-bar **VPIN** $`= \frac{1}{nV}\sum |V_\tau^B - V_\tau^S|`$, GUI round sizes, 4 predatory HFT types, TWAP first-5s spikes, and **microstructural info** $`\varphi_\tau = F[-L_\tau]`$.

## Order-splitting persistence & 31-month check (`19x`)

*Ch. 19 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 180-186*

AFML §19.6.5 (Toth et al. 2011) notes sub-hour order-flow memory comes from **order splitting**, not herding. Testing Muhle-Karbe et al. (2026) ($`H_0 \approx 3/4`$) on exact Binance aggressor sides:

![19x · Order-flow H0 and unified scaling predictions (31 symbol-months, 95% CI); 0; Signed dollars H0; 0.633; Signed trade count H0; 0.827; Volume H (measured); 0.114; Vol H (measured); 0.0931; Vol H (2·H0 − 1.5 pred); -0.235](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/19x-order-flow-h0-and-unified-scaling-predictions-31-symbol-06b55dcc.png)

**Panel verdict (`19x`):** `ch19-flow-persistence` ❌ not supported — dollar flow is persistent (**30/31**), yet whale bursts pull `H0 = 0.633 [0.602, 0.670]` (vs. `H0_count = 0.827`), flipping $`2H_0 - 1.5`$ negative (`-0.235` vs. `0.093`); volume scaling $`H_0 - 0.5`$ matches!

## Exercises & primary study path (Ch. 19)

*Ch. 19 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 19 Exercises:**
* **Ex 19.1–19.4:** Benchmark tick rule against true aggressor side (`01_data`), fit Roll spread, compare Parkinson/Beckers High–Low vol vs. close-to-close std, and compute Corwin–Schultz spread (`Snippet 19.1`).
* **Ex 19.5–19.8:** Estimate Kyle, Hasbrouck, and Amihud $`\lambda`$ ($`t`$-values) on dollar bars, and compute volume-bar VPIN across a volatility event (DOGE Oct 2022 pump).
* **Ex 19.9–19.12:** KS-test order-size shifts and TWAP first-5s minute spikes, and test lag-1 serial correlation of signed volume (`19x`).

**Action loop:** run `notebooks/19x_order_flow_memory.ipynb` → implement `structure_function` and compare `side="true"` vs. `tick_rule`.

* **YouTube:** [Optimal Execution Horizon (2026)](https://youtu.be/GtmYvs2G6K8) · [The Microstructure of the Flash Crash…](https://youtu.be/IngpJ18AhWU) · [The VPIN Flow Toxicity Metric and Liquidity…](https://youtu.be/0vPMZXGHMpc)
* **Slides:** [ORIE 5256 Lecture 8/10: Useful Financial…](https://ssrn.com/abstract=3270269) · [Market Microstructure in the Age of Machine…](https://ssrn.com/abstract=3193702)
* **Code:** [OEH.py.txt (Optimal Execution Horizon)](https://quantresearch.org/OEH.py.txt)

## Continue

* **Notebooks:** [`19x_order_flow_memory`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/19x_order_flow_memory.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch19-microstructural-features.html)
* **Practise:** ask Claude Code *"teach me chapter 19"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 18](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 20 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-20-Multiprocessing-and-Vectorization)

---

Source: [`wiki/afml/src/ch19-microstructural-features.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch19-microstructural-features.md)
