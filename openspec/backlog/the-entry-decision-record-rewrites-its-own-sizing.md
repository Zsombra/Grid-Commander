---
id: the-entry-decision-record-rewrites-its-own-sizing
title: The entry-decision record rewrites its own sizing when presets change, silently falsifying trade history
type: bug
status: open
priority: p2
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "352"
blocked_by: []
tags: [battlegrid, sizing, denormalised, declared-vs-observed, attribution, silent-failure, agent-understanding]
---

# The entry-decision record rewrites its own sizing

## What

`positionSizePct` on an entry decision is **not** the value that was in force
when the decision was made. It is resolved from the agent's **current**
`positionSizePresets` at read time, so changing an agent's presets silently
rewrites the sizing field on **every decision it has ever made**.

## Evidence

Measured 2026-08-24 over the authenticated MCP connector.

VOL-02 (`a6e8d66a-…`) moved from presets `1/2/3` to `10/20/30` on
2026-08-23 14:17 (ledger `CH-011`). Today all **eight** of its executed
decisions read `positionSizePct: 10` — including the seven taken while it was
at `1/2/3`.

The control: SQZ-03 (`de78e1f4-…`), still at `1/2/3`, reads
`positionSizePct: 1`. So the field does track `smallPct` — it tracks the
*current* one.

The immutable record disagrees. `entryFillQuantity × entryFillPrice` across the
same eight decisions, same agent, same coin (PUMP), same leverage, same SMALL
tier:

| presets in force | fills | notional |
|---|---|---|
| `1 · 2 · 3` | 7 (08-17 → 08-22) | $22.50 – $22.59 |
| `10 · 20 · 30` | 1 (08-24 02:03) | **$114.11** |

A 5.07× step that `positionSizePct` renders as flat at 10 across all eight rows.

## Why it matters

Any analysis that segments trades by `positionSizePct` reads current config for
every historical row and concludes size never changed. That is not
hypothetical — it produced a documented wrong conclusion on this account
(`CH-035`): seven fills at $22.50 ± 9¢ were read as proof the presets do not
affect size, when all seven predated the change. The staged experiment `CH-011`
was reverted on that reasoning and had to be restored.

The same shape recurred the next day on a different field —
`signalRules[].allocation`, see `an-agent-trades-against-its-own-declared-direction`
(#349) — which is what makes this a **class** rather than a one-off:
**BattleGrid returns current config against historical records, and several
fields look historical.**

## Mitigation — client-side, no platform change

1. **Never read `positionSizePct` as history.** For realized size use
   `entryFillQuantity × entryFillPrice`, or `execution.notionalUsd` /
   `execution.marginUsd` from `get_signal_log` — all fills, all immutable.
2. Where the product renders a past decision's size, render the fill, not the
   percent.
3. For config attribution generally, prefer the per-evaluation record:
   `get_signal_log` carries `conditionEvaluation.strategyRevision` and
   `scorecard.allEvaluatedSignals[].effectiveAllocation` **as at evaluation
   time**. That is the only self-describing source.

## Scope note

This concerns *historical* decisions. On a **pending** decision
`positionSizePct` is correct-by-construction and already documented — sizing
resolves at accept time; see `a-confirmation-that-cannot-name-the-amount` and
`approvals-have-no-write-side`. Neither records the retroactive rewrite on
executed rows, which is what this item adds.

## Reopen / close condition

Close when the product's own reads of past decisions no longer use
`positionSizePct` for size, and a test pins the fill-derived value. Reopen if a
future probe shows any other decision field resolving against current config
rather than the record — check `positionSizePreset`, `conviction` and the three
price levels first.

Related: `battlegrid-declared-vs-observed` (memory),
`an-agent-trades-against-its-own-declared-direction` (#349),
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299),
`a-confirmation-that-cannot-name-the-amount`.
