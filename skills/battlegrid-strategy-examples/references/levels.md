# Levels — touches, breaks, structure and sweeps

Condition recipes for price against a level: a touch or a rejection, what price has done to a level since it formed,
a break that held, swing structure, the Smart Money Concepts levels, a candle pattern at a swing, the sweep of a
session's low or a liquidity pool, and a return to a volume node, the last move's heaviest price or an inverse gap.

**Shapes are binding. Tokens are illustrations** — re-discover every metric, transform and parameter
against the live tools (`list_strategy_categories`, `list_strategy_vocabulary`,
`get_metric_construction_hints`, `get_strategy_column_contract`) before staging. A recipe is a
worked shape, never a substitute for discovery.

Read `## Header grammar` and `## Conditions` in the skill body first, then the body section that owns the
level's keys — `## Bar geometry`, `## Swing structure` or `## Market structure levels (SMC)`: what each key
reads, on which bar, and which readings are states rather than events all live there. This document
assumes them.

**Contents**
- Level recipes
- What price has done to a level
- Confirmation recipes
- Swing structure recipes
- Market structure recipes
- Candle at a swing and liquidity-pool sweeps
- Volume nodes, the last move and inverse gaps

## Level recipes

The level recipes on candle-homed levels; their keys and labels are the skill body's `## Bar geometry`.

- **Price rejected the upper Bollinger band** — a `BB_UPPER × levelInteraction` column, header
  `bbUpper20_lvl`; the clause `bbUpper20_lvl is "reject_from_below"`.
- **Price touched or rejected VWAP from above** — `VWAP_lvl in ["touch_from_above","reject_from_above"]`,
  with `buffer: 10` for a touch within 0.1% (header `VWAP_lvl_b10`).
- **Price broke the 20 EMA** — `dist_EMA20 crossesAbove 0`, the `distance` column over the same level.
- **Touched the 20 EMA within half an ATR** — an `EMA20 × levelInteraction` column with `touchAtr: 0.5`,
  header `EMA20_lvl_a0.5`; the clause `EMA20_lvl_a0.5 in ["touch_from_above","reject_from_above"]`. The
  column carries `buffer` or `touchAtr`, never both.
- **Retested the broken 20-bar high and held** — a `DONCHIAN_BROKEN_HI_PRIOR × levelInteraction` column
  with `buffer: 20`, header `donchianBrkHiPrior20_lvl_b20`; the clause
  `donchianBrkHiPrior20_lvl_b20 in ["touch_from_above","reject_from_above"]`. The twin is the break that
  stood when the bar opened, so a bar whose own close records a newer break is still judged against the
  older one.
- **Failed breakout: lost the broken 20-bar high** — `dist_donchianBrkHiPrior20 crossesBelow 0`: the bar
  closed back under the break that stood when it opened; `dist_donchianBrkHiPrior20 lt 0` is the state.
- **Price rejected the top of the support zone** — a `ZONE_SUPPORT_HIGH × levelInteraction` column,
  header `zoneSupHi_lvl`; the clause `zoneSupHi_lvl is "reject_from_above"`: the low pierced the nearest
  support zone's high and the close came back above it.
- **Price lost the support zone** — `dist_zoneSupLo crossesBelow 0`, the `distance` column over the zone's
  low: the close through its far edge, the close that fills the zone. A close exactly on the low is not.
  The basis it is authored on is the skill body's `## Bar geometry`.
- **Inside or near the support zone** — `dist_zoneSupHi` is the signed distance to the zone's top and
  `dist_zoneSupLo` to its bottom, so price is inside the zone while the first reads at or below `0` and the
  second at or above it. "Inside or within 1% above the nearest support zone" is `dist_zoneSupHi lte 1` AND
  `dist_zoneSupLo gte 0`; without the second clause a close far under the zone would pass.

## What price has done to a level

`levelInteraction` reads one bar against a level. Four transforms read every bar since the level formed, a fifth picks
among levels, and a sixth reads who traded there:

| Transform | Header | Reads |
|---|---|---|
| `levelState` | `pAsiaLo_state` | `untested` when no bar has reached the level, `tested` when one has and none traded beyond it, `swept` when one traded beyond it and the newest close is not beyond, `broken` when the newest close is beyond |
| `levelTouches` | `pdl_touches` | the bars whose `levelInteraction` against it, at exact contact, is a touch or a reject |
| `levelAge` | `pdl_age` | the bars since the one that formed it, 0 on that bar |
| `sweepExtreme` | `pAsiaLo_sweep` | the furthest price traded beyond it; `null` until a bar trades beyond it |
| `nearestLevel` | `nearest_above_poolAbove_pdh_fractalHi` | the nearest of the column's level and one to seven more (`levels`) on one `side` of the strategy bar's open, a swept or broken one passed over unless `includeSwept` is on; nothing where a bar one of them needs is not held |
| `levelFlow` | `pdl_flow6` | who was the aggressor near it: 100 × (bought − sold) ÷ (bought + sold), over what traded within `bandBps` of it (10, or 5 to 50 in steps of 5) in the last `window` bars (6). −100 is all taker selling, 100 all buying; `null` when nothing traded there |

- **Which side is beyond** is the side the bar that formed the level did not close on: beyond a session low is under it.
  A bar that trades exactly to the level tests it and does not sweep it.
- **They take a level some finished bar formed**: a swing, a pool, an order block, a gap's edge, a previous day's or
  session's high, low, open or point of control, a pivot. They refuse, by name and with the reason, a level its own bar
  still moves (an average, a band, a Donchian rail) and one that stores no forming bar (the all-time high, a naked level).
- **Every bar since the level formed must be there** for its state, its touches and its sweep. Otherwise the column reads
  insufficient history, which leaves a condition unresolved and never answers `untested`. `levelAge` counts the clock, so it
  needs none of them.
- **A pick reads its base at the column's settings** (`leftBars`, `pickNearest` and the rest) and every further level at its
  defaults. Where one of its levels could not be read, it reads nothing, never the next one out.
- **A flow is counted on 1m bars**, whatever the column's timeframe. While a minute has no bar the column reads insufficient
  history; while one that traded in the band has no buy and sell split it is a missed tape, and its cell is blank. A clause
  over either, or over its opposite, is unresolved and not `FALSE`. Its window counts bars and may reach before the level formed. A window the 1m bars cannot cover is refused,
  and the refusal names the longest that fits.
- **A session's or a day's level needs bars that end where it does**: a London or New York session's and every New York
  window's level is read on 1h bars or finer (the 15-minute range's on 15m or finer), an Asia session's on 8h or finer, a
  day's on 1d or finer, a week's on 1w or finer. A coarser column is refused, `levelFlow` apart; give it `timeframe: { "abs": "1h" }`
  (`pAsiaLo_1h_state`).

Recipes, each a clause over the columns above:

- **Swept the Asia low and closed back over it** — `pAsiaLo_state is "swept"`. It holds until a close under the low or the
  next Asia close. For the bar that does it, add `pAsiaLo_lvl is "reject_from_above"`. A killzone's or the cash open's previous
  extreme reads the same way (`kzLonPLo_state`, `nyCashPHi_state`).
- **An untouched previous day low** — `pdl_state is "untested"`; its first test is `pdl_touches lte 1` with `pdl_lvl in
  ["touch_from_above","reject_from_above"]`.
- **A stop beyond the sweep** — a `PRIOR_ASIA_LOW × sweepExtreme` column makes the sweep's low a level reference. The `LONG` stop
  is `{ "kind": "LEVEL", "level": { "metric": "PRIOR_ASIA_LOW", "timeframe": { "rel": "anchor" }, "bars": null, "offset": 0,
  "knobs": {}, "derivation": { "kind": "sweepExtreme" } }, "bufferAtrMultiple": 0.25 }`. With no sweep it has no reading, and that
  direction does not trade on that bar.
- **A target at the nearest liquidity** — a `LIQUIDITY_POOL_ABOVE × nearestLevel` column with `side: "above"` and `levels`
  `[{ "metric": "PDH", "timeframe": { "rel": "anchor" } }, { "metric": "SWING_FRACTAL_HIGH", "timeframe": { "rel": "anchor" } }]`.
  The target names the same pick: the base as its `metric`, and `"derivation": { "kind": "nearestLevel", "side": "above",
  "levels": [ … ], "includeSwept": false }` with the column's own `levels`. It is priced from the entry, not the bar's open.

