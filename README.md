# Paper-Trading Practice Run (NO REAL MONEY)

Started: Mon **2026-11-30** · Review: Thu **2026-12-31** · Pretend cash: **$10,000** ($2,000 per stock, 4 tranches of $500)
Picks: **MSFT, JPM, CAT, ISRG, XOM** (see `rules.json` for the reasons, risks and source links).

> This is practice only. It is not financial advice. Nobody can reliably predict dips or bottoms, and
> paper results are kinder than real life (no nerves, no commissions, no real slippage, perfect fractional shares).
> A good or bad month proves very little. The point is to learn the habit and see how the rules behave.

## Files
| File | What it is |
|---|---|
| `rules.json` | The rules per ticker (Friday 11/27 close, buy levels, target, fallback, stop, thesis, risk, sources) plus the fill rules. |
| `ledger.csv` | The single source of truth: `date,ticker,action,shares,price,reason,cash,notes`. Starts with `$10,000` cash, no positions. |
| `daily_run.py` | Optional helper that applies the rules below to a day's prices and writes fills. Preview first, then `--apply`. |
| `data/` | Cached price pulls used when researching (can be deleted). |

## The rules (same for every stock; the numbers differ per stock in `rules.json`)
1. **T1 (25%, $500):** buy at the CLOSE on the first trading day on/after start date (Mon 11/30). Unconditional.
2. **T2, T3, T4 (25% each):** buy limit levels below Friday's close, set near recent support (the Nov 20 lows, 52-week low, 200-day average). Filled in order. From 2026-12-02, a hit level is still skipped on a stand-down day (see fill rules below).
3. **Average cost** = average of all BUY fills (sells never change it; each new buy recalculates it).
4. **Target 1:** sell HALF the shares at `avg_cost x (1 + target%)`. Then move the stop for the other half up to `avg_cost` (breakeven) and stop buying more.
5. **Target 2:** sell the remaining half at `avg_cost x (1 + 1.5 x target%)`.
6. **Some-profit fallback:** from **Mon 12/21** onward (3 weeks), if the close is `>= avg_cost x (1 + fallback%)`, sell everything left at that close. Do not get greedy.
7. **Hard stop:** if the day's low touches `avg_cost x (1 - stop%)`, sell everything left. No arguing with it, no moving it down.
8. **After a full exit** (stop, target 2, fallback) that ticker stays closed for this run. No re-entry.
9. **12/31:** no forced selling. Mark everything to market at the close; report realized and unrealized P/L separately.

| Ticker | Target 1 / 2 | Fallback | Stop | Max loss if all 4 tranches filled and stopped* |
|---|---|---|---|---|
| MSFT | +10% / +15% | +2.5% | -12% | ~$240 |
| JPM  | +8% / +12%  | +2.5% | -10% | ~$200 |
| CAT  | +12% / +18% | +3% | -15% | ~$250 (capped: 4 x $416.67) |
| ISRG | +12% / +18% | +3% | -13% | ~$260 |
| XOM  | +8% / +12%  | +2.5% | -10% | ~$200 |

\*About $1,150 total (11.5% of $10,000) if every stock fills all 4 tranches and every stop is hit exactly. Gaps (a stock opening below the stop) could make it worse; the fill rule below prices that honestly.

