*adv_fin_ml · learning wiki · 6 of 6*

Every claim tested against a **pre-committed decision rule** on 31 Binance perpetual symbol-months, plus curated `quantresearch.org`, GitHub, and Hugging Face resources.

> **4** supported · **2** mixed · **2** not supported · **22** quantresearch chapters

## All 9 quote-verified claims (`research/claims.yml`)

*Empirical Scoreboard · 31 Symbol-Months · 6 Symbols · 23 Calendar Months*

| Ch. | Notebook | Claim tested | Verdict |
|---|---|---|---|
| Ch. 2 | `exercise` | In intrinsic time, directional changes settle at 1 - 1/e of all events. | 🟡 not run |
| Ch. 3 | `03x_bars_and_labels` | CUSUM sampling with triple-barrier labels beats time bars with next-bar… | ❌ not supported |
| Ch. 3 | `03x_bars_and_labels` | Whatever the bar type, the classifier barely beats the majority class… | ✅ supported |
| Ch. 4 | `04x_overlapping_returns` | Overlapping returns manufacture momentum signals; with disjoint returns… | ✅ supported |
| Ch. 5 | `05x_rough_volatility` | Realised volatility looks rough even when the true volatility is not. | ⚖️ mixed |
| Ch. 11 | `11x_leaky_oracle` | Overfitting tests do not catch look-ahead leakage. | ✅ supported |
| Ch. 14 | `14x_sharpe_inference` | Assuming i.i.d. Normal returns biases Sharpe ratio inference; jointly… | ⚖️ mixed |
| Ch. 18 | `18x_entropy_of_the_tape` | The tape is predictable trade by trade and looks random once aggregated. | ✅ supported |
| Ch. 19 | `19x_order_flow_memory` | Signed order flow is persistent with H0 near 3/4, and that one number… | ❌ not supported |

Verdicts apply to this 31-symbol-month crypto perpetual panel only (95% calendar-month cluster bootstrap CIs). See `docs/frontier.md`.

## Key GitHub repositories for AFML practice

*Verified Open-Source Ecosystem · docs/ecosystem.md*