## Confirmation recipes

Each composed from `distance` and the hold, never from a label:

- **Broke by at least X%** — `dist_EMA20 crossesAbove 0.5`: the close crossed 0.5% above the average.
- **Broke and held 3 closes** — `dist_EMA20 crossesAbove 0` holding `{ "atLeast": 1, "of": 3 }` AND
  `dist_EMA20 gt 0` holding `{ "atLeast": 3, "of": 3 }`: it crossed within the last 3 closes and closed
  above on all 3.
- **Above the level 3 closes in a row** — `dist_EMA20 gt 0` holding `{ "atLeast": 3, "of": 3 }` alone is a
  state, never "broke and held": it holds on every close of a run that began long before.
- **Rejected and closed back by X%** — `EMA20_lvl is "reject_from_below"` AND `dist_EMA20 lt -0.3`: the
  high pierced the average and the close came back at least 0.3% under it.
- **A bullish engulfing within the last 3 bars** — `engulf is "bullish"` holding
  `{ "atLeast": 1, "of": 3 }`.
- **An inside bar** — `barContain is "inside"`.
- **A gap up** — `gap is "up"`; `gapClear is "up"` when the whole range must clear.
- **A run of candles as a report column** — a `CANDLE_RUN` value column (`candleRun`) beside the
  thesis columns; no clause needed.
- **The 20-bar simple moving average of typical price** — `HLC3 × aggregate(20)` with
  `aggregate: "mean"`, header `hlc3_mean20`.

## Swing structure recipes

The five structure reads are at the default pair; off it, read them through *Off 2/2* in the skill body's
`## Swing structure`:

- **The swing structure is bullish** — `fractalLabel in ["HH","HL"]`.
- **A higher high was confirmed on this bar** — `fractalHi increased` (it also catches a second
  higher high in a row, which `fractalLabel enters "HH"` cannot); `fractalHi decreased` is a lower
  high.
- **Bullish break of structure** — a `SWING_FRACTAL_HIGH × distance` column, header `dist_fractalHi`;
  the clause `dist_fractalHi crossesAbove 0`.
- **Bearish break of structure** — `dist_fractalLo crossesBelow 0`.
- **A break of the last swing low while the structure was bullish** — `dist_fractalLo crossesBelow 0`
  together with `fractalLabel in ["HH","HL"]` holding `{ "atLeast": 1, "of": 3 }`, so the bullish
  read may sit on the bars before the break.
- **A hammer at a 21/21 swing low** (LuxAlgo *Swing Highs/Lows & Candle Patterns*, length 21) —
  `fractalLoAgo_l21r21 between 21 21` AND `pin_o21 is "lower_wick"`; mirror with `fractalHiAgo_l21r21`
  and `upper_wick` at a swing high, and `engulf_o21` for an engulfing. The whole conditions are
  *Candle at a swing and liquidity-pool sweeps* below.
- **Pullback into the order block after a break of structure** —
  `obBullHi_lvl in ["touch_from_above","reject_from_above"]` over `SWING_BULL_OB_TOP × levelInteraction`, after
  `structEvt is "BOS↑"` inside an **In order**: the bar's low trades back down into the newest bullish swing block
  and its close holds at or above the block's top. A close above it is the reject; the touch alone, at the default
  `buffer`, needs a close exactly on it. A close into the block is `dist_obBullHi lt 0` AND `dist_obBullLo gt 0`.
  The whole condition is *Order-block pullback* below. A bar whose low goes below the block's bottom uses it up,
  and from the next bar `obBullLo` reads the next newest bullish block, or nothing.

## Market structure recipes

The columns and clauses for the Smart Money Concepts levels; what each key reads, and on which bar, is the
skill body's `## Market structure levels (SMC)`.

