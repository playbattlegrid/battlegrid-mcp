# Trader setups — five whole strategies

Five setups that public traders describe, each written as one whole strategy: the report, the conditions, the entry, the
bracket and the exit policy, long and short.

**What these are.** Each is the platform's own reading of a public page. No trader named here wrote, checked or endorsed
it, and none publishes the numbers it needs. Nothing here says what one earns. How often one fired is stated on the
bars it was counted on, and says nothing of other days. Preview it on the coins the player trades, and tell the player
which numbers are ours.

**How to use one.** Each block is the complete input of `stage_strategy_draft` for a new strategy. Change the name, then
stage it, read its diagnostics and preview it as `strategy-authoring` says. Vocabulary moves with deploys: a refusal
names what moved, and discovery gives its name today.

## Setups after public traders

Four things are the same in all five:

- Entry is at the close of the bar that completes the setup.
- `LONG_SETUP` carries the verdict `UP` and `SHORT_SETUP` the verdict `DOWN`. `SETUP_VALID` is required and reads either
  (the skill body, *Building block or inline*).
- One target closes the whole position. Break-even, trailing, time decay and the time exit are off, because no page asks
  for them: the stop and the target are the setup's own.
- A clause over order flow is `UNRESOLVED` while a minute it reads was missed. Then the setup does not trade.

**Risk per trade is the agent's, not the strategy's.** Set it on the agent (`agent-management`). Only the thin-price page
names a figure; for the other four, the source names none and the player's own limit applies.

### Session sweep and gap — after JadeCap, 5m

