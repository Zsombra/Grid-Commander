---
id: an-agent-trades-against-its-own-declared-direction
title: An agent trades against its own declared direction on 33 of 84 trades, and nothing on any surface says so
type: risk
status: open
priority: p1
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "349"
blocked_by: []
tags: [battlegrid, direction, marketReadText, conditions, verdict, silent-failure, agent-understanding]
---

# An agent trades against its own declared direction, and nothing says so

## What

Three Fleet strategies carry this literal line in `marketReadText` (mirrored to
the agent's `overlayText`):

```
- LONG ONLY: do not open short positions.
```

**It binds nothing.** It is prose handed to the model, and the model ignores it:

| agent | clause | shorts taken |
|---|---|---|
| ZSCORE-02 | LONG ONLY | **19 of 50 (38%)** |
| VOL-02 | LONG ONLY | **6 of 7 (86%)** |
| SQZ-01 | "Positive Funding **Short** Fade" | took LONG **19 of 27 (70%)** |

Three of three agents with a declared direction deviate from it. There is no
`direction` or `longOnly` field anywhere on the strategy object — the only
direction primitive on the platform is `conditions[].verdict`
(`UP | DOWN | NEITHER | null`, paired with `required: true`), and
**every Fleet strategy ships `conditions: []`**, so
`get_agent_coin_qualification` reports `requiredConditions: NOT_ENFORCED,
requiredCount: 0`.

Gate and direction are fully decoupled. ZSCORE-02's scorecard allocates *only*
bullish signals (`cvd_bullish`, `cvd_bull_divergence`, `oi_divergence_bull`,
`oi_surge` = 1; every bear signal = 0) — the aggregate gate opens on bullish
evidence and the model then picks whichever side it likes. Allocation cannot
substitute for a verdict condition.

## Why it matters

This is the `agent-understanding` premise failing on the one thing an operator
believes they configured. They write a direction into the strategy, the product
renders it back to them as the agent's overlay, and the agent does the opposite
on more than a third of its trades. Nothing in any surface — not the agent card,
not the strategy view, not the qualification read — compares *declared* direction
against *traded* direction.

The product does not need to take a position on whether the clause is correct.
It needs to show that the clause is **not being followed**, which is currently
invisible and was only found by pulling complete trade populations by hand.

## Evidence

Measured 2026-08-24 on complete realized-trade populations via
`list_trade_outcomes`, joined to `marketReadText` from `get_strategy`.

ZSCORE-02 split by its own a-priori clause (the clause predates every trade, so
this is not a post-hoc fit):

| subset | n | net | per trade | t |
|---|---|---|---|---|
| ALL | 50 | +5.02 | +0.1003 | +1.18 (n.s.) |
| LONG (compliant) | 31 | +8.83 | +0.2849 | **+2.38** |
| SHORT (violation) | 19 | -3.81 | -0.2007 | **-3.01** |

Both halves individually significant with opposite signs; the pooled figure is
insignificant only because they cancel. Every prior "no agent is distinguishable
from zero" reading on this account was averaging across a boundary the system
itself declared.

Mechanism location: `compile_strategy_plan` request schema,
`conditions[].verdict` enum + `conditions[].required` boolean.
`get_agent_coin_qualification` evaluates them and returns **separate `long` and
`short` verdicts**, so a verdict-tagged required condition gates per direction.

## Notes

**Do NOT resolve this by enforcing the declared clause.** SQZ-01 is the
counter-example: it is designed to short, took 70% long against its own design,
and its per-design shorts lost at t=-3.30 while its off-design longs made +2.06.
Enforcement would have helped two agents and hurt the third.

Fleet-wide in the measured window, LONG made +12.05 over 51 trades and SHORT lost
-8.28 over 33 — **including on the short-by-design agent**. The common factor is
direction-and-regime, not compliance.

A regime-gated version was tested and **could not be validated**: joined 81
trades across 8 coins to the platform 4h regime and the 2x2 came back degenerate
(LONG-in-bull n=40, SHORT-in-bull n=27, both bear cells **n=0**) because the
fleet took no trade of any direction during any bear bar. Faster timeframes do
not rescue it — HYPE at 1h has 3 bear bars in 110, all before the first trade.
See `the-agent-choosing-direction-never-sees-the-regime`.

So the actionable scope here is **surfacing the divergence**, not enforcing a
direction. Enforcement needs a period containing bear regime AND trades in it,
which does not exist in the current ~7 days of history.

Related: `the-agent-choosing-direction-never-sees-the-regime`,
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299).
