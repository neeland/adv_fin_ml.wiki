[← Ch. 7](https://github.com/neeland/adv_fin_ml/wiki/Chapter-07-Cross-Validation-in-Finance) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 9 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-09-Hyper-Parameter-Tuning-with-Cross-Validation)

*Part 2 · Modelling · Chapter 8 Summary · Audible PDF pp. 68-78*

Marcos's First Law: backtesting is not a research tool — out-of-sample feature importance (MDA, SFI, PCA-orthogonal checks, and stacking) is.

> **Law 1** Snippet 8.1 · **3** FI families (MDI/MDA/SFI) · **5** chapter exercises

Sections: §8.1–8.6 · Snippets 8.1–8.10 · Notebooks: `08_feature_importance` 🟡

## MDI, MDA, SFI, PCA orthogonality & stacking

*Ch. 8 · Core Theory & Equations · §8.1–8.6 · Snippets 8.1–8.10*

| Method | Scope | Formula / mechanism | Blind spot |
|---|---|---|---|
| **MDI (§8.3.1, 8.2)** | In-sample, trees only | Mean impurity drop ($`\sum_j \text{MDI}_j = 1`$, noise $`\approx 1/N`$) | High-cardinality bias; splits credit across copies; flags pure noise |
| **MDA (§8.3.2, 8.3)** | OOS purged CV | $`\text{MDA}_j = \frac{s_0 - s_j}{s_{\max} - s_j}`$ after permuting col $`j`$ | Correlated copies can drive *both* features near zero |
| **SFI (§8.4.1, 8.4)** | OOS purged CV | Fit classifier on each single feature alone | Immune to substitution, but misses **joint / hierarchical interactions** |
| **PCA + Weighted $`\tau`$ (§8.4.2, 8.5–6)** | Orthogonalised $`P=ZW`$ | `scipy.stats.weightedtau` between FI on $`P`$ and $`\text{pcRank}^{-1}`$ | Removes *linear* substitution; high $`\tau`$ (~0.81) corroborates non-overfit |

* **Parallelised vs. Stacked FI (§8.5):** vertically stacking standardised cross-instrument datasets $`(\tilde X_i, y_i)`$ pools statistical power and avoids cross-asset rank dampening.

## Substitution effects, masking & Marcos's First Law

*Ch. 8 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 68-78*

> **Marcos's First Law (Snippet 8.1):** *"Backtesting is not a research tool. Feature importance is."* Running ~20 backtest trials already guarantees a 5% false positive.

* **Substitution effects (ML multicollinearity):** redundant copies dilute MDI and can make MDA assign near-zero importance to *both* true drivers.
* **MDI masking trap (§8.3.1):** always set `max_features = int(1)` so every predictor gets split opportunities, and replace exact `0`s with `np.nan` before averaging across trees (`0` means *not sampled*, not *unimportant*).
* **Post-AFML upgrade (`quantresearch.org`):** **Clustered Feature Importance** (MDA over correlated clusters) and **Causal Factor Investing** (guarding against collider/confounder bias).

## Exercises & primary study path (Ch. 8)

*Ch. 8 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 8 Exercises:**
* **Ex 8.1–8.3:** Compare MDI, MDA, and SFI agreement on PCA-orthogonalised features $`\dot X`$, test substitution on the union $`[X, \dot X]`$, and drop top-ranked features to measure rank stability.
* **Ex 8.4 & 8.5:** Contrast parallelised vs. stacked FI across 10 subsets, and rerun MDI without `max_features = int(1)` to observe masking directly.

**Next build:** `notebooks/08_feature_importance.py` (`afml.importance`: MDI, MDA, SFI, PCA weighted-$`\tau`$ check).

* **YouTube:** [Causal Factor Investing (2026)](https://youtu.be/1J5GKfcedE0) · [Causality in Factor Investing (with Vincent…](https://youtu.be/NHQ0Q30fAP4) · [Can AI Help Discover Causality in Finance?…](https://youtu.be/OxvFM6oBTMA)
* **Slides:** [ORIE 5256 Lecture 4/10: Modelling](https://ssrn.com/abstract=3257420) · [Clustered Feature Importance (2020)](https://ssrn.com/abstract=3517595) · [Interpretable Machine Learning: Shapley…](https://ssrn.com/abstract=3637020)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch08-feature-importance.html)
* **Practise:** ask Claude Code *"teach me chapter 8"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 7](https://github.com/neeland/adv_fin_ml/wiki/Chapter-07-Cross-Validation-in-Finance) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 9 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-09-Hyper-Parameter-Tuning-with-Cross-Validation)

---

Source: [`wiki/afml/src/ch08-feature-importance.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch08-feature-importance.md)