**Source.** [Intraday Liquidity Volatility Model](https://www.tradezella.com/strategies/intraday-liquidity-volatility-model),
TradeZella's write-up of JadeCap's model. It sets the day's bias from the daily chart, waits for the previous day's, Asia's
or London's high or low to be taken in the New York session, enters on a fair value gap, puts the stop beyond the sweep
and targets the liquidity on the other side.

```json stage_strategy_draft
{
  "draftVersion": 0,
  "axes": {
    "IDENTITY": {"name": "Session Sweep and Gap", "description": "Trades the return into a fair value gap after New York takes a session or previous-day low or high, with the daily swing trend.", "tagline": "A swept level, then a gap"},
    "TIMEFRAME_PROFILE": {"timeframe": "5m"},
    "REPORT": { "sections": [ {"kind": "custom", "title": "Session sweep", "benchmarkTicker": null, "quoteTicker": null, "marketScope": null, "notes": null, "columns": [
      {"metric": "KZ_NY_AM_ACTIVE", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "DAY_OF_WEEK", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "SWING_FRACTAL_LABEL", "transformId": "value", "timeframe": {"abs": "1d"}},
      {"metric": "PDL", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_ASIA_LOW", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_LONDON_LOW", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PDH", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_ASIA_HIGH", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_LONDON_HIGH", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "ZONE_SUPPORT_HIGH", "transformId": "levelAge", "timeframe": {"rel": "anchor"}},
      {"metric": "ZONE_SUPPORT_HIGH", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "LOW"}]},
      {"metric": "ZONE_SUPPORT_LOW", "transformId": "distance", "timeframe": {"rel": "anchor"}},
      {"metric": "ZONE_RESIST_LOW", "transformId": "levelAge", "timeframe": {"rel": "anchor"}},
      {"metric": "ZONE_RESIST_LOW", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "HIGH"}]},
      {"metric": "ZONE_RESIST_HIGH", "transformId": "distance", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_LONDON_LOW", "transformId": "sweepExtreme", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_LONDON_HIGH", "transformId": "sweepExtreme", "timeframe": {"rel": "anchor"}},
      {"metric": "PDH", "transformId": "nearestLevel", "timeframe": {"rel": "anchor"}, "side": "above", "levels": [{"metric": "PRIOR_ASIA_HIGH", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_LONDON_HIGH", "timeframe": {"rel": "anchor"}}, {"metric": "LIQUIDITY_POOL_ABOVE", "timeframe": {"rel": "anchor"}}]},
      {"metric": "PDL", "transformId": "nearestLevel", "timeframe": {"rel": "anchor"}, "side": "below", "levels": [{"metric": "PRIOR_ASIA_LOW", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_LONDON_LOW", "timeframe": {"rel": "anchor"}}, {"metric": "LIQUIDITY_POOL_BELOW", "timeframe": {"rel": "anchor"}}]} ] } ] },
    "CONDITIONS": { "conditions": [
      {"conditionKey": "NEW_YORK_MORNING", "name": "New York morning on a weekday", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "dayOfWeek"}, "op": "between", "low": 1, "high": 5, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "PRIOR_DAY_LOW_SWEPT_THEN_GAP", "name": "The previous day's low swept in New York, a bullish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pdl_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_low_spread"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneSupLo"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "ASIA_LOW_SWEPT_THEN_GAP", "name": "Asia's low swept in New York, a bullish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pAsiaLo_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_low_spread"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneSupLo"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "LONDON_LOW_SWEPT_THEN_GAP", "name": "London's low swept in New York, a bullish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pLondonLo_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneSupHi_low_spread"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneSupLo"}, "op": "gte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "PRIOR_DAY_HIGH_SWEPT_THEN_GAP", "name": "The previous day's high swept in New York, a bearish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pdh_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_high_spread"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneResHi"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "ASIA_HIGH_SWEPT_THEN_GAP", "name": "Asia's high swept in New York, a bearish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pAsiaHi_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_high_spread"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneResHi"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "LONDON_HIGH_SWEPT_THEN_GAP", "name": "London's high swept in New York, a bearish gap, then a return to it", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "SEQUENCE", "within": 12, "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "pLondonHi_state"}, "op": "enters", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}} ] },
          {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_age"}, "op": "between", "low": 1, "high": 1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "clause", "column": {"sectionKey": null, "header": "zoneResLo_high_spread"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}},
            {"kind": "clause", "column": {"sectionKey": null, "header": "dist_zoneResHi"}, "op": "lte", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } ] } },
      {"conditionKey": "LONG_SETUP", "name": "Long: a swept low and a retested gap in a daily uptrend", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "NEW_YORK_MORNING"},
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_1d"}, "op": "in", "labels": ["HH", "HL"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "conditionRef", "conditionKey": "PRIOR_DAY_LOW_SWEPT_THEN_GAP"},
            {"kind": "conditionRef", "conditionKey": "ASIA_LOW_SWEPT_THEN_GAP"},
            {"kind": "conditionRef", "conditionKey": "LONDON_LOW_SWEPT_THEN_GAP"} ] } ] } },
      {"conditionKey": "SHORT_SETUP", "name": "Short: a swept high and a retested gap in a daily downtrend", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "NEW_YORK_MORNING"},
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_1d"}, "op": "in", "labels": ["LL", "LH"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
            {"kind": "conditionRef", "conditionKey": "PRIOR_DAY_HIGH_SWEPT_THEN_GAP"},
            {"kind": "conditionRef", "conditionKey": "ASIA_HIGH_SWEPT_THEN_GAP"},
            {"kind": "conditionRef", "conditionKey": "LONDON_HIGH_SWEPT_THEN_GAP"} ] } ] } },
      {"conditionKey": "SETUP_VALID", "name": "Either side of the setup", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "LONG_SETUP"},
          {"kind": "conditionRef", "conditionKey": "SHORT_SETUP"} ] } } ] },
    "ENTRY": {"entry": {"trigger": "ON_CANDLE_CLOSE"}},
    "TRADE_LEVEL_POLICY": { "minStopLossAtrMultiple": 0.5, "maxStopLossAtrMultiple": 5, "minRiskRewardRatio": 1.5, "minAtrPct": 0.1, "tradeBracket": {
      "LONG": {"stop": {"kind": "LEVEL", "level": {"metric": "PRIOR_LONDON_LOW", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "sweepExtreme"}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "PDH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "nearestLevel", "side": "above", "levels": [{"metric": "PRIOR_ASIA_HIGH", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_LONDON_HIGH", "timeframe": {"rel": "anchor"}}, {"metric": "LIQUIDITY_POOL_ABOVE", "timeframe": {"rel": "anchor"}}], "includeSwept": false}}}, "closePct": 100}]}},
      "SHORT": {"stop": {"kind": "LEVEL", "level": {"metric": "PRIOR_LONDON_HIGH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "sweepExtreme"}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "PDL", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "nearestLevel", "side": "below", "levels": [{"metric": "PRIOR_ASIA_LOW", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_LONDON_LOW", "timeframe": {"rel": "anchor"}}, {"metric": "LIQUIDITY_POOL_BELOW", "timeframe": {"rel": "anchor"}}], "includeSwept": false}}}, "closePct": 100}]}} } },
    "POSITION_MANAGEMENT": {"breakEvenEnabled": false, "breakEvenTriggerR": 1, "trailingEnabled": false, "trailingTriggerR": 1.25, "trailingGivebackPct": 35, "trailingBufferPct": 0.15, "timeDecayEnabled": false, "timeDecayGracePeriodMinutes": 120, "timeDecayIntervalMinutes": 60, "timeDecayTightenPct": 10, "timeDecayMaxTightenPct": 40, "timeDecayStaleThresholdTpProgressPct": 25, "decisionInvalidationExitEnabled": false, "timeExitEnabled": false, "timeExitAfterMinutes": 1440, "timeExitProfitGate": "ANY"}
  }
}
```

| The page | The condition |
|---|---|
| New York, 9:30 to 11:30 | `NEW_YORK_MORNING`: the platform's New York AM window, 09:30 to 11:00, on a weekday |
| Bias from the daily chart | the newest daily swing is a higher high or a higher low |
| A session level is taken in New York | on a bar of that window, the previous day's, Asia's or London's low goes from not swept to `swept`: price traded under it and closed back over it. Each level has a condition of its own |
| A fair value gap after it | the nearest support gap is one bar old, so it completed on the sweeping bar or later |
| Entry in the gap | a later bar trades into the gap and does not close through it, within 12 bars of the sweep |

**One stop for three levels.** The stop rests under London's sweep extreme, the lowest price since London closed. A level
that London had not traded through stands at or under London's low, so a New York bar under it is under London's low too,
and that extreme is the sweep's own. Where a level was broken in London and New York only takes it back, London's low may
have no sweep: then the stop has no price and nothing is traded.

**The stop is often far.** The entry comes up to an hour after the sweep, and the platform builds no stop more than 5 ATR
from it. That is this setup's Hard stop, so a run that left the sweep further behind is not traded.

The gap has to complete before the entry bar opens. A return on the very next bar counts only if price is still in the gap
on the one after it.

**How rare.** Over nine weekday mornings of 2026 (BTC on 26 October, ETH and SOL on 9 November, all three on 16 and 17
November) the conditions held on 8 five-minute closes, in 4 of the mornings. On 4 of the 8 the sweep was more than 5 ATR
away, and on 1 the stop had no price.

**Ours:** weekdays alone, the 12 bars, the 0.1 ATR behind the sweep, the 1.5 risk-reward, the stop band.

### First return to the volume point of control — after Trader Dale, 30m

**Source.** Trader Dale's own posts: [How I trade the POC](https://trader-dale.blogspot.com/2026/01/how-i-trade-poc-after-years-of-volume.html)
(price leaves the point of control, the first test only, a reward of at least one to the risk) and
[a point of control and a fair value gap together](https://trader-dale.blogspot.com/2025/10/trade-of-week-perfect-confluence-volume.html)
(the stop behind heavy volume, the target before the next heavy price). Thirty minutes is the intraday timeframe he
names.

```json stage_strategy_draft
{
  "draftVersion": 0,
  "axes": {
    "IDENTITY": {"name": "First Return to the Volume POC", "description": "Trades the first return to the heaviest price of the last move where a fair value gap meets it, with the move.", "tagline": "The first test of heavy volume"},
    "TIMEFRAME_PROFILE": {"timeframe": "30m"},
    "REPORT": { "sections": [ {"kind": "custom", "title": "Last move", "benchmarkTicker": null, "quoteTicker": null, "marketScope": null, "notes": null, "columns": [
      {"metric": "SWING_FRACTAL_LABEL", "transformId": "value", "timeframe": {"rel": "anchor"}, "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "levelState", "timeframe": {"rel": "anchor"}, "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "levelInteraction", "timeframe": {"rel": "anchor"}, "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "ZONE_SUPPORT_HIGH"}], "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "ZONE_SUPPORT_LOW"}], "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "ZONE_RESIST_LOW"}], "leftBars": 5, "rightBars": 5},
      {"metric": "MOVE_VPOC", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "ZONE_RESIST_HIGH"}], "leftBars": 5, "rightBars": 5},
      {"metric": "PRIOR_DAY_VPOC", "transformId": "nearestLevel", "timeframe": {"rel": "anchor"}, "side": "above", "levels": [{"metric": "PRIOR_WEEK_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_MONTH_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_DAY_HVN_ABOVE", "timeframe": {"rel": "anchor"}}]},
      {"metric": "PRIOR_DAY_VPOC", "transformId": "nearestLevel", "timeframe": {"rel": "anchor"}, "side": "below", "levels": [{"metric": "PRIOR_WEEK_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_MONTH_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_DAY_HVN_BELOW", "timeframe": {"rel": "anchor"}}]} ] } ] },
    "CONDITIONS": { "conditions": [
      {"conditionKey": "LONG_SETUP", "name": "Long: first return to the point of control of a rising move, at a gap", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_l5r5"}, "op": "is", "label": "HH", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_state"}, "op": "exits", "label": "untested", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_lvl"}, "op": "in", "labels": ["touch_from_above", "reject_from_above"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_zoneSupHi_spread"}, "op": "lte", "value": 0.1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_zoneSupLo_spread"}, "op": "gte", "value": -0.1, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SHORT_SETUP", "name": "Short: first return to the point of control of a falling move, at a gap", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_l5r5"}, "op": "is", "label": "LL", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_state"}, "op": "exits", "label": "untested", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_lvl"}, "op": "in", "labels": ["touch_from_below", "reject_from_below"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_zoneResLo_spread"}, "op": "gte", "value": -0.1, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveVPOC_l5r5_zoneResHi_spread"}, "op": "lte", "value": 0.1, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SETUP_VALID", "name": "Either side of the setup", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "LONG_SETUP"},
          {"kind": "conditionRef", "conditionKey": "SHORT_SETUP"} ] } } ] },
    "ENTRY": {"entry": {"trigger": "ON_CANDLE_CLOSE"}},
    "TRADE_LEVEL_POLICY": { "minStopLossAtrMultiple": 0.3, "maxStopLossAtrMultiple": 3, "minRiskRewardRatio": 1, "minAtrPct": 0.2, "tradeBracket": {
      "LONG": {"stop": {"kind": "LEVEL", "level": {"metric": "MOVE_VPOC", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {"leftBars": 5, "rightBars": 5}, "derivation": null}, "bufferAtrMultiple": 0.5}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "PRIOR_DAY_VPOC", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "nearestLevel", "side": "above", "levels": [{"metric": "PRIOR_WEEK_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_MONTH_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_DAY_HVN_ABOVE", "timeframe": {"rel": "anchor"}}], "includeSwept": false}}}, "closePct": 100}]}},
      "SHORT": {"stop": {"kind": "LEVEL", "level": {"metric": "MOVE_VPOC", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {"leftBars": 5, "rightBars": 5}, "derivation": null}, "bufferAtrMultiple": 0.5}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "PRIOR_DAY_VPOC", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "nearestLevel", "side": "below", "levels": [{"metric": "PRIOR_WEEK_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_MONTH_VPOC", "timeframe": {"rel": "anchor"}}, {"metric": "PRIOR_DAY_HVN_BELOW", "timeframe": {"rel": "anchor"}}], "includeSwept": false}}}, "closePct": 100}]}} } },
    "POSITION_MANAGEMENT": {"breakEvenEnabled": false, "breakEvenTriggerR": 1, "trailingEnabled": false, "trailingTriggerR": 1.25, "trailingGivebackPct": 35, "trailingBufferPct": 0.15, "timeDecayEnabled": false, "timeDecayGracePeriodMinutes": 120, "timeDecayIntervalMinutes": 60, "timeDecayTightenPct": 10, "timeDecayMaxTightenPct": 40, "timeDecayStaleThresholdTpProgressPct": 25, "decisionInvalidationExitEnabled": false, "timeExitEnabled": false, "timeExitAfterMinutes": 1440, "timeExitProfitGate": "ANY"}
  }
}
```

| The posts | The condition |
|---|---|
| Price leaves the heavy zone in a move | the newest swing at 5 bars each side is a higher high, so the last move rose |
| The point of control of that move | `MOVE_VPOC`, the heaviest price between the move's two swings |
| Only the first test | its state leaves `untested` on this bar: no bar had reached it since the move was confirmed, a break included |
| Enter as it holds | this bar reached it from above and closed over it |
| Together with a fair value gap | the point of control lies in the nearest support gap, or within 0.1% of it |

**When the move is known.** A swing is confirmed 5 bars after it, and the move's level starts there. A return inside those
bars is not counted. A higher high with no low between lengthens the move, and its new level starts untested.

**The stop** is half an ATR behind the point of control, so behind the heaviest price of the move. A bar that wicked
further than that before closing back has the stop inside it. **The target** is the nearest above of four prices, among
those no bar has reached: the previous day's, week's and month's point of control, and the near edge of the previous day's
nearest heavy node above. Only that one node is tried: once a bar has reached it, the next one out is not. With none left
above, nothing is traded.

**The previous day's level.** `PRIOR_DAY_VPOC` takes the same two clauses, `levelState` and `levelInteraction`, without
the swing pair. It is the day's whole profile and not one move's. On the first bar of the UTC day the reading before it
is of the day before's level, so a first test on that one bar can be missed.

**How rare.** Over 480 thirty-minute closes of BTC, ETH and SOL (24 to 26 October and 7 to 9 and 15 to 17 November 2026)
price returned to an untested point of control with the move and held 6 times. A gap stood with it on 2 of them.

**Ours:** the swing pair of 5 and 5, the 0.1% around the gap, the 0.5 ATR, the stop band.

### Opening-range stop run — after Andrea Cimitan, 5m

**Sources.** [Auction Market Theory Strategy](https://www.tradezella.com/strategies/auction-market-theory-strategy),
TradeZella's write-up of his failed auction: enter when buyers take control after the failed attempt, stop under where
sellers tried, target the other side of the range. The 15 and 30-minute New York opening ranges come from
[a summary of his public interviews](https://blog.pickmytrade.trade/andrea-cimitan-opening-range-breakout-strategy/).

```json stage_strategy_draft
{
  "draftVersion": 0,
  "axes": {
    "IDENTITY": {"name": "Opening Range Stop Run", "description": "Fades a run through one side of the 15-minute New York opening range that large orders on the other side meet.", "tagline": "Stops run, then taken back"},
    "TIMEFRAME_PROFILE": {"timeframe": "5m"},
    "REPORT": { "sections": [ {"kind": "custom", "title": "Opening range", "benchmarkTicker": null, "quoteTicker": null, "marketScope": null, "notes": null, "columns": [
      {"metric": "KZ_NY_AM_ACTIVE", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_ACTIVE", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "DAY_OF_WEEK", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_LOW", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_HIGH", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_LOW", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "LOW"}]},
      {"metric": "NY_OR15_PRIOR_HIGH", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "HIGH"}]},
      {"metric": "RVOL", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "LARGE_BUY_VOL_250K", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "LARGE_SELL_VOL_250K"}]},
      {"metric": "NY_OR15_PRIOR_LOW", "transformId": "sweepExtreme", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_HIGH", "transformId": "sweepExtreme", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_LOW", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "NY_OR15_PRIOR_HIGH", "transformId": "value", "timeframe": {"rel": "anchor"}} ] } ] },
    "CONDITIONS": { "conditions": [
      {"conditionKey": "RANGE_SET", "name": "New York morning on a weekday, after the opening range is complete", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "kzNyAmOn"}, "op": "is", "label": "inside", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "nyOr15On"}, "op": "is", "label": "outside", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "dayOfWeek"}, "op": "between", "low": 1, "high": 5, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "LONG_SETUP", "name": "Long: stops run under the range, and large buyers outweigh large sellers", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "RANGE_SET"},
          {"kind": "clause", "column": {"sectionKey": null, "header": "nyOr15PLo_low_spread"}, "op": "gt", "value": 0, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "nyOr15PLo_state"}, "op": "is", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "RVOL20"}, "op": "gte", "value": 1.5, "hold": {"atLeast": 1, "of": 3}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "largeBuyVol250K_largeSellVol250K_spread"}, "op": "gt", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SHORT_SETUP", "name": "Short: stops run over the range, and large sellers outweigh large buyers", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "RANGE_SET"},
          {"kind": "clause", "column": {"sectionKey": null, "header": "nyOr15PHi_high_spread"}, "op": "lt", "value": 0, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "nyOr15PHi_state"}, "op": "is", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "RVOL20"}, "op": "gte", "value": 1.5, "hold": {"atLeast": 1, "of": 3}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "largeBuyVol250K_largeSellVol250K_spread"}, "op": "lt", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SETUP_VALID", "name": "Either side of the setup", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "LONG_SETUP"},
          {"kind": "conditionRef", "conditionKey": "SHORT_SETUP"} ] } } ] },
    "ENTRY": {"entry": {"trigger": "ON_CANDLE_CLOSE"}},
    "TRADE_LEVEL_POLICY": { "minStopLossAtrMultiple": 0.5, "maxStopLossAtrMultiple": 4, "minRiskRewardRatio": 1, "minAtrPct": 0.1, "tradeBracket": {
      "LONG": {"stop": {"kind": "LEVEL", "level": {"metric": "NY_OR15_PRIOR_LOW", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "sweepExtreme"}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "NY_OR15_PRIOR_HIGH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": null}}, "closePct": 100}]}},
      "SHORT": {"stop": {"kind": "LEVEL", "level": {"metric": "NY_OR15_PRIOR_HIGH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "sweepExtreme"}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "LEVEL", "level": {"metric": "NY_OR15_PRIOR_LOW", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": null}}, "closePct": 100}]}} } },
    "POSITION_MANAGEMENT": {"breakEvenEnabled": false, "breakEvenTriggerR": 1, "trailingEnabled": false, "trailingTriggerR": 1.25, "trailingGivebackPct": 35, "trailingBufferPct": 0.15, "timeDecayEnabled": false, "timeDecayGracePeriodMinutes": 120, "timeDecayIntervalMinutes": 60, "timeDecayTightenPct": 10, "timeDecayMaxTightenPct": 40, "timeDecayStaleThresholdTpProgressPct": 25, "decisionInvalidationExitEnabled": false, "timeExitEnabled": false, "timeExitAfterMinutes": 1440, "timeExitProfitGate": "ANY"}
  }
}
```

| The pages | The condition |
|---|---|
| The New York opening range | `RANGE_SET`: 09:45 to 11:00 New York time on a weekday, when the range read is today's |
| Price runs the stops under it | this bar traded under the range's low, and the low reads `swept`: the close is back over it |
| On aggressive volume | one of the last three bars traded at least 1.5 times its usual volume, so a run taken back a bar later counts |
| Buyers take control | in orders of $250,000 or more, more was bought than sold on the bar |

**The 30-minute range.** Replace every name in the left column by the one beside it. The range is then complete at 10:00.

| 15 minutes | 30 minutes |
|---|---|
| `NY_OR15_ACTIVE` | `NY_CASH_OPEN_ACTIVE` |
| `NY_OR15_PRIOR_LOW` | `NY_CASH_OPEN_PRIOR_LOW` |
| `NY_OR15_PRIOR_HIGH` | `NY_CASH_OPEN_PRIOR_HIGH` |
| `nyOr15On` | `nyCashOn` |
| `nyOr15PLo` | `nyCashPLo` |
| `nyOr15PHi` | `nyCashPHi` |

**The size of a large order depends on the coin.** On a coin where few orders reach $250,000 the last clause is rarely
true. Use the `_50K` tier there.

**How rare.** Over the nine mornings named under *Session sweep and gap*, everything but the large orders held on 7
five-minute closes, in 5 of the mornings. Those bars state no large order, and the last clause can only make it rarer.

**Ours:** the relative-volume clause, which puts a number on aggressive volume; weekdays alone, because the pages trade
a stock market's open; the 1.5 times, the three bars, the tier, the 0.1 ATR, the risk-reward of 1, the stop band.

### Pullback to a thin price — after Fabio Valentini, 5m

**Source.** [Auction Market Theory + LVN Strategy](https://www.tradezella.com/strategies/auction-market-strategy),
TradeZella's write-up of his trend model: a market out of balance, a pullback into a low-volume node of the impulse,
entry only on aggression, a stop just beyond the aggressive print, and 0.25% to 0.5% of the account per trade.

```json stage_strategy_draft
{
  "draftVersion": 0,
  "axes": {
    "IDENTITY": {"name": "Pullback to a Thin Price", "description": "Joins a move away from the previous day's value where it returns to a price little was traded at and large orders resume.", "tagline": "Out of balance, thin price, aggression"},
    "TIMEFRAME_PROFILE": {"timeframe": "5m"},
    "REPORT": { "sections": [ {"kind": "custom", "title": "Impulse", "benchmarkTicker": null, "quoteTicker": null, "marketScope": null, "notes": null, "columns": [
      {"metric": "PRIOR_DAY_VVAH", "transformId": "distance", "timeframe": {"rel": "anchor"}},
      {"metric": "PRIOR_DAY_VVAL", "transformId": "distance", "timeframe": {"rel": "anchor"}},
      {"metric": "SWING_FRACTAL_LABEL", "transformId": "value", "timeframe": {"rel": "anchor"}, "leftBars": 10, "rightBars": 10},
      {"metric": "MOVE_LVN_BELOW", "transformId": "levelState", "timeframe": {"rel": "anchor"}, "leftBars": 10, "rightBars": 10},
      {"metric": "MOVE_LVN_ABOVE", "transformId": "levelState", "timeframe": {"rel": "anchor"}, "leftBars": 10, "rightBars": 10},
      {"metric": "MOVE_LVN_BELOW", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "LOW"}], "leftBars": 10, "rightBars": 10},
      {"metric": "MOVE_LVN_ABOVE", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "HIGH"}], "leftBars": 10, "rightBars": 10},
      {"metric": "LARGE_BUY_VOL_250K", "transformId": "spread", "timeframe": {"rel": "anchor"}, "inputs": [{"metric": "LARGE_SELL_VOL_250K"}]},
      {"metric": "LOW", "transformId": "rollingMin", "timeframe": {"rel": "anchor"}, "window": 3},
      {"metric": "HIGH", "transformId": "rollingMax", "timeframe": {"rel": "anchor"}, "window": 3} ] } ] },
    "CONDITIONS": { "conditions": [
      {"conditionKey": "LONG_SETUP", "name": "Long: above value, back into a thin price of the rise, large buyers lead", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "dist_pdVVAH"}, "op": "gt", "value": 0, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_l10r10"}, "op": "is", "label": "HH", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveLvnBelow_l10r10_low_spread"}, "op": "gt", "value": 0, "hold": {"atLeast": 1, "of": 3}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveLvnBelow_l10r10_state"}, "op": "is", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "largeBuyVol250K_largeSellVol250K_spread"}, "op": "gt", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SHORT_SETUP", "name": "Short: below value, back into a thin price of the fall, large sellers lead", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "dist_pdVVAL"}, "op": "lt", "value": 0, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "fractalLabel_l10r10"}, "op": "is", "label": "LL", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveLvnAbove_l10r10_high_spread"}, "op": "lt", "value": 0, "hold": {"atLeast": 1, "of": 3}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "moveLvnAbove_l10r10_state"}, "op": "is", "label": "swept", "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "largeBuyVol250K_largeSellVol250K_spread"}, "op": "lt", "value": 0, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SETUP_VALID", "name": "Either side of the setup", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "LONG_SETUP"},
          {"kind": "conditionRef", "conditionKey": "SHORT_SETUP"} ] } } ] },
    "ENTRY": {"entry": {"trigger": "ON_CANDLE_CLOSE"}},
    "TRADE_LEVEL_POLICY": { "minStopLossAtrMultiple": 0.3, "maxStopLossAtrMultiple": 3, "minRiskRewardRatio": 2, "minAtrPct": 0.1, "tradeBracket": {
      "LONG": {"stop": {"kind": "LEVEL", "level": {"metric": "LOW", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "windowExtreme", "transformId": "rollingMin", "window": 3}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "R_MULTIPLE", "multiple": 2}, "closePct": 100}]}},
      "SHORT": {"stop": {"kind": "LEVEL", "level": {"metric": "HIGH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "windowExtreme", "transformId": "rollingMax", "window": 3}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "R_MULTIPLE", "multiple": 2}, "closePct": 100}]}} } },
    "POSITION_MANAGEMENT": {"breakEvenEnabled": false, "breakEvenTriggerR": 1, "trailingEnabled": false, "trailingTriggerR": 1.25, "trailingGivebackPct": 35, "trailingBufferPct": 0.15, "timeDecayEnabled": false, "timeDecayGracePeriodMinutes": 120, "timeDecayIntervalMinutes": 60, "timeDecayTightenPct": 10, "timeDecayMaxTightenPct": 40, "timeDecayStaleThresholdTpProgressPct": 25, "decisionInvalidationExitEnabled": false, "timeExitEnabled": false, "timeExitAfterMinutes": 1440, "timeExitProfitGate": "ANY"}
  }
}
```

| The page | The condition |
|---|---|
| Out of balance | the close is above the previous day's volume value area |
| An impulse | the newest swing at 10 bars each side is a higher high, so the last move rose |
| Pullback into a low-volume node | one of the last three bars traded into the nearest thin price of that move, and the node reads `swept`: the close is back over it |
| Only with aggression | in orders of $250,000 or more, more was bought than sold on the bar |

**The pair is wide on purpose.** A thin row needs five heavier rows on each side of it, so a small move has none. A pair of
10 and 10 finds moves large enough on 5m, and is known 50 minutes after the swing.

**The stop** is under the lowest of those three bars, so beyond the dip and beyond the bar that shows the buyers.

**The agent.** With the exposure ceiling at half the account, Small, Medium and Large sizes of `0.5`, `0.75` and `1` lose
0.25%, 0.375% and 0.5% of the account at the stop, which is the range the page names.

**How rare.** Over 1,728 five-minute closes of the same coins, on the days whose day before was held whole (26 October, 9
and 17 November 2026), everything but the large orders held on 20. Those bars state no large order, and the last clause can
only make it rarer.

**Ours:** the pair, the three bars, the tier, the 0.1 ATR behind them, the target at twice the risk, the stop band.

### Absorption at yesterday's low or high — after Carmine Rosato, 5m

**Sources.** [Order Flow Masterclass](https://www.chartfanatics.com/strategies/orderflow-trading-masterclass) at Chart
Fanatics: absorption is when aggressive orders hit the market and the price barely moves.
[Order Flow Strategy Masterclass](https://www.chartacademy.com/masterclass/order-flow-strategy) at Chart Academy: every
trade pays at least 2 to 1, at a level that matters.

```json stage_strategy_draft
{
  "draftVersion": 0,
  "axes": {
    "IDENTITY": {"name": "Absorption at Yesterday's Low or High", "description": "Fades heavy one-sided trading at the previous day's low or high that fails to move price beyond it.", "tagline": "Heavy selling that goes nowhere"},
    "TIMEFRAME_PROFILE": {"timeframe": "5m"},
    "REPORT": { "sections": [ {"kind": "custom", "title": "Absorption", "benchmarkTicker": null, "quoteTicker": null, "marketScope": null, "notes": null, "columns": [
      {"metric": "PDL", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PDH", "transformId": "levelState", "timeframe": {"rel": "anchor"}},
      {"metric": "PDL", "transformId": "levelFlow", "timeframe": {"rel": "anchor"}, "window": 6},
      {"metric": "PDH", "transformId": "levelFlow", "timeframe": {"rel": "anchor"}, "window": 6},
      {"metric": "RVOL", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "CLOSE_LOCATION", "transformId": "value", "timeframe": {"rel": "anchor"}},
      {"metric": "LOW", "transformId": "rollingMin", "timeframe": {"rel": "anchor"}, "window": 6},
      {"metric": "HIGH", "transformId": "rollingMax", "timeframe": {"rel": "anchor"}, "window": 6} ] } ] },
    "CONDITIONS": { "conditions": [
      {"conditionKey": "LONG_SETUP", "name": "Long: heavy selling at yesterday's low is absorbed", "verdict": "UP", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "pdl_state"}, "op": "in", "labels": ["tested", "swept"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "pdl_flow6"}, "op": "lte", "value": -20, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "RVOL20"}, "op": "gte", "value": 1.5, "hold": {"atLeast": 1, "of": 6}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "closeLoc"}, "op": "gt", "value": 0.5, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SHORT_SETUP", "name": "Short: heavy buying at yesterday's high is absorbed", "verdict": "DOWN", "required": false, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ALL", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "clause", "column": {"sectionKey": null, "header": "pdh_state"}, "op": "in", "labels": ["tested", "swept"], "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "pdh_flow6"}, "op": "gte", "value": 20, "hold": {"atLeast": 1, "of": 1}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "RVOL20"}, "op": "gte", "value": 1.5, "hold": {"atLeast": 1, "of": 6}},
          {"kind": "clause", "column": {"sectionKey": null, "header": "closeLoc"}, "op": "lt", "value": 0.5, "hold": {"atLeast": 1, "of": 1}} ] } },
      {"conditionKey": "SETUP_VALID", "name": "Either side of the setup", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
        "definition": {"kind": "group", "op": "ANY", "hold": {"atLeast": 1, "of": 1}, "members": [
          {"kind": "conditionRef", "conditionKey": "LONG_SETUP"},
          {"kind": "conditionRef", "conditionKey": "SHORT_SETUP"} ] } } ] },
    "ENTRY": {"entry": {"trigger": "ON_CANDLE_CLOSE"}},
    "TRADE_LEVEL_POLICY": { "minStopLossAtrMultiple": 0.3, "maxStopLossAtrMultiple": 3, "minRiskRewardRatio": 2, "minAtrPct": 0.1, "tradeBracket": {
      "LONG": {"stop": {"kind": "LEVEL", "level": {"metric": "LOW", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "windowExtreme", "transformId": "rollingMin", "window": 6}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "R_MULTIPLE", "multiple": 2}, "closePct": 100}]}},
      "SHORT": {"stop": {"kind": "LEVEL", "level": {"metric": "HIGH", "timeframe": {"rel": "anchor"}, "bars": null, "offset": 0, "knobs": {}, "derivation": {"kind": "windowExtreme", "transformId": "rollingMax", "window": 6}}, "bufferAtrMultiple": 0.1}, "exitPlan": {"targets": [{"method": {"kind": "R_MULTIPLE", "multiple": 2}, "closePct": 100}]}} } },
    "POSITION_MANAGEMENT": {"breakEvenEnabled": false, "breakEvenTriggerR": 1, "trailingEnabled": false, "trailingTriggerR": 1.25, "trailingGivebackPct": 35, "trailingBufferPct": 0.15, "timeDecayEnabled": false, "timeDecayGracePeriodMinutes": 120, "timeDecayIntervalMinutes": 60, "timeDecayTightenPct": 10, "timeDecayMaxTightenPct": 40, "timeDecayStaleThresholdTpProgressPct": 25, "decisionInvalidationExitEnabled": false, "timeExitEnabled": false, "timeExitAfterMinutes": 1440, "timeExitProfitGate": "ANY"}
  }
}
```

| The pages | The condition |
|---|---|
| A level that matters | the previous day's low |
| Aggressive selling there | of what traded within 0.1% of the low in the last six bars, at least 60 of every 100 were sold |
| Heavy | one of those six bars traded at least 1.5 times its usual volume |
| The price barely moves | the low is `tested` or `swept`, never `broken`, and the bar closes in its upper half |

**The stop** is under the lowest of the six bars the flow is read over. `references/levels.md` states the state and the
flow alone, as *Absorption at a level*, and what a flow reads while a minute is missing.

**How rare.** Over 3,360 five-minute closes of BTC, ETH and SOL (24 to 26 October and 7 to 9 and 15 to 17 November 2026),
the level had traded and everything but the side of the flow held on 90. Those bars do not say who bought and who sold,
and the flow can only make it rarer.

**Ours:** the relative-volume clause, because a flow is a ratio and says nothing of size; the six bars, the 0.1%, the
flow of -20, the 1.5 times, the 0.1 ATR, the stop band.
