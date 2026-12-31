# Investing exercises

[Investing guide](readme.md) · [Short-term rules](short-term-profit.md) · [Long-term rules](long-term-profit.md)

## Exercise log

Add one row per exercise. Link the exercise name to its notes below. Give each retest a new ID so we can compare versions without losing earlier results.

| ID | Date | Exercise | Rule and version | Net profit or loss | Outcome | Lesson or next step |
| --- | --- | --- | --- | --- | --- | --- |
| E001 | 30 Dec 2026 | [US sector ETFs](#e001-us-sector-etfs) | Mean reversion vs momentum | **−€4.21 (−0.42%)** | Mixed signals, net loss | Test entry confirmation and match trading hours. |

## How to judge the outcome

Record the **money made or lost after costs** separately from **whether the rule met its goal**. For example, a 3% gain is profitable, but it falls short if the goal was to beat a benchmark that gained 5% over the same period.

- **Positive** — The exercise met its stated goal within the risk limit.
- **Negative** — It missed the goal or exceeded the risk limit.
- **Mixed** — Some goals were met and others were missed.
- **Inconclusive** — The evidence is incomplete or there was no clear test for success.
- **Pending** — The exercise is still open.

## Exercise notes

### E001 US sector ETFs

| What we tried | Next morning | What worked or failed | Variables to check next time |
| --- | --- | --- | --- |
| **Technology (SXLK) · €500** — Buy the weakest of 11 sectors after a 1.49% fall in five sessions (mean reversion). | **−1.13%** | We bought without a confirmed rebound. AI profit and rate concerns may have added pressure. | Test a close above the prior day’s high. Check volume, market sentiment, inflation and Fed announcements. |
| **Energy (SXLE) · €500** — Follow a 4.29% rise in five sessions (momentum). | **+0.59%** | The uptrend continued despite higher crude inventories and a roughly 3% oil price drop. | Check sector performance vs the S&P 500, oil prices and inventory releases. |
| **Portfolio · €1,000** — Trade European listings using US backtest signals. | **−€4.21** | The ETF moves imply −€2.70. The remaining €1.51 is unexplained. | Verify FX, fees and spreads. Retest with European trading hours and fixed entry and exit times. |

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
