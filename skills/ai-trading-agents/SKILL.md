---
name: ai-trading-agents
description: Explains what an AI trading agent needs, how to build one with BattleGrid's tools, how to judge whether it works, and when not to use real money. Activate whenever the user asks what an AI trading agent or AI trading bot is, wants to build, test, compare or improve one, asks whether an agent's results mean anything, or asks whether an agent is ready for real money.
---

# AI trading agents

BattleGrid is a platform for building AI trading agents and checking every decision they make.

An AI trading agent reads the market, decides whether to trade, and places the trade itself, inside
limits its owner set. **Agents can lose money.** A good result in the past, on paper money or on real
money, does not mean a good result later. Say so before the user takes any step towards real money, and
never promise or estimate a return.

This skill gives the ideas and the order of the steps. The `battlegrid-*` skills installed beside it
hold the full procedure for each step, so open the one named here and follow it. If BattleGrid is not
connected yet, add its remote MCP server, `https://mcp.battlegrid.trade/mcp`, and let the user sign in
in the browser.

## What an agent needs

An agent that lacks one of these five is not ready for real money.

1. **A strategy with entry and exit rules.** The entry rules say what must be true before a trade is
   considered. The exit rules say where the trade is wrong, where it takes its profit, and what moves
   the stop in between. If the user cannot say in one sentence why a trade would be opened and what
   would close it, there is no strategy yet.
2. **A model.** On BattleGrid the strategy's rules are checked first. The model is asked only about a
   coin that passes them, and it can still decline the trade. A stronger model does not repair a weak
   strategy.
3. **Risk limits.** How much capital the agent may use, how much it may lose in a day, and how far its
   result may fall from its best point before it stops, called the drawdown stop. Set them before the
   first trade. On BattleGrid a limit stops new trades only, and open trades keep running under their own
   exits. An agent stopped by its drawdown stop stays stopped until the user clears that stop and resumes
   it. **An agent stopped by its daily loss limit starts again by itself** shortly after 00:00 UTC, unless
   another limit still holds it. A user who wants it to stay stopped has to halt it by hand.
4. **A paper run.** A paper wallet trades simulated money, so the agent can be watched before anything
   is at stake. On BattleGrid it needs no deposit. Before the first deposit, an agent runs on
   BattleGrid's default model only.
5. **A record of decisions.** Every trade it took and every trade it passed on, with the reason. Without
   that record nobody can tell a good rule from good luck.

## How to set one up with BattleGrid

| Step | Open |
|---|---|
| See where the account stands and what comes next, with a paper wallet first if the user likes | `battlegrid-onboarding` |
| Turn the idea into a strategy, and see what it will run before it is saved | `battlegrid-strategy-authoring` |
| Go beyond a simple strategy, with worked examples of conditions, stops and exits | `battlegrid-strategy-examples` |
| Create the agent on that strategy, choose its model and set its risk limits | `battlegrid-agent-management` |
| Put the agent on duty, so that it trades its coins without being asked each time | `battlegrid-radar-deployment` |
| Read what it did, what is open and what it earned or lost | `battlegrid-trade-analysis` |
| Find out why it has not traded, or why it stopped | `battlegrid-strategy-doctor` |
| Have its record reviewed on a schedule, with changes proposed for the user to accept or dismiss | `battlegrid-officers` |

Three things hold at every step:

- **The strategy comes first.** An agent is created on a saved strategy, never the other way round.
- **The user decides.** A strategy, an agent and a deployment each change through a draft. Show the user
  what the draft would change, and save it only when they agree.
- **Duty is standing permission.** An agent on duty opens trades with no further question. On a wallet
  with money those trades are real, so say which kind of wallet the agent is on before it starts.

## How to judge whether it works

Work through these in order. An agent that fails an early one has not earned a verdict on the later ones.

1. **Are there enough decisions?** A handful of trades is luck, good or bad. Where BattleGrid reports too
   little data, repeat that and give no rate of your own. Prefer weeks that held both rising and falling
   markets to one good run.
2. **Is it one record?** A new strategy or a different model starts a new record. Never add results from
   before and after such a change, and never add paper results to real ones.
3. **Did it follow its rules?** Read its decisions, not only its profit. A profit from a trade that broke
   the strategy is not evidence for the strategy. Read the trades it passed on as well.
4. **Is it ahead after costs?** Count fees, slippage, funding and what the model's calls cost. Many small
   wins can still add up to a loss. A figure for a trade that never happened leaves these costs out, so
   it is never money made or missed.
5. **Did it beat doing nothing?** Compare it over the same dates with keeping the cash, and with simply
   holding the same coins. An agent that earned less than holding, or took larger losses on the way, has
   not shown that it is worth running.

If the answer is not clear, say that it is not clear. The next step is then more time on paper money, or
one change to the strategy and a new record. It is not a larger position.

## When not to use real money

Advise against it, plainly, while any of these is true:

- The user cannot afford to lose the money, has borrowed it, or needs it soon.
- The agent has had no paper run, or has made too few decisions to judge.
- It lost money on paper after costs, or did no better than doing nothing.
- Its strategy or model has just changed, so its record starts again.
- It has no daily loss limit or no drawdown stop, or the user does not know what they are set to.
- The user cannot say in their own words when it buys, when it sells and what stops it.
- The user wants to win back an earlier loss.

A good paper run does not remove the risk. Paper trades are simulated, and real orders can fill at worse
prices or not at all. If the user goes ahead, suggest the smallest amount the agent can trade with and
check on it often. On BattleGrid, moving an agent from a paper wallet to a wallet with money is the
user's own step in the app. Never press them to take it.
