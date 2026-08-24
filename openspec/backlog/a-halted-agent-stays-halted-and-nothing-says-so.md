---
id: a-halted-agent-stays-halted-and-nothing-says-so
title: A DAILY_LOSS halt takes a radar agent offline for the rest of the UTC day and no surface reports it — two agents sat dead for three hours holding six radar coins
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

1. ~~**The halt does not lift when the breach expires.**~~ **CORRECTED
   2026-08-24 — it does.** See the correction section below. The halt lifts by
   itself on the UTC day roll, so the outage is bounded by the remainder of that
   day rather than being open-ended.
2. **Resume is breach-gated**, so it is refused for as long as the day's loss is
   still over the limit — the operator gets a `CONFLICT`, not a queue. This half
   is confirmed and unchanged.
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

## CORRECTION 2026-08-24 — the halt self-clears on the UTC day roll

Measured the day after filing. **No `resume_intelligence_agent` call has ever
been made on this account**, and both agents came back by themselves:

```
ABS-03  ca6c2a3a-…  halted 2026-08-23T21:10:34Z
                    read 2026-08-24T12:47Z → haltedAt: null, haltReason: null
SQZ-03  de78e1f4-…  halted 2026-08-23T21:29:18Z
                    read 2026-08-24T12:47Z → haltedAt: null, 2 trades today
```

Three independent confirmations: SQZ-03 halted on **08-22** *and* **08-23** and
traded through both; VOL-02 halted **08-20** and traded **08-21**; ABS-03 halted
**08-23** and is scanning today. Every activity feed carries
`AGENT_HALTED_DAILY_LOSS` events and **no resume event of any kind**.

VOL-02 is the live control: it halted at **08-24T08:18Z** and still reads
`haltReason: DAILY_LOSS` with `gauges.dailyLoss.breached: true` — because *today*
is still breached. The stop meters the current UTC day; when the day turns the
breach evaporates and the halt goes with it.

**What this changes.** The severity drops — dead capacity is capped at the
remainder of one UTC day, not indefinite. The **reporting** gap is untouched and
is now the whole of this item: an operator still has no way to see that an agent
is down, why, or that it will return at 00:00 UTC. The three-hour outage that
prompted this filing is still three hours nobody could see.

**What does not self-clear:** the cumulative stop,
`maxCumulativeDrawdownUsd`. That one needs `reset_agent_drawdown_baseline` and
is a genuinely open-ended halt. VOL-02 currently sits at **4.99 of 5.00** — one
cent — so it is the next agent to demonstrate this, and it will not come back on
its own when it does.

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
