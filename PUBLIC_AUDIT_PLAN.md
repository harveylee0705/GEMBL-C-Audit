# GEMBL-C Public Audit Repo Plan

Date: 2026-06-11
Target public repo name: `GEMBL-C-Audit`
Private source repo: `/mnt/c/Users/admin/GEMBL-C`
Public audit repo status: Design only. Do not create, push, or publish until Harvey explicitly approves.

## 1. Objective

Create a clean public-facing audit layer for GEMBL-C so Harvey can share a GitHub link with an external reviewer without exposing private operating details.

The public audit repo should let reviewers inspect:
- project mission
- current public status
- public roadmap
- sanitized hypothesis backlog
- research outputs when approved for release
- public architecture overview
- selected commits or milestones when safe

The public audit repo must not expose:
- notification gateway internals
- tokens, chat IDs, credentials, or environment values
- autonomous work queue internals
- quota/recovery internals
- private decision logs
- internal PM governance mechanics
- model routing details
- operational-security assumptions
- inherited GEMBL-M market assumptions rejected by GEMBL-C

## 2. Source-of-truth rule

The private GEMBL-C repository remains the source of truth.

`GEMBL-C-Audit` is only a sanitized public audit window. It must never become the operational source of truth and must never receive wholesale copies of the private repository.

## 3. Recommended public repo structure

Initial public files:
- `README.md` generated from `PUBLIC_README.md`
- `STATUS.md` generated from `PUBLIC_STATUS.md`
- `ROADMAP.md` generated from `PUBLIC_ROADMAP.md`
- `HYPOTHESES.md` generated from `PUBLIC_HYPOTHESES.md`
- `ARCHITECTURE.md` generated from `PUBLIC_ARCHITECTURE.md`
- `CHANGELOG.md` generated from `PUBLIC_CHANGELOG.md`

Optional future directories after review:
- `research/` for approved public research reports only
- `milestones/` for approved milestone summaries only
- `evidence/` for public-safe charts/tables with no private operations

Do not include private scripts, tests, `.env` files, local databases, gateway code, queue files, recovery files, model-routing files, or raw governance files.

## 4. One-way sync design

Flow:

Private repo -> curated public files -> temporary staging directory -> `GEMBL-C-Audit` repo

Rules:
1. Generate public artifacts from `PUBLIC_*.md` only.
2. Copy only allowlisted files into the public audit repo.
3. Never sync the private repo wholesale.
4. Never expose raw private governance files unless explicitly sanitized into `PUBLIC_*.md`.
5. Run a security scan before every public sync.
6. Require human approval before first public push.
7. Preserve private commit hashes only when they are safe and useful for audit correlation.

Recommended allowlist for initial sync:
- `PUBLIC_README.md` -> `README.md`
- `PUBLIC_STATUS.md` -> `STATUS.md`
- `PUBLIC_ROADMAP.md` -> `ROADMAP.md`
- `PUBLIC_HYPOTHESES.md` -> `HYPOTHESES.md`
- `PUBLIC_ARCHITECTURE.md` -> `ARCHITECTURE.md`
- `PUBLIC_CHANGELOG.md` -> `CHANGELOG.md`

Recommended exclude list:
- `.git/` from private repo
- `.env`, `.env.*`
- `data/`, local databases, raw datasets unless separately approved
- `scripts/` unless a script is explicitly public-audit-safe
- `tests/` unless explicitly public-audit-safe
- all gateway, notification, quota, recovery, work queue, supervisor, and routing files
- private governance source files unless sanitized

## 5. Security audit scan terms and classification policy

Before any public sync, scan the staged public repo and classify every occurrence of these terms.

| Term | Default classification | Public handling |
|---|---:|---|
| `token` | Redact | Exclude credential values and implementation details. Only generic security disclaimers are allowed. |
| `secret` | Redact | Exclude values and secret-management internals. |
| `api_key` | Redact | Exclude values, variable names, and provider-specific operational details unless harmless documentation requires generic wording. |
| `chat_id` | Redact | Exclude. Public repo should not discuss chat IDs. |
| `password` | Redact | Exclude. |
| `private` | Safe or Redact depending on context | Safe when describing the private/public boundary; redact if referring to private operating details. |
| `Telegram` | Exclude | Exclude gateway details from public audit artifacts. |
| `quota` | Exclude | Exclude quota recovery and model/provider usage internals. |
| `autonomous` | Redact | Avoid internal autonomy mechanics. Generic "research operations" wording may be safe. |
| `supervisor` | Exclude | Exclude internal process-supervision architecture. |
| `wallet` | Exclude | Exclude inherited GEMBL-M/onchain concepts unless used only as a negative scope boundary. |
| `smart money` | Exclude | Exclude inherited GEMBL-M/onchain concepts. |
| `Pump.fun` | Exclude | Exclude inherited GEMBL-M/memecoin-specific concepts. |
| `Solana-specific inherited content` / `Solana` | Exclude | Exclude unless used only as a negative scope boundary in a private-only plan. |

