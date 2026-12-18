---
description: Move your liquidity from a V4 pool to a V7 concentrated-liquidity pool, and choose a price range.
icon: bullseye
---

# Guide: Moving Liquidity to V7 Pools

Tradecraft has V7 pools for the same pairs as the V4 pools. A V7 pool is a concentrated-liquidity pool: you put your liquidity in a price range that you choose.

Tradecraft does not move your liquidity. To move, you remove your liquidity from the V4 pool and open a position in the V7 pool.

{% hint style="info" %}
**V4 deprecation**

V4 pools will be deprecated in Q1 2027. The V4 pools stay on chain, and your V4 liquidity stays untouched until you move it. Pool Addresses will stop at a later date. After that, you can remove V4 liquidity only through DAR choices (an integration). Tradecraft will make more announcements, and will try to contact each LP well before Pool Addresses stop.
{% endhint %}

This page tells you how a V7 position works, how to move, and which range options you have. It does not recommend an option.

# 1.0 - V4 LP tokens and V7 positions

|  | V4 pool | V7 pool |
| --- | --- | --- |
| **Price range** | All prices. | A range that you choose. A full range is also possible. |
| **Your share** | LP tokens ("TC `SYMBOL`/`SYMBOL` LP") in your wallet. | A position that the pool records for your party and your range. It is not a token in your wallet, and you cannot transfer it. |
| **Fees** | Stay in the pool and add to the value of your LP tokens. | You earn fees only while the pool price is in your range. The fees stay apart from your liquidity until you collect them. |
| **When the price moves** | The pool always holds both tokens. | Outside your range, the position holds only one token and earns no fees. |
| **How you add and remove** | Transfers to the Pool Address. | The Tradecraft web app, or an integration. V7 pools have no Pool Addresses. |

# 2.0 - How a V7 position works

### The range

- A range has a lower price and an upper price. The pool gives prices as the second token per the first token. For CC/USDCx, the price is USDCx per CC.
- The tick spacing of each V7 pool is 10. One tick is 0.01% of price, so range edges move in steps of about 0.1%.
- A full range goes from about 0.0000000001 to 10,000,000,000. It works like a V4 position.
- You have one position for each pool and range. A deposit to the same range adds to that position. A deposit to a different range opens a second position.
- You cannot change the range of a position. To move to a new range, you close the position and open a new one.

### In range and out of range

- **In range** : the position holds both tokens. It earns a share of the fees of each swap. Your share is your liquidity divided by all the liquidity at the current price.
- **Price below your range** : the position holds only the first token (for CC/USDCx, only CC). It earns no fees.
- **Price above your range** : the position holds only the second token (for CC/USDCx, only USDCx). It earns no fees.
- When the price comes back into the range, the position earns fees again. You do not have to do anything.

A narrow range puts more liquidity at each price than a wide range of the same value. As a result, it earns a larger share of the fees while it is in range. It also goes out of range after a smaller price move, and its impermanent loss is larger (see 5.0).

### Fees

- The fee of the V7 pools is **0.3%** of each swap input. 0.2% goes to the LPs whose range contains the price. 0.1% goes to Tradecraft as the operator.
- The pool takes the fee in the input token of each swap. You earn fees in both tokens.
- Fees do not add to your liquidity. The pool keeps them for your position until you collect them.
- A withdrawal does not pay your fees. To get your fees, collect them. In the web app, you collect the fees of a position after you withdraw all its liquidity.

### Funding a deposit

A V7 pool accepts three ways to pay for a deposit:

- **From your wallet** : the pool takes the tokens from your wallet when it executes the deposit. The web app uses this way.
- **From standing allocations** : you lock tokens for Tradecraft in advance, and the pool uses them deposit after deposit. To get the tokens back to your wallet, you send a withdrawal request. This way is available through an integration.
- **From allocations that you name in the order** : also through an integration.

Transfers to an address do not work for V7 pools. Withdrawals and fee collections need no funding. The tokens go to your wallet.

# 3.0 - Open, change and close a position