| Recipe | Column | Header |
|---|---|---|
| Distance to the pending swing high | `{ "metric": "SWING_PENDING_HIGH", "transformId": "distance", "timeframe": { "rel": "anchor" } }` | `dist_structHi` |
| Rejection at the pending swing high | `{ "metric": "SWING_PENDING_HIGH", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `structHi_lvl` |
| Sweep of the equal highs | `{ "metric": "EQH_LEVEL", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `eqhLvl_lvl` |
| Sweep of the buyside liquidity pool | `{ "metric": "LIQUIDITY_POOL_ABOVE", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `poolAbove_lvl` |
| Close back under the buyside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_ABOVE_RETIRED", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `poolAboveRetired_state` |
| Pullback into the newest bullish swing order block | `{ "metric": "SWING_BULL_OB_TOP", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `obBullHi_lvl` |
| Price in the swing range | `{ "metric": "SWING_RANGE_POSITION", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `structRngPos` |
| Premium, equilibrium or discount | `{ "metric": "SWING_RANGE_POSITION", "transformId": "classifyZone", "timeframe": { "rel": "anchor" } }` | `structRngPos_zone` |
| The swing range low, the strong low of an uptrend | `{ "metric": "SWING_RANGE_LOW", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `structRngLo` |
| Which side is strong | `{ "metric": "SWING_STRUCTURE_TREND", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 1 }` | `structTrend_o1` |
| Distance to the pending internal low | `{ "metric": "INTERNAL_PENDING_LOW", "transformId": "distance", "timeframe": { "rel": "anchor" } }` | `dist_iStructLo` |
| A swing length of 20 | `{ "metric": "SWING_PENDING_HIGH", "transformId": "distance", "timeframe": { "rel": "anchor" }, "swingLength": 20 }` | `dist_structHi_s20` |

- **Approaching the swing high** — `dist_structHi gt -0.5` AND `dist_structHi lt 0` (Pine
  `close < hi and close > hi * 0.995`).
- **Swing break of structure** — `dist_structHi gt 0` (Pine `ta.crossover(close, hi)`, LuxAlgo's break
  test). The pending high reads on the break bar only, so this state is the crossing. Pair it with
  `structEvt is "BOS↑"` to drop the anchoring break and a CHoCH.
- **Buy in discount, with the swing trend** — `structTrend is "bullish"` AND `structRngPos_zone is "discount"`, the stop
  beyond `SWING_RANGE_LOW` (the strong low) and the target at `SWING_RANGE_HIGH` (the weak high). The short is `"bearish"`
  with `"premium"`, the two levels swapped.
- **Swept the equal highs and closed back** — `eqhLvl_lvl is "reject_from_below"` (Pine
  `close[1] <= eqh and high >= eqh and close < eqh`).
- **Swept the buyside liquidity pool and closed back** — `poolAbove_lvl is "reject_from_below"`; the
  sellside sweep is `poolBelow_lvl is "reject_from_above"`. On the same or the next candle it is an `ANY`
  of that clause and `poolAboveRetired_state is "swept"` (sellside `poolBelowRetired_state`). The whole conditions are
  *Candle at a swing and liquidity-pool sweeps* below.

## Candle at a swing and liquidity-pool sweeps

A candle pattern AT a swing, a sweep OF a session's low or a liquidity pool, and absorption at a level are compositions of
shipped columns — no one column reads any of them whole. Each recipe below is a whole condition; adapt its verdict and its `required`,
and keep its shape.

| Intent | Column | Header |
|---|---|---|
| Swing low age at a 21/21 pair | `{ "metric": "SWING_FRACTAL_LOW_BARS_AGO", "transformId": "value", "timeframe": { "rel": "anchor" }, "leftBars": 21, "rightBars": 21 }` | `fractalLoAgo_l21r21` |
| Swing high age at a 21/21 pair | `{ "metric": "SWING_FRACTAL_HIGH_BARS_AGO", "transformId": "value", "timeframe": { "rel": "anchor" }, "leftBars": 21, "rightBars": 21 }` | `fractalHiAgo_l21r21` |
| Pin bar of the bar 21 back | `{ "metric": "CANDLE_PIN", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 21 }` | `pin_o21` |
| Engulfing of the bar 21 back | `{ "metric": "CANDLE_ENGULFING", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 21 }` | `engulf_o21` |
| What price has done to the last Asia low | `{ "metric": "PRIOR_ASIA_LOW", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `pAsiaLo_state` |
| Asia low interaction | `{ "metric": "PRIOR_ASIA_LOW", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `pAsiaLo_lvl` |
| Who was the aggressor at the previous day low | `{ "metric": "PDL", "transformId": "levelFlow", "timeframe": { "rel": "anchor" }, "window": 6, "bandBps": 10 }` | `pdl_flow6` |
| What price has done to the previous day low | `{ "metric": "PDL", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `pdl_state` |
| Who was the aggressor at the previous day high | `{ "metric": "PDH", "transformId": "levelFlow", "timeframe": { "rel": "anchor" }, "window": 6, "bandBps": 10 }` | `pdh_flow6` |
| What price has done to the previous day high | `{ "metric": "PDH", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `pdh_state` |
| Buyside pool interaction | `{ "metric": "LIQUIDITY_POOL_ABOVE", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `poolAbove_lvl` |
| Sellside pool interaction | `{ "metric": "LIQUIDITY_POOL_BELOW", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `poolBelow_lvl` |
| Closed back under the buyside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_ABOVE_RETIRED", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `poolAboveRetired_state` |
| Closed back over the sellside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_BELOW_RETIRED", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `poolBelowRetired_state` |
| Bars the sellside pool has been touched or swept | `{ "metric": "LIQUIDITY_POOL_BELOW", "transformId": "levelTouches", "timeframe": { "rel": "anchor" } }` | `poolBelow_touches` |
| Bars the sellside pool has stood | `{ "metric": "LIQUIDITY_POOL_BELOW", "transformId": "levelAge", "timeframe": { "rel": "anchor" } }` | `poolBelow_age` |
| Internal structure break | `{ "metric": "INTERNAL_STRUCTURE_EVENT", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `iStructEvt` |
| Swing structure break | `{ "metric": "SWING_STRUCTURE_EVENT", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `structEvt` |
| Pullback into the newest bullish swing order block | `{ "metric": "SWING_BULL_OB_TOP", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `obBullHi_lvl` |
| Bars since that block's break | `{ "metric": "SWING_BULL_OB_TOP", "transformId": "levelAge", "timeframe": { "rel": "anchor" } }` | `obBullHi_age` |

**Candle at a swing** — LuxAlgo's *Swing Highs/Lows & Candle Patterns* at its length 21: a swing pivot of
21 bars each side, and the candle pattern of the pivot bar itself, Pine's `[21]`. A pivot is decided on
the bar that completes its right side, where the swing age reads the pair's `rightBars`, so on that bar
the pivot bar is `rightBars` bars back and the pattern column reads it at that offset. **The offset
equals the swing pair's `rightBars` and changes with it**: a 10/5 pair reads `fractalLoAgo_l10r5 between 5 5`
beside `pin_o5`. The age never reads below `rightBars`, so `between 21 21` is "decided on this bar": the
condition reads TRUE once per pivot, on its deciding bar — where LuxAlgo draws the label back on the pivot
bar, the condition never paints back. The patterns are the `candlePatterns` rules (the skill body,
`## Bar geometry`), each judged against the ten bars before the pivot bar. LuxAlgo's script tests bullish
and bearish engulfing with one identical condition; `engulf` reads `bullish` for a white body over a black
one and `bearish` for the mirror, so that defect never arises here. An offset column and a column off the
2/2 pair each hold Once.

A hammer at the swing low:

```json
{ "conditionKey": "HAMMER_AT_SWING_LOW", "name": "Hammer at a 21/21 swing low", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "fractalLoAgo_l21r21" }, "op": "between", "low": 21, "high": 21, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "pin_o21" }, "op": "is", "label": "lower_wick", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

A shooting star at the swing high, the mirror:

```json
{ "conditionKey": "SHOOTING_STAR_AT_SWING_HIGH", "name": "Shooting star at a 21/21 swing high", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "fractalHiAgo_l21r21" }, "op": "between", "low": 21, "high": 21, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "pin_o21" }, "op": "is", "label": "upper_wick", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

A bullish engulfing at the swing low:

```json
{ "conditionKey": "BULLISH_ENGULFING_AT_SWING_LOW", "name": "Bullish engulfing at a 21/21 swing low", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "fractalLoAgo_l21r21" }, "op": "between", "low": 21, "high": 21, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "engulf_o21" }, "op": "is", "label": "bullish", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

A bearish engulfing at the swing high, the mirror:

```json
{ "conditionKey": "BEARISH_ENGULFING_AT_SWING_HIGH", "name": "Bearish engulfing at a 21/21 swing high", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "fractalHiAgo_l21r21" }, "op": "between", "low": 21, "high": 21, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "engulf_o21" }, "op": "is", "label": "bearish", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Sweep of a session's low** — the bar's low traded under the last Asia session's low and its close came back over it, with
the low holding since: `levelInteraction` reads this bar, `levelState` every bar since the session ended. A close under the
low on this bar reads `broken`.

```json
{ "conditionKey": "ASIA_LOW_SWEPT_AND_RECLAIMED", "name": "Swept the last Asia low and closed back over it", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "pAsiaLo_state" }, "op": "is", "label": "swept", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "pAsiaLo_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Absorption at a level** — takers sell into a level and price does not go through it: most of what traded near it was sold,
and the level has been tested or swept and not lost. No metric is named for it; it is `levelFlow` and `levelState` over one
level. The bound of −40, seven sold for every three bought, is an example to test, not a trader's published figure. The flow is
read over the last six bars, so raise `window` for a slower absorption.

```json
{ "conditionKey": "SELLING_ABSORBED_AT_PRIOR_DAY_LOW", "name": "Takers sold at the previous day low and it held", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "pdl_flow6" }, "op": "lte", "value": -40, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "pdl_state" }, "op": "in", "labels": ["tested", "swept"], "hold": { "atLeast": 1, "of": 1 } } ] } }
```

Buying absorbed at the previous day high, the mirror:

```json
{ "conditionKey": "BUYING_ABSORBED_AT_PRIOR_DAY_HIGH", "name": "Takers bought at the previous day high and it held", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "pdh_flow6" }, "op": "gte", "value": 40, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "pdh_state" }, "op": "in", "labels": ["tested", "swept"], "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Sweep of a liquidity pool** — two forms. On ONE candle, the bar's high traded through the nearest
buyside pool above price and its close came back under it: `levelInteraction` over `LIQUIDITY_POOL_ABOVE`
reads `reject_from_below` (sellside: `reject_from_above` on `LIQUIDITY_POOL_BELOW`). Over TWO candles, a
close beyond the pool retires it (`poolAbove_state` reads `broken` on that bar) and the next bar closes back:
from that next bar `poolAbove` already reads the next pool up, so the second bar is read through the
retired pool instead — `LIQUIDITY_POOL_ABOVE_RETIRED` (`poolAboveRetired`) is the pool the previous bar's
close retired, on that one bar only, and its `levelState` (`poolAboveRetired_state`) reads `swept` when
this bar's close is back at or under it and `broken` while it is still beyond. The "same or next candle" sweep is an `ANY` over the two. The
retired pool is a level, so `poolAboveRetired_lvl is "reject_from_above"` reads a retest that held after
the breakout, and `dist_poolAboveRetired` how far the close sits from it.

