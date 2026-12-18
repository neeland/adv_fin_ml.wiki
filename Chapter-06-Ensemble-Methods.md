[← Ch. 5](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 7 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-07-Cross-Validation-in-Finance)

*Part 2 · Modelling · Chapter 6 Summary · Audible PDF pp. 56-61*

Overlapping financial labels correlate trees and inflate random-forest OOB accuracy; cap bag draws to average uniqueness, enforce split diversity, and favour bagging over boosting.

> **3** error sources (§6.2) · **5** RF remedies (§6.4) · **5** chapter exercises

Sections: §6.1–6.7 · Snippets 6.1–6.2 · Notebooks: `06_ensembles` ✅

## Bias–variance, correlated bagging & Condorcet accuracy

*Ch. 6 · Core Theory & Equations · §6.1–6.7 · Snippets 6.1–6.2*

* **Error decomposition (§6.2):** $`\mathbb{E}[(y - \hat f)^2] = \text{Bias}^2 + \text{Variance} + \sigma_\varepsilon^2`$.
* **Variance floor under overlap (§6.3.1, Fig. 6.1):** for $`N`$ bagged learners with variance $`\bar\sigma^2`$ and average pairwise correlation $`\bar\rho`$:

```math
\mathbb{V}\!\left[\frac{1}{N}\sum_{i=1}^{N}\varphi_i\right] = \bar\sigma^2\!\left(\bar\rho + \frac{1 - \bar\rho}{N}\right) \xrightarrow{N\to\infty} \bar\rho\,\bar\sigma^2.
```

* **Condorcet Jury Theorem (§6.3.2, Snippet 6.1):** for $`N`$ independent $`k`$-class classifiers of accuracy $`p`$,

```math
\mathbb{P}\!\left[X > \frac{N}{k}\right] = 1 - \sum_{i=0}^{\lfloor N/k \rfloor}\binom{N}{i}p^i(1-p)^{N-i}.
```

  Ensemble accuracy beats $`p`$ whenever $`p > 1/k`$ and $`N > p(1-p)(p-1/k)^{-2}`$; bagging cures **variance**, never bias ($`p < 1/k`$).

## OOB inflation, 5 RF fixes & bagging vs. boosting

*Ch. 6 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 56-61*

* **Two overlap failures (§6.3.3):** overlapping rows push $`\bar\rho \to 1`$ (killing variance reduction) and leak across in-bag / out-of-bag sets (**inflating OOB accuracy**). Also watch `sklearn` issue `#8933` on non-sequential OOB labels.
* **Five RF fixes (§6.4, Snippet 6.2):** (1) reduce `max_features`; (2) early stop via `min_weight_fraction_leaf = 0.05`; (3) `BaggingClassifier(DecisionTreeClassifier)` with `max_samples = u_bar`; (4) `BaggingClassifier(RF(n_estimators=1, bootstrap=False))` with `max_samples = u_bar`; (5) Ch. 4 sequential bootstrap + **PCA feature rotation** for shallower axis-aligned splits.
* **Bagging vs. boosting (§6.5–6.6):** boosting chases noisy financial outliers into overfitting; finance's low SNR favours parallel **bagging** — which also scales $`O(n^3)`$ learners like SVMs (§6.7).

> **Repo check (`06_ensembles`):** On 50-bar overlapping DOGE labels, default RF OOB accuracy overshoots purged CV dramatically; `max_samples = u_bar` + leaf regularisation collapses the gap.

## Exercises & primary study path (Ch. 6)

*Ch. 6 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 6 Exercises:**
* **Ex 6.1 & 6.2:** Why does bagging sample *with* replacement, and on low-uniqueness labels does bagging overfit or merely lose effectiveness?
* **Ex 6.3 & 6.4:** Configure `BaggingClassifier` to replicate a Random Forest (Snippet 6.2) and analyse how tree count interacts with feature count and sample size.
* **Ex 6.5:** Compare default RF OOB accuracy directly against shuffled stratified $`k`$-fold CV (`07_purged_cv`).

**Action loop:** run `notebooks/06_ensembles.ipynb` → measure tree correlation $`\bar\rho`$ and compare boosting (`HistGradientBoostingClassifier`).

* **YouTube:** [Robust Cross-Section Studies in the…](https://youtu.be/vCsGzS9k0HI) · [Three Quant Lessons from COVID-19 (2020)](https://youtu.be/zQ_rL6DjWEU)
* **Slides:** [ORIE 5256 Lecture 4/10: Modelling](https://ssrn.com/abstract=3257420) · [Three Machine Learning Solutions to the…](https://ssrn.com/abstract=3588594)

## Continue

* **Notebooks:** [`06_ensembles`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/06_ensembles.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch06-ensemble-methods.html)
* **Practise:** ask Claude Code *"teach me chapter 6"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 5](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features) · [Part 2 · Modelling](https://github.com/neeland/adv_fin_ml/wiki/Part-2-Modelling) · [Ch. 7 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-07-Cross-Validation-in-Finance)

---

Source: [`wiki/afml/src/ch06-ensemble-methods.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch06-ensemble-methods.md)
