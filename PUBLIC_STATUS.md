# GEMBL-C Public Status

Date: 2026-06-11
Public status type: Sanitized audit summary

## Current phase

Phase 0 — Research Infrastructure.

GEMBL-C is building the foundation required to collect centralized exchange market data, define features, classify market regimes, structure events, and test hypotheses without live execution.

## Completed public milestones

- Project mission and scope defined.
- Phase 0 research-first boundaries defined.
- Initial governance structure created in the private source repo.
- Initial data-source feasibility completed at a public-safe summary level.
- Minimum research schema designed.
- Local research database initialization completed in the private source repo.
- Initial hypothesis backlog created.
- Public audit repo design created.

## Current bottleneck

The next public-safe bottleneck is moving from infrastructure design into reproducible data-source dry runs and coverage reporting.

Operational details of internal automation, notification, recovery, and resource-management systems are intentionally excluded from this public status.

## Next research milestone

Produce the first public-safe data coverage summary for the initial centralized exchange research universe. The coverage summary should document:
- which data classes were checked
- which exchanges or source classes were considered
- what time ranges are available
- key gaps and limitations
- whether the data is sufficient for the first hypothesis tests

## Public-safe risks

- Historical data coverage may differ across exchanges and instruments.
- Open interest coverage may vary by source and market type.
- Listing and delisting timestamps may require quality grading.
- Symbol mapping across exchanges may introduce errors if not normalized carefully.
- Regime definitions must be documented before conclusions are drawn.
- Hypothesis tests may be underpowered until sample sizes are sufficient.

## Non-goals in current phase

- No live trading.
- No financial advice.
- No coin recommendations.
- No portfolio management.
- No production trading system.
- No exchange trading credentials.
