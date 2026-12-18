---
description: Move your liquidity from a V4 pool to a V7 concentrated-liquidity pool.
icon: arrow-right-to-bracket
---

# Guide: Moving Liquidity to V7 Pools

Tradecraft has V7 pools for the same pairs as the V4 pools. Tradecraft does not move your liquidity. To move, you remove your liquidity from the V4 pool and open a position in the V7 pool.

### V4 LP tokens and V7 positions

|  | V4 pool | V7 pool |
| --- | --- | --- |
| **Price range** | All prices. | A range that you choose. A full range is also possible. |
| **Your share** | LP tokens ("TC `SYMBOL`/`SYMBOL` LP") in your wallet. | A position that the pool records for your party and your range. It is not a token in your wallet, and you cannot transfer it. |
| **Fees** | Stay in the pool and add to the value of your LP tokens. | You earn fees only while the pool price is in your range. The fees stay apart from your liquidity until you collect them. |
| **When the price moves** | The pool always holds both tokens. | Outside your range, the position holds only one token and earns no fees. |
| **How you add and remove** | Transfers to the Pool Address. | The Tradecraft web app, or an integration. V7 pools have no Pool Addresses. |

### Move from V4 to V7

{% stepper %}
{% step %}
### Remove your liquidity from the V4 pool.

Follow [guide-how-to-remove-liquidity.md](guide-how-to-remove-liquidity.md "mention"). You get both tokens back in your wallet.
{% endstep %}

{% step %}
### Choose a price range.

See [Guide: How to Choose a Price Range](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-choosing-a-price-range) for options, examples and risks. A full range is the closest to a V4 position. Compare the V7 pool price with the market price before you deposit.
{% endstep %}

{% step %}
### Open the V7 position.

Follow [Guide: How to Provide Liquidity](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-provide-liquidity). You can move all your liquidity at one time, or in parts.
{% endstep %}

{% step %}
### Monitor the position.

Check in the **Positions** tab if the price is in your range. Your fees build up on the position. See [Guide: How to Remove Liquidity](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/guide-how-to-remove-liquidity) to withdraw, collect fees or change the range.
{% endstep %}
{% endstepper %}

Questions? Email [info@tradecraft.fi](mailto:info@tradecraft.fi).
