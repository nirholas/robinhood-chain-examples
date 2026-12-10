# robinhood-chain-examples: runnable examples for Robinhood Chain

<!-- three.ws:badges -->
[![GitHub stars](https://img.shields.io/github/stars/nirholas/robinhood-chain-examples?style=flat&logo=github)](https://github.com/nirholas/robinhood-chain-examples/stargazers) [![Last commit](https://img.shields.io/github/last-commit/nirholas/robinhood-chain-examples?style=flat)](https://github.com/nirholas/robinhood-chain-examples/commits) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat)](https://github.com/nirholas/robinhood-chain-examples/pulls) [![AI agent friendly](https://img.shields.io/badge/AI%20agents-AGENTS.md%20%2B%20llms.txt-6d5dfc?style=flat)](https://github.com/nirholas/robinhood-chain-examples/blob/HEAD/AGENTS.md)
<!-- /three.ws:badges -->


**robinhood-chain-examples is a collection of 14 numbered example projects for Robinhood Chain (an Arbitrum Orbit L2, chain ID `4663`, testnet `46630`): 10 are runnable Node, browser and React projects, and 4 are placeholder notes for packages that have since shipped.**

Robinhood Chain hosts Robinhood's tokenized Stock Tokens, a Chainlink price-feed registry,
USDG, and two native memecoin launchpads (NOXA and The Odyssey). Every runnable example
is small and self-contained: `npm install` it and run it. They start from a raw `viem`
read with no SDK and build up to a live dashboard, a Telegram bot, and a paper-trading
strategy loop, showing what the [`hoodchain`](https://github.com/nirholas/robinhood-chain-sdk)
SDK does for you at each step.

**Browse the gallery:** [nirholas.github.io/robinhood-chain-examples](https://nirholas.github.io/robinhood-chain-examples/).
Example 07's live price page is embedded and running on the landing page, and every
example README is rendered with syntax highlighting.

## Quickstart

```bash
git clone https://github.com/nirholas/robinhood-chain-examples
cd robinhood-chain-examples/examples/02-stock-price-sdk
npm install
node index.js AAPL TSLA NVDA
```

Example 02 is the whole idea in a few lines (reads only, no wallet or key):

```js
import { createHoodClient, getQuote } from 'hoodchain'

const hood = createHoodClient() // mainnet 4663, public RPC, multicall batching on
const q = await getQuote(hood, 'AAPL')
console.log(q.priceUsd, q.feed, q.ageSeconds)
```

## Prerequisites

- **Node.js `^22.20.0 || >=24.5.0`** (the `engines` range) for every example (all use native ESM and, where relevant,
  the built-in `WebSocket`/`fetch`).
- **No wallet, key, or funds** for examples 01, 02, 03, 05, 06, 07, 08, 12,
  and 14, they are read-only (or paper-trading, no real funds) against the
  public Robinhood Chain RPC.
- Example 04's swap **quote** is also read-only; **executing** needs a funded
  testnet key (see [Environment variables](#environment-variables)).
- The [`hoodchain`](https://github.com/nirholas/robinhood-chain-sdk) SDK is
  on npm as `hoodchain`. Examples pin `^0.1.0` in their `package.json`, a
  plain `npm install` resolves it. If you're developing against an unreleased
  local SDK build instead, see [Installing `hoodchain`](#installing-hoodchain).
- Examples 09, 10, 11, and 13 are **not written yet**. The packages they would use
  (`hood-api`, `hood402`, `hood-mcp`, `hood-launcher`) are now published on npm; each
  of those folders holds a README that says what the example will do.

## Installing `hoodchain`

Every published example depends on `hoodchain` (pinned `^0.1.0`), resolved
normally from npm:

```bash
npm install
```

If you're working against an unreleased local SDK checkout instead of the
published package, install it as a sibling build after the regular install:

```bash
npm install ../../../robinhood-chain-sdk
```

That relative path assumes this repo and
[`robinhood-chain-sdk`](https://github.com/nirholas/robinhood-chain-sdk) are
checked out as siblings under a common parent directory.

## Which package do I need?

| You want to… | Use | Try |
|---|---|---|
| Read one price, zero dependencies | `viem` only | Example 01 |
| Read prices / portfolios in a Node script | `hoodchain` | Examples 02, 03 |
| Ship a static page with live prices | raw client-side RPC, no build step | Example 07 |
| Build a React app | `hoodchain` + a local hook (`hoodkit` is on npm, example 08 predates it) | Example 08 |
| Trade or launch on-chain | `hoodchain`'s `swap` / `launchpads` modules | Examples 04, 05, 14 |
| Run a chat bot | `hoodchain` + [grammY](https://grammy.dev) | Example 12 |
| Charge or pay for an API call | `hood402` (on npm, no example written yet) | Examples 09, 10 |
| Give an LLM agent chain tools | `hood-mcp` (on npm, no example written yet) | Example 11 |

## Examples

| # | Example | What it demonstrates | Difficulty | Run |
|---|---------|----------------------|------------|-----|
| 01 | [`read-stock-price`](examples/01-read-stock-price) | Read one Stock Token's Chainlink price feed with `viem` only, no SDK, addresses spelled out by hand. | Beginner | `cd examples/01-read-stock-price && npm install && npm start` |
| 02 | [`stock-price-sdk`](examples/02-stock-price-sdk) | The same read in three lines using `hoodchain`'s bundled 95-token registry and typed errors. | Beginner | `cd examples/02-stock-price-sdk && npm install && npm start` |
| 03 | [`portfolio-valuation`](examples/03-portfolio-valuation) | Multiplier-correct portfolio valuation, the ERC-8056 `uiMultiplier()` math generic trackers get wrong, swept across all 95 tokens in one multicall. | Intermediate | `cd examples/03-portfolio-valuation && npm install && npm start` |
| 04 | [`swap-memecoin`](examples/04-swap-memecoin) | Quote (and, with a funded key, execute) a Uniswap v3 swap on testnet, the same code path swaps mainnet memecoins. | Intermediate | `cd examples/04-swap-memecoin && npm install && npm start` |
| 05 | [`watch-launches`](examples/05-watch-launches) | Stream NOXA and The Odyssey launchpad activity into one `Launch` shape. | Intermediate | `cd examples/05-watch-launches && npm install && npm start` |
| 06 | [`firehose`](examples/06-firehose) | Decode the raw Arbitrum Nitro sequencer feed into typed transactions ~100-300ms before RPC sees them. | Advanced | `cd examples/06-firehose && npm install && npm start` |
| 07 | [`live-price-webpage`](examples/07-live-price-webpage) | A dependency-free `index.html` showing live prices for 11 Stock Tokens via client-side JSON-RPC. | Beginner | `cd examples/07-live-price-webpage && npm install && npm start` |
| 08 | [`portfolio-dashboard`](examples/08-portfolio-dashboard) | A Vite + React dashboard wrapping example 03's logic in a polling hook with designed loading/empty/error states. | Intermediate | `cd examples/08-portfolio-dashboard && npm install && npm run dev` |
| 09 | [`x402-paid-api-call`](examples/09-x402-paid-api-call) | *Not written yet*: a client paying a paid endpoint. | Advanced | Planned, uses `hood402` |
| 10 | [`x402-sell-your-api`](examples/10-x402-sell-your-api) | *Not written yet*: a paid endpoint using `hood402` middleware. | Advanced | Planned, uses `hood402` |
| 11 | [`mcp-agent-session`](examples/11-mcp-agent-session) | *Not written yet*: a scripted MCP client driving `hood-mcp` tools. | Advanced | Planned, uses `hood-mcp` |
| 12 | [`telegram-price-bot`](examples/12-telegram-price-bot) | A grammY Telegram bot: `/price AAPL`, `/trending`, deployable on any free tier. | Intermediate | `cd examples/12-telegram-price-bot && npm install && TELEGRAM_BOT_TOKEN=... npm start` |
| 13 | [`launch-a-coin-testnet`](examples/13-launch-a-coin-testnet) | *Not written yet*: launching a token via `hood-launcher`'s direct rail. | Advanced | Planned, uses `hood-launcher` |
| 14 | [`agent-paper-trader`](examples/14-agent-paper-trader) | A minimal momentum strategy loop polling real prices, simulating fills against a virtual USDG balance, no real funds. | Intermediate | `cd examples/14-agent-paper-trader && npm install && npm start` |

Each example folder has its own `README.md` with a full walkthrough, real
captured output, and the specific concept it's teaching, start with the
table above, then open the linked README for the one you want to run.

## Environment variables

| Variable | Used by | Required? |
|----------|---------|-----------|
| `ROBINHOOD_CHAIN_PRIVATE_KEY` | [`04-swap-memecoin`](examples/04-swap-memecoin) | Only to execute a swap (`--execute` flag). Must be a testnet key funded from the [testnet faucet](https://faucet.testnet.chain.robinhood.com/). Without it, the example prints a quote and exits, it never fabricates a transaction. |
| `TELEGRAM_BOT_TOKEN` | [`12-telegram-price-bot`](examples/12-telegram-price-bot) | Required to start the bot. Get one free from [@BotFather](https://t.me/BotFather). Without it, the example exits with a helpful message. |
| `PORT` | [`07-live-price-webpage`](examples/07-live-price-webpage) | Optional. Overrides the default port (`8007`) for the convenience static server (`serve.js`). |

No example reads a `.env` file or requires an API key beyond the two above:
every read goes straight to the public Robinhood Chain RPC
(`https://rpc.mainnet.chain.robinhood.com`) or the public sequencer feed
(`wss://feed.mainnet.chain.robinhood.com`).

## Repository layout

```
robinhood-chain-examples/
├── examples/
│   ├── 01-read-stock-price/       viem-only baseline
│   ├── 02-stock-price-sdk/        hoodchain SDK equivalent
│   ├── 03-portfolio-valuation/    multiplier-correct portfolio math
│   ├── 04-swap-memecoin/          Uniswap v3 quote + guarded execute
│   ├── 05-watch-launches/         NOXA + The Odyssey launch stream
│   ├── 06-firehose/               raw sequencer feed decoder
│   ├── 07-live-price-webpage/     zero-dependency static price page
│   ├── 08-portfolio-dashboard/    Vite + React dashboard
│   ├── 09-x402-paid-api-call/     placeholder note (not written)
│   ├── 10-x402-sell-your-api/     placeholder note (not written)
│   ├── 11-mcp-agent-session/      placeholder note (not written)
│   ├── 12-telegram-price-bot/     grammY bot
│   ├── 13-launch-a-coin-testnet/  placeholder note (not written)
│   └── 14-agent-paper-trader/     paper-trading strategy loop
├── docs/                          static gallery site (GitHub Pages, generated)
├── tools/build-docs.mjs           docs generator (marked + highlight.js)
├── LICENSE
└── README.md
```

`docs/` is generated, not hand-written, see [Docs site](#docs-site) below.

## Docs site

`docs/` is a static gallery: a landing page with example 07 embedded and
running live, plus one syntax-highlighted page per example rendered from its
`README.md` at build time (no client-side markdown fetching). Rebuild it with:

```bash
npm install       # marked + highlight.js, build tooling only
npm run docs:build
```

**One-time GitHub Pages setup:** repo Settings → Pages → Deploy from a branch
→ `main` / `/docs`. No GitHub Actions, this campaign doesn't use them; run
`npm run docs:build` locally and commit the output whenever an example or its
README changes.

## SDK feedback (from building every example)

Notes captured while wiring the runnable examples against `hoodchain`, updated 2026-12-10
against what is now on npm:

- **`hoodchain` itself is solid.** Every example that could be built (01-08, 12, 14)
  worked first-try against the real registry, real feeds, and real testnet pools.
  `getPortfolio`'s single-multicall sweep and the typed error classes
  (`UnknownSymbolError`, `StaleFeedError`, and others) made the designed error states
  straightforward.
- **Example 08 hand-rolls its React hook.** It was written before `hoodkit` shipped, and
  `useHoodPortfolio` is shaped so a `hoodkit` export can replace it with a one-line
  import swap. `hoodkit` 0.1.1 is on npm.
- **Packages for the four unwritten examples are on npm:** `hood402` 0.1.1 (x402 over
  USDG on Robinhood Chain), `hood-mcp` 0.1.1, `hood-api` 0.1.1 (its paid endpoints settle
  USDC on Base, not USDG) and `hood-launcher` 0.1.0. Their examples (09, 10, 11, 13)
  are the open work in this repo. `hoodchain`'s `usdg.ts` documents that USDG has no
  EIP-2612 `permit`, which is why an x402 flow on USDG needs an on-chain `approve` step.
- **The testnet faucet gates live execution.** Example 04's swap quote works end to end
  except for the final funded transaction: the public faucet's Turnstile and Google
  sign-in step needs a human in a browser.

## FAQ

### What is robinhood-chain-examples?

A repository of 14 numbered example folders under `examples/` plus a generated gallery site in `docs/`. Ten examples are runnable (01 to 08, 12, 14); 09, 10, 11 and 13 are placeholder notes. Each runnable folder has its own `package.json` and `README.md`.

### Which Robinhood Chain network do the examples use?

Mainnet (chain ID 4663) through the public RPC `https://rpc.mainnet.chain.robinhood.com`, and the sequencer feed `wss://feed.mainnet.chain.robinhood.com` for example 06. Example 04 executes swaps on testnet (46630) and only quotes without a key.

### Do I need a wallet, a key or an API key?

Not for examples 01, 02, 03, 05, 06, 07, 08, 12 and 14, which are read-only or paper trading. Example 04 needs `ROBINHOOD_CHAIN_PRIVATE_KEY` (a funded testnet key) only with `--execute`. Example 12 needs `TELEGRAM_BOT_TOKEN`. No example reads a `.env` file.

### Where do I start?

Example 01 reads one Stock Token's Chainlink price with `viem` only. Example 02 does the same in three lines with `hoodchain`. Example 03 values a portfolio with the ERC-8056 `uiMultiplier()` applied.

### Do the examples use the `hoodchain` SDK?

Every runnable example except 01 and 07 does, pinned `^0.1.0` from npm. Example 01 uses only `viem`, and example 07 is one `index.html` that calls JSON-RPC directly.

### Which Node version do I need?

`^22.20.0 || >=24.5.0`, the `engines` range in every example's `package.json`.

### Why are examples 09, 10, 11 and 13 empty?

They were written as notes while their packages did not exist. `hood402`, `hood-mcp`, `hood-api` and `hood-launcher` are on npm now, but the examples have not been written. Each folder's README states what the example will do.

### How is the gallery site built?

`npm install` then `npm run docs:build` runs `tools/build-docs.mjs`, which renders each example README with `marked` and `highlight.js` into `docs/`. There are no GitHub Actions: rebuild locally and commit `docs/`.

## Learn more

- [`hoodchain` SDK](https://github.com/nirholas/robinhood-chain-sdk), the
  TypeScript SDK these examples build on (Stock Token registry, Chainlink
  quotes, portfolio math, Uniswap v3 swaps, launchpad watchers, sequencer
  firehose).
- [three.ws](https://three.ws), built by [nirholas](https://x.com/nichxbt).

## License

All rights reserved. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/robinhood-chain-examples&type=Date)](https://www.star-history.com/#nirholas/robinhood-chain-examples&Date)

<!-- three.ws:growth -->
## Support the project

If robinhood-chain-examples saves you time, **[star it on GitHub](https://github.com/nirholas/robinhood-chain-examples)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=robinhood-chain-examples%3A%20Runnable%20code%20examples%20for%20building%20on%20Robinhood%20Chain%3A%20SDK%20snippets%2C%20live%20price%20tickers%2C%20firehose&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-chain-examples) · [Share on Bluesky](https://bsky.app/intent/compose?text=robinhood-chain-examples%3A%20Runnable%20code%20examples%20for%20building%20on%20Robinhood%20Chain%3A%20SDK%20snippets%2C%20live%20price%20tickers%2C%20firehose%20https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-chain-examples) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-chain-examples) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-chain-examples&t=robinhood-chain-examples%3A%20Runnable%20code%20examples%20for%20building%20on%20Robinhood%20Chain%3A%20SDK%20snippets%2C%20live%20price%20tickers%2C%20firehose) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Frobinhood-chain-examples&title=robinhood-chain-examples%3A%20Runnable%20code%20examples%20for%20building%20on%20Robinhood%20Chain%3A%20SDK%20snippets%2C%20live%20price%20tickers%2C%20firehose)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/robinhood-chain-examples` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/robinhood-chain-examples/issues) or [start a discussion](https://github.com/nirholas/robinhood-chain-examples/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/robinhood-chain-examples)](https://github.com/nirholas/robinhood-chain-examples/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