```json
{ "conditionKey": "BUYSIDE_POOL_SWEPT", "name": "Swept the buyside pool and closed back under it", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "poolAbove_lvl" }, "op": "is", "label": "reject_from_below", "hold": { "atLeast": 1, "of": 1 } } }
```

```json
{ "conditionKey": "SELLSIDE_POOL_SWEPT", "name": "Swept the sellside pool and closed back over it", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } } }
```

**The first sweep of a pool that has stood N bars.** At exact contact a bar rarely touches a pool without passing it,
so the touch count is in practice the wick sweeps the pool has survived: on the sweeping bar `poolBelow_touches` reads 1 for
its first. The pool's age reads how long it stood: 0 on the bar that confirms it, `equalBars` bars after the newer
pivot, restarting with whichever pool is nearest — so "a pool held 20 bars" is `poolBelow_age gte 20`, never a held
"age increased". Old, untouched liquidity on its first sweep:

```json
{ "conditionKey": "SELLSIDE_FIRST_SWEEP_OF_STANDING_POOL", "name": "First sweep of a sellside pool that has stood 20 bars", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_touches" }, "op": "lte", "value": 1, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_age" }, "op": "gte", "value": 20, "hold": { "atLeast": 1, "of": 1 } } ] } }
```

The same or next candle, on either side:

