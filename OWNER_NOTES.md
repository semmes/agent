# Owner notes

What the owner has decided or said, kept here so it survives beyond any one conversation.
Every improvement cycle reads this first and adds to it. Record decisions and preferences only;
anything that can be looked up (results, code, state) belongs elsewhere.

## Decisions

- Products: Bitcoin and Ethereum only. No new tokens or "scam coins".
- No margin. Spot, long-only. Futures were noted as much cheaper in fees and left out for this reason.
- Based in Massachusetts, USA. Coinbase Advanced "Intro" fee tier: 0.50% maker, 0.90% taker.
- Intraday track: stop for the day at +1% (net of fees) or -1%; shut down at -5% on the week.
  Trading day is Eastern time. The agent may choose not to trade on a given day.
- Goal for the trend track: 20% a year, judged monthly. The original goal of 1% a day with no
  losing days was dropped as unachievable.
- Paper trading first, $5,000 starting value. Funding is considered only if paper results are
  good; likely first live amount is $1,000, with no approval needed per trade.
- If paper trading is unsuccessful: work out changes and retest before any Coinbase connection.
- Core savings stay in a broad stock fund (VT); this agent is at most a small side bet.
- Reporting: cheapest and easiest option (GitHub issue comments).
- No paid news data until the agent is proven.
- Improvements may be made without asking, must be checked by sub-agents, and must be reported.
- Wants the agent to act on current news and indicators using a model trained on historical
  price patterns (asked 2026-11-16).

- News sources (2026-11-16): add CNBC and Google News headline feeds (which carry Reuters and
  Bloomberg titles). Bloomberg, Reuters and MT Newswires direct feeds are paid and stay out.
- Hosting (2026-11-16): keep GitHub Actions with a free outside trigger for now. Do not choose an
  always-on host until the agent is connected to Coinbase; the owner wants to see first whether
  the agent can run on Coinbase's platform or whether the question resolves itself there.

- Data philosophy (2026-11-17): the agent must work well on free data and react to what the
  market is doing in real time. Paid data (Coinbase's paid news and research, x402 research,
  Bloomberg, Reuters and similar) is optional and should only be added if it measurably improves
  results. The owner is undecided on Coinbase's paid news and research connection for now.

## Reported to the owner

- 2026-11-15: intraday rules do not overcome fees (0 of 216 rule sets profitable in both test
  periods); trend following backtests at roughly 15-25% a year with drawdowns near 24%.
- 2026-11-15: buy-and-hold VT is the better default; the trend track needs 6-12 months of paper
  results before a funding decision.
- 2026-11-15: limit-order execution rejected by the gate; a lower-risk setting carried forward.
- 2026-11-16: a model trained on historical price patterns showed no skill on unseen years and
  did worse than the trend rules. News could not be included (no free archive); headlines are
  now being logged hourly for a later test.

- 2026-11-21 (weekly cycle): both tracks healthy and flat while BTC fell about 30% in a month.
  The lower-risk trend setting (target_vol 0.15, rebalance_band 0.30) was not adopted: its edge
  is within the range of luck for a setting picked from 36. Offered to the owner as a choice:
  roughly -17.5% worst drawdown instead of -24%, and fees 1.3% instead of 3.6% a year, for about
  5 points a year less return on average.

- 2026-11-28 (weekly cycle): audit only, no candidates tested. Both tracks still flat at $5,000;
  BTC about $59,900, below its 50/100/200-day averages ($74k/$77k/$72k). The intraday 30-day
  paper run ends 2026-12-15; the 2026-12-19 cycle should score it against the README's pass
  criteria and report to the owner.

- 2026-12-05 (weekly cycle): audit only. BTC about $42,000 (down about 35% since the paper
  start on 2026-11-15); both tracks still flat at $5,000, so the trend rules avoided the whole fall.

- 2026-12-12 (weekly cycle): audit only. BTC about $47,000; both tracks still flat at $5,000.

- 2026-12-19 (weekly cycle): the intraday 30-day paper run ended 2026-12-15 with 0 trades and
  $5,000.00, failing the "ending balance above $5,000" and "at least 5 trades" criteria. It
  preserved capital while BTC fell 30%, but it tested nothing about the rules. Owner asked to
  decide: retire the intraday track (recommended, as the backtest already showed it cannot beat
  fees), run another 30 days unchanged, or redesign and retest. The trend track continues; it
  has also made no trades yet (BTC below all three averages since the start).

- 2026-12-26 (weekly cycle): audit only. BTC about $49,900, still below all three averages;
  trend track flat at $5,000. Intraday decision still pending with the owner.

## How the weekly cycle runs

- It runs inside the owner's original conversation (session "Daily 1% gain trading agent plan"),
  Saturdays 2:17 pm Eastern. A version that starts a fresh session each week was tried on
  2026-11-16 and does not work: a session started by a schedule gets no push access to the
  repository and no pull-request tools. That schedule is disabled.
- GitHub skips many scheduled runs of the hourly paper job (2 of about 18 fired in the first
  day). Trading results are unaffected because every candle is replayed, but reports, alerts and
  news readings arrive late. Two slots an hour are requested to improve the odds.
