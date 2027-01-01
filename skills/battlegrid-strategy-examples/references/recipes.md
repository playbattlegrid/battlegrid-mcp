# Recipes — copy-adaptable fragments

Column objects for a custom section's `columns[]`, condition fragments for `conditions[]`, and the
coin-selection and discovery shapes an author reaches for while writing a payload.

**Shapes are binding. Tokens are illustrations** — re-discover every metric, transform and parameter
against the live tools (`list_strategy_categories`, `list_strategy_vocabulary`,
`get_metric_construction_hints`, `get_strategy_column_contract`) before staging. A recipe is a
worked shape, never a substitute for discovery.

Read `## Header grammar` and `## Conditions` in the skill body first: how a column's header is
generated, how event columns resolve, what `{abs: …}` binds, and which classifications are states
rather than events all live there. This document assumes them.

**Contents**
- Column recipes
- Cross detection
- One-clause condition recipes
- Board-relative rank recipes
- Cross-venue and perp/spot basis
- Coin pairs
- Market and stablecoin subjects
- Liquidations
- Coin selection
- Discovery fields worth reading

## Column recipes

| Intent | Column | Header it generates |
|---|---|---|
| Live traded price | `{ "metric": "LAST", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `last` |
| Momentum build-up | `{ "metric": "RSI14", "transformId": "trajectory", "timeframe": { "rel": "anchor" }, "window": 4 }` | `RSI14_t3…_now`, `RSI14_trend` |
| Closed-bar-only trajectory | add `"bars": "closed"` to any trajectory | same, drawn from closed bars |
| Extension from trend | `{ "metric": "SMA50", "transformId": "distance", "timeframe": { "rel": "anchor" } }` | `dist_SMA50` (signed %) |
| Touch of the 20 EMA within half an ATR | `{ "metric": "EMA20", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" }, "touchAtr": 0.5 }` | `EMA20_lvl_a0.5` — a column carries a buffer or an ATR multiple, never both |
| Touch of VWAP within 10 bps | `{ "metric": "VWAP", "transformId": "levelInteraction", "timeframe": { "rel": "anchor" }, "buffer": 10 }` | `VWAP_lvl_b10` |
| Funding paid over a day | `{ "metric": "FUNDING_RATE", "transformId": "aggregate", "timeframe": { "rel": "anchor" }, "window": 24 }` | `rate_mean24` |
| Chop filter on the entry rung | `{ "metric": "CLOSE", "transformId": "efficiency", "timeframe": { "rel": "lower" }, "window": 4, "bars": "closed" }` | `close_ltf_er` (≥0.6 directional; 4 changes, the last 5 closes) |
| One-bar volume concentration | `{ "metric": "VOLUME", "transformId": "maxShare", "timeframe": { "rel": "lower" }, "window": 4, "bars": "closed" }` | `volBase_ltf_maxShare` |
| Room to structure | `{ "metric": "ZONE_RESIST_LOW", "transformId": "distance", "timeframe": { "rel": "regime" } }` | `dist_zoneResLo_htf` |
| Last **closed** daily read | `{ "metric": "RSI14", "transformId": "value", "timeframe": { "abs": "1d" }, "bars": "closed" }` | `RSI14_1d` — the newest completed daily bar |
| Momentum lead over BTC | `{ "metric": "RSI14", "transformId": "relativeTo", "timeframe": { "rel": "anchor" } }` | `RSI14_BTC_rel` — RSI minus BTC's RSI, in points. A price in another coin is a section, not a column: *Coin pairs* below |

## Cross detection

`crossDetect` is the transform that turns a pair into an EVENT column — it prints on the crossing bar
and is null otherwise:

```json
{ "metric": "MACD_HIST", "transformId": "crossDetect", "timeframe": { "rel": "anchor" } }
```

An event column is a trigger inside a carrier, never a standing state; pair it with a persistent
state for regime. The skill body's `## Header grammar` states that rule and is the authority on it —
a condition that reads a `crossDetect` column as a state reads FALSE on nearly every bar, because a null reads FALSE.

## One-clause condition recipes

Each is one clause over one column; the operators, and how an edge is counted, are the skill body's
`## Conditions`.

- **Close crossed above the 20 SMA** — `dist_SMA20 crossesAbove 0` (the Moving Averages module).
  `dist_SMA20` is the close's distance from the average, so crossing 0 is the close crossing it.
- **RSI entered overbought** — `RSI14_zone enters "overbought"` (the RSI module).
- **Squeeze released** — `kcSqueeze exits "on"`, over a `KC_SQUEEZE` value column.
- **New 20-bar high** — `donchianHi20 increased`, over a `DONCHIAN_UPPER` value column.
- **Close above the prior 20-bar high (Donchian / Turtle breakout)** — `dist_donchianHiPrior20 crossesAbove 0`,
  over a `DONCHIAN_UPPER_PRIOR × distance` column: Pine's `ta.crossover(close, ta.highest(high, 20)[1])`,
  TRUE on the first close of a breakout run. `dist_donchianHiPrior20 gt 0` is Pine's
  `close > ta.highest(high, 20)[1]` and holds on every close of the run. Mirror with
  `dist_donchianLoPrior20 crossesBelow 0` / `lt 0` over `DONCHIAN_LOWER_PRIOR`.
- **Failed breakout of the prior 20-bar high** — `donchianHiPrior20_lvl is "reject_from_below"`, over a
  `DONCHIAN_UPPER_PRIOR × levelInteraction` column: the high pierced the prior 20-bar high and the close
  came back under it. `dist_donchianHiPrior20 crossesBelow 0` is a different read; the skill body's
  `## Conditions` states what it means.
- **Near the all-time high** — `dist_ath gt -3`, over an `ATH × distance` column: the close is within 3% below the
  coin's all-time high, or past it (Pine's `ta.max(high)[1]` over the venue's whole history). The distance is
  negative below the level, and `dist_ath crossesAbove 0` is the first close above a new all-time high.
- **RSI crossed above 50 within the last 3 closes** — `RSI14_now crossesAbove 50` holding
  `{ "atLeast": 1, "of": 3 }`.
- **Close crossed above a 100 EMA** (a length with no stored point) — `close_close_ema100_spread crossesAbove 0`,
  over `CLOSE × spread` with the operand `{ "metric": "CLOSE", "transformId": "ema", "window": 100 }`: the close's
  signed % gap from `ta.ema(close, 100)`. A stored length keeps its own code: the 20 SMA is `dist_SMA20`.
- **EMA 34 crossed above EMA 89** — `close_ema34_close_ema89_spread crossesAbove 0`, over `CLOSE × ema` at
  `window: 34` chained into `spread` with the operand `{ "metric": "CLOSE", "transformId": "ema", "window": 89 }`:
  Pine's `ta.crossover(ta.ema(close, 34), ta.ema(close, 89))`.
- **Two crosses of the 20 EMA in 10 bars** — `dist_EMA20 crossesAbove 0` holding
  `{ "atLeast": 2, "of": 10 }`: the close crossed above the average on at least 2 of the last 10 closes.

## Board-relative rank recipes

`rank` turns any column into an ordinal across the scanned board. Ordering semantics: `hi` most
positive, `lo` most negative, `far`/`near` by magnitude (offered only where sign matters), and
`lte N` reads as "top N".

| Intent | Column | Header |
|---|---|---|
| Most volatile on the board | `{ "metric": "ATR_PCT", "transformId": "rank", "timeframe": { "rel": "anchor" }, "ordering": "hi" }` | `atrPct_rank_hi` (1 = most volatile) |
| Biggest movers, sign-agnostic | `{ "metric": "CLOSE_CHANGE", "transformId": "rank", "timeframe": { "rel": "anchor" }, "ordering": "far" }` | `closeChg_rank_far` |
| Most extended from VWAP | `{ "metric": "VWAP", "transformId": "distance", "chainedTransformId": "rank", "timeframe": { "rel": "anchor" }, "ordering": "far" }` | `dist_VWAP_rank_far` |

Confirm every rank ordering against `get_metric_construction_hints({ metric }).rankOrderings` — it is
present only where rank is composable on that metric, and is already range-gated server-side. Read
the offered set; never derive one from the metric's native output.

## Cross-venue and perp/spot basis

| Intent | Column | Header |
|---|---|---|
| Perp premium to oracle | `{ "metric": "MARK", "transformId": "spread", "timeframe": { "rel": "anchor" }, "inputs": [{ "metric": "ORACLE" }] }` | `mark_oracle_spread` |
| Basis to Binance spot | `{ "metric": "MARK", "transformId": "spread", "timeframe": { "rel": "anchor" }, "inputs": [{ "metric": "SPOT_CLOSE_BN" }] }` | `mark_bnClose_spread` |
| Basis to Coinbase spot | same with `{ "metric": "SPOT_CLOSE_CB" }` | `mark_cbClose_spread` |

A positive basis that is widening while price stalls is perp-led; the flow playbooks use it as the
fragility read.

## Coin pairs

A pair section holds one coin's price in another, TradingView's `BTCUSDT/ETHUSDT`: `close` is BTC's
close divided by ETH's on the same bar. `quoteTicker` is the coin it is priced in. Two forms, and only
the subject keys differ:

- **one fixed pair on every row** — `"benchmarkTicker": "BTC", "quoteTicker": "ETH"`: a gate every coin
  reads the same;
- **every coin priced in one** — `"benchmarkTicker": null, "quoteTicker": "BTC"`: SOL's row reads
  SOL/BTC and AVAX's reads AVAX/BTC. BTC's own row reads 1 on every bar.

The columns are the ones a coin section takes, over closes. A pair has no high, low or volume, so
`rollingMax` over `CLOSE` is its breakout level, never over `HIGH`:

| Intent | Column | Header it generates |
|---|---|---|
| Price of one coin in the other | `{ "metric": "CLOSE", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `close` |
| Percent from its 7-day average | `{ "metric": "CLOSE", "transformId": "spread", "timeframe": { "abs": "1d" }, "bars": "closed", "inputs": [{ "metric": "CLOSE", "transformId": "aggregate", "window": 7 }] }` | `close_1d_close_mean7_spread` — signed %, so 3 is "3% above" |
| Change over 7 days | `{ "metric": "CLOSE", "transformId": "roc", "timeframe": { "abs": "1d" }, "bars": "closed", "window": 7 }` | `close_1d_roc7` (signed %) |
| RSI of the pair | `{ "metric": "CLOSE", "transformId": "rsi", "timeframe": { "rel": "anchor" }, "window": 14 }` | `close_rsi14` — a coin's stored RSI has no pair counterpart, so read the RSI of the close |
| EMA 20 against EMA 50 | `{ "metric": "CLOSE", "transformId": "ema", "chainedTransformId": "spread", "timeframe": { "rel": "anchor" }, "window": 20, "inputs": [{ "metric": "CLOSE", "transformId": "ema", "window": 50 }] }` | `close_ema20_close_ema50_spread` — `crossesAbove 0` is the cross |
| New 20-bar high by close | `{ "metric": "CLOSE", "transformId": "rollingMax", "chainedTransformId": "distance", "timeframe": { "rel": "anchor" }, "window": 20, "offset": 1 }` | `dist_close_o1_max20` — `crossesAbove 0` is the breakout |
| Stretched against its own history | `{ "metric": "CLOSE", "transformId": "zscore", "timeframe": { "rel": "anchor" }, "window": 20 }` | `close_z20` — above 2 is rich |
| MACD of the pair | `{ "metric": "MACD_HIST", "transformId": "value", "timeframe": { "rel": "anchor" } }` | `MACDhist` — `crossesAbove 0` is the bullish cross |

**"BTC/ETH 3% above its 7-day average"** — the fixed pair and the condition that reads it:

```json
{ "kind": "custom", "title": "BTC in ETH", "benchmarkTicker": "BTC", "quoteTicker": "ETH", "marketScope": null, "notes": null,
  "columns": [
    { "metric": "CLOSE", "transformId": "value", "timeframe": { "rel": "anchor" } },
    { "metric": "CLOSE", "transformId": "spread", "timeframe": { "abs": "1d" }, "bars": "closed", "inputs": [{ "metric": "CLOSE", "transformId": "aggregate", "window": 7 }] } ] }
```

```json
{ "conditionKey": "BTC_ETH_STRETCHED", "name": "BTC/ETH 3% above its 7-day average", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "close_1d_close_mean7_spread" }, "op": "gte", "value": 3, "hold": { "atLeast": 1, "of": 1 } } }
```

"3% this week" can also mean the change over seven days (`close_1d_roc7 gte 3`): ask which one the
player means before staging, because the two disagree whenever the ratio has been trending.

**Coins leading BTC** — every coin priced in BTC, for a long carrier to reference beside the coin's own
trigger:

```json
{ "kind": "custom", "title": "Priced in BTC", "benchmarkTicker": null, "quoteTicker": "BTC", "marketScope": null, "notes": null,
  "columns": [
    { "metric": "CLOSE", "transformId": "spread", "timeframe": { "rel": "anchor" }, "inputs": [{ "metric": "CLOSE", "transformId": "ema", "window": 50 }] },
    { "metric": "CLOSE", "transformId": "rsi", "timeframe": { "rel": "anchor" }, "window": 14 } ] }
