# 10 · Sell your API with x402 (not written yet)

**Status: placeholder.** This folder has no code. The example is meant to be a short paid
endpoint that charges per call with x402 middleware.

## Package it would use

[`hood402`](https://github.com/nirholas/robinhood-chain-x402) 0.1.1 is on npm (checked
2026-12-10). It describes itself as an x402 payment rail for USDG on Robinhood Chain
(chain 4663) with spec-conformant `exact`/EIP-3009 server middleware, a client fetch wrapper and
a self-hostable facilitator. See [example 09](../09-x402-paid-api-call) for the client side.

## Planned shape

An HTTP route wrapped in a USDG paywall, returning a `hoodchain` quote once the payment
verifies. Read the `hood402` README for the real middleware API before writing it; this repo
does not pin an import or option names yet.
