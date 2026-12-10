# 09 · x402 paid API call (not written yet)

**Status: placeholder.** This folder has no code. The example is meant to show a client
paying for a metered API call over [x402](https://github.com/coinbase/x402).

## Packages it would use

Both packages are on npm now (checked 2026-12-10):

- [`hood402`](https://github.com/nirholas/robinhood-chain-x402) 0.1.1: an x402 payment rail for
  USDG on Robinhood Chain, with `exact`/EIP-3009 server middleware, a client fetch wrapper and
  a self-hostable facilitator.
- [`hood-api`](https://github.com/nirholas/robinhood-chain-api) 0.1.1: a market-data API for
  Robinhood Chain. Its paid endpoints settle USDC on Base or Base Sepolia through `x402-fetch`,
  not USDG on Robinhood Chain, so a USDG flow needs a `hood402` server on the other side.

## Planned shape

```
Client -> GET a paid route
       -> 402 Payment Required (x402 challenge)
       -> client signs and attaches payment
       -> retry -> 200 OK with the data
```

`hoodchain`'s `usdg.ts` documents that USDG has no EIP-2612 `permit`, which matters for any
USDG payment flow. Until this example is written, read the `hood402` README for the real
client API. Contributions that fill this folder in are welcome.
