[Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 2 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures)

*Preamble · Chapter 1 Summary · Audible PDF pp. 11-12*

Financial ML projects fail primarily from organisational silos (the Sisyphus paradigm), not algorithms — replace lone-wolf quants with a specialised research factory.

> **6** assembly-line stations · **10** core pitfalls (Table 1.2) · **8** chapter exercises

Sections: §1.1–1.6 · Tables 1.1–1.2 · Notebooks: `01_data` ✅

## Sisyphus silos vs. the Meta-Strategy assembly line

*Ch. 1 · Core Theory & Equations · §1.1–1.6 · Tables 1.1–1.2*

AFML §1.2–1.3 separates specialised stations so researchers do not overfit a single backtest:

| Station (§1.3.1) | Responsibility | Repo notebooks |
|---|---|---|
| **Data curators (§1.3.1.1)** | Audit, clean, and structure tick/bar/alternative feeds | `01_data`, `02a_bars`, `02b_event_sampling` |
| **Feature analysts (§1.3.1.2)** | Reusable signal library (labels, weights, FFD, importance) | `03`, `04`, `05`, `08` |
| **Strategists (§1.3.1.3)** | White-box economic theories explaining *who loses and why* | `06`, `07`, `09`, `10` |
| **Backtesters (§1.3.1.4)** | Track trial count & PBO/DSR; report *only* to management | `11x`, `14x`, `11–15` |
| **Deployment & oversight (§1.3.1.5–6)** | HPC scaling & concave lifecycle (*cursus honorum*) | `16–19`, `18x`, `19x`, Ch. 20–22 |

* **Macroscopic vs. microscopic alpha:** simple econometric regressions mined out macroscopic gold; ML extracts abundant microscopic alpha — then strategists form testable economic theories.

## Ten common pitfalls & governance rules (Table 1.2)

*Ch. 1 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 11-12*

* **Why silos fail (§1.2.1):** putting 50 PhDs in isolated silos guarantees either crowded low-Sharpe factors or selection-biased false positives; even 5 winners cannot carry 50 salaries.
* **Backtest overfitting as finance's "P vs. NP" (§1.6):** short series, low SNR, and no controlled lab make flexible ML hazardous; knowingly overfitting is scientific fraud (§1.3.2.6).
* **Concave allocation lifecycle (§1.3.1.6):** Embargo → Paper trading → Graduation (small size) → Re-allocation (grow with live proof) → Decommission as alpha decays.
* **Quantamental centaur (§1.1, §1.6):** human + ML beats either alone; ML discovers non-linear features ("Kepler") to guide white-box theory ("Newton").

> **Repo link (`01_data`):** We begin at Station 1 (Data Curators), auditing 9.7M Binance DOGE/USDT perpetual trades and discovering an entire missing day (`2022-10-29`) and ~25% shared-millisecond timestamps.

## Exercises & primary study path (Ch. 1)

*Ch. 1 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 1 Exercises:**
* **Ex 1.2 & 1.7:** Why is an independently replicated journal strategy with annualised Sharpe $`> 2`$ at 95% confidence still likely a false discovery, and how does separating backtesters from researchers fix it?
* **Ex 1.5 & 1.6:** Contrast classical linear econometrics with ML, and address the paradox of dismissing ML as a "black box" while trusting discretionary PMs.
* **Ex 1.1 & 1.8:** Examine cultural obstacles in discretionary-to-quantamental transitions and how auditable algorithms reduce advisor conflicts of interest.

**Action loop:** run `notebooks/01_data.ipynb` → verify `my_tick_rule` → ask *"quiz me on chapter 1"*.

* **YouTube:** [Advances in Financial Machine Learning…](https://youtu.be/LvYEBUTEGS8) · [Cornell ORIE 5256 Course Introduction (2020)](https://youtu.be/UQSWzkqLp0U) · [The 7 Reasons Most Machine Learning Funds…](https://youtu.be/BRUlSm4gdQ4)
* **Slides:** [ORIE 5256 Lecture 1/10: The Pitfalls of…](https://ssrn.com/abstract=3270329) · [ORIE 5256 Lecture 2/10: Financial…](https://ssrn.com/abstract=3257415) · [ORIE 5256 Lecture 10/10: The 7 Reasons Most…](https://ssrn.com/abstract=3447398)

## Continue

* **Notebooks:** [`01_data`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/01_data.ipynb)
* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch01-financial-ml.html)
* **Practise:** ask Claude Code *"teach me chapter 1"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[Part 1 · Data analysis](https://github.com/neeland/adv_fin_ml/wiki/Part-1-Data-Analysis) · [Ch. 2 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures)

---

Source: [`wiki/afml/src/ch01-financial-ml.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch01-financial-ml.md)
