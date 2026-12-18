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

Questions? See [frequently-asked-questions.md](frequently-asked-questions.md "mention").
