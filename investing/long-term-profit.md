# Long-term profit

[Investing guide](readme.md) · [Short-term profit](short-term-profit.md)

Use this notebook for investments held for months to years. Copy the template for each idea and date each review so we can compare the original reasoning with the outcome.

## Template for an investment idea

- **Name and status** — Give the idea a short name and mark it untested, testing, supported or rejected.
- **Source** — Link to the GitHub code at a specific commit or the original research. Note the data source.
- **Investment case** — What could drive returns, and over what period?
- **Selection and entry** — If ___ is true and the price meets ___, buy ___. Use only information published by the decision date.
- **Portfolio rules** — Set the allocation limit, review schedule and conditions for rebalancing.
- **Downside and exit** — What could cause a lasting loss? What evidence would lead us to reduce or sell the holding?
- **Comparison** — Choose a benchmark in advance. Compare total returns over the same dates, including reinvested distributions and costs.
- **Review log** — Record the date, annualized return, worst drawdown, periods of underperformance and what changed in the investment case.

## Ideas

**Untested research notes.** These rules cover stock selection and portfolio allocation. The time horizon is our filing choice. Actual holding times can vary.

### L1 Zipline

**Check the longer trend.** After 300 trading days, compare Apple’s 100-day and 300-day average prices. If the shorter average is higher, aim to hold 100 shares in total. If lower, sell all shares. If equal, do nothing.

**What can go wrong?** The signal can arrive long after a fall begins. The example’s 100 shares are a target holding, not a fresh purchase each day.

[Source code](https://github.com/quantopian/zipline/blob/014f1fc339dc8b7671d29be2d85ce57d3daec343/zipline/examples/dual_moving_average.py#L30-L59)

### L2 bt

**Restore equal weights.** Once a month, split the portfolio equally across all selected assets. With two assets, a drift to 60% and 40% means trimming the larger holding and adding to the smaller one to restore 50% each.

**What can go wrong?** You may keep adding to a declining asset. Trading costs can also eat into returns.

[Source code](https://github.com/pmorissette/bt/blob/e49baed7043f7ed6af31796a9728af2b43995bd5/README.md#L44-L59)

### L3 PyPortfolioOpt

**Aim for smaller swings.** Estimate how much each asset moves and how they move together. Choose the mix with the lowest estimated portfolio volatility. Under the default limits, weights cannot be negative and must add up to 100%.

**What can go wrong?** Assets that usually move differently can fall together in a crisis. This rule can also concentrate money in a few holdings.

[Source code](https://github.com/PyPortfolio/PyPortfolioOpt/blob/a6638d2e06dae6f444fd022cfd4b3c528902a85b/pypfopt/efficient_frontier/efficient_frontier.py#L195-L210)
