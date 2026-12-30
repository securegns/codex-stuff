# Investing

Use this folder to collect investing ideas and test when they work, when they lose money and what they cost. Start with the question you want to answer.

| Notebook | When to use it | Example question |
| --- | --- | --- |
| [Short-term profit](short-term-profit.md) | A trade lasting minutes to weeks | After a breakout, does the price keep rising enough to cover trading costs? |
| [Long-term profit](long-term-profit.md) | An investment held for months to years | Do companies with growing cash flow outperform a broad market index over five years? |

Each notebook has a template. When a rule comes from an open-source tool, link to the exact GitHub file and commit so we can reproduce it even if the code changes. Treat each rule as a hypothesis. Record losing cases alongside profitable ones.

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
| Derivatives | Contracts for difference (CFDs) | Trade a price change with a broker, long or short, without owning the asset. | Leverage magnifies losses. Overnight financing and forced closure can affect results. |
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
