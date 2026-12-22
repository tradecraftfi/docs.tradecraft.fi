---
description: How swap fees work, and who keeps the pools deep.
icon: money-bill-simple-wave
---

# Fees and Pricing

Tradecraft is designed to make every Canton-listed asset reliably available to traders, with deep liquidity across conditions.

### How Tradecraft markets work

Tradecraft is an automated market maker (AMM) running on Canton. Pools hold inventory in pairs of tokens. The V7 pools are concentrated-liquidity pools: each liquidity provider chooses the price range of its liquidity. Anyone can [trade against a pool](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-trade) or [provide liquidity](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-provide-liquidity) to a pool. Market makers bring supply to the pools where traders need it.

Three groups make Tradecraft markets work:

| Participant | What they do | What they earn |
| --- | --- | --- |
| **Liquidity providers** | Deposit tokens into pools so that trades have inventory to settle against. | A share of swap fees while the price is in their range. |
| **Market makers** | Trade against the pools to keep prices in line with other markets and to bring supply where traders need it. | The trading margin on each trade, less fees. |
| **Traders** | Trade for any purpose: wallet swaps, settlement, hedging, rebalancing. | Deep available liquidity. |

### Standard fees

The base swap fee on Tradecraft is usually **0.30%** (30 basis points) of trade size, paid by the trader at the time of the swap. In the V7 pools, 0.20% goes to the liquidity providers whose range contains the pool price, and 0.10% goes to Tradecraft. The fee amount and the liquidity provider/operator fee split can vary by pool.

The same fee rate applies to trades of all sizes in a pool.

### Liquidity providers

Liquidity providers (LPs) deposit pairs of tokens into Tradecraft pools so that incoming trades have inventory to settle against. In a V7 pool, an LP chooses a price range. While the pool price is in that range, the LP earns a share of every swap fee, in proportion to its share of the liquidity at the current price. Outside the range, the LP earns no fees.

The deeper a pool's inventory, the more demand it can absorb without running thin. Tradecraft's incentive programs are designed to encourage stable, long-term liquidity, so that pools deepen over time and traders can rely on them across conditions.

Anyone can become a liquidity provider on Tradecraft. See [Guide: How to Provide Liquidity](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-provide-liquidity).

Additional incentive programs may be available for liquidity providers with larger or longer-term commitments. Liquidity providers participating in these programs are expected to maintain consistent participation across the pairs they cover. Contact [partnerships@tradecraft.fi](mailto:partnerships@tradecraft.fi) to discuss eligibility.

**Example**

Consider an LP with 10% of the liquidity at the current price. If the price stays in the LP's range and the pool sees $1,000,000 in daily trade volume:

* Swap fees for the liquidity providers: $1,000,000 x 0.20% = **$2,000/day**
* LP's share (10%): **$200/day**

LP earnings scale linearly with pool volume and with the LP's share of the liquidity in range. _Numbers illustrative._

### Market makers

Market makers keep Tradecraft prices in line with other markets. When demand for a token is larger than the supply in a pool, a market maker gets the token from another source, such as another chain or another Canton venue, and sells it to the pool. The market maker earns the difference between the two prices, less fees.

Anyone can trade against the pools with their own strategy. An agreement with Tradecraft is not necessary.

Tradecraft also has agreements with market makers. The terms are set in each agreement, and can include a minimum trade size and performance targets. Contact [partnerships@tradecraft.fi](mailto:partnerships@tradecraft.fi) to discuss an agreement.

### Traders

Traders are the participants Tradecraft is ultimately built for: anyone swapping tokens, whether through a wallet, an integrated app, or a trading desk. Traders pay the swap fee of the pool. The quote includes it.

**Example**

At a swap fee of 0.30%:

* A $200 swap pays a fee of **$0.60**.
* A $50,000 swap pays a fee of **$150.00**.

_Numbers illustrative._

### Self-dealing safeguards

Tradecraft's incentive system is designed around the following principles to limit extraction of incentives without performing the underlying economic activity:

* **Self-trading should not be profitable.** Rewards distributed on any trade are designed so that the rewards earned are smaller than the costs of executing it, making it uneconomical for a participant to trade against themselves.
* **Incentives should be proportional to fees paid.** No incentive should pay out more than the system collects in fees on the activity it rewards.

### A permissionless system

Tradecraft is designed so that anyone can provide liquidity and trade against the pools:

* Liquidity providers can deposit to and withdraw from the pools freely. Some pools admit only approved holders or approved liquidity providers.
* Market makers can run their own strategies against the pools.
* The package any external party can run is the same package Tradecraft itself runs. There is no privileged operator version.

As Tradecraft's gas costs come down through ongoing protocol improvements, the set of profitable strategies widens to include participants who don't currently have the capital efficiency to compete.

### Changes and updates

Fee values can change. The most recent fee schedule is the one on this page.
