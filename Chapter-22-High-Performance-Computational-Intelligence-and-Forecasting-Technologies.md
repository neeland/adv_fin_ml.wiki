[← Ch. 21](https://github.com/neeland/adv_fin_ml/wiki/Chapter-21-Brute-Force-and-Quantum-Computers) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC)

*Part 5 · High-Performance Computing · Chapter 22 Summary · Audible PDF pp. 207-218*

Guest chapter (LBNL/NERSC): bare-metal HPC software (MPI, HDF5, in-situ ADIOS) cuts Flash Crash VPIN/HHI analysis from hours to seconds and avoids 2–10× cloud virtualisation slowdowns.

> **234×** 512-core MPI speedup · **720×** C++/HDF5 VPIN speedup · **2–10×** cloud VM slowdown

Sections: §22.1–22.8 (Wu &amp; Simon, LBNL) · Notebooks: `scripts/sweep.py` (`gpu-swarm`) ✅

## HPC vs. commercial cloud & the MPI / HDF5 / ADIOS triad

*Ch. 22 · Core Theory & Equations · §22.1–22.8 (Wu &amp; Simon, LBNL)*

* **Flash Crash catalyst (§22.1–22.2):** SEC/CFTC took **5 months** to analyse ~20 TB from May 6, 2010; DOE/NERSC HPC routinely processes hundreds of TB in minutes.
* **HPC vs. Cloud (§22.3–22.4):** cloud optimises throughput across independent objects with distributed node storage & **virtualised** networking (running coupled scientific codes **2–10× slower**, up to 53×, and costing **1.5–7× more** TCO in Magellan/NAS studies); HPC uses bare-metal InfiniBand + concentrated parallel storage for low-latency coupled streams.
* **Core HPC software triad (§22.5):**
  1. **MPI (§22.5.1):** portable point-to-point & collective inter-node messaging (MPICH).
  2. **HDF5 (§22.5.2):** compressed, indexed multi-dimensional binary arrays (beats ASCII I/O by **21×**).
  3. **In-Situ Processing (§22.5.3):** ADIOS + ICEE analyse/filter streams *in-flight* to bypass slow disk growth (<5%/yr vs. 2×/18 mo CPU).

## CIFT financial & scientific benchmarks (§22.6)

*Ch. 22 · Pitfalls, Benchmarks & Evidence · Audible PDF pp. 207-218*

| Case study (§22.6) | Key engineering & empirical result |
|---|---|
| **Flash Crash VPIN & HHI (§22.6.4)** | Serial HDF5 cut ASCII runtime **21×** (3.5 hr → 604 s); 512-core MPI reached **2.58 s** (**234×** speedup); HDF5 indexing added **3.7×** |
| **Global VPIN calibration (§22.6.5)** | 67 mo × 100 futures: C++/HDF5 cut 18 min → **1.5 s** (**720×**); global tuning cut false alarms **20% → 7%** (<1% on rates/index) |
| **Non-uniform FFT on ticks (§22.6.6)** | Irregular natural-gas ticks exposed daily (`366/yr`), weekly (`52/yr`), and **>10× once-per-minute (`527,040/yr`) TWAP spikes** in second 1 |
| **Cross-domain CIFT (§22.6.1–3)** | Supernovae (11 hr), fusion blobs (ms/step), smart-meter peaks (white-box LTAP beat recursive GTB error drift) |

## Applied synthesis drills & repo workflow (Ch. 22)

*Ch. 22 · Exercises & Primary Resources (quantresearch.org)*

*(Note: AFML Chapter 22 ends at §22.8 Acknowledgments with no numbered book exercises; practical drills derived from §22.4–22.6:)*
1. **Binary vs. ASCII I/O (§22.5.2, §22.6.4):** Benchmark Parquet/HDF5 against gzipped CSV on `DOGEUSDT 2022-10` (9.7M ticks) and measure read latency and disk footprint.
2. **Non-uniform FFT for TWAP detection (§22.6.6):** Apply a Lomb–Scargle periodogram / NUFFT to irregular Binance trade timestamps and test for once-per-minute (`1/60 Hz`) and 8-hour funding periodicities.
3. **Distributed sweeps in `adv_fin_ml`:** Inspect `scripts/sweep.py` (`gpu-swarm` resumable work queue across free local/Kaggle workers) — the modern lightweight analogue of CIFT's batch orchestration.

* **YouTube:** [The Microstructure of the Flash Crash…](https://youtu.be/IngpJ18AhWU)
* **Slides:** [ORIE 5256 Lecture 9/10: High-Performance…](https://ssrn.com/abstract=3270316)

## Continue

* **Slides:** [this chapter as a deck](https://neeland.github.io/adv_fin_ml/ch22-hpc-forecasting.html)
* **Practise:** ask Claude Code *"teach me chapter 22"* ([how](https://github.com/neeland/adv_fin_ml/wiki/Learning-with-an-Agent))

[← Ch. 21](https://github.com/neeland/adv_fin_ml/wiki/Chapter-21-Brute-Force-and-Quantum-Computers) · [Parts 4 & 5 · Features and HPC](https://github.com/neeland/adv_fin_ml/wiki/Parts-4-and-5-Features-and-HPC)

---

Source: [`wiki/afml/src/ch22-hpc-forecasting.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/ch22-hpc-forecasting.md)
