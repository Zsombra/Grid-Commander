---
id: an-agent-trades-against-its-own-declared-direction
title: A strategy's prose and its own scorecard can contradict each other, and nothing compares them
type: risk
status: open
priority: p1
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "349"
blocked_by: []
tags: [battlegrid, direction, marketReadText, allocation, scorecard, silent-failure, agent-understanding]
---

# A strategy's prose and its own scorecard can contradict each other

## CORRECTION 2026-08-24 — the original premise was wrong

This item was filed the same day claiming *"three of three agents deviate from
their declared direction, unpoliced"*. **That is false, and the item has been
rescoped to what actually holds.**

The agents were not ignoring their instructions. They were obeying their
**allocations**, which funded the direction they took. The original reading
compared each strategy's **current** `signalRules` against fills from days
earlier — but allocations are versioned, and `get_strategy` returns only the
current revision.

| agent | text said | scorecard funded | shorts | last short | allocation fixed |
|---|---|---|---|---|---|
| VOL-02 | LONG ONLY *(text added 08-23 13:01)* | both sides | 6 of 8 | 08-22 03:46 | CH-005, 08-23 13:01 |
| ZSCORE-02 | LONG ONLY *(text added 08-23 12:48)* | both sides | 19 of 50 | **08-23 12:05** | CH-002, 08-23 12:48 |
| SQZ-01 | DOWN READ only | **both sides, still today** | 19 long / 8 short | — | never |

- **VOL-02** funded `bollinger_upper_touch` **1**, `bollinger_cci_overbought`
  **1** and `volume_obv_bear_divergence` **1** until CH-005 zeroed all three.
  Its losing 08-22 short scored **76%** against a 70% gate off
  `bollinger_upper_touch` (1.000) and `bollinger_cci_overbought` (0.519) — both
  at allocation **1**. `conditionEvaluation.strategyRevision` on that log reads
  **4**; today's compliant long reads **5**. CH-005's own revert recipe says
  *"marketReadText: restore the upper-band DOWN READ"*, so the pre-fix prose
  told it to short as well.
- **ZSCORE-02**'s last short landed **43 minutes** before CH-002 zeroed its
  bearish signals. Zero shorts since.
- **SQZ-01** funds `oi_divergence_bull` **and** `oi_divergence_bear` at 1, and
  its `funding_extreme_*` pair can never fire (0.05%/hr threshold against a book
  peaking at 0.0198%). It therefore runs on a symmetric OI pair and trades both
  directions — exactly what its allocations authorise, whatever its name says.

Both fixed agents stopped shorting the moment their allocations changed. That is
the causal test and it points at the scorecard, not at the prose.

**There is no platform defect here and nothing to raise upstream.** BattleGrid
published `bias`, `direction` and `effectiveAllocation` per signal on every
evaluation, plus `conditionEvaluation.strategyRevision`. The contradiction was
visible in its own data throughout.

## What actually holds

**A strategy can say one thing in `marketReadText` and fund the opposite in
`signalRules`, and nothing anywhere compares the two.** That is the real
`agent-understanding` gap, and it is expensive: VOL-02's six upper-band shorts
cost **−$3.05** against −$0.03 on its two compliant longs, and ZSCORE-02's 19
mismatched shorts cost **−$3.81**.

An operator reads the overlay, believes they have configured a direction, and
the scorecard quietly authorises the other side. It took a hand-pull of complete
trade populations plus per-evaluation allocation reads to see it.

## Why it matters

This is the same silent-failure shape as
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299) — a configuration
that reads as intentional and behaves otherwise — except here the two halves of
the contradiction sit in the same object, both already on our reads.

**SQZ-01 still carries the contradiction live**, which is why this stays p1.

## Actionable scope

Surface the mismatch. Everything needed is already on reads this product makes:

1. From `get_strategy`: the funded set — `signalRules[]` where `allocation > 0`.
2. Each funded signal's `direction` (`LONG`/`SHORT`) and `bias`, available from
   any `get_signal_log` scorecard row.
3. Compare against the direction words in `marketReadText` / `overlayText`.

Render: *"This strategy's market read names LONG only, but funds 3 signals whose
direction is SHORT: bollinger_upper_touch, bollinger_cci_overbought,
volume_obv_bear_divergence."* No platform change required, no NLP beyond
matching a small set of direction phrases, and no position taken on which half
is right.

## Attribution rule this produced — binding

**Never diff a current strategy against a historical fill.** `get_strategy`
returns only the current revision. To attribute a trade to config, read that
trade's own `get_signal_log`: `conditionEvaluation.strategyRevision` names the
revision and `scorecard.allEvaluatedSignals[].effectiveAllocation` gives the
funded set as it was at evaluation time. Cross-check config-change timestamps
against `openedAt` before claiming any agent deviated from anything. Same class
as the `positionSizePct` denormalisation — see
`the-entry-decision-record-rewrites-its-own-sizing`.

## What survives from the original filing

The statistical splits are arithmetic on fills and are untouched. ZSCORE-02
LONG n=31 +0.2849/trade **t=+2.38**, SHORT n=19 −0.2007/trade **t=−3.01**,
pooling to an insignificant t=+1.18 — two real populations cancelling. The
lesson stands: do not pool across a pre-specified partition.

So does the regime correction: joined 81 trades across 8 coins to the 4h regime
and the 2×2 is degenerate (LONG-in-bull n=40, SHORT-in-bull n=27, **both bear
cells n=0**). Never cite that test as validation of the regime indicator. See
`the-agent-choosing-direction-never-sees-the-regime`.

**Retired:** "three of three agents deviate, unpoliced"; "compliance would have
paid ~1.8x"; and the framing that `conditions: []` explains these trades.
`conditions[].verdict` remains the only hard direction primitive and remains
unused on this account — it is just not why those trades happened, so it is no
longer proposed as the fix here.

Related: `the-agent-choosing-direction-never-sees-the-regime`,
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299).
