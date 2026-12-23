# Levels — touches, breaks, structure and sweeps

Condition recipes for price against a level: a touch or a rejection, a break that held, swing structure,
the Smart Money Concepts levels, a candle pattern at a swing, and a liquidity-pool sweep.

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
- Confirmation recipes
- Swing structure recipes
- Market structure recipes
- Candle at a swing and liquidity-pool sweeps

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
- **Inside or near the support zone** — the nearest-zone distance reads `0` while price is inside the zone,
  so "inside or within 1% above the nearest support zone" is `zones_support_dist between 0 1`;
  `dist_zoneSupHi` is the signed distance to the zone's top and reads below `0` inside it.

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
- **Pullback into the order block after a break of structure** — `obBullHi_lvl is "touch_from_above"` over
  `SWING_BULL_OB_TOP × levelInteraction`, after `structEvt is "BOS↑"` inside an **In order**: the bar's low
  trades back down into the newest bullish swing block and its close holds above the block's top. A close
  into the block is `dist_obBullHi lt 0` AND `dist_obBullLo gt 0`. The whole condition is
  *Order-block pullback* below. A bar whose low goes below the block's bottom uses it up,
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
| Close back under the buyside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_ABOVE_RECLAIMED", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `poolAboveRecl` |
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
  of that clause and `poolAboveRecl is "true"` (sellside `poolBelowRecl`). The whole conditions are
  *Candle at a swing and liquidity-pool sweeps* below.

## Candle at a swing and liquidity-pool sweeps

A candle pattern AT a swing, and a sweep OF a liquidity pool, are compositions of shipped columns — no
one column reads either whole. Each recipe below is a whole condition; adapt its verdict and its `required`,
and keep its shape.

