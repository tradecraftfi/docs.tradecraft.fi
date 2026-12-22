---
description: Swap tokens in the Tradecraft web app.
icon: arrow-right-arrow-left
---

# Guide: How to Trade

{% stepper %}
{% step %}
### Connect your wallet.

Go to [tradecraft.fi](https://tradecraft.fi) and connect your wallet in the **Wallet** tab. See [README.md](README.md "mention") for the wallets that you can use.
{% endstep %}

{% step %}
### Choose the tokens and the amount.

Go to the **Trade** tab.

- Select the **Token to pay** and the **Token to receive**.
- Enter the amount to pay or the amount to receive. The web app gets a quote and fills in the other amount.

If the pool does not have enough liquidity for the amount, the web app tells you. Try a smaller amount.
{% endstep %}

{% step %}
### Check the quote.

Select **Next**, then check the amounts under **You pay** and **You receive**.

{% hint style="info" %}
**The quote is an estimate**

Tradecraft executes orders in batches, at the pool price when the batch executes. The web app accepts a price move of up to 1% from the quote. If the price moves more before execution, the trade does not execute, and no tokens move.
{% endhint %}
{% endstep %}

{% step %}
### Confirm and approve.

Accept the terms and conditions and select **Confirm Trade**. Then approve the trade in your wallet.

Your tokens stay in your wallet until the trade executes. Do not use them for a different transaction before then. When the trade executes, the pool takes the tokens that you pay, and the tokens that you receive go to your wallet. You do not have to accept a transfer.
{% endstep %}
{% endstepper %}

### Fees

The swap fee of the V7 pools is **0.3%** of the amount that you pay. The quote includes it. A pool can also charge a fixed fee for each order. If it does, the web app shows it as **Order fee** before you confirm. See [Fees and Pricing](https://docs.tradecraft.fi/fees-and-pricing).

Questions? See [frequently-asked-questions.md](frequently-asked-questions.md "mention").
