---
id: a-halted-agent-stays-halted-and-nothing-says-so
title: A DAILY_LOSS halt does not self-clear, needs a manual resume, and no surface reports it — two agents sat dead for three hours holding six radar coins
type: feature
status: open
priority: p2
created: 2026-08-24
updated: 2026-08-24
change: ""
capability: agent-understanding
github: "351"
blocked_by: []
tags: [battlegrid, halt, money-limits, silent-failure, radar, agent-understanding]
---

# A halted agent stays halted, and nothing says so

## What

`maxDailyLossUsd` is a per-UTC-day stop. When it trips the agent is **halted**,
and three things follow that together produce silent, open-ended dead capacity:

1. **The halt does not lift when the breach expires.** It persists until an
   explicit `resume_intelligence_agent` call.
2. **Resume is breach-gated**, so it is refused for as long as the day's loss is
   still over the limit — the operator gets a `CONFLICT`, not a queue.
3. **Nothing surfaces the halt.** It is visible only inside
   `list_radar_deployments` (`blockedAgents[]`, `blockedReason: AGENT_HALTED`) or
   a per-agent `get_agent_budget` (`haltReason`). No roster, agent card, or
   limits view reports it.

Compounding all three: `get_agent_budget` reports **`stopBelowSingleTradeLoss:
true`** on both affected agents — the daily stop sits below what a single trade
can lose, so two or three losing trades halt the agent, and then it stays down.

## Why it matters

On 2026-08-24 this took **6 of 20 radar coins offline for roughly three hours**
and would have kept them offline indefinitely. It was found only because a manual
radar read was done for an unrelated reason. An operator watching the product had
no signal at all: the agents were `status: ACTIVE`, no gauge on any rendered
surface read breached, and the coins showed as deployed.

This is the same silent-failure shape as
`the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299) — an agent that
looks healthy and will never trade — but arrives by a different mechanism and,
unlike starvation, has a one-call fix the operator cannot see they need.

## Evidence

Read live 2026-08-24 (UTC), `get_agent_budget`:

```
ABS-03  ca6c2a3a-…   haltedAt 2026-08-23T21:10:34Z   haltReason DAILY_LOSS
        maxDailyLossUsd 1.25   dailyRealizedPnlUsd -1.36
        gauges.dailyLoss { fill 1.36, remaining 0, breached true }
        stopBelowSingleTradeLoss true   budgetOverSubscribed true

SQZ-03  de78e1f4-…   haltedAt 2026-08-23T21:29:18Z   haltReason DAILY_LOSS
        maxDailyLossUsd 1.25   dailyRealizedPnlUsd -1.34
        gauges.dailyLoss { fill 1.34, remaining 0, breached true }
        stopBelowSingleTradeLoss true   tradesToday 16
```

`list_radar_deployments` at the same moment: `summary.blocked: 5`,
`blockedAgents[]` naming both with `reasonCode: AGENT_HALTED` and
`affectedCoinTickers` `[AAVE, MELANIA, WIF]` and `[CRV, PURR, SHIB]`.

Resume refused on both:

```
resume_intelligence_agent(de78e1f4-…)
  CONFLICT  "cannot resume — DAILY_LOSS still breached: -134¢ vs limit 125¢"
```

The refusal was correct: the reading was taken at **23:11 UTC**, 49 minutes
before the per-UTC-day counter rolls. Worth recording because it was initially
misread as a stuck gate — the harness clock was a calendar day ahead of UTC while
the stop meters on UTC.

## Notes

- **Two surfaces would each have answered it**, and both already call tools the
  product uses: `blockedAgents[]` from `list_radar_deployments` is a fleet-level
  roll-up needing no new call, and `haltReason` is on the `get_agent_budget`
  payload behind `/limits`.
- The **resume** half is gated on `approvals-have-no-write-side`'s successor work
  — the product has no write path for it today. The **reporting** half does not
  depend on that and is the scope worth taking first: say the agent is halted,
  say why, and say when the stop clears.
- `stopBelowSingleTradeLoss: true` is the reason this recurs rather than being a
  one-off. Whether to widen `maxDailyLossUsd` is an operator risk decision, not a
  product one — but the product should show the operator that the condition
  holds, since `get_agent_budget` already computes it and nothing renders it.
- Do **not** derive the halt condition from arithmetic over presets, leverage and
  balance. `an-agent-can-be-structurally-unable-to-trade` was closed on exactly
  that lesson: the platform publishes its own verdict, and a local derivation was
  wrong the first time the sizing changed. Read `haltReason`.

Related: `the-exposure-cap-starves-silently-and-we-say-it-wrong` (#299),
`an-agent-can-be-structurally-unable-to-trade`, `approvals-have-no-write-side`.
