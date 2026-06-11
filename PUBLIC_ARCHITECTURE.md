# GEMBL-C Public Architecture Overview

GEMBL-C uses a research-first architecture that moves from raw market observations to testable hypotheses.

High-level flow:

Data Layer -> Feature Layer -> Regime Layer -> Event Layer -> Backtest Layer -> Evidence Review

This architecture is for research and validation. It is not a live trading system and does not include production execution.

## Data Layer

Purpose: Collect, normalize, version, and validate public market observations.

Initial data classes:
- OHLCV
- funding rates
- open interest
- listing events
- delisting events
- instrument metadata

Public design principles:
- preserve source identity
- normalize timestamps and instrument identifiers
- document data coverage
- record quality flags
- avoid conclusions when coverage is insufficient

## Feature Layer

Purpose: Convert raw market data into reproducible explanatory variables.

Initial feature families:
- returns over fixed horizons
- realized volatility
- volume expansion or compression
- funding level and funding change
- open-interest level and change
- event-relative returns
- liquidity proxies where available

Public design principles:
- define features before testing
- avoid lookahead bias
- record calculation windows
- make assumptions explicit

## Regime Layer

Purpose: Prevent false conclusions caused by mixing incompatible market environments.

Initial regime concepts:
- broad market trend regime
- volatility regime
- liquidity regime
- funding stress regime
- open-interest expansion or contraction regime
- listing environment regime

Public design principles:
- regimes are research controls, not trading signals
- hypothesis results should be segmented by regime where feasible
- regime definitions must be documented before use

## Event Layer

Purpose: Convert discrete market events into reproducible event-study datasets.

Initial event families:
- exchange listings
- exchange delisting announcements
- extreme funding events
- open-interest shocks
- abnormal volume expansion
- market-structure breaks

Public design principles:
- record event time and source
- define pre-event and post-event windows
- grade timestamp quality where necessary
- use baseline comparisons

## Backtest Layer

Purpose: Test hypotheses with reproducibility and controls.

Allowed research methods:
- event studies
- cross-sectional comparisons
- pre/post analysis
- walk-forward validation where feasible
- baseline comparisons
- robustness checks

Required research outputs:
- sample size
- universe definition
- data coverage
- assumptions
- baseline or comparison group
- confidence level
- known limitations
- next validation action

Explicitly excluded:
- live order placement
- production trading execution
- financial advice
- portfolio management
- coin recommendations
