---
description: Compare range options, with worked examples and risks.
icon: bullseye
---

# Guide: How to Choose a Price Range

When you open a position, you choose its price range. This page compares some options by how active you want to be. It does not recommend an option. See [guide-how-to-provide-liquidity.md](guide-how-to-provide-liquidity.md "mention") for how a position works.

# 1.0 - Options

The examples use the CC/USDCx pair at a price of **0.0763 USDCx per CC**, and a deposit worth **10,000 USDCx**. "Fees vs full range" compares the fees of the same deposit in a full range, while the price is in range. The values do not include fees. "Hold" is the value of the deposited tokens if you keep them in your wallet. _Numbers illustrative._

| Option | Range (USDCx per CC) | You deposit | Fees vs full range | Out of range when CC… | Value if CC falls 30% (hold) | Value if CC rises 30% (hold) |
| --- | --- | --- | --- | --- | --- | --- |
| **Full range** | All prices | 65,557 CC + 5,000 USDCx | 1× | Never | 8,367 (8,500) | 11,402 (11,500) |
| **Wide** | 0.0381–0.1525 | 65,556 CC + 5,000 USDCx | 3.4× | Halves or doubles | 8,045 (8,500) | 11,165 (11,500) |
| **Moderate** | 0.0610–0.0915 | 59,281 CC + 5,479 USDCx | 10.4× | Moves 20% | 7,453 (8,644) | 10,432 (11,356) |
| **Narrow** | 0.0725–0.0801 | 63,936 CC + 5,123 USDCx | 40.5× | Moves 5% | 7,093 (8,537) | 10,120 (11,463) |
| **Ladder** | Wide + moderate + narrow | 63,349 CC + 5,169 USDCx | 1.7× to 12.9× | In parts | 7,677 (8,550) | 10,736 (11,450) |

### Passive : full range or wide range

- **How** : deposit in a full range, or in a wide range such as half to double the current price (0.0381–0.1525). Check the position from time to time.
- **Trade-off** : the full range never goes out of range and has the smallest impermanent loss. Its fee share is the smallest. The wide range earns 3.4 times the fees of the full range while CC stays between half and double the price.
- **Example** : CC falls 30%. The full-range position is worth 8,367 USDCx, 1.6% less than hold. The wide position is worth 8,045 USDCx, 5.4% less than hold. Both still earn fees.

### Moderate : a band around the price, re-centered now and then

- **How** : deposit in a band of about 20% below and above the price (0.0610–0.0915). When the price moves near an edge, move the position to a new band around the new price.
- **Trade-off** : the position earns 10.4 times the fees of the full range while it is in range. Each move to a new band makes the impermanent loss permanent. A move can also need a swap, at the swap fee, to get both tokens again.
- **Example** : CC falls 20% to 0.0610. The position is now 139,589 CC and earns no fees. It is worth 8,517 USDCx, 6.4% less than hold. To re-center, you withdraw, collect your fees, swap about half of the CC to USDCx, and deposit in 0.0488–0.0732.

{% hint style="info" %}
You don't have to re-center by hand. [clamm-bot](../integrations/guide-clamm-bot.md "mention") can move the range for you, following a reference price.
{% endhint %}

### Active : a narrow range

- **How** : deposit in a band of about 5% below and above the price (0.0725–0.0801). Check the price often and move the position when it goes out of range.
- **Trade-off** : the position earns 40.5 times the fees of the full range while it is in range. A 5% move takes it out of range. It has the largest impermanent loss of these options.
- **Example** : CC falls 30%. The position is 132,856 CC and is worth 7,093 USDCx, 16.9% less than hold. It stopped earning fees when CC fell 5%.

### Ladder : several positions

- **How** : split the deposit into several positions. The example puts 5,000 USDCx in the wide range, 3,000 in the moderate band and 2,000 in the narrow band.
- **Trade-off** : near the price, the ladder earns 12.9 times the fees of the full range. Within 20% of the price, it earns 4.8 times. Up to half or double the price, it earns 1.7 times. A large move takes the inner positions out of range, but the wide position still earns fees. You manage three positions.
- **Example** : CC falls 30%. The ladder is worth 7,677 USDCx, 10.2% less than hold. The wide position still earns fees.
- **Other form** : you can also put positions next to each other. A position fully above the current price takes only CC. When the price rises through it, its CC changes to USDCx. A position fully below the price takes only USDCx.

### Fee example

Assume that the other LPs have liquidity equal to a full-range deposit of 500,000 USDCx. Assume also that swaps of 100,000 USDCx each day occur at prices in your range. The LPs share 200 USDCx each day (0.2%). Your 10,000 USDCx position earns about:

| Full range | Wide | Moderate | Narrow | Ladder (near the price) |
| --- | --- | --- | --- | --- |
| 3.9 USDCx/day | 12.8 USDCx/day | 34.4 USDCx/day | 89.5 USDCx/day | 41.1 USDCx/day |

These amounts apply only while the price is in your range. They become smaller when other LPs also use narrow ranges. _Numbers illustrative._

# 2.0 - Risks

- **Impermanent loss** : when the price moves, your position can be worth less than the tokens would be in your wallet. A narrower range has a larger loss for the same move. The loss becomes permanent when you withdraw or move the range.
- **Out of range** : outside your range, you earn no fees. You hold only one token: the token that lost value against the other.
- **No guaranteed fees** : fees depend on swap volume, on the time the price is in your range, and on the liquidity of other LPs.
- **Execution price** : Tradecraft executes orders in batches. The price can move between your quote and the execution.
- **Token risk** : each token has its own issuer and registry. A problem with a token affects the positions that hold it.
- **Contract risk** : V7 pools run on Daml contracts on the Canton Network. Halborn audited the V7 contracts in October 2026: see the [audit report](https://www.halborn.com/audits/obsidian/tradecraft-amm-v7-289623). An audit does not remove all risk.

# 3.0 - Learn more

- [Concentrated liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity) (Uniswap v3 docs) : ranges, and why a narrow range earns more fees per unit of value.
- [Range orders](https://docs.uniswap.org/concepts/protocol/range-orders) (Uniswap v3 docs) : positions fully above or below the price.
- [Uniswap v3 whitepaper](https://app.uniswap.org/whitepaper-v3.pdf) : the math of positions, ticks and fees.
- [Fees and Pricing](https://docs.tradecraft.fi/fees-and-pricing) : how Tradecraft fees work.

V7 pools work like Uniswap v3 pools in these points. The fees and the batch execution on this page are specific to Tradecraft.

Questions? Email [info@tradecraft.fi](mailto:info@tradecraft.fi), or see [frequently-asked-questions.md](frequently-asked-questions.md "mention").
