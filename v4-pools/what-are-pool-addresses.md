---
icon: paste
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
---

# What are Pool Addresses?

{% hint style="info" %}
**Pool Addresses work only with the V4 pools.**

V4 pools will be deprecated in Q1 2027. The Pool Address of a pool stops when the pool is empty. All remaining Pool Addresses will stop at a later date, which Tradecraft will announce in advance. For the V7 pools, use the web app at [tradecraft.fi](https://tradecraft.fi). See [Get Started](https://app.gitbook.com/s/dF47DwfCAGYAD1QW2BrD/).
{% endhint %}

Pool Addresses provide a way to interact with the V4 pools from your wallet, with transfers only, without running a Validator Node.

For each Tradecraft pool we've set up Party IDs that monitor incoming transfer offers and perform specific actions when received. Each action results in a transfer offer back to the user – a swapped asset (trade), or both assets in a pool (remove liquidity).

With Canton Network's transfer proposal feature, assets are safe in your wallet until Tradecraft atomically swaps them, guaranteeing a successful transaction with returned output.

This allows the V4 pools to be used from any wallet that supports CIP-56 tokens (see [wallet-support.md](wallet-support.md "mention")).
