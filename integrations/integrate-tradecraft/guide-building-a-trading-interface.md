---
icon: arrow-right-arrow-left
---

# Guide: Building a Trading Interface

This guide shows how to build a swap interface for the Tradecraft V7 pools with the [HTTP API](https://app.gitbook.com/s/CCRi0UxKmgIrQPvrXtbk/) and the [Tradecraft V7 Order DAR](https://github.com/tradecraftfi/tradecraft-amm-order-v2).

## Token Support

If your wallet fully supports CIP-56 tokens, you can integrate all Tradecraft pools for trading.

If your wallet supports only some Canton tokens, limit your interface to the tokens that your wallet supports.

Liquidity in a V7 pool is a position that the pool records. It is not a token, so your wallet does not have to show LP tokens.

## Pools API

To get all V7 pools, use `GET /v7/pools` on the [Pools](https://app.gitbook.com/s/CCRi0UxKmgIrQPvrXtbk/routes/pools "mention") page:

```shell
curl https://api.tradecraft.fi/v1/v7/pools | jq
```

Each pool has two instruments, `instrument1` and `instrument2`. Each instrument has an `admin` and an `id`. Use both to identify a token, because two registries can use the same `id`. An `id` is not always a display name: for example, the `id` of CC is `Amulet`. Map each instrument to the name and icon that your wallet shows.

To get the token pairs, make a map from each token to the tokens that it shares a pool with. For a CC/USDCx pool and a CC/CBTC pool, the result looks like this:

```javascript
const tradableTokens = {
    'CC': ['USDCx', 'CBTC'],
    'USDCx': ['CC'],
    'CBTC': ['CC']
}
```

Now you can create a widget with two token drop-downs, like the image below. Put each entry of `tradableTokens` in the first drop-down, and the array of that token in the second. One swap order uses one pool.

<figure><img src="../.gitbook/assets/Screenshot 2026-01-29 at 11.29.19 AM.png" alt=""><figcaption></figcaption></figure>

## Quote API

{% hint style="warning" %}
**Important**

Show quotes to users as _estimates_. The pool price can move between the quote and the execution of the order. The limits in the order protect the user.
{% endhint %}

Use `GET /v7/swap/quote/{inputToken}/{outputToken}` on the [Quotes](https://app.gitbook.com/s/CCRi0UxKmgIrQPvrXtbk/routes/quotes "mention") page. The tokens are instrument `id` values.

* **The user enters the amount to pay** : send it as `amount`.
* **The user enters the amount to receive** : send it as `amount`, and add `mode=exactOutput`.

```shell
curl "https://api.tradecraft.fi/v1/v7/swap/quote/USDCx/CNTN?amount=10" | jq
```

Use these fields of the reply:

* `debit` - the total that the user pays, with fees.
* `credit` - the amount that the user receives, after fees.
* `partial` - `true` if the pool does not have enough liquidity for the full amount. Ask the user for a smaller amount.

## Initiating a Trade

Create a swap order with the Tradecraft V7 Order DAR:

1. Get the factory contract of the pool from `GET /v7/disclosures/factories`.
2. Calculate the limits from the quote and the slippage that your user accepts. For an exact amount to pay, set the least amount to receive. For an exact amount to receive, set the most to pay. In both cases, the maximum debit of the order must include the fees: use the `debit` value of the quote or more.
3. Exercise `Factory_CreateOrders` with the user as the actor. To pay from the wallet, name the user's holdings in the order.
4. Follow the order until its `Result` contract appears.

The [V7 DAR Integration Guide](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md) has the details:

* [Discover pools](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#4-discover-pools)
* [Create orders](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#5-create-orders)
* [Swap orders](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#6-swap-orders) : the directions, the limits and the price limit.
* [Funding from the wallet](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#7-immediate-mode-funding-from-the-wallet)
* [The order lifecycle](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md#8-the-order-lifecycle) : the results of an order.