```

`close_close_ema50_spread gt 0` is the coin above its 50 EMA against BTC, and `close_rsi14 gt 50` its
momentum against BTC. A header carries no pair token, so the same column in a coin section has the same
header: with both in one report, section-qualify the clause (the skill body, `## Header grammar`). A
pair's price is a ratio, never a trade level, so a stop or target reads the coin's own sections.

## Market and stablecoin subjects

A section reads one subject (the skill body, `## Report sections`): the market readings live only on a
section bound to the market at one breadth scope, and the peg only on a section bound to a declared
stablecoin pair. So each recipe here is a whole custom section with the conditions that read it. Every
header is unique to its section, so a clause names it bare (`"sectionKey": null`) on a CREATE. Both
subjects are series from the moment the platform began recording them, so a window reaching before the
first recorded bar reads absent.

**Market regime — trade with the field.** A section bound to the `crypto` scope, reading the share of
crypto coins closing above their own EMA(50), its zone, and net breadth one rung up:

```json
{ "kind": "custom", "title": "Crypto breadth", "benchmarkTicker": null, "quoteTicker": null, "marketScope": "crypto", "notes": null,
  "columns": [
    { "metric": "MKT_ABOVE_EMA", "transformId": "value", "timeframe": { "rel": "anchor" } },
    { "metric": "MKT_ABOVE_EMA", "transformId": "classifyZone", "timeframe": { "rel": "anchor" } },
    { "metric": "MKT_NET", "transformId": "value", "timeframe": { "rel": "regime" } } ] }
```

