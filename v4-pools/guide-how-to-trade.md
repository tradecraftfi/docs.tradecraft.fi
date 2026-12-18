---
description: Trade in a V4 pool with a transfer from your wallet.
icon: arrow-right-arrow-left
---

# Guide: How to Trade with Pool Addresses

This guide is for the V4 pools. To trade in the web app, see [Guide: How to Trade](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-trade).

{% stepper %}
{% step %}
### Use a supported wallet.

See [wallet-support.md](wallet-support.md "mention") for a full list.
{% endstep %}

{% step %}
### Get a price estimate (optional).

Go to the [Quotes](https://app.gitbook.com/s/CCRi0UxKmgIrQPvrXtbk/routes/quotes "mention") page and click "Test it" for the "Get trade quote for fixed input" API.

Enter the token that you send in `tokenA`, the token that you want in `tokenB`, and the amount that you send in `givingAmount`. Then press "Send".

{% hint style="warning" %}
**Important**

Amounts shown are not a guaranteed promise of return. Factors like protocol use and market movements, among others, may result in receiving a different number of tokens than the shown estimate.
{% endhint %}
{% endstep %}

{% step %}
### Send & receive.

Go to [pools-and-pool-addresses.md](pools-and-pool-addresses.md "mention") and copy the **Swapping Address** of the pool. The same address works in both directions. For example, you can use it to trade from CC to CBTC, or from CBTC to CC.

From your supported wallet, send a transfer offer of the tokens you'd like to trade to the Swapping Address.

Trades are executed on-chain at the current price of the pool, and therefore may be subject to slippage. If you'd like to specify a minimum number of tokens to receive back for the trade, include that number as the first text in the memo field of your transfer. It is a good idea to account for slippage in the minimum you specify, so your trade does not get rejected. For further details, read [guide-specifying-minimums.md](guide-specifying-minimums.md "mention").

In a minute or two you should receive a return offer of the other token. In most wallets you will need to manually accept the incoming transfer, unless the incoming token is CC.
{% endstep %}
{% endstepper %}

Questions? Check out our [frequently-asked-questions.md](frequently-asked-questions.md "mention") page.
