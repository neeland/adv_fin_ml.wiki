## Chapters in this part

* [Ch. 6 · Ensemble Methods](https://github.com/neeland/adv_fin_ml/wiki/Chapter-06-Ensemble-Methods)
* [Ch. 7 · Cross-Validation in Finance](https://github.com/neeland/adv_fin_ml/wiki/Chapter-07-Cross-Validation-in-Finance)
* [Ch. 8 · Feature Importance](https://github.com/neeland/adv_fin_ml/wiki/Chapter-08-Feature-Importance)
* [Ch. 9 · Hyper-Parameter Tuning with Cross-Validation](https://github.com/neeland/adv_fin_ml/wiki/Chapter-09-Hyper-Parameter-Tuning-with-Cross-Validation)

*adv_fin_ml · learning wiki · 3 of 6*

**Chapters 6–9** · Correlated Ensembles, Purged K-Fold CV, Feature Importance (and Causal Factor Investing), and Leakage-Safe Hyper-Parameter Tuning.

Notebooks: `06_ensembles` · `07_purged_cv` · Planned: `08_feature_importance` · `09_hyperparameters`

## Why default random forests lie on overlapping labels

*Chapter 6 · Ensemble Methods · Audible PDF pp. 56–61*

For $`N`$ bagged learners with variance $`\bar\sigma^2`$ and average pairwise correlation $`\bar\rho`$:

```math
\mathbb{V}\!\left[\frac{1}{N}\sum_{i=1}^{N} \varphi_i\right] = \bar\sigma^2\!\left(\bar\rho + \frac{1 - \bar\rho}{N}\right) \xrightarrow{N\to\infty} \bar\rho\,\bar\sigma^2
```

| Failure mode | Mechanism | AFML Chapter 6 fix (`06_ensembles`, Snippet 6.2) |
|---|---|---|
| **Variance floor** | Overlapping labels make bags near-duplicates ($`\bar\rho \to 1`$) | Set `max_samples = u_bar` and `max_features = 1` |
| **OOB inflation** | Out-of-bag rows share return spans with in-bag neighbours | Never trust default OOB; validate with `PurgedKFold` |
| **Boosting overfit** | Boosting chases mislabelled noisy outliers | Prefer regularised bagging (`min_weight_fraction_leaf ≥ 0.05`) |

## Never shuffle — purge overlaps and embargo trailing windows

*Chapter 7 · Cross-Validation in Finance · Audible PDF pp. 62–67*

**Two-part boundary guard (`07_purged_cv`, Snippets 7.1–7.3):**
1. **Purge:** drop training label $`j`$ whenever $`[t_{j,0}, t_{j,1}] \cap [t_{\text{lo}}, t_{\text{hi}}] \neq \emptyset`$.
2. **Embargo:** drop training labels starting within fraction $`h`$ *after* each test fold to absorb trailing-feature look-backs.

**Sklearn bug caught in AFML Sec. 7.5 (Snippet 7.4):**
* `sklearn.model_selection.cross_val_score` passes `sample_weight` to `.fit()`, **not** to the test-fold scorer!
* `afml.cv.cv_score` weights both training and evaluation (`neg_log_loss` / `accuracy`).

> **Key takeaway (`07_purged_cv`):** Shuffled $`k`$-fold invents huge fake accuracy on 50-bar overlapping labels; chronological splits kill most of it, and purging + embargo makes the test defensible.

## Marcos's First Law, substitution effects, and causality

*Chapters 8–9 · Feature Importance & Tuning · Audible PDF pp. 68–85*

| Method | Scope | Strength | Blind spot |
|---|---|---|---|
| **MDI** (Snippet 8.2) | In-sample tree splits | Fast, built-in | Biased to high-cardinality features; **splits importance** across correlated copies |
| **MDA** (Snippet 8.3) | Out-of-sample purged CV | Measures real generalisation drop | Still diluted by **substitution effects** unless clustered |
| **SFI** (Snippet 8.4) | Single-feature OOS | Immune to substitution | Misses feature interactions |
| **Clustered FI / Causal** | Post-AFML (`quantresearch.org`) | Groups collinear copies; guards against **collider/confounder bias** | Requires explicit causal graph (López de Prado & Zoonekynd, JPM 2026) |

* **Chapter 9 tuning (Snippets 9.1–9.4):** wrap `PurgedKFold` in `RandomizedSearchCV` with **log-uniform priors**, optimise **`neg_log_loss`** (calibrated probabilities, not thresholded accuracy), and count every trial toward DSR!

---

Source: [`wiki/afml/src/03-part2-modelling.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/03-part2-modelling.md)