```json
{ "conditionKey": "BUYSIDE_POOL_SWEPT_TWO_BAR", "name": "Swept the buyside pool and closed back under it, on the same or the next candle", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolAbove_lvl" }, "op": "is", "label": "reject_from_below", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolAboveRetired_state" }, "op": "is", "label": "swept", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

```json
{ "conditionKey": "SELLSIDE_POOL_SWEPT_TWO_BAR", "name": "Swept the sellside pool and closed back over it, on the same or the next candle", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowRetired_state" }, "op": "is", "label": "swept", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Held sweeps and the sweep-then-CHoCH entry.** A market-structure column read one or two fixed slots holds inside
the 200-bar look-back reserve — its `conditionHold.maxWindow` serves 199 closes for a value and 198 for a
`levelInteraction` at the default knobs (less where a deeper `equalBars` or `swingLength` needs more bars, or the
column is finer than the strategy: 188 at 5m on a 1h strategy) — so "a sweep
within the last N closes" is one held clause, never N offset columns. A held sweep reads the one-candle form on each
counted close:

```json
{ "conditionKey": "SELLSIDE_POOL_SWEPT_WITHIN_20", "name": "Swept the sellside pool and closed back over it, within the last 20 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 20 } } }
```

The canonical Smart Money Concepts entry — liquidity taken, then the internal structure changes character — is an In
order group: the same-or-next-candle sweep on an older close, then `iStructEvt` reading `CHoCH↑` on a later one, both
inside the last 12 closes. The buyside mirror reads `reject_from_below` over `poolAbove_lvl`,
`poolAboveRetired_state` and `CHoCH↓`.

```json
{ "conditionKey": "SELLSIDE_SWEEP_THEN_CHOCH_UP", "name": "Swept the sellside pool, then the internal structure changed character up, within 12 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "SEQUENCE", "within": 12, "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
      { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowRetired_state" }, "op": "is", "label": "swept", "hold": { "atLeast": 1, "of": 1 } } ] },
    { "kind": "clause", "column": { "sectionKey": null, "header": "iStructEvt" }, "op": "is", "label": "CHoCH↑", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Order-block pullback.** The Smart Money Concepts continuation entry — a break of structure, then price pulls back into
the order block that break formed — is an In order group: `structEvt` reading `BOS↑` on an older close, then the
bar's low trading back into the newest bullish swing block while its close holds at or above the block's top, inside
the last 24 closes. Both labels are named: a close above the top is a reject, and a touch at the default `buffer` is a
close exactly on it. The order-block columns read the NEWEST block of their bias, which the break itself formed, so the
second step tests that block. `obBullHi_age lte 24` keeps the step on a block no older than the window. The bearish mirror
reads `BOS↓`, `obBearLo_lvl in ["touch_from_below","reject_from_below"]` and `obBearLo_age`. A bar that trades on through
the block's far edge uses it up, and from the next bar the columns read the next newest block of the bias, or nothing.

```json
{ "conditionKey": "BOS_UP_THEN_PULLBACK_INTO_ORDER_BLOCK", "name": "Broke structure up, then pulled back into the order block it formed, within 24 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "SEQUENCE", "within": 24, "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "structEvt" }, "op": "is", "label": "BOS↑", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "obBullHi_lvl" }, "op": "in", "labels": ["touch_from_above", "reject_from_above"], "hold": { "atLeast": 1, "of": 1 } },
      { "kind": "clause", "column": { "sectionKey": null, "header": "obBullHi_age" }, "op": "lte", "value": 24, "hold": { "atLeast": 1, "of": 1 } } ] } ] } }
