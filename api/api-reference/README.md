---
icon: clock-rotate-left
---

# Changelog

## v1.42

### New Data

* USD trading volume of every V7 pool (`/v7/volume`)
* Each V7 pool's reserves in `GET /v7/pools`
* Fixed order fees: `orderFee` on pools and swap quotes, `orderFee1`/`orderFee2` on deposit, withdrawal and collection quotes

### Changes

* Swap quotes accept `mode=exactOutput` to quote a fixed amount to receive
* Deposit quotes accept `minExecutionPrice`/`maxExecutionPrice` and return the largest debit within the limits (`maxAmount1`/`maxAmount2`)
* `GET /tradeDiscountCap` is removed from the reference (see [Fees and Pricing](https://docs.tradecraft.fi/fees-and-pricing))

## v0.0.16 Initial Release

### Available Data

* API health check
* List of pools and pool holdings
* Token details
* Current pool asset prices
* Fee rates
* Trade quotes
* Add and withdraw liquidity quotes
