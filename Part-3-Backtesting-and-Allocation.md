## Chapters in this part

* [Ch. 10 · Bet Sizing](https://github.com/neeland/adv_fin_ml/wiki/Chapter-10-Bet-Sizing)
* [Ch. 11 · The Dangers of Backtesting](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting)
* [Ch. 12 · Backtesting through Cross-Validation](https://github.com/neeland/adv_fin_ml/wiki/Chapter-12-Backtesting-through-Cross-Validation)
* [Ch. 13 · Backtesting on Synthetic Data](https://github.com/neeland/adv_fin_ml/wiki/Chapter-13-Backtesting-on-Synthetic-Data)
* [Ch. 14 · Backtest Statistics](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics)
* [Ch. 15 · Understanding Strategy Risk](https://github.com/neeland/adv_fin_ml/wiki/Chapter-15-Understanding-Strategy-Risk)
* [Ch. 16 · Machine Learning Asset Allocation](https://github.com/neeland/adv_fin_ml/wiki/Chapter-16-Machine-Learning-Asset-Allocation)

*adv_fin_ml · learning wiki · 4 of 6*

**Chapters 10–16** · Bet Sizing, Backtest Overfitting, CPCV/PBO, Synthetic OU Rules, the 2026 Sharpe Inference Standard, Strategy Risk, and HRP/NCO.

Frontier notebooks: `11x_leaky_oracle` · `14x_sharpe_inference` · Official scripts: `PSR.py`, `DSR.py`, `CSCV_1.py`, `OTR.py`, `HRP.py`

## Three ways to backtest — and how selection bias breaks them

*Chapters 10–13 · Bet Sizing, Seven Sins, CPCV & Synthetic Data · PDF pp. 86–119*

| Backtest paradigm | Method | Core limitation |
|---|---|---|
| **Walk-forward** | Single historical chronological path | Tests only 1 realised path; easily overfit via repeated trials |
| **Resampling / CPCV** (Ch. 12) | Combinatorial Purged CV across $`\binom{N}{k}`$ splits | Generates full Sharpe distribution & **PBO** (`CSCV_1.py`) |
| **Synthetic Monte Carlo** (Ch. 13) | Calibrate discrete OU process; find **OTR** mesh (`OTR.py`) | No historical peeking, but inherits model-specification assumptions |

* **Chapter 10 Bet Sizing (Snippets 10.1–10.4):** map calibrated probability $`p \to z = (p - 1/K)/\sqrt{p(1-p)} \to m = 2\Phi(z) - 1`$, average concurrent active bets, and discretise size steps to suppress turnover.
* **Chapter 11 & Bailey et al. (2014) MinBTL (`stats.min_btl`):** AFML §11.2 catalogues the Seven Sins & §11.6 derives CSCV/PBO; `min_btl` (from `quantresearch.org`) shows track-record length must grow faster than $`\ln N`$ trials.

## Overfitting tests do NOT catch look-ahead leakage

*Chapters 11–12 & 14 · Frontier 11x · Gençay (2026)*

DSR and PBO guard against **searching too many random trials** — never against **bugs in the code** (`delay=0`, one missing `.shift(1)`).

![11x · DSR & PBO across 31 symbol-months (leaky delay=0 passes 31/31!); 0; Honest winner (DSR); 0.0196; Gross winner (DSR); 0.406; Leaky oracle (DSR); 1; Leaky oracle (PBO); 0](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/11x-dsr-pbo-across-31-symbol-months-leaky-delay-0-passes-31-4ff98af5.png)

**Panel verdict (`11x`):** `ch11-leaky-oracle-passes` ✅ supported — the leaky oracle wins **31/31 (100%)** months with `DSR > 0.95` (min `0.9999`) and `PBO = 0.000`, yet delaying by 1 bar flips Sharpe from `1.05 [0.98, 1.10]` to `-0.12 [-0.14, -0.10]`. **Always run delay & future-perturbation code audits.**

## The 2026 Sharpe Ratio Inference Standard (`quantresearch.org`)

*Chapter 14 · Frontier 14x · López de Prado, Lipton & Zoonekynd (JPM 2026)*

Jointly non-Normal + AR(1) variance factor (`src/afml/stats.py`):

```math
v(\rho) = \frac{1+\rho}{1-\rho} - \frac{1+\rho+\rho^2}{1-\rho^2}\,\gamma_3\,\widehat{SR} + \frac{1+\rho^2}{1-\rho^2}\,\frac{\gamma_4 - 1}{4}\,\widehat{SR}^2
```

![14x · 5% false-alarm rate on zero-skill AR(1) crypto returns (31 symbol-months); 0; Naive Normal (ρ=0.5); 18.3%; AFML-2018 iid PSR (ρ=0.5); 18.2%; 2026 AR(1) PSR (ρ=0.5); 5.18%](https://raw.githubusercontent.com/wiki/neeland/adv_fin_ml/images/14x-5-false-alarm-rate-on-zero-skill-ar-1-crypto-returns-31-2aa539f5.png)

**Panel verdict (`14x`):** `ch14-sharpe-inference-pitfalls` ⚖️ mixed — AR(1) PSR fixes $`\rho=0.5`$ false alarms (`18.3% → 5.2%`), while on liquid crypto rules $`\hat\rho \approx 0.016`$ keeps single-test shift tiny (`0.0033`); **multiple testing ($`N_{\text{eff}} = 3.63`$ of 48) and Bayesian oFDR (`43.5%`, >50% in `16`/31 months!)** dominate.

## Strategy risk & escaping Markowitz's curse

*Chapters 15–16 · Strategy Risk & HRP/NCO · Audible PDF pp. 130–150*

**Chapter 15 · Strategy Risk (Snippets 15.1–15.5):**
* Asymmetric payouts ($`\pi_+, \pi_-`$) tie precision $`p`$ and bet frequency $`n`$ to target Sharpe $`\theta`$.
* Even with high precision, a small regime drop in $`p`$ can trigger strategy failure; model mixtures via `EF3M.py`.

**Chapter 16 · HRP & Post-AFML NCO (Snippets 16.1–16.5):**
* **Markowitz's curse:** inverting a noisy covariance matrix amplifies estimation errors along small eigenvalues.
* **HRP** (`HRP.py`): tree clustering → quasi-diagonalisation → recursive bisection (no matrix inversion).
* **2019–2025 `quantresearch.org` upgrades:** **NCO** (Nested Clustered Optimization) & analytical proof of HRP variance reduction (Antonov, Lipton & López de Prado, Risk 2025).

---

Source: [`wiki/afml/src/04-part3-backtesting.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/04-part3-backtesting.md)
