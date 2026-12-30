# Investing

Use this folder to collect investing ideas and test when they work, when they lose money and what they cost. Start with the question you want to answer.

| Notebook | When to use it | Example question |
| --- | --- | --- |
| [Short-term profit](short-term-profit.md) | A trade lasting minutes to weeks | After a breakout, does the price keep rising enough to cover trading costs? |
| [Long-term profit](long-term-profit.md) | An investment held for months to years | Do companies with growing cash flow outperform a broad market index over five years? |

Each notebook has a template. When a rule comes from an open-source tool, link to the exact GitHub file and commit so we can reproduce it even if the code changes. Treat each rule as a hypothesis. Record losing cases alongside profitable ones.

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
