# Investing exercises

[Investing guide](readme.md) · [Short-term rules](short-term-profit.md) · [Long-term rules](long-term-profit.md)

## Exercise log

Add one row per exercise. Link the exercise name to its notes below. Give each retest a new ID so we can compare versions without losing earlier results.

| ID | Date | Exercise | Rule and version | Net profit or loss | Outcome | Lesson or next step |
| --- | --- | --- | --- | --- | --- | --- |
| E001 | 30 Dec 2026 | [US sector ETFs](#e001-us-sector-etfs) | Mean reversion vs momentum | **−€1.37 (−0.14%)** unrealised | Pending · mixed signals | Confirm reversals and enforce the planned exit. |

## How to judge the outcome

Record the **money made or lost after costs** separately from **whether the rule met its goal**. For example, a 3% gain is profitable, but it falls short if the goal was to beat a benchmark that gained 5% over the same period.

- **Positive** — The exercise met its stated goal within the risk limit.
- **Negative** — It missed the goal or exceeded the risk limit.
- **Mixed** — Some goals were met and others were missed.
- **Inconclusive** — The evidence is incomplete or there was no clear test for success.
- **Pending** — The exercise is still open.

## Exercise notes

### E001 US sector ETFs

**Opened 30 Dec 2026 · Updated 31 Dec 2026 at 12:11 PM** · €500 per ETF, no leverage. Portfolio value **€998.63**, up **€2.84** since the morning check. Both positions remain open.

| What we tried | 31 Dec morning | 12:11 PM | What worked or failed | What to check next |
| --- | --- | --- | --- | --- |
| **Technology (SXLK)** · Mean reversion after a 1.49% five-session fall, weakest of 11 sectors | −1.13% | **−€5.42 (−1.09%)** | We entered before a rebound. Inflation, rate expectations and AI profitability concerns may have weighed on sentiment. | Test a close above the prior high with stronger institutional volume. Track sentiment, Treasury yields and Fed expectations. |
| **Energy (SXLE)** · Momentum after a 4.29% five-session gain | +0.59% | **+€5.55 (+1.11%)** | Direction right. Oil initially fell about 3% after an inventory surprise. A later reported 6% oil rally amid geopolitical tensions may have helped. The model missed that catalyst. | Track crude inventories, oil prices, geopolitical news and sector strength versus the S&P 500. |
| **Portfolio** · Two sectors, European listings, US backtest | −€4.21 (−0.42%) | **−€1.37 (−0.14%)** | Energy offset the technology loss, but we held past the planned exit. | Match European and US trading hours, set an exit deadline and include currency conversion, fees and spreads. |

**Cost check.** The reported ETF amounts sum to +€0.13. The €1.50 difference from the portfolio result remains unexplained (€1.51 in the morning). Verify against the broker statement before attributing it to currency conversion.

**Decision.** Retest each change separately. One mixed result does not establish consistent profitability.

### Exercise template

Copy the template below for each exercise. Use “unknown” for missing figures. Keep the original result intact when a rule changes.

### E___ — Exercise name

- **Date and setup** — Test period, instrument, direction, position size, leverage and whether this was a backtest, paper trade or live trade.
- **Rule tested** — Link to the short-term or long-term rule, or describe the original algorithm and its settings.
- **Success criteria** — What did we expect? Which benchmark or target and risk limit did we set before starting?
- **What happened** — Record entries, exits and any unexpected events, such as a holiday closure or price gap.
- **Financial result** — Record profit or loss after fees, spread, slippage and overnight financing. Include currency, percentage return and the largest drop where available.
- **Outcome and lesson** — Choose an outcome above. What helped, what hurt and what remains uncertain?
- **Algorithm decision** — Keep, revise, retire or gather more evidence. If revising, write the old rule and the proposed change side by side.
- **Follow-up** — Compare the original and revised rules on fresh data under the same conditions. Link the retest ID and record which version we adopted and why.
