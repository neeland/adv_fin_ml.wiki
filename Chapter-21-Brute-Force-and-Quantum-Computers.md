[← Ch. 20](https://github.com/neeland/adv_fin_ml/wiki/Chapter-20-Multiprocessing-and-Vectorization) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 22 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-22-High-Performance-Computational-Intelligence-and-Forecasting-Technologies)

*Part 5 · High-Performance Computing · Chapter 21 Summary · Audible PDF pp. 201-206*

Multi-horizon portfolio trajectories with non-continuous transaction costs and time-varying forecasts are non-convex and NP-hard — integer enumeration solves small instances and maps directly onto quantum annealers.

> **7** book code snippets · **|Ω|<sup>H</sup>** trajectory space size · **5** chapter exercises

Sections: §21.1–21.6 · Snippets 21.1–21.7 · Notebooks: Reference indexed (`book_index.yml`)

## Dynamic multi-horizon Sharpe & pigeonhole enumeration

*Ch. 21 · Core Theory & Equations · §21.1–21.6 · Snippets 21.1–21.7*

* **Global dynamic trajectory problem (§21.3–21.4):** over $`H`$ horizons with time-varying $`(\mu_h, V_h)`$ and non-continuous impact costs $`\tau_h[\omega] = \sum_n c_{n,h}\sqrt{|\omega_{n,h} - \omega_{n,h-1}|}`$:

```math
\max_{\omega \in \Phi}\; SR[\omega] = \frac{\sum_{h=1}^{H}\big(\omega_h'\mu_h - \tau_h[\omega]\big)}{\sqrt{\sum_{h=1}^{H}\omega_h' V_h \omega_h}}.
```

* **Why convex optimisers fail (§21.2–21.4):** three simultaneous violations — non-IID $`(\mu_h, V_h)`$, non-continuous path-dependent $`\tau_h[\omega]`$, and non-convex global Sharpe ratio.
* **Integer discretisation (§21.5, Snippets 21.1–21.3):** ordered allocations $`x_1 + \dots + x_N = K`$ give $`|p_{K,N}| = \binom{K+N-1}{N-1}`$ pigeonhole compositions (`pigeonHole`), signed across $`\{-1,1\}^N`$ into static set $`\Omega`$, and chained over $`H`$ horizons into $`|\Phi| = |\Omega|^H`$ trajectories (`dynOpt`) — zero matrix inversion!

## Myopic static trap, NP-hardness & quantum superposition

*Ch. 21 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 201-206*

* **Static myopic trap (§21.6, Snippets 21.4–21.7):** chaining local static Markowitz optima (`statOpt`) ignores cross-horizon turnover drag and underperforms the global dynamic trajectory (`dynOpt`).
* **Combinatorial explosion (§21.2, §21.5):** $`|\Phi| = |\Omega|^H`$ scales like the Travelling Salesman Problem — digital computers must inspect trajectories sequentially.
* **Quantum computing connection (§21.1–21.2):** qubits exploit linear superposition to represent combinatorial trajectory spaces simultaneously, motivating **Rosenberg et al. (2016)** solving dynamic trading trajectories on a **quantum annealer** without Garleanu & Pedersen's (2012) IID Gaussian assumptions.
* **Link to Ch. 16:** `rndMatWithRank` (Snippet 21.4) also demonstrates how rank-deficient covariance matrices drive Markowitz's curse.

## Exercises & primary study path (Ch. 21)

*Ch. 21 · Exercises & Primary Resources (quantresearch.org)*

**Selected AFML Chapter 21 Exercises:**
* **Ex 21.1:** Prove the ordered composition count $`|p_{K,N}| = \binom{K+N-1}{N-1}`$ via a pigeonhole / stars-and-bars argument.
* **Ex 21.2:** Generate fixed-rank random matrices (`rank = 1, 5, 10` on $`1000 \times 10`$) to inspect covariance eigenvalues and connect rank deficiency to Ch. 16.
* **Ex 21.3–21.5:** Benchmark `size=3` vs. `size=4`, estimate the largest problem solvable in 1 year after Ch. 20 parallelisation, and identify the (unrealistic) conditions where static myopic equals global dynamic optimality.

* **YouTube:** [Financial Quantum Computing (Exponential…](https://youtu.be/kU7vk9jmQC8)
* **Slides:** [ORIE 5256 Lecture 9/10: High-Performance…](https://ssrn.com/abstract=3270316)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch21-brute-force-quantum.html)
* **Practise:** ask Claude Code *"teach me chapter 21"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 20](https://github.com/neeland/adv_fin_ml/wiki/Chapter-20-Multiprocessing-and-Vectorization) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC) · [Ch. 22 →](https://github.com/neeland/adv_fin_ml/wiki/Chapter-22-High-Performance-Computational-Intelligence-and-Forecasting-Technologies)

---

Source: [`wiki/afml/src/ch21-brute-force-quantum.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch21-brute-force-quantum.md)
