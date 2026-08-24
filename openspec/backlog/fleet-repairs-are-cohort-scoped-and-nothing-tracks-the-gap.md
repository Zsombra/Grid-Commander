---
id: fleet-repairs-are-cohort-scoped-and-nothing-tracks-the-gap
title: Fleet repairs are cohort-scoped and field-partial, and nothing tracks what was missed
type: risk
status: open
priority: p2
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "353"
blocked_by: []
tags: [battlegrid, strategy, narration, report-sections, coverage, silent-failure, agent-understanding]
---

# Fleet repairs are cohort-scoped and field-partial

## What

Every fleet-wide repair so far has been applied to **the agents that happened
to be on radar at the time**, and to **one field of the object**. Both scopes
leak, and nothing records which agents or fields were left behind. The gap
surfaces only when a skipped agent is redeployed — by which point it is trading
with the defect.

Three instances now, so this is a class rather than an incident.

## Instance 1 — agents missed (known, already repaired)

`CH-001`–`CH-010` tightened `trailingGivebackPct` 45 → 25 on the seven agents
then on radar. VOL-01, ABS-01, ABS-02, TRAJ-03 and SQZ-02 were idle, kept 45,
and were deployed still carrying it. The cost was measured exactly: SQZ-02's SUI
short peaked at **+1.066R** and exited **−0.509R**, `exitEfficiency −47.8%`.
Repaired retroactively as `CH-030`–`CH-034`.

## Instance 2 — ABS-03 missed two whole rounds

ABS-03 (`00f44667-…`, strategy rev 5) received `CH-006` (trailing) but **neither
the narration round (`CH-021`–`CH-025`) nor the report round
(`CH-026`–`CH-029`)**. It still carries both defects those rounds existed to fix:

- **Narration vs parameters.** `marketReadText` demands *"15m RSI7 < 15"* /
  *"RSI7 > 85"*. Its funded signals are `rsi_oversold` at `threshold: 30` and
  `rsi_overbought` at `threshold: 70` — a different indicator at a far looser
  threshold. The text also asks for a *"5m micro3 candle showing green rejection
  wick"*; no candle-pattern signal exists in the 84-signal catalog.
- **Report gap.** `htf_rsi_overbought`, `htf_rsi_oversold`,
  `ltf_rsi_overbought`, `ltf_rsi_oversold` all sit at **allocation 1**, while
  `sections` carries neither `includeHigherTimeframe` nor
  `includeMtfConfluence`. Four signals scoring on data the model never sees —
  the exact 4→0 mismatch `CH-026`–`CH-029` closed on the other four agents.

ABS-03 is dormant (its AAVE/MELANIA/WIF slots went to MATH-C1/C3/C4 in
`CH-036`–`CH-040`), which is the only reason this costs nothing today. 18
trades, −$1.409 realized.

## Instance 3 — fields missed, on every repaired strategy

`CH-021`–`CH-025` rewrote `marketReadText` and **nothing else**. `name`,
`tagline` and `description` were never updated — and `list_strategies`, the
roster read, returns **only** `tagline` and `description`, never
`marketReadText`. So every roster view still shows the thresholds those repairs
proved wrong:

| strategy | roster still shows | corrected text says | signal param |
|---|---|---|---|
| VOL-01 | `%B > 1.05 / < -0.05` | `%B <= 0.05 / >= 0.95` | 0.05 / 0.95 |
| ABS-01 | `RSI14 < 25 / > 75` | `RSI14 < 30 / > 70` | 30 / 70 |
| ABS-02 | `RSI14 < 20 + MFI14 < 20` | `RSI14 < 30`, `MFI14 < 20` | 30 / 20 |
| SQZ-02 | `Funding < -0.03%` | funding cannot fire, use OI+RSI | dead |
| TRAJ-03 | `curvature flip at 20-bar extreme` | MACD divergence | `macd_*_divergence` |

Nothing mis-trades from this — the model reads `marketReadText`, which is
correct. But the operator-facing roster shows five retired thresholds, and this
is the cheapest fix in the set.

## Why it matters

A repair that silently covers a subset reads as complete. Both new instances
were found only by auditing every agent by hand against its own scorecard.
Neither is visible on any surface, and the ledger's change entries record what
*was* changed, never what was skipped.

## Actionable scope

1. **Fix the two open instances.** ABS-03: align `marketReadText` to RSI14
   30/70 and add `includeMtfConfluence` — note `includeSubTimeframe` does **not**
   carry LTF RSI, that was tested under `CH-026`–`CH-029` and is the wrong
   section. Roster fields: sync `tagline`/`description` to the corrected
   `marketReadText` on the five strategies above.
2. **Make coverage checkable.** All three instances are derivable from reads the
   product already makes — compare `signalRules[].params` against the numbers in
   `marketReadText`; compare funded `htf_`/`ltf_` prefixes against `sections`;
   compare `tagline`/`description` against `marketReadText`. One per-strategy
   consistency check would have caught all three at once.
3. **Record skipped agents at change time**, not at audit time.

## Audit basis

All 15 radar agents plus ABS-03, read live 2026-08-24 12:45–14:00 UTC. **Eight
of eleven non-MATH agents are fully consistent** — ZSCORE-02, SQZ-03, VOL-01,
ABS-01, ABS-02, TRAJ-03, SQZ-02, VOL-02. Separately: SQZ-01 carries a live
direction mismatch (see `an-agent-trades-against-its-own-declared-direction`,
#349) and ZSCORE-01's headline `funding_extreme_negative` can never fire
(0.05%/hr threshold, book peaks at 0.0198%). All eight MATH strategies have
empty `marketReadText`.

## Reopen / close condition

Close when ABS-03 and the five roster fields are aligned **and** a consistency
check exists that would catch the next instance. Reopen on any future repair
round that touches a subset of agents without recording the remainder.

Related: `an-agent-trades-against-its-own-declared-direction` (#349),
`the-entry-decision-record-rewrites-its-own-sizing` (#352),
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299).
