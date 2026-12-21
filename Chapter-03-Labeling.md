[← Ch. 2](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 4 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights)

*Part 1 · Data Analysis · Chapter 3 Summary · Audible PDF pp. 26-34*

Replace path-blind fixed-horizon labels with volatility-scaled triple barriers, and decouple bet direction from bet sizing via meta-labelling.

> **8** barrier configs [pt,sl,t1] · **F1** precision/recall lever · **5** chapter exercises

Sections: §3.1–3.9 · Snippets 3.1–3.8 · Notebooks: `03_labelling` · `03x_bars_and_labels` ✅

## Triple-barrier exits & meta-labelling

*Ch. 3 · Core Theory & Equations · §3.1–3.9 · Snippets 3.1–3.8*

* **Why fixed-horizon fails (§3.2):** constant $`\tau`$ drifts across volatility regimes (collapsing quiet bars to `0`) and ignores intra-horizon stop-outs or margin calls.
* **Triple barrier (§3.3–3.5, Snippets 3.1–3.5):** dynamic volatility $`\sigma_{t_0}`$ (EWM std), horizontal rails $`+\pi\sigma_{t_0}`$ (`pt`), $`-\varsigma\sigma_{t_0}`$ (`sl`), and vertical expiry $`t_1^{\max}`$:

```math
t_1 = \min\!\big(t_{\text{pt}},\; t_{\text{sl}},\; t_1^{\max}\big), \qquad r_i = \frac{p_{t_1}}{p_{t_0}} - 1.
```

  Without a primary side, barriers must be **symmetric** ($`\pi = \varsigma`$); only with an exogenous side can barriers be asymmetric (e.g., `[1, 2, 1]` or `[0, 1, 1]`).
* **Meta-labelling (§3.6–3.8, Snippets 3.6–3.7):** given high-recall primary side $`s_i \in \{-1, +1\}`$, secondary ML learns binary $`y_i = \mathbf{1}[s_i r_i > 0]`$ to filter false positives, lift **precision & $`F_1`$**, and size bets (enabling the **Quantamental Way**).

## Pitfalls & 31-month empirical check (`03x`)

*Ch. 3 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 26-34*

* **Rare classes (§3.9, Snippet 3.8):** `dropLabels` removes classes below `minPct` while keeping $`\ge 2`$ classes; watch `sklearn` issue `#8566`.
* **Honest 31-month panel (`03x`, 10 bps taker fees):**

![03x · Net return per bet after 10 bps taker fees (31 symbol-months, 95% CI); 0; time + next bar; -9.49 bps; time + triple barrier; -6.59 bps; dollar + triple barrier; -8.52 bps; CUSUM + triple barrier; -9.08 bps](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/03x-net-return-per-bet-after-10-bps-taker-fees-31-symbol-mon-671706b7.png)

**Verdicts:** `ch03-cusum-triple-barrier-wins` ❌ not supported · `ch03-no-basis-for-deployment` ✅ supported (`cusum_tb − time_next = +0.41 [-3.23, +3.09]` bps). Better bars/labels structure the task cleanly, but basic bar features do not manufacture alpha.

## Exercises & primary study path (Ch. 3)

*Ch. 3 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 3 Exercises:**
* **Ex 3.1–3.3:** Run CUSUM + daily-vol triple barriers (`ptSl=[1,1]`), apply `dropLabels` (Snippet 3.8), and test labelling vertical-barrier touches as `0` vs. `sign(ret)`.
* **Ex 3.4 & 3.5:** Pair a trend-following MA primary (`ptSl=[1,2]`) and a Bollinger mean-reversion primary (`ptSl=[0,2]`) with a random-forest meta-labeller and compare precision, recall, and $`F_1`$ before vs. after.

**Action loop:** run `03_labelling` and `03x_bars_and_labels` → implement `triple_barrier` and `edge`.

* **YouTube:** [Meta-Labeling (2026)](https://youtu.be/XkchUyk6eOI)
* **Slides:** [ORIE 5256 Lecture 3/10: Data Analysis](https://ssrn.com/abstract=3257419)

## Continue

* **Notebooks:** [`03_labelling`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/03_labelling.ipynb) · [`03x_bars_and_labels`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/03x_bars_and_labels.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch03-labeling.html)
* **Practise:** ask Claude Code *"teach me chapter 3"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 2](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 4 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights)

---

Source: [`wiki/afml/src/ch03-labeling.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch03-labeling.md)
