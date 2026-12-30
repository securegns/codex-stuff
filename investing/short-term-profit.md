# Short-term profit

[Investing guide](readme.md) · [Long-term profit](long-term-profit.md)

Use this notebook for trades lasting minutes to weeks. Copy the template for each idea and keep the original rule when recording later changes.

## Template for a trade idea

- **Name and status** — Give the rule a short name and mark it untested, testing, supported or rejected.
- **Source** — Link to the GitHub code at a specific commit. Note the settings used.
- **Market and timing** — Specify the instrument, direction, leverage, chart interval and maximum holding time.
- **Entry** — If ___ happens, enter at ___. State when the signal becomes observable and the earliest realistic execution time.
- **Exit** — Take profit when ___, cut losses when ___ and close any remaining position by ___.
- **Risk** — Record position size, planned loss and what could cause a larger loss, such as a price gap.
- **Test results** — Record dates, trade count, average gain and loss, worst drawdown and net return after spreads, fees, slippage and financing.
- **Failure cases** — Where did the rule lose money? Did it still work on data we kept separate from development?

## Ideas

**Untested research notes.** S1 and S2 manage exits for existing holdings. S3 and S4 decide when to trade. S5 selects which stocks to hold. The time horizon is our filing choice. Actual holding times can vary.

### S1 Alpaca

**Trailing sell stop.** Choose a cash distance **or** a percentage. With a $2 trail, a high of $50 sets the trigger at $48. If the high rises to $55, the trigger moves to $53. It stays there if the price falls.

**What can go wrong?** A drop through the trigger sends a market order. The sale can happen below $53, especially after a gap.

[Source code](https://github.com/alpacahq/alpaca-py/blob/710c238386b8a394e58c7239348bb797082c8306/alpaca/trading/requests.py#L653-L681) · [Order mechanics](https://docs.alpaca.markets/us/v1.1/docs/orders-at-alpaca)

### S2 Zerodha

**Two possible exits.** For a stock you own, choose limit orders and set a lower sell trigger to limit losses and a higher one to take profit. When one fires, the broker submits its limit order and cancels the other trigger.

**What can go wrong?** The price can jump past your limit. Check whether the order filled before assuming you sold.

[Source code](https://github.com/zerodha/pykiteconnect/blob/2f67c46ead6864425744abe5ec386979ee39c69f/kiteconnect/connect.py#L736-L750) · [Broker guide](https://support.zerodha.com/category/trading-and-markets/charts-and-orders/gtt/articles/what-is-the-good-till-triggered-gtt-feature)

### S3 LEAN

**Follow a rising market.** Once a day, compare two SPY averages that give recent prices more weight. When out of the market, buy if the 15-day average is more than 0.015% above the 30-day average. Sell when the 15-day average falls below the 30-day average.

**What can go wrong?** In a sideways market, repeated reversals can cause small losses and trading costs. The example puts the whole portfolio into SPY.

[Source code](https://github.com/QuantConnect/Lean/blob/ea76fb1daa8687c7ea61be6a4dbef8e83d1b4827/Algorithm.Python/MovingAverageCrossAlgorithm.py#L34-L78)

### S4 Backtesting.py

**Reverse on a crossover.** Average the last 10 closing prices and the last 30. When the faster average crosses above the slower one, close the old trade and buy. When it crosses below, close the trade and go short, betting on a fall.

**What can go wrong?** A sudden rally can create large losses on the short side. The code counts price bars, so 10 hourly bars and 10 daily bars give different signals.

[Source code](https://github.com/kernc/backtesting.py/blob/ca2e2611621e472542ba90f7243a1fa06a7d7108/backtesting/test/_test.py#L61-L76)

### S5 Microsoft Qlib

**Replace lower-ranked holdings.** In Qlib’s TopkDropout strategy, a separate model scores the stocks. With the default ranking methods, compare the holdings with the strongest available alternatives. Replace weaker holdings only when alternatives rank higher, subject to trading and minimum holding restrictions.

**Example.** With a full portfolio of 20 stocks and a replacement limit of two, compare the 20 holdings with the two best outsiders. If only one outsider ranks in the top 20, plan one swap. These numbers illustrate a daily review, and can be changed.

**What can go wrong?** A model can fit old data by chance. Frequent swaps add costs even when the score difference is tiny. Test the scores against a simple past-return ranking on unseen dates.

[Source code](https://github.com/microsoft/qlib/blob/8a165037314818e6d6b93dc165841e5582063a74/qlib/contrib/strategy/signal_strategy.py#L74-L245)