## How to fill (be honest and consistent - this is the part that keeps the results real)
- **Buys (T2-T4):** the level counts as hit if the day's **low <= level**. Fill price = the **higher** of (level, day's close). We never get a better price than the close or the level.
- **Stand-down (from 2026-12-02):** even if a T2/T3/T4 level is hit, skip that buy if that day **SPY closes down 1.5% or more** vs its prior close, OR the stock's **sector ETF closes down 2% or more** (MSFT: XLK, JPM: XLF, CAT: XLI, ISRG: XLV, XOM: XLE), OR the **stock itself closes down 4% or more** (falling-knife guard). The skipped tranche stays unfilled and can fill on a later day when the level is hit and none of those conditions apply. **Sells (stops, targets, fallback) are never blocked. T1 stays unconditional.** If SPY or sector ETF prices are missing, the helper prints a warning and does not stand down on the missing data (it never invents a price).
- **Sells:** targets count as hit if the day's **high >= level**; stops if the day's **low <= level**. Fill price = the **lower** of (level, day's close).
- **Same day:** check the **stop first** (assume the worst), then targets, then fallback, then buys (skip a T2-T4 buy on a stand-down day). At most one sell event per ticker per day. No buys on a day the position is sold or stopped.
- **Shares** are fractional: `shares = $500 / fill_price`, rounded to 4 decimals. A half-sale is exactly half the shares held.
- Ignore dividends, commissions and taxes. (No ex-dividend dates are expected inside the window for these five; JPM's next earnings are Jan 14, 2027 and the others report after Dec 31.)
- **Market calendar:** closed Fri 12/25 (Christmas). Thu 12/24 is a 1:00 PM ET early close (both verified on nyse.com/markets/hours-calendars, Nov 28). Dec 31 is a normal session; Jan 1 is closed.

## Daily routine (about 5 minutes, after 4:30 PM ET on trading days)
1. Open `ledger.csv` and note each stock's current shares/avg cost (or run `python3 daily_run.py --report --date <today>`).
2. Get today's **open, high, low, close** for each ticker (Yahoo Finance / Google Finance / stockanalysis.com history tab).
3. Apply the rules above, in this order per stock: stop -> targets -> fallback -> buy levels (skip a T2-T4 buy on a stand-down day).
4. Record every fill as one row in `ledger.csv` with the reason (e.g. `T2 ladder`, `TARGET1 half`, `STOP`, `FALLBACK some profit`) and the new cash balance. On quiet days add one row `ALL,NOFILL`.
5. Or let the helper do it: `python3 daily_run.py --date 2026-11-30` (preview) then add `--apply` once the output looks right. It refuses to run the same date twice. If Yahoo blocks it, pass prices by hand: `--manual MSFT=O,H,L,C` for each ticker.
6. Once a week, run the report and ask: did the rules do what we thought? Did we break any rule? Mid-run rule changes are allowed during this paper test (Patrick, 2026-12-02); log each one in `rules.json` `change_log` and in this README, never silently.

## What to learn from the month
- How many tranches filled, and did averaging down help or just add to a loser?
- Did stops save money, or did they sell right before a bounce (whipsaw)? Both happen.
- Did any stock hit a profit target? Did the fallback rule trigger?
- How did the 5 stocks move together? MSFT, CAT and (partly) JPM all trade on the AI-spending story, so they may rise and fall together.
- Beat or lag the S&P 500 over the same period (SPY close 2026-11-27: $728.32)? If the plain index did as well with no work, that is worth knowing.
- If it feels ready after a month, we decide together what (if anything) to do with real money. If not, we run another month. Never put in money you cannot afford to lose.

## Data sources / caveats
- Friday 11/27 closes: Yahoo Finance chart data, cross-checked against stockanalysis.com 'At close: Nov 27, 2026' for all five (they matched). Indexes: CNBC/Reuters/AP (S&P 500 7,297.49, Nasdaq 24,129.50, Dow 50,774.94).
- 52-week highs and moving averages are computed from the same Yahoo daily data. If a number could not be verified, it is not in the file.
- Fundamentals: stockanalysis.com statistics pages (S&P Global Market Intelligence data), company filings and news links in `rules.json`.
- Friday was a half-day session (closed 1:00 PM ET), so volume and the move were unusual: the S&P rose 1.6% that day and 5.6% on the week, so these stocks are NOT at the bottom of November's selloff; they have bounced off the Nov 20 lows already.

## Rule changes log
- 2026-11-28 (before start): CAT capped at $1,666.68 (4 tranches of $416.67) so its worst-case planned loss is ~$250. Patrick approved. Other tickers unchanged ($500 tranches).
- 2026-12-02: Stand-down rule added (Patrick asked for more stand-down days during the paper test). A T2/T3/T4 buy is skipped if that day SPY closes down 1.5% or more, the stock's sector ETF closes down 2% or more, or the stock itself closes down 4% or more vs the prior close. Skipped tranches can still fill later. Sells and T1 are never blocked. See `rules.json` `stand_down` and `change_log`.
