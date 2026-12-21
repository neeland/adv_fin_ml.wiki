## Chapters in this part

* [Ch. 17 · Structural Breaks](https://github.com/neeland/adv_fin_ml/wiki/Chapter-17-Structural-Breaks)
* [Ch. 18 · Entropy Features](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features)
* [Ch. 19 · Microstructural Features](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features)
* [Ch. 20 · Multiprocessing and Vectorization](https://github.com/neeland/adv_fin_ml/wiki/Chapter-20-Multiprocessing-and-Vectorization)
* [Ch. 21 · Brute Force and Quantum Computers](https://github.com/neeland/adv_fin_ml/wiki/Chapter-21-Brute-Force-and-Quantum-Computers)
* [Ch. 22 · High-Performance Computational Intelligence and Forecasting Technologies](https://github.com/neeland/adv_fin_ml/wiki/Chapter-22-High-Performance-Computational-Intelligence-and-Forecasting-Technologies)

*adv_fin_ml · learning wiki · 5 of 6*

**Chapters 17–22** · Structural Breaks (SADF), Entropy Features, Three Generations of Microstructure, and High-Performance Computing.

Frontier notebooks: `18x_entropy_of_the_tape` · `19x_order_flow_memory` · Distributed sweeps: `scripts/sweep.py` + `gpu-swarm`

## Detecting explosive regimes before models break

*Chapter 17 · Structural Breaks · Audible PDF pp. 156–166*

* **Problem:** Standard regressions assume stable parameters, yet DOGE 2022-10 doubles in 72 hours.
* **CUSUM & Chow-type tests:** detect mean/slope shifts once a candidate break date is tested.
* **SADF / GSADF (Snippets 17.1–17.4):** compute the supremum of backward-expanding Augmented Dickey–Fuller statistics to catch **explosive bubbles** ($`\delta > 0`$ in $`\Delta y_t = \alpha + \beta y_{t-1} + \dots`$) in real time.

> **Connection to Chapter 5:** Notebook `05_fractional_differentiation` warned that a single ADF statistic can be fooled across a structural break — SADF tracks the break directly.

## The tape is predictable trade by trade — and random by 256 trades

*Chapter 18 · Entropy Features · Audible PDF pp. 167–179 · Frontier 18x*

* **Plug-in entropy** (Snippet 18.1) is biased downward in small samples; subtract from 20 shuffled copies at equal symbol length (`afml.entropy.predictability`).

![18x · Shuffle-corrected predictability (bits/symbol) by transaction-time aggregation; 0; k = 1 trade; 0.0789; k = 4 trades; 0.0136; k = 16 trades; 0.0011; k = 64 trades; 0.000173; k = 256 trades; 0.00017](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/18x-shuffle-corrected-predictability-bits-symbol-by-transact-86b50eed.png)

**Panel verdict (`18x`):** `ch18-randomness-grows-with-aggregation` ✅ supported — `pred_1 − pred_256 = +0.0787 [+0.0519, +0.1119]` bits/symbol (**31/31 > 0**, rank corr `-0.89`). Microstructure splits **17/31 bid–ask bounce** (SOL `flip_1 = 0.80`) vs **14/31 sweeps** (BONK `0.39`).

## Order-flow memory: dollars vs trade counts

*Chapter 19 · Microstructural Features · Audible PDF pp. 180–186 · Frontier 19x*

* **Three generations:** (1) Tick rule, Roll, Corwin–Schultz (Snippets 19.1–19.2); (2) Kyle's $`\lambda`$, Amihud's $`\lambda`$, Hasbrouck's $`\lambda`$ (as *t*-values); (3) PIN, **VPIN** (`VPIN.pdf`), order-splitting persistence (§19.6.5), and microstructural info $`\varphi_\tau`$.

![19x · Order-flow H0 and unified scaling predictions (31 symbol-months, 95% CI); 0; Signed dollars H0; 0.633; Signed trade count H0; 0.827; Volume H (measured); 0.114; Vol H (measured); 0.0931; Vol H (2·H0 − 1.5 pred); -0.235](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/19x-order-flow-h0-and-unified-scaling-predictions-31-symbol-06b55dcc.png)

**Panel verdict (`19x`):** `ch19-flow-persistence` ❌ not supported — dollar flow IS persistent (**30/31**), yet whale bursts pull `H0` down to `0.633 [0.602, 0.670]` (vs `H0_count = 0.827`), turning $`2H_0 - 1.5`$ negative (`-0.235` vs measured `0.093`). Volume scaling $`H_0 - 0.5`$ matches within CI!

## From `mpPandasObj` to `gpu-swarm`

*Chapters 20–22 · HPC & Distributed Sweeps · Audible PDF pp. 187–218*

| AFML Part 5 concept | Book snippets | Modern equivalent in `adv_fin_ml` |
|---|---|---|
| **Vectorise first** (Ch. 20.2) | Snippets 20.1–20.2 | NumPy cumulative sums (`bars.dollar_bars`, `momentum_tstat`, `scipy.signal.lfilter`) |
| **Atoms & molecules** (Ch. 20.4–20.5) | Snippets 20.5–20.13 (`linParts`, `nestedParts`) | Symbol-month work items in `research/panel.csv` (31 items) |
| **Cluster / remote execution** (Ch. 22) | HPC recipes | `scripts/sweep.py` + `gpu-swarm` (free local workers or Kaggle; resumable queue) |
| **Quantum / combinatorial** (Ch. 21) | Snippets 21.1–21.7 | Dynamic integer trajectory optimisation (reference indexed in `book_index.yml`) |

---

Source: [`wiki/afml/src/05-part4-features-and-hpc.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/05-part4-features-and-hpc.md)