| Intent | Column | Header |
|---|---|---|
| Swing low age at a 21/21 pair | `{ "metric": "SWING_FRACTAL_LOW_BARS_AGO", "transformId": "value", "timeframe": { "rel": "anchor" }, "leftBars": 21, "rightBars": 21 }` | `fractalLoAgo_l21r21` |
| Swing high age at a 21/21 pair | `{ "metric": "SWING_FRACTAL_HIGH_BARS_AGO", "transformId": "value", "timeframe": { "rel": "anchor" }, "leftBars": 21, "rightBars": 21 }` | `fractalHiAgo_l21r21` |
| Pin bar of the bar 21 back | `{ "metric": "CANDLE_PIN", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 21 }` | `pin_o21` |
| Engulfing of the bar 21 back | `{ "metric": "CANDLE_ENGULFING", "transformId": "value", "timeframe": { "rel": "anchor" }, "offset": 21 }` | `engulf_o21` |
| Buyside pool interaction | `{ "metric": "LIQUIDITY_POOL_ABOVE", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `poolAbove_lvl` |
| Sellside pool interaction | `{ "metric": "LIQUIDITY_POOL_BELOW", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `poolBelow_lvl` |
| Closed back under the buyside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_ABOVE_RECLAIMED", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `poolAboveRecl` |
| Closed back over the sellside pool the last bar retired | `{ "metric": "LIQUIDITY_POOL_BELOW_RECLAIMED", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `poolBelowRecl` |
| Bars the sellside pool has been touched or swept | `{ "metric": "LIQUIDITY_POOL_BELOW_TOUCHES", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `poolBelowTouch` |
| Bars the sellside pool has stood | `{ "metric": "LIQUIDITY_POOL_BELOW_AGE", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `poolBelowAge` |
| Internal structure break | `{ "metric": "INTERNAL_STRUCTURE_EVENT", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `iStructEvt` |
| Swing structure break | `{ "metric": "SWING_STRUCTURE_EVENT", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `structEvt` |
| Pullback into the newest bullish swing order block | `{ "metric": "SWING_BULL_OB_TOP", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" } }` | `obBullHi_lvl` |
| Bars since that block's break | `{ "metric": "SWING_BULL_OB_AGE", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `obBullAge` |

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

**Sweep of a liquidity pool** — two forms. On ONE candle, the bar's high traded through the nearest
buyside pool above price and its close came back under it: `levelInteraction` over `LIQUIDITY_POOL_ABOVE`
reads `reject_from_below` (sellside: `reject_from_above` on `LIQUIDITY_POOL_BELOW`). Over TWO candles, a
close beyond the pool retires it (`poolAboveOk` reads false on that bar) and the next bar closes back:
from that next bar `poolAbove` already reads the next pool up, so the second bar is read through the
retired pool instead — `LIQUIDITY_POOL_ABOVE_RETIRED` (`poolAboveRetired`) is the pool the previous bar's
close retired, on that one bar only, and `LIQUIDITY_POOL_ABOVE_RECLAIMED` (`poolAboveRecl`) is true when
this bar's close is back at or under it. The "same or next candle" sweep is an `ANY` over the two. The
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
so the touch count is in practice the wick sweeps the pool has survived: on the sweeping bar `poolBelowTouch` reads 1 for
its first. The pool's age reads how long it stood: 0 on the bar that confirms it, `equalBars` bars after the newer
pivot, restarting with whichever pool is nearest — so "a pool held 20 bars" is `poolBelowAge gte 20`, never a held
"age increased". Old, untouched liquidity on its first sweep:

```json
{ "conditionKey": "SELLSIDE_FIRST_SWEEP_OF_STANDING_POOL", "name": "First sweep of a sellside pool that has stood 20 bars", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowTouch" }, "op": "lte", "value": 1, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowAge" }, "op": "gte", "value": 20, "hold": { "atLeast": 1, "of": 1 } } ] } }
```

The same or next candle, on either side:

```json
{ "conditionKey": "BUYSIDE_POOL_SWEPT_TWO_BAR", "name": "Swept the buyside pool and closed back under it, on the same or the next candle", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolAbove_lvl" }, "op": "is", "label": "reject_from_below", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolAboveRecl" }, "op": "is", "label": "true", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

```json
{ "conditionKey": "SELLSIDE_POOL_SWEPT_TWO_BAR", "name": "Swept the sellside pool and closed back over it, on the same or the next candle", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowRecl" }, "op": "is", "label": "true", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Held sweeps and the sweep-then-CHoCH entry.** A market-structure column read one or two fixed slots holds inside
the 200-bar look-back reserve — its `conditionHold.maxWindow` serves 199 closes for a value and 198 for a
`levelInteraction` at the default knobs (less where a deeper `equalBars` or `swingLength` needs more bars) — so "a sweep
within the last N closes" is one held clause, never N offset columns. A held sweep reads the one-candle form on each
counted close:

```json
{ "conditionKey": "SELLSIDE_POOL_SWEPT_WITHIN_20", "name": "Swept the sellside pool and closed back over it, within the last 20 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 20 } } }
```

The canonical Smart Money Concepts entry — liquidity taken, then the internal structure changes character — is an In
order group: the same-or-next-candle sweep on an older close, then `iStructEvt` reading `CHoCH↑` on a later one, both
inside the last 12 closes. The buyside mirror reads `reject_from_below` over `poolAbove_lvl`, `poolAboveRecl` and
`CHoCH↓`.

```json
{ "conditionKey": "SELLSIDE_SWEEP_THEN_CHOCH_UP", "name": "Swept the sellside pool, then the internal structure changed character up, within 12 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "SEQUENCE", "within": 12, "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelow_lvl" }, "op": "is", "label": "reject_from_above", "hold": { "atLeast": 1, "of": 1 } },
      { "kind": "clause", "column": { "sectionKey": null, "header": "poolBelowRecl" }, "op": "is", "label": "true", "hold": { "atLeast": 1, "of": 1 } } ] },
    { "kind": "clause", "column": { "sectionKey": null, "header": "iStructEvt" }, "op": "is", "label": "CHoCH↑", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Order-block pullback.** The Smart Money Concepts continuation entry — a break of structure, then price pulls back into
the order block that break formed — is an In order group: `structEvt` reading `BOS↑` on an older close, then the
bar's low trading back into the newest bullish swing block while its close holds above the block's top, inside the last
24 closes. The order-block columns read the NEWEST block of their bias, which the break itself formed, so the second
step tests that block. `obBullAge lte 24` keeps the step on a block no older than the window. The bearish mirror reads
`BOS↓`, `obBearLo_lvl is "touch_from_below"` and `obBearAge`. A close that goes on through the block's far edge uses it
up, and from the next bar the columns read the next newest block of the bias, or nothing.

```json
{ "conditionKey": "BOS_UP_THEN_PULLBACK_INTO_ORDER_BLOCK", "name": "Broke structure up, then pulled back into the order block it formed, within 24 closes", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "SEQUENCE", "within": 24, "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "structEvt" }, "op": "is", "label": "BOS↑", "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "obBullHi_lvl" }, "op": "is", "label": "touch_from_above", "hold": { "atLeast": 1, "of": 1 } },
      { "kind": "clause", "column": { "sectionKey": null, "header": "obBullAge" }, "op": "lte", "value": 24, "hold": { "atLeast": 1, "of": 1 } } ] } ] } }
```

These are the platform's order blocks, LuxAlgo Smart Money Concepts' structure-break blocks. The structure-zone set
(`STRUCT_ZONES`) holds fair value gaps alone, so an order-block setup reads the columns above, and a fair value gap
setup reads `STRUCT_ZONES`.