Headers `mktAboveEma` (%), `mktAboveEma_zone` (`risk-off` at 20 or below, `neutral` between, `risk-on`
at 80 or above) and `mktBreadth_htf` (the up share less the down share on the regime timeframe,
signed). The share above EMA holds its reading for runs of bars while net breadth turns almost every
bar, which is why the zone reads the share and the net is read a rung up. Two building blocks, for a
long carrier to reference beside the coin's own trigger; the short side mirrors them (`risk-off`,
`lt 0`):

```json
{ "conditionKey": "FIELD_RISK_ON", "name": "Crypto field risk-on for 3 closes", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "mktAboveEma_zone" }, "op": "is", "label": "risk-on", "hold": { "atLeast": 3, "of": 3 } } }
```

```json
{ "conditionKey": "FIELD_BROADENING", "name": "More of the field up than down, a rung up", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "mktBreadth_htf" }, "op": "gt", "value": 0, "hold": { "atLeast": 1, "of": 1 } } }
```

**Stablecoin peg — stand down while USDT is off its dollar.** A section bound to `USDT_USD`, reading its
deviation from par, the peg zone, the deviation's path, and its rotation against USDC:

```json
{ "kind": "custom", "title": "USDT peg", "benchmarkTicker": "USDT_USD", "quoteTicker": null, "marketScope": null, "notes": null,
  "columns": [
    { "metric": "PAR_DEV", "transformId": "value", "timeframe": { "rel": "anchor" } },
    { "metric": "PAR_DEV", "transformId": "classifyZone", "timeframe": { "rel": "anchor" } },
    { "metric": "PAR_DEV", "transformId": "trajectory", "timeframe": { "rel": "anchor" }, "window": 4 },
    { "metric": "PAR_DEV", "transformId": "relativeTo", "timeframe": { "rel": "anchor" }, "instrument": "USDC_USDT" } ] }
```

