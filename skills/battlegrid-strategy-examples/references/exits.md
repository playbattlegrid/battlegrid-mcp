# Exits — how a position leaves, and exits that keep to the thesis

Worked exit material: the exits a strategy configures and what each reads, the exit that fires when price
reclaims a level fixed at an event, why an exit rule over a rolling window drifts, and the exit counted
from an event.

**Shapes are binding. Tokens are illustrations** — re-discover every metric, transform and parameter
against the live tools (`list_strategy_categories`, `list_strategy_vocabulary`,
`get_metric_construction_hints`, `get_strategy_column_contract`) before staging. A recipe is a
worked shape, never a substitute for discovery.

Read `## Header grammar` and `## Conditions` in the skill body first, then `## Trade levels` and
`## Position management`: what an exit rule does, the bracket, and every position-management dial live
there. This document assumes them.

**Contents**
- How a position leaves
- Thesis-level exits
- Exit rules that drift
- Event-age exits

## How a position leaves

The exits a strategy configures. Each row says what the exit reads, when, and whether it closes the
position or moves its stop; the body section named owns its rule. These are the exits a strategy sets, not
every way a position can close.

| Exit | Reads | When | Effect | Rule |
|---|---|---|---|---|
| Protective stop | price against the bracket's stop | intrabar, as a resting order | closes | `## Trade levels` |
| Decision-invalidation exit (`decisionInvalidationExitEnabled`) | a closed strategy candle against the invalidation price stamped at entry, which is the bracket's stop price | each closed strategy candle | closes | `## Position management` |
| Exit-plan targets | price against each target | intrabar, as resting take-profit orders | closes each target's share | `## Trade levels` |
| Break-even and trailing | progress in R | once its trigger is reached | moves the stop | `## Position management` |
| Time decay | minutes since the fill, and take-profit progress | each interval after its grace period | moves the stop toward the fill by at most its maximum tighten share; never closes | `## Position management` |
| Time exit (`timeExitEnabled`) | minutes since the fill, and — when `timeExitProfitGate` is not `ANY` — the close against break-even | the first closed 1-minute candle at or after `timeExitAfterMinutes` past the fill, whatever the strategy's timeframe, then each later minute until the gate holds | closes | `## Position management` |
| Exit rule (`exitSide` set) | the coin's report bars, and — when `exitProfitGate` is not `ANY` — the strategy bar's close against break-even | each completed strategy bar | closes the side it names on a settled TRUE its gate admits; while TRUE, refuses entry on that side whatever the gate | `## Conditions`, *Exit rules* |

A condition reads the coin's report bars, never a position, so nothing a condition reads changes with a
fill. An exit rule therefore measures the market, and only its `exitProfitGate` reads the trade: it holds the
rule's close to the side of break-even it names, and never changes what the condition reads. An exit tied to
the entry in any other way is a stop the bracket prices and the position-management dials move, or the time
exit, which counts from the fill.

## Thesis-level exits

A short fade whose thesis dies when the close gets back above the pump bar's close exits on that level, as a
stop. The event bar's own price, read at a fixed offset, is a level the report yields once a column reads
it: a `{ "metric": "CLOSE", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 24 }` column
(header `close_o24`) makes the close 24 bars back a level reference. The `SHORT` stop is then

```json
{ "kind": "LEVEL", "level": { "metric": "CLOSE", "timeframe": { "rel": "anchor" }, "bars": null, "offset": 24, "knobs": {}, "windowExtreme": null }, "bufferAtrMultiple": 0.25 }
```

with `decisionInvalidationExitEnabled: true` in the position management. The protective stop rests at the
level plus its buffer and holds intrabar. The invalidation exit judges each closed strategy candle against
the price stamped at entry, which is that stop price. With an `ON_CANDLE_CLOSE` entry, both keep to the
event bar's close while the offset column reads later bars. A resting entry re-reads its level on each close
while it waits, and its stop is rebuilt with it (the skill body, `## Entry`).

The stop must still sit inside the stop band — no tighter than `minStopLossAtrMultiple` and no wider than
`maxStopLossAtrMultiple` — or that direction does not trade on that bar (the skill body, `## Trade levels`).
That bounds how far the fade may already have run: a short entered far under the event bar's close has a
stop too wide for the band, and is skipped.

## Exit rules that drift

`close_roc24 gt 0` as a short's exit rule reads "the close is back above the close 24 bars back". Before
entry, 24 bars back is the event bar. Once the position is open, each later bar compares with the bar 24
before it, not with the event bar, so the rule exits on a measure the thesis never named: a slow fade can
read above its own 24-bar-old close while still under the pump bar's close, and the reverse. Anchor the exit
to the level (*Thesis-level exits*) or to the event's age (*Event-age exits*).

## Event-age exits

The exit rule *Bars since A is at least n, as an exit rule* (`timing.md`, *Recency and structure*,
`OVERSOLD_7_BARS_OLD_EXIT`) bounds a holding period by the event's age:
- The bound is measured from the LATEST bar the event's clause read TRUE, never from the fill.
- A later qualifying event while the position is open restarts it, so the position is held longer.
- It equals a time since the fill only for an entry at a fixed lag after the event that fills on the decided
  bar, with no later event before the rule fires. A pump exactly 24 bars back, an entry on the decided bar
  and an exit at a pump age of 48 bars is an exit 24 bars after the fill.
- While it reads TRUE it refuses entry on its side, which is harmless when the entry needs the event inside
  the window.

Use it when the thesis is the event's age. When it is the position's age — close N hours after the fill —
use the time exit (`timeExitAfterMinutes` N × 60, the skill body, `## Position management`): it counts from
the fill and no later event restarts it.
