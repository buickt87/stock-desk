# Month-end report: December paper-trading practice

**Practice only. No real money. Not financial advice.**

Period: Monday, November 30, 2026 through Thursday, December 31, 2026.
Result below is **as recorded in the ledger** (`ledger.csv`). Nothing was force-sold on December 31. Open positions are marked to the December 31 close.

## Today's close review (Thursday, December 31)

No fills today. The ledger records `2026-12-31, ALL, NOFILL`. No stand-down skips today, and no stand-down data warning.

Yahoo Finance daily bars, December 31, 2026 (regular session, close stamped 4:00 PM ET):

| Ticker | Open | High | Low | Close |
|---|---:|---:|---:|---:|
| MSFT | 461.39 | 462.60 | 452.99 | 457.31 |
| JPM | 307.58 | 307.77 | 303.75 | 305.29 |
| CAT | 573.50 | 575.82 | 564.65 | 567.74 |
| ISRG | 429.95 | 430.90 | 425.40 | 430.44 |
| XOM | 163.59 | 163.73 | 162.01 | 163.73 |
| SPY | 728.30 | 729.18 | 718.71 | 723.41 |

MSFT and JPM are still open and fully loaded (all four tranches). Neither close reached its fallback, and neither day's low reached its stop. CAT, ISRG, and XOM were already closed and stay closed. No rule change was made since the December 30 close review.

There is no "tomorrow" for this December setup. Friday, January 1, 2027 is a market holiday, and this run ends today.

## Account result, as recorded

| | Amount |
|---|---:|
| Starting pretend cash | $10,000.00 |
| Cash at the December 31 close | $6,138.19 |
| Open positions marked to market | $3,959.21 |
| **Total account value** | **$10,097.40** |
| Change vs $10,000 | **+$97.40 (+0.97%)** |
| Realized P&L | **+$138.23** |
| Unrealized P&L | **-$40.84** |

Cash is about 61% of the account. The two open positions are about 39%.

SPY closed at $723.41 on December 31, versus $728.32 on November 27: **-$4.91 (-0.67%)**, price only, no dividends. As recorded, the practice account finished ahead of that SPY comparison by about 1.6 percentage points. That gap is small, and one month does not show a lasting edge.

## Per-stock outcome

| Stock | Tranches filled | Status at month end | Close Dec 31 | Avg cost | Realized | Unrealized |
|---|---|---|---:|---:|---:|---:|
| MSFT | 4 of 4 (T1–T4) | Open, 4.2885 shares | 457.31 | 466.37 | $0.00 | -$38.86 |
| JPM | 4 of 4 (T1–T4) | Open, 6.5447 shares | 305.29 | 305.59 | $0.00 | -$1.98 |
| CAT | 2 of 4 (T1–T2) | Closed by fallback on Dec 21 | 567.74 | 550.33 | +$47.11 | $0.00 |
| ISRG | 3 of 4 (T1–T3) | Closed by fallback on Dec 21 | 430.44 | 416.55 | +$48.07 | $0.00 |
| XOM | 3 of 4 (T1–T3) | Closed by fallback on Dec 24 | 163.73 | 155.69 | +$43.05 | $0.00 |

16 of 20 planned tranches filled.

- **MSFT** bought all four tranches and finished below its average cost. Close 457.31 is 4.5% under the fallback of 478.03, and 10.3% above the stop of 410.41. From the November 27 close of 492.85, MSFT itself fell 7.2%.
- **JPM** bought all four tranches and finished almost flat versus its average cost. Close 305.29 is 2.6% under the fallback of 313.23. The day's high, 307.77, stayed under that fallback. From the November 27 close of 322.96, JPM fell 5.5%.
- **CAT** filled T1 and T2 only. T3 (508) and T4 (480) were never reached; CAT's lowest low in the window was 528.00 on December 11. The fallback sold all 1.5143 shares at 581.44 on December 21, for +$47.11. CAT closed December 31 at 567.74. If those shares had still been held, the mark would have been about +$26.36, so the fallback sale locked in more than holding to the end would have shown. CAT is the capped name: $416.67 per tranche.
- **ISRG** filled T1–T3. T4 (380) was never reached; the lowest low was 394.47 on December 10. The fallback sold all 3.6010 shares at 429.90 on December 21, for +$48.07. ISRG closed December 31 at 430.44, so holding would have been about +$50.02, roughly $2 more. A near tie.
- **XOM** filled T1–T3. T4 (143) was never reached; the lowest low was 145.68 on December 16. The fallback sold all 9.6344 shares at 160.16 on December 24, for +$43.05. XOM closed December 31 at 163.73, so holding would have been about +$77.46, roughly $34 more than the recorded sale. The fallback took a small profit and left later gains uncaptured. That is what "don't get greedy" does: it banks a gain and can miss a further rise.

## Stops, targets, and fallback

- Hard stops: **none hit**.
- Target 1 and Target 2: **none hit**. The profit targets of 8% to 12% were never reached.
- Some-profit fallback, active from December 21: **three hits**. CAT and ISRG on December 21, XOM on December 24.
- After a full exit, no ticker was bought again. That rule held.
- December 31: no forced selling. MSFT and JPM remain open in the ledger.

## Stand-down skips, and whether they helped

