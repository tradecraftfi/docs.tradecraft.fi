---
icon: question
---

# Frequently Asked Questions

### Having trouble? We offer white glove support.

Email [info@tradecraft.fi](mailto:info@tradecraft.fi) to connect.

### How am I protected when I trade?

You approve an order in your wallet. The order has limits: the most that you pay and the least that you receive. Your tokens stay in your wallet until the order executes.

When the order executes, the payment and the result occur in one transaction. If the pool cannot meet your limits, the order does not execute, and no tokens move.

<details>

<summary>My order did not execute. Why?</summary>

The usual causes are:

- The price moved outside the limits of your order before execution.
- You used the same tokens for a different transaction before execution.

No tokens moved. Get a fresh quote and try again.

</details>

<details>

<summary>Which wallets can I use?</summary>

The web app works with Loop and Walley. More wallets will follow. To ask for a different wallet, email [info@tradecraft.fi](mailto:info@tradecraft.fi).

</details>

<details>

<summary>Do I get LP tokens when I provide liquidity?</summary>

No. The pool records your position for your party. You see it in the **Positions** tab.

</details>

<details>

<summary>Why does my position earn no fees?</summary>

A position earns fees only while the pool price is in its range. The **Positions** tab shows **Out of range** when the price is outside it. The position earns fees again when the price comes back into the range.

</details>

<details>

<summary>Why does my position hold only one token?</summary>

The pool price is outside your range. Below the range, the position holds only the first token of the pair. Above the range, it holds only the second token. See [guide-how-to-provide-liquidity.md](guide-how-to-provide-liquidity.md "mention").

</details>

<details>

<summary>Do I have to watch my position and move it myself?</summary>

No. A position only earns fees while the pool price is in its range, and moving it by hand takes time. [clamm-bot](../integrations/guide-clamm-bot.md "mention") can keep a position around a reference price and move the range for you.

</details>

<details>

<summary>How do I collect my fees?</summary>

In the web app, withdraw 100% of the position, then select **Collect fees**. See [guide-how-to-remove-liquidity.md](guide-how-to-remove-liquidity.md "mention").

</details>

<details>

<summary>I have Tradecraft LP tokens. What do I do with them?</summary>

LP tokens ("TC `SYMBOL`/`SYMBOL` LP") are your share of a V4 pool. See [V4 Pools](https://docs.tradecraft.fi/v4-pools) to remove that liquidity or to move it to a V7 pool.

</details>
