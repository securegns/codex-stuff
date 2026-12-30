# Investing

Use this folder to collect investing ideas and test when they work, when they lose money and what they cost. Start with the question you want to answer.

**[Check holidays and overnight costs before trading](#pre-trade-and-overnight-checklist)**

| Notebook | When to use it | Example question |
| --- | --- | --- |
| [Short-term profit](short-term-profit.md) | A trade lasting minutes to weeks | After a breakout, does the price keep rising enough to cover trading costs? |
| [Long-term profit](long-term-profit.md) | An investment held for months to years | Do companies with growing cash flow outperform a broad market index over five years? |

Each notebook has a template. When a rule comes from an open-source tool, link to the exact GitHub file and commit so we can reproduce it even if the code changes. Treat each rule as a hypothesis. Record losing cases alongside profitable ones.

## Pre-trade and overnight checklist

**Before opening a position and again before each overnight hold, check two deadlines for every instrument.** When is the last chance to trade, and when does the broker apply funding? Set a reminder ahead of whichever comes first.

### Market hours and holidays

- [ ] Check each index separately through the planned exit date. Compare the underlying stock exchange calendar, the fund or futures exchange if relevant, and the broker’s holiday hours for the exact contract.
- [ ] Record early closes, full holidays and the next tradable session in your local time. Recheck when countries change their clocks on different dates.
- [ ] If one market closes while another stays open, can you still adjust both positions? A CFD may keep trading while the underlying shares are closed, with wider spreads.

Copy one row per instrument, including any hedge. Include the date and time zone with each time.

| Index and product | Last time to trade | Next open | Funding cutoff | Days charged | Estimated cost or credit |
| --- | --- | --- | --- | --- | --- |
| ___ | ___ | ___ | ___ | ___ | ___ |

### Financing by product

- [ ] **Cash index CFDs** — Check the broker’s long or short rate, markup, cutoff and weekend or holiday multiplier. A single adjustment can cover several days. A short position can still incur a charge.
- [ ] **Futures and futures-based CFDs** — Check expiry, the cost of switching to the next contract and any separate broker fees. Financing may already be reflected in the price.
- [ ] **Leveraged and inverse funds or notes** — Check embedded financing, management fees and the [daily reset](#how-to-read-the-multipliers). Buying with cash usually avoids a separate broker margin loan. Borrowing to buy can add interest.
- [ ] **Shares bought on margin or sold short** — Check interest on the borrowed balance or the stock borrow fee, including how the broker counts non-trading days.

**Example for a cash CFD.** If €2,000 of margin supports €10,000 of exposure, and the broker charges 7.3% annually on that exposure for three days using a 365-day year, the cost is €10,000 × 0.073 × 3 ÷ 365 = **€6**. Use the broker’s actual rate and day count. A holiday alone cannot tell you the charge.

### Decision before the close

- [ ] Check for higher holiday margin requirements. Estimate the loss if prices reopen sharply against you, including funding. An ordinary stop can fill beyond its trigger.
- [ ] Record **hold, reduce or close** and the reason. If you plan to exit, confirm the order filled before trading stops.
- [ ] After reopening, compare the actual funding adjustment and execution price with your estimates. Record any differences for next time.

**Where to check.** The [NYSE calendar](https://www.nyse.com/trade/hours-calendars) lists closures and early finishes. [IG Australia’s cash index example](https://www.ig.com/au/help-and-support/articles/586984-how-is-funding-on-other-markets-calculated) illustrates three days of Friday funding. Other brokers and contracts can use different schedules. Always check the current notice for your account.

## What to study first

**For stock trading, start with [LEAN’s SPY trend rule](short-term-profit.md#s3-lean). For long-term investing, start with [equal weights in bt](long-term-profit.md#l2-bt).** Both let you check the decisions by hand before trying a more complicated algorithm. SPY is a fund tracking the S&P 500.

[Learn the terms](#trading-glossary-in-priority-order) · [Evaluate a result](#gold-standard-for-evaluating-a-strategy) · [Find the code](#open-source-tools-and-trading-rules) · [Compare products](#what-can-we-invest-in-or-trade)

### Research priorities

These priorities reflect how easily we can explain the decisions, compare them with a simple alternative and model real costs. No head-to-head test establishes a profit winner. The prices and percentages below are teaching examples.

| Priority | Tool and rule | First question to test |
| --- | --- | --- |
| 1 | [LEAN · trend following](short-term-profit.md#s3-lean) | Does moving between SPY and cash reduce the worst fall enough to justify missing part of the recovery? Compare with holding SPY including dividends. [LEAN’s default brokerage model assumes zero slippage](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/slippage/supported-models). Change that assumption. |
| 2 | [bt · equal weights](long-term-profit.md#l2-bt) | Does resetting to equal weights monthly beat leaving the same starting portfolio alone after costs? Then try trading only when weights drift materially. |
| 3 | [PyPortfolioOpt · minimum volatility](long-term-profit.md#l3-pyportfolioopt) | Does estimating how stocks move together reduce actual future swings versus equal weights? Check whether one stock dominates. |
| 4 | [Backtesting.py · crossover](short-term-profit.md#s4-backtestingpy) | Check the trades by hand. Does betting against falling stocks add anything over simply moving to cash after borrowing costs? |
| 5 | [Microsoft Qlib · stock ranking](short-term-profit.md#s5-microsoft-qlib) | Can a model rank stocks better than sorting by past returns alone? Give both approaches the same eligible stocks, trade limits and costs. |
| 6 | [Zipline · slower trend](long-term-profit.md#l1-zipline) | Use this historical example to study long averages. Would the rule still work across other stocks chosen before seeing the results? |
| 7 | [Alpaca](short-term-profit.md#s1-alpaca) and [Zerodha](short-term-profit.md#s2-zerodha) · exits | Once the entry rule is fixed, compare alternative exits on the same trades. Learn the order mechanics before placing any order. |

### What the reading changed

- **Trend following has a research basis.** [AQR’s historical study](https://www.aqr.com/insights/research/journal-article/a-century-of-evidence-on-trend-following-investing) tests following price trends across markets. Its results cannot establish that the specific 15/30-day SPY rule works.
- **Start with a trade you can check.** [A Medium walkthrough of Backtesting.py](https://paulconnollywriter.medium.com/start-backtesting-stock-market-trading-strategies-using-python-and-backtesting-py-part-1-b2c8aba9b8e5) illustrates explicit profit and loss exits. [Tobi Lux’s Medium example](https://medium.com/%40Tobi_Lux/backtesting-using-vectorbt-cookbook-part-2-c5f5f409d47c) shows how fixed and percentage fees change a simulation. Check the first few orders before trusting the summary.
- **Challenge the assumptions.** [QuantStart on backtest bias](https://www.quantstart.com/articles/Successful-Backtesting-of-Algorithmic-Trading-Strategies-Part-I/) explains how tuning can inflate results. [Robot Wealth on trading costs](https://robotwealth.com/reduce-trading-costs-and-boost-profits-with-the-no-trade-region-strategy/) suggests tolerating small differences from target weights to avoid unnecessary trades.
- **Question the risk estimate.** [Luís Torres on Medium](https://medium.com/latinxinai/portfolio-optimization-the-markowitz-mean-variance-model-c07a80056b8a) discusses how the risk model affects allocation. [PyPortfolioOpt’s risk-model guide](https://pyportfolioopt.readthedocs.io/en/latest/RiskModels.html) gives alternatives to simply trusting historical estimates.

## Trading glossary in priority order

### 1. Can I lose more than I expect?

| Term | Plain English | Why it matters |
| --- | --- | --- |
| Long / short | A long gains when the price rises. A short gains when it falls. | A directly shorted stock can keep rising, so the possible loss has no fixed ceiling. |
| Position size / exposure | Position size is how much you hold. Exposure is how much market movement affects you. | A €2,000 unleveraged holding that falls 5% costs €100. |
| Leverage / margin | Leverage multiplies exposure. Margin is collateral a broker requires for certain trades. | With €1,000 supporting €5,000 of exposure, a 4% adverse move costs €200 before fees. A broker can force a sale. |
| Drawdown / maximum drawdown | A drawdown measures the drop from a previous peak. The maximum is the worst such drop during the test. | €10,000 falling to €8,000 is a 20% drawdown. It takes a 25% gain to recover. |
| Gross / net return | Gross is the gain or loss before costs. Net deducts costs. | Check commissions, spread, borrowing and overnight financing. Check separately whether tax is included. |
| Win rate / expectancy | Win rate is the fraction of profitable trades. Expectancy is the average gain or loss per trade. | Eight €10 wins and two €50 losses give an 80% win rate but a €20 loss, or −€2 per trade before costs. |

### 2. What makes a trade happen?

| Term | How to read the rule |
| --- | --- |
| Signal / order / fill | A signal says what to do. An order asks the broker to do it. A fill records what actually traded and at what price. |
| Market / limit / stop | A market order seeks immediate execution. A limit sets the worst acceptable price but may never fill. A stop triggers an order when a level is reached. The trigger price is no guarantee of the sale price. |
| Trailing stop / OCO | A trailing sell stop follows new highs. One-cancels-the-other links two exits. Check whether cancellation happens at trigger or fill. See S1 and S2. |
| Bid / ask / spread | The bid is what buyers offer. The ask is what sellers request. Buying at €10.02 and immediately selling at €10.00 costs €0.02 per share even with no commission. |
| Liquidity / slippage | Liquidity is how easily you can trade without moving the price. Slippage is the difference between expected and actual execution prices. |
| Bar / lookback | A bar summarizes one interval’s opening, highest, lowest and closing prices. A 20-bar lookback uses 20 intervals, which could be minutes or days. |
| SMA / EMA / crossover | A simple moving average weights prices equally. An exponential moving average favors recent prices. A crossover occurs when one line changes sides relative to another. S3 uses a small extra entry threshold. |
| Momentum / mean reversion | Momentum assumes recent direction may continue. Mean reversion assumes a move away from a typical level may reverse. They can give opposite instructions after a price jump. |

### 3. Can I trust the results?

| Term | What to check |
| --- | --- |
| Benchmark / total return | A benchmark is the alternative you could have held. Total return includes dividends and other distributions. Compare identical dates and currencies. |
| CAGR | Compound annual growth rate is the steady yearly rate that would turn the starting value into the ending value without deposits or withdrawals. A 21% gain over two years equals 10% a year compounded. |
| Volatility / standard deviation | How widely returns vary around their average. Upside jumps count too. Pair this with maximum drawdown to see actual losses. |
| Sharpe ratio | Average return above a low-risk cash rate divided by the volatility of that excess return. Compare the same periods and annualization. A short, lucky run can look excellent. |
| Backtest / paper trading | A backtest replays history. Paper trading simulates orders as new prices arrive. Both can assume better fills than real trading delivers. |
| In-sample / out-of-sample | Develop the rule on the first period. Reserve later, unseen data for evaluation. Once you tune to that result, it is no longer an independent test. |
| Overfitting / sample size | Choosing the winner from hundreds of settings can reward luck. Count independent opportunities. Many stocks moving together on one day may reflect one event. |
| Look-ahead / survivorship bias | Look-ahead uses information unavailable at the decision time. Survivorship bias leaves out failed or delisted stocks. Both can inflate results. |

### 4. How do portfolios and ranking models work?

| Term | Practical meaning |
| --- | --- |
| Weight / rebalancing / turnover | Weight is a holding’s share of the portfolio. Rebalancing restores target weights. Turnover measures how much gets traded. Higher turnover usually raises costs. |
| Correlation / covariance | Both describe how returns move together. Correlation scales the relationship from −1 to +1. Covariance also reflects the size of the swings. L3 uses covariance to estimate portfolio risk. |
| Diversification / concentration | Diversification spreads risk across different sources. Ten stocks tied to the same industry can still be one concentrated bet. |
| Shrinkage | Blend noisy historical estimates with a simpler assumption so a portfolio is less sensitive to random patterns. Compare the result with equal weights. |
| Universe / score / rank | The universe contains eligible stocks. A model assigns scores and sorts them into ranks. A top-ranked stock can still lose money if the whole market falls. |
| Walk-forward testing | Repeatedly fit on past data and test on the next period. Combine only those later test results to see how the rule behaved through changing markets. |

## Gold standard for evaluating a strategy

1. **Write the rule before testing.** Fix the eligible stocks, dates, entry, exit, position size, benchmark and largest loss you could tolerate.
2. **Replay a realistic trade.** If the signal needs today’s final close, use the next available trading opportunity. Check splits, dividends, delistings and all costs.
3. **Try to break it.** Test unseen periods, rising and falling markets, nearby settings and higher costs. Record every version tried.
4. **Report the trade-off.** Record net CAGR, maximum drawdown, Sharpe ratio, turnover and trade count alongside the benchmark. For individual trades, add expectancy.
5. **Keep the evidence separate.** Label results as historical, paper or live. A strategy that wins only with free trading or one carefully chosen date range stays unproven.

**Example decision.** A strategy earns 9% annually with a 30% worst drop. Its benchmark earns 8% with a 12% worst drop. If our agreed maximum drawdown was 20%, the strategy fails that test despite its higher return.

## Open-source tools and trading rules

Start with the **rule** column for plain English. Each note links to the exact code version reviewed. A broker SDK is a library a broker publishes for developers. The first two projects document real brokerage features. We have no evidence that brokers trade their own money using these sample strategies.

| GitHub project | Role and license | What we verified | Rule |
| --- | --- | --- | --- |
| [alpacahq/alpaca-py](https://github.com/alpacahq/alpaca-py) | Broker SDK · Apache-2.0 | [Alpaca’s order guide](https://docs.alpaca.markets/us/v1.1/docs/orders-at-alpaca) describes trailing stops. | [S1 · Trailing sell stop](short-term-profit.md#s1-alpaca) |
| [zerodha/pykiteconnect](https://github.com/zerodha/pykiteconnect) | Broker SDK · MIT | [Zerodha’s guide](https://support.zerodha.com/category/trading-and-markets/charts-and-orders/gtt/articles/what-is-the-good-till-triggered-gtt-feature) explains paired sell triggers. | [S2 · Two possible exits](short-term-profit.md#s2-zerodha) |
| [QuantConnect/Lean](https://github.com/QuantConnect/Lean) | Live trading engine · Apache-2.0 | [QuantConnect documents live broker connections](https://www.quantconnect.com/docs/v2/lean-cli/live-trading/brokerages). | [S3 · Follow a rising market](short-term-profit.md#s3-lean) |
| [kernc/backtesting.py](https://github.com/kernc/backtesting.py) | Backtesting · AGPL-3.0 | A strategy from the project’s test suite. | [S4 · Reverse on a crossover](short-term-profit.md#s4-backtestingpy) |
| [quantopian/zipline](https://github.com/quantopian/zipline) | Historical live platform · Apache-2.0 | [Quantopian used Zipline for live trading](https://github.com/quantopian/zipline#readme). This is a historical example. | [L1 · Check the longer trend](long-term-profit.md#l1-zipline) |
| [pmorissette/bt](https://github.com/pmorissette/bt) | Portfolio testing · MIT | The project’s monthly rebalancing example. | [L2 · Restore equal weights](long-term-profit.md#l2-bt) |
| [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | Portfolio construction · MIT | An optimizer that estimates a lower-risk mix. | [L3 · Aim for smaller swings](long-term-profit.md#l3-pyportfolioopt) |
| [microsoft/qlib](https://github.com/microsoft/qlib) | Stock ranking · MIT | TopkDropout limits replacements using a separate model’s scores. | [S5 · Replace lower-ranked holdings](short-term-profit.md#s5-microsoft-qlib) |

### Adding another project

1. Check the license and link to evidence of who uses it. Distinguish broker-published tools, live integrations and research examples.
2. Give the rule the next S or L number. Link to the exact commit and lines, explain the trigger and action, and include one way it can fail.
3. Link the table row to the note. Keep the rule marked untested until we record results after costs on data outside the development period.

## What can we invest in or trade?

Availability depends on the country, broker and account. Check the product's terms before assuming a particular leverage level is available.

| Category | Instrument | How it works | Main risk |
| --- | --- | --- | --- |
| Ownership | Stocks | Buy shares in a company. Returns come from price changes and any dividends. | A company can fail and its shares can become worthless. |
| Diversified exposure | Broad-market index funds and ETFs | Hold a basket of investments through one fund. | The whole market can fall. |
| Leveraged long | +3× or +5× exchange-traded products | Aim to multiply a benchmark's gain or loss over a stated period, often one day. | A sharp drop can wipe out the investment. |
| Inverse (short) | −1×, −3× or −5× exchange-traded products | Aim to move opposite the benchmark over the stated period. | A rising benchmark causes losses, amplified at −3× and −5×. |
| Derivatives | Contracts for difference (CFDs) | **Buy to open (go long)** if you expect the price to rise. **Sell to open (go short)** if you expect it to fall. Neither position gives you ownership of the asset. | Leverage magnifies losses. Overnight financing and forced closure can affect results. |
| Derivatives | Options | A call gives the buyer the right to buy and a put gives the right to sell at a set price under the contract's expiry terms. | Buyers can lose the full premium. Some sellers face unlimited losses. |
| Digital assets | Spot crypto | Buy a digital asset directly. | Prices can swing sharply, and custody adds risk. |

## How to read the multipliers

For a product targeting **daily** returns, the sign tells you the direction and the number tells you the size of the move. These are targets before fees and tracking differences.

| Benchmark today | +3× | +5× | −1× | −3× | −5× |
| --- | --- | --- | --- | --- | --- |
| +2% | +6% | +10% | −2% | −6% | −10% |
| −2% | −6% | −10% | +2% | +6% | +10% |

**Daily resets matter.** Suppose a benchmark rises 10% and then falls 10%. Starting from 100, it ends at 99. A +3× daily product would go from 100 to 130 to 91. It loses 9% over two days even though the benchmark loses only 1%.

Some leveraged products are debt securities with issuer risk. Check the legal structure, reset period, fees and any early termination rules in the product documents.