You manage V7 positions in the Tradecraft web app at [tradecraft.fi](https://tradecraft.fi). **[TBD: screenshots.]**

{% stepper %}
{% step %}
### Connect your wallet.

Connect your wallet in the **Wallet** tab. The web app works with these wallets: Loop, Walley, Sable and Lattice. More wallets will follow. To ask for a different wallet, email [info@tradecraft.fi](mailto:info@tradecraft.fi).
{% endstep %}

{% step %}
### Open a position.

Go to the **Deposit** tab and choose the pool. The tab shows the price unit and the current price.

- Enter the **Min price** and the **Max price** of your range.
- Choose a token and enter an amount of it. The quote gives the amount of the other token. A range fully above or below the current price takes only one token.
- Optional: enter the **Lowest price** and the **Highest price** for execution. The pool rejects the deposit if its price is outside these limits when the deposit executes.

Check the amounts under **You deposit**, then select **Deposit**.
{% endstep %}

{% step %}
### Approve and wait for the result.

Approve the deposit in your wallet. Tradecraft executes orders in batches. The pool calculates the amounts at the price when the batch executes, so the amounts can be different from the quote.
{% endstep %}

{% step %}
### Change or close the position.

The **Positions** tab shows each position, its range status, its amounts and its uncollected fees.

- **Add liquidity** : deposit again with the same range.
- **Remove part** : select **Withdraw** and enter a percentage. The fees stay on the position.
- **Close** : withdraw 100%, then select **Collect fees**.
- **Move to a new range** : close the position, then open a position with the new range.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
**Developers**

Wallets and other apps can send deposit, withdrawal and collection orders to V7 pools. An integration can also collect fees without a withdrawal. See the [Tradecraft V7 Order DAR](https://github.com/tradecraftfi/tradecraft-amm-order-v2) reference.
{% endhint %}

# 4.0 - Move from V4 to V7

{% stepper %}
{% step %}
### Remove your liquidity from the V4 pool.

Follow [guide-how-to-remove-liquidity.md](guide-how-to-remove-liquidity.md "mention"). You get both tokens back in your wallet.
{% endstep %}

{% step %}
### Choose a range.

See the options in 5.0. Compare the V7 pool price with the market price before you deposit.
{% endstep %}

{% step %}
### Open the V7 position.

Follow 3.0. You can move all your liquidity at one time, or in parts.
{% endstep %}

{% step %}
### Monitor the position.

Check if the price is in your range. Your fees build up on the position. In the web app, you collect them when you close the position.
{% endstep %}
{% endstepper %}

# 5.0 - Options by how active you want to be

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

# 6.0 - Risks

- **Impermanent loss** : when the price moves, your position can be worth less than the tokens would be in your wallet. A narrower range has a larger loss for the same move. The loss becomes permanent when you withdraw or move the range.
- **Out of range** : outside your range, you earn no fees. You hold only one token: the token that lost value against the other.
- **No guaranteed fees** : fees depend on swap volume, on the time the price is in your range, and on the liquidity of other LPs.
- **Execution price** : Tradecraft executes orders in batches. The price can move between your quote and the execution.
- **Token risk** : each token has its own issuer and registry. A problem with a token affects the positions that hold it.
- **Contract risk** : V7 pools run on Daml contracts on the Canton Network. An audit of the V7 contracts is available on request from [info@tradecraft.fi](mailto:info@tradecraft.fi).

# 7.0 - Learn more

- [Concentrated liquidity](https://docs.uniswap.org/concepts/protocol/concentrated-liquidity) (Uniswap v3 docs) : ranges, and why a narrow range earns more fees per unit of value.
- [Range orders](https://docs.uniswap.org/concepts/protocol/range-orders) (Uniswap v3 docs) : positions fully above or below the price.
- [Uniswap v3 whitepaper](https://app.uniswap.org/whitepaper-v3.pdf) : the math of positions, ticks and fees.
- [Fees and Pricing](https://docs.tradecraft.fi/fees-and-pricing) : how Tradecraft fees work.

V7 pools work like Uniswap v3 pools in these points. The Tradecraft facts on this page (fees, tick spacing, funding, batches) apply to Tradecraft.

Questions? Email [info@tradecraft.fi](mailto:info@tradecraft.fi), or see [frequently-asked-questions.md](frequently-asked-questions.md "mention").
