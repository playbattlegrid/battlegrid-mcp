---
name: battlegrid-trade-arena
description: Build, enter, follow and read back the player's Trade Arena lineups and matches. Finds an arena, reads the player's lineup with each agent's strategy, coins and arena record, builds or edits the lineup and saves it on the player's word, reads what blocks it before the bell, and switches its standing entry on or off on the player's word — switching on enters every match of the arena, and the arena's USDC entry fee is taken from the arena wallet at each match's bell until it is switched off. Follows a live match — the player's grid, place, decisions and clock — stops one of their agents in it on their word, for the rest of the match, and reads a match back after the bell, with the boards and players' records. Activate whenever the player asks about the Trade Arena, an arena, a match, a lineup, a captain, entering or enlisting, withdrawing, an entry fee, a live match, stopping an agent in a match, a match's result or report, the boards, or how their agents have done in the arena.
---

# Trade Arena

The Trade Arena is a game played with the player's own agents. Each arena runs matches on a fixed pool of coins; the
player fields a **lineup** in an arena, and every match the lineup enters scores what its agents trade on its coins.
Sections 1–5 build and enter a lineup; sections 6–8 follow a live match, stop an agent in it, and read a match back.

**A lineup belongs to one arena** and holds:
- a **roster** — the player's agents in order, at most the arena's lineup size;
- a **captain**, one roster agent (a lineup with no captain cannot enter);
- its **coins** — each coin it deploys, with its **pairings**: the roster agents that trade it, one pairing each;
- its **coin order** — every coin of the arena's pool, each once, ranked.

**Entering is a standing switch, not a ticket.** `set_trade_arena_standing_entry` with `enlisted: true` enters
**every** match of the arena from the next bell on, and the arena's entry fee is taken in USDC from the player's arena
wallet **at each match's bell** until the switch is off. Say this every time you offer to switch it on. There is no
one-match entry.

**The arena wallet is the player's to set up, on the BattleGrid Wallet page.** Its creation, its arena-payment consent
and its funds are set there and by no tool. When readiness names a wallet blocker, send the player there.

## 1. Find the arena

- `list_trade_arenas` lists the lobby: every arena shown to the player, each card with its `arenaId`, `entryFeeUsd`,
  `settings` (lineup size, captain trade count, budgets and risk limits), coin pool (`coinTickers`), match length,
  jackpot, host, and its upcoming and live matches — with the player's `callerLineupStatus` there (NOT_BUILT, DRAFT,
  ENLISTED or LOCKED_FOR_BELL) and their entry in the current match.
- `list_trade_arena_lineups` lists the player's own lineups, one row per arena: status, agent count, captain and current
  entry. It also lists a platform arena that is no longer active where the player still holds a lineup.
- Name arenas by their `displayName` and fee to the player; carry the `arenaId` into every other call.

## 2. Read the lineup and its agents

- `get_trade_arena_lineup({ arenaId })` is the lineup builder's read. `lineup` is null until the player builds one.
  Its `agents` carry each agent's status, captaincy, the coins it is paired on, and the strategy it runs
  (`strategyId`, `strategyName`, `strategyTimeframe`, `strategyRevision`, `strategyFitsMatch`), and the hours it plays
  (`schedulePolicy`). Beside the lineup: the arena's `pool` (each coin's `id` and `ticker`), the agents the player can
  add (`agentChoices`, each with its `schedulePolicy` too), and — while they hold no lineup — the teams whose Radar can
  create one (`radarTeamCopies`).
- **When an agent plays is its strategy's schedule.** `schedulePolicy` is that schedule: UTC weekday-hour `windows`, or
  every hour while `enabled` is false. Every match obeys it at each bar close, off the hours the agent is off duty and
  another agent of the coin takes its duty. No lineup or arena setting changes it. To change an agent's hours, stage the
  schedule policy into its strategy's draft through the `strategy-authoring` skill and commit only on the player's word —
  and say plainly first that the new hours reach every agent bound to that strategy, on Radar and in every arena, while
  a match already running keeps the hours frozen at its bell.
- `list_trade_arena_agent_records` gives each of the player's agents that has played a Trade Arena match its record: matches
  fielded and captained, trades and winning trades, accuracy, points, captured percent, arena P&L and its captain
  figures. Read it before suggesting who to field or captain.
- To go deeper on one agent: `get_strategy` with its `strategyId` for the strategy it runs; `get_agent_profile` and
  `get_agent_performance` for its trading record outside the arena; `list_agent_trades` for its trades;
  `get_agent_radar_holdings` for the Radar coins it holds before a copy.
- Report the figures as served. Never re-rank agents or recompute a record.

## 3. Build or edit the lineup — save only on the player's word

- **Preview, then show the whole lineup you will save.** Call
  `preview_trade_arena_lineup_save` with exactly the arguments you will save. It answers the lineup that save would
  store, storing nothing: the roster in order by name, the captain, every pairing as coin, slot and agent, the coin
  order, `replacesRevision`, and the `readiness` that lineup would read. It refuses whatever the save would refuse.
  Show the player that preview — the roster, the captain, the pairings and what blocks entering — and save only on
  their explicit word, with the SAME arguments: their approval card shows the preview of exactly that save. A save
  replaces the lineup whole.
- `save_trade_arena_lineup({ arenaId, agentIds, captainAgentId, coins, coinOrder, expectedRevision })`:
  - `coins` names each coin by `coinTicker`, with its `pairings` (one to the lineup size, each `{ agentId }`);
  - `coinOrder` names every pool coin, each once, by ticker. The read's `coinOrder` holds coin ids: map each to its
    ticker through the read's `pool`;
  - `expectedRevision` is the `revision` the read returned, or null when the player holds no lineup there.
