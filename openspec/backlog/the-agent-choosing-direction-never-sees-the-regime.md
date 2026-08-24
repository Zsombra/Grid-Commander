---
id: the-agent-choosing-direction-never-sees-the-regime
title: Regime is read for the record but not for the fleet — every agent picks a direction with regime at allocation 0 and the context source off
type: feature
status: open
priority: p2
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "350"
blocked_by: []
tags: [battlegrid, regime, context-sources, signals, agent-understanding, configuration]
---

# The agent choosing a direction never sees the regime

## What

**This is the agent-side delta on #297, not a restatement of it.** The recorder
already reads regime properly: `read-regime-context.query.ts`,
`domain/recording/regime.ts`, `/recorder/regime`, surfaced per recorded series
and bounded to its window. `forward-returns-are-not-regime-conditioned` (#297)
holds the deliberate cut on joining it to forward returns.

None of that reaches the **fleet**. On the agent/strategy side the platform's
regime classification is switched off everywhere:

- `regime_alignment` and `regime_divergence` sit at **allocation 0** on every
  Fleet strategy, so regime never contributes to the aggregate score.
- `includeRegimeContext` is **off** on every agent, so regime never appears in
  the report rendered to the model.
- `REGIME_TREND`, `REGIME_VOL`, `REGIME_MOM`, `OI_PX_REGIME` exist as
  custom-section metric columns and no section uses them.

Every strategy nonetheless carries `regimeTimeframe: "4h"` as a bound field, and
`get_regime_snapshot`'s own description calls 4h *"the interval the deployment
gate matches on"*. So the platform computes a conviction-weighted directional
classification per coin per bar, binds a regime timeframe to each strategy, and
then hands the model a report with no regime in it — while the model is the thing
choosing long or short (see
`an-agent-trades-against-its-own-declared-direction`).

## Why it matters

Direction is the largest measured effect on this account and it is chosen by a
model that has no regime data in front of it. Turning `includeRegimeContext` on
is a cheap, reversible configuration change that puts the platform's own reading
in front of the decision, independent of whether regime is ever gated on.

Secondarily, an operator cannot ask "what kind of market was this trade taken
in?" from the product — the recorder answers that question for *signal captures*,
not for *trades*.

## Evidence

Read live 2026-08-24. `get_regime_snapshot("AIXBT","4h")` →
`{"regime":"bull_expansion","conviction":"high","regimeRunLengthBars":10,
"context":{"trend":"trending_up","structuralBias":"bull", ...}}`.
`get_regime_history` returned dense per-bar series for 8 traded coins at 4h and
for HYPE at 1h, with no gaps, up to a 500-bar look-back.

Allocation-0 / context-off state read from `get_strategy` on ZSCORE-02
(`5b156349-…`) r5 and `get_intelligence_agent` on VOL-02 (`a6e8d66a-…`) r3.

## Notes

**No predictive claim is made here, and #297's cell-thinning warning already
came true on the trade side.** Joining 81 trades across 8 coins to the 4h regime
produced a degenerate table — `LONG in bull` n=40, `SHORT in bull` n=27, and
**both bear cells n=0** — because the fleet took no trade of any direction during
any bear bar. "Agrees with regime" is therefore a perfect alias for "is a long",
and the apparent t=-4.51 on against-regime trades carries no information about
regime.

Faster timeframes do not rescue it: HYPE at 1h has 3 bear bars in 110, all before
the first trade. The obstacle is not resolution — the market never went bear while
the fleet was active. Sweeping 1m..4h over ~80 trades would overfit rather than
resolve it.

The join re-runs itself for free later: `get_regime_history` reaches back 500
bars (83 days at 4h), so repeat it once a bear regime has overlapped live
trading. No logging is needed now.

**Scope: surface and feed regime, do not gate on it.** Gating is
`an-agent-trades-against-its-own-declared-direction`'s problem and is blocked on
the same missing observations.

Related: #297 `forward-returns-are-not-regime-conditioned`,
`an-agent-trades-against-its-own-declared-direction`.
