---
description: Open a position in a V7 pool and earn a share of the swap fees.
icon: arrow-turn-down
---

# Guide: How to Provide Liquidity

A V7 pool is a concentrated-liquidity pool. You put your liquidity in a price range that you choose, and you earn a share of the swap fees while the pool price is in that range.

# 1.0 - Open a position

{% stepper %}
{% step %}
### Connect your wallet.

Go to [tradecraft.fi](https://tradecraft.fi) and connect your wallet in the **Wallet** tab. See [README.md](README.md "mention") for the wallets that you can use.
{% endstep %}

{% step %}
### Choose a pool and a price range.

Go to the **Deposit** tab and choose the pool. The tab shows the price unit and the current price. Compare the current price with the market price before you deposit.

Enter the **Min price** and the **Max price** of your range. See [guide-choosing-a-price-range.md](guide-choosing-a-price-range.md "mention") for options and examples.
{% endstep %}

{% step %}
### Enter the amount.

Choose a token and enter an amount of it. The quote gives the amount of the other token. A range fully above or below the current price takes only one token.

If you have only one of the two tokens, you can swap some of it first. See [guide-how-to-trade.md](guide-how-to-trade.md "mention").
{% endstep %}

{% step %}
### Set execution limits (optional).

Enter the **Lowest price** and the **Highest price** for execution. The pool rejects the deposit if its price is outside these limits when the deposit executes. The limits must be inside your price range. If you leave them empty, the web app accepts up to 1% more of each token than the quote.
{% endstep %}

{% step %}
### Deposit.

Check the amounts under **You deposit**, select **Deposit**, and approve the deposit in your wallet.

Tradecraft executes orders in batches. The pool calculates the amounts at the price when the batch executes, so the amounts can be different from the quote. The position then shows in the **Positions** tab.
{% endstep %}
{% endstepper %}

To add liquidity to a position, deposit again with the same range. To withdraw, collect fees or change the range, see [guide-how-to-remove-liquidity.md](guide-how-to-remove-liquidity.md "mention").

# 2.0 - How a position works

### The range

- A range has a lower price and an upper price. The pool gives prices as the second token per the first token. For CC/USDCx, the price is USDCx per CC.
- The tick spacing of each V7 pool is 10. One tick is 0.01% of price, so range edges move in steps of about 0.1%.
- A full range goes from about 0.0000000001 to 10,000,000,000. A full-range position is always in range.
- You have one position for each pool and range. A deposit to the same range adds to that position. A deposit to a different range opens a second position.
- You cannot change the range of a position. To move to a new range, you close the position and open a new one.

### In range and out of range

- **In range** : the position holds both tokens. It earns a share of the fees of each swap. Your share is your liquidity divided by all the liquidity at the current price.
- **Price below your range** : the position holds only the first token (for CC/USDCx, only CC). It earns no fees.
- **Price above your range** : the position holds only the second token (for CC/USDCx, only USDCx). It earns no fees.
- When the price comes back into the range, the position earns fees again. You do not have to do anything.

A narrow range puts more liquidity at each price than a wide range of the same value. As a result, it earns a larger share of the fees while it is in range. It also goes out of range after a smaller price move, and its impermanent loss is larger (see [guide-choosing-a-price-range.md](guide-choosing-a-price-range.md "mention")).

### Fees

- The fee of the V7 pools is **0.3%** of each swap input. 0.2% goes to the LPs whose range contains the price. 0.1% goes to Tradecraft as the operator.
- The pool takes the fee in the input token of each swap. You earn fees in both tokens.
- Fees do not add to your liquidity. The pool keeps them for your position until you collect them.
- A withdrawal does not pay your fees. To get your fees, collect them. In the web app, you collect the fees of a position after you withdraw all its liquidity.

### The position

The pool records your position for your party and your range. It is not a token in your wallet, and you cannot transfer it. The **Positions** tab shows its range, its status, its amounts and its uncollected fees.

{% hint style="info" %}
**Developers**

Wallets and other apps can send deposit, withdrawal and collection orders to V7 pools. An integration can also fund deposits from standing allocations, and collect fees without a withdrawal. See [Liquidity orders](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#9-liquidity-orders) in the V7 DAR Integration Guide.
{% endhint %}

# 3.0 - Split your liquidity across ranges

A V7 pool can have only a few LPs. Your position can then be a large part of the liquidity at the current price, or all of it. You cannot change the range of a position: you withdraw, then deposit again. Between the two, your liquidity is not in the pool. If too little liquidity stays, trades get a worse price or do not execute, and you earn no fees from them.

For this reason, do not put all your liquidity in one position:

- **Open several positions in tiers**, from a narrow range to a wide range.
- **Give each position a different range.** The pool keeps one position for each party and range, so deposits to the same range become one position.
- **Make the ranges overlap at the current price.** When you move one position, the others then continue to fill trades.

Each tier can have its own strategy. A narrow range earns a larger share of the fees for its value, but it goes out of range first. Manage the narrowest tier actively and the next tier less often. Leave the widest tier mostly in place.

For example, at a price of 0.0763 USDCx per CC, you can split 10,000 USDCx as follows:

| Position | Range (USDCx per CC) | Value | When you move it |
| --- | --- | --- | --- |
| Narrow 1 | 0.0687–0.0801 | 1,000 USDCx | Often: when the price goes out of the range |
| Narrow 2 | 0.0725–0.0839 | 1,000 USDCx | Often: when the price goes out of the range |
| Moderate | 0.0610–0.0915 | 3,000 USDCx | Sometimes: when the price comes near an edge |
| Wide | 0.0381–0.1525 | 5,000 USDCx | Rarely: after a large, lasting price change |

<figure><img src=".gitbook/assets/lp-split-ranges.svg" alt="A step chart of one LP's liquidity by price. A wide, a moderate and two narrow ranges add up, so the liquidity goes up in steps toward the current price of 0.0763 USDCx per CC. The part below the price is USDCx and the part above it is CC."><figcaption><p>The tiers add up. Your liquidity is highest near the current price, where all the ranges overlap.</p></figcaption></figure>

The narrow tier has two positions with an offset. When the price goes out of one of them, the other can still be in range. You can then move the first one to the new price while the second one continues to fill trades.

All four ranges contain the current price. When you move one position, about 70% or more of your liquidity at that price stays available for trades. _Numbers illustrative._

Each move makes the impermanent loss permanent, and it can need a swap. To compare the ranges, see [guide-choosing-a-price-range.md](guide-choosing-a-price-range.md "mention").

When you change your ranges, move one position at a time. See [guide-how-to-remove-liquidity.md](guide-how-to-remove-liquidity.md "mention").

### Managing a position automatically

You don't have to watch and move a position yourself. [clamm-bot](../integrations/guide-clamm-bot.md "mention") is an open-source bot that keeps a position around a reference price and moves the range when the price nears an edge.

Questions? See [frequently-asked-questions.md](frequently-asked-questions.md "mention").
