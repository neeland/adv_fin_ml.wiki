[← Ch. 6](https://github.com/neeland/adv_fin_ml/wiki/Chapter-06-Ensemble-Methods) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 8 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-08-Feature-Importance)

*Part 2 · Modelling · Chapter 7 Summary · Audible PDF pp. 62-67*

Shuffled k-fold CV leaks overlapping labels across train and test; purge overlapping spans, apply an asymmetric post-test embargo, and fix sklearn's sample-weight scoring bug.

> **2** CV failure modes (§7.3) · **2** sklearn bugs (§7.5) · **5** chapter exercises

Sections: §7.1–7.5 · Snippets 7.1–7.4 · Notebooks: `07_purged_cv` ✅

## Purging, asymmetric embargo & `PurgedKFold`

*Ch. 7 · Core Theory & Equations · §7.1–7.5 · Snippets 7.1–7.4*

* **Two ways financial CV fails (§7.3):** (1) *train/test leakage* when features and labels are **jointly** overlapping ($`X_i \approx X_j`$ AND $`Y_i \approx Y_j`$ — overlapping features alone do not leak if $`Y`$ is independent); (2) *repeated test reuse* causing selection bias (Ch. 11–14).
* **Purge condition (§7.4.1, Snippet 7.1):** for test fold spanning $`[t_{\text{lo}}, t_{\text{hi}}]`$, drop every training row $`j`$ with overlapping span:

```math
[t_{j,0}, t_{j,1}] \cap [t_{\text{lo}}, t_{\text{hi}}] \neq \emptyset \;\Longleftrightarrow\; (t_{j,0} \le t_{\text{hi}}) \land (t_{j,1} \ge t_{\text{lo}}).
```

* **Post-test embargo (§7.4.2, Snippet 7.2):** drop training rows in $`[t_{\text{hi}}, t_{\text{hi}} + h]`$ (typically $`h \approx 0.01 T`$). **Asymmetric:** never needed *before* the test fold because pre-test rows ending before $`t_{\text{lo}}`$ use zero test data.

## The k → T diagnostic & two sklearn bugs (§7.5)

*Ch. 7 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 62-67*

* **$`k \to T`$ leakage diagnostic (§7.4.1–7.4.2):** if leakage remains, CV accuracy keeps climbing as $`k \to T`$ (more leaky fold edges); under valid purging + embargo, score rises with $`k`$ then **plateaus** past $`k^*`$.
* **Two scikit-learn bugs (AFML §7.5, Snippet 7.4 `cvScore`):**
  1. `scikit-learn/issues/9144`: `cross_val_score` forwards `sample_weight` to `.fit()` but silently **drops** it when calling the test-fold metric (`log_loss`, `accuracy_score`).
  2. `scikit-learn/issues/6231`: `log_loss` breaks whenever a test fold omits a class unless `labels=clf.classes_` is passed explicitly.
* **Dual defence (§7.3):** pair `PurgedKFold` with regularisation (`max_samples = u_bar`) so models cannot exploit residual boundary correlations.

> **Repo check (`07_purged_cv`):** On identical 50-bar DOGE labels, shuffled 5-fold CV invents a huge accuracy illusion; chronological splits remove most of it and purging + 2% embargo closes the boundaries.

## Exercises & primary study path (Ch. 7)

*Ch. 7 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 7 Exercises:**
* **Ex 7.1–7.3:** Explain why shuffling works on i.i.d. data yet breaks financial CV, and compare 10-fold shuffled, unshuffled, and purged + 1% embargo CV on the same Ch. 3 dataset.
* **Ex 7.4 & 7.5:** Identify the second CV failure mode (selection bias) and explain why running 1,000 configurations breaks even a 3-way train/validation/test split (`11x`, `14x`).

**Action loop:** run `notebooks/07_purged_cv.ipynb` → implement `PurgedKFold.split` → run the $`k \to T`$ sweep.

* **Slides:** [ORIE 5256 Lecture 4/10: Modelling](https://ssrn.com/abstract=3257420) · [Overfitting: Causes and Solutions (2020)](https://ssrn.com/abstract=3544431)

## Continue

* **Notebooks:** [`07_purged_cv`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/07_purged_cv.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch07-cross-validation.html)
* **Exercise:** [bug hunt](https://github.com/neeland/adv_fin_ml/wiki/Bug-Hunts)
* **Practise:** ask Claude Code *"teach me chapter 7"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 6](https://github.com/neeland/adv_fin_ml/wiki/Chapter-06-Ensemble-Methods) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 8 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-08-Feature-Importance)

---

Source: [`wiki/afml/src/ch07-cross-validation.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch07-cross-validation.md)
