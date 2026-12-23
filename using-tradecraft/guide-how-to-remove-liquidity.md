---
description: Withdraw liquidity, collect fees, or move a position to a different range.
icon: arrow-turn-up
---

# Guide: How to Remove Liquidity

{% stepper %}
{% step %}
### Find your position.

Go to [tradecraft.fi](https://tradecraft.fi), connect your wallet, and go to the **Positions** tab. The tab shows each position, its price range, its amounts, its uncollected fees and its status. The amounts are what a full withdrawal pays at the current pool price.
{% endstep %}

{% step %}
### Withdraw.

- Select **Withdraw** for the position.
- Enter the percentage of the position to withdraw. To close the position, enter 100%.
- Check the least amounts that you receive, select **Confirm withdrawal**, and approve the withdrawal in your wallet.

The least amounts are 1% below the amounts at the current pool price. If the pool would pay less than that at execution, the withdrawal does not execute, and your position does not change.
{% endstep %}

{% step %}
### Collect your fees.

A withdrawal does not pay your fees. After you withdraw 100%, the position shows **Collect fees**. Select it, select **Confirm fee collection**, and approve the collection in your wallet.

After a partial withdrawal, the fees stay on the position.
{% endstep %}
{% endstepper %}

Tradecraft executes orders in batches. The tokens go to your wallet when the order executes. You do not have to accept a transfer.

### Move to a different range

You cannot change the range of a position. Withdraw 100%, collect your fees, then open a position with the new range. See [guide-how-to-provide-liquidity.md](guide-how-to-provide-liquidity.md "mention").

{% hint style="warning" %}
**Move one position at a time**

Between the withdrawal and the new deposit, your liquidity is not in the pool. If you withdraw a large part of the pool's liquidity, there can be too little left to fill trades.

- **Several positions** : move one position. Wait until the new position shows in the **Positions** tab, then move the next one.
- **One position** : withdraw a part of it, for example 25%, and deposit that part in the new range. Wait until the new position shows, then move the next part. Use a slightly different range for each part, so that you have several positions the next time.
{% endhint %}

{% hint style="info" %}
**Do you have V4 LP tokens?**

This page is for V7 positions. To remove liquidity from a V4 pool, see [Guide: How to Remove V4 Liquidity](https://docs.tradecraft.fi/v4-pools/guide-how-to-remove-liquidity).
{% endhint %}

Questions? See [frequently-asked-questions.md](frequently-asked-questions.md "mention").
