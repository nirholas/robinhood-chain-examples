# 13 · Launch a coin on testnet (not written yet)

**Status: placeholder.** This folder has no code. The example is meant to launch a memecoin
on Robinhood Chain testnet (46630).

## Package it would use

[`hood-launcher`](https://github.com/nirholas/robinhood-chain-launcher) 0.1.0 is on npm
(checked 2026-12-10): a coin launcher for Robinhood Chain that deploys on NOXA or through a
direct Uniswap v3 rail, with the `hood-launch` and `hood-auto` bins. Read its README for the
real commands and options before writing this example.

## Planned shape

Launch a token from a faucet-funded testnet key, then print the new token address, the launch
transaction hash and an explorer link, using the same funded-key pattern as
[example 04](../04-swap-memecoin). The testnet faucet needs a human in a browser
(Turnstile and Google sign-in), see example 04's README.
