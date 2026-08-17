# PRA-001: Volatility-Scaled Momentum in Energy Markets

An independent, reproducible quantitative research project examining whether volatility scaling and interpretable market-regime filters can improve time-series momentum strategies in energy futures.

> **Status:** Active development  
> **Project start:** August 17, 2026  
> **Target public release:** End of September 2026

## Research Question

Can volatility scaling and market-regime filters improve the risk-adjusted performance of energy commodity momentum strategies, particularly during abrupt market shocks?

PRA-001 approaches this question as a research and risk-analysis problem—not as a promise of investment performance. The project combines energy-futures data engineering, transparent signal construction, volatility modeling, portfolio simulation, walk-forward evaluation, statistical inference, and event attribution.

## Why Energy Futures Require Special Treatment

Energy futures are not interchangeable with spot assets. Contract expiration, changing term structure, roll timing, and exceptional events can materially affect measured returns and backtest conclusions.

This project therefore makes the following energy-specific issues explicit:

- Continuous-futures construction and alternative roll conventions
- Contract selection, roll dates, and back-adjustment choices
- Contango, backwardation, and changes in the futures curve
- Separation of spot or trend return from roll-yield effects where data permit
- Robust handling of zero and negative prices
- Event attribution for the 2020 negative-WTI-price episode and the 2022 energy shock

## Strategy and Benchmark Design

All variants will be evaluated on consistent instruments, sample periods, cost assumptions, and risk definitions.

| Variant | Purpose |
|---|---|
| Buy-and-hold | External directional benchmark |
| Unscaled time-series momentum | Transparent strategy baseline |
| Volatility-scaled momentum | Tests whether risk normalization improves outcomes |
| Volatility-scaled momentum + regime filter | Tests whether an interpretable state filter adds value |
| Equal-risk energy portfolio | Diversified risk-allocation benchmark |

Momentum signals will use predefined 1-, 3-, 6-, and 12-month lookback horizons and will be lagged to prevent look-ahead bias.

## Volatility and Risk Framework

The project compares a deliberately limited set of volatility estimators:

- Rolling historical volatility
- Exponentially weighted moving average (EWMA) volatility
- Parsimonious GARCH volatility

Risk targets and maximum exposures will be specified before the final evaluation. Diagnostics will include volatility, drawdown, turnover, Value at Risk (VaR), Expected Shortfall, and exception behavior.

## Evaluation Framework

The central results will be based on walk-forward or expanding-window tests rather than a single in-sample backtest.

Evaluation will include:

- Annualized return and volatility
- Sharpe, Sortino, and Calmar ratios
- Maximum drawdown and recovery behavior
- Turnover and transaction-cost drag
- VaR, Expected Shortfall, and exception rates
- Subperiod and parameter-sensitivity analysis
- Bootstrap confidence intervals for key performance differences
- Sharpe-ratio differences and result stability
- Transaction-cost break-even points
- Attribution during the 2020 and 2022 energy-market stress episodes

Weak, null, and unstable findings will be retained and discussed rather than filtered out.

## Planned Research Pipeline

```text
Raw contract data
    -> validation and quality controls
    -> continuous-futures variants and roll specification
    -> return and term-structure features
    -> momentum signals and volatility estimates
    -> portfolio and benchmark construction
    -> walk-forward backtests with costs
    -> statistical inference and event attribution
    -> tables, charts, notebook, and research report
```

The planned package structure is:

```text
configs/                 Research and backtest configurations
data/                    Raw, processed, and metadata layers
src/pra001/              Data, signal, volatility, portfolio, and risk modules
notebooks/               Public-safe end-to-end demonstration
tests/                   Input, unit, and reproducibility tests
outputs/                 Generated tables and charts
reports/                 Research report and supporting material
```

## Roadmap

- [x] Define the research question, scope, controls, and acceptance criteria
- [ ] Build and validate the public-data pipeline
- [ ] Compare continuous-futures construction and roll methods
- [ ] Implement the five predefined benchmarks
- [ ] Add historical, EWMA, and GARCH volatility estimates
- [ ] Run walk-forward backtests with transaction costs
- [ ] Add bootstrap inference, cost break-even analysis, and event attribution
- [ ] Publish the reproducible notebook, report, tests, and v1.0 release

## Reproducibility and Data Governance

PRA-001 is designed around traceable inputs and configuration-driven outputs:

- Only public, properly licensed, synthetic, or explicitly authorized data will be used.
- Raw source extracts and source notes will be preserved where licensing permits.
- Results will be traceable to a dataset version, configuration, and code revision.
- Continuous-futures and roll assumptions will be documented rather than hidden inside a vendor series.
- Published outputs will identify hypothetical results, assumptions, limitations, and known failure modes.

## Development Status

The project is currently in active development. Code, tests, notebooks, and research outputs will be added as the roadmap progresses.

## Scope Boundaries

Version 1.0 intentionally excludes high-frequency execution, broker integration, live automated trading, personalized investment recommendations, and unconstrained model or parameter searches. The focus is a transparent and defensible energy-market research workflow rather than model proliferation.

## Disclaimer

This repository is for educational, research, and analytical purposes only. It does not provide investment advice or a recommendation to buy or sell any instrument. All backtested results are hypothetical, depend on modeling and data assumptions, and do not represent future performance.

## Author

**Pingchuan Li**  
Plain River Analytics
