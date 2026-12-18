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
metaLinks:
  alternates:
    - /broken/spaces/yE16Xb3IemPxJWydtPOj/pages/QPzbTvC6XsT5gERiU43E
---

# What are Pool Addresses?

{% hint style="info" %}
**Pool Addresses work with the V4 pools.**

V7 pools have no Pool Addresses: use the web app at [tradecraft.fi](https://tradecraft.fi) (see [README.md](README.md "mention")). V4 pools will be deprecated in Q1 2027. Pool Addresses will stop at a later date, and Tradecraft will announce the date.
{% endhint %}

Pool Addresses provide a way to interact with the V4 pools from your wallet, with transfers only, without running a Validator Node.

For each Tradecraft pool we've set up Party IDs that monitor incoming transfer offers and perform specific actions when received. Each action results in a transfer offer back to the user – a swapped asset (trade), LP tokens (add liquidity), or both assets in a pool (remove liquidity).

With Canton Network's transfer proposal feature, assets are safe in your wallet until Tradecraft atomically swaps them, guaranteeing a successful transaction with returned output.

This allows Tradecraft to be used from any wallet that supports CIP-56 tokens (see [wallet-support.md](wallet-support.md "mention")).