The stand-down rule started December 2. It skipped a T2/T3/T4 buy when SPY closed down 1.5% or more, the sector ETF closed down 2% or more, or the stock closed down 4% or more. Seven skips were recorded:

| Date | Skip | Why | What happened later |
|---|---|---|---|
| Dec 4 | MSFT T3 | SPY -1.5%; XLK -3.8% | Filled Dec 9 at 460.00 |
| Dec 7 | MSFT T3 | XLK -2.2% | Filled Dec 9 at 460.00 |
| Dec 10 | MSFT T4 | SPY -2.9%; XLK -4.1% | Filled Dec 11 at 445.00 |
| Dec 10 | CAT T2 | SPY -2.9%; XLI -3.6%; CAT -7.8% | Filled Dec 11 at 530.00 |
| Dec 10 | ISRG T3 | SPY -2.9%; XLV -2.3%; ISRG -4.1% | Filled Dec 11 at 402.67 |
| Dec 11 | XOM T2 | XLE -4.8%; XOM -5.3% | Filled Dec 14 at 156.00 |
| Dec 15 | XOM T3 | XLE -2.3% | Filled Dec 16 at 150.00 |

Every skipped tranche later filled. None was lost for the rest of the month.

Compared with the fill the same rule would have recorded on the skip day:

- MSFT T3: the skip-day rule price would also have been 460.00, same as December 9. No price difference.
- MSFT T4: the skip-day rule price would also have been 445.00, same as December 11. No price difference. The December 11 recorded fill was above that day's high (see below).
- CAT T2: skip day December 10 would have filled at 530.20 (the close). The later fill was 530.00. About $0.19 better, which is noise.
- ISRG T3: skip day December 10 would have filled at 398.00. The later fill was 402.67. That delay bought fewer shares for the same $500. At the December 21 sale price, the difference is about $6 worse.
- XOM T2: skip day December 11 would have filled at 156.00, same as December 14. No price difference. Both the hypothetical skip-day price and the recorded later price were above that day's high.
- XOM T3: skip day December 15 would have filled at 150.00, same as December 16. No price difference. The December 16 recorded fill was above that day's high.

**Did stand-down help?** Not in any meaningful way this month. It delayed buys by one to three sessions. Most later fills used the same rule price. The one clear cost was ISRG, about $6. It did not avoid a stop, because no stop was hit. It also did not keep a tranche from filling. A useful guard on paper, but this month does not show that it saved money.

## Rule changes during the month

1. **November 28, before the start:** CAT capped at $1,666.68 (four tranches of $416.67) so its planned worst-case loss at the stop stayed around $250. Patrick approved this. Effect: CAT used the smaller tranche on both of its buys. CAT never reached its stop, so the cap was not tested by a loss. It did mean less money in CAT than in the other names.
2. **December 2:** stand-down rule added, at Patrick's request, so the paper test would have more days that skip a dip buy. Effect: seven skipped buys, all of which filled later, with little net effect on the recorded result, as above.

No other rule changes were logged. The fill formula itself was not changed, even after the problem below was found.

## Three buys recorded above the day's high

The buy rule records the higher of the buy level and the day's close. After a drop through a level, that price can sit above the day's high, which means the stock never traded there that day.

As recorded in the ledger, these three buys are above the day's high:

- **MSFT, December 11, T4:** recorded at 445.00. Day high 443.25, low 435.70, close 439.91.
- **XOM, December 14, T2:** recorded at 156.00. Day high 153.66, low 150.72, close 151.23.
- **XOM, December 16, T3:** recorded at 150.00. Day high 147.57, low 145.68, close 146.90.

Those recorded prices are worse than a price the market actually traded, so they make the buys look more expensive, not cheaper. They are still the prices in the ledger, and this report uses the ledger as recorded. They are a reason not to treat the +0.97% as a clean, realistic result. The ledger was not rewritten.

## What this month did and did not prove

What it did show:

- The written rules could be followed day by day, including quiet days, stand-downs, and the fallback sales.
- The fallback did what it was written to do: take a small profit instead of waiting for a larger target. It sold CAT, ISRG, and XOM. CAT's sale looks better than holding to December 31. XOM's sale looks worse than holding. ISRG is about even.
- Dip buying put the most money into the two names that finished below their average cost, MSFT and JPM, because those were the ones that kept falling to later tranches. Averaging down filled the ladder. It did not produce a profit by December 31.
- After the three exits, most of the account sat in cash, because a closed ticker could not be bought again. That limited both further gains and further losses.

What it did not prove:

- One month is mostly luck. A +0.97% finish, or a small lead over SPY, is not evidence that this dip-buying method works.
- It did not test the stops, and it did not test the profit targets. Those rules never fired.
- It did not test a rising market and a falling market separately in a way that would support using real money.
- Paper fills ignore commissions, slippage, and nerves, and three recorded buys were above the day's high.
- It did not show that standing down improves results.

## Call

**Run another month.**

Reasons: the recorded gain is small, the sample is one month, the profit targets and stops were never tested, three ledger buys were priced above the day's high, and most of the account ended in cash. That is not enough to treat this dip-buying setup as ready for real money.

Patrick has already approved continuing practice with the 2027 adaptive setup starting January 4, 2027. That next practice run is still pretend money. This report does not recommend any real trade.

Saved December 31, 2026, after the close review.