Headers `parDev` (the close's signed % from its par of 1), `parDev_zone` (`at par` inside ±0.20%,
`drifting` from there to under ±1.00%, `depegged` at ±1.00% or beyond), `parDev_t3…parDev_now` with
`parDev_trend`, and `parDev_USDC_USDT_rel` — USDT/USD's deviation less USDC/USDT's, in points, which
reads strongly negative when money leaves USDT for USDC. The relation must name the other pair: a
pair-bound section has no `BTC` default. A required gate that stands every entry down while USDT is
off its peg, since a depeg moves every USDT-quoted price at once, and a rotation building block:

```json
{ "conditionKey": "USDT_AT_PAR", "name": "USDT holding its dollar", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "parDev_zone" }, "op": "is", "label": "at par", "hold": { "atLeast": 1, "of": 1 } } }
```

```json
{ "conditionKey": "ROTATING_TO_USDC", "name": "Money rotating from USDT into USDC", "verdict": null, "required": false, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "parDev_USDC_USDT_rel" }, "op": "lte", "value": -0.3, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "parDev_trend" }, "op": "is", "label": "falling", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

## Liquidations

`liqLongVol` and `liqShortVol` are what was liquidated on the order book in a bar, longs and shorts apart. Most coins read
zero on most bars, so the recipe compares an amount with the coin's own last 100 bars and states no size. The platform's
`Liquidations` section template holds both columns. The recipe reads these:

| Reads | Column | Header |
|---|---|---|
| Longs liquidated, in standard deviations from their 100-bar mean | `{ "metric": "LIQ_LONG_VOL", "transformId": "zscore", "timeframe": { "rel": "anchor" }, "window": 100 }` | `liqLongVol_z100` |
| Shorts liquidated, the same | `{ "metric": "LIQ_SHORT_VOL", "transformId": "zscore", "timeframe": { "rel": "anchor" }, "window": 100 }` | `liqShortVol_z100` |

**Wait four closes after a liquidation burst** — no entry while, on one of the last four closes, the longs or the shorts
liquidated stood more than 5 standard deviations above their own mean. It decides no side: it refuses entries and opens none. The 5, the 100 and the 4 are a
starting point, yours to change.

```json
{ "conditionKey": "NO_LIQUIDATION_BURST", "name": "No liquidation burst on the last four closes", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "group", "op": "ANY", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "liqLongVol_z100" }, "op": "gt", "value": 5, "hold": { "atLeast": 1, "of": 4 } },
      { "kind": "clause", "column": { "sectionKey": null, "header": "liqShortVol_z100" }, "op": "gt", "value": 5, "hold": { "atLeast": 1, "of": 4 } } ] } ] } }
