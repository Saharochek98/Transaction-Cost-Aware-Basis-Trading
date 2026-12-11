# Transaction-Cost-Aware Basis Trading

Empirical study of transaction-cost-aware BTC spot–perpetual basis trading and leverage management using fractal-defi.

[Whitepaper: **Transaction-Cost-Aware Basis Trading**](whitepaper/Transaction_Cost_Aware_Basis_Trading.pdf). The executed notebook and exported figures and tables preserve the final development sample results.

The research uses an unchanged, pinned implementation of `fractal-defi`. The question is whether a causal funding-payback filter adds value after transaction costs while retaining the original strategy's defensive actions.

**All strategy results are development sample results, not OOS.** This repository contains the development study only. Unevaluated backward-holdout data and its data-preparation appendix are excluded; local originals remain unchanged.

## Project work and discussion

[DeFi Strategy Research project in ChatGPT](https://chatgpt.com/g/g-p-6b1b13fa5d8c8191965a08fa90edf589-defi-strategy-research/project) contains the project workspace and research discussions. Access may require signing in and permission to view the project; this link is not a public conversation export.

[Codex project conversation](https://chatgpt.com/s/cx_6b1c33a076ec8191af22e15b9494a195) documents the implementation, research iterations and repository preparation.

## Strategies and methodology

- **Managed Basis:** original `HyperliquidBasis`, min/target/max hedge leverage 1/3/5.
- **Static Basis:** identical entry; subsequent management disabled, with the original funding and liquidation updates retained.
- **Aave Lending:** reinvested USDC supply interest using the annual APY available at each interval's start: `(1 + APY) ** (1 / 8760) - 1`.
- **Risk-only Basis:** disables low-leverage increases while preserving defensive rebalancing and emergency hedge restoration.
- **Cost-aware Basis:** permits low-leverage increases only with sufficient causal funding history, positive funding SMA, and `2 * (c_spot * spot_price / perp_price + c_perp) / mean_funding <= max_payback_hours`. Each leg's cost is `EXECUTION_COST / 2`.

Initial capital is USD 10,000; base execution cost is 0.005. The nine configurations use 7/14/30-day funding windows and 30/60/90-day payback limits. Net PnL is maximized subject to the **unrounded** Managed maximum drawdown and zero modeled liquidations. All tied optima remain fixed for the 0.0025/0.005/0.010 cost scenarios.

Returns, CAGR and drawdown include entry costs. Sharpe uses 204 complete consecutive 24-hour intervals, zero risk-free rate, sample standard deviation and `sqrt(365)`. The last two hours remain included in the other metrics. Positions are marked, not forcibly closed, at the final timestamp.

## Data

- Development: **2026-05-19 21:01–2026-12-09 23:01 UTC**, 4,899 hourly observations in `data/research_hourly.csv`.
- [Hyperliquid](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/info-endpoint): BTC perpetual, metadata-resolved UBTC/USDC spot (`@142`), and historical BTC funding.
- [Aave V3 Ethereum Core](https://aave.com/docs/aave-v3/markets/data#apy-history): USDC supply APY, stored as an annual decimal with the accepted 24-hour availability lag.

**Market-data archives are not distributed in this public repository.** Permission to redistribute the Aave, Hyperliquid and Binance API extracts has not been established. Raw extracts, the combined `research_hourly.csv`, upstream-example caches and unused DeFiLlama metadata remain local and are excluded by `.gitignore`. This limits end-to-end reproducibility from a public clone; the saved notebook outputs, report and result tables can be inspected without downloading data. The excluded local `holdout_hourly.csv` labels January 2026 as warm-up and February–April as a retrospective holdout; `holdout_sources/` contains its pinned Ironflow Parquet sources and raw funding. Neither entered strategy evaluation, calibration or the reported results.

## Installation and execution

Use **Python 3.11.17** and Git. From the repository root, create and activate an environment:

```sh
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell, instead:
# .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install --no-deps "fractal-defi @ git+https://github.com/Logarithm-Labs/fractal-defi.git@5a2812054f9fba669c6c829f9d8b4b9ed7cc0586"
python -m ipykernel install --user --name tcab-python311 --display-name "Python 3.11.17"
```

The pinned library reports version **1.4.0**. Install it separately with `--no-deps` because its metadata also declares MLflow and scikit-learn, which this notebook does not use. The required basis runtime, rendering and execution dependencies are pinned in `requirements.txt`; their transitive dependencies are resolved by pip. No MLflow service, Docker or API keys are needed. Relevant installed library sources are verified by normalized SHA-256 hashes.

To repeat the complete execution, first restore lawfully obtained copies of the original local archives to these paths (they are not included in the public clone):

```text
data/BTC_hyperliquid.csv
data/aave_v3_ethereum_usdc_rates.json
data/hyperliquid_btc_funding.json
data/hyperliquid_perp_candles.json
data/hyperliquid_spot_candles.json
data/hyperliquid_spot_meta.json
data/research_hourly.csv
data/fractal_data/binancefundingloader/LINKUSDT-1704067200000-1746057600000.csv
data/fractal_data/binancepriceloader/LINKUSDT-1h-1704067200000-1746057600000.csv
```

The unused DeFiLlama fallback metadata is not required when the original Aave archive is present. The notebook preserves its data validation and original acquisition functions; no public mirror of the archives is provided.

Then open `research.ipynb`, select **Python 3.11.17**, and use **Restart & Run All**. Alternatively:

```sh
python -c "import nbformat; from nbclient import NotebookClient; p='research.ipynb'; n=nbformat.read(p, as_version=4); NotebookClient(n, kernel_name='tcab-python311', timeout=600).execute(); nbformat.write(n, p)"
```

The default `ALLOW_DATA_DOWNLOAD=False` reads restored local historical caches and preserves existing data files. A clean public clone without these archives will stop at the missing-input checks; saved outputs remain available. The final cell checks the Stage 5 reference results and data hashes. Set the flag to `True` only to collect missing inputs through the retained loaders. **Fresh collection cannot guarantee recovery of these periods:** Hyperliquid retains only the latest 5,000 candles per interval, funding is paginated, and Aave history uses rolling windows up to `LAST_YEAR`. Missing market observations are never fabricated or filled.

## Key results and limitations

The nine configurations produce **two distinct trading trajectories**. All are feasible in the hourly model. The optimal set is **(7,30), (14,30), (30,30)** days, each with Net PnL **USD 249.705438**, one rebalance and the same trades as Risk-only. There is no added value at base costs.

At half costs, all three frozen optima add **USD 2.426153** over Risk-only, while absolute drawdown increases from **0.66166502% to 0.91891125%**. At base and double costs, their additional PnL is zero. This is a development-sample tradeoff, not evidence of independent predictive improvement.

Candle closes proxy unavailable historical mark/oracle prices; the library funds against its supplied mark field. HH:01 decisions use the preceding close as an execution-price proxy. Intrahour liquidation risk, order-book liquidity, gas, stablecoin and wrapper risks are not modeled. Aave publication timestamps are unavailable, so the rate lag is an assumption. Execution cost is a combined scenario parameter, not a historical fee/slippage breakdown. Zero liquidations are verified within the hourly implementation, not on the real venue. The backward holdout is not prospective OOS.

## Whitepaper materials

`whitepaper/figures/` contains the five unchanged figures as vector PDF/SVG and 300-dpi PNG. `whitepaper/tables/` contains full-precision CSV exports (17 significant digits; decimal returns and APY) and formatted LaTeX tables. N/A values remain unavailable, not zero. Use pandas `read_csv(..., float_precision='round_trip')` for binary64 round-trip parsing. All three frozen Cost-aware optima remain represented in the sensitivity table.

`whitepaper/methods.tex` documents the implemented equations, parameters, assumptions, data sources and holdout exclusion. It is a LaTeX fragment; use `amsmath`, `graphicx`, `booktabs`, `multirow` and `hyperref` in the manuscript. Wide tables may be placed in a landscape or resized table environment. The notebook's five figures are supporting material; the final strategy comparison and cost-sensitivity figures are the principal result figures.


## Third-party rights

This repository does not grant a license to third-party market data. Public API access alone does not establish redistribution permission. In particular, [Aave Terms of Service, sections 7 and 11](https://aave.com/terms-of-service) reserve rights in service materials and restrict their copying and distribution. No express redistribution license was established for the Hyperliquid or Binance extracts used here. The public release therefore excludes all local data archives, including derived hourly inputs. The local backward-holdout Ironflow archives are also excluded and are unused in the reported experiments.

The pinned [fractal-defi source](https://github.com/Logarithm-Labs/fractal-defi/tree/5a2812054f9fba669c6c829f9d8b4b9ed7cc0586) is BSD-3-Clause licensed. The notebook includes its observation-construction helper; its [copyright notice and license](https://github.com/Logarithm-Labs/fractal-defi/blob/5a2812054f9fba669c6c829f9d8b4b9ed7cc0586/LICENSE) are retained below. This notice applies to the upstream material and does not relicense third-party data or other project materials. No additional project-wide license is granted by this release.

```text
BSD 3-Clause License

Copyright (c) 2024, Logarithm Labs
All rights reserved.

Copyright (c) 2024, Open source contributors.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
