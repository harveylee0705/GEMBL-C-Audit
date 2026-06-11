# GEMBL-C Public Hypothesis Backlog

These hypotheses are public-safe research candidates. They are not trading signals, recommendations, portfolio rules, or financial advice.

Each hypothesis requires validation before any conclusion can be drawn.

## H001 — Extreme Funding Mean Reversion

Description: Assets with extremely positive or negative funding rates may show different short-horizon behavior after the funding extreme than non-extreme funding baselines.

Required data:
- Perpetual futures OHLCV
- Funding rates
- Market regime labels

Validation method: Event study around funding-rate percentile extremes, compared with non-extreme funding baselines and segmented by market regime where feasible.

Status: Untested.

## H002 — Funding And Open Interest Stress

Description: When funding becomes extreme while open interest expands rapidly, subsequent volatility may differ from normal conditions.

Required data:
- Funding rates
- Open interest
- Perpetual futures OHLCV

Validation method: Compare events with both extreme funding and rapid open-interest expansion against funding-only, open-interest-only, and neutral baselines.

Status: Untested.

## H003 — New Listing Event Behavior

Description: Newly listed assets may show distinctive post-listing volatility, drift, or reversal behavior across fixed event windows.

Required data:
- Listing timestamps
- Spot or perpetual futures OHLCV
- Exchange identity
- Market regime labels where feasible

Validation method: Construct listing event windows and compare fixed-horizon post-listing outcomes against appropriate baselines.

Status: Untested.

## H004 — Delisting Announcement Effects

Description: Delisting announcements may be associated with changes in return behavior, volume, and liquidity before final delisting.

Required data:
- Delisting announcement timestamps
- OHLCV
- Volume or liquidity proxies

Validation method: Event study of delisting announcement windows with matched non-delisted or baseline comparison groups.

Status: Untested.

## H005 — Abnormal Volume Expansion

Description: Abnormal volume expansion may have different implications depending on trend and volatility regime.

Required data:
- OHLCV
- Rolling volume baselines
- Trend regime labels
- Volatility regime labels

Validation method: Identify abnormal volume events relative to rolling baselines and test continuation versus exhaustion outcomes by regime.

Status: Untested.

## H006 — Open Interest Expansion Without Price Progress

Description: Rising open interest without corresponding price movement may precede volatility expansion or unwind behavior.

Required data:
- Open interest
- Perpetual futures OHLCV
- Funding rates where available

Validation method: Identify open-interest expansion with limited price progress and compare subsequent volatility against open-interest-neutral baselines.

Status: Untested.

## H007 — Listing Environment Regime Effects

Description: Post-listing behavior may differ between stronger and weaker broad market regimes.

Required data:
- Listing timestamps
- OHLCV
- Market trend and volatility regime labels

Validation method: Compare listing event outcomes across market regimes at the time of listing.

Status: Untested.

## H008 — Funding Normalization After Trend Break

Description: When price trend breaks while funding remains elevated, subsequent behavior may differ from trend-break baselines.

Required data:
- Perpetual futures OHLCV
- Funding rates
- Trend-break features

Validation method: Detect trend breaks with elevated funding and compare forward behavior against trend-break-only baselines.

Status: Untested.

## H009 — Cross-Exchange Listing Liquidity Migration

Description: A listing on a major exchange may change liquidity and volatility on other exchanges where the asset already trades.

Required data:
- Listing timestamps by exchange
- OHLCV across exchanges
- Volume or liquidity proxies by exchange

Validation method: Compare pre/post liquidity and volatility on existing venues around major exchange listing events.

Status: Untested.

## H010 — Low-Liquidity Perpetual Market Instability

Description: Low-liquidity perpetual futures markets with rising open interest may show higher abnormal volatility than more liquid or open-interest-stable markets.

Required data:
- Perpetual futures OHLCV
- Open interest
- Volume or liquidity proxies

Validation method: Rank markets by liquidity proxies and open-interest growth, then compare abnormal range or volatility outcomes across groups.

Status: Untested.

## H011 — Delisting Relief Bounce Candidate

Description: Some delisting announcements may show short-term reversal behavior after initial selling pressure, depending on broader market conditions.

Required data:
- Delisting announcement timestamps
- OHLCV
- Market regime labels

Validation method: Test short-term post-announcement windows after initial selloffs and compare results by regime.

Status: Untested.

## H012 — Volatility Compression And Breakout

Description: Periods of unusually low realized volatility may be followed by larger moves after range expansion.

Required data:
- OHLCV
- Realized volatility features
- Range breakout features
- Volume confirmation features

Validation method: Identify volatility compression and range breakout events, then compare forward range expansion and persistence against baseline conditions.

Status: Untested.
