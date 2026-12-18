[← Ch. 8](https://github.com/neeland/adv_fin_ml/wiki/Chapter-08-Feature-Importance) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 10 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-10-Bet-Sizing)

*Part 2 · Modelling · Chapter 9 Summary · Audible PDF pp. 79-85*

Tune hyperparameters strictly inside PurgedKFold using randomised log-uniform search, scoring with sample-weighted negative log-loss (or F1 for imbalanced meta-labels) — never raw accuracy.

> **LogU** scale-invariant prior · **−L[Y,P]** calibrated scoring · **6** chapter exercises

Sections: §9.1–9.4 · Snippets 9.1–9.4 · Notebooks: `09_hyperparameters` 🟡

## Purged randomised search, log-uniform priors & log-loss

*Ch. 9 · Core Theory & Equations · §9.1–9.4 · Snippets 9.1–9.4*

* **Purged tuning (`clfHyperFit`, Snippets 9.1, 9.3):** wrap `GridSearchCV` or `RandomizedSearchCV` around `PurgedKFold` (Ch. 7) with `sample_weight` and optional post-tuning bagging.
* **Log-Uniform distribution (§9.3.1, Snippet 9.4):** $`x \sim \mathrm{LogUniform}(a, b) \iff \log x \sim U[\log a, \log b]`$:

```math
F[x] = \frac{\log x - \log a}{\log b - \log a}, \qquad f[x] = \frac{1}{x \ln(b/a)} \quad (a \le x \le b).
```

* **Cross-entropy / negative log-loss (§9.4):**

```math
L[Y, P] = -\frac{1}{N}\sum_{n=0}^{N-1}\sum_{k=0}^{K-1} y_{n,k}\log p_{n,k}, \qquad \texttt{neg\_log\_loss} = -L[Y, P].
```

  Sample-weighted log-loss aligns directly with PnL ingredients: label = side, probability = bet size, sample weight = return magnitude.

## Uniform-grid traps, scoring pitfalls & sklearn workarounds

*Ch. 9 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 79-85*

* **Why uniform sampling fails on scale parameters (§9.3.1):** drawing `C` or `gamma` from $`U[0, 100]`$ puts **99% of draws above 1**, starving $`[0.01, 1]`$ despite equal sensitivity across orders of magnitude.
* **Why accuracy misleads (§9.4):** accuracy ignores confidence — treating a disastrous 99%-confident miss identically to a 51% coin-flip miss.
* **Meta-labelling exception (§9.4):** under severe class imbalance, predicting all `0`s inflates both `accuracy` and `neg_log_loss` with zero recall → use `scoring='f1'` (noting $`F_1`$ depends on which label is positive).
* **Sklearn traps (§9.2–9.4):** `Pipeline.fit()` rejects bare `sample_weight` (fix: `MyPipeline`, Snippet 9.2); `cross_val_score` drops weights in `neg_log_loss` (issue `#9144` → use Ch. 7 `cvScore`). Count **every** tuning trial toward DSR!

## Exercises & primary study path (Ch. 9)

*Ch. 9 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 9 Exercises:**
* **Ex 9.1 & 9.2:** Tune RBF SVC `(C, gamma)` on 10,000 synthetic rows via 10-fold $`5\times 5`$ grid search vs. 25-draw `logUniform(1e-2, 1e2)` randomised search under `neg_log_loss`.
* **Ex 9.3 & 9.4:** Compare in-sample Sharpe ratios from tuning with `neg_log_loss` versus `accuracy`.
* **Ex 9.5 & 9.6:** Why maximise $`-L[Y, P]`$ instead of $`+L[Y, P]`$, and when does accuracy fit a constant-bet-size strategy?

**Next build:** `notebooks/09_hyperparameters.py` (`log_uniform`, purged `RandomizedSearchCV`, calibration check).

* **Slides:** [ORIE 5256 Lecture 4/10: Modelling](https://ssrn.com/abstract=3257420) · [Overfitting: Causes and Solutions (2020)](https://ssrn.com/abstract=3544431)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch09-hyperparameter-tuning.html)
* **Practise:** ask Claude Code *"teach me chapter 9"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 8](https://github.com/neeland/adv_fin_ml/wiki/Chapter-08-Feature-Importance) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 10 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-10-Bet-Sizing)

---

Source: [`wiki/afml/src/ch09-hyperparameter-tuning.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch09-hyperparameter-tuning.md)