```

These are the platform's order blocks, LuxAlgo Smart Money Concepts' structure-break blocks. The structure-zone set
(`STRUCT_ZONES`) holds fair value gaps alone, so an order-block setup reads the columns above, and a fair value gap
setup reads `STRUCT_ZONES`.

## Volume nodes, the last move and inverse gaps

A low-volume node is a price a profile passed quickly, a high-volume node one it stayed at. A move is the stretch
between the latest decided swing high and swing low. An inverse gap is a fair value gap a close went through, which then
stands for the other side. Each key's gloss (`list_strategy_vocabulary`) says when it is absent. The three recipes read
these columns:

| Reads | Column | Header |
|---|---|---|
| What price did at the previous day's thin price | `{ "metric": "PRIOR_DAY_LVN_BELOW", "transformId": "levelState", "timeframe": { "rel": "anchor" } }` | `pdLvnBelow_state` |
| How far the close is above it | `{ "metric": "PRIOR_DAY_LVN_BELOW", "transformId": "distance", "timeframe": { "rel": "anchor" } }` | `dist_pdLvnBelow` |
| This bar against the move's point of control | `{ "metric": "MOVE_VPOC", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" }, "leftBars": 10, "rightBars": 10 }` | `moveVPOC_l10r10_lvl` |
| The bars that reached it since the move was decided | `{ "metric": "MOVE_VPOC", "transformId": "levelTouches", "timeframe": { "rel": "anchor" }, "leftBars": 10, "rightBars": 10 }` | `moveVPOC_l10r10_touches` |
| This bar against the top of the inverse gap below | `{ "metric": "INVERSE_GAP_SUPPORT_HIGH", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `igapSupHi_lvl` |
| The bars since a close turned that gap | `{ "metric": "INVERSE_GAP_SUPPORT_HIGH", "transformId": "levelAge", "timeframe": { "rel": "anchor" } }` | `igapSupHi_age` |

**Pullback to the previous day's thin price** — a bar since the day ended traded down to the nearest low-volume node under
the close, and the close is still within 0.3% above it. A pullback that stops short of the node reads `untested`. The node
is always under the close: once a close is through one, the next node down is the nearest. A stop belongs behind the heavy
price below, `PRIOR_DAY_HVN_BELOW` with a buffer, because that level is the heavy price's top.

```json
{ "conditionKey": "PULLBACK_TO_PRIOR_DAY_THIN_PRICE", "name": "Pulled back to the previous day's thin price", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "pdLvnBelow_state" }, "op": "in", "labels": ["tested", "swept"], "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "dist_pdLvnBelow" }, "op": "lte", "value": 0.3, "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**First return to the last move's point of control** — this bar reached the price the move traded most at, from above, and
no bar since the move was decided had. The pair is wide on purpose. At 2/2 the last move is often a few bars long: a new
one replaces it within the hour on 5m, and one of fewer than 11 rows has no node to read. A move is read when it started
in the last 2,300 minutes, so read these at 5m to 1h; on 4h bars most moves began earlier and the column is insufficient
history.

```json
{ "conditionKey": "FIRST_RETURN_TO_MOVE_POC", "name": "First return to the last move's point of control", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "moveVPOC_l10r10_lvl" }, "op": "in", "labels": ["touch_from_above", "reject_from_above"], "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "moveVPOC_l10r10_touches" }, "op": "lte", "value": 1, "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Retest of an inverse gap** — a close went up through a bearish gap in the last 20 bars, and this bar came back to the
gap's top and closed at or above it. A close inside the gap is not a retest that held, and a close under the gap's low
ends it. The stop belongs under `INVERSE_GAP_SUPPORT_LOW`.

```json
{ "conditionKey": "INVERSE_GAP_RETEST", "name": "Retest of an inverse gap that held", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "igapSupHi_lvl" }, "op": "in", "labels": ["touch_from_above", "reject_from_above"], "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "igapSupHi_age" }, "op": "lte", "value": 20, "hold": { "atLeast": 1, "of": 1 } } ] } }
```