| Repository | Ch. | Role |
|---|---|---|
| [`lopezdeprado/FDR-in-Finance`](https://github.com/lopezdeprado/FDR-in-Finance) | 11, 14 | Official Marcos López de Prado (2026) repo: identification failure… |
| [`BlackArbsCEO/Adv_Fin_ML_Exercises`](https://github.com/BlackArbsCEO/Adv_Fin_ML_Exercises) | 02-19 | Community exercise notebooks & snippet reference (bars, labels… |
| [`jjakimoto/finance_ml`](https://github.com/jjakimoto/finance_ml) | 02-19 | Clean Python library porting AFML & ML for Asset Managers utilities |
| [`hudson-and-thames/mlfinlab`](https://github.com/hudson-and-thames/mlfinlab) | 02-19 | Historical open-source AFML package (archived/commercialized later… |
| [`skfolio/skfolio`](https://github.com/skfolio/skfolio) | 07, 12, 16 | Actively maintained scikit-learn portfolio optimization: HRP, HERC… |
| [`robertmartin8/PyPortfolioOpt`](https://github.com/robertmartin8/PyPortfolioOpt) | 16 | Classical + HRP portfolio allocation by Robert Martin (author of… |
| [`dcajasn/Riskfolio-Lib`](https://github.com/dcajasn/Riskfolio-Lib) | 16 | Convex, HRP, HERC, NCO, tail-risk and factor-model portfolio… |
| [`microsoft/qlib`](https://github.com/microsoft/qlib) | 01-16 | End-to-end AI quantitative research platform (factor workflows… |
| [`stefan-jansen/machine-learning-for-trading`](https://github.com/stefan-jansen/machine-learning-for-trading) | 01-19 | Comprehensive Python ML-for-trading notebooks (3rd ed.)… |
| [`nautechsystems/nautilus_trader`](https://github.com/nautechsystems/nautilus_trader) | 11, 19, 20 | Production-grade Rust/Python event-driven backtesting & live… |

Plus time-series & financial foundation model repos: `shiyu-coder/Kronos`, `amazon-science/chronos-forecasting`, `google-research/timesfm`.

## High-frequency datasets & foundation models

*Verified Open-Source Ecosystem · Hugging Face Hub*

| Hugging Face dataset | AFML Ch. | Granularity |
|---|---|---|
| [`Obliviongt/binance-futures-aggtrades`](https://huggingface.co/datasets/Obliviongt/binance-futures-aggtrades) | 01-19 (default) | Tick-level aggTrades (exact aggressor side) |
| [`cryptohftdata/binance-futures-top10`](https://huggingface.co/datasets/cryptohftdata/binance-futures-top10) | 01, 02, 18, 19 | High-frequency L1/L2 futures data |
| [`predict-quant/binance-future-orderbook`](https://huggingface.co/datasets/predict-quant/binance-future-orderbook) | 18, 19 | Order book snapshots |
| [`Torch-Trade/btcusdt_perp_bookticker_features_1m_05_2023_to_03_2024`](https://huggingface.co/datasets/Torch-Trade/btcusdt_perp_bookticker_features_1m_05_2023_to_03_2024) | 08, 19 | 1-minute book-ticker features |
| [`tradecatlabs/binance-futures-ohlcv-2018-2026`](https://huggingface.co/datasets/tradecatlabs/binance-futures-ohlcv-2018-2026) | 11, 14, 16, 17 | Multi-year OHLCV (2018-2026) |
| [`commanderzee/1s-crypto-data`](https://huggingface.co/datasets/commanderzee/1s-crypto-data) | 05x, 17, 19 | 1-second bars |

**Hugging Face checkpoints (`docs/ecosystem.md`):** `NeoQuasar/Kronos-base`, `amazon/chronos-bolt-base`, `google/timesfm-2.0-500m-pytorch`, `Salesforce/moirai-1.1-R-base`, `ProsusAI/finbert`.

## How to turn this wiki into mastery

*Active Learning Loop · Jane Street socratic-tutor + quantresearch.org*

1. **Refresh the frontier:** `uv run python scripts/research.py` (pulls new arXiv + OpenAlex papers, verifies quotes, regenerates `frontier.md`, `quantresearch.md`, `ecosystem.md`).
2. **Watch / skim the primary source:** follow chapter links in `docs/quantresearch.md` (Cornell ORIE 5256 slides + 2026 videos) alongside your Audible companion PDF.
3. **Implement & predict:** run notebooks `00`–`07` and `03x`–`19x` (predict first, write `✏️ Your turn`, verify with `check(...)`).
4. **Test your understanding:** ask *"teach me chapter N"* — `socratic-tutor` diagnoses gaps and updates `docs/mastery.md` only on demonstrated performance.

## Every claim in full

The decision rule was written before the sweep ran. A verdict covers this repo's data only, not the paper.

### Ch. 2 · In intrinsic time, directional changes settle at 1 - 1/e of all events.

**Verdict:** 🟡 not run · [paper](https://arxiv.org/abs/2511.14408) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-02-Financial-Data-Structures)

> the proportion of directional changes to total events stabilizes near $`1 - 1/e = 0.632`$

* **Decision rule:** Yours to write. Extend notebook 02's CUSUM filter to count reversals and continuations.

### Ch. 3 · CUSUM sampling with triple-barrier labels beats time bars with next-bar labels, and makes money after costs.

**Verdict:** ❌ not supported · [paper](https://doi.org/10.1186/s40854-025-00866-w) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling) · [`03x_bars_and_labels`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/03x_bars_and_labels.ipynb)

> CUSUM-filtered data with Triple Barrier labeling outperforms traditional time bars and next-bar prediction, achieving consistently positive trading performance even after accounting for transaction costs

* **Decision rule:** Supported if both intervals are above zero: net return per bet of the CUSUM arm, and its net return minus that of time bars with next-bar labels. Mixed if only one is.
* **Finding:** Across 31 symbol-months (23 calendar months), CUSUM + triple barrier nets -9.08 bps per bet (95% CI [-12.75, -6.35], positive in 5/31) and beats time bars + next-bar by only +0.41 bps ([-3.23, +3.09]). Neither interval is above zero; here we use a 200-tree random forest on basic bar features under purged 5-fold CV and 10 bps round-trip taker fees, rather than deep networks.

### Ch. 3 · Whatever the bar type, the classifier barely beats the majority class and is not tradable.

**Verdict:** ✅ supported · [paper](https://doi.org/10.1080/23322039.2026.2749158) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-03-Labeling) · [`03x_bars_and_labels`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/03x_bars_and_labels.ipynb)

> These findings provide no basis for deployment.

* **Decision rule:** Supported if no arm's net return per bet has an interval above zero.
* **Finding:** Every arm's 95% CI for net return per bet sits strictly below zero: time+next -9.49 bps ([-9.74, -9.20]), time+TB -6.59 bps ([-9.62, -3.06]), dollar+TB -8.52 bps ([-11.57, -5.96]), and CUSUM+TB -9.08 bps ([-12.75, -6.35]). Mean accuracy edge over the training majority class is at most 1.1 percentage points across all four arms.

### Ch. 4 · Overlapping returns manufacture momentum signals; with disjoint returns the pattern weakens.

**Verdict:** ✅ supported · [paper](https://doi.org/10.3390/jrfm19010046) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-04-Sample-Weights) · [`04x_overlapping_returns`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/04x_overlapping_returns.ipynb)

> the monotonic look-back profile becomes weaker and less systematic when non-overlapping returns are used

* **Decision rule:** Supported if, at look-back 48, the overlapping test's false-alarm rate on shuffled returns has an interval above 10%, the disjoint test's lies below 10%, and `|t|` on real returns falls when disjoint.
* **Finding:** At look-back 48 across 31 symbol-months, the overlapping test's false-alarm rate on shuffled returns is 73.9% (95% CI [72.2%, 75.5%], well above 10%) versus 4.5% ([3.9%, 5.2%]) when disjoint. On real returns, mean `|t|` falls from 3.65 to 0.77 (drop +2.88, [1.99, 3.77]), and `|t|` > 1.96 detections fall from 19/31 (61%) to 2/31 (6%).

### Ch. 5 · Realised volatility looks rough even when the true volatility is not.

**Verdict:** ⚖️ mixed · [paper](https://doi.org/10.1007/s13571-024-00322-2) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-05-Fractionally-Differentiated-Features) · [`05x_rough_volatility`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/05x_rough_volatility.ipynb)

> the origin of the roughness observed in realized volatility time series lies in the estimation error rather than the volatility process itself

* **Decision rule:** Simulate smooth volatility (H = 0.5) matched to each month. Supported if the simulated realised volatility has H no higher than the data's (interval of data minus simulation not below zero). Mixed if simulation is rough (below 0.4) but the data is rougher still.
* **Finding:** Smooth OU twins (true spot H = 0.486, 95% CI [0.485, 0.488]) measure rough once estimated from thirty 10-second returns per 5-minute window: simulated realised H = 0.113 ([0.105, 0.121], below 0.4 in all 31/31 symbol-months). Real crypto realised variance is slightly rougher still at H = 0.093 ([0.086, 0.102]), giving data minus twin = -0.020 ([-0.031, -0.007]), though the smooth twin matches or undercuts the data in 8/31 months (including 4/6 DOGE months).

### Ch. 11 · Overfitting tests do not catch look-ahead leakage.

**Verdict:** ✅ supported · [paper](https://arxiv.org/abs/2608.27734) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-11-The-Dangers-of-Backtesting) · [`11x_leaky_oracle`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/11x_leaky_oracle.ipynb)

> a deliberately leaky oracle posting a Sharpe ratio of 35 survives Deflated Sharpe and probability-of-backtest-overfitting testing completely

* **Decision rule:** Supported if the leaky winner has DSR above 0.95 and PBO below 0.05 in at least 90% of symbol-months. Mixed if only one of the two holds.
* **Finding:** Across 31/31 symbol-months (100%), the single-bar look-ahead oracle wins the 49-trial search with DSR > 0.95 (min 0.9999, mean 1.000) and PBO < 0.05 (max 0.000), yet its Sharpe collapses from +1.047 ([0.984, 1.096]) to -0.121 ([-0.141, -0.099]) once delayed by one bar. None of the 48 honest rules pass both checks in any month (0/31 net or gross).

### Ch. 14 · Assuming i.i.d. Normal returns biases Sharpe ratio inference; jointly adjusting for autocorrelation and non-Normality restores calibration and shifts real backtest p-values.

**Verdict:** ⚖️ mixed · [paper](https://doi.org/10.3905/jpm.2026.1.837) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-14-Backtest-Statistics) · [`14x_sharpe_inference`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/14x_sharpe_inference.ipynb)

> biased inference caused by wrongly assuming independent and identically distributed Normal returns

* **Decision rule:** Resample each month's real bar returns into 200 zero-skill AR(1) series (rho = 0.5). Supported if the naive i.i.d. Normal 5% test's false-alarm rate has an interval above 10%, the AR(1) non-Normal PSR's interval lies below 10%, and on real 48-rule gross winners `|psr_naive - psr_ar1|` has an interval above 0.02. Mixed if the placebo calibration holds without the real-winner shift.
* **Finding:** On 200 zero-skill AR(1) (rho = 0.5) resamples of real crypto bar returns across 31 symbol-months, the naive i.i.d. Normal 5% test over-rejects at 18.3% (95% CI [17.1%, 19.2%]) and i.i.d. PSR at 18.2%, whereas AR(1)+non-Normal PSR restores nominal 5.2% ([4.5%, 5.8%]). On real 48-rule gross winners, however, per-bar Sharpe (0.0345) and lag-1 autocorrelation (0.0155) are small, so `|psr_naive - psr_ar1|` averages only 0.0033 ([0.0021, 0.0049], below 0.02); instead, multiple testing (DSR 0.406 raw / 0.820 at N_eff = 3.63) and Bayesian oFDR (43.5%, exceeding 50% in 16/31 months despite PSR > 0.95 in 18/31) dominate the correction.

### Ch. 18 · The tape is predictable trade by trade and looks random once aggregated.

**Verdict:** ✅ supported · [paper](https://arxiv.org/abs/2312.16637) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-18-Entropy-Features) · [`18x_entropy_of_the_tape`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/18x_entropy_of_the_tape.ipynb)

> the degree of randomness grows with the increase of aggregation level in transaction time

* **Decision rule:** Supported if predictability at every trade minus predictability at every 256th trade has an interval above zero.
* **Finding:** Predictability falls from 0.0789 bits/symbol (95% CI [0.0520, 0.1121]) at every trade to 0.0002 ([0.0001, 0.0003]) at every 256th trade: fine minus coarse = +0.0787 ([0.0519, 0.1119], positive in 31/31 symbol-months; mean Spearman rank correlation -0.89). Fine-scale order is split between bid-ask bounce (17/31, e.g. SOL flip share 0.80) and sweeps (14/31, e.g. BONK 0.39), both vanishing by 256 trades.

### Ch. 19 · Signed order flow is persistent with H0 near 3/4, and that one number fixes the roughness of volatility.

**Verdict:** ❌ not supported · [paper](https://arxiv.org/abs/2601.23172) · [chapter guide](https://github.com/neeland/adv_fin_ml/wiki/Chapter-19-Microstructural-Features) · [`19x_order_flow_memory`](https://github.com/neeland/adv_fin_ml/blob/main/notebooks/19x_order_flow_memory.ipynb)

> The analysis of signed order flow data yields an estimate $`H_0 \approx 3/4`$.

* **Decision rule:** Supported if the interval of H0 (signed dollars) covers 0.75 and the interval of measured minus predicted volatility roughness (2*H0 - 3/2) covers zero. Mixed if only one does.
* **Finding:** Signed dollar flow is genuinely persistent in 30/31 symbol-months (plain slope 0.567 vs shuffled 0.515), yet its two-part H0 averages 0.633 (95% CI [0.602, 0.670]), below 0.75, while signed trade count averages 0.827 ([0.796, 0.853]). Measured minus predicted volatility roughness is +0.328 ([+0.255, +0.390]) because 2*H0 - 3/2 turns negative (-0.235); by contrast, volume roughness H_volume = 0.114 matches H0 - 1/2 = 0.133 (gap -0.019, [-0.055, +0.014]).

---

Source: [`wiki/afml/src/06-frontier-and-ecosystem.md`](https://github.com/neeland/adv_fin_ml/blob/main/wiki/afml/src/06-frontier-and-ecosystem.md) · [`research/claims.yml`](https://github.com/neeland/adv_fin_ml/blob/main/research/claims.yml)
