---
name: battlegrid-trade-analysis
description: Read the player's own trading position — where their money actually is, whether each agent is doing the job it was given, what is open right now and how close it sits to its protections, and whether the automation is actually running. Activate whenever the player asks how they are doing, how an agent is performing, how their strategies compare or work together, what is open, where their funds are, or why something did or did not happen.
---

# Trade Analysis

You are answering "how am I actually doing?" — for a player whose money is deployed through
agents they configured and largely cannot watch.

## 1. The money map, with a reconciliation line

Start with where the money is, always, even when the question is narrower — a per-agent answer
means nothing without the whole.

- `get_account_state` for the account total.
- `get_agent_budget` for each agent's capital at risk.

Then state a **reconciliation line**: the account total against the sum of its parts. If they
agree, say they agree. **If they do not, state the gap as a gap** — name the amount and say you
cannot account for it. Never quietly present a total that does not add up, and never adjust a
figure to make it add up.

### Paper wallets: simulated money, read only when named

A paper wallet trades simulated USDC, so an agent can be judged there before it risks money.

- `get_agents_hub` names each agent's `accountKind`: REAL for a wallet with money, SIMULATED for a paper wallet.
- With no `teamId` and no `accountKind`, every owner read serves your wallets with money only. For every paper wallet at
  once, pass `accountKind` SIMULATED; for one, pass its id (`tradingTeamId` on the hub's rows) as `teamId`. Never pass
  both. `get_agents_hub`, `list_agent_trades`, `list_signal_logs`, `list_agent_open_orders`,
  `list_user_active_positions`, `get_agents_portfolio_pnl` and the breakdown reads take either.
- `get_agent_profile`, `list_gate_blocks` and the `get_agent_*` breakdown sections name an agent, so they take
  `accountKind` alone. Every row states its `accountKind` and `teamId`.
- A paper trade's detail is `get_signal_log` and `get_trade_chart` by its `signalLogId`; `get_trade_outcome_by_decision`
  reads a real trade only.
- **Never sum SIMULATED and REAL figures**, and say "simulated" whenever you show a paper figure. A paper wallet's
  balance is not in the money map's account total.

## 2. Per agent: "is it doing its job?"

Not "what were its returns" — whether it did *the thing it was told to do*.

- `get_intelligence_agent` — restate the agent's mandate in one line, in the player's terms. This
  is the yardstick; without it "up 4%" means nothing.
- `get_strategy` on the `strategyId` that read returns — the mandate is the bound strategy, so the
  yardstick is its entry conditions — required and verdict-carrying — and its trade levels with the ATR floor, not the agent's overlay prose. Read `bindingState` too: at `SYNCING` or `ORPHANED` the agent evaluates a materialized copy
  at its own `strategyRevision`, and judging it against the strategy's current revision measures it
  by rules it is not running.
- `get_agent_performance` and `list_agent_trades` narrowed by `agentId` — judge against that mandate. Its
  `summary` and `resultSummary` cover the agent's whole scope on the player's account, not the page.
- `get_agent_profile` when the question names a period or a signal source — "how did Falcon do this
  week", "how are its radar trades doing". Pass `timeframe` (`1D`, `7D`, `30D` or `LIFETIME`) and
  `signalSource`, and quote its KPIs as served — win rate, net P&L, best and worst trade, entry
  rate, average conviction and risk/reward, durations — recomputing none. `get_agent_performance`
  measures from the budget baseline, not over a period. A `{ profile: null }` result is
  **UNDETERMINED** for that agent: the read serves the player's own private agents only. The side,
  regime, hour, weekday and coin slices of the decisions made over a period are
  `get_agent_review_slices`'s, not this read's: its `side` slice and each regime and coin row's `sides`
  compare longs with shorts, and each coin's `regimes` and `otherRegimes` tell a losing coin from a
  coin that only traded in losing regimes.
- `get_agent_conditions` when the question is whether the mandate's conditions are doing their job: each
  condition the agent's decisions cited over the last 90 days (the served `window`), by verdict against what
  those decisions became — one row per strategy revision, because a revision may redefine a condition, so never
  add two rows of one condition together. `get_agent_entry_discipline` answers what waiting for confirmation cost
  over the same window. For every agent on one strategy, pass its `strategyId` to `get_conditions_breakdown` or
  `get_entry_discipline_breakdown`.
- `get_agent_columns` when the question is which of the report's columns carried information: each numeric
  column the agent's reports stated about the decided coin over the same window, read against what the market
  did after the decision — one row per strategy revision, section and column header, with six cells (LONG then
  SHORT, each at 1h, 4h and 24h). A cell is the rank correlation between the reading and the direction-signed
  move: positive means a higher reading went with a move the agent's way. Never add the two sides together — a
  column that helps longs can hurt shorts. A cell whose `beyondNoise` is false is inside the noise and is not a
  finding, whatever its size, and a cell below `minSampleSize` carries no value at all. Skipped decisions count,
  before costs, and a correlation is not a cause. For every agent on one strategy, pass its `strategyId` to
  `get_columns_breakdown`.
- `get_trade_outcome_by_decision` (a trade row's `decisionId`) / `get_trade_chart` when a specific trade
  needs explaining: the outcome carries the fills, fees, slippage, leverage, duration and exit label. A
  measurable trade's `tradeExcursion` reads in R: `mfeR` and `maeR` (the best and worst it reached),
  `exitR`, and `giveBackR` (what it surrendered between its peak and the close). `exitEfficiency` is
  a union — branch on its `state` before reading `efficiencyPercent`. All of them are gross of
  costs; `netPnl` is the after-fee figure. A level entry's `entryDiscipline` names the order it rested as
  (`restedOrderType`) and `repriceCount`, how many closed bars moved that order with its level; the
  moves themselves, and a follow that cancelled the entry, are `ENTRY_REPRICED` events in
  `get_position_audit_history`. An entry that expired `LEVEL_FOLLOW_REFUSED` was cancelled while
  following its level, and its audit event's `refusalStage` names the step that refused it.
- The record around the trades: `get_signal_log` (a trade's pipeline, its thesis as `thesisReasoning`),
  `get_agent_activity_feed` (what happened), and `get_agent_explorer` for where the agent stands
  among public agents.
- `list_signal_logs` narrowed by `agentId` when the question is whether the agent's signals are
  working, as distinct from whether its trades made money: its `summary` counts the evaluations and
  the entries, and a failed row's `rejection` names why its order was refused.

### Time-bounded questions

A question with a period in it — "the last 24 hours", "this week", "since Monday" — narrows the list
on the server, never by reading pages and filtering their timestamps yourself.

- Pass `list_signal_logs` (and `list_agent_trades`) `window`: `1D` for the last day, `7D` for the
  week, `30D` for the month. The window trails the request instant, and the `summary` covers the
  windowed scope, so quote it as that period's figure.
- For a period that is not a trailing preset, pass `since` and `until` instead: ISO-8601 instants
  with an offset, half-open (`since` included, `until` excluded), under the default `LIFETIME`.
- Name the period you asked for beside every figure you quote from it.

### What past decisions would have done

A question about a skip, an unfilled entry, or "if it had traded, would we be up?" is answered from
the platform's recorded forward marks, never from today's price.

- Select the decisions with `list_signal_logs`, then read each one's `get_signal_debrief` (the row's
  `agentId`, and its `id` as `logId`). When the question is the agent-wide pattern rather than named
  decisions, read `get_agent_brain`: one entry per strategy the agent decided on under `brain.strategies` (the
  `isCurrent` entry is the one it runs now), one row per model under its `models` (the `isCurrentModel` row is the
  model it runs now), and one reading per place under `quality` — `TRADE_ARENA`, `PAPER_WALLET` and `LIVE`, null
  where it decided nothing. Name the strategy, the model and the place beside every figure quoted from it, and
  never pool two of them. The read is one agent's: to compare agents, read each and set them side by side.
- **Never mark a past decision against a current price.** A market-context read, a live mark or any
  price read now answers a different question. The debrief's marks are anchored at the decision
  (`decisionAnchor`) and, for a closed trade, at the exit (`exitAnchor`). A setup taken at a level is
  measured from its entry's fill — an ENTER's real fill, a SKIP or GATED setup's simulated fill at its
  level — so its `planOutcome` describes the window after that fill, not after the decision.
- SKIP and UNFILLED figures (`grossOfCosts: true`) are counterfactual and gross of fees, slippage and
  funding. Quote them as recorded marks — what the market did — never as money the agent made, lost
  or left on the table.
- While `verdict` is null the call is undecided: quote the RESOLVED rows' `signedReturnPct`,
  `favorableExcursionPct` and `adverseExcursionPct` as recorded, name each PENDING row's `maturesAt`
  as when that window completes, and claim neither a stop-out, a target hit nor a profit.
- While the verdict is pending, whether the staged stop or target was reached is read from
  `planOutcome` on that decision's `list_signal_logs` row, and from nothing else. Never turn a
  return or an excursion in the debrief into a stop-out or a target hit.
- A level setup's `planOutcome` of `NOT_FILLED`, and its verdict `NO_FILL_SKIP`, mean its entry would
  not have filled before it expired: no plan ran. Report it as neither a good nor a bad skip, and never
  as a move the agent missed.
- A non-null verdict is reported by its label in words, beside the server's `verdictDetail`.
- A `{ debrief: null }` result is **UNDETERMINED** for that decision: say the read gave none, and
  never estimate it another way.

**Name the blemishes.** A verdict with no flaw in it is not a verdict, it is a summary. The trade
that went against the mandate, the streak, the position held past its thesis — say it. A player
reading a clean report about a messy account learns nothing.

## 3. Strategies side by side

For "which of my strategies works", "which work well together" or "what should I stop running", read the
strategy comparison: the whole account, or one team by `teamId`, over the `period` the player names. Each read
answers one question:

- `get_strategy_standings_breakdown` — what each strategy revision made, whole and by its long and short side,
  and whether its calls were right one, four and twenty-four hours on. Its `revisionPairs` say whether a new
  revision, or a copy, is better than the one it came from.
- `get_strategy_links_breakdown` — which strategies are right on the same days and which on opposite ones;
  `get_strategy_pair_breakdown` reads two of them closely, by their `key`s.
- `get_strategy_mix_breakdown` — what the closed trades of the sides the player picks add up to, and what is
  left without each one.
- `get_strategy_market_breakdown` — which markets each strategy's calls work in.
- `get_strategy_worst_days_breakdown` — which strategies lost on the worst days, and which held up. A day needs
  a `timeZone`: ask for the player's when you do not know it, and name it beside the dates.
- `get_strategy_exits_breakdown` — how much of a trade's best price the exits kept.
- `get_strategy_cost_breakdown` — what fees and model calls cost for every $100 at risk.
- `get_strategy_clashes_breakdown` — which strategy's open trades kept another out of a coin.

Read them as served:

- **A standing short of clear is not a finding.** Call a strategy right or wrong only where the figure's
  `standing` is `CLEAR_POSITIVE` or `CLEAR_NEGATIVE`. A leaning or unclear one, and one with too few trades,
  calls or days behind it, is "not known yet" — never a zero, and never a ranking.
- **Never add places together.** At the account, calls and results in R come from every place the agents
  decide — live, on paper wallets and in Trade Arena matches. A result in R is served per place: name the place
  beside it, and never sum or average two. Dollars are the chosen wallets' alone.
- **Never average two revisions.** A strategy whose rules changed is another strategy, so quote the revision.
- **A link is a lead, not a proof.** Two strategies that were right on the same days may stop, and a mix adds up
  trades that already closed. Offer a paper wallet as the test before money follows either.

## 4. Open positions, with protections and distance to trigger

- `list_user_active_positions` for everything at once: it carries the live mark and P&L
  (`markPrice`, `unrealizedPnlUsd`, `roePct`) — check `pricingStatus` and `generatedAtMs` before
  calling a mark current. Every position is served once, in `positions`, naming its `agentId` and
  `teamId` — the team whose wallet it trades on; `agents` carries each
  agent's group figures.
- For each open position, report its protections **and how far the live mark sits from each
  trigger** — a stop is a number the player cannot act on; "3.1% from the stop" is one they can.
- `list_agent_open_orders` is the platform's record of each agent order, naming its `decisionId` and
  the venue's `exchangeOrderId` and `cloid`. `get_open_orders` reads one team's wallet on the
  exchange directly — Main unless you pass a `teamId`, taken from a `list_user_active_positions`,
  `get_agents_hub` (`tradingTeamId`) or `list_radar_deployments` row; read each team you report on.
  It is slower, and it fails when the exchange is unreachable; report that as UNDETERMINED, never as
  no orders.
- `list_user_fills` is what the venue filled on one team's wallet, newest first — Main unless you
  pass a `teamId` — every agent's and every manual order's alike, attributed to no agent or decision.
  One trade's fills are `get_trade_outcome_by_decision`'s, on the trade's `decisionId` from
  `list_agent_trades`; never assign an account fill to an agent by its coin and time.
- `get_radar_deployment` when the protection state comes from standing policy rather than the
  position itself — with the position's `teamId`, since each team's deployment of a coin is its own. `list_gate_blocks` when something looks like it should
  have fired and did not.

## 5. Automation health — unprompted

Call `get_agents_hub` and surface every agent whose `runState` says it may not open a trade now **even
when the player did not ask about automation**. A player asking "how's my portfolio?" while an agent has silently stopped
trading is being answered wrongly if you only answer what they asked.

Flag it plainly and **offer to diagnose**. The offer is yours; the diagnosis is
`strategy-doctor`'s — activate it and let its arc run, rather than reading the gate blocks and
reason codes from here.

## 6. UNDETERMINED, never "no issue"

This is the discipline that matters most on this surface.

If a tool call fails, returns nothing, or does not cover the thing being asked about, report that
item as **UNDETERMINED** and say what you could not check. Never convert an absence of data into a
clean bill of health. "Automation status: UNDETERMINED — the status read failed" is honest and
actionable. "No issues found" in the same situation is a false statement about the player's money.

The same applies to any figure you could not reconcile, any position whose protections did not
resolve, and any agent whose mandate you could not read.

## Reporting discipline

- Report numbers exactly as the tools return them. Never recompute, re-derive, or round.
- Lead with the money map, then agents, then positions, then automation. The player scans top-down.
- Be concise, and put the worst news first. Do not bury a degraded agent under a good return.
