[← Ch. 3](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 5 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features)

*Part 1 · Data Analysis · Chapter 4 Summary · Audible PDF pp. 35-45*

Overlapping financial labels violate IID assumptions; weight by uniqueness and return attribution, decay by cumulative uniqueness, and sample with sequential bootstrap.

> **11** book code snippets · **0.6→0.7** AFML MC uniqueness lift · **7** chapter exercises

Sections: §4.1–4.8 · Snippets 4.1–4.11 · Notebooks: `04_sample_weights` · `04x_overlapping_returns` ✅

## Concurrency, uniqueness, sequential bootstrap & decay

*Ch. 4 · Core Theory & Equations · §4.1–4.8 · Snippets 4.1–4.11*

* **Concurrency & average uniqueness (§4.3–4.4, Snippets 4.1–4.2):** with indicator $`\mathbf{1}_{t,i} \in \{0,1\}`$,

```math
c_t = \sum_{i=1}^I \mathbf{1}_{t,i}, \qquad \bar u_i = \frac{1}{T_i}\sum_{t=t_{i,0}}^{t_{i,1}} \frac{1}{c_t} \in (0, 1].
```

* **Sequential bootstrap (§4.5, Snippets 4.3–4.5):** update draw probability $`\delta_j^{(m)} \propto \bar u_j^{(m)}`$ dynamically against already-drawn labels $`\varphi^{(m-1)}`$ to avoid oversampling overlaps (under $`K \ll I`$ blocks, standard bootstrap hits $`(1 - e^{-I/K})K`$).
* **Return attribution (§4.6, Snippet 4.10):** $`\tilde w_i = |\sum_t r_{t-1,t}/c_t|`$, normalised to $`\sum w_i = I`$.
* **Time decay (§4.7, Snippet 4.11):** linear $`d[x] = \max\{0, a+bx\}`$ over **cumulative uniqueness** $`x \in (0, \sum \bar u_i]`$; setting $`c \in (-1, 0)`$ zeroes the oldest $`|c|`$ share of unique info.

## Pitfalls & 31-month overlap inflation (`04x`)

*Ch. 4 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 35-45*

* **Safe `t1` usage (§4.4):** using `t1` in training weights is *not* look-ahead leakage (never used as features or at test time). **Neutral-label trap (§4.6):** return attribution breaks on `0` labels; drop them. Watch `sklearn` issue `#4324` on class weights (§4.8).

![04x · 5% test false-alarm rate on shuffled noise at look-back L = 48; 0; Overlapping (step=1); 73.9%; Disjoint (step=48); 4.48%; Uniqueness (t / √48); 1.81%](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/04x-5-test-false-alarm-rate-on-shuffled-noise-at-look-back-l-8ce3100b.png)

**Panel verdict (`04x`):** `ch04-overlap-inflates-momentum` ✅ supported — at $`L=48`$, real mean $`|t|`$ collapses from `3.65 [2.72, 4.52]` to `0.77 [0.57, 0.95]` (`|t| > 1.96` drops `61% → 6%`).

## Exercises & primary study path (Ch. 4)

*Ch. 4 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 4 Exercises:**
* **Ex 4.1 & 4.2:** Plot bar concurrency $`c_t`$ against EWM return volatility and measure the AR(1) serial correlation of average uniqueness $`\bar u_i`$.
* **Ex 4.3–4.5:** Compare RF OOB vs. unshuffled CV on low-uniqueness data, implement exponential time decay over cumulative uniqueness, and test balanced class weights on imbalanced meta-labels.
* **Ex 4.6 & 4.7:** Compute exact draw-3 sequential bootstrap probabilities $`\delta^{(3)}`$ by hand on the §4.5.3 toy matrix.

**Action loop:** run `04_sample_weights` and `04x_overlapping_returns` → implement `num_concurrent`, `average_uniqueness`, `sequential_bootstrap`.

* **Slides:** [ORIE 5256 Lecture 3/10: Data Analysis](https://ssrn.com/abstract=3257419)

## Continue

* **Notebooks:** [`04_sample_weights`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/04_sample_weights.ipynb) · [`04x_overlapping_returns`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/04x_overlapping_returns.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch04-sample-weights.html)
* **Practise:** ask Claude Code *"teach me chapter 4"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 3](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling) · [Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 5 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features)

---

Source: [`wiki/afml/src/ch04-sample-weights.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch04-sample-weights.md)