```

- **Keep it a negation.** A quiet coin's window is all zeros and has no z-score, so "below 5" reads FALSE there and refuses
  every entry, where "not above 5" reads TRUE.
- **A thin coin is paused by a small liquidation.** After a window of zeros any amount, however small, reads 9.95. To pause such a
  coin only for a liquidation that is large for its trading, join each clause in an `ALL` with one on `liqLongShare` or
  `liqShortShare`.
- **A mean of shares is not the share over the window.** `liqLongShare` averaged over 24 bars weighs a dead hour as much as a
  busy one.
- **One blank bar refuses entries.** The condition reads 103 bars. While one of them holds no proven amount it is UNRESOLVED,
  and a required condition that is UNRESOLVED refuses the entry.
- **The record has a beginning.** No amount exists before the first day the metrics' descriptions name, a bar whose history is
  not loaded yet has none, and the shares start later. A backtest holds neither, so it refuses a strategy that requires this condition.

## Coin selection

`coinSelection` is required on every `preview_strategy_report` call — it is the cohort the preview
renders over, never strategy state — and is discriminated on `mode`:

```json
{ "mode": "ranked", "limit": 25, "category": "DEFI" }
{ "mode": "explicit", "tickers": ["BTC", "ETH", "SOL"] }
```

`ranked` is top-N by 24h volume with an optional sector filter; `explicit` names a ticker set
validated against the active universe. The sector vocabulary is
`ALL` / `CRYPTO` / `L1` / `MEMES` / `DEFI` / `TRADFI` / `STOCKS` / `INDICES` / `COMMODITIES` —
discover the live set rather than assuming this list has not moved. An explicit set is capped; the
refusal names the cap.

## Discovery fields worth reading

Two answers are frequently fetched and then left unread, and each has cost a refusal that a
single already-served field would have prevented:

- `get_strategy_column_contract({ column }).outputs[].conditionOperators` — an empty array means that
  rendered header has no comparison semantics and **cannot appear in a condition clause at all**.
  Legality is per rendered header, not per column: a trajectory's slot header and its `_trend` header
  answer differently.
- `get_metric_construction_hints({ metric }).rankOrderings` and `.qualifiedForms` — the composable
  rank orderings, and the section-qualified forms available when a header is duplicated report-wide.
- `get_trading_config_catalog()` carries the platform defaults an omitted dial inherits, including
  `defaultMaxEntryDeviationAtrMultiple` — the band an entry is still admitted within. Read it before
  authoring an entry band, rather than restating a number the platform already owns.
