# Timing — recency, delays and order

Condition recipes for WHEN something happened: within the last N bars, exactly N bars ago, not for n bars,
the first time in N bars, the price back at an event, an exit counted from an event, and steps that must
happen in order. Each recipe is a whole condition object for `conditions[]`.

**Shapes are binding. Tokens are illustrations** — re-discover every metric, transform and parameter
against the live tools (`list_strategy_categories`, `list_strategy_vocabulary`,
`get_metric_construction_hints`, `get_strategy_column_contract`) before staging. A recipe is a
worked shape, never a substitute for discovery.

Read `## Header grammar` and `## Conditions` in the skill body first: the hold, the prior-bar operators, how
an edge is counted, what an exit rule does, *In order*'s own rules, and how a read with no value resolves
all live there. This document assumes them.

**Contents**
- Recency and structure
- In order — worked sequences

## Recency and structure

"How long since", "the first time in N bars" and "how many lower highs" are holds over a clause — no
transform counts bars since an event, and no column is built over a condition. Each recipe below is a
whole condition; adapt its clause, its numbers and its `required`, and keep its shape.

**Counting.** Bars since A counts the bar being decided as 0, so "A within n" — the clause held
`{ "atLeast": 1, "of": n }` — is "bars since A is at most n − 1". This counts bars since a clause read
TRUE; it is not a swing pivot's age, which `fractalHiAgo` / `fractalLoAgo` count differently (see
`tradingview-ports.md`).

**Absence.** A read that ran and found no value reads FALSE (the skill body, `## Conditions`), so a `NOT`
over it reads TRUE on a coin with no value — a listing younger than its indicator's warm-up, for one.
Every recipe that holds a `NOT` therefore sits inside an `ALL` with a member that needs the value, so a
recipe copied as a required gate reads FALSE, never TRUE, when the value is missing. A flow column whose
trades a venue's feed missed, and a day, session or market reading nobody recorded, are UNRESOLVED instead, and so is a `NOT`
over one; the gate blocks on either.

**Bars since A is under n** — RSI was oversold within the last 5 closes:

```json
{ "conditionKey": "OVERSOLD_WITHIN_5", "name": "Oversold within 5 closes", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 5 } } }
```

**Bars since A is at least n** — RSI has not been oversold for 5 closes. The `NOT` alone would read TRUE
on a coin with no RSI, so `RSI14_now gte 0` requires the value to be there:

```json
{ "conditionKey": "NOT_OVERSOLD_FOR_5", "name": "Not oversold for 5 closes", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "gte", "value": 0, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 5 } } ] } ] } }
```

A cooldown — no new signal until A has stayed away n closes — is this recipe, *at least n*: Pine's
`na(ta.barssince(A)) or ta.barssince(A) >= n`. Pine's `na` case is a coin on which A never happened, and the
recipe reads TRUE there too.

**Bars since A is between a and b** — RSI was last oversold 3 to 6 closes ago: within `b + 1` = 7, and
not within `a` = 3. The `NOT` reads TRUE with no value, and the first member then reads FALSE:

```json
{ "conditionKey": "OVERSOLD_3_TO_6_BARS_AGO", "name": "Oversold 3 to 6 closes ago", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 7 } },
    { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 3 } } ] } ] } }
```

At `a = b = N` it reads "exactly N closes ago", Pine's `ta.barssince(A) == N`: A within `N + 1`, and not
within `N`.

**The first cross above L in N bars** — RSI crossed above 50 on the decided bar, and read at or below 50
on the 5 closes before it: the cross, and `lte 50` on at least `N − 1` of the newest `N` = 6 closes (the
decided bar itself reads above 50). A cross is an edge, so it holds Once; the level clause carries the
count:

```json
{ "conditionKey": "FIRST_CROSS_ABOVE_50_IN_6", "name": "First cross above 50 in 6 closes", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "crossesAbove", "value": 50, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lte", "value": 50, "hold": { "atLeast": 5, "of": 6 } } ] } }
```

**The first A in N bars, for an A that is not an edge** — RSI is oversold now and was not oversold on 2
or more of the newest 6 closes, so this is its first oversold close in 6. With no value the first member
reads FALSE:

```json
{ "conditionKey": "FIRST_OVERSOLD_IN_6", "name": "First oversold close in 6", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 2, "of": 6 } } ] } ] } }
```

**k lower highs in N bars** — the published swing high stepped down on at least 2 of the newest 8 closes,
over a `{ "metric": "SWING_FRACTAL_HIGH", "transformId": "value", "timeframe": { "rel": "anchor" } }`
column (header `fractalHi`). `decreased` is not an edge, so it counts like any clause; it counts each
step down of the decided pivot, which is a lower high against the pivot before it:

```json
{ "conditionKey": "TWO_LOWER_HIGHS_IN_8", "name": "Two lower highs in 8 closes", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "clause", "column": { "sectionKey": null, "header": "fractalHi" }, "op": "decreased", "hold": { "atLeast": 2, "of": 8 } } }
```