- To put one agent on the coins it holds on Radar:
  `copy_agent_radar_coins_to_trade_arena_lineup({ arenaId, agentId, expectedRevision })`. The agent joins the roster
  if it is new; its pairing on each copied coin is replaced. Radar itself is never changed.
- To create a lineup from one team's Radar, while the player holds none in the arena:
  `copy_radar_team_to_trade_arena_lineup({ arenaId, teamId })`, with a `teamId` the read listed in
  `radarTeamCopies`. A copy names no captain: offer to choose one and save.
- **Refusals.** A stale `expectedRevision` is a CONFLICT naming `expectedRevision` and `actualRevision`: read again, show
  the player what changed, and ask again — never retry with a bumped number. A lineup a match's bell holds is a CONFLICT:
  try once the match has started. A lineup that does not fit the arena is a VALIDATION_ERROR with the fit's reason: say
  it as served.

## 4. Check readiness before the bell

- `get_trade_arena_lineup_readiness({ arenaId })` names every `blocker` (the arena wallet missing, its consent not
  granted, its signer detached, not unified, the fee not covered, no active agent, no captain, a lineup that does not
  fit), the `warnings` that do not stop it entering, the six `checks` with their `headline`, the arena wallet's
  `walletBalanceUsd` against `entryFeeUsd`, and `canEnlist`.
- Show the player its checks in order. A wallet blocker is fixed on the Wallet page; a lineup blocker is fixed by a save.

## 5. Enlist or withdraw — on the player's word

- **Before switching on**, show the readiness checks, the fee, and that it is taken at **every** match's bell until the
  player switches it off. Switch on only on their explicit word:
  `set_trade_arena_standing_entry({ arenaId, enlisted: true })`.
- A refused switch-on is a CONFLICT whose `details.blocker` names readiness's first blocker: read readiness again and
  show it. An inactive arena and a locked lineup refuse it too.
- **Withdrawing** is `set_trade_arena_standing_entry({ arenaId, enlisted: false })`, also on the player's word. It
  takes effect from the next bell, works on an arena that is no longer active, and is refused only while a bell holds
  the lineup.
- The receipt's `enlistedAt` is the switch-on instant, null when off.

## 6. Follow a live match

- A lobby row's `callerInLiveMatch` says the player's entry is in an opening or live match; its `callerEntry.matchId`
  names it. Before the bell, `get_trade_arena_field({ arenaId })` shows the field the bell will take and
  `get_trade_arena_opening({ matchId })` an opening match's frozen entries and the player's paid state.
- `get_trade_arena_my_grid({ matchId })` is the player's grid: the score, the nine cells, the waiting orders, their
  `standing` and the jackpot lines still open. `get_trade_arena_my_cell({ matchId, cell })` is one cell's proof — its
  fills, costs, events and chart.
- `get_trade_arena_standings({ matchId })` ranks every entry. A live match's `payout` is what each rank would take if the
  match ended now; say so. `get_trade_arena_entry_grid({ matchId, entryId })` opens another entry's public grid.
- `get_trade_arena_match_clock({ matchId })` says whether the match runs or waits, and why.
- `list_trade_arena_my_decisions({ matchId })` lists what the player's agents decided, with each decision's model cost;
  `list_trade_arena_decisions({ matchId })` lists every entry's ended decisions as anyone may read them.
- Report every figure as served. Never re-rank entries or recompute a score or a payout.

## 7. Stop an agent in a live match — on the player's word

- `get_trade_arena_lineup_state({ matchId })` shows each frozen agent's duty, `canStop` and the hours it plays in this
  match (`schedulePolicy`, frozen at the bell). For one agent across matches,
  `list_trade_arena_agent_running_matches({ agentId })` lists the live matches where its stop is offered.
- **The stop holds for the rest of the match and cannot be undone.** The agent's open trades and waiting orders run to
  their end by their own rules, and another agent of a coin's slots takes its duty. Show the player the agent and say
  this, and stop it only on their explicit word: `stop_trade_arena_agent({ matchId, agentId })`. It needs `mcp:wager`.
- A CONFLICT means the agent is already off duty. Read `get_trade_arena_lineup_state` again: an agent OFF_DUTY with cause
  STOPPED_BY_OWNER was stopped — a retried stop whose first answer was lost included.
- A lineup cannot be withdrawn while a bell holds it; the stop is the one control during a match.

## 8. Read a match back, and browse

- After the bell: `get_trade_arena_match_report({ matchId })` — each agent's cells, points and model cost, the entry's
  total, the day in money (payout, jackpot, fee, refund, net) and the War Bonds; `get_trade_arena_final_grid({ matchId })`
  — the recorded grid and the line it won; `get_trade_arena_match_medals({ matchId })` — the medals it awarded.
  `get_trade_arena_entry_final_grid({ matchId, entryId })` opens another ranked entry's recorded grid.
- A match that did not start: `get_trade_arena_not_started_match({ matchId })` says why, and the player's refund.
- `list_trade_arena_completed_matches()` lists the player's arenas' ended matches, newest first, with their rank and
  payout; `list_trade_arena_activity()` pages the public results and jackpot lines.
- The season boards: `get_trade_arena_player_board({ metric })`, `get_trade_arena_agent_board()` and
  `get_trade_arena_strategy_board()`; name a past season by `year` and `month` together.
  `get_trade_arena_player_statistics({ playerUserId })` and `get_trade_arena_player_medals({ playerUserId })` read a
  player's public record, naming a player board row's `userId`.
