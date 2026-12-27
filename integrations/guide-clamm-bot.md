---
description: Keep a V7 position in its range automatically with clamm-bot.
icon: robot
---

# Guide: Automating a Liquidity Position with clamm-bot

[clamm-bot](https://github.com/tradecraftfi/clamm-bot) is an open-source bot that looks after a concentrated-liquidity position on a Tradecraft V7 pool for you. You pick a price range and a price to follow. The bot keeps your liquidity around that price, moving the range when the price gets close to the edge.

It is for the liquidity provider who chose a band around the price and wants the re-centering done for them, and for the issuer who wants to keep a market around its token without watching it. See [guide-choosing-a-price-range.md](../using-tradecraft/guide-choosing-a-price-range.md "mention") for the range options and their trade-offs.

## What it does

Every polling interval, the bot catches up on your party's ledger transactions, reads the pool price and your reference price, runs its safety checks, and decides whether the current range is still right. If it isn't, it moves the range: withdraw, collect fees, get a quote, deposit. One order at a time, each waiting for ledger proof of the last.

That is all it does. It will not swap, mint, redeem, or send funds to a wallet.

## What you can count on

* **Public interfaces only.** The bot uses the [`tradecraft-amm-order-v2`](https://github.com/tradecraftfi/tradecraft-amm-order-v2) order package, the Tradecraft HTTP API, and your own participant, CIP-103 wallet, or Walley, Loop or Lattice account.
* **It holds no keys, unless you choose Walley, Loop or Lattice.** Your participant or your CIP-103 wallet signs.
* **When in doubt, it stops.** Anything it can't explain makes it wait for you instead of guessing.

## Strategies

| Strategy | Follows | Good for |
| --- | --- | --- |
| `accreting-peg` | An issuer NAV feed. A falling price is treated as a serious fault. | A yield-bearing token against a stable one |
| `reference-follow` | An external price feed, up and down. | A pair with a price source you trust |
| `fixed-peg` | A constant. The range never moves, even in a depeg. | Two tokens on the same peg |
| `spot-recenter` | The average of recent pool prices the bot has recorded. | A pair with no outside price |

## Know the limits

* **A move isn't atomic.** Withdraw and deposit are separate orders, and for the moment in between your liquidity is out of the pool. If a safety check fails after the withdrawal, your funds wait in your standing allocations and the bot alerts you.
* **It can't top up your tokens.** As the price moves, the position trades one token for the other. If one runs too low for the next deposit, the bot keeps the position it has and tells you how much is missing.
* **It doesn't swap.** After a big one-way move your position holds mostly one token, and a new range needs both. A range wide enough to hold the price is worth more than a narrow one that follows it.

## Where to go next

The bot's repository has four guides:

1. [Quick start](https://github.com/tradecraftfi/clamm-bot/blob/main/QUICKSTART.md) — run the bot on a simulator in five minutes, with no funds and no keys.
2. [How to pick your range](https://github.com/tradecraftfi/clamm-bot/blob/main/RANGES.md) — the one big decision, and a tool that suggests a range for your pool.
3. [From the simulator to a real network](https://github.com/tradecraftfi/clamm-bot/blob/main/GOING-LIVE.md) — point it at a real pool on testnet or mainnet.
4. [Runbook](https://github.com/tradecraftfi/clamm-bot/blob/main/RUNBOOK.md) — day-to-day operation: alerts, topping up, stopping.

The bot comes in two editions that behave the same, one in [Python](https://github.com/tradecraftfi/clamm-bot/tree/main/python) and one in [Haskell](https://github.com/tradecraftfi/clamm-bot/tree/main/haskell). Same config file, same commands, same decisions. The reference, with every setting, is the [README](https://github.com/tradecraftfi/clamm-bot/blob/main/README.md).
