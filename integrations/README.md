---
description: >-
  Build apps that surface trading and LP features, or use Tradecraft liquidity
  as a building block for more complex products.
icon: object-union
metaLinks: {}
---

# Integration

Tradecraft is a permissionless decentralized exchange, open for integration by wallets and other dApps.

To integrate the V7 pools, use the [Tradecraft V7 Order DAR](https://github.com/tradecraftfi/tradecraft-amm-order-v2). It is a public Daml package with the contracts that your app needs to swap and to provide liquidity. Start with the [V7 DAR Integration Guide](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md).

### What you can do

* **Swap** : sell an exact amount or buy an exact amount, with a limit that you set.
* **Provide liquidity** : deposit in a price range, withdraw, and collect fees.
* **Pay from the wallet or from standing allocations** : use the user's holdings for each order, or lock tokens in advance for regular trading.
* **See the result of each order** : each finished order has a result contract with its outcome and the amounts that moved.

### How it works

1. **Find the pool.** Get the pools and their factory contracts from the [HTTP API](https://app.gitbook.com/o/yCv1wBUdpK0UqbPlBfEl/s/CCRi0UxKmgIrQPvrXtbk/ "mention").
2. **Get a quote.** The API gives swap and deposit quotes.
3. **Create the order.** The user signs one transaction. No tokens move yet.
4. **Get the result.** Tradecraft executes the open orders of each pool in batches. The tokens move in the transaction that executes the order.

{% hint style="info" %}
**Requirements**

* The participant node of your users needs the `tradecraft-amm-order-v2` package. It does not need the Tradecraft core package.
* The participant node also needs the packages of the tokens that your users trade, for example the DA Utility packages for tokens in a Utility registry.
* Some pools admit only approved holders or approved liquidity providers.
{% endhint %}

### Documentation

* [Guide: V7 DAR Integration](https://github.com/tradecraftfi/tradecraft-amm-order-v2/blob/main/README.md) : the full reference for pools, orders, funding, fees and liquidity. It is the README of the package.
* [Releases](https://github.com/tradecraftfi/tradecraft-amm-order-v2/releases) : the compiled package (DAR) of each version.
* [guide-building-a-trading-interface.md](integrate-tradecraft/guide-building-a-trading-interface.md "mention")
* [HTTP API Docs](https://app.gitbook.com/o/yCv1wBUdpK0UqbPlBfEl/s/CCRi0UxKmgIrQPvrXtbk/ "mention") : use the routes that start with `/v7`.

If you have an integration with the V4 pools, see [V4 Pools](https://docs.tradecraft.fi/v4-pools).

Questions? Email [info@tradecraft.fi](mailto:info@tradecraft.fi).