Classification definitions:
- Safe: allowed in public artifact after context review.
- Redact: replace with public-safe abstraction or remove details.
- Exclude: do not publish the file, section, or occurrence.

## 6. Pre-sync security procedure

Run from the private repo before staging:

```bash
grep -RInE 'token|secret|api_key|chat_id|password|private|Telegram|quota|autonomous|supervisor|wallet|smart money|Pump\.fun|Solana' PUBLIC_*.md
```

Then scan the staged public repo after copying/renaming:

```bash
grep -RInE 'token|secret|api_key|chat_id|password|Telegram|quota|autonomous|supervisor|wallet|smart money|Pump\.fun|Solana' .
```

Expected initial result:
- `PUBLIC_AUDIT_PLAN.md` may contain controlled scan-term references because it defines the security procedure.
- Published public files should contain no credential, gateway, quota, supervisor, wallet, smart-money, Pump.fun, or Solana-specific operational content.

## 7. Initial security scan result

Initial scan command run on `PUBLIC_*.md` from the private repo:

```bash
grep -RInE 'token|secret|api_key|chat_id|password|private|Telegram|quota|autonomous|supervisor|wallet|smart money|Pump\.fun|Solana' PUBLIC_*.md || true
```

Initial classification:

| File group | Scan result | Classification | Action |
|---|---|---|---|
| `PUBLIC_AUDIT_PLAN.md` | Contains controlled references to scan terms and exclusion policy. | Safe for private planning; review before publishing. | Keep as design artifact. If published, publish only after Harvey approves exposing the security policy itself. |
| `PUBLIC_README.md` | Contains `private` only to describe the private/public source-of-truth boundary. | Safe. | Allow. |
| `PUBLIC_STATUS.md` | Contains `private` only to describe the source repo at a public-safe level. | Safe. | Allow. |
| `PUBLIC_ROADMAP.md` | Contains `private` only in a generic omission statement. | Safe. | Allow. |
| `PUBLIC_CHANGELOG.md` | Contains `private` only in source-of-truth and changelog-boundary wording. | Safe. | Allow. |
| `PUBLIC_HYPOTHESES.md` | No matches from the scan-term set. | Safe. | Allow. |
| `PUBLIC_ARCHITECTURE.md` | No matches from the scan-term set. | Safe. | Allow. |

No credential values, chat IDs, provider internals, notification gateway internals, quota recovery mechanics, supervisor design details, wallet/smart-money/Pump.fun/Solana inherited content, or private operating procedures were included in the public-facing files.

## 8. External review workflow

Harvey can ask reviewers using one of these formats:

- "Review the `GEMBL-C-Audit` public status and roadmap. Focus on whether the mission, phase, bottleneck, and next milestone are understandable."
- "Review `GEMBL-C-Audit` commit `<hash>`. Check whether the public changelog and public status accurately describe the milestone without exposing private operations."
- "Review the public hypotheses in `GEMBL-C-Audit/HYPOTHESES.md`. Confirm that each is framed as research, not a trading signal."
- "Review the public architecture overview. Confirm that it explains data -> features -> regimes -> events -> backtests without implying live trading or financial advice."

Reviewer constraints:
- Review only the public repo.
- Do not request private credentials, raw private governance files, operational internals, or live trading access.
- Treat the public repo as an audit window, not as the canonical project state.

## 9. Public release approval gate

No first push to `GEMBL-C-Audit` should occur until Harvey explicitly approves:
1. creation of the public GitHub repo,
2. initial public artifact set,
3. whether private commit hashes may be included,
4. whether any research output beyond the core public docs may be published.

## 10. Success criteria

- A reviewer can understand GEMBL-C mission, current phase, roadmap, hypotheses, and architecture from public artifacts alone.
- A reviewer cannot reconstruct private operating internals.
- The private GEMBL-C repo remains the source of truth.
- The public repo contains only curated, sanitized audit artifacts.
- The public repo makes no trading recommendations and does not imply a production trading system.