**A within N bars, and B now** — RSI was oversold on the decided close or one of the 3 before it, and it is
rising now. This is Pine's `ta.barssince(rsi < 30) <= 3 and rsi > rsi[1]` exactly — the form
`ta.barssince(A) <= N and B` is A held `{ "atLeast": 1, "of": N + 1 }` beside B — including the bar where the
oversold close is the decided bar itself, where `ta.barssince` is 0. *In order* never matches two steps on
one bar, so it is not this construct. There is no `NOT`, so a coin with no RSI value reads FALSE:

```json
{ "conditionKey": "OVERSOLD_WITHIN_3_RISING", "name": "Oversold on this close or the 3 before, rising now", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 4 } },
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "increased", "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Since an event exactly k bars ago, price has fallen** — RSI crossed above 70 exactly 4 closes ago, and the
close now stands at least 1% under that bar's close. The event is the *between* recipe at `a = b = 4`. The
price leg reads a `{ "metric": "CLOSE", "transformId": "roc", "window": 4, "timeframe": { "rel": "anchor" } }`
column (header `close_roc4`), which compares the decided close with the close 4 bars back: the event bar's. That is Pine's
`ta.valuewhen(A, close, 0)` at a lag fixed to k. A value other than price, read on the event bar, is a
`value` column at `offset` k, which holds Once. At a varying lag, the native held levels are the shipped
forms of `ta.valuewhen`: the swing high and low, the prior swing, and the break memory (the skill body's
`## Swing structure` and `## Bar geometry`). No read takes an arbitrary clause's value at a varying lag. The
`NOT` reads TRUE with no RSI value, and the cross member then reads FALSE:

```json
{ "conditionKey": "POP_4_BARS_AGO_FADED", "name": "Crossed above 70 exactly 4 closes ago, close 1% under it since", "verdict": null, "required": true, "exitSide": null, "exitProfitGate": null,
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "crossesAbove", "value": 70, "hold": { "atLeast": 1, "of": 5 } },
    { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "crossesAbove", "value": 70, "hold": { "atLeast": 1, "of": 4 } } ] },
    { "kind": "clause", "column": { "sectionKey": null, "header": "close_roc4" }, "op": "lte", "value": -1, "hold": { "atLeast": 1, "of": 1 } } ] } }
```

**Bars since A is at least n, as an exit rule** — close the long once the latest oversold close is 7 closes
old. It is the *at least n* recipe with `exitSide` and `exitProfitGate` set, `verdict: null` and
`required: false`, the shape every exit rule takes (the skill body, `## Conditions`, *Exit rules*). `ANY`
closes whatever the price; `IN_PROFIT` closes only while the close is beyond break-even. It counts from the
LATEST bar A read TRUE, so a later oversold close while the position is open restarts it. While it reads TRUE
it refuses entry on its side, which is harmless when the entry needs A inside the window. The `NOT` reads TRUE
on a coin with no RSI value, so `RSI14_now gte 0` is what keeps a missing value from closing a position.
`exits.md`, *Event-age exits*, says what this bound measures:

```json
{ "conditionKey": "OVERSOLD_7_BARS_OLD_EXIT", "name": "Exit the long 7 closes after the latest oversold close", "verdict": null, "required": false, "exitSide": "LONG", "exitProfitGate": "ANY",
  "definition": { "kind": "group", "op": "ALL", "hold": { "atLeast": 1, "of": 1 }, "members": [
    { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "gte", "value": 0, "hold": { "atLeast": 1, "of": 1 } },
    { "kind": "group", "op": "NOT", "hold": { "atLeast": 1, "of": 1 }, "members": [
      { "kind": "clause", "column": { "sectionKey": null, "header": "RSI14_now" }, "op": "lt", "value": 30, "hold": { "atLeast": 1, "of": 7 } } ] } ] } }
```

## In order — worked sequences

*In order* is for what a hold cannot say: A on a STRICTLY earlier bar than B, and steps counted on a finer
timeframe than the strategy's. Its rules — root only, entry only, every step held Once, the window counted on
the finest step's timeframe — are the skill body's `## Conditions`. Where A may be B's own bar, the construct
is the hold form above, *A within N bars, and B now*.

- **"A happened on an earlier bar, and B is true now"** — In order [A, B], with B the LAST step, so B reads
  TRUE on the decided bar and A on one of the bars of the window before it. `MACD_TURNED` = In order within 6
  [`MACD_CROSS_UP`, `RSI_ABOVE_50`] reads "MACD crossed up on one of the 5 closes before this one, and RSI is
  above 50 now"; a cross on the decided bar itself does not complete it.
- **The lower timeframe last**: `LONG_TRIGGER` = In order within 8 [`NEAR_SWING_LOW`, `LTF_TURN_UP`]
  reads "near a swing low, then a lower-timeframe turn up, inside 8 bars" — and the 8 are bars of the
  finest step's timeframe, so with a `15m` turn under a `1h` strategy the window is 8 × 15m = 2h, not 8
  strategy bars. No one Pine line says this: `request.security` on the lower timeframe returns only its
  last bar inside the chart bar, while the sequence lets the turn match on ANY `15m` bar of the window
  inside the decided hour.
