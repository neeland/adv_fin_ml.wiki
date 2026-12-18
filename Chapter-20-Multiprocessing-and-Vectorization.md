[← Ch. 19](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 21 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-21-Brute-Force-and-Quantum-Computers)

*Part 5 · High-Performance Computing · Chapter 20 Summary · Audible PDF pp. 187-200*

Vectorise first in C/NumPy, defeat Python's GIL via multiprocessing over atoms and molecules, balance O(N²) loops with nested triangular partitions, and reduce large outputs on the fly.

> **14** book code snippets · **3** parallelism levels · **6** chapter exercises

Sections: §20.1–20.6 · Snippets 20.1–20.14 · Notebooks: `scripts/sweep.py` + `src/afml/` ✅

## Atoms, molecules, `nestedParts` & streaming reduction

*Ch. 20 · Core Theory & Equations · §20.1–20.6 · Snippets 20.1–20.14*

* **Three parallelism levels (§20.2–20.3):** (1) vectorised C/NumPy array ops (Snippets 20.1–20.2), (2) multi-core `multiprocessing` (defeating Python's GIL, which caps multithreading at 1 core), (3) multi-node HPC (Ch. 22).
* **Atoms & molecules (§20.4):** *atoms* = indivisible tasks; *molecules* = batches dispatched asynchronously via `mpPandasObj` (Snippets 20.7–20.10). Use `linParts` (Snippet 20.5) for equal-cost work.
* **Nested triangular partitions (`nestedParts`, §20.4.2, Snippet 20.6):** for $`O(N^2)`$ lower-triangular loops (SADF, covariance), equal-work row boundaries solve $`\frac{r_m(r_m+1)}{2} - \frac{r_{m-1}(r_{m-1}+1)}{2} = \frac{N(N+1)}{2M}`$:

```math
r_m = \frac{-1 + \sqrt{1 + 4\left(r_{m-1}^2 + r_{m-1} + \dfrac{N(N+1)}{M}\right)}}{2}.
```

* **On-the-fly reduction (`processJobsRedux`, Snippets 20.12–20.14):** stream-reduce worker outputs (e.g., out-of-core PCA $`P_M = \sum_b Z_b W_{b,M}`$) so RAM never overflows.

## Stragglers, Heisenbugs & pickle hooks

*Ch. 20 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 187-200*

* **Straggler imbalance (§20.4.2):** linear row splits on triangular tasks leave early cores idle while the last core runs alone; fix with `nestedParts` and `mpBatches > 1` (smaller molecules, front-loading heavy tasks).
* **Heisenbugs (§20.5 Note 1):** concurrency bugs change behaviour under a debugger → always validate logic with `numThreads = 1` (`processJobs_`, Snippet 20.8) before fanning out.
* **Unpicklable bound methods (§20.5.4, Snippet 20.11):** register custom `copyreg` pickle/unpickle hooks so Python `multiprocessing` can ship class methods.
* **Repo mapping:** `bars.dollar_bars` and `experiments.momentum_tstat` vectorise first with NumPy `cumsum`; 31-month sweeps fan out as symbol-month molecules via `scripts/sweep.py` + `gpu-swarm`.

## Exercises & primary study path (Ch. 20)

*Ch. 20 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 20 Exercises:**
* **Ex 20.1 & 20.2:** Benchmark un-vectorised vs. vectorised Cartesian products (`Snippets 20.1–20.2`) with `timeit` and list AFML algorithms that benefit directly.
* **Ex 20.3 & 20.4:** Modify double-barrier search (`Snippet 20.4`) to use two-nested triangular molecules and benchmark speedups.
* **Ex 20.5 & 20.6:** Refactor barrier search with `mpPandasObj` and extend `mpPandasObj` for `upperTriang=True` partitions.

**Repo practice:** vectorise `afml.weights.sequential_bootstrap` (exercise in `04_sample_weights`) and inspect `scripts/sweep.py`.

* **Slides:** [ORIE 5256 Lecture 9/10: High-Performance…](https://ssrn.com/abstract=3270316)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch20-multiprocessing-vectorization.html)
* **Practise:** ask Claude Code *"teach me chapter 20"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 19](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 21 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-21-Brute-Force-and-Quantum-Computers)

---

Source: [`wiki/afml/src/ch20-multiprocessing-vectorization.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch20-multiprocessing-vectorization.md)
